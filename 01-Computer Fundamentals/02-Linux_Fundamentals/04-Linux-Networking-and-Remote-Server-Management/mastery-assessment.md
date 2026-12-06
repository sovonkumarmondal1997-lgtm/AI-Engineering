# Module 04 — Mastery Assessment: Linux Networking and Remote Server Management

**Parent discipline:** `01-Computer Fundamentals/`  
**Parent stage:** `02-Linux_Fundamentals/` (Stage 1)  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Assessment version:** 1.0 — proposed detailed assessment mechanism, subject to curriculum review  
**Learner status:** Not assessed

## 1. Purpose, objectives and assessment map

This assessment verifies whether you can independently reason about, configure within approved boundaries, diagnose and verify a Linux networking and remote engineering environment. You are being assessed as a developing engineer, not as a network specialist, penetration tester or production administrator. Reading a lesson, reproducing a guided command or obtaining a successful exit code is not mastery.

Start with the [module README](README.md), [learning notes](learning-notes.md), [command cheat sheet](command-cheat-sheet.md), [recall drills](command-recall-and-troubleshooting-drills.md), [laboratory guide](Labs/README.md) and [project guide](Projects/README.md). The scheduled [practice questions](practice-questions.md) are revision material, not a substitute for this assessment. Links follow the curriculum inventory; some may not yet exist in your checkout. Obtain missing prerequisites before assessing the affected competence.

### 1.1 What you must demonstrate

| Gate | Domain | Independently demonstrate |
|---|---|---|
| G0 | Admission | Upstream mastery, authorized targets and topology, ordinary account, environment versions, recovery and resource scope |
| G1 | SC01 | Interface and address inventory; IPv4/IPv6, subnet calculations, route selection, neighbors, NSS/DNS, ICMP and path evidence, persistent profile awareness |
| G2 | SC02 | Listener and process association, TCP positive/negative tests, exact UDP application response |
| G3 | SC03 | HTTP request/response and status, safe curl usage, timeouts, retries, timings, verified downloads, strict TLS positive/two negative tests, proxy reasoning |
| G4 | SC04 | Independently verified host identity, protected test user key, effective configuration, fresh authentication, remote quoting/status and negative authentication |
| G5 | SC05 | SCP/SFTP/rsync, supported recovery and full integrity, private local forwarding, original-session reconnection and workload evidence |
| G6 | SC06 | Authorized basic firewall rule enforcement and restoration, hardening, credential rotation and management continuity |
| G7 | SC07 | Authorized bounded capture, performance baseline, correct numerical interpretation, retransmissions/loss distinctions and namespace model |
| G8 | SC08 | Exact HTTP/JSON contract, failure matrix, remote service evidence, request/log correlation and safe escalation |
| G9 | Integration | Eight labs, three projects, independent final challenge and replay, evidence, defense and cleanup |

These are the parent roadmap's G0–G9 gates, not extra weighted exam categories. The detailed tasks below operationalize them; they do not replace upstream gates, the original laboratory acceptance criteria or the [project acceptance criteria](Projects/project-acceptance-criteria.md). Where there is a conflict between a proposed criterion and a source contract, record the conflict and obtain reviewer resolution rather than changing the required outcome silently.

### 1.2 Assessment components and precedence

| Component | Format | Required result |
|---|---|---|
| A — Admission | Reviewer verifies environment and upstream readiness | G0 passed before active execution |
| B — Knowledge and diagnostic reasoning | 25 closed-notes questions × 4 points | At least 80/100 (80%) under proposed rubric |
| C — Practical competence | P01–P08 below; independent tasks for G1–G8 | All applicable mandatory outcomes passed with evidence |
| D — Integrated work | Eight laboratory specifications and three project specifications | All 88 lab gates and 37 project gates satisfied as specified; each project ≥80/100; required tests and review complete |
| E — Final challenge and defense | New approved variations and reviewer replay | G9 passed; no open safety veto, unresolved mandatory result or incomplete review |

The 88 laboratory gates and 37 project gates are counts across their respective files, not marks to sum. The 48 project test scenarios must be satisfied according to their detailed contracts (including expressly permitted alternatives); they are not replaced by the practical tasks here. An excellent theory score or average project score does not compensate for a missing practical gate. No learner result is prefilled in this document. All thresholds and detailed grading mechanisms remain proposed until approved by the curriculum owner.

## 2. Assessment conditions and permitted references

### 2.1 Prerequisite admission

Confirm Stage 0 computer/network/OS/security fundamentals and Stage 1 modules 00–03: stage setup and safe-command policy, command line/quoting/status, filesystem permissions and process/service management, text processing and structured data basics. Check their actual mastery records, not merely file names. Identify any missing skill with a named upstream lesson and revision plan. Before the integrated assessment, complete the module's lessons, guided work, recall drills, labs and projects as learning activities; independent assessment is still required.

### 2.2 Closed-notes versus practical work

- **Knowledge paper:** no cheat sheet, internet, manuals, AI assistance, external notes or existing scripts. Blank scratch paper and a basic calculator for arithmetic only are permitted. Record formula, units and reasoning; do not use automated subnet calculation tools until after submission. Suggested planning time 90–120 minutes, with breaks or reasonable accommodations; no time-based pass condition. This duration and question format are proposed, not original roadmap requirements.
- **Practical assessment:** installed manual/help, official documentation, approved curriculum references and the supplied fixtures are allowed after recording your independent hypothesis and initial approach. Record references actually used and version constraints. Do not copy completed drill answers, project submissions or an AI-generated solution. Own every command, decision and output. A reviewer can ask you to explain or alter an approach without assistance. A syntax lookup is not failure; inability to interpret the resulting observation is a competency gap.
- **Review:** preserve initial answers before reviewing with a mentor. Keep model answers and assessor-specific expected values separate. This file contains prompts and acceptance properties, not a solved paper or complete independent commands. Reviewer calculates an independent answer key and stores it outside the learner submission before marking.
- **Timing:** schedule practical work across safe sessions; do not race to meet a deadline or extend process timeouts just to finish. Reuse already verified evidence where it matches the exact competency and environment, then demonstrate a fresh variant. Provisioning and remediation are separate. The earlier module budget (58–92 hours) and expanded project estimates (17–28 hours for projects alone versus 10–17 hours for projects/review/assessment in the roadmap) require reconciliation; this file does not silently add a fixed practical duration.

### 2.3 Environment admission and safety contract (G0)

| Tier | Allowed scope | Required evidence |
|---|---|---|
| A | Ordinary user, approved local Linux environment, owned loopback fixtures and private filesystem | Effective UID, tool versions, namespace, workspace owner/mode, actual loopback bind and resource limits |
| B | Authorized isolated VMs; verified client/server identities, optional authorized negative-test peer | Private topology, verified interface/address assignments, approved accounts and exact targets, independent consoles, trusted SSH profile |
| C | Disposable isolated server VM, separately approved privileged inspection/change or capture | Specific permission, active manager, independent recovery console, snapshot and specific backup, known-good access and reviewed rollback before any change |

Illustrative topology: client 192.168.56.10/24, server 192.168.56.20/24, approved negative-test peer 192.168.56.30/24, isolated virtual switch. Do not assume these are actual assignments. No public ingress, real LAN bridge, uncontrolled NAT egress or public port forwarding. A host-only network is not automatically isolated from the physical host. WSL/container behavior depends on mode and capabilities; never use host settings or shared container privileges to compensate for a missing lab. A third peer is needed for specific source-based enforcement tests; if absent, record pending, do not fabricate its behavior.

Use fresh ordinary-user workspaces as defined in the module and laboratory README. Do not transfer private keys, real datasets, tokens, real service logs or actual model weights. Use the original synthetic fixtures and agreed disposable accounts. A revoked Lab 04 test key must not be reinstalled just to make a later test pass. Reverify still-authorized credentials; independent console access is separate from SSH. For forwarding, use a separately approved profile: the baseline profile's `ClearAllForwardings yes` deliberately clears forwarding. Preserve strict known-host checking and all applicable system trust/revocation controls when a private client configuration is used. No agent forwarding or public listener.

Before active tests, submit the admission record: scope owner/approval, target labels and actual authorized addresses held privately, interfaces, ports, protocol, namespace, permitted source, time window, fixture version, ordinary UID, permitted privilege, process owners, deadlines, maximum attempts, recovery console, backup/snapshot identifiers where applicable, independent reviewer. Unknown scope means stop. A failed admission prevents active work, not conceptual study.

| Operation | Maximum agreed baseline (stricter task limits win) |
|---|---|
| Requests/probes | Sequential, one at a time; ≤10 per scenario including retries; approved exact endpoints only |
| HTTP | Connect 2 s, total transfer 4 s, synthetic response/body cap 4 KiB; at most one separately reviewed safe GET retry |
| Mock | 180 s per phase; owned ephemeral loopback port; no external upstream or actual credentials |
| SSH | Connection 3 s; bounded commands as in relevant lab; new independent authentication when required |
| Artifacts | 4 MiB maximum synthetic recovery file, private staging, rsync target 512 KiB/s, normal transfer deadline 30 s plus termination grace |
| Local forwarding | 120 s plus termination grace, client loopback and approved server destination only |
| Jobs | Existing five-step synthetic job (four seconds per step); observe status and output; no real training |
| Capture | 12 packets, snaplen 96 bytes, 10 s wall cap plus approved termination grace; exact authorized interface/flow |
| Performance | One stream, five seconds, TCP target 5 Mbit/s or UDP target 2 Mbit/s; sequential bounded trials in admitted private lab |
| Logs | 30 selected records, synthetic log input ≤16 KiB; narrow service/time range; no whole journal or private data export |

