# Independent laboratory 02 — Independent practice and evidence

| Field | Learning context |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `13-Computer-Networks-and-Internet-Fundamentals/` |
| File | `Labs/02-independent-practice-and-evidence.md` |
| Activity ID | LAB-I |
| Level | Beginner — independent integration of lessons 01–17 |
| Central question | Can I reconstruct a network investigation and defend my conclusions without copying a worked solution? |
| Deliverable | A fresh, redacted evidence dossier with predictions, command/result records, two diagrams, two rate calculations, three failure interpretations and cleanup |

## 1. Mission and learning outcomes

You have studied the networking mechanisms and completed the guided investigation of a localhost request and a permitted public HTTPS request. Now you must demonstrate that the reasoning transfers to a new fixture. Changing a port number alone is not independent practice: you must make predictions, select the appropriate observation tool, recognize what was actually measured, explain competing causes, and leave the environment as you found it.

Imagine that you are a junior AI infrastructure engineer investigating a report that an inference client cannot reach a service. The report does not identify the failing layer. Rather than testing a production endpoint, use an isolated synthetic text resource to separate a listening service, an HTTP resource error and a connection failure. Then compare those observations with an authorized public HTTPS investigation or a clearly identified synthetic substitute.

By completion you should be able to:

- Plan an investigation using the link, Internet, transport and application models rather than trying commands at random.
- Choose a new, permitted high port and a fresh harmless marker; establish the actual IPv4 loopback listening endpoint and its ownership.
- Predict and distinguish a positive HTTP response, a missing-resource response and an attempted connection after confirmed listener removal.
- Explain why the name `localhost` and the literal `127.0.0.1` do not necessarily select the same address family.
- Compare local and remote communication paths, including conditional DNS, routing, NAT, proxy, TLS and transport behavior.
- Calculate payload-per-operation rates from compatible measurements and distinguish those estimates from capacity and wire throughput.
- Classify at least three failure interpretations, identify alternative explanations and select a safe next step.
- Produce a reproducible evidence record, distinguish reused evidence from fresh observations and verify cleanup.

**Independent means you own the predictions and conclusions.** You may consult the command reference in lesson 16 and the safety contract in `README.md` (in this Labs folder). You may use the guided lab to confirm safe syntax, but not to supply your own observed results or copy its explanations. This file is an assignment with constrained operational scaffolding, not a new walkthrough that dictates every conclusion. Complete the planning, observation and analysis sections before reading the self-review guidance in section 10.

## 2. Admission, prerequisites and scope

### 2.1 Prerequisite gate

Read the module `../README.md`, `../learning-notes.md`, all 17 theoretical lessons, `README.md`, and `01-trace-a-localhost-and-public-test-request-guided-lab.md`. Review `../Projects/README.md` and `../Projects/project-acceptance-criteria.md` before formal live activity, as required by the roadmap. If any required file is unavailable, mark the affected gate pending. Do not claim to have reviewed a file merely because its name appears in the tree. Paper preparation can continue before formal live admission.

Your guided lab record (LAB-G) should contain the actual fixture port and marker, the outcome of the local investigation, any authorized public observations, and cleanup status. Resolve any outstanding local safety, ownership, privacy or cleanup problems before another live run. If guided live work is incomplete, do not silently count independent work as completion of the missing guided evidence; consult the relevant admission gate and record the gap.

Answer these five readiness questions in your own words before proceeding:

1. What distinguishes the destination IP address, the transport port and the URL path?
2. Why can the same numeric loopback destination produce HTTP 200, HTTP 404 or no HTTP response depending on service state and resource path?
3. Which evidence would establish a loopback-only listening socket, and which evidence would establish that it belongs to your temporary process?
4. What changes when the target is a hostname on the public Internet rather than a numeric loopback address?
5. Why must the shell exit status, protocol status and evidence origin be recorded separately?

If you cannot defend an answer, revisit lessons 05–07, 09–13, 15–17 as relevant. Record the misconception and correction in your learning journal. Readiness is about safe reasoning, not the ability to remember a particular output string.

### 2.2 Authorization and stop rules

The local and public gates are independent. Use an authorized device, an approved private workspace and existing trusted tools only. No installation, administrator privileges, network configuration changes, firewall changes, proxy reconfiguration, trust-store changes, route modification, DNS override, scanning, packet capture, load testing, credential collection or access to unrelated services is required or permitted by this assignment.

The only local destination for actual HTTP requests is your newly created synthetic IPv4 loopback fixture, bound explicitly to `127.0.0.1` at the selected port. The one controlled negative connection attempt is allowed only after stopping your own fixture and confirming the selected listener is absent. If another process occupies the port, do not contact or terminate it. Do not bind to wildcard addresses, LAN addresses, IPv6 wildcard addresses, forwarded ports or tunnels. A port above 1023 is not necessarily free, permissible or safe. Consult policy and verify scope.

For public work the default decision is **reuse admissible LAB-G evidence**, not a new request. A fresh public run is optional and requires separate authorization; at most one ordinary A-query invocation through the configured resolver and one ordinary bounded GET to `https://example.com/` are permitted. No optional AAAA query is needed for this independent lab. Do not intentionally create public failure traffic. Do not follow redirects or retry to force success. The example domain is a best-effort educational resource, not a production service or a benchmark.

Stop immediately if a safety boundary is uncertain or violated, including unexpected listening scope, unclear process ownership, unintended files in the served folder, credentials or private data in a request, unapproved public egress, TLS verification failure or uncontrolled transfer. Stop only your own activity. Record the observed event, restrict exposure safely, notify the appropriate mentor or administrator if needed, and do not resume until the relevant problem is resolved. A synthetic fallback is not permission to perform a prohibited live operation.

### 2.3 Independent preparation record

Complete the following record privately. Keep the scope decision separate from test results.

| Preparation item | Your status and reason |
|---|---|
| PREP-01 requirements and required documents reviewed | |
| Guided local practice and cleanup verified | |
| Authorized device, workspace, shell and networking context | |
| Existing Python 3, native curl and listener inspection tool | |
| Local loopback proxy-bypass permission for this fixture | |
| New marker, clean fixture and alternate permitted port plan | |
| Procedure to verify own listener and stop own foreground process | |
| Public route: reused, separately authorized new, or U/pending | |
| Private output location and redaction method | |
| Prior live gaps and safe remediation plan | |

