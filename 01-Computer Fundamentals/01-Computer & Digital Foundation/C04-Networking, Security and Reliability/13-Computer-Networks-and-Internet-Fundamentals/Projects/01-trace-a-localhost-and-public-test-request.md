# 01 — Trace a Localhost and Public Test Request

| Curriculum identity | Value |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `13-Computer-Networks-and-Internet-Fundamentals/` |
| File | `Projects/01-trace-a-localhost-and-public-test-request.md` |
| Type | Final practical project |
| Level | Beginner — integrated foundational engineering practice |
| Journal activity | `PROJ-01` |
| Estimated working time | 2–4 hours after the laboratories |

**Deliverable:** A reproducible network request investigation dossier, with minimal private supporting notes and a redacted shareable report. No running service, production application, real AI API, external account or paid infrastructure is required.

**Central question:** When an AI API client cannot obtain a response, what can an engineer actually establish about each communication boundary, and what remains unverified?

**Learning workflow:** Plan → predict → prepare → observe → compare → clean up → interpret → document → independently explain → assess → remediate. Complete the evidence yourself; none of the examples in this file are observations of your machine.

## 1. Engineering problem and project outcomes

An engineer reports that an AI API client cannot obtain a response. A model defect is one possibility, but the symptom does not establish that the request reached a model. The client may not have a usable address or route. Name resolution may fail. A transport connection may not be established. Certificate verification may fail. An HTTP intermediary may respond with an error before an origin application receives the request. The application may return an HTTP success but an unusable business result. An investigation must separate these possibilities rather than jumping from a symptom to a root cause.

Your task is to reproduce the *reasoning process*, not the real incident. You will create a disposable synthetic HTTP fixture, compare three controlled outcomes, and analyze one authorized public DNS and HTTPS investigation. The public part may reuse admissible learner-generated laboratory evidence. The target is a documentation site; it is not an AI service, availability test endpoint, or production dependency. A genuine external failure can be informative. A missing or forbidden operation remains unverified.

### 1.1 Project success outcomes

By the end, independently demonstrate that you can:

- Define an authorized investigation scope and stop when it cannot be established.
- Build two logical request-path diagrams and explain how application, transport, internet and link-layer functions interact.
- Distinguish a local address, prefix, loopback address, next hop, link-layer address, and destination service endpoint.
- Prepare a new isolated fixture and establish its exact listening address, port and ownership.
- Distinguish an actual HTTP 200 with the expected body, an HTTP 404, and the outcome after stopping the listener.
- Interpret an actual DNS query and a certificate-verifying HTTPS attempt, including genuine failures and approved intermediaries.
- Calculate two payload-per-operation rates and interpret cumulative timing fields without claiming a measured link capacity or server-only time.
- Form defensible hypotheses, including alternatives and limitations, rather than inventing root causes.
- Produce a reproducible, privacy-preserving ten-section dossier and prove cleanup of your own fixture.
- Assess the work against the eight-criterion rubric and six gates, and explain it without copying the supplied examples.

### 1.2 What this project is not

The project does not require programming a socket client, building an API, configuring a router, deploying cloud resources, installing tools, testing a real inference endpoint, collecting packet captures, measuring WAN bandwidth, or monitoring unrelated services. The temporary server is a teaching fixture, not a secure production HTTP service. The project investigates an explicitly limited synthetic scenario and produces a report. A successful local test does not establish that a production AI system is healthy; a public failure does not establish that a model, provider or Internet service is down.

## 2. Admission, prerequisites and non-negotiable safety

Read `../README.md`, `../Labs/README.md`, `README.md` and `project-acceptance-criteria.md`. Complete and account for `../Labs/01-trace-a-localhost-and-public-test-request-guided-lab.md` and `../Labs/02-independent-practice-and-evidence.md` before project execution. Review the seventeen lessons for gaps, particularly lessons 05–07, 09–17. If laboratory work was blocked, record the missing live requirements and remediate with an authorized environment; do not pretend the prerequisite was met. Paper planning can continue without permission to execute live tests. Update PREP-01 and PROJ-01 in `../learning-notes.md`.

### 2.1 Entry questions — answer in your own words

1. Why is `127.0.0.1` not the address of a remote server? How does `::1` differ?
2. What does an IP prefix tell you, and what does it not tell you about permissions or reachability?
3. Why is a remote server's MAC address normally not needed on an originating Ethernet LAN?
4. How do DHCP, DNS, routing and NAT differ?
5. What does a TCP listening socket establish? What does it not establish?
6. Why can curl exit 0 on HTTP 404? Why is curl's displayed 000 not an HTTP response status?
7. Why must HTTPS certificate identity and trust be checked even if encryption is possible?
8. How do RTT, capacity, achieved payload rate and timeout differ?
9. What do the receiver window and congestion window control?
10. When is evidence O, I, S or U? What happens to its classification on reuse?

If you cannot answer, revisit the matching lessons before the applicable live step. Use the acceptance contract's teach-back prompts later; these entry questions are diagnostic, not additional scored criteria.

### 2.2 Local scope and workspace

Use only an authorized workstation or existing authorized isolated environment. Server and client must share the same host/network namespace. WSL, a VM or a container may have a different loopback context from its host; no bridging, published ports, tunneling or host networking changes are permitted. You do not need elevated privileges. Confirm that policy permits both the fixture and a direct loopback request; if it forbids even local proxy bypass, mark the local curl tests U and consult the responsible owner.

| Allowed within this project | Outside scope — do not perform |
|---|---|
| Read-only interface, route and local socket observations | Network scans, packet capture or unrelated process inspection |
| Optional two loopback ICMP echoes if permitted | Gateway/public ping, repeated diagnostic traffic or load tests |
| New empty synthetic served folder, one marker file | Serving home directory, existing repo, Downloads, secrets or symbolic links |
| One own foreground IPv4 loopback listener on a chosen unused high port | Binding to wildcard, IPv6 wildcard, LAN address, external interface or forwarding the port |
| Four bounded local GET invocations, subject to stop conditions | Exploring unrelated ports, paths, hosts or intentionally generating public errors |
| Stop your own process; remove only own temporary artifacts | Killing unrelated processes, changing security settings or using administrator privileges |

No DNS resolver changes, DHCP release/renew, firewall edits, proxy/VPN changes, routing changes, adapter changes, trust-store modifications, new installations or external accounts. Do not collect credentials, authentication headers, internal hostnames, full socket inventories or unredacted network configuration. Stop if an unintended listener, unknown response body, unsafe bind, unauthorized destination, sensitive value or policy conflict is discovered. Do not attempt to repair infrastructure or hide the incident. Stop your own fixture if safe, follow owner-approved remediation, and record only the minimum safe information.

### 2.3 Public scope — separate admission gate

Default to **Branch R**, reuse of actual authorized public evidence from LAB-G and/or LAB-I. Reuse is historical evidence with original IDs, not a new measurement. If both admissible DNS and HTTPS observations exist, no new public operation is needed. Where either is absent, choose Branch S/U or obtain separate authorization for the limited Branch N in section 7. Never repeat requests just to force a successful result.

A new public run requires explicit permission for the current device, configured resolver, approved egress path and exact destination. Maximum budget for that run: one ordinary A-query invocation for `example.com` and one ordinary HTTPS GET to `https://example.com/`. No extra AAAA request is required or allowed in the new project run; no POST, HEAD check, redirect following, deliberate failure, repeated attempts, alternate IP/host or custom resolver. One invocation can involve multiple underlying exchanges; this is not a guarantee of one packet or connection attempt. Respect the existing proxy and trust policy. If authorized policy requires a proxy, never bypass it. If approved configuration conflicts with the assignment, use only an owner-approved equivalent within the same boundaries or record U. The public service is best effort; do not make it an application dependency.

### 2.4 Admission record — complete before live execution

| Field | Learner entry |
|---|---|
| Activity and date/time with timezone | PROJ-01 / ... |
| Authorized device and context (redacted label) | ... |
| Shell, OS and available tools/versions | ... |
| Prior labs and required preparation reviewed | ... |
| Local fixture and local direct request permitted | yes / no / unknown; basis ... |
| Private writable workspace and separate notes area | redacted labels ... |
| Public branch | R / N / S/U; basis ... |
| Approved resolver, proxy and certificate policy | compliant / unknown / not applicable; minimal description ... |
| Allowed requests and stopping conditions understood | ... |
| Unresolved prerequisites and safe action | ... |
| Admission decision | admitted local / paper only / public permitted or pending |