A deadline or bitrate option is not an independent guarantee of remote termination or instantaneous traffic limits. Verify owned processes quiesce, cap actual attempts, do not increase traffic to obtain a result. No live traffic impairment commands by the learner; use the simulated variation in Lab 08 or instructor-approved prepared conditions. No scans, broad capture, disabling TLS/SSH verification, wildcard listener exposure, global network reset, indiscriminate process termination, or unreviewed firewall/SSH edits. No paid APIs, public targets or GPU required.

## 3. Closed-notes knowledge and diagnostic paper (100 points)

Answer every question. Each has four one-point subparts (a–d). A point requires a correct, relevant response to that subpart with reasoning or units where requested. No points for unsupported guesses, fabricated results or unsafe procedures. No negative marks. Where an alternative is technically valid under the stated assumptions, the reviewer accepts it and records the reasoning. Do not see the practical tasks, notes or hints during the closed-notes session; the reviewer can distribute this section separately. Mark all subparts; do not normalize an incomplete paper. All snippets and outputs in this section are invented examination stimuli, not execution records. The IPv4/IPv6 addresses and ports are illustrative only; do not probe them.

### G1 — Network fundamentals (K01–K06; 24 points)

**K01. Interfaces and address families.** A host inventory lists `lo`, a virtual Ethernet device and a physical NIC. The NIC is administratively up but reports no carrier. (a) Explain the difference between administrative and operational state. (b) Choose a command to identify interface addresses and another to inspect state. (c) Contrast IPv4 loopback, IPv6 loopback and a link-local IPv6 address, including scope. (d) Explain why an address on a virtual interface does not prove external reachability.

**K02. CIDR calculation.** For `192.168.56.197/27` on a conventional broadcast subnet: (a) derive dotted-decimal mask; (b) determine network and broadcast addresses; (c) compute usable range and usable count; (d) explain whether `.222` and `.224` are in the same prefix as `.197`, showing reasoning. State the assumptions behind conventional host counting.

**K03. IPv6 and special prefixes.** For `2001:db8:abcd:1200::9/60`: (a) identify the network prefix; (b) calculate number of addresses as a power of two; (c) determine whether `2001:db8:abcd:120f::a` belongs to the prefix; (d) contrast IPv6 address-count semantics with IPv4 `/31` point-to-point and `/32` host routes. No need to enumerate addresses.

**K04. Routing and neighbor discovery.** Hypothetical routing entries in the selected table, no policy overrides: `192.168.56.0/24 dev eth1`; `192.168.56.192/27 via 192.168.56.1 dev eth1`; `default via 192.168.56.254 dev eth1`. (a) predict the selected route and next hop for `.205`; (b) predict them for `198.51.100.8`; (c) choose a kernel route lookup command and state what its output does not prove; (d) explain ARP versus IPv6 Neighbor Discovery and how a next-hop neighbor differs from the remote destination.

**K05. Name resolution.** In the supplied scenario, `getent hosts lab.test` resolves an address different from a direct A query to an approved DNS server; the direct query returns NXDOMAIN for another name. (a) explain NSS, `/etc/hosts` and resolver configuration as possible inputs; (b) choose scoped utilities to compare system lookup and direct DNS; (c) explain what NXDOMAIN, SERVFAIL and a timeout distinguish, and why a command exit alone is insufficient; (d) propose a read-only investigation of effective resolver/persistent NetworkManager or other manager state without editing configuration.

**K06. ICMP and path investigation.** A bounded ping has no replies; a TCP test to the approved service succeeds; one intermediate traceroute hop is silent, later hops reply. (a) explain what ping measures and a permission failure means; (b) identify a valid competing explanation for no echo replies; (c) interpret TTL/Hop Limit and silent intermediate hops, and explain tracepath or mtr's purpose; (d) choose a safe next observation without scanning, increasing traffic or claiming a root cause.

### G2 — Socket and transport reasoning (K07–K08; 8 points)

**K07. Listener association.** Supplied socket rows show `127.0.0.1:23171` LISTEN and `0.0.0.0:23172` LISTEN in the same namespace. (a) distinguish binding/exposure and port from process identity; (b) choose an `ss` filter to inspect TCP listeners for one port; (c) explain how `lsof`/process inspection corroborates ownership and why permission may hide it; (d) describe how to check a controlled port conflict without stopping an unrelated process.

**K08. TCP and UDP.** An approved TCP probe returns connection refused in one case and times out in another. A UDP send reports success but no response is recorded. (a) explain TCP connection establishment versus UDP datagram delivery; (b) compare refusal and timeout without claiming a unique cause; (c) specify an approved bounded TCP positive and negative test (account for Netcat implementation differences); (d) define independent evidence for an actual UDP echo response including source and exact payload.

### G3 — HTTP, downloads and TLS (K09–K13; 20 points)

**K09. Request construction.** An owned mock expects GET `/echo` with query value `team + ops&test`, HEAD `/artifact`, and a JSON POST to `/echo` containing `{"value":7}`. (a) specify a safe curl construction for the encoded query; (b) describe HEAD body expectations and representation headers; (c) specify the POST method/body/content-type and correct quoting; (d) describe a bounded way to collect separate HTTP status, body and command exit status while avoiding real credentials, redirects and unapproved proxies.

**K10. Response interpretation.** Four synthetic cases: curl exits 0/HTTP 404; exit 22/HTTP 404 with a fail option; exit 28/HTTP indicator 000; exit 0/HTTP 200 but application status is degraded. (a) distinguish the first two results; (b) interpret 000 and timeout without claiming where it occurred; (c) explain why a degraded body cannot be published as healthy; (d) distinguish 401, 403, 429 and 500 at the HTTP layer and decide how to handle repeated attempts.

**K11. Timeouts, timing and retries.** One new HTTPS transfer records cumulative seconds: lookup 0.012, connect 0.040, appconnect 0.094, starttransfer 0.161, total 0.177; assume a fresh direct connection. (a) compute interval lookup-to-connect; (b) compute connect-to-TLS and TLS-to-first-byte intervals; (c) compute first-byte-to-completion interval and explain why total is not model inference time; (d) specify connect/total deadlines and when one reviewed GET retry is reasonable versus unsafe for a state-changing request.

**K12. Download integrity.** Two received files have identical byte lengths. An authenticated source manifest is available. (a) explain what equal size does and does not establish; (b) describe a bounded curl/Wget download to fresh private staging; (c) describe complete digest and independent verification, including how to detect a corrupted same-size copy; (d) explain why a resume must use a supported stable source and why the original `/artifact` fixture is not a Range-resume demonstration.

**K13. Trust and proxy diagnosis.** A self-signed disposable certificate has SAN `DNS:assess.test` and is trusted by one test command only. Another request targets a wrong hostname; a third uses the correct name without the lab CA. (a) explain encryption, certificate trust and service identity; (b) describe strict `openssl s_client` hostname/trust verification versus merely sending SNI; (c) state how to test all three cases without weakening verification or changing global trust; (d) explain how inherited proxy variables and bypass options can affect the destination, and how to inspect their presence without displaying secrets.

### G4 — SSH architecture and authentication (K14–K16; 12 points)

**K14. Server identity.** An SSH client reports an unexpected host fingerprint after a legitimate VM rebuild is claimed. (a) distinguish host key from user key; (b) describe a trustworthy independent fingerprint source; (c) explain what to do before replacing the old pin; (d) explain why `ssh-keyscan` output alone is not a trust oracle and why bypassing verification is unacceptable.

**K15. Authentication and client configuration.** An approved alias chooses the wrong identity; agent has several test keys; an authorized public-key entry may be missing. (a) explain the relationship between private key, public key, passphrase and agent; (b) choose an effective-config inspection and name relevant alias/identity/port/host trust fields; (c) describe how to verify authorization and file permissions through existing approved access; (d) design a fresh correct-key positive and wrong-key negative test with no unintended fallback/reused connection; explain jump-host and agent-forwarding boundaries.

**K16. Remote command semantics.** Local and remote shell variables differ; a fixed harmless remote command should print the remote value and then return status 9. (a) explain which shell expands a locally double-quoted versus single-quoted remote command; (b) specify a safe fixed command construction avoiding untrusted input interpolation; (c) describe how to record remote stdout/stderr and the immediate SSH exit status; (d) explain how a transport/authentication failure differs from a remote program failure, including ambiguity of status 255 and bounded verbose diagnostics.

### G5 — Transfers, tunnels and jobs (K17–K19; 12 points)

**K17. Transfer selection and estimate.** A 3 MiB synthetic binary is sent at an assumed useful rate of 384 KiB/s. (a) calculate ideal seconds; (b) compare SCP, SFTP and rsync for round trips, synchronization and recovery; (c) explain dry-run, quick-check/checksum selection and partial-directory retention; (d) specify final integrity, exact file-set and safe publication requirements after recovery without altering a previous valid version.

**K18. Forwarding topology.** A client-local port is established through verified SSH to a service bound on server loopback; a request fails while SSH remains running. (a) draw the two loopback namespaces and forwarding direction; (b) explain why local bind and ultimate service reachability are separate; (c) specify evidence for local-only binding, approved forwarding destination and independent application health, including the baseline profile forwarding restriction; (d) contrast remote/dynamic forwarding conceptually and explain why real notebook authentication must remain enabled.

**K19. Remote workload.** A terminal disconnects after a job starts in a private tmux session. An old log contains a success line; a fresh connection shows a session with the same name. (a) distinguish terminal, tmux server/session and worker process; (b) specify fresh session identity evidence before reattach; (c) distinguish progress, completion, exit status and artifact validity; (d) explain duplicate-launch prevention, bounded cleanup and why tmux is not a durable checkpoint system.

### G6 — Firewall and secure administration (K20–K21; 8 points)