Use Ready, Blocked, Pending or Not applicable with a reason. An unavailable prerequisite does not become Ready because a paper exercise is possible. If the public component is blocked, local work may still proceed when separately admitted; full practical verification remains pending if required live public evidence is absent.

## 3. Design the fresh investigation before executing it

### 3.1 Choose a fixture and a port

Create a new synthetic-only served directory and a separate private evidence directory under your authorized workspace. Use new names, not the guided fixture or its body output files. The two directories must be separate siblings or otherwise non-overlapping: evidence must never be under the served root. The served directory should contain only a new ordinary `index.html` file with a short ASCII text marker of your own choosing. Use letters, digits and hyphens; no name, account ID, credential, machine identifier or actual project information. Do not reuse `network-lab-ok` or your prior marker. Record whether the file ends with a newline and the exact byte count. Ensure `missing.txt` does not exist. No symlinks, junctions, mounts, hard-link surprises, hidden private files or unrelated content. Do not serve an existing personal, project, downloads or home directory.

Select a permitted high port different from the actual LAB-G port and from 8765. A locally approved candidate within 49152–65535 is reasonable if policy permits; this range is a service allocation convention, not a guarantee of availability. Do not choose a random existing service or a reserved organizational port. Confirm the candidate's local availability using passive socket-table inspection, including wildcard and IPv6 listeners that may conflict. A preflight check is advisory: a competing process can bind between inspection and startup. Only actual successful bind followed by scope and ownership verification admits the request.

Record the following, using only synthetic identifiers and the port you actually chose:

| Design field | Learner decision |
|---|---|
| LAB-G port (safe numeric value) | |
| LAB-I candidate port P, and why permitted | |
| New marker M (synthetic) | |
| Expected byte length of index.html | |
| Intentional missing path | `/missing.txt` |
| Served root and private evidence location (relative or redacted) | |
| OS/shell and Python interpreter selected | |
| Listener inspection method and ownership check | |
| How to stop own process and verify absence | |

In this file, `PORT` and `<P>` are placeholders, not actual port numbers. Replace them consistently before executing commands. Do not type angle brackets into a shell. Choose one platform branch only. Use the same host and same network namespace for both terminals and the listener inspection. A VM, WSL environment or container may have a different loopback context from the host; do not add forwarding to compensate. If the approved environment cannot meet this condition, leave live work pending.

### 3.2 Prediction ledger

Make the following predictions before the corresponding command. Record the reason and a disconfirming outcome. Do not put predicted values in the actual-results column later. Exact timing values and ephemeral ports cannot be predicted reliably.

| Planned observation | Prediction and reason | What would change my conclusion? |
|---|---|---|
| Local interface and route inspection | | |
| Optional two loopback ICMP requests | | |
| Candidate port before bind | | |
| New listener after bind | | |
| GET existing marker | | |
| GET nonexistent path | | |
| Fresh timed GET | | |
| Own server stopped and listener absent | | |
| One GET after confirmed absence | | |
| Public DNS and HTTPS evidence (reused/new/U) | | |

For public evidence reused from the guided lab, label this as a retrospective interpretation of existing evidence, not a prediction made before that old execution. For a new authorized public run, record predictions before executing it. A useful prediction names a boundary and evidence: e.g., whether an application response is possible, rather than specifying a made-up latency. Decide which output fields are sufficient and what would be irrelevant or sensitive. Save a dated version of the predictions before starting live tests.

## 4. Independent local investigation

The following operational contract specifies the required observations and safe bounds. Select the command from the matrix, fill in your own port and marker, and produce your own interpretation. You are not required to automate these commands or write a network program. Do not combine them into a blind script that advances despite a failed gate.

### 4.1 Tool selection and baseline

Use existing tools and local documentation; missing tools are recorded as U. Check installed versions without network access. Select the matching operating system, and capture the native exit status immediately after each relevant invocation (PowerShell `$LASTEXITCODE`, POSIX `echo $?`). A command that is not installed is not a failed network probe. Do not assume all commands expose an identical exit convention.

| Observation | Windows PowerShell | Linux | macOS (conditional) |
|---|---|---|---|
| Configuration | `ipconfig` | `ip addr show` | `ifconfig` |
| Routes | `route print` | `ip route show` | `netstat -rn` |
| Optional bounded ICMP | `ping -n 2 127.0.0.1` | `ping -c 2 127.0.0.1` | `ping -c 2 127.0.0.1` |
| TCP listeners and ownership | `netstat -ano -p tcp` | `ss -ltn` and, when visible without privilege, `ss -ltnp` | `lsof -nP -iTCP:PORT -sTCP:LISTEN` |
| HTTP client | `curl.exe` | `curl` | `curl` |
| Python version | `py --version` or `python --version` | `python3 --version` | `python3 --version` |

Check local command help, especially macOS variants, before use. Only inspect your own authorized context. For listener checks, inspect the exact candidate port and possible wildcard conflicts; in macOS use a locally supported broader passive listing if needed to establish scope, never a probe. Limited visibility or command failure does not establish absence. `lsof` may return nonzero if nothing matches; distinguish this from insufficient visibility. Use a local approved ownership verification method, without elevating privileges or copying unrelated process details. If you cannot confirm the relevant binding or ownership, stop the fixture and mark the test blocked.

**Task A — establish baseline:** independently select the configuration and route commands, note only the presence/class of an address, prefix and default route (or their absence), and explain why the numeric loopback request does not depend on the ordinary default gateway. Optional ICMP is limited to two echo attempts to the numeric loopback address, if permitted; interrupt if unexpectedly prolonged. Do not infer that a failed or unavailable ping proves that HTTP will fail. Never probe the gateway or external IPs as part of this assignment. Record U where an observation cannot be made and why.

### 4.2 Start the new fixture and establish ownership

**Task B — establish service state:** verify the chosen port is admissible, then in terminal A change into your own newly created served directory. Check the actual working directory (`pwd` or `Get-Location`) and contents before serving; do not proceed from an uncertain directory. Use the installed Python 3 interpreter and keep the server in the foreground so you can stop it yourself. Substitute your actual approved port for `PORT` in exactly one applicable command.

```bash
python3 -m http.server PORT --bind 127.0.0.1
```

```powershell
py -3 -m http.server PORT --bind 127.0.0.1
```

If using an existing trusted `python` command verified as Python 3, substitute it for the interpreter portion. Do not accept an installation prompt. Python's simple HTTP server serves files from its working directory by default; a directory boundary is not a sandbox against links, and this tool is not production-ready. Ensure the new fixture contains only the intended synthetic file. Do not launch multiple servers for the exercise.

