# Laboratory orientation — Computer Networks and Internet Fundamentals

| Curriculum field | Value |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `13-Computer-Networks-and-Internet-Fundamentals/` |
| File | `Labs/README.md` |
| Role | Laboratory admission, preparation, safety and evidence contract |
| Learning level | Beginner — integrated foundational practice |
| Journal activity | `PREP-01` |

**Central question:** How can I investigate a network request safely, reproduce my observations, and distinguish what my tools actually establish from what I infer about the network?

**Study method:** Read → explain the scope → check prerequisites → inspect tool availability → plan the workspace → predict observations → record admission status. This README is preparation, not the guided lab itself. Do not start a server or send diagnostic requests simply because a command appears here. Execute the formal steps only after the applicable preparation documents are available and you have satisfied the admission gates.

## 1. Purpose and learning outcomes

The preceding 17 lessons explained how computer networks carry application data. The laboratory phase makes those concepts observable using two deliberately small investigations: a temporary HTTP service on your own computer and, when explicitly permitted, ordinary resolution and HTTPS access to a public documentation domain.

A laboratory is a controlled exercise in which you isolate a question, predict a result, observe the system under stated conditions and compare the result with your model. It is not a requirement to produce a particular successful response, nor an invitation to explore arbitrary hosts. A failed authorized request with accurately recorded evidence can be more instructive than a successful request with an unsupported explanation.

By the end of this orientation you should be able to:

- Establish authorization for local observation and separately determine whether public egress is permitted.
- Choose one supported operating-system environment and identify already available diagnostic tools.
- Explain why the local server must bind only to explicit IPv4 loopback and serve synthetic files from a dedicated folder.
- Explain why the server, client and local inspection commands must use the same networking context.
- Plan bounded local and public operations, including a safe stop and cleanup procedure.
- Distinguish command exit status, protocol responses, expected results and observed results.
- Record reproducible, privacy-safe evidence using O, I, S and U labels.
- Identify the completion gates for the guided lab, independent lab and later project, including unmet live requirements.

This file does not teach firewall configuration, packet capture, network scanning, service deployment, vulnerability testing, advanced routing, remote administration or performance benchmarking. The later guided lab supplies the execution sequence; the independent lab tests whether you can reconstruct the reasoning without copying the guided interpretation.

## 2. Study order and prerequisite readiness

### 2.1 Laboratory file map

```text
13-Computer-Networks-and-Internet-Fundamentals/
├── README.md
├── learning-notes.md
├── ... (17 theoretical lessons)
├── Labs/
│   ├── README.md                                      [this file]
│   ├── 01-trace-a-localhost-and-public-test-request-guided-lab.md
│   └── 02-independent-practice-and-evidence.md
├── Projects/
│   ├── README.md
│   ├── project-acceptance-criteria.md
│   └── 01-trace-a-localhost-and-public-test-request.md
├── practice-questions.md
└── module-review-and-mastery-check.md
```

The ellipsis represents the existing theoretical lessons; it is not a proposed file. The two laboratory activities are separate from the final project. Before formal lab execution, read the module README, the learning journal instructions, this laboratory README and the project README and acceptance criteria. If the project preparation files are not yet available, you may complete orientation and non-networking preparation, but the full practical admission review remains pending. Do not invent their contents or declare their review complete.

Suggested learner sequence:

1. Complete the theoretical readiness review and record remaining gaps.
2. Read this file and the applicable upstream safety and shell materials.
3. Review the project README and acceptance criteria when supplied; record PREP-01.
4. Complete the guided laboratory (LAB-G), including cleanup and a review of limitations.
5. Complete the independent laboratory (LAB-I) using a fresh fixture and predictions.
6. Complete the project dossier (PROJ-01), using the actual acceptance criteria.
7. Complete formative questions and the final mastery check.

Reading order and file-development order are not the same thing. Reviewing project criteria before the laboratory does not mean executing the project first.

### 2.2 Prerequisite diagnostic questions

Attempt these closed-notes. If a question is unclear, return to the relevant lesson rather than experimenting on a live network to discover the answer.

| Readiness question | Expected reasoning | Review location |
|---|---|---|
| What is a local network, and what is the Internet? | A network of communicating devices versus interconnected networks; the Web is an application. | Lessons 01–04 |
| What does a prefix length describe? | The number of leading network-prefix bits; use it for membership calculations. | Lessons 05–07 |
| Why is 127.0.0.1 special? | Explicit IPv4 loopback, scoped to the local networking context. | Lesson 06 |
| Does a visible default route prove Internet access? | No; configuration is not a successful transfer. | Lessons 07–08 |
| Does a DNS answer prove an HTTP service is reachable? | No; transport, TLS, policy and application behavior remain separate. | Lessons 09–10 |
| What is a TCP listener? | A local socket awaiting connection establishment, distinct from an accepted connection. | Lesson 11 |
| Can HTTP 404 coexist with curl exit code 0? | Yes; a completed HTTP error response is not necessarily a transfer error. | Lesson 12 |
| What should happen after a TLS identity error? | Stop, record a redacted error, preserve verification and seek authorized help. | Lesson 13 |
| How do RTT, throughput and timeout differ? | Delay, rate over an interval and a waiting limit are different quantities. | Lesson 14 |
| Does a VPN or firewall prove that a request is trusted? | No; identify the actual protection and policy boundary. | Lesson 15 |
| Which tools inspect addresses, DNS, listeners and HTTP? | Choose the OS-specific tools by question, not habit. | Lesson 16 |
| What is the difference between rwnd and cwnd? | Receiver capacity constraint versus path-congestion sending constraint. | Lesson 17 |

Also revisit module 00's original safe-lab guide and module 11's shell fundamentals if supplied, especially working-directory awareness, foreground processes, terminal exit status and private file handling. You do not need Python programming knowledge: the server is an existing Python module invoked as a command. Do not install a missing prerequisite for this lab.

**Admission question:** Can you explain the safe local bind, read-only inspection, privacy rules and how to stop the process you start? If not, do not advance to a live fixture.

## 3. Scope and authorization — the laboratory boundary

### 3.1 Two separate authorization decisions

