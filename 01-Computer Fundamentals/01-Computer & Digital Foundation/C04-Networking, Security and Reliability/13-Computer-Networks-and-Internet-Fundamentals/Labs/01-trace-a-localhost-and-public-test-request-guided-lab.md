# Guided laboratory 01 — Trace a localhost and public test request

| Field | Learning context |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `13-Computer-Networks-and-Internet-Fundamentals/` |
| File | `Labs/01-trace-a-localhost-and-public-test-request-guided-lab.md` |
| Activity ID | LAB-G |
| Level | Beginner — guided integration of lessons 01–17 |
| Central question | At which boundary did a request succeed or fail, and what evidence supports that conclusion? |
| Deliverable | Private, redacted investigation record, two diagrams, timing worksheet and cleanup record |

## 1. Purpose, outcomes and prerequisites

A client reports that an AI inference endpoint is not responding. The symptom alone cannot tell us whether the application is running, the name resolves, a connection is permitted, a certificate is trusted, or the server has returned an application error. This lab develops the habit of separating those questions before changing anything. You will use a harmless local text fixture rather than a real AI API, and, only when separately authorized, a single ordinary request to a documentation domain. No code authoring, account, paid API, administrator privileges or software installation is required.

By the end, you should be able to:

- Identify a loopback interface, an ordinary interface if present, its address/prefix or mask, and the presence or absence of a visible default route.
- Distinguish ICMP echo observations from TCP connection and application health.
- Create and safely stop a foreground HTTP server restricted to IPv4 loopback and an isolated synthetic directory.
- Verify the listener's address, port, TCP state and ownership, then relate them to a client request.
- Compare a successful HTTP 200 response, an HTTP 404 response and a connection failure after stopping the fixture, without equating an HTTP status to a native command exit code.
- Interpret cumulative curl timing fields, with correct units, assumptions and limitations.
- When authorized, query the configured DNS resolver for `example.com` and make one bounded HTTPS GET using normal certificate verification and approved egress policy.
- Explain the local and remote request paths in terms of application, transport, Internet and link layers; distinguish observations from inferences about actual packet exchanges.
- Preserve reproducible, minimal and redacted evidence, report unknowns honestly, and verify cleanup.

### 1.1 Readiness gate

Study `../README.md`, `../learning-notes.md`, `README.md` in this folder, and all theoretical lessons 01–17. Review the original module 00 safe-lab instructions and module 11 shell guidance if supplied. Read `../Projects/README.md` and `../Projects/project-acceptance-criteria.md` before formal practical execution, as required by the module study order. If those documents are not yet available, preparation and paper reasoning are possible; formal execution remains pending until they can be reviewed. Do not invent missing acceptance conditions.

Check the following knowledge without opening notes first. If an answer is uncertain, revisit the indicated lesson rather than trying random commands.

| Readiness question | Expected understanding | Revisit lesson |
|---|---|---|
| What does `127.0.0.1` identify? | IPv4 loopback in the current networking context; not the router or another host. | 05–06 |
| What does `/24` represent? | 24 leading prefix bits; not a port number. | 05 |
| Is a default route required for a loopback request? | No ordinary remote next hop is needed. | 06–07 |
| Does DHCP perform DNS resolution? | No; DHCP can provide DNS configuration; resolution is a separate function. | 08–09 |
| What identifies a TCP listener? | Local endpoint, TCP protocol, listening state and networking context. | 10–11 |
| Can TCP succeed while HTTP returns 404? | Yes; the application can return an error over a working connection. | 12 |
| What does verified HTTPS add? | Protected transport and authenticated service identity under the trust policy. | 13 |
| Does curl's total time equal RTT? | No; it is the duration of the transfer operation. | 14 |
| Can a proxy affect DNS and connect timing? | Yes; the connected endpoint and resolution path may differ. | 15–16 |
| What do TCP's two windows protect? | Receiver capacity (`rwnd`) and network path (`cwnd`). | 17 |

Suggested study approach: plan and predict; execute one admitted operation at a time; record observations immediately; explain what they establish; compare with the answer guide only after reasoning; clean up. The local part can be completed in one supervised or self-directed session after admission. The public part is conditional; its failure or unavailability is not a reason to repeat requests. Work at a pace that permits correct evidence capture.

## 2. Safety and authorization contract

Use only your own authorized device and an approved private workspace. The local phase permits inspection of your own OS configuration, two loopback ICMP requests if permitted, one temporary server on `127.0.0.1`, inspection of its TCP listener, and the documented requests to your own fixture. The public phase permits ordinary DNS resolution of `example.com` via the configured resolver and one small HTTPS GET to `https://example.com/`, subject to the separate admission gate. `example.com` is a reserved documentation domain; its web service is best effort, not a testing service or production dependency. A single manual educational request is the maximum in this lab, not an invitation to automate probes.

| Boundary | Allowed | Not allowed |
|---|---|---|
| Local configuration | Read-only address, route and socket observations | DHCP release/renew; DNS, route, adapter, firewall, VPN, proxy or trust-store changes |
| Local endpoint | Own IPv4 loopback fixture, one selected high port | Wildcard, LAN, public bind; port forwarding; other users' services |
| ICMP | Two requests to `127.0.0.1` only, if allowed | Gateway/public ping requirement, address-range probes or repeated tests |
| Public access | Configured resolver; permitted DNS lookup; one bounded GET | Other target, scanning, redirects, repeated retries, deliberate failure traffic, throughput testing |
| Credentials | None supplied or injected by this exercise | Tokens, passwords, cookies, authorization headers, private payloads or logging secrets |
| Tooling | Already-installed tools, normal privileges | New installation, administrator elevation, packet capture, security bypass |

**Stop immediately** if the bind scope is uncertain or unexpected, the port belongs to another process, policy is unclear, a tool needs elevated rights, the workspace contains unrelated files or links, a certificate check fails, or a public command is configured to exceed the approved scope. Stop only your own foreground process if it is running. Do not attempt to fix environmental issues by changing settings. If a result is unavailable, mark that component U and use the paper fallback; do not represent a synthetic response as observed.

Local proxy bypass is permitted only for this numeric same-context loopback fixture and only if local policy allows it. Public requests must preserve approved proxy and certificate configuration; no bypass is permitted. If approved access requires credentials or behavior incompatible with this credential-free exercise, request an approved equivalent within scope or leave the public step pending.

### 2.1 Evidence classifications

| Label | Meaning | Example |
|---|---|---|
| O | Observed by you in this run, from the authorized environment | Actual listener row, actual HTTP status, actual exit status |
| I | Inferred from identified evidence | Connection establishment inferred from a successful direct HTTP transfer |
| S | Synthetic or expected, not measured | Paper timing values and predicted 404 |
| U | Unavailable, blocked, unknown, or not applicable (state which) | DNS tool absent; remote router path unknown; TLS absent on plain HTTP |

An actual error is O, not U, if you genuinely observed it. The cause may remain I or U. For example, a command can return a connection error while you have insufficient evidence to decide between an absent listener and a filtering policy. A calculation from your actual observations is I, linked to the original O measurements. A supplied example or mentor-side run is not your personal observation. Reused evidence retains its original observation ID and is explicitly marked reused.

## 3. Preflight: prepare the workstation and the record

### 3.1 One networking context, two terminals