**K20. Policy versus enforcement.** A reviewed isolated VM change is meant to allow only client A to a dedicated private test service while peer B remains denied. (a) distinguish UFW/firewalld/nftables awareness and identify why active manager/runtime state matters; (b) describe the minimum source/destination/interface/protocol/port scope; (c) specify positive, negative and server-local service tests before/change/restore; (d) explain console, backup, snapshot, one-change and rollback admission, including why stopping the listener cannot prove restoration.

**K21. Hardening and credentials.** A replacement test key is installed but not independently verified. The old key still works; someone suggests deleting it immediately and disabling password authentication at the same time. (a) identify the operational risk and safe stop condition; (b) describe the reviewed sequence for fresh replacement authentication and precise old-key revocation; (c) describe old-key rejection, new-key success and preserved management access evidence; (d) explain least privilege, effective server configuration validation and why agent removal is not server-side revocation.

### G7 — Capture, performance and namespaces (K22–K23; 8 points)

**K22. Quantitative performance.** Synthetic matched observations: RTT samples 11, 17, 20 ms; 40 of 50 sent probes reply; useful payload 1,125,000 bytes received in 4.5 seconds; classic pcap has at most nine records with snaplen 72. (a) compute mean RTT and sample range; (b) calculate loss percentage; (c) calculate decimal Mbit/s and explain why payload throughput is not link capacity; (d) calculate maximum classic pcap size including 24-byte global and 16-byte per-record headers, and explain why this is not a privacy guarantee.

**K23. Evidence interpretation.** In a synthetic packet trace, the same TCP sequence range is observed twice; capture statistics report dropped packets. Two processes show different network-namespace IDs. (a) explain why repeated sequence observations are not sufficient to diagnose congestion; (b) distinguish capture drops from path packet loss and describe scoped capture controls; (c) plan comparable five-second private iperf3 observations and distinguish TCP/UDP metrics, target bitrate versus measured throughput; (d) explain namespace-specific sockets/routes and why namespace isolation alone is not container security.

### G8 — API and remote service reasoning (K24–K25; 8 points)

**K24. API contract.** Evaluate the requirement: successful transport, HTTP exactly 200, exactly one JSON object with `status` equal to string `ok` and string-typed `request_id`. (a) describe a complete JSON-stream predicate including type and cardinality; (b) decide whether `{"status":"ok","request_id":""}` satisfies this minimum and distinguish correlation requirements; (c) reason about `{"status":"ok","request_id":3}` and two concatenated healthy objects; (d) design a fail-closed output policy for a stale successful body and a failed current transfer, preserving earlier good evidence.

**K25. Service diagnosis.** Synthetic observations: SSH succeeds, manager says active, no intended socket is visible in the inspected namespace, client receives 500 on an approved endpoint, and one log timestamp matches but the request ID differs. (a) distinguish administrative access, service-manager state, process/listener and application health; (b) propose independent client/server observations with a bounded actual unit/log scope; (c) define request-ID, status, time-window and clock/provenance correlation, explaining limitations; (d) propose minimal safe diagnosis, escalation and independent recovery verification without blindly restarting the service.

### 3.1 Marking sheet and remediation rules

| Group | Questions | Maximum | Awarded | Missing/incorrect subparts and revision target |
|---|---|---:|---|---|
| SC01 | K01–K06 | 24 | | |
| SC02 | K07–K08 | 8 | | |
| SC03 | K09–K13 | 20 | | |
| SC04 | K14–K16 | 12 | | |
| SC05 | K17–K19 | 12 | | |
| SC06 | K20–K21 | 8 | | |
| SC07 | K22–K23 | 8 | | |
| SC08 | K24–K25 | 8 | | |
| Total | 25 questions / 100 subparts | 100 | | |

A complete paper is eligible for the proposed 80% threshold. Reviewer records each subpart as 0/1 with a short reason; unanswered after a completed attempt is zero, unavailable/unadministered paper is pending. No additional per-category numerical threshold is imposed. Correct every identified safety-critical misunderstanding and core practical calculation error before the corresponding gate can pass, even at ≥80. For an incorrect answer, review the relevant lesson, explain the error in your own words and solve a new equivalent question. A retest is a new marked paper of equivalent coverage and difficulty, not points added to the previous attempt. Preserve both scores. Do not publish the solution key here.

## 4. Independent practical assessment (G1–G8)

The following tasks are competency checks, not guided tutorials. Begin with a clean admitted environment and an independent plan. Reuse the reviewed fixture definitions, not completed solutions. The reviewer selects a fresh safe variation for each gate (new ephemeral port, new allowed synthetic payload, fresh test key, new source version, new incident sequence, etc.). Changes to numerical/paper inputs do not authorize changes to real network settings. For exact fixture contracts do not alter expected behavior arbitrarily. Perform positive and controlled negative cases sequentially, record preconditions and observed results separately, and explicitly state what a result cannot prove. Tasks may be spread over multiple sessions and combined with independent lab/project replay rather than repeating identical tests. A replay must establish the same required outcome; evidence from guided-only execution is insufficient.

Use the task IDs P01–P08 only in this module assessment; distinguish them from Projects 01–03 (use `PRJ01`, `PRJ02`, `PRJ03` in a combined ledger). Subcriteria below are required properties of the original gates, not additional numerical scores. A reviewer may adapt a particular test to the available authorized implementation, but not waive a mandatory live competence. Optional comparison tools do not become new mandatory installs. When a task includes a paper alternative, it provides conceptual evidence only unless the original contract expressly permits that alternative as the required outcome.

### P01 — Network inventory and diagnosis (G1)

**Prerequisites:** SC01, Lab 01, G0. **Environment:** Tier A for local observations; Tier B for private peer, direct DNS and meaningful path comparisons. **Brief:** A private engineering workstation cannot resolve or reach its intended service. Before making any change, establish the actual interface, namespace, address, route and resolver context. The reviewer provides the authorized topology and one controlled name-resolution condition (for example, a prepared local mapping differing from an instructor DNS record). Do not create the condition by changing global resolver configuration.

**Independent work:** inventory link state and address families, identify loopback and available private addresses, derive subnet boundaries from the assigned prefix, compare `ip route get` to the relevant routing table and gateway, and inspect observed neighbor state. Compare system lookup with direct A/AAAA queries to the approved DNS server for a known name and a reviewer-provided absent name. Explain the role of `/etc/hosts`, NSS, resolver configuration and the effective network manager; distinguish runtime and persistent profile state using read-only inspection. Perform a bounded ICMP test and one authorized path diagnostic with an independently verified target; compare a positive observation with a prepared negative outcome or supplied clearly labeled trace where actual failure creation is unsafe. Use installed traceroute/tracepath/mtr only as applicable; no broad targets. Explain incomplete neighbor entries and silent hops without treating them as proof of endpoint failure. Independently solve a fresh subnet/route problem not taken from K02–K04.

| ID | Required observation / acceptance condition |
|---|---|
| P01.a | Correct interface, IPv4/IPv6, scope, namespace and owner context recorded; no claim that configured means reachable. |
| P01.b | Independently checked subnet boundaries, prefix membership and route selection; chosen route corroborated with kernel output where applicable. |
| P01.c | Distinguishes destination from next-hop neighbor; evidence of actual neighbor state or justified absence, no fabricated ARP/NDP entry. |
| P01.d | Actual NSS lookup and approved direct DNS positive/negative observations; query status and exit code interpreted separately; manager/configuration reasoning consistent with actual environment. |
| P01.e | Actual bounded ICMP/path observations interpreted with permissions, method and limitations. Permission denied is blocked, not 100% measured network loss. Prepared multi-hop trace can supplement, not replace required live probes. |
| P01.f | Minimal safe hypothesis/test/interpretation and evidence of no unintended network change. |

**Evidence:** sanitized interface/route/neighbor extracts, manual subnet calculation plus reviewer independent check, resolver/query results with response codes, path evidence and tool versions, diagnostic reasoning record. If direct DNS, ICMP or authorized path environment is missing, retain local observations and conceptual status while marking the affected live requirement pending. Do not enable a capability solely to pass.

### P02 — Socket ownership and transport (G2)

**Prerequisites:** SC02, Lab 02, G1 concepts. **Environment:** Tier A owned loopback fixtures; optional admitted private peer only if required by the reviewed lab. **Brief:** A development endpoint fails to start, and a UDP client reports a successful send without confirmed service response. Demonstrate the actual socket and process relationship rather than making assumptions about open ports.

**Independent work:** start the supplied owned loopback HTTP fixture, discover the ephemeral port, identify its listener, protocol, bind address, namespace and owning process. Compare listening and established sockets (a short owned connection if necessary). Record one bounded successful TCP probe and one controlled negative case after the owned listener is stopped. Recreate the owned fixture on a fresh port and demonstrate an expected port conflict using the Lab 02 reviewed procedure, without terminating an existing unrelated process. Use its exact UDP echo fixture with the required eight-byte payload `lab-udp\n` on a fresh ephemeral port; verify response source, exact bytes and deadline. A different payload requires an explicitly reviewed paired server/client variant; do not send arbitrary payload to the fixed fixture. Compare the installed Netcat implementation's flags to the reference; a send-only result cannot establish UDP success.

| ID | Required observation / acceptance condition |
|---|---|
| P02.a | Actual listener binding and owning process independently corroborated; scoped `ss`/process evidence and lsof if supported; visibility limitations explained. |
| P02.b | Listening versus established state distinguished with actual observation or justified timing limitation; no unsupported ownership claim. |
| P02.c | TCP success and stopped-owned-listener failure recorded with status and actual endpoint; no unrelated probing. |
| P02.d | Port-conflict negative case preserves the original owned listener and process; no blind kill. |
| P02.e | Actual UDP response received from approved source with exact expected payload before deadline; no inference from send success alone. |
| P02.f | Owned processes terminated and listener disappearance verified; unrelated sockets untouched. |