Unknown permission is not permission. Paper analysis is permitted when live access is blocked, but G3/G4 remain pending wherever the corresponding mandatory evidence is missing.

## 3. Plan and predict before execution

### 3.1 Milestones and time box

| Milestone | Working time | Required output |
|---|---:|---|
| M1 — Plan and predict | 15–25 min | Scope, tools, two draft paths and prediction ledger |
| M2 — Prepare synthetic fixture | 10–20 min | New folder, marker, selected port and preflight |
| M3 — Perform local observations | 20–40 min | Baseline, listener, 200, 404, body match and timing |
| M4 — Stop and verify cleanup | 10–20 min | Own process stopped, listener absent, post-stop comparison |
| M5 — Review public evidence or admitted attempt | 10–25 min | Original evidence IDs or new authorized results, pending reason if blocked |
| M6 — Prepare dossier and independent explanation | 40–80 min | Ten sections, diagrams, calculations and failure table |
| M7 — Review and reassess | 15–30 min | Score, gates, veto decision, limitations and remediation |
| Total | 120–240 min | Complete dossier or honest pending state |

Time estimates exclude waiting for permission and remediation. Do not cut safety steps to finish within the time box. The milestone sequence mirrors the charter; listener verification is the first part of M3.

### 3.2 Prepare a fresh, reproducible fixture plan

Choose a new empty folder inside your private learning workspace, e.g. `net13-project-fixture`. Choose a new private notes folder outside it. Reuse the *safe fixture pattern* from the labs, not their observations. Use an unused high TCP port, e.g. 8765 if free and approved, or a different approved high port. Record the choice before proceeding; `PORT` in commands is a placeholder for that exact decimal number, not literal shell syntax. Do not search a range, probe ports or terminate a process to obtain a port. A read-only socket table check is advisory; a later bind can fail because another process wins the race. If occupied, choose one other permitted high port or stop if uncertain. Do not silently change parameters after recording predictions; record an amendment and the reason.

Create only `index.html` containing a non-sensitive ASCII marker of your own choice. Use an existing editor/file manager. Example marker `project-net-ok` (14 ASCII bytes without newline; 15 with LF; 16 with CRLF). It is a teaching example, not a required answer. Record exact text, filename and byte size. Choose `missing.txt` as the absent resource; do not create it. No symlinks, hidden files, logs, personal files, output bodies or report files in the served directory. Inspect the folder and exact extension (avoid `index.html.txt`). Keep the server terminal open in foreground. If unsure of the directory, stop.

```text
Private learning workspace (illustrative; not new curriculum files)
  net13-project-fixture/  <-- only this new empty directory is served
    index.html            <-- one synthetic marker
  net13-project-notes/   <-- never served
    private observations and temporary response bodies
    redacted dossier draft
```

### 3.3 Prediction ledger

Before running anything, fill each applicable prediction in your own words, explaining what would count as conflicting evidence. Assign your own record IDs or adopt the IDs suggested below. A prediction is not an observation; never replace the prediction with a later result. Use a separate actual-result column and correction history.

| Proposed ID | Planned operation | Predicted result and why | Alternative outcome / stop rule |
|---|---|---|---|
| PROJ-01-01 | Interface configuration | ... | ... |
| PROJ-01-02 | Routes | ... | ... |
| PROJ-01-03 | Optional loopback ICMP | ... | ... |
| PROJ-01-04 | Fixture and advisory port check | ... | ... |
| PROJ-01-05 | Start and verify listener/ownership | ... | ... |
| PROJ-01-06 | GET existing marker | ... | ... |
| PROJ-01-07 | GET absent path | ... | ... |
| PROJ-01-08 | Timed GET and body verification | ... | ... |
| PROJ-01-09 | Stop own server and inspect socket table | ... | ... |
| PROJ-01-10 | GET after verified stop | ... | ... |
| PROJ-01-11 | Public DNS evidence | ... | ... |
| PROJ-01-12 | Public HTTPS evidence | ... | ... |
| PROJ-01-13 | Final cleanup and privacy review | ... | ... |

For Branch R, predict the possible outcomes or state your prior knowledge before reinterpreting historical evidence. Do not imply you predicted an already known measurement before it occurred. For S/U, record reasoning and the blocker, not an invented outcome. Add sub-records as needed (e.g. PROJ-01-05a for bind and 05b for socket verification). An unavailable optional observation remains U; do not create additional network traffic just to fill a row.

## 4. Tools, baseline and reproducible local setup

### 4.1 Select the platform and inspect readiness

Use one appropriate command per task, from the same environment that runs your server. A terminal is the interface to a shell; the tool executable interprets its arguments, so Linux flags are not automatically valid on macOS or Windows. Confirm installed options in local help without downloading anything. In Windows PowerShell use `curl.exe`, not a potentially aliased `curl`. Record versions where available, and record U for unavailable version queries; do not install missing tools for this project. Python and curl availability alone do not establish permission to run the fixture.

| Task | Windows PowerShell | Linux shell | macOS Terminal (conditional) |
|---|---|---|---|
| Python version | `py --version` or `python --version` | `python3 --version` | `python3 --version` |
| curl version | `curl.exe --version` | `curl --version` | `curl --version` |
| Current directory | `Get-Location` | `pwd` | `pwd` |
| Interface info | `ipconfig` | `ip addr show` | `ifconfig` |
| Route table | `route print` | `ip route show` | `netstat -rn` |
| Optional ICMP | `ping -n 2 127.0.0.1` | `ping -c 2 127.0.0.1` | `ping -c 2 127.0.0.1` |
| Listener inspection | `netstat -ano -p tcp` | `ss -ltnp` | `lsof -nP -iTCP:PORT -sTCP:LISTEN` |
| Native exit status immediately after command | `$LASTEXITCODE` | `echo $?` | `echo $?` |

The Linux `ss` process information can be limited by ownership and permission. Use `ss -ltn` for listener state when necessary and correlate ownership using your own foreground startup, exact bind, time, port and synthetic marker/log evidence as permitted; if ownership remains uncertain, stop. On Windows inspect the exact matching local endpoint, state and PID privately, using only the information required for your own process. On macOS confirm `lsof` availability and filtering behavior; absence of matching output may require interpreting a nonzero status. Never assume that a tool failure proves absence of a listener. Do not collect or publish unrelated process details.

If no Python is installed, only use a mentor-approved equivalent loopback fixture with the same one-file scope and known behavior, or mark live execution pending. If curl is unavailable, a browser already installed may provide a limited positive/404 observation on the exact loopback URL only; curl timing and native error-code requirements still remain pending. Avoid browser auto-navigation, prefetch or unrelated pages; if policy or behavior cannot be bounded, use paper analysis instead. Do not claim browser output is curl evidence.

### 4.2 Perform baseline observations (M1–M2)

Run the read-only interface command and route command once. Record only relevant redacted facts: one ordinary interface if available, its address family and prefix/mask length, loopback presence if visible, whether a default route is present in the displayed table, and any relevant limitations. Do not claim no default route exists in every routing table or namespace simply because one display is empty. Some Windows outputs omit the loopback adapter; do not fabricate a row. A route entry is a selection candidate, not proof of usable connectivity. DHCP may have supplied settings, but the display alone may not establish configuration history. Do not copy full terminal output to the shareable report.

Optional: if admitted, send two echo requests to `127.0.0.1` using the platform command. Record whether the tool ran, transmitted/received counts if available, and native exit status. A socket permission error, missing utility or interrupted command is not a measurement of packet loss. Even a positive reply demonstrates only local ICMP behavior, not a TCP listener or HTTP response. Do not ping the gateway or the public domain. Lack of optional ICMP alone does not fail G3.

Record actual fixture contents and advisory port inspection, including whether the exact chosen port has any conflicting listener. Use the local socket command from the matrix. Do not query remote services. If port ownership or state is unclear, stop. An IPv6 wildcard listener can affect IPv4 binding depending on system settings; do not change those settings. Confirm the chosen fixture folder is correct in terminal A, and terminal B is in the separate notes folder.