Choose one supported environment: Windows PowerShell, Linux shell or macOS Terminal. Server and client must run in the same host/network namespace. A VM, container or WSL environment may have a different loopback from its host; do not rely on host bridging or port forwarding. If you choose WSL, both terminals must be in the same Linux networking context, not one PowerShell terminal and one WSL terminal. Use a normal account. Existing isolation or sandbox restrictions take priority over these instructions.

```text
Authorized workstation / one networking context
  private workspace (not a served directory)
    net13-fixture/               Terminal A working directory
      index.html                 sole synthetic served file
    net13-notes/                 Terminal B working directory
      local-body.txt             created later, if admitted
      public-body.txt            created later, if admitted
      private investigation notes

  Terminal B curl  ---> OS IPv4 loopback ---> Terminal A Python HTTP server
                         127.0.0.1:8765
```

The directory names are examples, not new curriculum files. Create the directories manually in your already authorized workspace using your existing file manager. Choose fresh names if either exists; never overwrite or repurpose an existing folder. Keep notes outside the served directory and outside any public repository. Do not use the home directory, Downloads, a repo or a shared folder as the server root. Ensure the directories and file are ordinary, not symlinks, shortcuts or junctions pointing elsewhere. If you cannot establish this with your familiar tools, stop. The simple HTTP server can serve accessible files under its root and follow symbolic links; this is why binding alone is insufficient protection.

### 3.2 Select installed tools

Use the version command appropriate to your environment. Run only one Python variant that works and is confirmed as Python 3. `py --version` is a launcher example on Windows; `py -3 --version` confirms the specific interpreter to use. On Unix use `python3 --version`. If your available executable is `python`, use `python --version` to confirm version 3. Verify the curl executable with `curl --version` on Unix or `curl.exe --version` in PowerShell. Do not use a PowerShell alias for a different HTTP client. Consult installed help/manuals without making test requests; Python's `-m http.server --help` and curl's `--help all` are examples. Record relevant versions and whether the required options exist. Do not install a missing tool.

| Task | Windows PowerShell | Linux | macOS (conditional) |
|---|---|---|---|
| Address configuration | `ipconfig` | `ip addr show` | `ifconfig` |
| Visible routing table | `route print` | `ip route show` | `netstat -rn` |
| Loopback echo | `ping -n 2 127.0.0.1` | `ping -c 2 127.0.0.1` | `ping -c 2 127.0.0.1` |
| TCP listeners | `netstat -ano -p tcp` | `ss -ltn` | `lsof -nP -iTCP:8765 -sTCP:LISTEN` |
| DNS lookup (public gate only) | `nslookup example.com` | `dig +time=2 +tries=1 example.com A` or `nslookup example.com` | `dig +time=2 +tries=1 example.com A` or `nslookup example.com` |
| HTTP client | `curl.exe` | `curl` | `curl` |
| Native exit status | `$LASTEXITCODE` | `echo $?` | `echo $?` |
| Working directory | `Get-Location` | `pwd` | `pwd` |

The Linux route command primarily shows the IPv4 main table by default; do not treat it as a complete inventory of IPv6 or policy routes. Windows and macOS formatting differs. Confirm macOS options locally. If listener visibility is incomplete, no-match output is not sufficient to establish a port is unoccupied. `lsof` can be limited by permissions and can return nonzero if no matching files are found; distinguish no match from an error. Use an already approved equivalent only if it can establish the necessary address, state and ownership evidence without elevation. If not, stop the live local fixture work.

If Python is unavailable, use only an authorized mentor-provided equivalent loopback fixture with the same safety guarantees, or leave live work pending. If curl is unavailable, an existing browser may be used for the exact positive and missing-file loopback URLs under the same isolation and policy; browser status evidence requires an already familiar status display such as developer tools, and incidental browser requests/cache behavior can differ. If the browser cannot respect the admitted scope, do not use it. Do not claim curl exit codes or timing fields from a browser. The public command requires an admitted curl or mentor-approved equivalent; the browser fallback is not a substitute for public size/time controls.

### 3.3 Prepare a private evidence record before running commands

Use the LAB-G section and observation template in `../learning-notes.md`. The following table is a blank planning worksheet; add separate records for individual commands, failures and cleanup. Fill prediction first; fill actual only after execution. Do not copy synthetic expected outputs into the actual column.

| ID | Planned observation | Prediction and reason | Actual / evidence label | Exit code / limitation |
|---|---|---|---|---|
| LAB-G-01 | Interface configuration | | | |
| LAB-G-02 | Routing table | | | |
| LAB-G-03 | Loopback ICMP | | | |
| LAB-G-04 | Workspace and selected port precheck | | | |
| LAB-G-05 | Own server startup and listener | | | |
| LAB-G-06 | GET existing path | | | |
| LAB-G-07 | GET missing path | | | |
| LAB-G-08 | Fresh GET timing fields | | | |
| LAB-G-09 | Own server stopped, listener absent | | | |
| LAB-G-10 | Permitted GET after stop | | | |
| LAB-G-11 | Authorized DNS lookup (conditional) | | | |
| LAB-G-12 | Authorized HTTPS GET (conditional) | | | |
| LAB-G-13 | Final cleanup and residual files | | | |

Each record needs date, time/timezone, OS/shell/tool version, authorization scope, exact command (redacted as necessary), prediction, actual outcome, native exit status or reason unavailable, evidence label/origin, interpretation, alternative explanation, confidence with reason, next safe step, and cleanup if relevant. Capture exit status immediately after the native command; do not execute another command first. A shell command exit code is not a protocol status. If you interrupted a command, label interrupted, not timeout unless the tool actually reports a timeout.

Record only necessary fields. Do not copy a full configuration dump, socket listing, verbose HTTP log, cookie/header values, credentials, private paths, hostnames, assigned public/private IPs, MACs or unrelated process information into the journal. Use `local-interface-A`, `gateway-present`, `[redacted-address]`, `[redacted-hostname]`, and `own-fixture` consistently. Preserve the explicit loopback address and synthetic examples. Public DNS results can be recorded by record type and count rather than actual returned IP addresses. If redaction removes needed context, state the limitation. Keep raw output only if specifically authorized in a separate protected area, and minimize retention. Do not share screenshots of entire terminals.

## 4. Part A — Baseline and safe local setup

### Step 1 — Inspect local configuration and routes (LAB-G-01/02)

**Question:** What networking configuration is visible in this environment before we start a service?

In terminal B, run the address and route commands for your OS from §3.2 separately. Record each native exit status immediately. Do not use mutation commands or `ipconfig /all` for this task. Look for the following privately:

- A loopback interface/address if shown. Some default displays omit explicit loopback details; do not assume absence of loopback from a missing row.
- One ordinary interface if present, an IPv4 mask or prefix, and an IPv6 address/prefix if shown. Interfaces may be virtual or inactive; an address alone does not prove connectivity. Do not reveal the actual addresses.
- A visible default route or gateway: e.g. `default via ...` in a Linux IPv4 route display or destination `0.0.0.0` with mask `0.0.0.0` in a Windows IPv4 route display. IPv6 default routes use `::/0`. Multiple default entries can coexist; do not infer the actual route of the future public request solely from this snapshot.

| S — illustrative redacted field | Interpretation |
|---|---|
| `loopback: 127.0.0.1/8` | IPv4 loopback address and prefix (the exact representation varies) |
| `local-interface-A: [redacted-address]/24` | An interface address with 24 prefix bits |
| `gateway-present` | A default route/gateway indication was visible, not verified reachable |