In terminal B, outside the served directory, verify actual listener state and local address using the selected inspection command. Correlate the listener with your own foreground process using PID/ownership information where available, and the recorded start and subsequent server log. Startup text alone is not enough to prove actual bind scope. Stop if the listening endpoint is not exactly IPv4 loopback and your chosen port, if an unexpected wildcard or conflicting service appears, or if ownership is uncertain. An address-in-use error is a valid observed result: do not contact the existing service or kill it. If no activity was exposed, choose another permitted unused port only after updating your plan and rechecking the gate, not by scanning a range.

Independently answer: what distinguishes a listening endpoint from an accepted client connection? Why can several clients use the same server port without sharing the same connection tuple? What did your listener tool actually show, and what did you only infer?

### 4.3 Request contract and three outcomes

**Task C — compare success and missing resource:** run one GET to the known existing file and one GET to the known missing file. Use the local contract below and substitute your actual port. In Windows PowerShell use `curl.exe`; in POSIX shells use `curl`. `--disable` must be first to ignore personal curl configuration for this synthetic local exercise. `--noproxy '*'` is admitted only for this numeric-loopback fixture; if policy does not permit it, stop. No public invocation may use these overrides. The request has no credentials, uploads, redirects or retries. The connect timeout is three seconds and total time limit ten seconds.

```bash
curl --disable --noproxy '*' --connect-timeout 3 --max-time 10 --include http://127.0.0.1:PORT/index.html
```

```bash
curl --disable --noproxy '*' --connect-timeout 3 --max-time 10 --include http://127.0.0.1:PORT/missing.txt
```

Capture actual HTTP status, exact marker match for the first request, native exit status and sanitized server log correlation. Do not assume successful transfer means desired application outcome. There is no `--fail` option in these commands, so a complete HTTP error response can yield exit status 0. Do not add it, because the distinction is part of the exercise. If an unexpected body or service is returned, stop rather than exploring it. No other paths, ports or hosts may be tested.

**Task D — measure a fresh GET:** choose a new unused private output filename in terminal B. Use the command below once and record both cumulative timing fields and downloaded byte count (`size_download`). The `--output` path must be outside the served root and must not overwrite anything unrelated. Compare the saved body with your own expected marker and byte count using a safe plain-text view. Do not treat a partial download as a successful body match.

```bash
curl --disable --noproxy '*' --connect-timeout 3 --max-time 10 --silent --show-error --output independent-local-body.txt --write-out 'status=%{http_code} dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} first_byte=%{time_starttransfer} total=%{time_total} bytes=%{size_download}\n' http://127.0.0.1:PORT/index.html
```

Capture exit status immediately. Record units: these time fields are cumulative seconds, and `size_download` is downloaded body data reported by curl, not total wire bytes. Numeric IPv4 loopback requires no normal hostname lookup and plain HTTP has no TLS phase. Do not call a nonzero name lookup timing a measured DNS exchange. Use the measured values in section 7, subject to its assumptions.

**Task E — remove service state, then compare:** stop your own foreground server using Ctrl+C in terminal A. Inspect the selected port again in the same networking context. Ensure that the specific listener is absent and no other process has taken its place. An established or TIME_WAIT row is not itself a listening socket. If absence or ownership cannot be established, do not attempt the negative GET; record U and remediate safely. If another process is present, do not probe it. Only if the selected port is confirmed free of listeners and the local policy permits, make one further GET to the exact former fixture URL:

```bash
curl --disable --noproxy '*' --connect-timeout 3 --max-time 10 --include http://127.0.0.1:PORT/index.html
```

Capture the actual error and status separately, then compare with the missing-file response. A connection failure is expected in this controlled setup, commonly exit 7, but the exact outcome can vary. An unexpected HTTP response is a stop condition, not permission to inspect a different service. The race between an absence check and a subsequent request cannot be completely eliminated; stop on unexpected behavior, and never claim no other process could have bound later.

### 4.4 Address-family reasoning — without unrelated probes

**Task F — explain `localhost`:** review your prior own local resolution evidence if available, or use the supplied synthetic card: a local name-resolution API returns both `::1` and `127.0.0.1` for `localhost`, with `::1` listed first. No additional live name query is required, and never send a public DNS query for this purpose. If no actual local resolution observation exists, mark the family ordering U and the supplied card S. Do not imply the card describes your OS.

Explain why a client that selects only `::1` may not reach a server listening only on `127.0.0.1`, why a client that tries IPv4 as well may succeed, and why the numeric URL avoids name and address-family selection ambiguity. Actual ordering and fallback depend on the application and environment. Do not try the name against unrelated ports, launch an IPv6 server, edit the hosts file or change DNS settings. You are demonstrating reasoning from an explicit bind, not testing every possible client path.

## 5. Public evidence: choose one branch

### 5.1 Branch R — reuse the guided evidence (default)

Retrieve your actual, admissible LAB-G DNS and HTTPS records. Preserve original IDs `LAB-G-11` and `LAB-G-12` (or the exact IDs in your own journal if sub-records were used), date, evidence labels, command scope, and whether the operation was actually performed. Add a new LAB-I analysis record pointing to those original records. An O record reused from LAB-G is still an old observation, not a fresh LAB-I measurement. If you only have supplied synthetic values, they remain S. If the prior public component was U, record it as U and use the paper branch; do not upgrade it by relabeling.

Independently interpret the recorded DNS result and the HTTPS transfer status, including proxy/transport limitations and whether a response body was complete. You need not and must not rerun the public requests merely to create new evidence. If prior timing fields are insufficient for a rate calculation, use the synthetic worksheet in section 8 and identify it as S; no repeat request is required.

### 5.2 Branch N — separately authorized new run (optional)

Only choose this branch if you have explicit permission for a fresh run in the current environment, and the public gate in `README.md` is fully satisfied. The public budget is at most one ordinary A-query invocation and one ordinary HTTPS GET, not one of each per tool. No optional AAAA, no retries, no deliberate failure scenarios. One tool invocation can involve more than one underlying exchange; the restriction does not claim exactly one DNS packet or one TCP attempt. A denial or uncertainty about scope stops the public activity. Use the configured resolver and approved egress/trust policy. No credentials, private headers, cookies, client certificates that require unauthorized identity disclosure, uploads, alternative URLs, redirects, explicit retry configuration or special routing. If required organizational proxy authentication conflicts with the assignment, leave it pending or obtain an approved equivalent within the same scope; do not bypass.