Ownership of a computer does not automatically authorize every network operation from it. A school, employer, managed device, VPN, shared machine or training environment may impose additional restrictions. Determine the permitted scope before testing. If you are uncertain, obtain clarification from the authorized mentor or system owner; do not test to see whether policy is enforced.

| Scope | Permitted within this laboratory | Not included |
|---|---|---|
| Local OS inspection | Read relevant interface, route and listener information on your authorized workstation. | Configuration edits, inspection of unrelated users, exporting full diagnostic dumps. |
| Local synthetic service | One temporary foreground Python HTTP server on `127.0.0.1`, using a permitted unused high port. | LAN or wildcard binding, public exposure, forwarding, production service operation. |
| Local diagnostic requests | Two loopback ICMP requests if permitted; bounded HTTP GETs to the exact owned fixture, including the documented missing path and stopped-listener check. | Probing other ports, other processes, other computers or any gateway. |
| Public DNS | Ordinary resolution of `example.com` using the approved configured resolver; optional AAAA query only in the guided run if relevant. | Alternative resolver testing, DNS enumeration, arbitrary domain queries or deliberate failure traffic. |
| Public HTTPS | One small ordinary HTTPS GET to `https://example.com/` in the admitted guided run. | Other public hosts, arbitrary redirects, automatic retries, rate tests, authentication or uploads. |

The public portion is conditional, not a prerequisite for learning the paper-based model or safely doing the local portion. The example domain is maintained for documentation; its web service is best effort, not a testing SLA. A full practical/project verification still needs authorized live public evidence; if it cannot be obtained, record pending rather than inventing a result. A genuine failed authorized attempt can support the diagnostic objective if interpreted accurately, subject to the eventual acceptance criteria.

### 3.2 Non-negotiable safety constraints

- Use an authorized personal or training workstation and a private workspace. Use no administrator/root privileges, paid resources, external accounts or new software installations.
- Do not scan ports or IP ranges, capture packets, run throughput/load tests, inspect router administration pages, contact organizational assets or probe arbitrary hosts.
- Do not change DNS, DHCP state, routes, interfaces, firewall, proxy, VPN, certificate trust or security software. Do not release/renew leases or flush caches.
- Bind the temporary server only to the literal `127.0.0.1`. Do not bind to `0.0.0.0`, `::`, a LAN address or an exposed tunnel. Do not use port forwarding or bridging to make the fixture accessible.
- Serve only a newly created synthetic folder with one controlled file. Never serve the home directory, Downloads, repositories, private documents, credentials or symlinks.
- Do not provide secrets, API keys, cookies, credentials, personal or company data. Keep raw output private and minimize even private collection.
- Do not disable certificate or hostname verification, override trust, use custom DNS mappings, bypass approved public proxy controls, or follow arbitrary redirects.
- Stop on unsafe or uncertain conditions. Do not kill an unfamiliar process, change settings or escalate privileges to make a test pass.

A command being technically possible does not make it authorized. The limits here are educational constraints, not a guarantee that all background activity on a computer is contained. Other applications and OS services may independently communicate; do not make claims about the whole machine from these limited observations.

## 4. Understand the environment before choosing commands

### 4.1 Same host and same networking context

An operating system can have separate network namespaces or virtualized networking contexts. A virtual machine, container or WSL environment may have its own loopback interface, IP stack, route table and sockets. Even though two terminals are on the same physical laptop, they do not necessarily share the same networking context.

```text
AUTHORIZED LAB CONTEXT (one host / network namespace)
+-----------------------------------------------------+
| Terminal A                      Terminal B          |
| own foreground Python server    client + inspection |
| 127.0.0.1:8765 (example)         curl / socket table |
|           ^                              |          |
|           +------ kernel loopback -------+          |
| synthetic fixture only          private notes      |
+-----------------------------------------------------+
        No LAN exposure or external forwarding

Different VM / container / host context:
127.0.0.1 refers to that context's own local stack.
Do not bridge contexts to repair an incorrect lab setup.
```

Select one environment: native Windows PowerShell, a Linux shell, or macOS Terminal. If you already work in an authorized VM or WSL distribution, place both terminals and the inspection utility in that same guest/distribution. Do not mix Windows server with Linux client or guest server with host client for this exercise. Some environments provide forwarding automatically; do not rely on it or use it as evidence of shared loopback. If the platform's exposure behavior cannot be established, stop and seek a supported local environment.

The local fixture is an HTTP teaching service, not a security sandbox. Other sufficiently privileged or authorized local processes may be able to access a loopback listener, so loopback does not provide authentication or confidentiality from local software. Use synthetic content even when the server is local.

### 4.2 Separate workspace areas

Use an existing private writable workspace approved in the upstream safe-lab material. The following is a suggested runtime arrangement, not an addition to the curriculum project tree. Prepare it only for this exercise.

```text
private authorized workspace/
├── net13-fixture/       # new empty folder before preparation
│   └── index.html       # only synthetic marker, no other files
└── net13-notes/         # separate private directory
    └── (learner's minimal redacted evidence and temporary outputs)
```

Choose new folder names if these already exist. Do not overwrite or repurpose a directory with existing material. Avoid a synced/shared/public folder unless it is specifically approved for the private exercise. Ensure neither the fixture nor any content is an unexpected link, junction or alias to another location. If the file manager hides extensions or hidden files, inspect the folder appropriately using its existing read-only features. If you cannot confidently verify the folder, do not serve it.

The guided fixture's file `index.html` will contain only `network-lab-ok` as plain text. An editor may add a final newline or an encoding marker; do not assume a fixed byte count without checking the actual file. Verify the exact filename (not `index.html.txt`) and absence of `missing.txt`. A separate notes folder prevents timing output files from being accidentally served and preserves the intended 404 scenario. The independent lab uses a new folder, a different synthetic marker and a different permitted high port.

### 4.3 Foreground process model

Terminal A is reserved for the server you start; terminal B is for client requests and local inspection. Terminal A must be in the verified fixture directory. Terminal B must be in the notes directory for any command writing an output file. `pwd` on a POSIX shell and `Get-Location` on PowerShell show the current directory. Confirm the path privately. Do not include your actual home-directory path in evidence.

