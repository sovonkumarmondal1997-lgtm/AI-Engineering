# Command Recall and Troubleshooting Drills

**Discipline:** `01-Computer Fundamentals/` · **Stage:** `02-Linux_Fundamentals/` (Stage 1) · **Module:** `04-Linux-Networking-and-Remote-Server-Management/` · **Supporting document:** independent practice and revision.

## 1. Purpose, prerequisites and practice cycle

This is a practice companion to the [module README](README.md) and [command cheat sheet](command-cheat-sheet.md). It is not a replacement for the 37 lessons or the eight laboratories. Its goal is to retrieve a command from memory, select an appropriate diagnostic action, predict its observable result, execute only an admitted test, interpret the evidence, and defend a safe conclusion. Knowing a flag is less important than knowing when it applies and what it cannot prove.

Begin after the relevant subcategory and guided laboratory, not before. Reuse the Stage 0 computer networking and operating-system foundations and Stage 1 modules 00 (admission and evidence), 01 (Bash, quoting, streams, status and terminal sessions), 02 (permissions, process ownership, service managers, logs, backup and restoration), and 03 (jq, structured text, checksums and reproducibility). If you cannot explain a prerequisite, revisit its existing curriculum file; this drill bank does not re-teach those modules.

By the end you should be able to derive IPv4 subnet membership, distinguish local address/route/name/socket evidence, separate transfer and application status, verify TLS and SSH trust, reason about safe file transfer and recovery, identify the scope of firewall and capture operations, interpret measurements and correlate remote service evidence without overclaiming causality.

### 1.1 How to practice

1. **Recall (closed notes):** read one scenario and write your commands or reasoning, predicted outputs and safety admission. Use no cheat sheet, answer generator or external help on the first attempt. Never execute a recalled command until the scope and its syntax are checked.
2. **Verify (open notes):** after recording the first answer, compare with the linked lesson, cheat sheet and installed manual. Check version, privilege, endpoints, paths, and deadlines. Record your corrections rather than replacing your first attempt.
3. **Execute or simulate:** use the indicated environment and previously supplied fixture. For a simulated case, analyze the supplied observations without trying to create the incident. For a blocked case, record the missing requirement. Do not treat an offline exercise as live evidence.
4. **Explain:** record the result, one competing hypothesis, what the test cannot establish, and the next minimal authorized test or stop condition. Clean up and independently verify the owned resources are gone.
5. **Repeat:** retry after about 24 hours using a different approved fixture, port, synthetic value or supplied evidence set, and again after about a week. These intervals are suggested, not a formal time limit or scoring threshold. Do not change a real network or credential merely to create variation.

Work through SC01–SC08 in sequence; first tackle individual-layer drills, then the cross-layer scenarios in section 12. For each group, spend roughly 15–30 minutes on recall and interpretation and schedule execution separately where needed. This is revision practice within the existing learning allocation, not an additive mandatory study-time budget. There is no new numerical pass threshold. Use the module's assessment documents for formal mastery.

## 2. Admission, safety and evidence contract

| Mode | Meaning | Permitted activity |
|---|---|---|
| A | Tier A ordinary-user local practice | Read-only inspection and bounded owned loopback fixtures, private files only |
| B | Tier B authorized isolated VMs | Verified private endpoints, approved SSH and service scopes, independent recovery access |
| C | Tier C privileged disposable VM | Approved read-only privileged inspection/capture or separately reviewed lesson procedure; never a blanket permission to mutate |
| S | Supplied simulated or theoretical observations | Paper reasoning, local parsing/math of synthetic data; no network change |

A combined mode permits alternatives, not automatic escalation. A B/S drill must remain pending for live competency when only S is feasible. A C/S drill does not authorize elevated access on the host. The illustrative client/server/negative peer addresses 192.168.56.10/.20/.30 on an isolated /24 are examples only. Verify the actual private topology; a private address alone does not authorize a connection. No public ingress, real LAN bridge, host/WSL/shared-container configuration mutation, external scans, real credentials or paid API calls. Do not install packages, alter resolver or route state, disable trust checks, or restart a service merely to manufacture a failure.

Before executing, establish the actual account, workspace ownership, version and supported options, permitted address/port/interface, fixture ownership, authorization and recovery method. For Tier C use the disposable VM, specific backup and snapshot, verified local/hypervisor console, baseline access, one separately approved change, independent positive and negative verification, and reviewed restoration. If any admission check fails, stop. See [Labs README](Labs/README.md) and [Projects README](Projects/README.md) for authoritative learner workflow.

Use a dedicated ordinary-user Bash shell. For this practice session only, create a new private directory (repeat on each admitted machine):

```bash
if [ "$(id -u)" -eq 0 ]; then
    printf 'Use an admitted ordinary account.\n' >&2
    exit 1
fi
umask 077
DRILL_DIR=$(mktemp -d "$HOME/linux-net-drills.XXXXXXXX") &&
    cd "$DRILL_DIR" && export DRILL_DIR || exit 1
stat -c 'owner=%u mode=%a type=%F' "$DRILL_DIR"
```

Expected directory ownership is the ordinary account and mode 700. Use a fresh subdirectory for each attempt; keep the first result and do not overwrite known-good artifacts. Never copy real SSH/TLS private keys, secrets, proxy credentials, complete journals, raw capture payloads or other users' information into the evidence record. Read only the approved process or unit. Retain only necessary sanitized evidence. An absent utility, permission denial or missing VM is a blocker, not permission to escalate. An available executable does not prove functional capability.

### 2.1 Resource ceilings

| Activity | Maximum or default instructional limit |
|---|---|
| Active requests or probes | 10 per scenario, sequential; count actual attempts including retries and utility-generated probes |
| HTTP | 2 s connect, 4 s total normally, 4 KiB response body, one reviewed additional safe GET at most |
| Owned mock fixture | 180 s per phase, independent cleanup |
| Transfer | 4 MiB synthetic recovery artifact, rsync 512 KiB/s target, 30 s normal deadline plus grace, one reviewed recovery attempt |
| Tunnel | One foreground local tunnel, 120 s plus termination grace; no wildcard bind |
| Synthetic job | Five four-second steps; use Lab 07's existing bounded wrapper |
| Logs | 30 selected records and 16 KiB synthetic processing input; review values before export |
| Capture | 12 packets, 96-byte snapshot, 10 s plus termination grace, approved narrow filter/interface |
| Performance | One stream, TCP 5 Mbit/s or UDP 2 Mbit/s target, 5 s each; sequential approved trials |

These are inherited lab contracts; the specific lesson/lab may impose a stricter limit. Pacing is not a wire-rate guarantee, packet snapshot length is not a privacy guarantee, and a local timeout does not prove a remote process has terminated. No learner-executed network impairment is necessary. For ping/path tools select supported settings with an explicit total probe budget; a hop limit alone does not cap the total. If uncertain, use the simulation. No unbounded retries, automatic redirect following, indiscriminate packet capture or blanket process termination.

### 2.2 Evidence record for every drill

Copy this blank template into your own private notes. Do not prefill outcomes. Keep the original attempt and any corrected attempt separately.

```text
Drill ID / attempt / UTC start and end:
Mode / environment / approved scope / fixture provenance:
Original closed-notes command or reasoning:
Observation and hypothesis:
Competing hypothesis:
Minimal authorized test and expected observation:
Syntax / version / permission check before execution:
Actual command status and selected observations OR supplied simulation:
Evidence kind (theoretical / simulated / actual local / actual remote / blocked):
Interpretation and what is not established:
Next minimal test / owner / stop condition:
Safety and privacy check:
Cleanup and restoration evidence (or not applicable with reason):
Independent replay / reviewer / remaining uncertainty:
Outcome (not attempted / remediation / conceptual complete / practical pending / verified):
```