Before any public operation, privately establish that default tool configuration will not introduce extra destinations or unsafe behavior. Do not publish configuration contents or inspect unrelated files. If you cannot verify the scope, mark U. Check installed DNS utility options for absolute-name handling, record-type selection and time/attempt limits. Use exactly one locally supported and authorized command. The absolute name examples below avoid search-suffix expansion when supported and within authorization:

```bash
dig +time=2 +tries=1 +nosearch example.com. A
```

```text
nslookup -type=A -nosearch example.com.
```

Use the appropriate installed utility, not both. Confirm `nslookup` accepts the type and search-control options in your version; if it cannot reliably select A within scope, mark the fresh DNS component pending. Do not specify a DNS server. If the tool lacks an overall deadline, interrupt after a reasonable short wait (about 15 seconds). Do not confuse a tool timeout, an answer without an A record, NXDOMAIN, SERVFAIL or REFUSED. Do not force a particular address or TTL. Preserve only record type/category, minimal answer information and native exit status. Use the name in the HTTPS URL, not an IP from the lookup. If a query fails because access is denied or authorization uncertain, stop. If a normal admitted query fails for another reason, a single GET remains conditional on the still-valid public gate (an approved proxy or cached application resolution can differ from direct DNS).

Before the GET, confirm the current curl version and options. Use a new private output path. `--max-filesize 65536` sets a 64 KiB download limit; versions earlier than 8.4.0 do not enforce this option for unknown-size transfers. Later versions can abort when the threshold is reached during transfer, but this is not an exact cap on every network byte, buffer or underlying exchange. If the authorization requires a cap your installed client cannot satisfy, leave it pending. Do not add a HEAD request or weaken controls to compensate.

```bash
curl --connect-timeout 5 --max-time 15 --max-filesize 65536 --silent --show-error --output independent-public-body.txt --write-out 'status=%{http_code} dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} first_byte=%{time_starttransfer} total=%{time_total} bytes=%{size_download}\n' https://example.com/
```

Use `curl.exe` on Windows PowerShell. Preserve approved existing proxy and trust configuration. Do not use `--disable`, `--noproxy`, `-k`, `--insecure`, `-L`, custom resolver overrides or retries in the public command. No credentials or sensitive logging. This is one ordinary GET, without a body. Capture native exit status and actual HTTP status separately. Do not follow a redirect; stop on a certificate error without bypassing verification. Do not render or execute the saved public body; it is external untrusted content. Keep only minimal redacted metadata and remove your own temporary output safely. A valid authorized failure is evidence; no particular HTTP status is guaranteed.

### 5.3 Branch S/U — paper fallback

If the public evidence is missing or inadmissible, mark live public verification pending, then complete the remote diagram, rate calculation and failure cards using section 8. Do the same for any blocked local observations, while identifying the specific live local requirements still missing. Paper reasoning is useful progress but not a live test, and cannot satisfy mandatory live execution or cleanup evidence. If you did not create a live fixture, cleanup is U/not applicable for that run, not a verified stop.

## 6. Draw and defend two layer diagrams

Create your own diagrams from a blank page, not from the guided diagram. Each diagram must identify the application, transport, Internet and link layer where applicable; the source/destination endpoints at the level you can safely describe; and the boundary between observations, inferred mechanisms and unknown details. Use safe synthetic labels for actual interface or endpoint identities. Mark any substituted prefix as illustrative rather than your real route. The following incomplete scaffolds are for organizing your explanation, not completed diagrams.

```text
LOCAL — within one approved networking context
  [client application: _______]       [server application: _______]
            |                                      ^
  [transport endpoint: _______]        [listener: _______]
            |                                      ^
  [Internet layer: _________]  --->  [local delivery: _________]
  [physical link / gateway needed? ___________________________]
  O / I / S / U labels and corresponding observation IDs: ______
```

```text
REMOTE — logical model, not a discovered topology
  [client] --> [name-resolution path if needed: __________]
       |
  [transport/secure session: __________]
       |
  [local route / interface: __________] --> [next hop if needed]
       --> [intermediaries: possible _________ / unknown _________]
       --> [verified HTTPS endpoint or intermediary: __________]
  Response direction: __________
  O / I / S / U labels and corresponding observation IDs: ______
```

Your local diagram should show the actual selected numeric endpoint, the application resource, the kernel's local delivery boundary, and no requirement for an ordinary external DNS query, LAN transmission, NAT or default gateway. Mark the client ephemeral port U if it was not observed. A loopback network interface is a logical abstraction, not a physical Ethernet wire. The listener observation and HTTP status are O if measured; the modeled TCP handshake and kernel delivery sequence are I, not a packet capture. No TLS phase is applicable to this plain HTTP fixture.

Your remote diagram should distinguish the separate DNS query from the application request, and show a conditional route, next hop, external networks, possible NAT and proxy, verified TLS endpoint and response. Do not assert a specific router count, remote origin process, NAT mapping, physical path, DNS cache hit, TLS termination location or HTTP version without evidence. For a typical direct HTTPS-over-TCP exchange, label TCP and TLS as modeled mechanisms unless directly established by admissible evidence. If an approved proxy is involved, the connection may be to the proxy; HTTP/3 uses QUIC over UDP rather than a TCP connection. Keep unknown segments unknown. Do not use traceroute or new public probes to fill in the drawing.

Write a 4–6 sentence explanation for each diagram: what starts the operation, what determines the destination, what establishes or protects communication, what constitutes the response, and what your evidence cannot prove. Include the distinction between DNS success and HTTP success and between a listening port and a ready AI inference application. Draw a trust boundary around any hypothetical TLS termination point; avoid claiming that the client-side secure session guarantees encryption across every backend hop.

## 7. Calculate and interpret two rates

### 7.1 Measurement method

Use the recorded local timed GET and the admissible public transfer record (or the synthetic substitute in section 8). Calculate one payload-per-operation rate for each path. Use downloaded body bytes only if the transfer completed and the quantity is established by evidence. A failed transfer with a partial body is not a comparable completed-operation sample. A zero duration at the tool's displayed precision makes division undefined or uninformative; do not invent more precision. If the required measurement is unavailable, state U and perform the corresponding paper calculation, clearly marked S.

For body size B bytes and total operation duration T seconds, with T > 0:

- Payload per operation time in B/s = B / T.
- Payload per operation time in bit/s = 8 × B / T.
- Decimal Mb/s = (8 × B / T) / 1,000,000.
- 1 ms = 0.001 s; 1 KiB = 1,024 bytes; 1 MB = 1,000,000 bytes.

Use the total operation time consistently for both required rates. This denominator includes any setup and response waiting captured by the client, not just the period of body delivery. These are useful per-operation payload rates, not measured link bandwidth, wire throughput, TCP capacity, or a WAN speed test. The denominator is especially important for tiny files because fixed overhead and timer resolution can dominate. One sample on each path does not support a causal performance comparison.

For an additional timing interpretation, if a fresh direct successful exchange has the relevant phases in order, estimate elapsed intervals from the cumulative fields. Name lookup completion to connection completion is `connect - dns`; connection to secure negotiation completion is `tls - connect` for an applicable direct TLS-over-TCP path; first byte to completion is `total - first_byte`. For plain HTTP omit TLS; the connection to first-byte interval is `first_byte - connect`. These intervals include client and path effects; the first-byte wait is not a direct server CPU measurement. A transfer using a proxy, reused session, different transport or failed phase may not permit the same simple decomposition. A zero field can indicate an absent or incomplete phase. Do not subtract a nonapplicable TLS field from a local HTTP timing.

### 7.2 Blank calculation worksheet

| Input or result | Calculation 1 — local | Calculation 2 — public or synthetic substitute |
|---|---|---|
| Observation ID and origin (O reused/new, S or U) | | |
| Completed response and body-size evidence | | |
| B in bytes | | |
| T in seconds | | |
| Formula and substitution for B/s | | |
| Result in B/s | | |
| Conversion to decimal Mb/s | | |
| Derived evidence type (I or S) | | |
| Assumptions, precision and limitation | | |

For both calculations, show the arithmetic rather than only the answer. Use a calculator locally if desired. If you substitute synthetic values for one missing measurement, do not combine a synthetic body size with an actual elapsed time and label the result observed. A calculation based on actual measurements is I linked to O; a calculation from a fully synthetic row is S. Round only at the end, using precision appropriate to the inputs.

Answer independently:

1. Why might the shorter local operation have a lower payload-per-operation rate than a public transfer with a much larger body?
2. What would change if you divided by only the post-first-byte interval rather than total time?
3. What additional evidence would you need to attribute the difference to the network rather than the application, proxy or local scheduler? Describe it hypothetically; do not generate more traffic.

## 8. Independent synthetic challenge and fallback dataset

The values in this section are new, invented educational examples, not measured results. They intentionally differ from the guided dataset. They are not targets for live execution. Use them for missing observations and for the required paper-only public error analysis. Complete the calculations and interpretations before consulting section 10.

### 8.1 Synthetic fixture and baseline

Suppose an authorized learning context has the following fictional state. The example network is not a recommendation for changing your configuration. The marker contains 19 ASCII bytes, with no newline. Port 53127 is a hypothetical alternate port, not an instruction to choose it or a claim that it is unused on your device.

| S — field | Supplied value |
|---|---|
| Fictional interface IPv4 address | `192.0.2.42/24` |
| Fictional connected network | `192.0.2.0/24` |
| Fictional default route | `0.0.0.0/0 via 192.0.2.1` |
| Fixture listening endpoint | `127.0.0.1:53127`, TCP LISTEN |
| Existing resource and marker | `/index.html`, `independent-lab-xyz` |
| Deliberately absent resource | `/missing.txt` |
| Local name-resolution card | `::1`, `127.0.0.1` (in this order) |
| Optional ICMP card | 2 sent, 2 received, RTTs 0.4 ms and 0.6 ms |

Explain the connected prefix, the difference between the route to a remote destination and local loopback delivery, and the consequence of selecting `::1` for an IPv4-only listener. If local ICMP evidence is unavailable, calculate the synthetic loss percentage and arithmetic mean RTT; do not label them observed. A successful synthetic ICMP reply does not prove a listener exists. The documentation addresses in these cards are fictional and must not be contacted.

### 8.2 Synthetic transfer records

Time columns are cumulative seconds from each operation's start. A dash denotes a phase or field not available in this fictional record, not a measured zero. The local success and remote success rows are deliberately complete, fresh direct transfers for the calculation task. All values and outcomes in this table are S.

| Case | DNS | Connect | TLS | First byte | Total | Body bytes | HTTP | Exit |
|---|---:|---:|---:|---:|---:|---:|---|---:|
| S-L1 existing file | N/A | 0.002 | N/A | 0.005 | 0.008 | 19 | 200 | 0 |
| S-L2 missing file | N/A | 0.002 | N/A | 0.006 | 0.009 | 320 | 404 | 0 |
| S-L3 stopped fixture | N/A | — | N/A | — | 0.003 | 0 | None | 7 |
| S-R1 public success | 0.018 | 0.062 | 0.111 | 0.185 | 0.240 | 1536 | 200 | 0 |

For S-L1 and S-R1, calculate the two required rates, then compute the applicable elapsed timing intervals. State whether each operation was an HTTP success, a completed transfer, or a connection failure. The error page in S-L2 is a fictional 320-byte response, not the expected size of any particular Python version. The remote case is a hypothetical direct HTTPS-over-TCP path without a proxy, retries or reuse. Those assumptions are supplied only to make subtraction meaningful. Do not assume the actual authorized public path has those properties.

### 8.3 Public failure cards — paper only

Never reproduce these failures on a public endpoint. They are hypothetical records for diagnosis and may be analyzed even if public access is prohibited. Choose at least three distinct failure interpretations in your final dossier, spanning a local missing path, a stopped-listener connection failure, and at least one public failure class. Analyze all of the following cards in the paper exercise so you can defend the distinctions. Do not run commands against the fictional names or addresses in any card.

| Card | Supplied evidence (all S) | Your diagnostic question |
|---|---|---|
| F1 — resolution | A lookup times out; a separate hypothetical direct curl run has no HTTP status and exit 6 | What is established about resolution, and what could explain it? |
| F2 — connection | DNS returns an A record; direct connection attempt ends with exit 7 and no HTTP status | Which boundary failed, and does DNS success prove port reachability? |
| F3 — TLS | Connection established; curl reports exit 60, no HTTP response | Which verification boundary needs investigation, and why is bypass unsafe? |
| F4 — operation timeout | Curl reports exit 28; no usable completion record | Can you establish whether an application processed the request? |
| F5 — application response | Verified HTTPS transfer returns HTTP 503 with exit 0 | Why is this not the same as a connection failure? |
| F6 — missing record | DNS response NOERROR, zero requested A answers | Why is this not necessarily NXDOMAIN, and what remains unknown? |
| F7 — partial transfer | HTTP 200 received, exit 28, 200 of an expected 800 body bytes saved | Why are a successful status and a complete response different? |