The lab will use Ctrl+C in terminal A to stop its own foreground process. This is not a general command to terminate other processes. Learn to recognize the return of the shell prompt, then verify the selected listener is absent using the same local tool. If you cannot safely stop the process, pause and seek authorized help; do not use unrelated process-killing commands.

## 5. Tool admission and cross-platform command matrix

### 5.1 Check installed tools without network activity

Choose commands for your own OS and do not copy prompt symbols. Version checks are local; they are not evidence of a working network. If the executable is unavailable, record the limitation rather than downloading software. On Windows, an unknown Python command may invoke an app-store alias: do not proceed with an installation prompt. Check that an existing trusted interpreter is actually present. Use exactly one Python interpreter for the fixture, not every alternative in succession.

| Purpose | Windows PowerShell | Linux | macOS Terminal |
|---|---|---|---|
| Existing Python | `py --version` or `python --version` | `python3 --version` or `python --version` | `python3 --version` or `python --version` |
| Existing curl | `curl.exe --version` | `curl --version` | `curl --version` |
| Locate a command (example) | `Get-Command curl.exe` | `command -v curl` | `command -v curl` |
| Current directory | `Get-Location` | `pwd` | `pwd` |

Verify Python is version 3 and its installed `http.server` module supports explicit binding (local help: `python3 -m http.server --help`, using your selected interpreter). Use local curl help to check the applicable flags, including `--max-time`, `--connect-timeout`, `--write-out` and `--max-filesize`. In Windows PowerShell use the native executable `curl.exe`, because `curl` can refer to a shell alias rather than curl itself. Do not run the native example in Command Prompt unless you have adapted the shell quoting with authorized guidance; this lab uses PowerShell or POSIX shells.

If a required command is missing, distinguish this from a command that starts and reports a protocol failure. Record available, missing, uncertain or prohibited separately. Use the alternatives in §10 rather than attempting unauthorized installation.

### 5.2 Command reference for the guided and independent labs

The following table describes commands you will use later. It is not a checklist to execute in this orientation. Public commands require their own admission in §7. Local manual/help verification is required for platform-specific variations; macOS is not Linux and its flags can differ.

| Task | Windows PowerShell | Linux | macOS (if available) |
|---|---|---|---|
| Local configuration | `ipconfig` | `ip addr show` | `ifconfig` |
| IPv4/default route visibility | `route print` | `ip route show` | `netstat -rn` |
| Two loopback ICMP probes | `ping -n 2 127.0.0.1` | `ping -c 2 127.0.0.1` | `ping -c 2 127.0.0.1` |
| Approved public DNS | `nslookup example.com` | `dig +time=2 +tries=1 example.com A` or `nslookup example.com` | `dig +time=2 +tries=1 example.com A` or `nslookup example.com` |
| TCP listener at chosen port | `netstat -ano -p tcp` | `ss -ltn` | `lsof -nP -iTCP:8765 -sTCP:LISTEN` |
| HTTP/HTTPS client | `curl.exe` | `curl` | `curl` |
| Last native exit code | `$LASTEXITCODE` | `echo $?` | `echo $?` |

For macOS, verify the existing tools and syntax with local `man` pages or help. The `lsof` example uses port 8765; substitute the chosen port consistently when appropriate. An empty result is meaningful only if the command ran successfully enough to inspect the intended context; `lsof` can return nonzero when no files match, and limited privileges or an error may also restrict visibility. Do not interpret permission errors as proof of no listener. Windows and Linux socket lists can include unrelated local processes, and broad listings must never be copied into a public report. Filter mentally to the exact target port and address, including wildcard and IPv6 entries that might conflict. A pre-bind inspection is advisory, not a reservation or guarantee.

`dig +time=2 +tries=1` constrains the tool's query behavior but is not an absolute two-second cap on the whole command or exactly one network packet. A configured resolver can use multiple transports, follow aliases or consult other servers; a client can try multiple configured servers. Use the one permitted command invocation, not repeated queries to force a desired result. Stop DNS commands without an explicit overall time limit after a reasonable short wait, for example 15 seconds, with Ctrl+C. Record interruption rather than inventing an exit result.

### 5.3 What each tool does and does not establish

| Tool or observation | Question it answers | What it cannot establish alone |
|---|---|---|
| Address listing | Which addresses and prefixes are visible in this context? | Successful DHCP lease acquisition or remote reachability. |
| Route listing | Is a route/default route visible in the displayed table? | Actual end-to-end path, remote NAT or service health. |
| Loopback ping | Did the local stack return an ICMP echo reply under the test conditions? | TCP port, HTTP service or Internet availability. |
| DNS query | Did a configured resolver return a response or a record for this query? | Application resolver behavior, connection, TLS or HTTP success. |
| Listener listing | Is a local endpoint in a listening state? | Correct content, remote reachability or application completion. |
| curl | Was a transfer attempted, did it receive HTTP status/content, and what timings/errors were reported? | Exact packet trace, complete remote path or business outcome. |

An exit code is a program's reported result, not a universal protocol code. Capture it immediately after the native executable returns, before another command changes it. If the executable did not run, or the shell did not preserve an exit status, record U rather than a stale value. PowerShell `$LASTEXITCODE` is for native programs, not arbitrary cmdlet errors. Keep tool exit status, HTTP response status and DNS response class in separate evidence fields.

## 6. Local fixture preflight and expected observations

### 6.1 Choose and verify the listening endpoint

The guided lab uses TCP port 8765 as its example. This is an unprivileged high port in common environments, but no port is guaranteed to be free or allowed by local policy. A permitted alternate such as 8766 is acceptable if the first is occupied. A high port is not a security boundary.

Before starting the server in the guided lab, inspect the local listener table at the selected port. If an unrelated or unknown listener is present, leave it alone. Choose a different permitted unused high port, or stop if uncertain. Substitute that port in every command, URL, diagram and listener inspection, including the cleanup check. Do not attempt a connection to identify an unknown service. A bind attempt may still fail after a successful preflight check because another process could acquire the port in the meantime, or because of permissions or other OS socket rules.

The planned launch command on a POSIX shell is:

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

On Windows PowerShell, select one existing interpreter:

```powershell
py -3 -m http.server 8765 --bind 127.0.0.1
```