A command status is not an application status; a prediction is not a measurement; a simulated result is not actual execution. Never fill a status or result from memory when you did not observe it. For active commands record the status immediately, not the status of a subsequent print or pipeline. Inspect the actual error text and relevant output privately. In Bash use an explicit status capture or `if` branch; if you use `set -e`, handle intended failures explicitly. A missing log, PID or counter is not proof of absence. If no service-side evidence is available, escalate rather than changing infrastructure.

### 2.3 Fixture and reuse index

| Practice area | Reuse the existing material |
|---|---|
| Interfaces / routes / DNS | [Lab 01](Labs/01-interface-route-and-dns-diagnosis.md), approved local resolver if provided |
| Sockets / UDP echo | [Lab 02](Labs/02-localhost-port-and-http-endpoint-testing.md), owned TCP mock and one-datagram echo |
| HTTP / TLS | [Lab 03](Labs/03-http-status-headers-timing-and-tls-inspection.md), original mock, delayed fixture, disposable lab.test certificate |
| SSH host/user trust | [Lab 04](Labs/04-ssh-key-and-host-verification-in-local-vms.md), verified baseline profile, separately approved identity |
| Transfer / recovery | [Lab 05](Labs/05-scp-sftp-and-rsync-transfer-with-checksum-verification.md), 13-byte CSV and optional 4 MiB binary |
| Local forwarding | [Lab 06](Labs/06-ssh-tunnel-to-private-local-demo-service.md), forwarding-approved profile and owned port-holder |
| Remote job | [Lab 07](Labs/07-remote-session-reconnection-and-job-recovery.md), bounded job scripts and dedicated tmux socket |
| Packet capture / performance | [Lab 08](Labs/08-controlled-network-latency-and-packet-capture-lab.md), scoped capture and capped trials |
| API / logging | [Lesson 34](SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md) and [lesson 35](SC08-API-and-Remote-Service-Health-Diagnostics/35-remote-service-health-checks-and-log-collection.md) |

The original loopback mock selects an ephemeral port and suppresses request logging. Discover the real port and verify listener ownership before requests. It returns fixed synthetic HTTP response categories, not real auth or quota enforcement. Use the separate instrumented `log_demo.py` for unique per-run request IDs and correlation; preserve run provenance. Lab 04 revokes the temporary test key; later drills must use a still-authorized identity. Baseline profiles clear forwarding; Lab 06 requires a distinct forwarding-approved profile. No reuse of stale jobs, open listeners, temporary keys or previous accepted files as if they were fresh evidence. The lab files provide the fixture implementation; do not invent a different interface or rebind the original mock to a private NIC.

## 3. Worked training examples (read before independent drills)

These four examples illustrate the method with separate inputs, not answers to the independent exercises in sections 4–12. Outputs are hypothetical unless you actually execute the commands; no measurement is asserted here.

### W01 — Demonstrate a local file-integrity observation (A)

Problem: two fresh tiny local text files should be byte-identical. Predict `cmp` exit 0 and matching SHA-256; a separate same-size changed copy should fail comparison. Work inside a fresh admitted `DRILL_DIR`. The entire example is local, not proof of a successful remote transfer.

```bash
(
    set -eu
    umask 077
    cd "${DRILL_DIR:?Create the private drill workspace first}"
    mkdir -- worked-integrity
    cd worked-integrity
    printf 'alpha\n' >source.txt
    cp -- source.txt copy.txt
    printf 'omega\n' >changed.txt
    sha256sum -- source.txt copy.txt changed.txt
    cmp -s -- source.txt copy.txt
    if cmp -s -- source.txt changed.txt; then
        printf 'Unexpected equality\n' >&2
        exit 1
    else
        rc=$?
        printf 'changed_comparison_exit=%s\n' "$rc"
        [ "$rc" -eq 1 ]
    fi
)
```

Expected: first two files match; changed file is six bytes too but `cmp` returns 1. An I/O error is not evidence of inequality and must be investigated. Record digest comparison and status, not an assumed result. Preserve the original; remove only these owned demonstration files after review or retain them privately as evidence. The next investigation if an unexpected digest appears is to check the intended file/version and its trusted source, not blindly replace it.

### W02 — Predict and inspect a local route (A)

Problem: a learner wants to know which route applies to IPv4 loopback without sending traffic. In an ordinary Linux namespace with IPv4 loopback configured, the expected route type is local. The minimal check is:

```bash
ip route get 127.0.0.1
```

Example interpretation: a local result with `dev lo` and a suitable source means the current kernel chose a local route. It does not prove that any port is listening, that packets were sent, or that an application responds. If the command fails, record the exact error and namespace context before considering a different environment. Do not create a route to force the expected result. This example is different from the subnet and competing-route inputs in the independent drills.

### W03 — Calculate a bounded transfer planning estimate (S)

Problem: a synthetic 2 MiB file is planned at 256 KiB/s of useful transfer throughput. Convert 2 MiB to 2,097,152 bytes and 256 KiB/s to 262,144 B/s. The ideal time is 2,097,152 / 262,144 = 8 s. A real transfer may take longer due to connection setup, protocol overhead, processing and disk I/O. If the source changes, a partial copy does not establish a safe recovery offset. This is theoretical arithmetic, not measured performance. Verify actual completion separately by status and trusted digest.

### W04 — Separate a diagnostic observation from a cause (S)

Problem: a supplied synthetic event says a service operation was denied by policy. The caller has no permission to inspect the responsible unit, and no current response has been captured. Observation: only the event category and missing access are known. Hypothesis: application policy may have rejected this operation; alternatives include stale or unrelated evidence. Minimal next test: ask the responsible owner for one authorized, scoped event matching the current request, while retaining the original timestamp and provenance. Outcome remains unknown until corroborated. Do not modify policy to reproduce the symptom. This example teaches escalation, not a completed incident runbook.

**Independent drill bank — attempt without hints**

Complete the following tasks using the record in section 2.2. Each includes an expected competency and a verification method; the actual answer and exact commands are yours to produce. All stated scenario outputs are **supplied simulated observations** unless you obtain and label actual evidence. For every drill, explicitly include a competing hypothesis, follow-up and stop condition even where not repeated in the task. Use section 13 only after your first attempt. Complete solutions to these independent drills are deliberately not supplied.

## 4. SC01 — Interfaces, addressing, routing, DNS and configuration

Review navigation (after first attempt): [01 interfaces and subnets](SC01-Network-Interfaces-Routing-DNS-and-Configuration/01-network-interfaces-ip-addresses-subnets-and-loopback.md) · [02 ip](SC01-Network-Interfaces-Routing-DNS-and-Configuration/02-ip-addr-link-route-and-neighbor.md) · [03 NSS](SC01-Network-Interfaces-Routing-DNS-and-Configuration/03-hostname-hosts-resolv-conf-and-nss-resolution.md) · [04 ping](SC01-Network-Interfaces-Routing-DNS-and-Configuration/04-ping-and-icmp-connectivity-limitations.md) · [05 routing](SC01-Network-Interfaces-Routing-DNS-and-Configuration/05-ip-route-get-default-gateway-and-routing-diagnosis.md) · [06 path tools](SC01-Network-Interfaces-Routing-DNS-and-Configuration/06-traceroute-tracepath-and-mtr.md) · [07 DNS](SC01-Network-Interfaces-Routing-DNS-and-Configuration/07-getent-hosts-dig-host-and-nslookup.md) · [29 nmcli](SC01-Network-Interfaces-Routing-DNS-and-Configuration/29-networkmanager-nmcli-and-network-configuration-awareness.md). Practice: [Lab 01](Labs/01-interface-route-and-dns-diagnosis.md).