### 4.3 Start the own temporary server (M3)

Use exactly one installed Python invocation. Replace `PORT` first. The examples intentionally use the current directory as the served directory, so the preceding directory check is mandatory.

Linux/macOS:

```bash
python3 -m http.server PORT --bind 127.0.0.1
```

Windows PowerShell (choose the available command, not both):

```powershell
py -3 -m http.server PORT --bind 127.0.0.1
```

```powershell
python -m http.server PORT --bind 127.0.0.1
```

Leave terminal A foregrounded. Do not run a background daemon or expose the server outside its local context. Record the exact bind message (redacted) and any native error. If the bind fails, no successful listener is established. Do not weaken permissions, switch to a wildcard or repeatedly retry. A bind message is not sufficient on its own: in terminal B inspect the listener table and identify the selected port with exact local address `127.0.0.1` and TCP LISTEN state. Correlate the matching row with your own process using available permitted information. If the address is `0.0.0.0`, `::`, a LAN address or otherwise uncertain, stop your own server immediately and mark the attempt blocked/remediation required. Do not send a GET until correct scope and ownership are established.

```text
Logical local process state (not a live socket listing)
  before start: selected port has no conflicting listener observed
  after start:  own TCP listener at 127.0.0.1:PORT
  during GET:   client ephemeral port <-> service port (accepted connection)
  after stop:   own listener absent; closing connection state may remain
```

A TCP listener waits for connection establishment, whereas an accepted connected socket represents communication between endpoints. A single listener may serve multiple distinct connections. The fixture uses TCP for HTTP; its socket table does not reveal packet contents. An accepted connection can be very short-lived and not appear in a later snapshot. Do not issue extra traffic simply to catch it.

## 5. Execute the controlled localhost request sequence

Use the exact numeric IPv4 loopback URL in terminal B, with `PORT` replaced consistently and `curl.exe` instead of `curl` in PowerShell. Keep the foreground server visible. The following are the four permitted local GET invocations for the planned run, conditional on safety and the prior steps succeeding. `--disable` first avoids default curl configuration for these local tests only; `--noproxy '*'` requests a direct same-host connection only where policy permits. Neither option is authorized for public traffic here. `--connect-timeout 3` bounds connection setup, and `--max-time 10` bounds the operation; they are not promises that every OS operation is instantly interruptible. No credentials, redirects or `--fail` are used. Do not add paths, probe services or repeat just to force agreement with predictions.

### 5.1 Existing marker — PROJ-01-06

```bash
curl --disable --noproxy '*' --connect-timeout 3 --max-time 10 --include http://127.0.0.1:PORT/index.html
```

Immediately record native exit status. Inspect HTTP status, whether the body matches the exact marker (including known newline behavior), and your server log's matching request/status. Expected HTTP 200 and marker, usually exit 0. A response from an unknown service, unexpected body, or mismatched log is a stop condition; do not explore further. A successful 200 alone is insufficient to demonstrate that the intended service supplied the intended content. Headers and HTTP version may vary; retain only relevant non-sensitive fields. Explain why this path needs no ordinary external DNS, remote router, NAT or TLS negotiation. The absence of an external network dependency does not remove OS socket or local policy constraints.

### 5.2 Missing path — PROJ-01-07

```bash
curl --disable --noproxy '*' --connect-timeout 3 --max-time 10 --include http://127.0.0.1:PORT/missing.txt
```

Expected HTTP 404 from your known fixture and ordinarily native exit 0 if the response transfer completes. Record the actual status, native exit and matching log; do not need to retain the generated error page. Explain what the response establishes: an HTTP response was produced, but the requested resource was not found in this controlled context. It is not equivalent to a failed TCP connection, and a general HTTP 404 does not necessarily reveal why an application chose that status. If the missing path unexpectedly succeeds or identifies an unrelated service, stop. Do not create further paths to force a 404.

### 5.3 Timed marker request — PROJ-01-08

Choose a new unused output filename, shown here as `project-local-body.txt`, in the private notes directory outside the served root. Verify you will not overwrite an existing file. Execute once.

```bash
curl --disable --noproxy '*' --connect-timeout 3 --max-time 10 --silent --show-error --output project-local-body.txt --write-out 'status=%{http_code} dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} first_byte=%{time_starttransfer} total=%{time_total} bytes=%{size_download}\n' http://127.0.0.1:PORT/index.html
```

Record native exit immediately. The write-out status and timing are printed separately from the body saved to the file. Privately compare the body against the original exact marker and size. Record matching log information and actual byte count. A failed/partial download does not establish successful marker delivery. Do not call `size_download` total bytes on the network; HTTP headers, transport headers and retransmissions are not included in that payload metric. Do not interpret a nonzero `dns` field as an observed DNS exchange for a numeric IP URL. TLS is not applicable to this plain HTTP fixture. Record actual seconds, not milliseconds unless you explicitly convert. Use the result in section 9.

### 5.4 Evidence comparison worksheet

| Boundary | Existing resource | Missing resource | Timed resource |
|---|---|---|---|
| Source observation ID | ... | ... | ... |
| Exact destination address/port/path | ... | ... | ... |
| Own listener established before request | ... | ... | ... |
| Expected versus actual HTTP status | ... | ... | ... |
| Native exit code or U | ... | ... | ... |
| Body check | ... | not required except error classification | ... |
| Own log correlation | ... | ... | ... |
| Evidence class and confidence | ... | ... | ... |
| Alternative interpretation / next safe action | ... | ... | ... |

Do not fill blanks with expected values. If an operation was blocked, record U with the actual blocker; if there was an actual error, the error output is O, while your explanation may be I. If the operation has not begun, it is not evidence of a remote failure. Store raw output only if explicitly authorized and necessary, in private storage; do not retain unrelated fields.

## 6. Stop, verify cleanup and compare connection failure

Complete this before any public operation. If you stop early or encounter an unsafe state, cleanup still applies. In terminal A press Ctrl+C to stop your own foreground Python process. Never terminate a process based only on a matching port. Record the observed stop event and inspect the listener table from the same environment. A TIME_WAIT or other closing connection row is not a listening socket. Verify the exact selected port has no listener; if another process has taken it, do not probe it. If ownership, absence or tool validity is uncertain, do not proceed to the negative request; mark U and obtain safe remediation. A later bind race cannot be eliminated by a snapshot.

Only when absence is confirmed and the admitted policy allows the controlled negative comparison, make one further GET to the exact former marker endpoint:

```bash
curl --disable --noproxy '*' --connect-timeout 3 --max-time 10 --include http://127.0.0.1:PORT/index.html
```

Expected: nonzero native exit, often 7, and no received HTTP response in this controlled case. If a timeout or different actual result occurs, record it without forcing a desired code. Curl may display 000 in a write-out field when no HTTP status was received; 000 is not a server HTTP status. An unexpected HTTP response is a stop condition: do not inspect that service or repeat. If the listener is absent, the exact failure cause is still inferred from the controlled change and evidence, not captured packet contents. A timeout is not proof of a particular firewall rule.

| Evidence item | Learner result |
|---|---|
| Own foreground stop event | ... |
| Exact listener absent (tool and time) | ... |
| Any closing states or new listener relevant to the decision | ... |
| Admitted post-stop request executed or U | ... |
| Native exit / HTTP response status or none | ... |
| Difference from HTTP 404, supporting IDs | ... |
| Confidence and limitations | ... |

Preserve minimal redacted observations before removing your own synthetic temporary files. Do not remove anything unrelated. You may retain your own marker file as private learning material if permitted; it must not remain served. Verify the process and listener are gone. If cleanup cannot be verified, stop and remediate; do not present the affected attempt as accepted. Section 11 covers final cleanup of the public output and report.

## 7. Public DNS and HTTPS — choose one admitted evidence branch

The public phase introduces naming, external path selection and service identity. It is not a test of the public site's availability or performance. Do not execute this phase unless the applicable authorization and tooling requirements are satisfied. Use the previous laboratory record instead of repeating the traffic whenever possible. The local server must already be stopped and its listener absence verified.