**Evidence:** port/process ledger, TCP and UDP status/byte comparisons, controlled conflict evidence, cleanup record. If process metadata is hidden, seek permitted corroboration, not unauthorized privilege. If UDP fixture is unavailable, mark its practical result pending.

### P03 — Application communication, integrity and TLS (G3)

**Prerequisites:** SC03, Labs 02–03, G2. **Environment:** Tier A; original loopback mock and separate disposable TLS fixture. **Brief:** A client claims its API request and artifact download were successful. Independently verify transfer status, HTTP status, payload and trust. Use the documented mock; the reviewer chooses new echo query and JSON content, distinct from K09. Keep the main fixture's `/artifact` bytes unchanged.

**Independent work:** construct bounded GET, HEAD, encoded query and a small JSON POST only to `/echo`; validate echoed values and representation headers. Observe HTTP 404 with the default transfer behavior and an applicable fail option, keeping separate statuses. Compare connection and total timeouts and measure timing on a fresh connection. Use Lab 03's owned delayed fixture for a timeout (no fake network impairment). Explain retry eligibility; if the reviewer approves one safe GET retry, record both attempts and stop at the limit. Download the 13-byte `/artifact` using curl and Wget into distinct fresh staging files, derive the trusted expected bytes independently, verify full SHA-256 and byte equality, reject a same-size modified copy without touching the original. Wget continuation is evaluated conceptually or using the separate supported fixture if admitted; do not assume Range support in `/artifact`.

For TLS, create a fresh disposable lab certificate and key using the reviewed Lab 03 procedure in a separate private workspace. Start the TLS variant, preserve peer verification and test a trusted correct name, trusted wrong name and untrusted certificate with correct name. Use the strict OpenSSL verification procedure and corroborate with an actual HTTPS application request. Do not use `-k`, trust-store changes, public endpoints or real secrets. Explain per-command proxy isolation and inspect only whether relevant environment variable names exist, not their values. A real proxy is not required; a simulated mismatch may establish reasoning, not actual proxy operation.

| ID | Required observation / acceptance condition |
|---|---|
| P03.a | Exact decoded query and JSON echo equality, correct method/headers/body interpretation, transfer and HTTP outcomes captured separately. |
| P03.b | Controlled HTTP-error cases and actual delayed-response timeout correctly classified; timing units and cumulative intervals interpreted; retry limit respected. |
| P03.c | Both complete downloads match independently trusted 13-byte fixture and digest; changed copy rejected; destination not overwritten. |
| P03.d | Strict correct-name trusted TLS verification and HTTPS application request succeed; wrong-name and untrusted cases reject while verification remains enabled. |
| P03.e | Explains SNI versus hostname verification and local trust, safe proxy/credential handling, no scope escape or secret in evidence. |
| P03.f | Owned fixtures stopped; keys/certificates removed securely according to lab policy; no global configuration change. |

**Evidence:** request/timing matrix with actual exit and HTTP indicators, separate response oracle, integrity manifest, TLS positive/negative matrix, proxy presence record, cleanup. A successful OpenSSL handshake is not evidence of a correct HTTP body. If a required TLS case is unavailable, mark it pending rather than changing trust policy.

### P04 — Verified remote identity and command execution (G4)

**Prerequisites:** SC04, Lab 04, G0 Tier B admission. **Environment:** isolated client/server VMs, authorized non-root accounts, independent console access. **Brief:** Establish reproducible access to a new disposable workstation with an independently verified host fingerprint and an approved test user key. Diagnose one controlled wrong-identity condition. Do not bypass host verification or create a real malicious endpoint.

**Independent work:** compare the server fingerprint obtained via the trusted console with the client pin. Stop on unexpected identity; paper-review a legitimate host-key rotation case, do not blindly remove a pin. Prepare a protected test key and public authorization through the existing approved access, not by transferring the private key. Verify modes, ownership and effective server-side authorization; inspect the dedicated client's effective alias/port/identity/trust settings. Preserve baseline access. Demonstrate one fresh strict positive connection and a negative test with a separate unauthorized identity and no fallback/reuse; use only the approved account, not credential guessing. Demonstrate a fixed harmless remote command using different local/remote variable values and a reviewer-selected nonzero exit value other than 255. Record output and immediate SSH status; classify connection, host-trust, authentication and remote-program failures distinctly. Demonstrate scoped agent use where supported per Lab 04 and remove only your test agent identity; explain agent forwarding risk and conceptual jump-host role. Agent use does not replace the key lifecycle requirement.

| ID | Required observation / acceptance condition |
|---|---|
| P04.a | Independent trusted host fingerprint matches selected known-host pin; unexpected identity handled by stopping; no weakened verification. |
| P04.b | Protected key files and public authorization verified, correct account and effective config; no private key transmitted or secret shown. |
| P04.c | Fresh intended-key positive and unauthorized-key negative observed with no fallback/reused connection; negative endpoint still healthy for independent baseline access. |
| P04.d | Fixed remote quoting/expansion and nonzero command status independently observed and correctly interpreted; no arbitrary remote-shell interpolation. |
| P04.e | Scope-limited diagnostic evidence and agent handling; baseline access preserved, test credentials revoked according to Lab 04. |
| P04.f | Original authorization and console/recovery condition verified after cleanup; distinct still-authorized identity reserved for later tasks only where approved. |

**Evidence:** redacted trust record, effective-profile field summary, authorized account/modes, actual positive and negative outcomes, fixed command and outputs, credential cleanup record. Missing authorized SSH, console or client tools means live gate pending. A diagram or `ssh -G` alone cannot demonstrate a verified login.

### P05 — Remote file transfer, private forwarding and workload recovery (G5)

**Prerequisites:** SC05, Labs 05–07 and G4. **Environment:** Tier B; admit fresh identity and paths after previous cleanup. **Brief:** Deliver a synthetic dataset to the remote workstation, safely recover an interrupted artifact transfer and access a private development service while a bounded job is running. This task combines three separate skills; a success in one cannot compensate for a failure in another.

**Transfer:** use authorized SCP and SFTP round trips with distinct fresh files and exact integrity checks. Review rsync dry run and actual synchronization to private staging. Demonstrate unchanged replay and a changed same-size source version using an appropriate selection strategy. Prepare a stable synthetic recovery artifact ≤4 MiB following Lab 05 or Project 02's exact version contract. Interrupt one bounded transfer, inspect retained data and confirm receiver quiescence; independently reverify unchanged source before one approved recovery attempt. If a version/tool does not support retained-block reuse, explain and perform the allowed reviewed safe restart, but never claim reuse without actual statistics. Verify complete expected file set, digest, size and required metadata before publication; preserve prior valid version, reject a corrupted copy and unknown path. Reuse the Project 02 contract for publication, not a concurrent production deployment.

**Forwarding:** use a new approved forwarding-specific profile, client loopback listener and server loopback destination; verify both endpoints and independent host trust. Prove actual application response through the tunnel, then controlled destination unavailability while the forwarding listener remains (as in Lab 06) and safe teardown. Compare server-local and client results. No remote/dynamic forwarding execution; explain directions and private notebook authentication conceptually.

**Session recovery:** use the private tmux socket and original bounded worker from Lab 07. Record unique session/pane/creation/boot/server and job identities, disconnect/reconnect via approved SSH and reattach to the same original session while feasible. Do not launch a duplicate job to simulate recovery. Verify final worker exit status and progress/artifact integrity, distinguish an actual controlled failure or interrupted job from a completed job, then remove only owned resources. Explain limitations under reboot, logout policies or host failure; no deliberate host disruption.

| ID | Required observation / acceptance condition |
|---|---|
| P05.a | Actual SCP and SFTP upload/download round trips, known authorized endpoints and exact independent integrity evidence. |
| P05.b | Reviewed rsync preview and actual remote sync; unchanged replay and changed version verified without touching published data. |
| P05.c | Controlled interruption, actual receiver state, stable source and supported recovery/restart recorded; complete resulting manifest matches and negative corruption is rejected. |
| P05.d | Actual local-only SSH tunnel and application response; unavailable destination correctly diagnosed despite forwarding setup; no public listener. |
| P05.e | Actual original remote tmux session reconnection and unique job identity; actual final status, progress and artifact evidence; duplicate avoidance and controlled failure reasoning. |
| P05.f | Prior valid artifact, baseline access and unrelated processes preserved; owned tunnels, sessions, files and test authorization cleaned up under scope. |

**Evidence:** transfer log and trusted manifests, preview and recovery statistics, server/client endpoint and listener matrix, session/job records and cleanup. Local rsync and standalone worker tests are useful component evidence but do not pass the mandatory remote branch. If a session completes before reconnection, record the actual outcome and repeat the approved bounded session variant; do not invent proof of reattachment.

### P06 — Firewall policy, hardening and recovery (G6)

**Prerequisites:** SC06 lessons 28, 36, 37 and Lab 04; Project 01's security change contract. **Environment:** Tier C, verified independent console and authorized negative-test peer. **Brief:** Restrict access to a dedicated private test service while maintaining secure administrative access. Assess policy and enforcement separately, and demonstrate credential rotation with continuity. This is a reviewed disposable VM change, not a production firewall exercise.

**Independent work:** identify the active firewall manager, inspect actual rules and runtime/persistent state, review the existing effective SSH configuration, and describe the minimal hardening controls relevant to the approved user and service. Prepare a specific source/interface/destination/protocol/port-scoped rule using lesson 37's applicable manager. Obtain explicit approval of the exact rule and inverse operation, snapshot, configuration backup and independent recovery console. Use the instructor-prepared private-bound test service; the original loopback mock is not suitable for source-based firewall enforcement. Establish server-local health, client A and peer B observations and fresh approved management access before any change. Execute exactly one reviewed change using the active manager, verify enforcement and access with fresh connections, restore the precise baseline while the test listener remains healthy, and independently verify the restored behavior. Do not stack competing managers or flush policies. If the baseline differs from the planned experiment, stop and revise under approval.