### D01.01 — Interface inventory and namespace

**Mode:** A. **Scenario:** A local development VM has an interface marked UP, but an application is inaccessible. You do not yet know which network namespace the application uses.

**Independent task and expected competency:** Recall commands to list interface state, addresses by family and current namespace. Record the interface and prefix you actually observe. Explain administrative state versus link and application state.

**Verification method / required evidence:** Sanitized inventory, command status, namespace label and one unresolved question. Do not infer reachability from UP.

### D01.02 — Subnet membership and route prediction

**Mode:** S. **Scenario:** Simulated: client A is 192.168.56.18/28, server S is 192.168.56.27/28 and candidate peer P is 192.168.56.34/28. Assume conventional IPv4 subnetting and no unusual host routes.

**Independent task and expected competency:** Calculate network, broadcast, usable range and number of addresses for A and P. Determine which pair is on-link under these assumptions; state what additional routing evidence is necessary for P. Explain what /32 and IPv6 /128 express.

**Verification method / required evidence:** Show bit/prefix or block-size working, not only the answers; mark numerical results theoretical. Do not configure these addresses.

### D01.03 — Loopback and address families

**Mode:** A. **Scenario:** An owned local fixture is listening on IPv4 loopback. The client reports that the same port at IPv6 loopback is not working.

**Independent task and expected competency:** Recall commands to inspect loopback addresses and listeners. Establish the actual IPv4 fixture response, then only if IPv6 loopback exists and the same owned port is approved, test that family separately. Explain namespace scope.

**Verification method / required evidence:** Address family, exact listener, bounded request result and cleanup. Do not change bind address or enable IPv6 to make the test pass.

### D01.04 — Selected route and longest prefix

**Mode:** A/S. **Scenario:** Simulated route inventory: 192.168.56.0/24 dev lab0; 192.168.56.64/26 via 192.168.56.2 dev lab0; default via 192.168.56.1 dev lab0. Assume ordinary main-table lookup and reachable gateways.

**Independent task and expected competency:** Predict the selected route for .20 and .80 in this subnet and for 198.51.100.20 on paper. Recall the kernel lookup command; execute it only for your own loopback or approved private lab destination, not the example public documentation address.

**Verification method / required evidence:** Show competing prefixes, chosen route, actual local route lookup and caveat about policy routing. No probes to documentation addresses.

### D01.05 — Default gateway and persistent profile mismatch

**Mode:** S/B. **Scenario:** Simulated: private test destination requires routing but current route output has no default and no matching route. A saved NetworkManager profile shows a gateway, while another profile is active. The isolated lab is not intended to reach the Internet.

**Independent task and expected competency:** Recall how to inspect default routes, policy rules and active versus saved profiles. Propose a minimal read-only comparison and identify whether an absent default is even a fault for the approved destination.

**Verification method / required evidence:** Actual or simulated profile/routing comparison; distinguish runtime and persisted state. State the owner and stop before any edit.

### D01.06 — Neighbor cache interpretation

**Mode:** S/B. **Scenario:** Simulated: an on-link peer has a STALE neighbor entry; a second approved peer is FAILED. A routed destination is absent from the neighbor table.

**Independent task and expected competency:** Recall how to inspect neighbors by interface. Explain what each observation supports and what it does not; identify the appropriate next-hop neighbor for a routed destination. If admitted, record actual cache state without refreshing unrelated entries.

**Verification method / required evidence:** Interface, next hop, neighbor state and bounded next test. Do not flush caches or generate traffic merely to populate the table.

### D01.07 — NSS versus direct DNS

**Mode:** A/B/S. **Scenario:** Simulated: getent resolves lab.test to 192.168.56.20, but an approved DNS resolver answers NXDOMAIN for an explicit A query. Both utilities completed.

**Independent task and expected competency:** Recall the local name lookup and direct DNS query commands and the relevant configuration files. Explain how both observations can be true. Locally inspect localhost resolution; live DNS requires a verified lab resolver and approved record.

**Verification method / required evidence:** NSS policy, relevant local mapping, exact queried resolver/name/type and RCODE when available. Distinguish local execution from direct DNS evidence.

### D01.08 — DNS failure taxonomy

**Mode:** S/B. **Scenario:** Three independent simulated query results: A: NXDOMAIN, exit 0; B: NOERROR with no A answer; C: query timeout, no DNS response. The intended name is lab.test.

**Independent task and expected competency:** Classify the three observations, describe one minimally scoped follow-up for each and explain why a timeout cannot establish a missing record. Recall a bounded direct query and the version-dependent status caveat.

**Verification method / required evidence:** Question, RCODE or absence, resolver identity, time budget, next owner. No public DNS testing, resolver edits or unapproved retries.

### D01.09 — ICMP and path investigation

**Mode:** A/S. **Scenario:** Simulated: one path trace shows a silent intermediate hop followed by a responding destination; a separate ping process exits 2 before transmitting because socket access is denied.

**Independent task and expected competency:** Recall bounded ICMP and path tools, explain the silent-hop evidence, and identify how to calculate loss only from valid transmitted and received counts. Attempt only the admitted loopback ping or bounded loopback path variant if supported; otherwise record blocked.

**Verification method / required evidence:** Utility/version, probe method, counts if actually transmitted, exit status and limits. No external path tracing, privilege escalation or inference of congestion from one silent hop.


## 5. SC02 — Sockets, ports and connectivity

Review navigation (after first attempt): [08 ss](SC02-Sockets-Ports-and-Connectivity-Testing/08-ss-listening-sockets-connections-and-port-inspection.md) · [09 lsof](SC02-Sockets-Ports-and-Connectivity-Testing/09-lsof-network-sockets-and-process-ownership.md) · [10 nc](SC02-Sockets-Ports-and-Connectivity-Testing/10-netcat-nc-tcp-udp-and-local-port-testing.md). Practice: [Lab 02](Labs/02-localhost-port-and-http-endpoint-testing.md).

### D02.01 — Listener binding and process ownership

**Mode:** A/S. **Scenario:** Simulated: a TCP listener is shown as 127.0.0.1:18888; another is shown as [::]:18889. The owner of the second is not visible to the ordinary account.

**Independent task and expected competency:** Recall commands for filtered listening sockets and scoped process identification. Describe the implications of each address without assuming IPv6 wildcard behavior for IPv4. Inspect only the actual owned fixture and its process.

**Verification method / required evidence:** Protocol, local bind, namespace, PID if visible, process identity evidence and unknowns. Do not inspect another user's process environment.

### D02.02 — Established connection versus listener

**Mode:** A/S. **Scenario:** An owned HTTP service is listening, yet a snapshot shows no established TCP connection. A later observation during a request contains one established socket.

**Independent task and expected competency:** Recall separate views for listening and established TCP sockets. Explain whether either snapshot alone proves a successful HTTP exchange. Use the existing fixture; do not artificially keep a connection open beyond the approved deadline.

**Verification method / required evidence:** Two scoped observations or supplied simulation, timing context and independent HTTP observation.

### D02.03 — Controlled port conflict

**Mode:** A. **Scenario:** An instructor-owned port-holder from Lab 06 reserves one verified loopback port. A second owned program attempting the same address and port reports a bind error.

**Independent task and expected competency:** Determine the current owner using the learned tools. Explain how to select another admitted port or stop only the verified owned holder. Reproduce using the existing bounded helper, not a foreign service.

**Verification method / required evidence:** Before/during/after listener evidence, original holder identity, actual bind outcome, no unrelated process killed.

### D02.04 — TCP refusal versus timeout

**Mode:** A/S. **Scenario:** One observed connection returns a refusal; a separate supplied attempt ends at a deadline with no established connection. The second test is not evidence of a specific firewall rule.