If configuration is unavailable, record U with reason; if an actual command fails, record its actual failure as O and the missing configuration as U. Do not elevate privileges. On a loopback-only environment, the local lab may still be possible if the remaining local admission conditions are met.

**Paper calculation (S):** A hypothetical host `192.168.50.23/24` has mask `255.255.255.0` (24 leading ones), prefix network `192.168.50.0/24` and 8 host bits. There are `2^8 = 256` addresses in the prefix, with 254 conventional usable host addresses on an ordinary IPv4 broadcast subnet. These are not claims about your actual configuration. The local URL uses `127.0.0.1`, so it does not need the hypothetical gateway. Prefix information supports route reasoning but does not diagnose DHCP or DNS on its own.

### Step 2 — Perform bounded loopback ICMP if permitted (LAB-G-03)

Predict whether an ICMP echo reply is expected. Run only the two-request command for your platform in §3.2. Capture exit status and the actual summary; if the command hangs or fails unexpectedly, interrupt safely and record. Do not ping the gateway, public host, other devices or address ranges. Do not retry to force a reply.

A successful loopback reply establishes that the observed ICMP request/reply operation worked in this context. It does not establish that TCP port 8765 is listening or that any HTTP endpoint exists. A missing reply could result from policy, runtime restrictions, unsupported ICMP or another issue; it is not proof that the entire networking stack is broken. A command error is not the same as measured packet loss.

S example: two echo requests, two replies, RTT samples 0.20 ms and 0.40 ms. Observed loss in this hypothetical sample = `(2 - 2) / 2 × 100 = 0%`; sample mean RTT = `(0.20 + 0.40) / 2 = 0.30 ms`. Two samples do not characterize WAN performance or establish future reliability. If the tool does not send any requests successfully, do not compute a loss percentage with an invented denominator.

### Step 3 — Create a fresh synthetic fixture (LAB-G-04)

In your private workspace, create an empty `net13-fixture` folder and a separate private `net13-notes` folder as described in §3.1. Use an existing plain-text editor to save exactly one file in the fixture: `index.html`, with this text (no private data):

```text
network-lab-ok
```

The marker has 14 ASCII characters, so it occupies 14 bytes in plain ASCII/UTF-8 without BOM or trailing newline. A newline or BOM changes file size; record actual byte count when relevant, and compare the text according to the file you actually created. Do not use rich-text format. Check that the name is not accidentally `index.html.txt`, that `missing.txt` does not exist, and that there are no other files, hidden files, links or folders in the fixture. Do not serve the notes directory.

Open terminal A in the fixture folder and terminal B in the notes folder, both in the same networking context. Use `pwd` or `Get-Location` to verify each working directory privately. If you cannot verify both, stop. The current working directory is the default server root; a wrong directory could expose unrelated files even on loopback.

### Step 4 — Check the chosen port and start the foreground server (LAB-G-04/05)

Inspect the listener table using the OS command in §3.2. Locate only the selected local port 8765, checking both relevant address families where visible. On Windows, check the exact local-address port, not merely a substring anywhere in a row or a foreign port. On Linux, examine local address/port and state; do not interpret the peer wildcard as the server's bind address. On macOS, use the selected port in the `lsof` command and verify visibility. If another process owns the port, never stop it; select another authorized unused high port, e.g. 8766, after checking it, and substitute it in every subsequent server command, listener filter, URL, diagram and evidence record. If ownership or visibility cannot be established, stop and seek approved guidance. Precheck is advisory; another process can bind before you do.

From terminal A, in the verified fixture directory, run exactly one of these commands for the Python 3 executable you checked. On Linux/macOS:

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

On Windows PowerShell, choose the installed launcher or executable, not both:

```powershell
py -3 -m http.server 8765 --bind 127.0.0.1
```

```powershell
python -m http.server 8765 --bind 127.0.0.1
```

Use `python` on Unix only if previously confirmed as Python 3 and substitute it for `python3`. `-m http.server` starts the standard-library module; `8765` selects a TCP port; `--bind 127.0.0.1` restricts the listener to IPv4 loopback; the working directory is the served folder. Keep terminal A foregrounded. Do not detach the server or create a background service. Do not approve a request to change firewall permissions; stop if startup would require such a change. If startup fails with address-in-use or a permissions error, record it, do not contact the existing process, and stop or choose an approved unused port only after a fresh precheck. Do not repeat attempts indiscriminately.

S expected startup line (exact text varies):

```text
Serving HTTP on 127.0.0.1 port 8765 ...
```

This line alone is not sufficient to verify scope. Never bind to `0.0.0.0`, `::`, a LAN address, a public interface or a forwarded tunnel. If startup output is unexpected, stop your own process with Ctrl+C. Python's simple HTTP server is a temporary teaching fixture, not a production deployment. Loopback reduces exposure to other hosts but is not authentication: other local processes in the same context may be able to connect. Serve synthetic content only.

## 5. Part B — Verify the listener and investigate local HTTP

### Step 5 — Verify the actual listening socket (LAB-G-05)

Keep terminal A running. From terminal B, use the listener command in §3.2 again. Examine the selected port. The expected local endpoint is exactly `127.0.0.1:8765` (or your consistently substituted port), with TCP LISTEN/LISTENING state. Confirm that the newly started server is yours, using the foreground startup context, precheck and available owner information. Where owner identification is needed, Windows `netstat -ano -p tcp` provides a process ID; Linux `ss -ltnp` may show your own process; macOS `lsof` may show process ownership. Do not elevate or retain unrelated process details. A process ID is not a port number. If you cannot establish that the observed endpoint belongs to your fixture and is loopback-only, stop your own server and mark the live operation blocked.

The following rows are deliberately simplified synthetic examples, not tool output from your machine.

| S — local endpoint | State | Decision |
|---|---|---|
| `127.0.0.1:8765` | LISTEN | Expected IPv4 bind; still verify ownership |
| `0.0.0.0:8765` | LISTEN | Unsafe for this exercise; stop own server |
| `[::]:8765` | LISTEN | IPv6 wildcard, not the required IPv4 loopback bind; stop own server |
| `[::1]:8765` | LISTEN | IPv6 loopback, different from required IPv4 fixture |
| `127.0.0.1:8765` | ESTABLISHED | A connection state, not evidence of a listening socket |

In `ss` output, a peer address of `0.0.0.0:*` for a listener does not mean its local bind is wildcard; read the local address column. In Windows output use the local address column and the LISTENING state. Retain only the necessary endpoint, protocol, state and evidence of own-process association. The listener table is a local OS observation; it does not probe other hosts. A listener is readiness to accept TCP connections, not proof that the application path or content is correct.

### Step 6 — Request the existing resource (LAB-G-06)

Only after listener verification, predict the status, body and exit outcome. Run the following from terminal B, not the serving terminal. This is a single direct local HTTP request. Use `curl.exe` instead of `curl` in Windows PowerShell, with the remaining arguments identical. The single quotes around `*` prevent shell expansion in POSIX shells and PowerShell. Do not use Command Prompt syntax in this guide.

```bash
curl --disable --noproxy '*' --connect-timeout 3 --max-time 10 --include http://127.0.0.1:8765/index.html
```

Immediately record `echo $?` on Unix or `$LASTEXITCODE` in PowerShell. Record the status and whether the body matches your marker, not full headers. In terminal A, look for the corresponding request log and retain only the method, path and status, or equivalent redacted evidence.