Alternatively use `python -m http.server 8765 --bind 127.0.0.1` with your verified Python 3 executable. If using `python3` on macOS, use the POSIX example. These commands are for reference during admission; the guided lab controls when to run them.

`-m http.server` invokes the installed standard-library server module; `8765` selects the port; `--bind 127.0.0.1` restricts the listening address. The working directory determines which files the default handler serves. This is why the directory check is as important as the binding check. Python's simple HTTP server is intended for limited development/testing use, not production, and can follow symbolic links. The fixture therefore has no symlinks or non-synthetic content.

After successful startup, verify the local endpoint is exactly `127.0.0.1:<chosen-port>` in TCP LISTEN state and belongs to the process you just started, using the available socket tool and your controlled launch context. A log line alone is insufficient; an unrelated listener on the same port is not proof of ownership. The listing may omit process ownership due to permissions; if the controlled pre/post observations and available information cannot establish the correct listener and binding, stop your own process and mark the step blocked. Never escalate privileges to obtain that evidence.

If a firewall or security prompt appears, do not authorize new access or change its rules. Stop and consult the authorized mentor. If the server reports any wildcard, LAN, other unexpected address or accidental directory, stop it immediately; do not continue the exercise. Record only the relevant sanitized condition and cleanup.

### 6.2 Local investigation plan

| Phase | Prediction under normal fixture conditions | Evidence to preserve |
|---|---|---|
| Baseline | Loopback exists; ordinary interface/default route may or may not be visible. | Redacted labels, prefix/mask awareness, route presence. |
| Bounded ICMP (if permitted) | A loopback response may be returned. | Probe count, response summary, exit code if available. |
| Own listener | The selected address and TCP port appear in LISTEN. | Exact synthetic endpoint, state and ownership confidence. |
| Existing resource GET | HTTP 200 and marker `network-lab-ok`; successful transfer expected. | Status, marker match, exit code. |
| Missing resource GET | HTTP 404; curl can return exit code 0 without `--fail`. | Status and exit separately. |
| Fresh timing GET | HTTP 200; cumulative timing fields and body result available. | Timing values in seconds, marker match, command status. |
| Stop server | Own foreground process ends; listener is no longer present. | Shutdown and subsequent filtered listener observation. |
| One stopped-listener GET | If port remains unused, no HTTP response and nonzero transfer exit expected (often 7). | Exact status/exit and safe interpretation. |

Do not treat any of these expectations as observed. If an expected outcome fails, preserve the actual outcome, consider safe alternative explanations and record a limitation. If the port becomes occupied after shutdown, skip the stopped-listener request; do not contact the new owner. A snapshot cannot eliminate every race condition, so minimize the interval between the check and the permitted request. If uncertain, mark unavailable. TIME_WAIT after a TCP exchange is not a listener and need not be eliminated.

The numeric local URL is `http://127.0.0.1:8765/index.html`. Using the numeric address avoids ordinary hostname resolution and IPv4/IPv6 selection ambiguity. It also makes the exact intended endpoint apparent. `localhost` might resolve to IPv6 `::1` rather than IPv4, depending on system resolution behavior; an IPv4-only listener does not automatically accept an IPv6 connection. No extra probe is needed to learn this distinction.

### 6.3 Local client option contract

The guided lab's local curl commands use `--disable` as the first option to ignore default curl configuration, and `--noproxy '*'` to request direct access to the owned numeric-loopback fixture. The latter is limited to this local test; if policy disallows local bypass, do not use it. This is not a way to bypass required public proxies. The local time limits are `--connect-timeout 3` and `--max-time 10`. These are connection and overall operation limits in seconds, not measured delay values.

The guided lab will specify the exact GET and timing commands. It does not use `--fail` for the controlled missing-resource request, because comparing HTTP 404 with a completed transfer is a learning objective. It uses plain HTTP only for synthetic data in the explicit loopback context. This is not a recommendation to use plain HTTP for remote or sensitive communication.

The timing output file (planned name `local-body.txt`) must be new and located in terminal B's private notes directory, outside the served folder. Verify it will not overwrite anything. Do not use curl's verbose mode or a browser's developer tools to collect unrelated information. Record only the expected marker match and fields required for the activity.

## 7. Conditional public access preflight

### 7.1 Public access gate

Complete the following decision independently of local admission. Public egress may be unavailable while the local lab is perfectly feasible.

- [ ] I have explicit permission to perform the documented ordinary DNS lookup and one small HTTPS GET from this device and network.
- [ ] I know that `example.com` is the only permitted public destination named by the lab and will use the configured resolver and approved egress route.
- [ ] I can verify that the existing curl configuration and required proxy/trust environment are appropriate for the authorized request.
- [ ] I can make the request without credentials, cookies, private data, redirects, automatic retries, additional URLs, custom DNS or weakened certificate checks.
- [ ] The available tool supports the required time and size controls, and its version-specific limits are acceptable under the authorization.
- [ ] I have a new private output filename and know how to interrupt the command safely if it behaves unexpectedly.

If any required item is false or uncertain, mark the public component blocked. Continue only the admitted local/paper work. Do not alter configuration or choose a new site to obtain a result. If approved egress requires a proxy or authentication that would conflict with these lab restrictions, obtain a mentor-approved equivalent within scope or leave the public component pending. Never bypass the required proxy, export its configuration or disclose credentials.

### 7.2 Public request contract

The guided lab will permit one ordinary DNS lookup using the configured resolver (`A` where explicitly selectable; some tools also ask for other record types), with an optional AAAA query only if relevant and approved. It will then permit one ordinary small HTTPS GET to the documentation domain, subject to safe admission. The command below is a preview of the fixed public request contract, not an additional request to run now.

```bash
curl --connect-timeout 5 --max-time 15 --max-filesize 65536 --silent --show-error --output public-body.txt --write-out 'status=%{http_code} dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} first_byte=%{time_starttransfer} total=%{time_total}\n' https://example.com/
```

Use `curl.exe` in PowerShell; single quotes are intended for these shell environments. This command preserves approved default configuration (unlike the local fixture command). Privately verify that defaults do not inject additional URLs, credentials, unsafe TLS behavior, retries, uploads, redirects, verbose logging or other incompatible options. If you cannot establish this, do not execute it. Do not use a local configuration override to evade policy. A legitimate proxy can affect DNS, connection and TLS observations.