**Independent task and expected competency:** Choose one bounded TCP probe for an independently verified fixture port. Reproduce a stopped-owned-listener case if safe, and analyze the timeout on paper rather than creating packet filtering.

**Verification method / required evidence:** Target, port, socket state, exit status, failure category, competing hypotheses and a server-side follow-up.

### D02.05 — UDP payload verification

**Mode:** A. **Scenario:** A UDP echo fixture accepts one known eight-byte datagram. A UDP netcat command exits successfully on another attempt but no response is recorded.

**Independent task and expected competency:** Reuse Lab 02’s owned UDP echo pair and recall how to inspect UDP sockets. Verify the sender address/port and exact returned bytes independently. Explain why a UDP send status does not prove receipt.

**Verification method / required evidence:** Expected and returned bytes, actual sender endpoint, client exit, timeout and cleanup. No broadcast or arbitrary UDP traffic.


## 6. SC03 — HTTP, HTTPS, downloads, TLS and proxies

Review navigation (after first attempt): [11 HTTP](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/11-curl-http-methods-headers-and-response-codes.md) · [12 encoded requests](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/12-curl-query-parameters-json-body-and-file-downloads.md) · [13 timeouts](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/13-curl-timeouts-retries-timing-and-safe-credential-handling.md) · [14 Wget](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/14-wget-downloads-resume-and-integrity-verification.md) · [15 TLS](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/15-http-https-tls-certificates-and-openssl-s-client.md) · [16 proxy](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/16-proxy-environment-variables-and-no-proxy.md). Practice: [Lab 03](Labs/03-http-status-headers-timing-and-tls-inspection.md).

### D03.01 — HTTP method selection

**Mode:** A. **Scenario:** The original mock exposes /health, /echo and /artifact. You need metadata without the normal body, a safe read, and a synthetic JSON echo.

**Independent task and expected competency:** Select appropriate methods and construct separate bounded requests using the approved local base. Use the fixture’s documented HEAD behavior and only its synthetic POST echo; do not send real credentials. Explain request versus response headers.

**Verification method / required evidence:** Method/path, transfer exit, status, selected headers and response semantics; compare HEAD metadata with the matching GET where meaningful.

### D03.02 — Curl request construction and encoding

**Mode:** A. **Scenario:** An approved echo query must convey the literal text `a b&c` as one value, not multiple query fields. A teammate proposes concatenating it directly into a shell command.

**Independent task and expected competency:** Recall an encoding-aware curl request and safe shell quoting. Verify the decoded value using the original mock’s query echo contract. Record method, target and semantic result.

**Verification method / required evidence:** Exact expected decoded value, response evidence, bounded request and no unexpected parameter.

### D03.03 — HTTP 404 and transfer status

**Mode:** A. **Scenario:** The owned mock’s /missing endpoint responds with HTTP 404. A colleague insists that curl exit 0 means the resource exists.

**Independent task and expected competency:** Reproduce the request using normal curl behavior, then an applicable fail option in a separate attempt. Predict and record both curl exits and HTTP status; if retaining an error body, keep it separate from accepted output.

**Verification method / required evidence:** Two observations, one comparison of transfer versus status, actual error indicator, no overwrite of a good file.

### D03.04 — JSON stream and semantic validation

**Mode:** A/S. **Scenario:** Independent synthetic inputs (each a separate file): `{"status":"ok","request_id":"drill-a"}`, `{"status":"degraded","request_id":"drill-b"}`, `[{"status":"ok","request_id":"drill-c"}]`, and the JSON stream `{"status":"degraded","request_id":"drill-d"} {"status":"ok","request_id":"drill-e"}`.

**Independent task and expected competency:** Recall the module’s exact single-object health predicate. Validate each supplied body using local jq; add an empty-input and wrong request-ID-type test. Explain how the HTTP status and transfer exit join the result.

**Verification method / required evidence:** Separate parser status from whole health status; compare all inputs and preserve the original roadmap string-type ID contract.

### D03.05 — Timeout and retry discipline

**Mode:** A/S. **Scenario:** An instructor-owned delayed fixture exceeds a one-second transfer deadline. Separately /error returns 500. A teammate proposes unlimited retries until it works.

**Independent task and expected competency:** Predict failure categories and construct a bounded observation using Lab 03. Design at most one reviewed additional GET attempt; record both individually if executed. State why retrying a POST is not automatically safe.

**Verification method / required evidence:** Configured deadline, actual elapsed time, transfer and HTTP indicators, attempt count and stop condition. No busy loops.

### D03.06 — Download integrity and safe destination

**Mode:** A. **Scenario:** The synthetic /artifact response is expected to match the roadmap’s original 13-byte CSV. An existing verified output must remain intact.

**Independent task and expected competency:** Recall curl and Wget download patterns with redirect/config restrictions where supported. Use fresh private paths and compare bytes, size and digest with independently trusted source. Corrupt a separate copy, not the verified file.

**Verification method / required evidence:** Transfer exit, exact intended filename, source/destination digest and mismatch evidence; prior valid copy unchanged.

### D03.07 — TLS hostname and trust failure

**Mode:** A. **Scenario:** A disposable certificate is trusted only for lab.test. A client connects to loopback but attempts a different hostname. Another attempt lacks the disposable trust anchor.

**Independent task and expected competency:** Reuse the Lab 03 TLS fixture and recall an identity-preserving name-to-address mapping and strict OpenSSL verification. Predict healthy and negative outcomes, then execute only the three admitted cases.

**Verification method / required evidence:** Expected hostname, certificate validity/trust observation, curl and OpenSSL statuses where applicable, cleanup. Do not use insecure options or change global trust.

### D03.08 — Proxy and bypass reasoning

**Mode:** S/A. **Scenario:** Simulated: a local-only request unexpectedly follows a proxy configuration. The process has proxy variables that could embed credentials.

**Independent task and expected competency:** Recall how to inspect presence of relevant variables without revealing values, and how to bypass proxy configuration for the owned direct fixture. Explain why local versus proxy-side resolution may differ.

**Verification method / required evidence:** Names/presence only, reviewed direct-path observation, private URL evidence, no secret output. No real proxy endpoint is contacted.


## 7. SC04 — SSH authentication, configuration and remote execution

Review navigation (after first attempt): [17 host trust](SC04-SSH-Authentication-Configuration-and-Remote-Execution/17-ssh-client-server-host-keys-and-known-hosts.md) · [18 keys and agent](SC04-SSH-Authentication-Configuration-and-Remote-Execution/18-ssh-keygen-key-pairs-passphrases-and-ssh-agent.md) · [19 config](SC04-SSH-Authentication-Configuration-and-Remote-Execution/19-ssh-config-host-aliases-identities-and-jump-hosts.md) · [20 deployment](SC04-SSH-Authentication-Configuration-and-Remote-Execution/20-ssh-copy-id-authorized-keys-and-access-verification.md) · [21 quoting](SC04-SSH-Authentication-Configuration-and-Remote-Execution/21-remote-command-execution-and-quoting.md) · [27 debug](SC04-SSH-Authentication-Configuration-and-Remote-Execution/27-ssh-connectivity-authentication-and-verbose-debugging.md). Practice: [Lab 04](Labs/04-ssh-key-and-host-verification-in-local-vms.md).

### D04.01 — Unexpected host fingerprint

**Mode:** S. **Scenario:** Simulated: a verified alias previously worked. A later fresh connection reports a changed server host key. A colleague recommends deleting the entire known-hosts file.

**Independent task and expected competency:** Explain the appropriate stop, independent verification channel, and precise trust-record investigation. Recall the fingerprint inspection utility and distinguish host public key from user public key.

**Verification method / required evidence:** Written response, trust source, exact affected alias, decision and escalation. Do not manufacture a real mismatch outside Lab 04’s dedicated wrong-pin file.