For each card, write (a) the evidence and its type, (b) the narrowest justified failure boundary or classification, (c) at least one alternative explanation, (d) qualitative confidence and why, and (e) the next safe action under this assignment. A hypothetical follow-up in a production setting may be described, but it must not be executed as a new public diagnostic. The safe action in this lab can simply be to stop, retain sanitized evidence and request authorized review. Do not treat a failure code as a unique root-cause label.

## 9. Evidence dossier, cleanup and remediation

### 9.1 Submission structure and evidence lineage

Use the existing private learning journal (`../learning-notes.md`, activity LAB-I) and private notes area. This assignment does not add required files to the curriculum project tree. A single private Markdown record or equivalent existing note is sufficient. Include a redacted shareable view only when needed. Record the date, timezone, environment/shell and relevant installed tool versions without device/account identifiers. Record authorization scope, actual local candidate port and marker, predictions as recorded before execution, and which public branch was selected.

Evidence types:

| Type | Meaning and handling |
|---|---|
| O — Observed | Direct result from your authorized run; keep actual output category and source ID. Prior O evidence may be reused but must retain original ID and date. |
| I — Inferred | Interpretation, calculated estimate or modeled mechanism linked to supporting records; qualify confidence. |
| S — Synthetic | Supplied or invented paper scenario; never describe it as executed. |
| U — Unavailable | Missing, blocked, unknown or not applicable; record the reason and whether live remediation is required. |

A prediction is a hypothesis, not one of the actual observation records. Mark each individual statement when a record mixes O and I. An actual command failure is O for what the tool reported; its underlying cause can still be I or U. A supplied author demonstration is not learner-observed evidence. Do not reuse LAB-G local measurements as the independent run. The only permitted reuse of live request evidence in this assignment is the admissible guided public record (and any separately labeled earlier context such as localhost resolution; this is not a substitute for fresh local fixture observations).

### 9.2 Command/result table template

The roadmap requires at least six meaningful observations, including explicit blocked/not-applicable labels where relevant. Use the following recommended index to cover the full investigation; add records or sub-IDs if needed. The rows are prompts, not prefilled results. Do not compress several independent observations into a vague “network works” statement. Do not count placeholders as completed evidence. For each actual command keep its exit status and protocol output category separate, and capture the exit status immediately. For a manual procedure, mark native exit status N/A rather than inventing one.

| ID | Command/procedure and scope | Predicted result | Actual/result and exit | Type/origin | Alternative and confidence |
|---|---|---|---|---|---|
| LAB-I-01 | Configuration | | | | |
| LAB-I-02 | Routes | | | | |
| LAB-I-03 | Optional ICMP or U | | | | |
| LAB-I-04 | New fixture and advisory port check | | | | |
| LAB-I-05 | Actual bind and listener ownership | | | | |
| LAB-I-06 | GET existing resource | | | | |
| LAB-I-07 | GET missing resource | | | | |
| LAB-I-08 | Fresh timed local GET | | | | |
| LAB-I-09 | Stop and confirm listener absent | | | | |
| LAB-I-10 | Post-stop GET, if admitted | | | | |
| LAB-I-11 | Localhost family reasoning | | | | |
| LAB-I-12 | Public DNS (R/N/S/U) | | | | |
| LAB-I-13 | Public HTTPS (R/N/S/U) | | | | |
| LAB-I-14 | Final cleanup and output disposition | | | | |

For detailed evidence, append a record using this form. Reused public entries must point to original LAB-G observation IDs; do not replace their original dates with the independent run date.

```text
Observation ID / related original ID (if reused):
Date, timezone, tool and environment (redacted):
Authorized scope and command actually used (redacted):
Prediction and reason (or retrospective interpretation for reused evidence):
Actual result, exit status, HTTP/DNS status, marker/body size if applicable:
Evidence type and origin: O-new / O-reused / I / S / U
What this establishes:
What this does not establish:
Alternative explanation:
Confidence (high/medium/low) and reason:
Next safe action, blocked reason, or N/A:
```

If an actual outcome contradicts a prediction, retain both and explain the correction. Do not edit the prediction after the result to make it appear correct. A high-confidence statement can be narrow: for example, confidence in a recorded response code is not the same as confidence in the remote server's root cause. For U entries, explain why evidence is missing, what can still be reasoned about, and whether remediation is necessary. Do not invent an alternative root cause for a command that never ran; give an alternative interpretation or reason the missing evidence cannot establish a failure.

### 9.3 Privacy and reproducibility

Keep only the minimum needed to demonstrate reasoning. Do not publish raw interface inventories, MAC addresses, real private/public IP addresses, resolver addresses, hostnames, user paths, process tables, Wi-Fi names, VPN details, proxy URLs, full headers, tokens, cookies, certificates or public response bodies. The known numeric loopback address, synthetic marker and selected lab port can be retained. Represent observed network configuration as address class, prefix length, route present/absent and redacted labels; if necessary use a documentation prefix and clearly mark it substituted. Public destination name `example.com` is part of the assignment, not a private identifier. Do not disclose actual resolver or proxy addresses. Retain safe time fields and sanitized error category. A redaction that changes meaning must be noted, not hidden. Do not upload private evidence or execute saved response content.

A reviewer should be able to recreate the synthetic fixture and command syntax from the description while respecting their own authorization and selecting their own unused port. Reproducibility does not imply identical latency, ephemeral port, HTTP version, DNS answer, or Internet path. Do not preserve a running server for a reviewer; preserve instructions and minimal evidence.

### 9.4 Mandatory cleanup

Perform cleanup promptly after local requests even if the public branch is pending. Check these items before signing off:

- [ ] My own foreground HTTP server was stopped, or no live process was started (state which).
- [ ] I verified the specific listener was absent in the same context, or recorded why it could not be verified.
- [ ] I did not terminate or contact any unrelated process, including a process that later acquired my selected port.
- [ ] My temporary served directory and body outputs were removed or retained privately according to the approved plan; I handled only my own synthetic files.
- [ ] Public response content, if saved, was treated as untrusted data and disposed of safely without rendering, execution or disclosure.
- [ ] No firewall, routing, DNS, proxy, trust-store or other system setting was intentionally changed for this lab.
- [ ] The minimum redacted record, lineage and unresolved gaps remain available to review.