| Argument | Purpose |
|---|---|
| `--disable` (first argument) | Ignore curl's default configuration file for this reproducible local-only command; does not mean all environment behavior is removed |
| `--noproxy '*'` | Do not proxy this numeric loopback request; permitted only within the admitted local fixture |
| `--connect-timeout 3` | Bound connection setup to three seconds |
| `--max-time 10` | Bound the transfer operation to ten seconds |
| `--include` | Display the received HTTP headers with the response body |
| `http://127.0.0.1:8765/index.html` | Exact scheme, local address, selected TCP port, resource path |

Do not use these local policy overrides for public traffic. If local policy disallows them, the live local request is blocked; do not change configuration. The use of plain HTTP is restricted to non-sensitive synthetic content on IPv4 loopback. It does not establish a secure remote communication practice.

S example of the relevant portions of the response (headers omitted intentionally):

```text
HTTP/1.0 200 OK
[headers omitted]

network-lab-ok
```

S example of the relevant portion of the server log:

```text
GET /index.html HTTP/1.1 -> 200
```

Actual HTTP versions and formatting may differ. A successful transfer with a matched marker supports the claim that your client obtained the intended response from the admitted fixture. The request used numeric loopback, so ordinary DNS name resolution and a physical remote link were unnecessary. It does not establish Internet reachability, certificate validation, router health, full application security or exact TCP packet contents. If the response does not match, stop and investigate only your own fixture's path, file and context; do not try other services.

### Step 7 — Request the intentionally missing resource (LAB-G-07)

Confirm `missing.txt` does not exist in the fixture. Do not create it, modify other files, or send any special payload. Predict the difference between this request and step 6. From terminal B run:

```bash
curl --disable --noproxy '*' --connect-timeout 3 --max-time 10 --include http://127.0.0.1:8765/missing.txt
```

Use `curl.exe` on PowerShell. Capture the exit status immediately. Expected HTTP 404 with an error body from the same admitted server. Do not add `--fail`: by default curl normally returns exit code 0 when it successfully transfers a 404 response, because HTTP status semantics and transfer completion are distinct. A partial transfer or other error can still result in a nonzero exit code. Check actual output rather than forcing a particular exit code.

S example:

```text
HTTP/1.0 404 File not found
[headers and error body omitted]

Native curl exit status: 0
```

Contrast the observations:

| Question | Existing resource | Missing resource |
|---|---|---|
| Expected listening service | Same fixture | Same fixture |
| Expected HTTP response | 200 | 404 |
| Expected curl exit without `--fail` | 0 if completed | 0 if completed |
| Meaning of difference | Requested content available | Requested path not found in this controlled fixture |

A 404 is not a failed TCP handshake. The HTTP server may generate a response even when the application operation is unsuccessful. In a real system, a 404 can also be produced by an intermediary or application routing policy; it does not uniquely prove a missing disk file. In this controlled lab, the known missing path and server log make the interpretation stronger. Write both what the evidence establishes and what it cannot establish.

### Step 8 — Measure a fresh local GET (LAB-G-08)

Verify terminal B is in the private notes folder, outside the fixture. Confirm `local-body.txt` does not exist. If it exists, choose a new file name and document the substitution. Do not overwrite any material or put output inside the served root. Execute a fresh invocation (one line; PowerShell uses `curl.exe`):

```bash
curl --disable --noproxy '*' --connect-timeout 3 --max-time 10 --silent --show-error --output local-body.txt --write-out 'status=%{http_code} dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} first_byte=%{time_starttransfer} total=%{time_total}\n' http://127.0.0.1:8765/index.html
```

Immediately capture native exit status. `--silent` suppresses progress output, `--show-error` retains errors, `--output` saves the response body in the named file and `--write-out` emits the listed transfer metrics. Inspect only your own synthetic local body file in your existing editor. Confirm the marker and record whether it matches. A saved file can be partial or empty after a transfer failure; presence alone does not establish success.

| Write-out label | curl field | Meaning (cumulative seconds from transfer start, unless stated) |
|---|---|---|
| `status` | `http_code` | Last received response status, displayed as `000` when no HTTP status was received; not a server status in that case |
| `dns` | `time_namelookup` | Time until name-resolution preparation completed, if applicable |
| `connect` | `time_connect` | Time until the connection to the remote host or proxy completed |
| `tls` | `time_appconnect` | Time until the relevant application connection handshake (such as TLS) completed, if applicable |
| `first_byte` | `time_starttransfer` | Time until first response byte, including earlier phases and response preparation |
| `total` | `time_total` | Total duration of the operation |

For this fresh direct numeric IPv4 plain HTTP request, `dns` is a timing field, not proof that a DNS query occurred; `tls` is not applicable and may print zero. Zero or absent fields can represent an absent or incomplete phase, not instantaneous success. Do not subtract phase values for a failed, redirected, reused or proxied operation as if all phases formed the same fresh direct path. Do not interpret `first_byte - connect` as pure server CPU time: client overhead, request delivery and response return can contribute.

S example, one hypothetical successful local transfer:

```text
status=200 dns=0.000010 connect=0.001000 tls=0.000000 first_byte=0.003000 total=0.004000
```

Worked interpretation (S):

- Total = `0.004000 s × 1,000 = 4 ms`.
- Approximate interval from connection completion to first byte = `0.003000 - 0.001000 = 0.002000 s = 2 ms`.
- Interval from first byte to completion = `0.004000 - 0.003000 = 0.001000 s = 1 ms`.
- If the body contains exactly 14 bytes, payload per complete operation = `14 B / 0.004 s = 3,500 B/s = 3.5 kB/s = 28,000 bit/s = 28 kbit/s` (decimal units). This is not a measured physical link capacity. It includes setup and waiting time and is based on a tiny payload. A first-byte-to-completion interval is not automatically a precise body-only transfer interval either.

Fill the corresponding worksheet with your own data only when the required fields are available and assumptions hold. Do not divide by zero or use synthetic values as actual. This is a single small observation, not a benchmark; do not run a loop or increase the file size to measure throughput.

### Step 9 — Stop the fixture and compare a connection failure (LAB-G-09/10)

1. In terminal A press Ctrl+C to interrupt your own foreground Python server. Confirm the prompt returns. Do not kill another process.
2. In terminal B inspect the chosen port with the same local listener command. Confirm the expected listener is absent in the same context, with sufficient visibility. A TIME_WAIT entry can remain after a closed TCP connection; it is not LISTEN. Record the cleanup observation separately.
3. If the port now belongs to a different process, visibility is insufficient, or you cannot establish that your fixture has stopped, do not probe it. Mark the stopped-listener check blocked and seek authorized help. The absence check is a snapshot, not a guarantee against a race.
4. Only if the port is still unoccupied and the test is admitted, issue exactly one repeat of the existing-resource GET. On PowerShell use `curl.exe`.

```bash
curl --disable --noproxy '*' --connect-timeout 3 --max-time 10 --include http://127.0.0.1:8765/index.html
```

Capture exit status immediately. Expected: no HTTP response and nonzero curl exit (often 7 for a failed connection). Exit 28 can represent a timeout in a different environment. If an unexpected HTTP response appears, stop and report it without reading more than necessary or investigating the new service. Do not repeatedly test the stopped port, change the firewall or manipulate processes to obtain a desired result. If the earlier browser fallback was used, do not claim equivalent curl exit evidence; use paper reasoning and leave the required transfer error evidence pending.

S illustrative error (format and wording vary):

```text
curl: (7) Failed to connect to 127.0.0.1 port 8765 ...
Native exit status: 7
HTTP response: none
```