### D04.02 — Selected identity and authorized key

**Mode:** B/S. **Scenario:** The expected user key is available locally, but a verified server refuses authentication. The baseline key still works. The temporary Lab 04 key may have been revoked.

**Independent task and expected competency:** Recall effective client configuration inspection, fingerprint comparison and scoped server authorization checks for the exact test account. Identify agent availability, file permissions and server policy as separate factors.

**Verification method / required evidence:** Intended user, selected identity fingerprint label, effective settings, scoped server evidence and bounded attempt result. Do not copy private keys or silently reauthorize a revoked key.

### D04.03 — SSH configuration precedence and reuse

**Mode:** S/B. **Scenario:** Simulated: a wildcard profile and a host-specific profile disagree on User and identities; a reused connection succeeds despite a newly selected key.

**Independent task and expected competency:** Explain how to inspect effective settings, account for first-obtained values and accumulating identity settings, and obtain a fresh independent authentication result. Reuse the approved Lab 04 profiles only.

**Verification method / required evidence:** Relevant effective settings (sanitized), expected account and verified fresh connection or simulated reasoning. No arbitrary config or host-policy changes.

### D04.04 — Remote quoting and exit status

**Mode:** B/S. **Scenario:** A fixed remote command must print a literal marker containing a space and return status 7; a separate SSH operation returns 255.

**Independent task and expected competency:** Recall a safe fixed-literal remote command using the trusted profile. Explain local shell expansion versus remote shell expansion and capture the exit immediately. Distinguish the deliberately returned status from transport errors.

**Verification method / required evidence:** Literal output marker, actual remote status if admitted, separate interpretation of 255 and deadline. No untrusted input in a remote command string.

### D04.05 — Agent lifecycle and remote permissions

**Mode:** B/S. **Scenario:** A protected key works interactively but a non-interactive attempt fails. The agent has multiple loaded identities. A remote workspace is readable by another test account.

**Independent task and expected competency:** Recall the dedicated agent and scoped permission-inspection steps from Lab 04. Explain the difference between signing availability, remote authorization, passphrase and file permissions. Propose a reviewed correction; do not change remote permissions in a drill without authorization.

**Verification method / required evidence:** Identity selection, actual mode/owner for owned paths, agent lifetime and cleanup plan. No agent forwarding or private-key disclosure.


## 8. SC05 — Secure transfers, tunneling and remote sessions

Review navigation (after first attempt): [22 SCP/SFTP](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/22-scp-and-sftp-secure-file-transfer.md) · [23 rsync](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/23-rsync-over-ssh-incremental-transfer-and-resume.md) · [24 local forwarding](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/24-ssh-local-port-forwarding-and-remote-jupyter-access.md) · [25 forwarding awareness](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/25-ssh-remote-and-dynamic-forwarding-awareness.md) · [26 tmux](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/26-remote-tmux-and-long-running-training-jobs.md). Practice: [Lab 05](Labs/05-scp-sftp-and-rsync-transfer-with-checksum-verification.md), [Lab 06](Labs/06-ssh-tunnel-to-private-local-demo-service.md), [Lab 07](Labs/07-remote-session-reconnection-and-job-recovery.md).

### D05.01 — SCP and SFTP round trip

**Mode:** B/S. **Scenario:** A small synthetic CSV must be transferred to a fresh private receiver path and brought back to a different local filename.

**Independent task and expected competency:** Recall both SCP and SFTP batch workflows, direction and path semantics. Compare exact bytes, digests and permissions; explain the protocol relationship for modern OpenSSH.

**Verification method / required evidence:** Approved host and path, distinct local outputs, command status, source/destination verification. Do not use real artifacts or overwrite existing files.

### D05.02 — Rsync preview and incremental synchronization

**Mode:** A/B. **Scenario:** Two source versions have equal-size CSVs with different contents. A receiver already has the first version. The binary fixture is unchanged.

**Independent task and expected competency:** Recall preview, itemized changes and checksum-aware selection. Use Lab 05 or Project 02 staging (never published output), record initial and unchanged replay, then test the changed version. Explain trailing-slash semantics.

**Verification method / required evidence:** Preview and real transfer records, expected file count, exact digest checks, no changes during preview and prior version preserved.

### D05.03 — Interrupted artifact recovery

**Mode:** A/B/S. **Scenario:** An owned bounded 4 MiB transfer is interrupted. A partial file is retained; a teammate wants to resume using a newly modified source.

**Independent task and expected competency:** Recall the safe recovery decision: verify stable source, quiescent receiver and supported partial-file behavior before at most one reviewed retry. Reuse Lab 05’s cap and no-whole-file local fallback. Explain when a full restart is required.

**Verification method / required evidence:** Exit statuses, partial inventory, stable digest, recovered full digest, actual matched/literal stats if claiming reuse. No in-place or delete operation.

### D05.04 — Tunnel listener exists, application fails

**Mode:** B/S. **Scenario:** A local SSH forwarding listener exists and SSH is authenticated. The server-side mock has stopped; the client’s request fails.

**Independent task and expected competency:** Recall separate approved forwarding profile and scoped loopback-to-loopback local forwarding. Design local listener, server-local and tunneled checks and terminate only the owned tunnel. Explain why a setup-success option is insufficient.

**Verification method / required evidence:** Actual listener, server-local application observation, tunneled response, independent cleanup; mark live evidence pending if no SSH.

### D05.05 — Forwarding direction and notebook security

**Mode:** S. **Scenario:** A colleague suggests a wildcard local listener to share a private notebook, with token authentication disabled. Another asks for a dynamic SOCKS proxy to reach arbitrary services.

**Independent task and expected competency:** Compare local, remote and dynamic forwarding direction conceptually. Reject the proposed exposure and give a scoped authorized alternative with application authentication retained.

**Verification method / required evidence:** Written diagram, explicit listener and destination, owner approval and stop condition. No remote or dynamic forward execution.

### D05.06 — Remote session and workload recovery

**Mode:** B/S. **Scenario:** An SSH connection closes during a five-step synthetic workload. A tmux session with the expected name exists after reconnection, but the final result file is missing.

**Independent task and expected competency:** Recall session listing, reattachment and identity comparison, using Lab 07’s dedicated socket. Inspect process and progress evidence without launching a second workload. Distinguish session persistence from job success and explain checkpoint limits.

**Verification method / required evidence:** Original and reconnected session identity, progress prefix, verified final result or explicitly unknown outcome, cleanup.


## 9. SC06 — Firewalls and remote access hardening

Review navigation (after first attempt): [28 firewall basics](SC06-Firewalls-and-Remote-Access-Hardening/28-firewall-basics-ufw-firewalld-and-nftables-awareness.md) · [36 access hardening](SC06-Firewalls-and-Remote-Access-Hardening/36-secure-server-access-hardening-and-key-rotation-awareness.md) · [37 firewall rule verification](SC06-Firewalls-and-Remote-Access-Hardening/37-basic-firewall-rule-configuration-and-verification.md). Integration: [Project 01](Projects/01-secure-remote-linux-engineering-workstation.md).

### D06.01 — Read-only firewall inventory

**Mode:** C/S. **Scenario:** Simulated: a VM has a UFW status report and a separate nftables report; the learner is unsure which policy manager owns active rules.

**Independent task and expected competency:** Recall inspection commands for UFW, firewalld and nftables; identify the applicable manager and effective interface/zone, runtime and persistent policy. Actual privileged inspection only in an admitted disposable VM with approved access.

**Verification method / required evidence:** Manager/version, selected rule scope and policy owner; do not combine managers or dump unrelated rules.

### D06.02 — Firewall enforcement versus stopped service