The time limits help bound an operation. The size limit is 65,536 bytes = 64 KiB. It is not an exact cap on all bytes exchanged on the network (DNS, protocol headers, proxy communication and TLS overhead are separate). Before curl 8.4.0, `--max-filesize` did not enforce a size limit for transfers with an unknown size in advance; later versions can abort such a transfer at the threshold. If the authorized scope requires an enforceable cap that the installed client cannot provide, leave the public exercise pending. Do not silently drop required flags. Check the installed version and approved policy; do not install or update software to satisfy this lab.

Ordinary DNS or a single GET can involve several underlying exchanges. The exercise limits learner-initiated commands, not every packet; DNS caching, resolver fallback, connection negotiation and proxy behavior can vary. Do not perform repeated attempts, follow 3xx responses or generate public failure traffic. On a TLS verification error, stop and record only the sanitized error. If a public endpoint returns an error, an actual authorized failure is valid diagnostic evidence, not a reason to force a successful result.

The independent lab normally reuses the guided public evidence with its original ID. A separately authorized fresh run is limited to at most one ordinary A query and one small HTTPS GET, with the same safety constraints. The optional AAAA query is not required for the independent lab. The final project reuses admissible evidence as specified by its own criteria; a new public request is not automatically authorized by changing phases.

## 8. Integrated request paths and interpretation

### 8.1 Local versus remote paths

```text
LOCAL: direct numeric IPv4 loopback, synthetic HTTP fixture
client process -- socket / TCP -- local kernel -- socket / TCP -- server
       GET /index.html ------------------------------------------->
       <----------------------------------------- HTTP status/body

REMOTE: conceptual fresh direct HTTPS over TCP
client -> configured name resolution -> destination address
       -> route / next-hop link delivery -> TCP connection
       -> TLS negotiation and service identity verification
       -> HTTP request -> responding component -> HTTP response
```

The first path is scoped to the local kernel; no physical network traversal or ordinary DNS resolution is needed. The second is a conceptual model, not a claim about the actual public path. Cache reuse, an approved proxy, TLS termination, address-family selection, QUIC and connection reuse can change the sequence or its interpretation. Do not claim actual packet headers, DNS delegation, router hops, NAT mappings, remote origin identity beyond the verified service name, TLS handshake messages or congestion windows from these basic commands.

Apply the following evidence distinctions to both diagrams: O for directly recorded tool results, I for mechanism-based interpretation, S for invented training examples and U for unknown or unavailable evidence. A conceptual arrow can be labeled I without pretending a packet trace was collected.

### 8.2 Diagnose the boundary, not a guessed cause

| Observation | Supported interpretation | Next bounded action / limitation |
|---|---|---|
| No usable local configuration visible | Configuration may be incomplete in this context. | Record the visible state; do not renew DHCP or change routes. |
| DNS NXDOMAIN | Resolver reported a nonexistent name in its view. | Verify the intended name/context on paper; no arbitrary test names. |
| DNS timeout | No usable response arrived before the wait ended. | Record the timeout and scope; not proof the name is nonexistent. |
| ICMP no reply, HTTPS succeeds | The ICMP and application outcomes differ. | Preserve both; ICMP policy is one possible explanation, not proven. |
| Own listener absent | No matching listener was observed in the inspected context. | Check the intended process/context; visibility or permissions may limit observation. |
| curl connection failure | Connection establishment failed as reported. | Inspect your own local listener where applicable; not proof of a firewall block. |
| TLS verification failure | Client reported a certificate or service-identity verification failure. | Stop; do not bypass verification. |
| HTTP 404 with curl exit 0 | HTTP component answered with a missing/not disclosed resource; transfer completed as reported. | Check the controlled path; not proof of failed DNS or TCP. |
| HTTP 429 or 503 | Responding HTTP component reports rate limit or unavailability. | Record status; no automatic retries. |
| HTTP 200 but wrong marker | HTTP response succeeded, but expected content was not verified. | Check only your own synthetic fixture and selected path, then record the mismatch. |

Curl `000` in the status field is a tool representation of no received HTTP status, not an HTTP server response code. A nonzero curl exit can occur after an HTTP status was received (for example, an interrupted body transfer), so status and exit code must both be recorded. A successful status does not establish application correctness or the exact responding origin. Do not infer a unique cause when several fit the evidence.

### 8.3 Worked timing and rate reasoning (synthetic)

Consider a hypothetical fresh direct HTTPS operation with these cumulative times:

| Field | Synthetic seconds |
|---|---:|
| `time_namelookup` | 0.020 |
| `time_connect` | 0.070 |
| `time_appconnect` | 0.120 |
| `time_starttransfer` | 0.200 |
| `time_total` | 0.250 |

Under this simplified direct, successful, sequential model:

```text
Approximate connection phase = 0.070 - 0.020 = 0.050 s = 50 ms
Approximate TLS phase        = 0.120 - 0.070 = 0.050 s = 50 ms
Post-TLS to first byte       = 0.200 - 0.120 = 0.080 s = 80 ms
Remaining transfer           = 0.250 - 0.200 = 0.050 s = 50 ms
```

The post-TLS interval contains request/response communication and server work; it is not pure processing time. The fields are cumulative from operation start. Zero can indicate a phase was not applicable or did not complete, rather than an instantaneous successful phase. For plain loopback HTTP, TLS is not applicable; for a numeric address, the lookup timing field does not establish an external DNS transaction. Do not blindly subtract values from a failed, reused, multiplexed or proxied connection. These values are S, not expected targets or measured results.

Suppose a different synthetic operation returns 20 MB of useful data in 4 seconds. Using decimal units, 20 / 4 = 5 MB/s = 40 Mbit/s. This is an average useful-data rate over the specified operation, not physical path capacity. Another example: ideal transfer time for 8 MiB over 64 Mbit/s is (8 × 1,048,576 × 8) / 64,000,000 = 1.048576 seconds, excluding overhead and setup. These examples are paper-only. Do not generate large transfers to reproduce them.

## 9. Evidence, reproducibility and privacy standard

### 9.1 Evidence labels