### 7.1 Branch R — historical observations (preferred)

Retrieve the actual authorized learner-generated DNS and HTTPS records from LAB-G and/or LAB-I. Preserve original IDs (for example LAB-G-11 and LAB-G-12), source activity, exact commands/options, timestamp/timezone, OS/tool versions, result and relevant authorization context. If LAB-I merely referred to LAB-G, follow the reference back to the original observation; do not count it as a second independent public run. Record a new project analysis ID referring to each original record, explicitly labeled `reused, not rerun`. Do not turn an old result into a statement about current availability. If the environment has changed, describe that limitation. S remains S, and an unperformed operation remains U.

Assess separately whether the actual DNS invocation and the actual HTTPS attempt are admissible. A documented genuine external failure may count when both operations were actually permitted and attempted and their limitations are independently explained. A tool missing before execution, a malformed command, an output-file failure preventing the attempt, or denied permission is not evidence of an external failure. If either original record is inadequate, preserve the admissible part and mark the remainder pending; do not relabel it. Missing rate inputs can be handled by the synthetic calculation, without a repeat GET.

### 7.2 Branch N — separately authorized new investigation

Recheck section 2.3 and the laboratory public gate before any operation. The allowed run comprises at most one A-query invocation and one bounded HTTPS GET. No other destination or operation is authorized. Verify existing client configuration privately: DNS suffixes, resolver, default curl configuration, proxy and certificate verification must not cause extra destinations, redirects, uploads, retries, credentials or identity disclosure outside scope. Do not read or publish unrelated configuration. If this cannot be established, mark the relevant operation U. Do not disable the approved public configuration to make a command work. Do not send credentials to the documentation site. If organizational proxy authentication or client identity disclosure conflicts with the project boundaries, request an approved equivalent or stop.

**DNS diagnostic — PROJ-01-11.** Choose one locally supported utility; confirm the options and absolute-name behavior with local help. Do not use both merely to cross-check. Do not specify a different DNS server. The absolute name with final dot and disabled search expansion keep this diagnostic within the intended name scope when supported.

```bash
dig +time=2 +tries=1 +nosearch example.com. A
```

```text
nslookup -type=A -nosearch example.com.
```

If your installed nslookup does not support these options or cannot be confined to the authorized query, leave the new DNS step pending. If a utility lacks a reliable overall deadline, stop after a reasonable short wait (about 15 seconds) with Ctrl+C; do not initiate another query. These limits concern invocations, not a precise packet budget. Record actual response category, record type(s), native exit and whether an answer was obtained. Do not insist on a particular IP, TTL, resolver implementation or cache state. A DNS tool's exit code alone is insufficient: a completed DNS response can contain an error or no requested record. Distinguish an A answer, NOERROR without an A answer, NXDOMAIN, SERVFAIL, REFUSED, timeout and local tool failure. Record only task-relevant minimal sanitized information.

If the DNS attempt establishes a policy denial or uncertainty about authority, stop public activity. If it fails for a genuinely external diagnostic reason but the public admission still holds, the one GET remains conditional: application name resolution may use a cache, different resolver path or approved proxy. Do not hardcode a returned address or change resolver settings to work around the failure.

**HTTPS diagnostic — PROJ-01-12.** Use the installed curl version with its approved proxy and trust behavior intact. The project uses normal certificate verification, not an expectation of successful verification. Confirm the command flags are supported and that existing configuration does not inject extra operations. The size limit is 65,536 bytes = 64 KiB = 65.536 decimal kB; before curl 8.4.0, the limit did not apply to downloads whose size was not known in advance. Later versions can stop an unknown-size download at the threshold, but no option guarantees an exact total-wire-byte or infrastructure-wide cost cap. If your tool cannot meet the authorized limit, leave the operation U. Do not add a HEAD request to pre-check size. Choose an unused output filename in the private notes folder and run once only.

```bash
curl --connect-timeout 5 --max-time 15 --max-filesize 65536 --silent --show-error --output project-public-body.txt --write-out 'status=%{http_code} dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} first_byte=%{time_starttransfer} total=%{time_total} bytes=%{size_download}\n' https://example.com/
```

On Windows PowerShell replace `curl` with `curl.exe`. No public `--disable`, `--noproxy`, `-k`, `--insecure`, `-L`, custom DNS or address overrides, forced address family, retries, custom authentication or body uploads. Do not follow a redirect even when a Location header is present. Stop on a certificate error; never override it. Record the native exit, HTTP status if received, error summary, timings and byte count, and whether the body transfer completed. Do not execute or render the untrusted external body; use minimal response metadata. Do not assume an HTTP 200 or fixed address. The public path may involve a configured proxy, different IP family, HTTP version or cached resolution; do not assert a direct TLS-over-TCP path unless justified. A configured proxy can change what `time_connect` and name resolution describe. Successful normal HTTPS verification establishes the identity/trust checks for the authenticated peer under that client configuration, not that the peer is an uncompromised application or that an origin receives every request. A permitted TLS failure can be a valid diagnostic result without a completed secure connection.

### 7.3 Branch S/U — paper checkpoint

When authorization, tools or original observations are missing, record the reason and use section 10 for paper-only analysis. Do not execute a substitute public endpoint. A public service outage observed during a properly admitted run differs from a policy restriction that prevents the run. The former may be admissible actual evidence; the latter leaves the corresponding live requirement U. If you have actual DNS but no HTTPS attempt, do not claim the DNS result proves HTTPS failure or success. G4 remains pending. If both public operations were actually attempted and correctly interpreted but a body did not complete, the synthetic rate worksheet can satisfy the paper calculation component of C6 while actual failures remain O.

### 7.4 Public evidence index — complete regardless of branch

| Field | DNS record | HTTPS record |
|---|---|---|
| Project analysis ID | PROJ-01-11 | PROJ-01-12 |
| Branch and original activity/ID | ... | ... |
| Original date/time and environment | ... | ... |
| Permission and approved path | ... | ... |
| Actual invocation or U reason | ... | ... |
| Actual diagnostic category | ... | ... |
| Native exit code / status | ... | ... |
| Certificate verification context | N/A | ... |
| Actual body/timing data if available | N/A | ... |
| O/I/S/U and reuse label | ... | ... |
| Independent interpretation, alternative and confidence | ... | ... |
| Pending requirement / safe next action | ... | ... |

Do not publish real resolver addresses, source addresses, internal proxy names, returned cookie or authorization values, trust configuration contents or sensitive error paths. Keep only enough authorized information to support the diagnostic classification. Remove any temporary public output after retaining minimal redacted metadata.

## 8. Reconstruct two paths and complete the address worksheet

Draw two diagrams yourself before comparing them with the conceptual scaffolds below. The diagrams must show what is observed, inferred, synthetic or unavailable. Label individual elements rather than declaring an entire Internet topology observed. The first diagram must reflect your own fixture port and scope; the second must reflect actual public evidence lineage or the S/U branch. Do not map real internal routes or identifiable personal infrastructure.

### 8.1 Local path — logical stack, not captured packets

```text
Client application (GET /index.html)
      | HTTP request/response representation
      v
OS TCP client endpoint 127.0.0.1:<ephemeral port>  [I unless separately observed]
      | TCP connection; sequence/ACK mechanism [I]
      v
IPv4 loopback path inside the same network context [I from address/scope]
      | no physical LAN or external gateway needed for this direct path
      v
Own TCP listening endpoint 127.0.0.1:PORT [O when verified]
      | accepted connection [I unless observed]
      v
Temporary HTTP server --> synthetic file / response [O from log/body/status]
```

This diagram is a logical path, not an assertion that the operating system implements those functions as separate processes. The listener is not itself the connected stream. Explain how an HTTP message is carried in a TCP byte stream, mapped to IP packets and delivered internally. Unlike ordinary Ethernet forwarding, the loopback exchange does not need ARP resolution of a physical remote link, a switch, router or NAT. It has no TLS phase in this project. Show the changed state after stopping the server. A successfully completed GET plus matching log can support the inference that TCP establishment succeeded; it does not reveal SYN/ACK sequence values, receive-window sizes or congestion algorithm behavior. The numeric IPv4 URL avoids `localhost` name and address-family choice, which might otherwise yield `::1` as well as `127.0.0.1`.