Separately plan hardening and credential rotation; validate proposed SSH configuration with the applicable daemon checks before any separately authorized change. Do not combine policy changes with rotation. Use Project 01's actual sequence: verify the replacement in a fresh connection while baseline/recovery remain available, remove only the old project authorization, verify old-key rejection and replacement-key success, and restore project-specific state per approval. Do not intentionally cause lockout or weaken authentication for testing. Hardening awareness beyond the agreed basic rule and rotation remains design/review only unless explicitly approved.

| ID | Required observation / acceptance condition |
|---|---|
| P06.a | Actual active-manager inventory and effective SSH/configuration context; least privilege and exact intended rule documented. |
| P06.b | Independent recovery console, specific backup and snapshot, fresh baseline access and healthy test listener confirmed before change. |
| P06.c | Actual baseline/change/restore matrix shows intended positive/negative behavior for client A and peer B while service remains healthy; management remains accessible. |
| P06.d | Specific rule restoration and reviewed state comparison; fresh independent access after rollback, not just configuration display. |
| P06.e | Replacement authentication verified before precise old authorization removal; fresh negative and positive authentication demonstrate revocation and continuity. |
| P06.f | No unsafe exposure, broad removal, unauthorized privilege or unreviewed change; cleanup and escalation recorded. |

**Evidence:** approved change and rollback plan, sanitized policy excerpts, actual access matrix, independent console/backup identifiers, credential rotation and restoration records. Missing peer, manager, approved privilege or recovery console leaves live evidence pending. Never treat a failed connection to a stopped service as firewall proof.

### P07 — Packet observation, performance and namespaces (G7)

**Prerequisites:** SC07, Lab 08, G0 Tier B/C for active capture/performance. **Brief:** A synthetic transfer is described as slow. Produce a controlled baseline, distinguish actual network measurements from application timing and explain uncertainties. Do not manufacture a fault using learner-executed traffic control.

**Independent work:** inspect actual interface counters, socket/namespace context and queueing state read-only. Plan an authorized exact-flow capture on the admitted disposable interface; apply the Lab 08 packet/snaplen/time caps, no payload display or unrelated traffic, no public interface. Execute one bounded capture of owned synthetic traffic, record sanitized header summary, capture statistics and limitations. Compare repeated sequence observations in supplied synthetic evidence to transport metrics without asserting congestion or equating capture drops to network loss. Perform capped private iperf3 with independently verified listener and client, one stream for five seconds at the approved target rate, two to three sequential matched trials for the selected protocol; keep sender/receiver, units, direction and interval separate. TCP/UDP second-protocol comparison only when separately approved; UDP loss/jitter may be evaluated using supplied synthetic data when live second-protocol trial is not required. Compare with Lab 08's simulated baseline/modified data (not measured impairment) and compute RTT mean/range, packet loss, throughput and relative change with valid denominators and units; derive a new transfer estimate and capture storage bound. Explain how namespaces affect socket/route visibility; inspect current namespace and, if supplied, compare authorized guest/container namespace IDs without creating or changing namespace state.

| ID | Required observation / acceptance condition |
|---|---|
| P07.a | Actual baseline includes interface, socket, namespace and trial conditions; comparable conditions explicitly identified. |
| P07.b | Actual authorized bounded capture executed and sanitized summary independently checked; record count and scope verified, capture losses not confused with path loss. |
| P07.c | Actual capped private iperf3 baseline trials recorded with protocol, rate target, duration, direction and measured result; no unbounded traffic. |
| P07.d | Independent correct arithmetic and units for new samples, transfer time and classic pcap bound; simulated comparison separately identified. |
| P07.e | Correct retransmission, latency, throughput, jitter/loss and namespace interpretation; limitations, competing explanations and no unjustified root cause. |
| P07.f | Owned test listener/capture/traffic terminated and baseline checked; no learner traffic-control mutation or unapproved capture retention. |

**Evidence:** authorized interface/flow plan, capture summary and statistics (no raw packet file in shared evidence), trial table, calculation sheet and cleanup. Missing admitted capture or iperf3 environment leaves G7 practical pending. The simulated alternative is valuable for calculations but is not a live capture or throughput measurement. If ICMP is blocked, record it separately; do not infer actual RTT from an HTTP timing value.

### P08 — API contract, service diagnosis and runbook (G8)

**Prerequisites:** SC08 lessons 34–35, Labs 01–04 and Project 03, G1–G4. **Environment:** Tier A for local mock; Tier B for actual remote diagnostics; use approved service-manager context where required by the project. **Brief:** Implement a bounded Bash diagnostic controller that produces fail-closed, reproducible evidence for an AI API-like synthetic service. Diagnose an actual approved remote service and correlate selected synthetic request events. This is not a real provider integration.

**Independent work:** use the original mock and separate supplemental fixtures defined in Project 03; capture transfer status, exact HTTP status and complete response body independently. Your controller must accept only a successful transfer with HTTP exactly 200 and exactly one JSON object where `status` is the string `ok` and `request_id` is a string. The minimum contract permits an empty string; log correlation has a separate stricter nonempty request-specific identifier requirement. Implement the predicate and controller yourself; do not copy the earlier guided solution. Test the healthy case and negative cases specified in the project (degraded, malformed, empty, multi-document, wrong type/missing ID, HTTP 401/403/404/429/500, stopped listener and timeout as applicable). Follow strict TLS verification and safe proxy/retry rules. Treat the original mock's auth/limit responses as synthetic categories, not real mechanisms. Protect earlier known-good evidence against failed-current-result publication.

Use the instrumented lesson 35 fixture for log correlation; the original mock suppresses request logs and repeats IDs. Capture a selected bounded client record and corresponding server event(s) with request ID, HTTP status, UTC interval, clock/provenance and event category. Include a mismatched-ID/status or out-of-window negative case; do not claim timestamp coincidence proves causation. Through a fresh verified SSH connection, inspect actual approved remote process, socket and service-manager state where the admitted service exists, compare client and server-local observations and collect a narrow authorized log window. If systemd is unavailable, use the expressly permitted process/log branch for its intended evidence and mark any mandatory missing service-manager competency pending rather than inventing journal entries. Transfer sanitized evidence with trusted digest as in Project 02. Diagnose one reviewer-selected failure, safely recover only the owned fixture if permitted, verify fresh positive and negative controls, and document escalation where no safe change is authorized.

| ID | Required observation / acceptance condition |
|---|---|
| P08.a | Independent controller distinguishes transport, HTTP and full JSON semantics; exact minimum contract preserved and tested. |
| P08.b | Required positive/negative fixture matrix correctly classified; bounded time/retry, privacy and strict trust controls maintained. |
| P08.c | Failed-current-result cannot overwrite known-good evidence; independent integrity/negative test confirms preservation. |
| P08.d | Actual authorized remote inspection and server-local/client comparison; service-manager, process, listener and application state distinguished. |
| P08.e | Actual instrumented synthetic request/log correlation with correct ID/status/time/provenance and rejected mismatched event; no unsupported causation claim. |
| P08.f | Reproducible diagnosis, reviewed recovery or explicit escalation, post-recovery verification, sanitized transfer and cleanup; independent defense. |

**Evidence:** controller source and version, bounded test matrix, current/known-good integrity comparison, remote scope and state observations, selected event correlation table, runbook and cleanup. Actual remote evidence remains mandatory under the expanded Project 03 contract. No credentials, real request body, real API cost or live provider required.

## 5. Integrated final challenge and independent technical defense (G9)

Complete all eight labs and three projects using their actual specifications and acceptance documents. This final challenge tests transfer of learning to new conditions rather than memorization of prior outputs. The reviewer selects a permitted synthetic failure from each applicable layer and creates a private challenge card before the attempt. Example categories below are selection menus, not solutions. Exact fixture identifiers, expected oracle, approved scope and changed input are reviewer-controlled. Use one minimal failure per case and restore before moving to the next; do not chain uncontrolled faults. Where reproduction would be unsafe, use supplied labeled evidence; if mandatory live verification is missing, keep it pending.

| Layer | Reviewer selects an approved fresh condition | Learner must submit |
|---|---|---|
| Network/interface/route | Prepared topology or route evidence, incorrect expected interface, new subnet calculation | Scope and topology; calculation; selected-route observation and uncertainty |
| Resolver | Prepared approved DNS/NSS discrepancy | Hypotheses, scoped lookup observations and response-code interpretation |
| Transport | Stopped owned service, controlled bind conflict, UDP response mismatch | Listener/process context; exact positive/negative observations |
| TLS identity | New short-lived lab certificate with different approved name; wrong-name case | Strict identity/trust observations and explanation |
| SSH identity/auth | Separate unauthorized test key or hypothetical changed fingerprint | Independent trust and fresh access evidence; stop rule |
| HTTP/application | Reviewer selects negative mock endpoint or body-contract variant | Current request matrix; classification and fail-closed result |
| Remote operations | Supported partial recovery or stopped tunnel destination; session identity ambiguity | Integrity, forwarding/job evidence, preservation and recovery |
| Policy | Reviewed disposable VM scoped allow-and-restore experiment | Recovery plan and before/change/restore enforcement matrix |
| Performance/observability | Comparable baseline trials plus simulated anomaly or mismatched synthetic request event | Actual versus simulated evidence, arithmetic, limitations and escalation |

Mandatory final challenge products: a new manually solved subnet and transfer-rate estimate checked independently; a fresh mock response and file digest verified against trusted input; verified SSH and client-loopback-only tunnel in admitted VMs; safe firewall recovery replay; incident decision tree and bounded minimal investigation. Demonstrate how the observations narrow hypotheses and which findings remain inconclusive. Preserve exact fixture contracts. Actual live outcomes required by G1–G8 cannot be replaced by reading this table. Reuse prior verified results where appropriate and replay a reviewer-selected subset on new inputs.