| Label | Meaning | Laboratory example |
|---|---|---|
| O — Observed | Directly recorded by the learner in the authorized environment. | Actual filtered listener row or actual curl status. |
| I — Inferred | Reasoning from observations and the network model. | A plausible cause of a failed connection, with alternatives. |
| S — Synthetic | Deliberately invented values or diagrams for practice. | The timing example above. |
| U — Unavailable | Missing, blocked, unknown or not applicable; state which. | DNS command unavailable; TLS not applicable to plain HTTP. |

Predictions are not observations. An O record copied from a previous authorized activity must retain its original ID and be marked reused, not presented as new evidence. Supplied synthetic or mentor-side examples are not learner-observed results. A calculated estimate from actual measurements is I, linked to the underlying O records; a calculation using invented inputs is S. Use labels per statement when a record mixes observations and interpretation. A valid observation of failure is still O; its unverified cause is I or U.

### 9.2 Observation record

Use `../learning-notes.md`, especially §5.2 and §8, as the primary journal template. Keep one record per meaningful observation. The following compact form is a planning aid, not a new required file.

```text
Observation ID / parent activity (PREP-01, LAB-G, LAB-I, PROJ-01):
Date, local time, timezone:
OS / shell / relevant tool version (redacted):
Authorization and exact scope:
Command or procedure (redacted, not executable if placeholders):
Prediction and reason (before execution):
Actual result / protocol status / expected marker match:
Native exit status (immediately captured, or U/N/A):
Evidence type (O/I/S/U) and origin (new/reused/supplied):
Interpretation — what this establishes and does not establish:
Alternative explanation / confidence and reason:
Next bounded action or blocked reason:
Cleanup status (if applicable):
```

Record raw time fields with their units before deriving a difference; document the formula, inputs, result and assumptions. Record the command actually used, including the substituted local port, but redact identifiers not needed for reproduction. Record the source activity ID when reusing evidence. Record confidence qualitatively (high/medium/low with a reason), not as invented probabilities. A reviewer should be able to understand your reasoning without seeing your actual network inventory.

### 9.3 Privacy-preserving transformations

| Data class | Shareable representation |
|---|---|
| Assigned IPv4/IPv6 addresses, gateway, DNS server addresses | Labels such as `local-interface-A`, `gateway-present`, `configured-resolver`; prefix length if appropriate and nonidentifying. |
| Actual MAC addresses, device/host names, internal domains | Omit or replace with consistent synthetic labels. |
| User directories and process details | `private-fixture`, `private-notes`, `own-server`; omit unrelated paths and IDs. |
| Credentials, tokens, cookies, authorization headers, proxy secrets | Never collect or disclose; omit rather than merely shortening. |
| Public DNS answer addresses and diagnostic dumps | Record answer type/count and outcome; redact actual addresses and irrelevant details. |
| Explicit loopback and synthetic values | Preserve `127.0.0.1`, selected lab port and synthetic marker where needed. |
| Time, tool and OS versions | Record minimum necessary details; avoid host serials, account identifiers and personal data. |

Never publish full `ipconfig /all`, `ss`, `netstat`, `ifconfig` or verbose HTTP output. Do not capture screenshots with unrelated processes, browser tabs, notifications or sensitive content. If a tool unexpectedly exposes sensitive data, stop collection, do not share it, and follow the authorized privacy procedure. Do not modify or delete unrelated files to sanitize evidence. Redaction placeholders are not commands to execute.

### 9.4 Worked evidence example (S, not an executed test)

| Field | Illustrative record |
|---|---|
| ID / origin | `DEMO-S-01`, supplied synthetic example |
| Environment | Hypothetical Linux shell, curl available |
| Prediction | Missing fixture file should produce 404 if server remains running. |
| Illustrative result | HTTP 404, exit 0, selected loopback endpoint. |
| Evidence label | S for the hypothetical outcome; no actual execution. |
| Interpretation | The HTTP response reports a missing resource; transfer success and HTTP success differ. |
| Limitation | No observation of an actual process, packet, file or remote service. |
| Alternative | A different HTTP component could also produce 404; in a real run verify ownership and path. |
| Confidence | High in the stated model; no confidence claim about a live environment. |
| Next step | In the admitted guided lab, compare with the own-listener and marker evidence. |

Do not copy the illustrative result into a real observation entry. The purpose of this example is to demonstrate evidence structure and restrained conclusions.

## 10. Stop conditions, alternatives and cleanup

### 10.1 Response to blockers

| Condition | Required action | Effect on evidence or completion |
|---|---|---|
| Workstation or workspace not authorized | Do not begin live work. | Local and public work U/pending; paper preparation only. |
| Server/client/inspection contexts differ | Stop and choose one permitted context. | No live conclusion until context is established. |
| Python 3 missing or cannot bind safely | Use an authorized mentor-provided equivalent loopback fixture, if available; otherwise use the paper scenario. | Live local service requirement pending if not actually performed. |
| curl missing | Use an existing browser for the exact local positive and 404 URLs if authorized; browser tools only if already familiar. | Curl timing and exit-code evidence U; revisit later. Do not automatically substitute browser public access. |
| Listener tool missing, incomplete or unable to confirm scope | Do not start the fixture if no safe verification is possible; stop your own fixture if already started. | Listener evidence and live service gate pending. |
| Port already in use | Leave the existing process alone; choose another permitted unused high port or stop. | Record the advisory finding, not a remote probe. |
| Security prompt or unexpected binding | Stop your own server; do not grant access or edit policy. | Safety review/remediation required before any repeat. |
| Ping unavailable or returns an error | Record the actual condition; do not elevate privileges or ping another host. | ICMP evidence U or O for actual failure; not proof of HTTP failure. |
| DNS utility unavailable or public egress prohibited | Use the supplied synthetic scenario for reasoning. | Live public DNS or HTTPS evidence remains pending as applicable. |
| Public response or TLS verification fails | Record the sanitized outcome and stop the attempt. | Real authorized failure is O; cause is not automatically established. |
| Timing or output option unsupported | Do not drop required safety options. Seek approved equivalent or mark the relevant step pending. | Record missing timing or live evidence separately. |
| Sensitive data appears | Stop collection and follow authorized privacy procedures. | Do not share; remediate before submission. |
| Cannot verify cleanup | Do not proceed to another fixture or declare completion. | Cleanup gate pending; seek help. |