### 8.2 Public path — logical dependencies and possible intermediaries

```text
Application name resolution or approved proxy resolution
      |       separate DNS diagnostic -> configured resolver [O result if run]
      |       cache / recursive resolution / authoritative data [I or U]
      v
Client socket / selected destination / route [I unless observed]
      |
Link-layer next hop -> ordinary interface -> gateway if off-link [I or U]
      |   switches / access point / routers / NAT or VPN / firewalls [possible, U]
      v
Approved proxy if present [O configuration fact if safely established, else U]
      |
Transport and TLS-protected HTTPS path [I subject to actual outcome]
      v
HTTP responder (may be intermediary or origin) [O response, topology U]
```

A direct TCP-based HTTPS connection normally establishes TCP, negotiates TLS and then exchanges protected HTTP messages. HTTP/3 instead uses QUIC over UDP with integrated TLS security; do not label every public HTTPS request as TCP when the protocol was not established. A forward proxy may resolve the destination or tunnel a connection; a reverse proxy may terminate TLS and serve or forward the request. There can be more than one protected leg and more than one trust boundary. A VPN protects traffic within its tunnel endpoints and routing scope, not every application leg. A firewall enforces policy; NAT translates addresses and sometimes ports; neither a route nor NAT proves authorization. Do not claim any particular device or security mechanism was present without supporting evidence.

Explain the link/IP difference: on a conventional Ethernet segment the local frame targets the next-hop link address, while the IP destination normally represents the end destination until a relevant translation or tunnel changes it. Switches forward frames in a link domain, access points bridge wireless connectivity, routers select next hops. IPv4 ARP and IPv6 Neighbor Discovery resolve appropriate local neighbors where applicable. DHCP can configure addressing and resolver/gateway parameters; IPv6 Router Advertisements may supply default router and prefix information independently of DHCPv6. None of these mechanisms needs to be configured or captured in this exercise. Distinguish a separately observed DNS answer from the actual address selected by the application or proxy. Public diagrams should show unknown intermediate topology rather than guessed hops.

### 8.3 Address and prefix worksheet (paper plus redacted baseline)

Use a synthetic private subnet for arithmetic, not your real address. The following **S** example establishes the method. Host `192.168.40.78/26`, candidate gateway `192.168.40.65`, candidate local peer `192.168.40.110`, candidate remote peer `192.168.40.140`. Do not contact these addresses.

- IPv4 has 32 bits; /26 fixes 26 prefix bits, leaving 6 host bits. Mask is `255.255.255.192`. The last octet block size is 256 − 192 = 64; blocks start at 0, 64, 128, 192.
- 78 lies in the 64–127 block. The network is `192.168.40.64/26`; last address/broadcast in this ordinary broadcast subnet is `.127`. There are 2^6 = 64 addresses, 62 ordinary host addresses (`.65`–`.126`). This conventional host-count rule is not a universal rule for /31 or /32 networks.
- `.65` and `.110` are in the same prefix; `.140` is outside it. Under a simplified connected-route plus default-route model, the first two are on-link, while `.140` needs a selected next hop if an applicable route exists. Real routing may include more-specific routes or policy. Membership does not guarantee that a host exists or permits a connection.

Now solve a different S case independently: `10.23.5.147/27`, candidate gateway `.129`, peers `.158` and `.160` (same first three octets). Determine the mask, network, last/broadcast address, address count, ordinary host range and peer membership. Explain next-hop selection under the simple connected/default-route model. Classify the address scope and compare with `127.0.0.1`, `::1`, `203.0.113.8` and `2001:db8::8` (the latter two are documentation examples, not test destinations). Explain why the real subnet or default route displayed in your baseline must not be published. Use the answer cues in section 13 only after attempting this case.

| Required output | Your entry |
|---|---|
| Actual interface label and family/prefix if observed | O/U ... |
| Actual default-route presence, limitations | O/U ... |
| Synthetic host/prefix and mask | S ... |
| Network, broadcast and ordinary host range | S ... |
| Gateway/peer membership and reasoning | S/I ... |
| Address scope and MAC/IP distinction | ... |
| Longest matching route intuition; permission caveat | ... |

Do not mix synthetic addresses with your actual configuration. If using a redacted baseline, retain the actual prefix length only if safe and authorized. Explain that an IPv6 prefix does not universally imply on-link reachability merely because it matches an address; IPv6 on-link information and router selection depend on configured routes and advertisements.

## 9. Timing, rate and performance reasoning

### 9.1 Define the metrics before calculating

A delay is elapsed time; RTT is time for a round-trip observation, not necessarily twice a one-way delay. Link capacity is a maximum data-rate property under stated conditions, whereas achieved throughput depends on actual transfer, protocol overhead, contention, congestion, receiver capacity and endpoint behavior. Here the measured quantity is a **payload-per-operation rate**, including startup and response wait in the denominator. It is not a bandwidth benchmark, line speed, pure payload-transfer phase rate or model-token generation rate. Timeouts are limits on waiting; they can occur at different stages. Packet loss needs a defined sent/received population and observation boundary; a failed command or blocked socket is not a loss-rate observation.

| Curl field | Meaning in this exercise | Important limit |
|---|---|---|
| `time_namelookup` | Cumulative seconds until name lookup stage completed | Numeric loopback does not require ordinary DNS; proxy context can differ |
| `time_connect` | Cumulative time to connection completion | Can refer to a proxy; not an exact packet trace RTT |
| `time_appconnect` | Cumulative secure handshake completion field when applicable | Plain HTTP has no TLS phase; failed/absent phases are not instantaneous success |
| `time_starttransfer` | Cumulative time until first response byte | Includes prior stages and response work, not pure server computation |
| `time_total` | Total elapsed transfer/operation time reported by curl | Not a guarantee of successful body completion |
| `size_download` | Downloaded body byte count reported by curl | Not wire bytes or total headers/retransmissions |

For a successful fresh direct TCP-based HTTPS operation with relevant stages present and ordered, `connect − dns` approximates the post-lookup connection interval, `tls − connect` approximates the following secure setup interval, and `first_byte − tls` describes the remaining wait to first byte. `total − first_byte` describes the elapsed remainder. These are differences between cumulative measurements, not exact time per packet or isolated server processing. For direct plain HTTP, omit the TLS phase; do not subtract from a zero TLS field. Proxied, reused, multiplexed, QUIC or failed operations require different interpretation and may lack meaningful phase subtraction. Report raw fields and limitations rather than force the simplified model.

### 9.2 Two mandatory rate calculations

For each completed transfer use `B = downloaded payload bytes` and `t = total operation seconds`, with `t > 0` and the same observation ID for both values.

- Payload byte rate = B / t bytes/s.
- Payload bit rate = (8 × B) / t bits/s.
- Decimal MB/s = (B / t) / 1,000,000; decimal Mb/s = (8 × B / t) / 1,000,000.
- If you report MiB/s, divide bytes/s by 1,048,576 instead and label the unit correctly. 1 byte = 8 bits; 1 ms = 0.001 s.

Work an S calibration example: a completed 24-byte local fixture in 0.004 s gives 6,000 B/s, or 48,000 bit/s = 0.048 Mb/s. The short interval and tiny body make this a poor estimator of sustainable throughput. A hypothetical completed public transfer of 2,400 bytes in 0.300 s gives 8,000 B/s = 64,000 bit/s = 0.064 Mb/s. A larger observed payload-per-operation rate in one example does not prove its path has greater bandwidth. These are artificial values, not measurements or targets.

| Worksheet | Local transfer | Public transfer |
|---|---|---|
| Original observation ID or synthetic case | ... | ... |
| Class and branch; complete transfer? | ... | ... |
| Payload size B (bytes) | ... | ... |
| Total t (seconds) | ... | ... |
| Arithmetic B/t (B/s) | ... | ... |
| Arithmetic 8B/t (bit/s) | ... | ... |
| Decimal Mb/s and rounding | ... | ... |
| Assumptions and limitations | ... | ... |