The deliberately stopped listener and the subsequent connection failure support an inference about endpoint availability in this controlled setting. A generic curl error 7 in production would not, by itself, uniquely establish an absent server process: a wrong address, port, proxy connection or a filtering decision can also be relevant. Conversely, a 404 requires an HTTP response, even though the requested resource was not provided. This controlled distinction is the key outcome of Part B.

## 6. Part C — Bounded public DNS and HTTPS investigation

Public admission is separate from local admission. Finish the own-process stop and listener check first. Never keep a temporary listener running while performing unrelated public work. If local cleanup is unresolved, address that safely before proceeding. Paper work is permitted when live access is blocked.

### Public preflight (before step 10)

- [ ] I have explicit permission for the documented DNS lookup and one small ordinary HTTPS GET from this device/network, and `example.com` is the only approved public target named by this lab.
- [ ] I will use the already configured resolver and authorized proxy/VPN/egress path, not a replacement resolver, special route or bypass.
- [ ] I can establish that the effective approved curl configuration (including relevant environment/defaults) will not inject credentials, cookies, private data, additional URLs, uploads, redirects, retries, unsafe verification options or conflicting behavior. I will not disclose configuration values or secrets in the journal.
- [ ] The installed curl supports the required options, its version-specific transfer-size behavior satisfies the approved restriction, and I have a fresh private output filename.
- [ ] I know the stop rule and can interrupt an unexpected command without escalating privileges or changing settings.

If any required item is false or unknown, record U and skip the affected public operation. The provided public command preserves approved defaults. A policy-mandated authenticated proxy that conflicts with the credential-free scope is not permission to bypass it; leave the step pending unless an authorized equivalent that satisfies the lab contract is available. If you cannot inspect the effective configuration safely, seek approved guidance rather than disabling it.

### Step 10 — Query the already configured resolver (LAB-G-11)

Predict a DNS answer or a possible resolution failure; do not predict a fixed IP or TTL. Choose exactly one primary query from the platform matrix. Examples:

```bash
dig +time=2 +tries=1 example.com A
```

```text
nslookup example.com
```

The `dig` command uses the configured DNS resolver unless explicitly overridden; do not supply a server override. The time and tries options constrain the lookup, but a single invocation can still involve underlying exchanges or fallback behavior. The `nslookup` command uses the configured/default DNS server and may display multiple record types. If local search-suffix behavior could expand the query beyond the approved name, confirm the scope with the mentor first; use the absolute DNS name `example.com.` only if the locally documented equivalent is authorized, otherwise leave the lookup pending. If no explicit time limit is supported, stop after a reasonable short wait (about 15 seconds) using Ctrl+C; do not repeatedly query. If relevant, separately approved and supported, you may make the roadmap's optional AAAA query once:

```bash
dig +time=2 +tries=1 example.com AAAA
```

Skip this optional query if not necessary. Do not use a public resolver override, trace delegation live, request broad record inventories, change resolver configuration, probe a returned IP or contact another domain. Capture native exit status and the DNS response separately. Do not share the resolver address, private search suffixes or full result. Record requested type, observed response category, answer count/type if visible, and sanitized error. A direct DNS utility is not the same as the full name-resolution behavior of an application; local overrides, caching or a proxy can change how curl resolves its target.

| S — possible result | Interpretation and boundary |
|---|---|
| `NOERROR`, requested A record present | Positive DNS answer in this query; no TCP or HTTPS success established |
| `NOERROR`, no requested record | The requested record was not returned; not automatically NXDOMAIN |
| `NXDOMAIN` | Name error response; different from no reply |
| `SERVFAIL` / `REFUSED` | DNS error response; do not infer exact underlying reason without evidence |
| Timeout / no usable response | Resolution not completed in the observed window; possible policy or resolver/path issue |
| Utility absent | U for this tool's live evidence; not a DNS failure |

Do not hardcode the returned address into the HTTPS command. The intended certificate identity is the hostname, not an arbitrary observed IP. A successful response here does not guarantee the next operation succeeds. A failed query does not automatically rule out a permitted HTTPS attempt via an approved proxy or cached resolution. If failure reflects denied access or uncertain authorization, stop public activity; otherwise perform the one approved GET only if all gates remain satisfied. No remedial DNS retries are permitted.

### Step 11 — Attempt one small verified HTTPS GET (LAB-G-12)

Ensure terminal B is in the private notes folder and `public-body.txt` is a new file; choose a different unused name if needed. Record the intended command and authorization. Run once using the installed curl (`curl.exe` on PowerShell):

```bash
curl --connect-timeout 5 --max-time 15 --max-filesize 65536 --silent --show-error --output public-body.txt --write-out 'status=%{http_code} dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} first_byte=%{time_starttransfer} total=%{time_total}\n' https://example.com/
```

This is an ordinary GET with no body or credentials, no explicit redirect following and no explicit proxy or certificate-verification overrides. It uses the existing approved configuration, which must have passed preflight. The URL selects HTTPS and the default port 443. The client negotiates protected communication and verifies service identity using its approved trust policy. On a normal direct HTTPS-over-TCP path, DNS (if needed), TCP connection, TLS handshake and HTTP exchange contribute to the measured operation. An approved intermediary or different HTTP version/transport can change that model; for example HTTP/3 uses QUIC rather than TCP. Do not claim the exact transport, certificate chain or proxy behavior was measured just because the GET succeeded.

The connect timeout is five seconds, the maximum transfer time is fifteen seconds, and the maximum requested download size is 65,536 bytes = 64 KiB (`64 × 1,024`). These controls do not provide a strict cap on every network byte or every underlying exchange. Before curl 8.4.0, `--max-filesize` does not constrain unknown-size downloads; newer versions can abort an in-progress transfer when the threshold is reached. Do not treat the size as an exact network-egress or wire-byte cap even on new versions. If policy requires a bound that the available version cannot establish, leave this exercise pending. Do not weaken limits, add a range request, use alternate URLs or perform a preliminary HEAD request to compensate.

**Do not use** local override flags (`--disable`, `--noproxy`), certificate bypass flags such as `-k`, redirects such as `-L`, special DNS/routing overrides, retries, credentials or verbose logging on the public request. Never alter trust stores or network settings. Do not follow a 3xx response. On certificate failure stop, record a sanitized error and leave verification unresolved; do not bypass. No public POST, repeated HEAD/GET loop, additional public error test or load test. An actual external failure is valid diagnostic evidence if admitted and correctly interpreted; success is not guaranteed or required to demonstrate reasoning.

Capture native exit status immediately, along with status, cumulative time fields and error category if applicable. Do not paste the response body, cookies, private headers or certificate details into shared evidence. The saved response is an untrusted external file; do not execute, render as active content, or upload it. You do not need to inspect it to interpret the recorded transfer status. Keep only minimal redacted metadata and remove your own temporary output during cleanup if safe. If the command stalls beyond policy, interrupt safely and mark it interrupted. Do not rerun to force success.

| Outcome (illustrative) | What you can say | What you cannot conclude |
|---|---|---|
| HTTP 200, exit 0 | A completed successful HTTP response under the admitted verification policy | Every downstream system healthy; exact physical path or security of content |
| HTTP 3xx, exit 0 | Redirect response received; stop without following | Redirect destination was contacted or safe |
| HTTP 4xx/5xx, exit 0 | HTTP error response transferred | All networking failed; unique root cause or origin identity beyond the verified communication model |
| No status, exit 6 | Could not resolve host in this curl invocation | Public DNS infrastructure globally failed |
| No status, exit 7 | Connection attempt failed | Exact firewall rule or server process state known |
| Exit 28 | Operation timed out | Exact delay source or that application did not execute |
| Exit 60 | Peer certificate verification problem | Certificate definitely expired; bypass is justified |
| Exit 63 | Maximum file-size condition encountered | Transfer consumed no network bytes |
| Not admitted / unavailable | U; reason and paper alternative | Actual external failure, success or live mastery |