A browser fallback may show a response or browser error, but does not supply curl's native exit codes or its timing fields. Browser behavior can include caching, prefetching or additional resource requests; use only the admitted exact loopback URLs, and do not use a browser to circumvent policy. A mentor-supplied alternative must preserve loopback scope, synthetic-only content, bounded operation, verifiable ownership and cleanup; document differences honestly. Do not treat a synthetic dataset as an alternative to required live verification.

### 10.2 Cleanup contract

Plan cleanup before startup. The guided and independent labs will require you to:

1. Stop only your own foreground server using terminal A's Ctrl+C and verify it has returned to the shell.
2. Inspect the same local port in the same context and confirm the expected listener is absent. Preserve minimal evidence. TIME_WAIT or other residual connection state is not the same as LISTEN.
3. If another process now owns the port, do not contact it. Mark the stopped-listener test blocked and document why. Do not remove that process.
4. Perform the single documented stopped-listener check only when the port is still unoccupied and the check is admitted. If the command returns an unexpected response, stop and report it; do not explore further.
5. Remove only your own temporary synthetic fixture/output files if desired, using familiar safe file-manager or editor operations. Preserve required redacted records. Do not recursively delete a parent folder or unrelated material. If a file cannot be removed safely, document the residual file and keep it private.
6. Confirm that the exercise's own listener is no longer running and record whether any unexpected changes or issues occurred. Do not assert that all services on the machine are stopped or all background activity is absent.

Record the cleanup observation separately from the connection failure. A failed GET is not proof of process shutdown. An interrupted command is not proof of safe cleanup. If the learner cannot verify the cleanup conditions, seek assistance within the existing authorized environment and leave the activity incomplete.

## 11. Laboratory workflow and deliverable contract

### 11.1 Guided lab — LAB-G

File: `01-trace-a-localhost-and-public-test-request-guided-lab.md`.

The guided lab introduces the complete controlled sequence: configuration and route baseline, optional two-probe loopback ICMP observation, synthetic fixture setup, own listener verification, HTTP 200 and body comparison, HTTP 404 and native exit status, timing measurement, stop and listener absence, permitted stopped-listener failure, conditional public DNS and HTTPS attempt, path comparison and final cleanup.

Prepare predictions before commands, not after seeing the outputs. The guided file will provide exact command sequences and synthetic fallback data. Record the following:

- Admission and environment details, relevant tool versions and port selection.
- A redacted baseline and actual command/result records for every attempted step.
- Own listener evidence, success marker, missing-path response, timing fields where supported, native exit status and cleanup evidence.
- Local and remote path diagrams, clearly labeling observation, inference, synthetic data and unknowns.
- Authorized public DNS and HTTPS evidence or explicit pending reasons; a genuine external failure is documented, not hidden.
- A comparison of HTTP-level error, connection failure and unavailable evidence, plus a short reflection on what remains unknown.

The guided activity is a learning run, not an independent competency assessment. Use the journal's LAB-G activity template; do not fill blanks with expected values. If no live operation is admitted, complete the supplied paper scenario and leave the corresponding live gates pending.

### 11.2 Independent lab — LAB-I

File: `02-independent-practice-and-evidence.md`.

Reconstruct the investigation without copying the guided conclusions. Use a fresh synthetic fixture, a different marker and a different permitted unused high port. Predict the outcomes, verify the bind, compare the positive and missing-resource responses, and check the stopped-listener failure only after verifying safe cleanup. Explain the difference between the explicit IPv4 URL and possible `localhost` address-family selection; no unrelated probe is needed.

Required submission components:

| Deliverable | Minimum content |
|---|---|
| Command/result table | At least six meaningful entries, including explicit blocked or not-applicable entries where relevant; more entries as required by the lab. |
| Two diagrams | One local and one remote layer diagram, each with evidence labels and scope boundaries. |
| Two rate calculations | Clear given units, formula, substitution, result and limitations. |
| Three failure interpretations | Evidence, likely boundary, alternative explanation, confidence and safe next step. |
| Cleanup note | Actual own-process stop and listener verification, output disposition and unresolved limitations. |
| Public evidence lineage | Reuse guided evidence with original observation ID, or document separately authorized new evidence under the tighter limits. |

Each observation includes predicted versus actual result and an alternative explanation with confidence. Do not claim repeated observations if you only reused guided evidence. Analyze public failure cards synthetically; do not generate actual public failures for the assignment. Six entries alone are not sufficient if other required deliverables are absent. Missing tools or access require an honest paper checkpoint and remediation, not a fabricated practical record.

### 11.3 Relationship to the final project

The project will be a network request investigation dossier, not a deployed application or a new networking platform. The two labs build the skills and evidence needed to diagnose a simulated AI API client failure before attributing it to the AI model. Use the project README and actual acceptance criteria to determine how evidence may be reused, what must be independently reproduced and how it is assessed. Do not start the final project merely because you completed this orientation.

The module roadmap proposes a project/mastery target of 85/100 plus mandatory gates. This laboratory README does not set a new numerical laboratory grade or replace the project acceptance contract. A score cannot override missing required practical evidence or a safety failure. The final project criteria, when available, are the relevant assessment document.

## 12. Admission checklist and completion gates

### 12.1 Preparation record — PREP-01

Fill this in the existing private learning journal. Status values: Ready, Blocked, Pending or Not applicable, with a reason. A not-applicable public task because of lack of permission still leaves the live public requirement pending for full mastery.

| Admission requirement | Learner status / reason |
|---|---|
| Authorized workstation and private workspace | |
| Upstream safe-lab and shell prerequisites reviewed if supplied | |
| Theoretical readiness questions answered independently | |
| Same host/network namespace for server, client and inspection | |
| Existing supported tools or approved alternatives identified | |
| New synthetic-only fixture plan and separate notes area | |
| Safe port selection, bind verification and ownership procedure understood | |
| Local proxy-bypass permission established for the specific fixture | |
| Public permission and approved egress/trust configuration established separately | |
| Required curl options and version limitations understood | |
| Own foreground process stop and listener cleanup understood | |
| Project README and acceptance criteria reviewed before formal execution | |
| Evidence and redaction requirements understood | |