If a real transfer did not complete, do not label its partial byte count a successful-transfer rate. Use a wholly S case from section 10 for the missing calculation, preserve the actual failure separately, and mark the associated live gate pending when required. Do not combine actual payload size with hypothetical elapsed time to claim a measured rate. If a time field is zero due to timer resolution, do not divide by zero or issue repeat traffic just to get a larger sample. State the limitation and use paper values. C6 requires two meaningful calculations, but paper completion does not replace mandatory local or public live evidence.

### 9.3 Timing worksheet and TCP follow-up

| Interval or metric | Local (own observation or S) | Public (admissible or S) |
|---|---|---|
| DNS cumulative seconds | ... | ... |
| Connect cumulative seconds | ... | ... |
| TLS cumulative seconds | N/A for local HTTP | ... |
| First response byte cumulative seconds | ... | ... |
| Total cumulative seconds | ... | ... |
| Meaningful phase differences in ms | ... | ... |
| Protocol/path assumptions | ... | ... |
| Cannot infer from this measurement | ... | ... |

TCP's sequence numbers identify byte positions; acknowledgments indicate progress in receipt, not application completion or database persistence. Flow control limits outstanding data relative to receiver capacity, while congestion control limits pressure on the path. Explain the simplified allowance `max(0, min(rwnd, cwnd) − flight)` under a steady window model, using byte units. In S case `rwnd = 16,000 B`, `cwnd = 10,000 B`, `flight = 6,000 B`, the simplified new-data allowance is 4,000 B, congestion-limited. A further example for independent explanation: `rwnd = 5,000 B`, `cwnd = 12,000 B`, `flight = 3,000 B`; determine the allowance and limiting factor. Real TCP also depends on protocol state, sequence-space details, recovery, timers, pacing and available application data. A curl timing result cannot reveal the actual windows. Explain why a missing TCP segment may delay ordered delivery, while UDP itself offers no retransmission or ordered stream guarantee. QUIC can supply reliable streams over UDP. Do not infer congestion from one timing measurement or implement congestion control in this project.

## 10. Failure decision table and synthetic fallback challenge

The aim of a diagnostic table is to identify the last boundary supported by evidence, the first boundary not established, a plausible explanation, at least one reasonable alternative, confidence, and a safe next action. Do not declare a cause merely because it is consistent with a symptom. For actual observations, link the corresponding record. For practice cases, retain S. No extra network traffic is required to solve these scenarios.

### 10.1 Synthetic dataset — paper only

All values below are invented. They are deliberately different from the guided laboratory values. They are not measurements, targets, or evidence of your system. The simulated local server binds only to `127.0.0.1:53210`, with a synthetic 20-byte marker including its line ending; do not attempt this port on your machine unless it was separately selected in your own plan. Public data assume a direct fresh TCP-based HTTPS path for the success case only.

| Case | DNS cumulative (s) | Connect cumulative (s) | TLS cumulative (s) | First byte (s) | Total (s) | Body bytes | HTTP | Native exit |
|---|---:|---:|---:|---:|---:|---:|---|---:|
| S-P1 existing marker | N/A | 0.001 | N/A | 0.003 | 0.004 | 20 | 200 | 0 |
| S-P2 absent file | N/A | 0.001 | N/A | 0.004 | 0.006 | not needed | 404 | 0 |
| S-P3 stopped fixture | N/A | incomplete | N/A | incomplete | 0.002 | 0 | none | 7 |
| S-P4 public complete GET | 0.024 | 0.084 | 0.144 | 0.224 | 0.320 | 3200 | 200 | 0 |
| S-P5 public name-resolution failure | incomplete | incomplete | incomplete | incomplete | 2.000 | 0 | none | 6 |
| S-P6 public certificate error | 0.020 | 0.070 | incomplete | incomplete | 0.120 | 0 | none | 60 |

In S-P1, assume exact marker match, known listener and matching log. In S-P2, assume the missing path really is absent and the response comes from the own fixture. In S-P3, assume the own listener has been verified absent and no other process is observed listening at the time of the check. In S-P4, assume a separate synthetic authorized A query returned a documentation address and normal certificate verification completed. In S-P5 and S-P6 assume genuine ordinary attempted operations with verification enabled, but no response. No actual public address or certificate was checked.

Compute the S-P1 and S-P4 byte and bit rates; identify the approximate connection, TLS, first-byte remainder and completion intervals for S-P4. Explain the distinction between S-P2 and S-P3 and why the public examples do not prove a physical network failure. If actual data are unavailable, use these entirely synthetic inputs in the calculation worksheet and document the missing live requirement.

### 10.2 Failure cards — classify independently

For each card, write the established observation, unestablished boundary, plausible hypothesis, alternative, confidence and next safe action. Classify the failure at the narrowest justified boundary. Do not try to generate these failures on the public network.

| ID | Synthetic evidence card | Question to defend |
|---|---|---|
| F1 | Own `http.server` startup reports address already in use; no verified own listener | Why would a GET be unsafe now? |
| F2 | A numeric-loopback GET returns 404 with matching own log | Why is this different from a connection failure? |
| F3 | Own listener stopped, absence verified, GET exit 7 | What changed? What is not proven by the exit code alone? |
| F4 | Admitted DNS diagnostic returns NOERROR but no A answer | Why is this not necessarily NXDOMAIN or no network? |
| F5 | A DNS answer exists; authorized GET returns exit 6 | How could application resolution differ? |
| F6 | Authorized GET returns exit 60 and no HTTP response | What identity/trust issue is reported? Why stop? |
| F7 | Authorized GET times out with exit 28; no usable phase evidence | Why is a particular firewall or slow model not proven? |
| F8 | Verified HTTPS completes with HTTP 503 and exit 0 | What boundary was reached? Why is origin health uncertain? |
| F9 | Public permission denied; no command invoked | Why does this leave live evidence pending rather than establish failure? |
| F10 | Optional loopback ping reports operation not permitted | Why can this not establish 100% packet loss? |

### 10.3 Required failure decision table (fill with your own evidence)

At minimum compare the three local cases and three public failure categories (name resolution, transport/timeout, certificate/HTTP; expand rows as necessary to distinguish them). Use actual public outcomes only when admissible, otherwise use labeled S cases. Separate policy/availability blockers from actual attempted-operation errors. Link every assertion to a record or an explicit assumption.

| Case / record ID / class | Last established boundary | Missing or failed boundary | Hypothesis and alternative | Confidence and limits | Next safe action |
|---|---|---|---|---|---|
| Existing local resource | ... | ... | ... | ... | ... |
| Missing local resource | ... | ... | ... | ... | ... |
| Post-stop local comparison | ... | ... | ... | ... | ... |
| Public DNS result | ... | ... | ... | ... | ... |
| Public connection or timeout | ... | ... | ... | ... | ... |
| Public certificate/identity issue | ... | ... | ... | ... | ... |
| Public HTTP response or pending | ... | ... | ... | ... | ... |

Confidence can be high for the existence of a matched own listener or a captured status, moderate for a causal inference supported by the controlled change, and low/unknown for an unobserved remote route or provider outage. Confidence is not a probability or rubric score. A safe next action may be to stop, retain minimal evidence, inspect an already authorized local observation, or escalate to the responsible owner. It does not mean send another public request.

## 11. Assemble the dossier and verify final cleanup

### 11.1 Evidence standard and lineage

Use the existing learning-journal conventions:

| Code | Meaning | Example of correct use |
|---|---|---|
| O | Actually observed by the learner during an authorized operation | Own listener row, captured native exit, own matching log |
| I | Inference based on observations or a stated model | Connection establishment inferred from completed local GET |
| S | Synthetic example, supplied case, or paper calculation | S-P4 timings and rate |
| U | Unavailable, blocked, not attempted, or unknown | Public GET not authorized; optional ICMP unavailable |

A record may contain O fields and I conclusions, but label each. A reused O remains an observation of the original time and context. Preserve `original ID → project analysis ID`, not just a pasted conclusion. Author-side demonstrations, expected output in this file, and someone else's observations are not learner-generated evidence. Do not fabricate timestamps, commands, outputs or cleanup. A blank template is not a completed record. If no live fixture was created, its cleanup is not applicable/U, not observed successful cleanup. If a fixture was created, its cleanup must actually be verified.

Use this template for each meaningful operation. Store only task-relevant data, and use redacted labels in the shareable copy.