These are typical examples, not an exhaustive exit-code dictionary. A response status can be present even if a subsequent body transfer fails; preserve both fields. `000` is curl's display for no received HTTP status, not an actual HTTP status code. A proxy may respond at a different boundary, and `time_connect` can represent connection to the proxy. Use actual error text, context and existing evidence, not just a number. No blind subtraction of proxied, failed or reused timing fields.

## 7. Part D — Integrate both traces and verify cleanup

### Step 12 — Draw the two paths and interpret evidence (LAB-G)

Draw two diagrams in your notes, using the conceptual templates below. Replace the S labels only with evidence you actually have. Do not copy an example diagram as a measured trace. A request trace in this lab means a logical reconstruction from diagnostic observations, not a packet capture or traceroute. Neither is required or permitted here.

**Local conceptual path (S):**

```text
Application       curl: GET /index.html        Python HTTP handler
                     |                              ^
                     v                              |
Transport         client TCP socket ------------ accepted TCP socket
                     |                              ^
Internet          kernel IPv4 loopback route ------ +
                     127.0.0.1, selected port 8765
Link              logical loopback; no ordinary physical LAN traversal

                  <---- HTTP status + body on the connection ----
```

Annotate your actual local diagram:

- O if measured: selected local TCP listening endpoint, GET status, marker match, native exit status, relevant server log or equivalent, and absence of listener after own stop.
- I: the OS routed the connection locally and TCP established a connection for the successful direct HTTP transfer. TCP's ordering, handshake and reliability explain the transport, but individual SYN/ACK packets or retransmissions are not observed.
- U/not applicable: TLS for this HTTP request; external DNS and a remote next hop are not needed by the numeric URL. Do not infer Internet or physical Wi-Fi performance from local results.
- S: any example address, marker size or timing not actually recorded by you.

**Remote conceptual path (S, fresh direct HTTPS-over-TCP example):**

```text
 Application      HTTPS client ---- hostname resolution ---- configured resolver
                       |                    (separate operation)
                       v
 Transport        TCP connection, then TLS-protected HTTP exchange
                       |
 Internet         destination IP / route lookup / next hop
                       |
 Link             local interface / next-hop link delivery where applicable
                       |
                [intermediate networks: actual route unknown]
                       |
                [responding service or intermediary]
                       |
                HTTP response over protected communication
```

The layers are a conceptual breakdown, not a chronological packet record. DNS itself has transport and network layers, and HTTPS involves TLS above TCP in the model shown. A cached result, VPN, approved forward proxy, gateway, different IP family or HTTP/3 transport can change the details. NAT may be present but is not required for routing. ARP or IPv6 Neighbor Discovery can resolve a next-hop link address on applicable networks, not necessarily the remote server's MAC. Do not claim that any specific router, switch, access point, translation or cryptographic message was observed. If the public operation is unavailable, keep this diagram S and mark live observations U. If it was attempted, label the DNS result, curl status/error and timings O; label protocol reasoning I; leave actual remote topology U. A completed verified HTTPS transfer supports identity verification under the approved client trust policy, not an independent certificate audit or proof of end-to-end encryption across all possible backend hops.

Explain in your own words:

1. DHCP supplies configuration; DNS resolves names; routing selects a path; the socket targets an endpoint; HTTP communicates application intent. None of these alone establishes success of every other operation.
2. The numeric loopback request does not require a DNS query, and no default gateway is needed to deliver to the same context. A physical Ethernet/Wi-Fi interface may be disconnected while loopback still works.
3. The DNS utility's answer does not prove the HTTPS client reached the returned address. A proxy or cache can change application resolution and the meaning of timing fields.
4. An actual HTTP error response is distinct from inability to establish a connection. A verified HTTPS channel is distinct from authorization to use an API.
5. TCP flow control limits pressure on the receiver; congestion control limits pressure on the path. Neither is directly measured by this tiny local GET. A delay or timeout cannot, by itself, prove either window was limiting throughput.

### Step 13 — Final cleanup and record disposition (LAB-G-13)

Check the following even if an earlier step failed or was interrupted. Do not begin a new fixture while cleanup remains unresolved.

- Confirm that only your own foreground server was stopped and terminal A returned to its prompt. Record the listener absence from step 9; if the process may still be running, resolve ownership safely or seek authorized help. Do not repeat a connection attempt just for cleanup.
- Preserve the minimal redacted evidence needed for the LAB-G journal. Record actual cleanup time, scope and result; a connection failure alone is not a cleanup check.
- Close any file/editor views of your own temporary output. If authorized and safe, remove only the synthetic `index.html`, its own fixture directory if empty, and your own `local-body.txt` and `public-body.txt` (including partial files) using the familiar file manager. Verify exact location and ownership first. Do not delete the parent workspace, unrelated files or the learning journal. If retention is required or deletion is unsafe, keep the named residual files private and document them.
- Confirm that no exercise-owned listener remains. Record whether any unexpected setting or service change occurred. Do not claim that every process on the system is stopped or that no background activity exists.
- Review all retained evidence for identifiers, secrets, raw logs, output screenshots and untrusted content. If anything sensitive was accidentally collected, stop sharing it and follow the authorized incident/remediation process. Do not hide a safety failure by editing it into a success.

A cleanup record is meaningful even for a paper checkpoint: state that no live fixture was created, rather than claiming to have stopped one. If some live steps ran, document what actually remains. Mark unresolved cleanup as Stop/remediate, not complete.

## 8. Synthetic fallback dataset and worked reasoning

Use this section when a live component is unavailable, or after completing your observations to test your understanding. The entire dataset below is S — illustrative, not measured. It is not a target latency, a service guarantee, or learner evidence. Do not attempt to reproduce the public failures.

| Case | DNS | Connect | TLS | HTTP | Exit | Interpretation |
|---|---|---|---|---|---|---|
| Loopback success | Not required | 0.001 s | N/A | 200 | 0 | HTTP response from fixture |
| Missing file | Not required | 0.001 s | N/A | 404 | 0 | HTTP-level failure, transfer completed |
| Stopped fixture | Not required | Not completed | N/A | none | 7 | Connection failed in this synthetic case |
| Public HTTPS | 0.020 s | 0.070 s | 0.120 s | 200 | 0 | Cumulative phases, direct hypothetical path |
| DNS failure | Not completed | N/A | N/A | none | 6 | Name resolution failed in hypothetical direct case |

### 8.1 Cumulative timing worksheet

For the public HTTPS row assume one fresh direct connection, no proxy, no redirects, no reuse, and all listed phases complete in order. These assumptions are S. Draw a timeline before calculating.

```text
start 0       DNS done 20 ms       connect done 70 ms       TLS done 120 ms
   |--------------|----------------------|-----------------------|
        20 ms           50 ms                     50 ms
```