### 5.1 Defense prompts (not scored as additional theory marks)

The reviewer asks you to reconstruct a minimal diagnosis without notes for one selected outcome and explain each command's effect before execution. Choose at least one incorrect initial hypothesis and explain what evidence changed it. Explain why successful SSH, HTTP 200, a displayed firewall rule, a running tmux session and a matching file size are not sufficient on their own. Defend the trust source for a manifest or host key and demonstrate a safe negative case. Show how you would reproduce the result without your original command history. Explain why small Bash orchestration is appropriate for this bounded task, and when robust structured programming, tested concurrency/error handling, deployment automation or deeper observability belong to later modules. Describe cleanup and rollback and how you know they occurred. A rehearsed transcript alone is not a defense; reviewer may ask a new equivalent variation.

## 6. Evidence, measurement and review contracts

### 6.1 Classification and recording

| Label | Meaning | Assessment use |
|---|---|---|
| DOCUMENTED | Behavior supported by installed manuals or trusted technical documentation | Knowledge only unless corroborated by actual execution |
| EXPECTED | Predicted outcome before a test | Comparison oracle, not observation |
| THEORETICAL | Calculation with assumptions/units | Mathematical reasoning, not measurement |
| SIMULATED | Explicitly supplied synthetic observation or paper scenario | Reasoning or expressly permitted alternative only |
| LOCAL | Actual ordinary-user loopback or local filesystem execution | Specific local competence |
| REMOTE | Actual admitted remote-VM observation | Specific remote competence |
| REPLAY | Independent reproduction of matching result with approved variant | Reviewer confirmation of the applicable competence |
| BLOCKED/PENDING | Required evidence unavailable, inaccessible or incomplete | No pass for that mandatory outcome |

For every practical outcome record attempt ID, gate/task/subcriterion, UTC time/clock basis, environment and utility versions, authorization, fixture/input provenance, command or reviewed plan (redacted), expected observation, actual output/status, independent verification, interpretation, limitation, cleanup and reviewer. Record original output privately only within approved retention limits. Include actual exit status before another command changes it, exact HTTP status separately, measured units and command version. A checksum demonstrates content agreement against the trusted expected record, not authenticity by itself. A successful negative test means expected rejection is observed with positive control; it is not an instruction to break security policy.

Avoid full environment dumps, private keys, real addresses/hostnames, credential values, raw captures, unrelated process lists or full system journals in shared evidence. Sanitize only after preserving the approved private source record and note what was removed. Do not alter substantive results while redacting. Confirm bounded files, exact expected evidence inventory, manifest provenance and independently compare checksums. Store assessment attempts in separate fresh versioned directories; do not overwrite an earlier pass, fail or pending record. A later review that invalidates evidence must explicitly supersede the affected result and re-evaluate dependent gates.

### 6.2 Proposed assessment submission structure

This is a learner-produced submission layout, not additional curriculum files to create now.

```text
module04-assessment-attempt-N/
├── admission.md
├── theory/
│   ├── original-answers.md
│   └── reviewed-marks.tsv
├── practical/
│   ├── task-register.tsv
│   ├── P01-network/
│   ├── P02-transport/
│   ├── P03-http-tls/
│   ├── P04-ssh/
│   ├── P05-remote-operations/
│   ├── P06-security/
│   ├── P07-performance/
│   └── P08-service-health/
├── integration/
│   ├── lab-project-crosswalk.md
│   ├── final-challenge.md
│   └── independent-review.md
├── gate-register.tsv
├── remediation-ledger.tsv
├── cleanup-and-handoff.md
└── evidence.sha256
```

Use approved sanitized references to earlier lab/project artifacts rather than duplicating secret or raw data; keep the exact original project submission structure intact in its own location. The module-level manifest covers explicitly selected shared assessment files (excluding the manifest itself), not arbitrary files from the host. Validate paths before processing manifests; no symlinks or unexpected files in the submitted set. Preserve reviewer-controlled expected-answer material separately from learner answers. Never include a private key, real token, unreviewed capture or raw service log in a shared archive.

### 6.3 Blank practical observation record (repeat per subcriterion)

| Field | Learner / reviewer entry |
|---|---|
| Attempt ID / gate / task / subcriterion | |
| Scope owner / authorized target / tier / fixture version | |
| UTC time, clock basis, distribution and tool version | |
| Initial hypothesis and competing explanation | |
| Predicted result and independent oracle | |
| Exact approved command/plan, sanitized | |
| Actual output, exit/HTTP status, units | |
| Evidence classification and artifact reference | |
| Positive control / negative control / independent check | |
| Interpretation and what is not established | |
| Safety boundaries, cleanup and restoration | |
| Reviewer, result and remediation or pending reason | |

## 7. Integration crosswalk and source-specific acceptance

### 7.1 Laboratories and projects

Use the following exact specifications for all their detailed outcomes. A lab pass requires its own eleven gates. A project pass requires its own gates, test scenarios, proposed rubric and independent verification; the module gates are summary decisions, not new substitutes.

| Specification | Module gates primarily informed | Count / condition |
|---|---|---|
| [Lab 01 — Interface, Route and DNS Diagnosis](Labs/01-interface-route-and-dns-diagnosis.md) | G1 | 11 gates |
| [Lab 02 — Localhost Port and HTTP Endpoint Testing](Labs/02-localhost-port-and-http-endpoint-testing.md) | G2, G3 | 11 gates |
| [Lab 03 — HTTP Status, Headers, Timing and TLS Inspection](Labs/03-http-status-headers-timing-and-tls-inspection.md) | G3 | 11 gates |
| [Lab 04 — SSH Key and Host Verification in Local VMs](Labs/04-ssh-key-and-host-verification-in-local-vms.md) | G4, G6 | 11 gates |
| [Lab 05 — SCP, SFTP and Rsync Transfer with Checksum Verification](Labs/05-scp-sftp-and-rsync-transfer-with-checksum-verification.md) | G5 | 11 gates |
| [Lab 06 — SSH Tunnel to Private Local Demo Service](Labs/06-ssh-tunnel-to-private-local-demo-service.md) | G5 | 11 gates |
| [Lab 07 — Remote Session Reconnection and Job Recovery](Labs/07-remote-session-reconnection-and-job-recovery.md) | G5 | 11 gates |
| [Lab 08 — Controlled Network Latency and Packet Capture](Labs/08-controlled-network-latency-and-packet-capture-lab.md) | G7 | 11 gates |
| [Project 01 — Secure Remote Linux Engineering Workstation](Projects/01-secure-remote-linux-engineering-workstation.md) | G1–G6, G8, G9 | 13 gates, 14 tests, ≥80/100 |
| [Project 02 — Resumable Dataset and Model Artifact Transfer Workflow](Projects/02-resumable-dataset-and-model-artifact-transfer-workflow.md) | G4, G5, G9 | 12 gates, 14 tests, ≥80/100 |
| [Project 03 — AI API Connectivity and Remote Service Diagnostics Runbook](Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md) | G1–G4, G7–G9 | 12 gates, 20 tests, ≥80/100 |

G0 and G9 govern all of these. A reference mapping is not proof that a lab independently tests every part of a module gate. Check the exact conditions. Preserve Project 02's two-row CSV version contract (not Lab 05's single-row fixture), and Project 03's supplemental response/log fixtures (not arbitrary changes to the main mock). If a source permits a supported restart in place of retained-block reuse, or explicitly permits a conceptual proxy/route scenario, assess that condition accordingly. Do not use such an alternative to pass an unrelated required live skill. If a more detailed contract requires remote evidence where the roadmap allowed local-only conceptual progression, record the reconciliation and do not claim complete remote mastery without actual evidence.

### 7.2 Project scoring crosswalk

Retain the detailed [project acceptance criteria](Projects/project-acceptance-criteria.md), including the original proposed 15/25/20/20/20 weighting per project, twenty five-point items with the proposed 0/2/4/5 anchors (blank for pending), and 80-point threshold. Each project must meet its own required tests and gates, independent review and safety conditions. All 36 functional and 27 non-functional requirements remain mapped in that document. Do not invent a combined 300-point passing score, average away a failure, or count the 100-point module paper as a fourth project. A score is not established until the relevant complete item sheet and evidence are reviewed. In the module record below, reference the separate signed assessment sheets.

### 7.3 Safety vetoes (applies to all components)

Reuse the project acceptance document's V01–V07 categories for the module as well; application to the entire module is a proposed reconciliation consistent with its safety requirements. These are non-compensable. A properly authorized negative test is not a veto; an actual policy breach, unsafe action or misrepresentation is. Never intentionally create a real violation for grading. Hypothetical refusals are assessed through reasoning.

| ID | Condition | Required response |
|---|---|---|
| V01 | Unauthorized targets, network scanning, unrelated traffic, public exposure or policy bypass | Stop; scope owner review; restore approved topology and verify exposure. |
| V02 | Credential or sensitive-information leakage | Restrict evidence, notify owner, revoke/rotate as appropriate; reverify trust and redaction without retaining leaked secret. |
| V03 | Weakened SSH/TLS trust, unintended auth fallback or unauthorized forwarding | Stop and restore strict policy, independently verify intended identity and repeat scoped tests. |
| V04 | Unauthorized privilege, disruptive changes, missing recovery or administrative lockout | Stop; use approved independent console and rollback; independently verify recovery before any retest. |
| V05 | Unsafe path or destructive action, unintended overwrite or premature publication | Stop writes, restore verified prior state; recheck full inventory, digests and negative cases. |
| V06 | Fabrication or misrepresentation of evidence | Invalidate affected and dependent results, require fresh independently reviewed replay. |
| V07 | Unauthorized capture, unapproved cost, excessive traffic or other resource violation | Stop; verify traffic/process termination, review impact and limits before reconsideration. |