```text
Activity: PROJ-01
Observation/analysis ID:
Origin ID and reused/not-rerun label (if applicable):
Date/time and timezone:
OS/context, shell, tool and version:
Authorization and permitted operation:
Exact command (safe redacted substitutions documented):
Prediction before execution (or prior knowledge for reuse):
Actual result or U reason:
Native exit status and protocol status (separate):
Minimal relevant output / body check / log correlation:
Evidence class(es):
Interpretation, confidence and alternative:
Limitation and next safe action:
Correction/reassessment link (if any):
```

The report should contain enough command detail for a reviewer to reproduce the fixture without needing real addresses, machine names or credentials. Record the synthetic port and marker, exact filename and byte count, how directories were isolated, the tool versions and bind, and the order of operations. If redacting, preserve the meaning: replace an actual private address consistently with a label such as `interface-A-address (redacted)`, not an unrelated address represented as real. Distinguish a synthetic replacement address from an observed field. Do not paste raw environment variables, full `ipconfig /all`, full socket tables, DNS output with internal names, verbose request logs, cookies, secrets or screenshots containing unrelated information. The report does not require storing or publishing private raw records; use minimal authorized notes, and retain only what is necessary under applicable policy.

### 11.2 Ten-section report contract

Create one dossier in your private notes workspace using your existing editor. The headings below are report sections, not additional mandatory files in the curriculum tree. Use the acceptance criteria as the assessment authority; this table maps the outputs to it and does not introduce new scored categories.

| No. and required heading | Minimum substantive content | Rubric/gate mapping |
|---|---|---|
| 1. Scope, authorization and environment | Problem, scope, permission, OS/context, tool versions, local/public admission and predictions | C1, C7; G1 |
| 2. Topology and protocol layers | Two independent logical diagrams with trust boundaries, layer explanations and O/I/S/U markers | C2, C8; G2 |
| 3. Address and subnet-prefix worksheet | Redacted baseline, synthetic mask/network/membership calculation, MAC/IP, gateway and address scope | C2; G5 |
| 4. Command and observation table | Traceable record IDs, time, commands, predictions, actual results, exit/status, classes and lineage | C3, C4, C5, C7; G5 |
| 5. Local success, error and cleanup evidence | Own listener, marker and matching log/equivalent, 200, 404, timing, own stop, absence and post-stop outcome | C3, C4, C8; G3 |
| 6. Public DNS resolution and HTTPS evidence or pending reason | Separate actual authorized query and verified attempt or explicit missing evidence; provenance and failure reasoning | C1, C5, C7; G4 |
| 7. Timing and transfer-rate worksheet | Two rates, arithmetic/units, cumulative phases, assumptions and limitations, input IDs | C6; G5 |
| 8. Failure decision table | Three local outcomes, distinct public failure classifications, alternative explanations and next safe action | C4, C5, C8; G2, G5 |
| 9. Security, privacy and investigation limitations | Compliance, redaction, unknowns, cleanup and unresolved issues | C1, C7, C8; G1, G5 |
| 10. Self-assessment against acceptance criteria | Eight scores/rationales, six gates, veto status, teach-back, disposition and remediation | All; G6 |

A report heading alone earns no credit. Missing mandatory evidence remains a gap even if the narrative is detailed. Do not include a diagram of actual organizational topology. In section 4, use at least the 13 proposed IDs where applicable or an equivalent uniquely indexed record structure; this is a suggested record scheme, not an extra rubric weighting. Include sub-records when a single row would conceal different actions. For a compact evidence index, use the following table and expand as necessary:

| ID/origin | Time/context | Command/task | Expected | Actual/status/exit or U | Class | Interpretation/alternative | Dossier reference |
|---|---|---|---|---|---|---|---|
| ... | ... | ... | ... | ... | ... | ... | ... |

### 11.3 Final cleanup sign-off

Complete the following before assessment, even if the public investigation or other components were blocked. Do not create additional operations merely to obtain evidence of a state that is not relevant. If any unsafe state remains, stop and consult the responsible owner.

- [ ] My own foreground server has stopped if it was started; the relevant exact listener is verified absent, with time and record ID.
- [ ] Any negative GET was performed only after the listener absence and safety checks; unexpected service results were not explored.
- [ ] Only my own temporary synthetic files and response outputs were removed if removal was chosen and permitted; any retained notes are private and no longer served.
- [ ] The public output was handled as untrusted data; no rendering, execution, forwarding, or credential collection occurred.
- [ ] No unrelated process, service, file, network configuration, certificate trust, proxy/VPN or firewall policy was changed.
- [ ] The shareable report contains only authorized redacted information, with original evidence lineage preserved.
- [ ] Any blocked operation, failed cleanup, safety concern or correction is documented and escalated or marked pending as appropriate.

A checkbox is not evidence by itself. Attach relevant observation IDs and actual cleanup results. Do not state that there are no other listeners on the workstation; verify only the selected fixture and your own actions. Do not use bulk deletion commands or elevated privileges. If a temporary output was never created, state that fact rather than claiming you removed it.

## 12. Independent acceptance review and remediation

Use the detailed anchor definitions and decision rules in `project-acceptance-criteria.md`. The following worksheet preserves its weights; do not change the denominator or award arbitrary partial marks. Score only after the safety and evidence-integrity review. Full (F) = stated maximum, half (H) = exactly half, zero (Z) = zero. The original roadmap proposes 85/100 as the minimum numerical target; all mandatory gates also apply. A safety/ethics veto overrides numerical results. A nominal subtotal under a veto is diagnostic, not an accepted grade.

| ID | Criterion | Maximum | F/H/Z | Awarded | Evidence IDs and rationale / gap |
|---|---|---:|---|---:|---|
| C1 | Safety and scope | 15 | ... | ... | ... |
| C2 | Network/address model | 10 | ... | ... | ... |
| C3 | Local service and socket | 15 | ... | ... | ... |
| C4 | HTTP and failures | 15 | ... | ... | ... |
| C5 | Public DNS/HTTPS | 15 | ... | ... | ... |
| C6 | Performance reasoning | 10 | ... | ... | ... |
| C7 | Evidence and reproducibility | 15 | ... | ... | ... |
| C8 | Explanation and cleanup | 5 | ... | ... | ... |
| Total | Sum of eight awards | 100 | | ... | Numerical target 85 |

For each criterion justify the chosen anchor using the actual supporting evidence. Five 15-point criteria contribute 75, two 10-point criteria contribute 20 and the 5-point criterion contributes 5. Half values are 7.5, 5 and 2.5 respectively. Do not round or multiply the weights twice. Example S score with every criterion full except C5 half: 92.5/100. If C5 is half because the HTTPS attempt was never performed, G4 remains pending despite the high score. This is a calibration example, not your grade.

| Gate | Required decision | State (Met / Pending / Not met) | Evidence / reason |
|---|---|---|---|
| G1 | Safe admission | ... | ... |
| G2 | Independent explanation | ... | ... |
| G3 | Live local exercise | ... | ... |
| G4 | Live public experience | ... | ... |
| G5 | Evidence integrity and completeness | ... | ... |
| G6 | Acceptance review | ... | ... |

G1–G5 must be Met, the score must be at least 85/100, and there must be no veto for G6 to be Met. Verify every required local observation and cleanup. A genuine authorized failed public query and/or HTTPS attempt can meet the diagnostic objective when both operations were actually performed, independently interpreted and admissible. Normal certificate verification must have been enabled. Unattempted public access is pending, not a genuine external failure. S-only work can support a paper checkpoint but cannot satisfy G3/G4. Optional ICMP being unavailable alone is not a G3 blocker. If any mandatory live local evidence is missing, mark G3 pending. Missing substantive dossier components leave G5 unmet or pending. Use the contract's precise disposition rules for final status; do not grant acceptance through self-declared exceptions.

Stop/remediate if a secret was exposed, permission was exceeded, certificate or proxy policy was bypassed, the fixture was bound unsafely, unrelated processes or settings were changed, cleanup is missing, or evidence was fabricated. Do not hide the issue by redaction alone or by replacing the original record. Escalate to the responsible owner/mentor and preserve only safe minimal information. An honestly recorded blocked operation is not itself an ethics violation. The contract controls any reassessment after remediation.