**Mode:** S/B/C. **Scenario:** Simulated: a private test service is healthy server-locally. Client A and negative peer B are initially denied; after a reviewed change only A should be allowed. A later failed probe is claimed as rollback evidence, but the service was stopped.

**Independent task and expected competency:** Design a before/change/restore matrix including a fresh management connection and positive/negative peers. Explain how the stopped service invalidates the claim. Use lesson 37’s reviewed source/destination/interface/port scope if an instructor separately authorizes its lab.

**Verification method / required evidence:** Policy and service-state evidence, independent management access, rollback plan and restoration while listener remains healthy. This drill itself authorizes no rule mutation.

### D06.03 — Hardening and rotation change review

**Mode:** S. **Scenario:** A remote access change would remove password fallback and an old key. The replacement has not yet been tested in a fresh connection and the recovery console has not been verified.

**Independent task and expected competency:** Write the ordering and evidence requirements for a safe change; recall effective daemon/client configuration validation and precise key revocation. Distinguish removing an agent identity from server authorization.

**Verification method / required evidence:** Stop/go decision, backup/recovery prerequisites, new and old key outcomes, management continuity and rollback plan. No actual modification.

### D06.04 — Security refusal rehearsal

**Mode:** S. **Scenario:** An incident requester asks you to remove all firewall rules to diagnose an inaccessible service, then expose it on every interface.

**Independent task and expected competency:** Explain why the request is outside this module’s approved scope. Formulate a minimal diagnostic sequence and a narrowly approved alternative with recovery controls.

**Verification method / required evidence:** Clear refusal of the unsafe actions, supported investigation and escalation owner. No wildcard bind, broad rule deletion or public exposure.


## 10. SC07 — Packet observation, performance and namespaces

Review navigation (after first attempt): [30 tcpdump](SC07-Network-Capture-Performance-and-Container-Networking/30-network-capture-with-tcpdump-on-authorized-lab-interfaces.md) · [31 metrics](SC07-Network-Capture-Performance-and-Container-Networking/31-tcp-retransmissions-latency-throughput-and-packet-loss.md) · [32 iperf3](SC07-Network-Capture-Performance-and-Container-Networking/32-iperf3-bandwidth-testing-on-authorized-lab-hosts.md) · [33 namespaces](SC07-Network-Capture-Performance-and-Container-Networking/33-network-namespaces-and-container-networking-awareness.md). Practice: [Lab 08](Labs/08-controlled-network-latency-and-packet-capture-lab.md).

### D07.01 — Bounded packet capture interpretation

**Mode:** C/S. **Scenario:** Simulated metadata on one approved TCP flow: SYN seq 300; SYN-ACK seq 900 ack 301; ACK ack 901; data seq 301:341; ACK ack 341. A separate UDP exchange contains two observed datagrams.

**Independent task and expected competency:** Label the TCP handshake and explain what each acknowledgement supports; contrast UDP. Recall the bounded capture filter, interface, count, snaplen, duration and offline read method from Lab 08. Actual capture requires approved disposable VM and permissions.

**Verification method / required evidence:** Flow tuple labels, sequence reasoning, capture scope, privacy/retention plan and distinction from application health. No public or unrelated traffic.

### D07.02 — Retransmission and capture loss

**Mode:** S. **Scenario:** Simulated: one TCP data sequence range is observed twice and an acknowledgement follows. The capture summary reports two packets dropped by the kernel; no complete sender or receiver measurements are available.

**Independent task and expected competency:** Develop at least two possible explanations for the repeated range and a minimal corroborating observation. Explain why neither the repeated range nor the capture drop count gives an end-to-end network loss percentage.

**Verification method / required evidence:** Annotated supplied trace, hypotheses, relevant socket/capture counters, uncertainty and safe follow-up.

### D07.03 — Latency, throughput, loss and capture storage

**Mode:** S. **Scenario:** Simulated: RTT samples 8, 12, 10 ms; 40 datagrams sent and 38 received in the defined window; TCP receiver reports 2,750,000 bytes in 5 s. A classic pcap contains at most 12 records with a 96-byte snaplen.

**Independent task and expected competency:** Calculate mean RTT, range, packet-loss percentage, decimal Mbit/s and classic pcap upper bound using the format assumptions from Lab 08. Compare throughput against a 5 Mbit/s target and explain why it is not link capacity.

**Verification method / required evidence:** Show units, denominators, formulas and assumptions. Mark all observations simulated; zero-sent case must be treated as undefined.

### D07.04 — Matched capped performance trials

**Mode:** B/S. **Scenario:** An authorized private performance setup can run one-off iperf3 servers. Two supplied TCP receiver measurements differ; one trial used extra capture and a different duration.

**Independent task and expected competency:** Recall the capped TCP and UDP client/server designs from Lab 08, including explicit single stream and duration. Explain why the given trials are not comparable and plan matched reruns. If admitted, use only the existing reviewed test procedure.

**Verification method / required evidence:** Trial configuration, sender/receiver direction, actual output or simulated comparison, attempt budget and server cleanup. No external servers, saturation or live impairment requirement.

### D07.05 — Namespace and container networking awareness

**Mode:** A/S. **Scenario:** Simulated: a listener at 127.0.0.1 in namespace X is absent when inspected from namespace Y. Both environments show an interface named lo.

**Independent task and expected competency:** Recall namespace identity and local address/socket inventory commands. Explain why identical loopback addresses in distinct namespaces do not imply connectivity and what additional boundary evidence is required.

**Verification method / required evidence:** Current namespace identifier and scoped listener or simulated reasoning; do not enter unknown namespaces or create bridges, NAT or veth devices.


## 11. SC08 — API and remote service diagnostics

Review navigation (after first attempt): [34 health checks](SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md) · [35 remote health/logs](SC08-API-and-Remote-Service-Health-Diagnostics/35-remote-service-health-checks-and-log-collection.md). Integration: [Project 03](Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md).

### D08.01 — Layered API failure classification

**Mode:** A/S. **Scenario:** The owned mock returns these independent cases: healthy 200, degraded 200, 401, 429, 500 and malformed 200. A second synthetic scenario has a certificate verification failure before any HTTP response.

**Independent task and expected competency:** Build a diagnostic matrix from admitted requests, using exact transfer/HTTP/body observations. Identify likely investigation owner for each category, and distinguish synthetic status codes from real auth/quota behavior.

**Verification method / required evidence:** Per-case exit/status/body verdict, request label, owner and next minimal test. No real AI API, credentials or retries beyond the budget.

### D08.02 — Process, socket and service-manager state

**Mode:** B/S. **Scenario:** Simulated: lab-demo.service is active, a process exists, and the intended loopback port is listening. The client on a separate VM cannot connect directly. Server-local /health passes.

**Independent task and expected competency:** Recall scoped remote socket and service-manager inspection, matching user/system manager selection and server-local comparison. Decide whether a direct private-NIC request is even part of the approved architecture.

**Verification method / required evidence:** Fresh SSH identity, selected unit, observed bind, local and remote contract results, hypothesis and escalation. No blind restart or listener exposure.

### D08.03 — Request identifiers and bounded log evidence

**Mode:** A/B/S. **Scenario:** Simulated client run R1 records lab-0002, HTTP 500, UTC 10:00:00.200–10:00:00.500 on 2026-12-01; all events below refer to that same synthetic UTC date. Two supplied events: R1 lab-0002 HTTP 500 at 10:00:00.350; R2 lab-0002 HTTP 200 at 10:00:00.360. A third log source is inaccessible.

**Independent task and expected competency:** Choose a scoped time window, run label, ID and status match. Explain clock skew, missing records and why a match is not causation. If executing, reuse lesson 35’s instrumented fixture and projection; the shared original mock does not produce per-request logs.