Do not mark an unavailable document as reviewed. If a tool is missing, state which required observation is affected. The local and public gates have separate outcomes; one does not authorize the other. Paper learning can continue safely even when live admission is blocked.

### 12.2 Completion states

| State | Meaning |
|---|---|
| Orientation complete | You understand this file and have prepared the admission record; no live execution is implied. |
| Admitted for local lab | All applicable local scope, preparation, safe binding and cleanup requirements satisfied. |
| Admitted for public component | Public authorization, configured resolver, approved egress/trust and bounded tool behavior verified. |
| Paper checkpoint | Synthetic reasoning performed; unperformed live requirements explicitly pending. |
| Guided lab evidence complete | Required live local observations and cleanup recorded; public component separately recorded, including any pending reason. |
| Independent lab evidence complete | Fresh local investigation and required independent deliverables recorded; reused public evidence identified. |
| Full practical verification | Required live local and authorized public evidence, independent reasoning, cleanup and applicable acceptance criteria satisfied. |
| Stop/remediate | Safety, ownership, privacy, cleanup or evidence-integrity concern unresolved. |

A completed local lab can coexist with pending public verification. A genuine authorized public failure may meet the diagnostic objective when it is documented and interpreted accurately, rather than requiring a particular HTTP status. An unattempted request cannot meet a required live attempt gate. Final module mastery also requires the project and module review; these labels do not independently award it.

Mandatory stop/remediation cases include unauthorized tests, exposure beyond loopback, disabled certificate verification, secret collection/disclosure, missing cleanup and fabricated evidence. Address the problem safely before resuming. If an earlier test was flawed, preserve the corrected account and reason in the private learning journal rather than overwriting the observation with an expected result.

## 13. Orientation practice — closed notes and paper only

Try these before opening the guided lab. No network operation is needed.

1. **Scope:** Your own laptop is connected to an employer-managed VPN. You know how to bypass the proxy, but do not know whether external queries are allowed. What work can you perform?
2. **Context:** A Python server runs in a Linux VM and the curl command runs in the host OS. Both use `127.0.0.1:8765`. Why might the request fail, and what is the safe preparation correction?
3. **Fixture:** Your planned served folder includes a link to another directory and an old file named `missing.txt`. What must you do before the guided activity?
4. **Tool selection:** Choose one local configuration command and one listener command for your own OS, and explain which fields you would retain in a shareable record.
5. **Port ownership:** The port check shows a listener on the example port before you start your server. What should you do?
6. **Evidence:** A hypothetical missing-file request returns HTTP 404 and exit code 0. A second hypothetical request after shutdown returns no HTTP status and exit code 7. Classify each boundary and label the evidence.
7. **Calculation:** In a synthetic direct HTTPS example the cumulative DNS, connect, TLS and first-byte times are 0.010, 0.045, 0.080 and 0.150 seconds. Calculate the approximate connection and TLS phase durations, and explain the limitation of treating first byte as processing time.
8. **Public safety:** Curl reports a certificate hostname mismatch. What should you record, and what actions are prohibited?
9. **Evidence availability:** `dig` is not installed and the required public request is prohibited by policy. Can a paper solution be recorded as full live verification?
10. **Cleanup:** After stopping your server, the listener table shows an unexpected new process on the same port. What happens to the stopped-listener check?

### Answer guide — read after attempting

1. Only explicitly authorized local preparation and observation may proceed; public work is blocked until permission and approved egress are established. If local authorization is also uncertain, limit work to paper preparation. Do not bypass the proxy.
2. The two loopback addresses can refer to separate networking contexts. Put server, client and inspection tools inside the same permitted environment, not a bridged or forwarded configuration.
3. Create a new verified private fixture containing only the synthetic `index.html`; no links or `missing.txt`. Leave the old directory and existing files alone.
4. Examples: Windows `ipconfig` and `netstat -ano -p tcp`; Linux `ip addr show` and `ss -ltn`; macOS `ifconfig` and the selected-port `lsof` command. Retain only safe labels/prefix awareness and the exact owned synthetic endpoint/state. Do not publish full listings.
5. Do not connect to or stop the existing listener. Choose another permitted unused high port consistently, or stop if uncertain.
6. Both outcomes are S. The first illustrates an HTTP error despite a completed transfer; the second illustrates connection establishment failure before HTTP in the stated scenario. Neither is a live observation.
7. Connection phase = 0.045 − 0.010 = 0.035 s (35 ms); TLS phase = 0.080 − 0.045 = 0.035 s (35 ms). The interval to first byte includes previous phases and request/response work, not pure server processing. The calculation assumes a successful fresh direct sequential transfer.
8. Record the actual sanitized verification failure and stop. Do not disable verification, edit trust, change DNS, bypass proxies or repeat until a success appears.
9. No. Record the missing utility and authorization blocker as U; use S for the paper case. The relevant live public verification remains pending.
10. Skip the stopped-listener request; do not probe the new process. Record the ownership change, your own process's shutdown evidence if available, and the blocked check. If cleanup is not established, seek authorized assistance before resuming.

## 14. Readiness sign-off and next file

Before opening the guided execution instructions, answer in your own words:

- What are the exact allowed local and public destinations, and why are they different?
- Why are loopback binding, a synthetic-only directory and separate notes all required?
- Why do permission to use a tool and successful tool execution not establish Internet or application health?
- How will you stop your own process and prove its listener is gone without disturbing other processes?
- How will you distinguish predicted, observed, inferred, synthetic, reused and unavailable evidence?
- What will you do if a tool, permission, expected response or public service is unavailable?

Record PREP-01 and remaining gaps in `../learning-notes.md`. If any admission question remains unresolved, review the corresponding section or seek authorized guidance. Do not mark practical work complete at this point.

**Next laboratory file:** `01-trace-a-localhost-and-public-test-request-guided-lab.md`.

Its purpose is to carry out the bounded local and conditional public request investigation, record actual evidence and clean up. Read the project preparation documents when supplied before formal execution. The independent activity follows the guided laboratory; do not skip to project execution.