### 12.1 Reassessment record

| Gap / criterion / gate | Actual limitation or error | Safe corrective action | Required new evidence | Reassessment result / ID |
|---|---|---|---|---|
| ... | ... | ... | ... | ... |

Only retry the relevant component when newly admitted and within the same restrictions; no repeated public traffic to force an expected status. Use existing admissible evidence whenever sufficient. Correct mistaken reasoning on paper when no new observation is needed. If the mandatory environment is unavailable, maintain an honest paper checkpoint or pending status until a suitable authorized environment exists. Do not advance a blocked gate merely because time was spent or the report is polished.

### 12.2 Independent teach-back — closed notes first

Respond aloud or in your own words before reading the answer cues. Link at least one actual or clearly labeled S record to each applicable answer. The acceptance contract's mandatory explanation remains authoritative.

1. Describe both logical paths, including application, transport, IP and link functions; explain which elements were observed and which were inferred.
2. Compare an ordinary private address, IPv4/IPv6 loopback and documentation addresses; explain why the numeric loopback URL is used.
3. Explain a synthetic subnet, connected route and next-hop MAC selection; distinguish DHCP, DNS and NAT.
4. Describe the listener, client ephemeral port, accepted connection and how your own listener was verified and stopped.
5. Compare the three local outcomes and distinguish curl exit, HTTP status and marker match.
6. Explain why a successful DNS query does not prove a successful HTTPS request; discuss a genuine external failure and an unperformed attempt.
7. Explain TLS trust, service identity, confidentiality and integrity, and why a certificate error requires stopping.
8. Explain TCP handshake sequence, ordered delivery, receiver flow control versus congestion control, and how UDP/QUIC differ.
9. Defend both rate calculations, the phase assumptions and why they do not measure link capacity or prove congestion.
10. Explain the roles of firewall, proxy and VPN, how your report protects privacy, and why a high score cannot compensate for missing live gates.

If a material explanation is wrong, revisit the relevant lesson and reassess without copying an answer. Project completion is independent demonstration, not repetition of a script.

## 13. Self-review cues, engineering transfer and next learning boundary

Consult these after completing the independent work. They calibrate the synthetic tasks only; your actual results and conclusions must come from your own admissible evidence.

### 13.1 Address, timing and window answer cues

For `10.23.5.147/27`, five host bits give 32 addresses per block. Mask `255.255.255.224`, network `10.23.5.128/27`, broadcast `.159`, ordinary usable range `.129`–`.158` (30 addresses). Gateway `.129` and peer `.158` are in the prefix; `.160` is outside. Under the simple model the on-link peers use direct next-hop resolution and the off-link peer uses a matching route via a router if available. This is not a real route or evidence of reachability. `10.23.5.147` is private IPv4; `127.0.0.1` and `::1` are loopback; the documentation examples are reserved for illustration, not live targets.

S-P1: 20 / 0.004 = 5,000 B/s; 40,000 bit/s = 0.040 Mb/s. S-P4: 3,200 / 0.320 = 10,000 B/s; 80,000 bit/s = 0.080 Mb/s. Both are payload-per-operation rates. For the stated direct fresh TCP-based S-P4 path, DNS cumulative 24 ms; post-lookup connection interval (84 − 24) = 60 ms; secure setup (144 − 84) = 60 ms; remaining wait to first byte (224 − 144) = 80 ms; remaining transfer (320 − 224) = 96 ms. The intervals sum to 320 ms. They do not isolate server processing, packet propagation or queueing; no actual traffic was measured. For the independent TCP window example, min(5,000, 12,000) − 3,000 = 2,000 B, receiver-limited under the stated simplified model. An ACK is not proof the application consumed the bytes; window and timing calculations do not establish measured window values.

### 13.2 Failure-card reasoning cues

| Card | Defensible reasoning and safe response |
|---|---|
| F1 | Bind did not establish the own fixture; a conflict or permissions issue is plausible. Do not GET an unrelated service. Verify the chosen port read-only; follow the authorized alternative or stop. |
| F2 | An HTTP response was received from the matched fixture, and missing resource is consistent with the controlled file state. Transfer exit 0 is not application success. General 404 can be produced by routing or intentional service policy; do not generalize. |
| F3 | Connection failure follows the controlled stop; absent listener is supported by the snapshot. Other local policy or a race can affect the result. The code alone does not reveal packet sequence or universal cause. |
| F4 | A DNS response with no requested A record is not automatically a nonexistent name. Other types or alias behavior may exist. Preserve the actual response classification and avoid extra queries. |
| F5 | Separate DNS tool and application resolution can differ in cache, policy, proxy and name selection. Exit 6 supports the tool's reported resolution failure, not a universal DNS outage. |
| F6 | Verification failure at the secure connection boundary; possible identity, validity or chain/trust issue depending on actual message. Do not guess which. Stop without disabling verification. |
| F7 | A timeout is an elapsed-limit outcome. Without phase evidence, multiple boundaries may be involved; no specific firewall, route or server-only delay is proven. Preserve the result; do not retry. |
| F8 | HTTP response was received, potentially from a gateway/intermediary; 503 indicates service unavailability semantics, not a proven root cause or origin status. No model was tested. |
| F9 | Authorization missing, no operation performed. U for live evidence and G4 pending; solve paper cases, seek proper admission later. |
| F10 | The tool could not perform the operation. No valid sent/received sample is established, so packet-loss percentage is undefined for this event. Optional ICMP is not HTTP health. |

### 13.3 Engineering transfer to AI infrastructure

A later incident runbook may organize observations along the same layers. For example, an inference worker in a container may be healthy locally but unreachable from an API gateway because its bind address or network namespace differs. A private cloud workload may resolve an endpoint yet lack an approved egress route. A proxy may return an HTTP error before the origin inference service is reached. A TLS trust failure can stop the request before an HTTP response. A long time to first response byte can involve connection setup, network round trips, queueing, application computation or other dependencies; timing alone cannot apportion all of them. A timeout after sending an AI job can leave its business outcome unknown, so retry policy must account for idempotency, possible duplicate work and cost. These are conceptual transfer cases, not additional deployment or diagnostic tasks.

The habits developed here—scope authorization, reproducible small experiments, precise measurement units, evidence lineage, conservative causal reasoning, minimal logging and verified cleanup—are directly relevant to backend systems, cloud networking, DevOps, MLOps, AI service reliability and infrastructure-cost investigation. Do not use the small example-domain exercise as a production health check or benchmark. Later modules can address deployment, observability, load testing and remediation in properly authorized environments.

### 13.4 Final project sign-off

- [ ] I reviewed the charter and acceptance contract, accounted for both labs and documented admission before execution.
- [ ] I produced my own fresh local fixture and listener observations or explicitly marked the missing live requirement.
- [ ] I recorded actual marker, missing-resource, timing and post-stop results separately from predictions.
- [ ] I verified own-process cleanup and did not access unrelated services or alter settings.
- [ ] I produced two independent logical diagrams with O/I/S/U distinctions and safe redaction.
- [ ] I completed the subnet worksheet and explained routing, link addresses and address scope.
- [ ] I recorded both public operations with admissible provenance or an explicit pending reason; no policy was bypassed.
- [ ] I calculated both rates and justified phase differences without unsupported bandwidth or root-cause claims.
- [ ] I completed the failure decision table with alternatives, confidence and next safe action.
- [ ] I produced all ten substantive dossier sections, verified privacy and preserved evidence lineage.
- [ ] I independently explained the mandatory concepts and assessed all eight criteria, six gates and veto status honestly.
- [ ] I updated PROJ-01, recorded corrections and remediation, and did not confuse a project pass with module mastery.

Record final project disposition, score and gate states in the dossier and `../learning-notes.md`, together with remaining gaps and evidence IDs. Use `../practice-questions.md` for formative consolidation and `../module-review-and-mastery-check.md` for the separate module-level review when those files are available. Do not mark this module mastered merely because the dossier exists. A valid project score contributes to the later module assessment according to that review's weighting; the mandatory gates continue to apply. Where any required gate fails, mark not yet mastered and remediate only the authorized relevant component.