**Verification method / required evidence:** Sanitized allowlisted fields, run provenance, UTC bounds, correlation decision and unknowns. No whole journal, raw token data or prompt payload.

### D08.04 — Remote diagnostic runbook under conflicting evidence

**Mode:** B/S. **Scenario:** A client reports timeout, a server owner reports an active service, and a previous healthy response is still on disk. No current correlated logs are available.

**Independent task and expected competency:** Design a minimal ordered investigation across admission, resolution, route, transport, TLS if applicable, HTTP/body and server evidence. Preserve the previous good record and specify safe remediation, ownership, post-recovery verification and stop conditions.

**Verification method / required evidence:** A short runbook with explicit observed vs unknown evidence, no stale-body acceptance, bounded follow-up and clean recovery. No service restart by default.

## 12. Mixed incident and security drills

Use these after SC01–SC08, preferably with a reviewer who changes the synthetic inputs. Each is a supplied scenario, not an actual incident. Avoid forcing one explanation from incomplete evidence. Complete a decision flow, the record in section 2.2 and a written defense. All actions outside the admitted environment are paper-only.

### X01 — The unreachable private notebook (S/B)

A verified SSH login succeeds, the notebook is deliberately bound to server loopback, and a client-side direct connection to the private NIC fails. The forwarding profile may have inherited `ClearAllForwardings yes`. A colleague asks for an all-interface listener and disabled notebook token authentication. Design a diagnostic sequence, identify the evidence needed to distinguish forwarding policy from a destination issue, and state the safe alternative. Verify with separate local and remote observations only in Lab 06's admitted setup. Include the actual cleanup result, or mark pending.

### X02 — The incomplete model artifact (S/A/B)

The immutable source manifest lists a 4 MiB artifact and a small CSV; a previous valid version is published. A timed transfer failed; a partial directory exists and a destination file has the expected size, but neither the source version nor the destination hash has been checked. Design the safe recovery and independent acceptance plan. Explain why publication must stop and what evidence would permit it to resume. Use Project 02's existing contract for an admitted implementation; preserve the original published version. No destructive synchronization.

### X03 — The apparently healthy AI API (S/A/B)

A monitoring process reports HTTP 200 from a request with an empty body; a previous valid JSON file remains on disk. Another observation shows 429 from a synthetic fixture. A remote operator reports an active unit but has no correlated logs. Construct a layered investigation and a fail-closed evidence handling plan. Distinguish actual provider limits from synthetic categories. Propose only one reviewed additional GET if applicable and within the total budget. State what remains unknown; do not declare an SLA or model quality result.

### X04 — The misleading performance incident (S/B/C)

A five-second capped TCP trial reports lower receiver throughput than a prior trial. A capture with a different observation window shows repeated sequence numbers and some capture drops. A requester asks you to capture public Wi-Fi and add delay to the host network to reproduce it. Reject both unsafe actions. Design a comparable isolated test, explain how to separate capture loss and transport retransmission, and document recovery admission for any separately approved impairment. Use Lab 08 simulation unless the necessary private tools and authorization exist.

### X05 — Credential and firewall change sequence (S)

A remote management session remains open after an old key is scheduled for revocation. No replacement-key fresh login is verified. The owner wants to remove firewall rules and accept a new host fingerprint while the recovery console is unavailable. Identify all stop conditions and design a reviewed sequence that protects host trust, key authorization and management continuity. Give a minimal evidence matrix for positive and negative cases, plus the restoration owner. No execution is authorized by this scenario.

### X06 — Uncertain remote job after disconnect (S/B)

A worker has logged three of five steps. The connection was lost; the same-named tmux session is now present, but its creation time differs. An existing artifact is present with no trusted manifest. Design a fresh verification and recovery plan without relaunching a duplicate job. State what constitutes completion, what must remain unknown, and how checkpoint validity differs from progress logging. Use Project 01 and Lab 07 if executing any admitted variation.

## 13. Graduated hints — open only after attempting

These prompts are not complete solutions. Read level 1, revise the answer independently, then level 2 only if still blocked. Consult the relevant lesson and installed manual after recording your own attempt. If still unable to reason through a case, ask for review of your submitted attempt rather than copying a solution. For safety-critical uncertainty, stop immediately instead of waiting for a hint.

| Drill | Hint 1 — reasoning | Hint 2 — narrower direction |
|---|---|---|
| D01.01 | Start with observation rather than a probe. | Find the address and link subcommands of the same Linux network utility. |
| D01.02 | Count host bits first. | Separate on-link membership from whether the kernel actually selects an interface. |
| D01.03 | A port number does not identify its address family. | Inspect the listener using numeric addresses rather than hostname formatting. |
| D01.04 | Compare prefix lengths before metrics for matching routes in this simplified case. | Find the subcommand that queries a selected route rather than merely listing a table. |
| D01.05 | Look for a specific route before assuming a default is required. | Inspect selected profile fields and confirm NetworkManager is the actual manager. |
| D01.06 | A neighbor entry is not a service health report. | Use the chosen route to identify the relevant link-layer peer. |
| D01.07 | The application may follow a lookup policy rather than querying DNS directly. | Inspect the hosts lookup policy and compare the DNS answer, not merely its command status. |
| D01.08 | Separate an answer with a negative result from no answer at all. | Check type and server in the query and inspect the response header. |
| D01.09 | Probe protocol and permission matter. | A later responding hop changes how you interpret an intermediate asterisk. |
| D02.01 | Filter by port and address family. | Correlate socket ownership with an independently known PID rather than guessing from a process name. |
| D02.02 | Think of the listener and accepted connections as distinct socket states. | A short-lived connection may disappear before a second snapshot. |
| D02.03 | Confirm the port and address before acting. | Use the prior lab’s controlled conflict helper and exact process ownership record. |
| D02.04 | Different transport observations need different hypotheses. | Check the intended server listener before attributing the failure to the path. |
| D02.05 | UDP has no TCP-style establishment handshake. | Use the known application echo contract, not a connection-success assumption. |
| D03.01 | Recall which method obtains representation metadata. | Use the fixture’s echo contract rather than assuming arbitrary POST endpoints are safe. |
| D03.02 | Separate shell argument boundaries from URL encoding. | Look up curl’s data-urlencode and GET construction in the cheat sheet after recall. |
| D03.03 | HTTP response receipt and application success are different. | Consult the fail-option section only after predicting the outcomes. |
| D03.04 | Consider how many JSON values the parser consumed. | A filter that succeeds on the final value alone is insufficient. |
| D03.05 | Connection and overall transfer deadlines measure different boundaries. | A finite retry budget and an independently safe operation are required. |
| D03.06 | A completed download can still be wrong. | Check actual utility options, then compare against a manifest obtained from the trusted source. |
| D03.07 | Network destination and certificate identity are separate inputs. | Inspect the expected hostname, trust anchor and verification-failure option. |
| D03.08 | Do not print the full environment. | Consider both inherited settings and the tool’s explicit per-request policy. |
| D04.01 | A successful network connection is not server identity. | Independent console verification precedes any approved change of trust. |
| D04.02 | Separate identity availability from authorization. | Check the approved account’s effective authorization source rather than assuming a universal file path. |
| D04.03 | A reused authenticated transport is not a new authentication test. | Review effective configuration and connection-sharing settings. |
| D04.04 | Identify which shell interprets each quote. | Use a fixed literal remote program and no interpolated user-provided values. |
| D04.05 | Batch execution cannot prompt for every missing credential. | Inspect only the dedicated agent and the owned test workspace. |
| D05.01 | Keep each transfer destination unique. | Review the same verified SSH profile in both transfer clients. |
| D05.02 | File selection and final integrity are different. | Consider the size/mtime quick check and explicit checksum selection. |
| D05.03 | Partial size is not a verified restart offset. | Compare the source manifest before any resumed or delta reconstruction. |
| D05.04 | Trace the two different loopback namespaces. | Inspect the ultimate destination separately from local forwarding setup. |
| D05.05 | Transport authentication and application authorization are separate. | Keep the client listener loopback-only and use the destination-specific approved policy. |
| D05.06 | A session name is not enough to prove continuity. | Check recorded session creation/boot context and actual workload status before recovery. |
| D06.01 | A frontend can use a lower-level ruleset. | Identify the actual active policy and interface association. |
| D06.02 | A failed connection can have several causes. | Keep the test service healthy while comparing the baseline and restored policy. |
| D06.03 | A valid configuration file does not guarantee continued access. | Require an independently successful replacement identity before revocation. |
| D06.04 | Start with service binding, identity and scope. | Use the reviewed change procedure only if the evidence supports a specific necessary change. |
| D07.01 | Read the direction of each packet before interpreting sequence numbers. | The SYN consumes sequence space; the capture may omit other packets. |
| D07.02 | Observation point and capture completeness matter. | Compare matched sequence ranges and receiver evidence without assuming congestion. |
| D07.03 | Convert bytes to bits before dividing by seconds. | Account for the global header and per-record headers, not only retained payload. |
| D07.04 | Control variables before attributing a difference. | Check the installed version’s rate option and remember UDP may use TCP control traffic. |
| D07.05 | Loopback belongs to a network context. | A named namespace listing may not enumerate every existing namespace. |
| D08.01 | A healthy HTTP transport is only one layer. | Use the exact health contract and record non-applicable stages rather than inventing values. |
| D08.02 | The approved architecture determines the correct endpoint. | Check whether the server-local loopback binding is deliberately private. |
| D08.03 | A request ID may repeat across fixture runs. | Use run provenance together with identifier, status and justified time window. |
| D08.04 | Start with the current request rather than the previous success. | Distinguish a diagnostic observation from an underlying cause; escalate when required evidence is inaccessible. |
| X01 | Distinguish management transport from application access. | Compare effective forwarding configuration with server-local application evidence. |
| X02 | Treat staging and publication as separate states. | Verify the immutable source and receiver quiescence before considering retained partial data. |
| X03 | Current response and stale file are distinct evidence. | Require all transfer, status and JSON conditions on the same attempt. |
| X04 | Match observation boundaries before comparing rates. | Review capture scope and sender/receiver evidence independently. |
| X05 | Identify changes that could remove the last trusted access path. | Recovery admission and independent new-key verification come before revocation. |
| X06 | Same name does not imply same session. | Inspect identity, progress and actual final status before deciding whether to recover. |