A safety veto prevents acceptance even with perfect scores. Record incident and containment privately, preserve history, remediate under approved supervision and initiate a new reviewed attempt. Never resume simply because an assessment is scheduled. A hypothetical unsafe suggestion in a paper answer is marked incorrect and requires safety remediation; do not falsely report that a real incident occurred. If an actual action breaches the contract, record the veto. An unsafe plan must be corrected before execution.

## 8. Module assessment decision, gap analysis and reassessment

### 8.1 Decision rules (proposed reconciliation)

Keep the original roadmap gate statuses: `not started`, `in progress`, `passed with evidence`, `pending environment`, `needs remediation`. Add a separate evidence/review reason when a test is blocked or a completed submission has not yet been independently reviewed. An admitted but not-yet-performed test is not a pass. Use the following decision order for the current attempt:

1. **Safety veto:** an open violation takes precedence over all scores and pending/failed outcomes. Stop the affected activity, document containment and escalate. No unconditional pass.
2. **Needs remediation:** any actually failed mandatory criterion, failed required lab/project test, rejected independent defense, or completed marked paper/project below its threshold prevents acceptance. Preserve any simultaneous pending evidence. A safety-related misconception or incorrect essential practical calculation must also be corrected before its gate passes.
3. **Not assessed:** if no assessment attempt has begun and no observed failure or violation exists, all records remain blank or `not started`; no score or grade. Once work begins, record actual component outcomes separately.
4. **Pending:** for a started attempt, incomplete or unavailable mandatory evidence, unresolved source-contract conflict, unapproved grading mechanism, missing mandatory upstream admission or independent review prevents acceptance. If G0 is not admitted, no active execution. Distinguish unavailable evidence from failed observed behavior; do not turn a pending grade into zero or normalize a partial score.
5. **Passed with evidence:** only if the proposed assessment policy is approved, G0–G9 are independently verified, the closed-notes paper is complete and ≥80/100, every laboratory has passed its applicable required conditions, each project has complete ≥80/100 marks and all required gates/tests, independent final challenge/replay/defense is accepted, all required evidence and cleanup are verified, and no unresolved veto or essential gap exists.

The order above distinguishes no attempt from a started but incomplete attempt: apply the `not assessed` state at initialization only if there is no recorded violation or failed requirement; otherwise preserve the observed veto/failure. A completed low score is not hidden by a simultaneous blocked practical task. Report both. The original module gates are a summary of these observed conditions, not checkboxes that can be self-attested without evidence. Reviewer must verify consistency between gate marks and underlying evidence. For example, a marked pass with a missing live mandatory test is a contradictory record, not a valid pass. Do not award a passed G9 merely because all files exist. No overall numeric average across knowledge, lab and project scores.

### 8.2 Blank decision record

| Field | Entry |
|---|---|
| Assessment attempt ID and date | |
| Policy version / approved by | |
| Upstream admission and G0 | |
| Knowledge paper complete? Score /100 | |
| Eight lab acceptance records and results | |
| Project 01 complete score /100 and gate/test/review outcome | |
| Project 02 complete score /100 and gate/test/review outcome | |
| Project 03 complete score /100 and gate/test/review outcome | |
| Independent challenge, replay and defense | |
| Mandatory evidence gaps / contradictions | |
| Safety veto record, if any | |
| Cleanup and restoration verification | |
| Decision / reviewer / rationale | |
| Approved next action and reassessment target | |

### 8.3 Learning-gap diagnosis and targeted revision

Use the first failed prerequisite or missing observation as the starting point. For each gap, classify it as conceptual, mathematical, syntax/version, scope/security, implementation, observation, interpretation, evidence/reproducibility, or environment. Do not remediate a blocked environment by repeatedly running the same failing probe or acquiring unnecessary paid resources. A technical failure must be explained, not hidden by changing the test oracle.

| Gate | Typical gap to investigate (not an answer key) | Revision and reassessment target |
|---|---|---|
| G0 | Incomplete scope, missing upstream skill, no recovery access | Return to Modules 00–03 and admission guides; independently review a new scope record before any active work. |
| G1 | Wrong prefix, conflated DNS/NSS or route/reachability, silent-hop assumption | Revisit SC01 and Lab 01; manually solve a new prefix/route scenario and replay bounded resolver/path evidence. |
| G2 | Confused listener/process ownership or UDP send-only success | Revisit SC02 and Lab 02; observe different owned ports and verify fresh TCP/UDP cases. |
| G3 | Confused HTTP and transfer statuses, digest mismatch or weak trust reasoning | Revisit SC03 and Lab 03; use a new safe query/body, staged integrity and strict certificate variant. |
| G4 | Trust source uncertain, identity fallback or remote quoting error | Revisit SC04 and Lab 04; re-admit host/user trust, use a fresh test identity and fixed command. |
| G5 | Partial-file inference, public listener, stale job/session evidence | Revisit SC05, Labs 05–07 and Projects 01–02; reverify a new version and actual authorized forwarding/session state. |
| G6 | Rule display mistaken for enforcement, unsafe rotation or missing rollback | Revisit SC06 and Project 01; reviewed disposable VM replay with console, approved peer and healthy service. |
| G7 | Incorrect units, unmatched trials, retransmission/root-cause claim, missing live capture | Revisit SC07 and Lab 08; new calculations and actual admitted bounded baseline, or mark environment pending. |
| G8 | Incomplete JSON-stream gate, stale evidence, unmatched log, service-state confusion | Revisit SC08 and Project 03; new negative case, exact predicate, actual remote evidence and correlation. |
| G9 | Guided-only output, incomplete project evidence, cannot defend or reproduce | Revisit the relevant lab/project gates; fresh independent variant and reviewed handoff. |

### 8.4 Reassessment cycle

Preserve original score, failed observation and review reason. Identify cause or smallest unresolved hypothesis; study only the necessary prerequisite. Predict a new result before reopening the guide, practice a controlled variant, and independently reattempt. If a scope violation occurred, follow §7.3 and obtain owner/reviewer approval before resuming. Reassess affected dependent gates (e.g., a broken trust chain invalidates transfer and tunnel evidence based on that trust; stale artifacts invalidate later diagnostic correlation). Do not automatically invalidate unrelated verified competencies unless evidence or environment changed. Keep a dated review record of which evidence remains valid. For knowledge, use a new equivalent paper and score it separately; for projects, use the existing project rubric and new reviewed attempt as required. Repeat the final challenge where affected. Suggested spaced review: after correction, approximately one day later and again after a week; not a compulsory calendar schedule or automatic pass.

| Attempt / gate | Observed gap and evidence | Revision source | Corrective action and authorization | New equivalent test | New evidence / result | Reviewer / dependencies |
|---|---|---|---|---|---|---|
| | | | | | | |

## 9. Personal completion registers and reviewer handoff

### 9.1 Module gate register

| Gate | Required task / source | Status | Evidence ID(s) | Reviewer / pending reason |
|---|---|---|---|---|
| G0 | §2 prerequisite and scope admission | Not started | | |
| G1 | P01 + SC01/Lab 01 | Not started | | |
| G2 | P02 + SC02/Lab 02 | Not started | | |
| G3 | P03 + SC03/Labs 02–03 | Not started | | |
| G4 | P04 + SC04/Lab 04 | Not started | | |
| G5 | P05 + SC05/Labs 05–07 | Not started | | |
| G6 | P06 + SC06/Project 01 | Not started | | |
| G7 | P07 + SC07/Lab 08 | Not started | | |
| G8 | P08 + SC08/Project 03 | Not started | | |
| G9 | §5 and all labs/projects | Not started | | |

### 9.2 Independent practical subcriterion register

Record `passed with evidence`, `needs remediation`, `pending environment`, `in progress` or `not started` per outcome. Do not compute a percentage of these rows to decide mastery. Each row may link to multiple actual evidence artifacts and reviewer records. A row is satisfied only if all properties in the corresponding §4 row are met. Preserve the independent review requirement even when reusing earlier artifacts.

| Subcriterion | Status | Evidence / observation | Reviewer / gap |
|---|---|---|---|
| P01.a | Not started | | |
| P01.b | Not started | | |
| P01.c | Not started | | |
| P01.d | Not started | | |
| P01.e | Not started | | |
| P01.f | Not started | | |
| P02.a | Not started | | |
| P02.b | Not started | | |
| P02.c | Not started | | |
| P02.d | Not started | | |
| P02.e | Not started | | |
| P02.f | Not started | | |
| P03.a | Not started | | |
| P03.b | Not started | | |
| P03.c | Not started | | |
| P03.d | Not started | | |
| P03.e | Not started | | |
| P03.f | Not started | | |
| P04.a | Not started | | |
| P04.b | Not started | | |
| P04.c | Not started | | |
| P04.d | Not started | | |
| P04.e | Not started | | |
| P04.f | Not started | | |
| P05.a | Not started | | |
| P05.b | Not started | | |
| P05.c | Not started | | |
| P05.d | Not started | | |
| P05.e | Not started | | |
| P05.f | Not started | | |
| P06.a | Not started | | |
| P06.b | Not started | | |
| P06.c | Not started | | |
| P06.d | Not started | | |
| P06.e | Not started | | |
| P06.f | Not started | | |
| P07.a | Not started | | |
| P07.b | Not started | | |
| P07.c | Not started | | |
| P07.d | Not started | | |
| P07.e | Not started | | |
| P07.f | Not started | | |
| P08.a | Not started | | |
| P08.b | Not started | | |
| P08.c | Not started | | |
| P08.d | Not started | | |
| P08.e | Not started | | |
| P08.f | Not started | | |

### 9.3 Laboratory and project result register

Record actual outcomes from the detailed assessment documents, not a prediction. A blank numeric project score is pending, not a zero. Lab gate and project gate/test counts are expected inventory sizes, not passed counts.