Do not use recursive deletion of an uncertain path. Verify the exact directory and file names before deleting anything; if ownership is unclear, leave them and seek authorized help. A failed absence check is not cleanup verification. An earlier expected negative GET does not establish that no listener is present now. Record a final passive check at the selected port if needed to establish cleanup, not another request. If a different process subsequently listens, record the ambiguity and do not interfere with it. A blanket assertion that the whole machine has no other activity is not required or supported.

### 9.5 Remediation record and completion states

| State | Meaning |
|---|---|
| Paper checkpoint | Required reasoning completed with S inputs; missing live evidence remains explicitly pending. |
| Independent local evidence complete | Fresh local fixture, required admitted live observations, predictions, independent analysis and verified cleanup recorded. |
| Independent lab evidence complete | Fresh local evidence and all dossier deliverables recorded; public evidence provenance and pending gaps stated. |
| Full practical verification | Required live local and authorized live public evidence plus applicable project acceptance gates satisfied; a genuine authorized public failure may count as diagnostic evidence if criteria permit. |
| Stop/remediate | Unresolved safety, ownership, privacy, integrity or cleanup concern. |

The label “independent lab evidence complete” does not waive missing required public live evidence or award project/module mastery. A paper-only record cannot earn independent local evidence complete. Optional ICMP or optional family observations may be U without substituting them for required HTTP/listener observations; mandatory blocked work remains pending. If the actual project acceptance contract imposes additional required observations, follow that contract. Do not invent a replacement official pass mark.

For each gap record its observation ID, reason, effect on the learning objective, next authorized remediation and current status. If a tool is absent, do not install it solely for this assignment. An alternate approved environment or equivalent tool may be planned with the mentor. If public access is unavailable, retain the S analysis and mark the live public requirement pending. If actual authorized public traffic failed, preserve that outcome and diagnose it without retrying. Remediate only the missing or defective component under a renewed applicable gate; do not repeat the whole network investigation blindly. Any unauthorized traffic, unintended service exposure, certificate-check bypass, secret disclosure, missing cleanup or fabrication is a stop/remediate issue irrespective of scores. Document correction without erasing the original record.

## 10. Self-review — open only after attempting the assignment

This section supplies a checking framework and solutions to the synthetic arithmetic, not a substitute for your own evidence. Cover it during the prediction and independent analysis stages. No answer key can establish which port was available, which process owned it, which actual route or DNS response you observed, or why a particular public request failed. Those conclusions require your record.

### 10.1 Check the reasoning for the local outcomes

Your explanation should separate three independent questions: did a connection reach the intended listener, did the application return a response, and did that response satisfy the request? In a normal successful fixture transfer, the marker verifies the intended resource and the socket and server-log evidence connect the response to the intended service. A missing-resource HTTP 404 is an application-level response, ordinarily a completed curl transfer without `--fail`, not evidence that TCP failed. After the own listener has been removed and absence checked, a failed new connection is a different boundary; no HTTP response is expected. Actual outputs may differ. Use the specific evidence you captured, not these expected examples.

For baseline addressing, the fictional `192.0.2.42/24` belongs to `192.0.2.0/24` because the first 24 bits identify the prefix; the default route refers to destinations for which no more specific applicable route is selected. A numeric loopback destination is delivered locally in the networking context, without ordinary forwarding through that fictional gateway. `localhost` may resolve to IPv6 or IPv4 loopback addresses. A client using only `::1` cannot use an IPv4-only listener at `127.0.0.1`; a client that also tries IPv4 may succeed. The supplied ordering is S, not a universal selection rule. The optional ICMP card yields `(2 − 2)/2 × 100 = 0%` loss among those two probes, with mean RTT `(0.4 + 0.6)/2 = 0.5 ms`. It cannot establish long-run loss or HTTP availability.

### 10.2 Synthetic calculation answer guide

**S-L1**: 19 bytes in 0.008 s.

- `19 / 0.008 = 2,375 B/s`.
- `2,375 × 8 = 19,000 bit/s = 0.019 Mb/s`.
- Connection-to-first-byte estimate: `0.005 − 0.002 = 0.003 s = 3 ms`.
- First-byte-to-completion interval: `0.008 − 0.005 = 0.003 s = 3 ms`.
- DNS and TLS are not applicable as ordinary remote DNS and TLS phases in this numeric-loopback plain HTTP model.

**S-R1**: 1,536 bytes in 0.240 s.

- `1,536 / 0.240 = 6,400 B/s`.
- `6,400 × 8 = 51,200 bit/s = 0.0512 Mb/s`.
- Lookup-to-connect: `0.062 − 0.018 = 0.044 s = 44 ms`.
- Connect-to-TLS completion: `0.111 − 0.062 = 0.049 s = 49 ms`.
- TLS-to-first-byte: `0.185 − 0.111 = 0.074 s = 74 ms`.
- First-byte-to-completion: `0.240 − 0.185 = 0.055 s = 55 ms`.
- Check: `18 + 44 + 49 + 74 + 55 = 240 ms`.

The fictional remote payload-per-operation rate is higher even though its duration is longer, because its body is much larger. This is not evidence of higher WAN link capacity. Dividing by the body-delivery interval instead would change the metric and omit earlier overhead; for a very small body, timer precision and first-byte accounting can dominate. No live follow-up is required. Both S-L1 and S-R1 show completed successful HTTP responses; S-L2 shows a completed transfer of an HTTP error; S-L3 shows a failed connection without HTTP status. All results in this subsection are S.

### 10.3 Synthetic failure-card reasoning guide

Compare the narrowest claims in your own analysis with these review cues. They are not unique root causes and do not prescribe public tests.