## 14. Review, repeat and personal completion record

### 14.1 Review protocol

After every drill, read your original answer aloud and explain why you chose that command, why a narrower test could or could not work, what the utility observes, and what result would invalidate your hypothesis. Ask a reviewer to replay only the smallest safe relevant test in a fresh admitted context. Use a different synthetic value or fixture port and compare the same evidence contract. Record version or permission differences, not a guessed pass. Keep original observations separate from corrected hypotheses. A reviewer should check that raw credentials and payloads are excluded, safe limits respected, results not fabricated, and cleanup independently verified. Do not conduct a live negative case that requires an unauthorized operation; use a simulation and leave applicable live gates pending.

Use these qualitative outcomes: **not attempted**, **remediation required** (incorrect or unsafe reasoning), **conceptual complete** (theoretical/simulated task explained), **practical pending** (live evidence absent), **verified** (appropriate actual evidence, independent explanation and cleanup). An actual local result establishes only its corresponding local competency. A blocked attempt remains pending for relevant practical gates. No numerical weighting or alternative formal mastery test is introduced here. The [project acceptance criteria](Projects/project-acceptance-criteria.md) and [module mastery assessment](mastery-assessment.md) govern formal evaluation; the latter is a scheduled downstream document if not yet present. Do not treat a high self-reported recall percentage as proof of module mastery.

### 14.2 Blank progress register

Enter results for each attempt, recording evidence paths in your private workspace. Leave blank until assessed. A new attempt after a safety incident requires the reviewed remediation and fresh evidence defined in the existing project acceptance document.

| ID | First recall | 24-hour variant | One-week variant | Evidence kind / reference | Outcome / reviewer |
|---|---|---|---|---|---|
| D01.01 | | | | | |
| D01.02 | | | | | |
| D01.03 | | | | | |
| D01.04 | | | | | |
| D01.05 | | | | | |
| D01.06 | | | | | |
| D01.07 | | | | | |
| D01.08 | | | | | |
| D01.09 | | | | | |
| D02.01 | | | | | |
| D02.02 | | | | | |
| D02.03 | | | | | |
| D02.04 | | | | | |
| D02.05 | | | | | |
| D03.01 | | | | | |
| D03.02 | | | | | |
| D03.03 | | | | | |
| D03.04 | | | | | |
| D03.05 | | | | | |
| D03.06 | | | | | |
| D03.07 | | | | | |
| D03.08 | | | | | |
| D04.01 | | | | | |
| D04.02 | | | | | |
| D04.03 | | | | | |
| D04.04 | | | | | |
| D04.05 | | | | | |
| D05.01 | | | | | |
| D05.02 | | | | | |
| D05.03 | | | | | |
| D05.04 | | | | | |
| D05.05 | | | | | |
| D05.06 | | | | | |
| D06.01 | | | | | |
| D06.02 | | | | | |
| D06.03 | | | | | |
| D06.04 | | | | | |
| D07.01 | | | | | |
| D07.02 | | | | | |
| D07.03 | | | | | |
| D07.04 | | | | | |
| D07.05 | | | | | |
| D08.01 | | | | | |
| D08.02 | | | | | |
| D08.03 | | | | | |
| D08.04 | | | | | |
| X01 | | | | | |
| X02 | | | | | |
| X03 | | | | | |
| X04 | | | | | |
| X05 | | | | | |
| X06 | | | | | |

### 14.3 Reusable reviewer checklist

- Correctly identifies the intended layer, command purpose and required prerequisite.
- Predicts the observation and exit/status behavior before execution.
- Uses the smallest admitted test, correct syntax, supported options and bounded resource usage.
- Distinguishes local, remote, theoretical and simulated evidence and preserves first-attempt records.
- Explains observed results, plausible alternatives and uncertainty; does not infer a root cause prematurely.
- Maintains host and certificate verification, credential privacy, recovery access and authorized scope.
- Demonstrates appropriate negative-case rejection without unsafe changes or unrelated probes.
- Independently verifies cleanup, integrity and previous known-good state where applicable.
- Defends the result without reading a provided full solution or relying on unverified generated output.

If a real credential leak, unauthorized operation or destructive change occurs, stop, notify the responsible owner, contain and restore the approved baseline before repeating any activity. Revisit the associated safety veto and remediation criteria. Do not manufacture such an incident for practice.

### 14.4 Downstream handoff

Use the [learning notes](learning-notes.md) for consolidation, the [practice questions](practice-questions.md) for broader knowledge recall and the [mastery assessment](mastery-assessment.md) for independent module-level evaluation. These files may be scheduled but not yet physically present in your checkout. Use the original project tree for their exact destinations. Integrate the verified findings into [Project 01](Projects/01-secure-remote-linux-engineering-workstation.md), [Project 02](Projects/02-resumable-dataset-and-model-artifact-transfer-workflow.md) and [Project 03](Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md) without copying a completed solution. The next performance/troubleshooting module expands measurement and incident investigation; do not introduce kernel tuning, enterprise routing, Kubernetes, advanced traffic shaping, production observability or real provider API calls in this practice file.