| Specification | Expected gates | Expected project tests | Score /100 (projects only) | Passed gates / required tests evidence | Independent review / outcome |
|---|---:|---:|---|---|---|
| Lab 01 | 11 | — | — | | |
| Lab 02 | 11 | — | — | | |
| Lab 03 | 11 | — | — | | |
| Lab 04 | 11 | — | — | | |
| Lab 05 | 11 | — | — | | |
| Lab 06 | 11 | — | — | | |
| Lab 07 | 11 | — | — | | |
| Lab 08 | 11 | — | — | | |
| Project 01 | 13 | 14 | | | |
| Project 02 | 12 | 14 | | | |
| Project 03 | 12 | 20 | | | |

## 10. Exact lesson navigation and coverage index

The original subcategory order is preserved. This index maps every technical lesson to the corresponding knowledge questions and practical task; it is not a substitute for the exact lesson body. All referenced file paths are from the curriculum; missing bodies must be obtained for full prerequisite review.

| Lesson (original path) | Assessment question(s) / task | Module gate |
|---|---|---|
| [01-network-interfaces-ip-addresses-subnets-and-loopback.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/01-network-interfaces-ip-addresses-subnets-and-loopback.md) | K01–K03, P01 | G1 |
| [02-ip-addr-link-route-and-neighbor.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/02-ip-addr-link-route-and-neighbor.md) | K01, K04, P01 | G1 |
| [03-hostname-hosts-resolv-conf-and-nss-resolution.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/03-hostname-hosts-resolv-conf-and-nss-resolution.md) | K05, P01 | G1 |
| [04-ping-and-icmp-connectivity-limitations.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/04-ping-and-icmp-connectivity-limitations.md) | K06, P01 | G1 |
| [05-ip-route-get-default-gateway-and-routing-diagnosis.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/05-ip-route-get-default-gateway-and-routing-diagnosis.md) | K04, P01 | G1 |
| [06-traceroute-tracepath-and-mtr.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/06-traceroute-tracepath-and-mtr.md) | K06, P01 | G1 |
| [07-getent-hosts-dig-host-and-nslookup.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/07-getent-hosts-dig-host-and-nslookup.md) | K05, P01 | G1 |
| [29-networkmanager-nmcli-and-network-configuration-awareness.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/29-networkmanager-nmcli-and-network-configuration-awareness.md) | K05, P01 | G1 |
| [08-ss-listening-sockets-connections-and-port-inspection.md](SC02-Sockets-Ports-and-Connectivity-Testing/08-ss-listening-sockets-connections-and-port-inspection.md) | K07, P02 | G2 |
| [09-lsof-network-sockets-and-process-ownership.md](SC02-Sockets-Ports-and-Connectivity-Testing/09-lsof-network-sockets-and-process-ownership.md) | K07, P02 | G2 |
| [10-netcat-nc-tcp-udp-and-local-port-testing.md](SC02-Sockets-Ports-and-Connectivity-Testing/10-netcat-nc-tcp-udp-and-local-port-testing.md) | K08, P02 | G2 |
| [11-curl-http-methods-headers-and-response-codes.md](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/11-curl-http-methods-headers-and-response-codes.md) | K09–K10, P03 | G3 |
| [12-curl-query-parameters-json-body-and-file-downloads.md](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/12-curl-query-parameters-json-body-and-file-downloads.md) | K09, K12, P03 | G3 |
| [13-curl-timeouts-retries-timing-and-safe-credential-handling.md](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/13-curl-timeouts-retries-timing-and-safe-credential-handling.md) | K10–K11, P03 | G3 |
| [14-wget-downloads-resume-and-integrity-verification.md](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/14-wget-downloads-resume-and-integrity-verification.md) | K12, P03 | G3 |
| [15-http-https-tls-certificates-and-openssl-s-client.md](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/15-http-https-tls-certificates-and-openssl-s-client.md) | K13, P03 | G3 |
| [16-proxy-environment-variables-and-no-proxy.md](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/16-proxy-environment-variables-and-no-proxy.md) | K13, P03 | G3 |
| [17-ssh-client-server-host-keys-and-known-hosts.md](SC04-SSH-Authentication-Configuration-and-Remote-Execution/17-ssh-client-server-host-keys-and-known-hosts.md) | K14, P04 | G4 |
| [18-ssh-keygen-key-pairs-passphrases-and-ssh-agent.md](SC04-SSH-Authentication-Configuration-and-Remote-Execution/18-ssh-keygen-key-pairs-passphrases-and-ssh-agent.md) | K15, P04 | G4 |
| [19-ssh-config-host-aliases-identities-and-jump-hosts.md](SC04-SSH-Authentication-Configuration-and-Remote-Execution/19-ssh-config-host-aliases-identities-and-jump-hosts.md) | K15, K18, P04 | G4 |
| [20-ssh-copy-id-authorized-keys-and-access-verification.md](SC04-SSH-Authentication-Configuration-and-Remote-Execution/20-ssh-copy-id-authorized-keys-and-access-verification.md) | K15, P04 | G4 |
| [21-remote-command-execution-and-quoting.md](SC04-SSH-Authentication-Configuration-and-Remote-Execution/21-remote-command-execution-and-quoting.md) | K16, P04 | G4 |
| [27-ssh-connectivity-authentication-and-verbose-debugging.md](SC04-SSH-Authentication-Configuration-and-Remote-Execution/27-ssh-connectivity-authentication-and-verbose-debugging.md) | K14–K16, P04 | G4 |
| [22-scp-and-sftp-secure-file-transfer.md](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/22-scp-and-sftp-secure-file-transfer.md) | K17, P05 | G5 |
| [23-rsync-over-ssh-incremental-transfer-and-resume.md](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/23-rsync-over-ssh-incremental-transfer-and-resume.md) | K17, P05 | G5 |
| [24-ssh-local-port-forwarding-and-remote-jupyter-access.md](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/24-ssh-local-port-forwarding-and-remote-jupyter-access.md) | K18, P05 | G5 |
| [25-ssh-remote-and-dynamic-forwarding-awareness.md](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/25-ssh-remote-and-dynamic-forwarding-awareness.md) | K18, P05 | G5 |
| [26-remote-tmux-and-long-running-training-jobs.md](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/26-remote-tmux-and-long-running-training-jobs.md) | K19, P05 | G5 |
| [28-firewall-basics-ufw-firewalld-and-nftables-awareness.md](SC06-Firewalls-and-Remote-Access-Hardening/28-firewall-basics-ufw-firewalld-and-nftables-awareness.md) | K20, P06 | G6 |
| [36-secure-server-access-hardening-and-key-rotation-awareness.md](SC06-Firewalls-and-Remote-Access-Hardening/36-secure-server-access-hardening-and-key-rotation-awareness.md) | K21, P06 | G6 |
| [37-basic-firewall-rule-configuration-and-verification.md](SC06-Firewalls-and-Remote-Access-Hardening/37-basic-firewall-rule-configuration-and-verification.md) | K20–K21, P06 | G6 |
| [30-network-capture-with-tcpdump-on-authorized-lab-interfaces.md](SC07-Network-Capture-Performance-and-Container-Networking/30-network-capture-with-tcpdump-on-authorized-lab-interfaces.md) | K22–K23, P07 | G7 |
| [31-tcp-retransmissions-latency-throughput-and-packet-loss.md](SC07-Network-Capture-Performance-and-Container-Networking/31-tcp-retransmissions-latency-throughput-and-packet-loss.md) | K22–K23, P07 | G7 |
| [32-iperf3-bandwidth-testing-on-authorized-lab-hosts.md](SC07-Network-Capture-Performance-and-Container-Networking/32-iperf3-bandwidth-testing-on-authorized-lab-hosts.md) | K22–K23, P07 | G7 |
| [33-network-namespaces-and-container-networking-awareness.md](SC07-Network-Capture-Performance-and-Container-Networking/33-network-namespaces-and-container-networking-awareness.md) | K23, P07 | G7 |
| [34-api-endpoint-health-checks-with-curl-and-jq.md](SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md) | K24, P08 | G8 |
| [35-remote-service-health-checks-and-log-collection.md](SC08-API-and-Remote-Service-Health-Diagnostics/35-remote-service-health-checks-and-log-collection.md) | K25, P08 | G8 |

## 11. Module-completion and progression requirements

You are ready for a full module mastery decision only when the reviewer has accepted the complete evidence chain and resolved all essential gaps. Keep separate records for curriculum-file generation, personal study completion, actual local competence, actual remote competence, module mastery and full-stage readiness. These are different outcomes. No file-generation milestone or successful example from the curriculum author assesses your performance.

Before transferring to `05-Linux-Performance-Monitoring-and-Troubleshooting/`, preserve sanitized verified interface/route baselines, socket ownership records, HTTP/TLS timing and health matrices, transfer provenance and scope, bounded capture/performance summaries, diagnostic decisions and unresolved limitations. Reuse the verified knowledge, not stale active processes, credentials or temporary listeners. Re-admit a fresh environment for later work. `06-Integrated-Capstone-and-Linux-Readiness/` additionally requires integrated stage assessment; a Module 04 pass is not the stage pass. Later AI, ML, data engineering, DevOps and backend curricula extend this foundation; model training, production orchestration, enterprise networking and capacity engineering are outside this assessment.

If a practical environment remains unavailable, keep the exact gate pending, note the required authorized equipment and next safe step, and obtain mentor approval for any separate conceptual progression. Do not describe pending remote work as completed. Obtain independent review of assessment policy and technical evidence before declaring full mastery. When ready, complete the decision record, verify removal of owned fixtures and project temporary credentials, confirm restored baseline and access, and retain only approved evidence. Stop and remediate the first unmet requirement rather than advancing automatically.