- Name-resolution preparation: `0.020 s = 20 ms`.
- Approximate connect interval after name lookup: `0.070 - 0.020 = 0.050 s = 50 ms`.
- Approximate TLS interval after connect: `0.120 - 0.070 = 0.050 s = 50 ms`.
- Cumulative time through TLS completion: `0.020 + 0.050 + 0.050 = 0.120 s`. Do not add the three original cumulative readings, which would double count earlier phases.
- First-byte and total values are not supplied for this row. Record U for those calculations. It would be incorrect to derive an HTTP-only interval or total payload rate from TLS completion alone.

Supplemental S example, not a new public test: suppose a separate hypothetical direct transfer completes with first-byte time `0.200 s`, total `0.250 s` and exactly 2,000 payload bytes. Under the same assumptions:

1. TLS-completion-to-first-byte interval = `0.200 - 0.120 = 0.080 s = 80 ms` (not pure server CPU time).
2. Remaining transfer interval = `0.250 - 0.200 = 0.050 s = 50 ms`.
3. Payload-per-operation rate = `2,000 B / 0.250 s = 8,000 B/s = 8 kB/s = 64 kbit/s`.

This includes connection and application wait time. It does not establish physical link bandwidth or maximum sustainable throughput. The local example in step 8 and this supplemental example demonstrate two distinct rate calculations; use real measurements only if the relevant byte count and duration are known. Never increase the public download size to create a rate experiment.

### 8.2 Blank learner timing worksheet

Fill only from a recorded observation or explicitly labeled synthetic data. Keep the raw reported fields in seconds and convert after subtraction. On a failed transfer record what completed and leave unsupported intervals U. If a proxy is present or topology is unknown, explain why the direct-model subtraction is not applicable or why the interpretation must be qualified.

| Field | Local fresh GET | Public GET (if admitted) | Evidence ID / assumption |
|---|---|---|---|
| Native exit / HTTP status | | | |
| Name lookup field (s) | | | |
| Connect field (s) | | | |
| TLS field (s) or N/A | | | |
| First byte (s) | | | |
| Total (s) | | | |
| Verified payload bytes, if known | | | |
| Valid derived connect interval (s/ms) | | | |
| Valid derived TLS interval (s/ms) | | | |
| Valid first-byte-to-end interval (s/ms) | | | |
| Payload per operation (B/s, bit/s) | | | |
| What this does not establish | | | |

### 8.3 Interpret the five fallback rows before looking at the guide

For each row identify the last boundary with evidence, likely failure boundary if any, at least one alternative explanation, confidence with reason, and a safe next action. Then compare with this worked guide.

| S case | Evidence and likely boundary | Alternative / limitation | Safe next action |
|---|---|---|---|
| Loopback success | 200 and exit 0 support successful HTTP transfer | Marker and own listener must also match to identify intended fixture | Check marker and redacted own log; do not infer WAN health |
| Missing file | 404 and exit 0 support an HTTP-level error over completed transfer | Other services may generate 404 for routing or access reasons | Verify known missing path in own fixture; no extra request needed |
| Stopped fixture | No status and exit 7 indicate connection failure | Filtering, wrong bind or port could cause similar symptom outside this controlled context | Correlate earlier own stop and listener absence; no repeat |
| Public HTTPS | 200 and exit 0 under normal verified policy support completed HTTPS response | Actual route, TLS backend hops and endpoint processing time unknown | Record result and stop public requests |
| DNS failure | Exit 6 and no HTTP status indicate failed host resolution in this hypothetical invocation | Resolver policy, transient failure, local application resolution differences possible | Record error and context; no resolver change or repeated query |

In these synthetic cases confidence is high about the stated output categories because the data defines them; confidence about the exact underlying cause is conditional on the stated scenario. Never use the fallback to assign high confidence to a real unmeasured cause.

## 9. Troubleshooting decision guide — only within the admitted scope

Use the smallest safe observation that separates hypotheses. The lab does not authorize additional targets, retry loops or new configuration. A safe next action may be documentation review, paper reasoning, an already scheduled local observation, or escalation to an authorized mentor. Do not automatically perform all checks in this table.

| Symptom | Boundary to examine | Safe response within lab | Do not infer |
|---|---|---|---|
| Missing address/prefix/default route information | OS configuration / visibility | Record what is shown; mark missing information U | DHCP server must be down |
| Loopback ping errors or no replies | ICMP operation / permissions | Record actual summary or error; continue other admitted tests only | All TCP connections impossible |
| Python executable absent | Tool availability | Use admitted equivalent or paper fallback | Network failure |
| Port already occupied | Local socket ownership | Stop; select a different admitted unused port consistently | Permission to terminate owner |
| Server started but bind cannot be verified | Exposure / context | Stop own server; mark blocked | Safe binding solely from expected startup text |
| Server listens but expected GET does not match marker | Endpoint, path, fixture identity | Check own folder, port, same context and redacted log; stop if identity uncertain | Correct service simply because status 200 |
| 404 on expected missing path | HTTP application response | Compare with 200 and exit status | TCP failed |
| Failure after verified stop | Connection availability | Record actual error; compare with 404; no further probes | Firewall configuration known |
| DNS utility absent or query fails | Availability or DNS response | Preserve distinction between tool absence and actual error | Remote service permanently unavailable |
| Public transfer times out | Timing/connection/application boundary | Record available timings and error; stop further requests | Congestion or firewall definitely at fault |
| Certificate verification failure | Trust or identity | Stop; record sanitized verification problem | Permission to bypass or confirmed certificate expiry |
| HTTP 429/503 | Responding HTTP component | Record status and stop; do not retry | Model failure or TCP outage established |
| Cleanup uncertainty | Local resource lifecycle | Stop further work; verify own process safely or seek help | Failed GET is enough proof of shutdown |

### 9.1 Apply the reasoning to an AI engineering incident (paper only)

A hypothetical model-serving client reports a timeout. A colleague says the model must be slow. Instead, separate possible phases: local configuration and name resolution, connection to a service or proxy, TLS verification, application request/response, and actual model processing. A successful TCP connection does not prove the model is healthy. A 404 could be a wrong API path or gateway routing issue. A 429 can indicate a rate limit rather than a broken network. A timeout does not prove the model failed to execute, so indiscriminate retries can duplicate work or cost. A measured first-byte interval includes several contributors and is not automatically model compute time.

In the lab, the local fixture provides controlled evidence for the service and HTTP boundary, not a model benchmark. The public step provides a bounded example of the additional resolution and verified transport boundary, not a production dependency. In later backend, cloud and MLOps studies, similar reasoning supports health checks, client timeout budgets, secure ingress/egress and incident triage. Actual production investigation would require separate authorization, service-level telemetry, logs and other evidence not collected here.

## 10. Deliverable contract and completion review

Complete the LAB-G entry and separate observation records in `../learning-notes.md`. Your deliverable is a private investigation dossier in notes, not a running server, a public repository, or a new file required in this curriculum tree. The following index is a checklist, not a replacement for the original journal or later project acceptance criteria.

| Deliverable | Required evidence / contents |
|---|---|
| Admission and scope | PREP-01 reference, local/public admission decisions, OS/shell, relevant tool versions, port, authorized boundaries |
| Redacted baseline | Loopback and ordinary interface/prefix if visible, default-route indication, limitations; optional ICMP result or U |
| Fixture and listener | Own fresh synthetic root, exact marker, chosen port, own bind and LISTEN evidence or explicit blocked reason |
| Local success | Command, actual status, marker match, native exit and own redacted log or equivalent |
| Missing resource | Command, actual status, exit and difference from successful resource |
| Timing worksheet | Available raw cumulative values, units, derived intervals and limitations; rate only if payload/duration known |
| Own-process cleanup | Stop record, listener absence, permitted stopped-listener result or blocked reason, final file disposition |
| Public component | Authorized DNS and bounded verified HTTPS actual attempt evidence, genuine failure or explicit pending reason; no retries |
| Two logical diagrams | Local and remote paths with O/I/S/U labels and relevant evidence IDs |
| Failure reasoning and reflection | HTTP vs connection vs DNS/TLS distinction, alternative hypotheses, confidence, misconception correction and next safe step |