| Card | Supported classification | Example alternative or limitation | Safe next action |
|---|---|---|---|
| F1 | No usable result from the first lookup; the separate client reports host-resolution failure | Resolver policy, resolver/path failure, or differing application lookup configuration; no evidence of global DNS failure | Record both operations separately; no resolver change or retry |
| F2 | Reported failure to establish connection in the direct case after a positive DNS answer | Service absent, path or policy rejection, address selection; exact rule or process state unknown | Record the boundary, seek authorized review |
| F3 | Peer certificate verification problem | Identity mismatch, missing trust chain, invalid validity period or local clock; exact cause not given | Stop; preserve sanitized error; never bypass verification |
| F4 | Deadline/timeout reached before a usable completion record | Delay may occur in multiple phases; application might have processed the request | Record last reliable phase; no automatic retry |
| F5 | A completed HTTP error response under the stated verified HTTPS model | Origin or intermediary may generate 503; underlying cause is not established | Preserve status and context; do not generate extra requests |
| F6 | Successful DNS response code without the requested A answer | Requested type may be absent; alias/referral context or answer details may matter | Record actual type and answer state; do not call it NXDOMAIN |
| F7 | HTTP 200 received, but the response body was incomplete when the operation timed out | Slow body delivery, intermediary/path delay, local client or other timeout cause | Preserve both status and exit; exclude incomplete sample from completed-rate comparison |

A good confidence statement is high confidence in the boundary explicitly reported by the tool, and lower confidence in an unverified underlying cause. In these fictional cards, confidence concerns reasoning given the stated assumptions, not a measurement of a real system. For actual records, a proxy, application cache or different transport can alter the interpretation. A precise statement of uncertainty is stronger than a confident guess.

### 10.4 Independent teach-back prompts

Without reading your notes, explain the following to an imagined teammate:

1. How your new fixture differs from LAB-G and why its evidence is independent.
2. Why your selected port needed both passive inspection and actual bind verification.
3. Why explicit `127.0.0.1` is safer for this specific fixture than leaving address family selection ambiguous.
4. Why two successful curl invocations can have different HTTP status meanings.
5. Why a successful DNS lookup does not guarantee a working HTTPS request.
6. Why a successful HTTP response is not evidence that an AI model executed a valid inference.
7. What a proxy could change about the interpretation of connection and TLS timing fields.
8. How you know your local server stopped, and what remains uncertain after cleanup.
9. Which observations are reused, which are fresh, and which are synthetic or missing.
10. How you would correct an unsupported root-cause claim in your dossier without rewriting the original result.

Review your explanation for the expected mechanism, evidence, alternative and limitation. A correct definition alone is not enough. If you cannot explain a distinction without repeating a sentence from the guided lab, revisit the relevant theoretical lesson and reconstruct the reasoning with a new paper example.

## 11. Acceptance self-review and mastery checkpoint

This is a formative independent-lab rubric. It is not the final project acceptance contract, does not set a new numerical grade, and does not authorize progression past an unresolved mandatory gate. Mark each row Satisfied, Partial, Pending or Stop/remediate, and cite the applicable private evidence ID. A partial or pending row needs an explicit remediation action. The aim is independently defensible evidence, not a perfect set of expected network outcomes.

| Criterion | Satisfied when | Your status / evidence ID |
|---|---|---|
| Admission and safety | Applicable documents reviewed, scope established, no policy bypass or prohibited operation | |
| Freshness and independence | New fixture, alternate high port, distinct marker, predictions recorded first | |
| Local observations | Required baseline, listener, successful resource, missing path, timing and post-stop comparison independently recorded; required missing evidence remains pending | |
| Listener integrity | Exact bind scope and own process ownership established before request | |
| Family reasoning | IPv4 literal versus potential IPv6 `localhost` selection explained without unrelated probes | |
| Public lineage | Reused original IDs or separate fresh authorization recorded; synthetic and U not presented as observed | |
| Two diagrams | Layer relationships and unknowns accurately shown, with evidence links and trust boundaries | |
| Two rate calculations | Inputs, units, formulas, assumptions, arithmetic and limitations recorded; partial transfers not substituted | |
| Failure diagnosis | At least three distinct interpretations, alternatives, confidence and safe next steps | |
| Evidence quality | At least six meaningful command/result observations; actual vs predicted, exit/protocol status and origin separated | |
| Privacy and reproducibility | Minimal redacted record supports recreation without revealing private environment | |
| Cleanup | Own process stopped, specific listener absence verified and output disposition recorded; unresolved cleanup remains pending or stop/remediate | |
| Remediation and teach-back | Missing live requirements and misconceptions recorded; independent explanations defensible | |

**Mandatory verification distinction:** the local observations and cleanup criteria cannot be satisfied by S-only work. An identified gap makes the affected live requirement pending; it does not make that row satisfied. Likewise, the public-lineage row can be satisfied by honest U and paper work while full practical verification remains pending for lack of required live public evidence. Do not declare the final project complete on the basis of this rubric.

Before requesting mentor review, check:

- [ ] I recorded my predictions before live execution and retained any discrepancies.
- [ ] I can identify the exact selected listening endpoint and distinguish it from an accepted connection.
- [ ] I compared the existing path, missing path and post-cleanup connection outcome from fresh local evidence, or recorded the precise missing live requirement.
- [ ] I can explain `localhost` address-family selection without making an unrelated request.
- [ ] I labeled both layer diagrams with observed, inferred, synthetic and unavailable elements as applicable.
- [ ] I completed two independent rate calculations with units and evidence origins.
- [ ] I supplied at least three distinct failure interpretations with alternatives and confidence, including synthetic public error reasoning.
- [ ] I recorded public evidence lineage without a fabricated new result or extra public failure traffic.
- [ ] I verified safe cleanup and redacted the record, or stopped with an explicit remediation issue.
- [ ] I updated LAB-I in the learning journal and can explain my conclusions without copying LAB-G.

Write a short final assessment in your own words: current completion state; strongest evidence; most important uncertainty; misconception corrected; any remaining live requirement; and next authorized action. If the local or public requirements are blocked, state that plainly. A missing tool or blocked network is not a reason to invent evidence. A valid failed attempt can demonstrate diagnostic reasoning, but only a permitted, actually executed attempt is live evidence. Resolve outstanding mandatory gaps before final module mastery sign-off.

## 12. Next learning boundary

The laboratory phase ends with this independent practice file. The next development file is `../Projects/README.md`, followed by `../Projects/project-acceptance-criteria.md` and `../Projects/01-trace-a-localhost-and-public-test-request.md`. These define the final network request investigation dossier. The project preparation documents must be reviewed before formal lab execution as required by the roadmap; this development sequence does not waive that study prerequisite. Do not start the final project on the basis of a paper checkpoint or assume all mandatory live requirements are met. Carry the LAB-I record, evidence lineage and unresolved remediation items into the project review. No additional network request is required merely because the curriculum phase changes.