Use these states rather than a numerical score. The final project has its own criteria, which this lab does not replace.

| State | Meaning |
|---|---|
| Paper checkpoint | Synthetic fallback solved; missing live requirements marked pending |
| Guided local evidence complete | Required live local success/error/timing and own cleanup evidence recorded and interpreted; any optional or genuinely not-applicable item explicitly identified |
| Public component documented | Authorized real DNS/HTTPS attempts and outcomes recorded, or pending reason clearly stated; distinguish genuine failure from not attempted |
| Guided lab evidence complete | Required local observations and cleanup present, public component accounted for separately, two diagrams and reasoning completed |
| Full practical verification pending | Any required live evidence or independent/project/mastery gate still absent |
| Stop/remediate | Unauthorized operation, unsafe binding, verification bypass, exposed sensitive data, missing cleanup or evidence integrity issue unresolved |

A successful public HTTP 200 is not required to demonstrate diagnostic competence when a genuine authorized attempt fails. But an unattempted public DNS/HTTPS component is not live evidence and leaves the corresponding full project verification gate pending. A browser substitute may demonstrate the positive/missing HTTP outcomes but does not satisfy missing curl timing or native exit-code evidence. A blocked local exercise remains a live gap even if the paper solution is correct. If a mandatory observation is unavailable, record the gap rather than marking complete. Project acceptance and overall module mastery require their own review.

## 11. Guided review and mastery checkpoint

### 11.1 Questions — answer without notes first

1. Why must terminal A and B use the same networking context and different working directories?
2. What does `127.0.0.1:8765` mean, and why is a wildcard local bind unsafe here? Is a wildcard peer column equivalent to wildcard local bind?
3. What does a visible default route tell you? Does it prove the gateway is reachable or that the local GET uses it?
4. What does a successful two-probe loopback ping establish, and what does it not establish about HTTP?
5. How can a 404 response and curl exit code 0 coexist? How does this differ from a connection failure after a verified server stop?
6. Why must a listener be inspected before the first request and after Ctrl+C? Why is TIME_WAIT not a listener?
7. For the S public timings 0.020, 0.070 and 0.120 seconds, calculate the approximate connect and TLS intervals under the stated assumptions. Why is 0.210 s not the cumulative time through TLS?
8. If the S local 14-byte transfer took 4 ms, calculate B/s and bit/s. Why is it not link bandwidth?
9. What distinguishes a DNS timeout from NXDOMAIN? Does a positive A record guarantee HTTPS success?
10. Why are normal certificate verification, the configured proxy path and the public size/time limits mandatory? What must you do after a TLS error or redirect?
11. Which facts in a logical trace are O, I, S and U? Is an actual failed command an observation? Is a predicted outcome one?
12. Why do TCP flow control and congestion control matter for AI service communication, and why cannot this local measurement identify which was limiting?

### 11.2 Answer guide

1. Loopback is context-local; a host and VM may have different loopbacks. Terminal A serves its current directory; terminal B must keep outputs and private notes outside the served root.
2. IPv4 loopback and the selected TCP port. Wildcard local binds can expose the service on other interfaces; a wildcard peer on a listening row does not indicate the local bind address. Check actual local endpoint and ownership.
3. A candidate route/default indication is visible. It does not establish reachability or exact policy routing. Numeric loopback delivery needs no remote gateway.
4. The ICMP request/reply operation worked in this context. It does not establish a TCP listener, HTTP health or Internet access. Missing ICMP replies are also not proof of TCP failure.
5. Curl can complete a transfer of an HTTP error response. HTTP status 404 and tool exit 0 represent different layers. A stopped-listener failure may return no HTTP response and nonzero exit, commonly 7 in the synthetic scenario.
6. Before: verify the intended owned listener and safe bind. After: verify cleanup and absence before the single stopped-port check. TIME_WAIT is residual TCP connection state, not readiness to accept new connections.
7. Connect interval = `0.070 - 0.020 = 0.050 s = 50 ms`; TLS interval = `0.120 - 0.070 = 0.050 s = 50 ms`. Cumulative time through TLS is 0.120 s; summing cumulative fields double-counts phases.
8. `14 / 0.004 = 3,500 B/s`; `3,500 × 8 = 28,000 bit/s`. The tiny total-operation measurement includes setup/wait and does not measure a link's capacity.
9. NXDOMAIN is a name-error response; timeout means no usable response in the observed window. A DNS answer does not establish route, connection, certificate verification or HTTP outcome.
10. They preserve authorization, identity and transfer scope. Stop on verification failure; record 3xx without following. Do not bypass approved configuration or retry to obtain success.
11. O is actual personally observed output including an error; I is interpretation linked to evidence; S is predicted/synthetic; U is missing, unknown or not applicable. Label mixed statements and do not treat a paper result as live.
12. Receiver protection and path protection serve different constraints. They influence outstanding bytes and achieved performance, but the lab records no actual window sizes, loss recovery trace or congestion measurements. A timing value alone cannot identify the limiting mechanism.

### 11.3 Self-check before proceeding

- [ ] I can explain the local and public paths from memory and identify which steps were inferred rather than directly observed.
- [ ] I have preserved the local and public scope decisions and every unavailable component with its reason.
- [ ] I verified the synthetic-only fixture, exact loopback bind and own listener before contacting it, or explicitly marked the live exercise pending.
- [ ] I can distinguish actual local HTTP status, marker match, tool exit and no-response failure, without inventing results.
- [ ] I can explain the cumulative time fields and reproduce the two worked rate calculations with units and limitations.
- [ ] I can distinguish DNS response categories, connection failure, TLS failure and HTTP response; I did not generate public failure traffic.
- [ ] I preserved the approved public egress and certificate policy, or left the public component pending.
- [ ] I verified own-process cleanup, or marked cleanup unresolved; I retained only minimal safe evidence.
- [ ] My diagrams, worksheet and journal use O/I/S/U correctly and retain original evidence IDs.
- [ ] I recorded my remaining gaps, alternative explanations and safe next step instead of claiming mastery from a copied answer.

If any understanding checkpoint fails, revisit the appropriate theoretical lesson and work the synthetic exercise again. Reassess actual evidence only with admitted procedures; a remediation run is not automatically permission for another public request. If a safety or cleanup checkpoint fails, stop and remediate before continuing. Guided completion does not establish independent performance.

## 12. Next learning boundary

Record LAB-G status in `../learning-notes.md`. The next laboratory file is `02-independent-practice-and-evidence.md` (LAB-I). It will require a fresh fixture, different synthetic marker and alternate unused high port, independent predictions and interpretation, at least six meaningful observations, two diagrams, two rate calculations, three failure interpretations and cleanup. Public evidence may be reused with its original ID and marked reused; a new public run requires separate authorization and tighter limits. Do not copy the guided conclusions as independent evidence or create additional public tests just to prepare for the next file. Complete the subsequent activity only when instructed and admitted under the module study order.
