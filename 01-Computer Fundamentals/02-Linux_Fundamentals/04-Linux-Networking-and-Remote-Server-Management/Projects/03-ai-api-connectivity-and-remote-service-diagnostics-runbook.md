# Project 03 — AI API Connectivity and Remote Service Diagnostics Runbook

**Parent discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Location:** `Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md`  
**Type:** Independent integrated practical project with guided planning checkpoints  
**Suggested effort:** 6–10 active hours after prerequisite labs, excluding VM provisioning, remediation and review. This is a planning estimate, not a deadline or a mastery threshold.

## 1. Engineering brief and problem statement

An engineer operating an AI-enabled application receives a report that the application's API is unhealthy. A colleague assumes that the model is malfunctioning; another suggests restarting the server. Neither claim is justified without evidence. An upstream name may fail to resolve, a route may be wrong, a service may be listening only on loopback, TCP may fail, TLS may reject an identity, a proxy may intercept or reject a request, an HTTP error may be returned, or a syntactically correct response may violate the application contract. A remote login may also fail independently of the API.

Design, implement, test and document a small Linux/Bash diagnostic workflow that identifies the earliest evidenced failing layer, classifies the observed result, collects minimal corroborating evidence and provides a safe next action. Develop a reusable operational runbook and defend the reasoning behind it. The project is **not** a completed diagnostic script to copy. Reuse command mechanics from the lessons and labs; independently implement orchestration, classification, evidence validation, publication and recovery.

| Stakeholder | Operational need | Engineering consequence |
|---|---|---|
| AI application engineer | Distinguish API availability from model quality | Verify the defined HTTP and application contract, not inference correctness |
| Linux administrator | Know whether a service is actually reachable | Inspect resolver, routing, listeners, owner and service-manager state independently |
| Security engineer | Maintain trust and access controls during investigation | Strict TLS and SSH verification; no credential dumps or policy bypass |
| Incident owner | Minimal, reproducible tests and escalation | Record hypotheses, observations, uncertainties, owner and stop condition |
| Reviewer | Evidence that positive and negative scenarios were tested | Actual exits, response categories, correlated event IDs and protected known-good output |

The project deals with a bounded point-in-time health contract. It does not measure production availability, verify model accuracy, evaluate prompts, benchmark inference latency, administer a production observability stack or implement distributed tracing. Never use paid APIs, real tokens, model weights, real prompt data, third-party endpoints or confidential logs. Synthetic HTTP status values imitate response categories; they do not enforce real authentication or quotas.

## 2. Learning objectives and prerequisite admission

By completion, you should be able to trace a request through relevant network and application dependencies, choose the smallest authorized test that discriminates between hypotheses, capture tool exit codes before executing another command, distinguish transfer errors from HTTP responses and body failures, verify TLS trust and expected identity, interpret remote service state, correlate bounded synthetic logs, and design a recovery runbook that does not destroy evidence or weaken controls. Demonstrate those skills independently, not by reproducing an example verbatim.

Reuse stage 0 networking, virtualization, binary representation, operating systems and security fundamentals. Reuse module `01-Linux-Fundamentals-and-Command-Line/` for Bash, quoting, streams, variables, functions and exit statuses; `02-Linux-Filesystem-and-System-Administration/` for permissions, services, logging and recovery; `03-Linux-Text-and-Data-Processing/` for structured text, jq, validation, timestamps and evidence pipelines. Do not repeat their full curricula. Review SC01–SC08 before admission; use the following particularly relevant references. Links are original curriculum paths; in a partial checkout some destinations may be unavailable. Missing required material is a prerequisite gap, not permission to guess.

| Reference | Capability to reuse |
|---|---|
| [Lab guide](../Labs/README.md) | Environment tiers, authorization, evidence and cleanup |
| [Lab 01](../Labs/01-interface-route-and-dns-diagnosis.md) | Address, route, neighbor and NSS diagnosis |
| [Lab 02](../Labs/02-localhost-port-and-http-endpoint-testing.md) | Listener ownership, UDP echo, bind conflict, refusal |
| [Lab 03](../Labs/03-http-status-headers-timing-and-tls-inspection.md) | HTTP mock, delayed response, trust and hostname tests |
| [Lab 04](../Labs/04-ssh-key-and-host-verification-in-local-vms.md) | Fresh verified SSH connection and negative identity cases |
| [Lab 05](../Labs/05-scp-sftp-and-rsync-transfer-with-checksum-verification.md) | Private artifact transfer and independent digest verification |
| [Lab 06](../Labs/06-ssh-tunnel-to-private-local-demo-service.md) | Approved separate forwarding profile, loopback and destination checks |
| [Lab 08](../Labs/08-controlled-network-latency-and-packet-capture-lab.md) | Bounded performance tests, capture restrictions and simulated evidence |
| [Lesson 05](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/05-ip-route-get-default-gateway-and-routing-diagnosis.md) | Destination-specific routing |
| [Lesson 07](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/07-getent-hosts-dig-host-and-nslookup.md) | NSS versus DNS query results |
| [Lesson 08](../SC02-Sockets-Ports-and-Connectivity-Testing/08-ss-listening-sockets-connections-and-port-inspection.md) | Socket state versus application health |
| [Lesson 13](../SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/13-curl-timeouts-retries-timing-and-safe-credential-handling.md) | Timeout, retry, timing and secret handling |
| [Lesson 15](../SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/15-http-https-tls-certificates-and-openssl-s-client.md) | Certificate trust and hostname verification |
| [Lesson 16](../SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/16-proxy-environment-variables-and-no-proxy.md) | Proxy policy and NO_PROXY reasoning |
| [Lesson 27](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/27-ssh-connectivity-authentication-and-verbose-debugging.md) | Differentiate SSH connection, host and user failures |
| [Lesson 36](../SC06-Firewalls-and-Remote-Access-Hardening/36-secure-server-access-hardening-and-key-rotation-awareness.md) | Preserve authorized access and credentials |
| [Lesson 30](../SC07-Network-Capture-Performance-and-Container-Networking/30-network-capture-with-tcpdump-on-authorized-lab-interfaces.md) | Controlled observation and privacy |
| [Lesson 31](../SC07-Network-Capture-Performance-and-Container-Networking/31-tcp-retransmissions-latency-throughput-and-packet-loss.md) | Measurement limitations |
| [Lesson 34](../SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md) | Exact HTTP/JSON health contract and bounded checker |
| [Lesson 35](../SC08-API-and-Remote-Service-Health-Diagnostics/35-remote-service-health-checks-and-log-collection.md) | Remote health, correlation, safe log projection and escalation |
| [Project 01](01-secure-remote-linux-engineering-workstation.md) | Secure remote access and recovery plan |
| [Project 02](02-resumable-dataset-and-model-artifact-transfer-workflow.md) | Trusted evidence manifest and safe publication |

Before implementation, demonstrate Bash exit-status capture, ordinary-account permissions, loopback listener ownership, one known-port TCP test, a valid and an invalid jq predicate, and the difference between explicit CA trust and hostname verification. If you cannot explain why a green status from one tool is insufficient, return to the associated lesson. Project 01 may have restored its baseline and revoked a temporary key; do not assume its test service or credential still exists.

## 3. Requirements specification

Create `requirements.md` before writing the controller. Retain these identifiers in the test report. The project requirements refine the roadmap into observable contracts; they do not replace the module's mastery assessment.

| ID | Functional requirement | Required outcome |
|---|---|---|
| F01 | Scope and dependency inventory | Explicit authorized endpoint, network namespace, account, protocol and contract |
| F02 | Name and route diagnosis | Separate NSS result, direct DNS observation if available, and destination-specific routing |
| F03 | Transport and process diagnosis | TCP/UDP distinction, owned listener inspection, port conflict and bind-scope interpretation |
| F04 | TLS identity and trust verification | Correct CA/name accepted; wrong name and untrusted CA rejected without bypass |
| F05 | HTTP and response validation | Separate curl result, HTTP status, exactly one JSON object and semantic health |
| F06 | Timeout, retry and proxy reasoning | Bounded policy; no automatic unsafe retries or unauthorized bypass |
| F07 | Remote access and service-state inspection | Fresh verified SSH, scoped socket/process checks, optional systemd evidence |
| F08 | Negative-case classification | Correctly identify observed failing layer without inventing root cause |
| F09 | Log correlation | Match same-run service and exact ID; validate HTTP category and plausible UTC window |
| F10 | Evidence protection and transfer | Minimize, validate, redact and verify complete sanitized artifact set |
| F11 | Remediation and recovery | Reviewed minimal action, independent retest, baseline preservation |
| F12 | Operational runbook and replay | Reproducible Bash implementation, decision tree, independent test suite and handoff |

| ID | Non-functional requirement | Acceptance expectation |
|---|---|---|
| N01 | Authorization and isolation | All active requests are to admitted local/private fixtures only |
| N02 | Confidentiality | No real credentials or raw operational logs in submission; private staging |
| N03 | Trust integrity | No disabling TLS or SSH host verification; no unauthorized proxy bypass |
| N04 | Resource discipline | Finite deadlines, request budgets, small bodies, bounded logs and capture |
| N05 | Correctness under failure | Fail closed on missing/malformed status, ambiguous evidence or local processing error |
| N06 | Reproducibility | Exact fixture version, command versions, conditions and independent replay |
| N07 | Recoverability | Last valid result remains unchanged after a failed attempt |
| N08 | Maintainability | Clear state model, small components, documented outputs and explicit errors |
| N09 | Evidence integrity | Trusted source digests, matching files and limitations; no fabricated evidence |

### 3.1 Exact application health contract

For the shared fixture, a healthy observation requires **all** of these conditions on the same bounded request: curl exits zero; the HTTP status is exactly 200; the body contains exactly one valid JSON object; `.status` equals the string `ok`; `.request_id` is a string. This is a minimum semantic contract, not an exact equality check against one hard-coded object. Additional fields are allowed by this predicate. An empty string technically satisfies the roadmap's type-only ID contract; correlation separately requires a valid nonempty ID of the chosen fixture. Never report this as proven correlation or broaden the gate silently. For a stricter project version document the added requirement and test it separately.

The `lab-01` ID in the original mock is constant for `/health`, not a globally unique trace ID. Record a locally generated run identifier for each observation. Do not invent a server request ID for HTTP error bodies without one. Only the instrumented fixture in lesson 35 supplies per-request IDs and matching log records within a run. A response can pass syntax validation and still be degraded. A successful TCP connection is not an HTTP response. HTTP 000 is curl's indicator that no response code was recorded, not a status sent by a server. A partial transfer with an HTTP 200 must fail the overall gate.

## 4. Environment, tools and resource admission

Use the same tiers as the Labs guide. Path A (required where tools available) is an ordinary-user loopback-only local project. Path B is the authorized isolated two-VM extension; it is required for full remote competency. A third path uses simulated DNS/route/log observations where unavailable. It is useful for conceptual assessment, but cannot count as live execution. Tier C administrative work is not necessary to troubleshoot the supplied fixture. If instructor preparation requires changes, follow the console, backup, single-change and restore protocol from Project 01. Do not alter live firewall policy, qdisc, routes, resolvers, trust stores, service policies or credentials merely to induce a fault.

| Tool | Purpose and constraints |
|---|---|
| `ip`, `getent`, optional `dig` | Read-only interface, route and resolution observations; DNS queries only to approved fixture |
| `ss`, `ps`, optional `lsof` | Filtered socket, PID and account evidence; no unrelated process dumps |
| `nc`, Python fixture from Lab 02 | One known TCP endpoint or one verified UDP echo; never scan |
| `curl`, `jq`, `timeout` | Bounded HTTP, parsing and immediate exit recording |
| `openssl` | Disposable certificate and strict local TLS inspection |
| `ssh`, `scp` or `sftp` | Only verified private host/profile and approved paths |
| `systemctl`, `journalctl` | Read-only inspection of a named authorized service, if present |
| `sha256sum`, `cmp`, `stat`, `date` | Integrity, metadata, UTC and independent comparisons |
| Optional `ping`, `tcpdump`, `iperf3` | Only admitted scoped lab traffic per Lab 08; blocked tools remain pending |

Use ordinary account with sufficient free space (suggested 16 MiB private working space for small evidence and fixtures; measure, do not fill disk). For VMs, estimate host headroom separately; two guests at 1–2 GiB each is a provisional 2–4 GiB guest allocation, not guaranteed system requirements. No GPU or paid service needed. Check actual tool versions and supported flags. WSL mirrored networking can change exposure and container namespace visibility can differ; no capture or admin capability escalation to satisfy a gate. Install missing tools only via separately authorized provisioning, never as an ad-hoc fix in a shared runner.

| Resource | Project limit |
|---|---|
| HTTP connection and total time | 2 s connect; 4 s transfer normally; external 8 s deadline plus 2 s termination grace |
| Deliberate application timeout | One bounded GET with 1 s total against the Lab 03 three-second fixture |
| Response size | 4 KiB for controlled API bodies; use supported `--max-filesize 4096`, check file size again |
| Requests | Sequential only, at most 10 active attempts per scenario including retry and failures; record totals |
| Retry | At most one additional GET only for a documented transient case; no automatic POST, 401, 403, 429 or TLS retry in this assignment |
| Fixture processes | One active fixture per phase where possible, 180 s maximum plus termination grace; restart in fresh workspace for independent replay |
| Logs | At most 30 selected records and 16 KiB for synthetic processing; bound command time independently; record count alone is not a byte cap |
| Capture/performance if admitted | 12 packets, 96-byte snaplen, 10 s wall cap; TCP 5 Mbit/s or UDP 2 Mbit/s for 5 s, one stream, sequential |
| Secure evidence transfer | Small sanitized package, no private keys; 30 s deadline plus grace, verify size and checksum |

Curl before 8.4.0 cannot generally enforce `--max-filesize` if size was unknown in advance; later versions improve this behavior. Do not rely on that flag as a universal disk or decompression limit. The admitted fixtures return small bounded bodies; unknown-size/untrusted endpoints are out of scope. No redirects, decompression, external proxy or background load. An external timeout bounds the local command, not every remote process. If permissions, ownership, version behavior or target identity are uncertain, stop.

## 5. Architecture, trust boundaries and state model

Draw the actual topology in `topology.md` before running. The illustration below uses the roadmap addresses, not discovered addresses. On a single host, every active probe is to an owned loopback fixture. In Tier B, the standard fixture still binds only to the server's own loopback. The client can compare server-local results to a separately approved SSH tunnel, or an instructor-prepared service bound to an explicitly authorized private address. Never modify the standard mock to listen on all interfaces. Do not confuse the two loopback namespaces.

```text
Path A: ordinary user, one network namespace
  client Bash -> resolver/address -> route -> TCP -> [TLS] -> HTTP -> JSON
       |                                                        |
       +---------- private evidence and independent gate -------+
  owned HTTP/TLS fixture on 127.0.0.1:actual_port (no upstream calls)

Path B: private isolated virtual switch, no public ingress
  Client A (example .10) ---- verified SSH ---- Server S (example .20)
     |                                           |  scoped ss/ps/service/logs
     | local loopback forwarding listener        |  loopback mock API
     +-------- approved destination only --------+
     private sanitized evidence <- verified transfer <- server projection
  independent consoles; authorized private service optional; peer B only
  if explicitly approved for negative checks
```

| Component | Responsibility / invariant |
|---|---|
| Admission and inventory | Resolve only the fixed authorized test target, no arbitrary URLs/flags or external names |
| Network diagnostic stage | Record observations separately; a route lookup is not a packet test |
| Transport stage | Establish known TCP probe; UDP requires verified response; no assumption from send success |
| TLS stage | Independent trust and expected identity; SNI alone is not verification |
| Application probe | Single bounded GET with separate transfer and HTTP outcomes |
| Validator | Exact response contract; fail closed on malformed/multiple/empty data |
| Correlation stage | Match synthetic service/run/request ID/status/window; report uncertainty |
| Evidence publisher | Exclusive private staging, validated sanitized output, retain prior valid result |
| Runbook and reviewer | Discriminating tests, safe recovery, escalation and independent defense |

State model: `admitted -> observing -> transfer-complete -> HTTP-accepted -> body-validated -> evidence-verified -> published`. Any required stage may instead end `blocked`, `inconclusive`, `failed` or `remediation-required`. Only publish a healthy record if every necessary health gate has succeeded. Failure evidence is valuable but belongs in separate incident records and cannot replace the last-known-good record. A failed check must not leave a previous success labeled as current: include observation UTC and last-known-good age, display the current failed state explicitly. Remote administrative visibility is a separate status; do not call an API unhealthy solely because SSH failed, and do not declare remote competency passed based on local success.

## 6. Milestone A — prepare fixtures, contract and baseline

### 6.1 Guided admission and read-only inspection

In a dedicated non-root Bash shell, create an exclusive private workspace once. Stop if the prerequisites fail. In a VM use separate workspaces for client and server; do not share secrets or reuse a different lab's mutable output. Inspect the directory and ownership, keep the path privately, and select one fixture at a time.

```bash
[[ $(id -u) != 0 ]] || { printf 'Ordinary account required\n' >&2; exit 1; }
umask 077
LAB_DIR=$(mktemp -d "$HOME/linux-net-lab.XXXXXXXX") && cd "$LAB_DIR" && export LAB_DIR || exit 1
stat -c 'owner=%u mode=%a type=%F' "$LAB_DIR"
for tool in ip getent ss nc curl jq openssl timeout python3 sha256sum; do
    if command -v "$tool" >/dev/null 2>&1; then printf '%s available\n' "$tool"; else printf '%s missing\n' "$tool"; fi
done
```

Review installed versions and compare to the lab. Confirm no unsupported system-wide changes are needed. Use the following read-only observations for Path A; private network addresses and interfaces must be verified before replacing the scope. A route result of `local` supports loopback selection; it does not confirm a listening service. Keep full results private and share only synthetic or anonymized fields.

```bash
ip -br link show dev lo
ip -br addr show dev lo
ip route get 127.0.0.1
getent hosts localhost
```

For the authorized private VM, inventory the specific client/server interface, prefixes, route to the actual approved server, gateway if relevant, and neighbor state. The system NSS result (files, DNS and other configured sources) can differ from a direct DNS query. If an instructor supplies a lab-only DNS name and resolver, use Lab 01's bounded query, inspect answer, RCODE and expected address, and stop if the resolved address is outside the approved set. Never send a subsequent request merely because a name resolved. A direct DNS failure is not interchangeable with NSS failure. A `.test` TLS mapping via `--resolve` deliberately bypasses normal name resolution for this owned fixture; record it as explicit mapping, not proof of DNS functionality.

### 6.2 Reuse the exact fixtures

Copy the exact `mock_api.py` from Lab 03 / lesson 34 into a new workspace, preserving its code. Start it in terminal A using the lab's foreground `timeout -k 2s 180s python3 mock_api.py`; record the actual emitted ephemeral port. In terminal B in the same namespace, verify port, loopback bind and owned PID before active probes. `ss -ltnp` filtered by exact port and `ps` on the observed owned PID provide complementary evidence. If process information is hidden by permissions, mark ownership unverified; do not probe or kill unknown listeners. For TLS use a separate fresh workspace and the exact Lab 03 key/certificate workflow with `lab.test`, `cert.pem`, `key.pem` and `--tls`. Do not share the key or add the certificate globally. For delay and UDP echo reuse Lab 03 and Lab 02 respectively. Use the separate lesson 35 `log_demo.py` when real synthetic log correlation is required; it is not the shared mock.

| Fixture | Supported observations | Boundary |
|---|---|---|
| Shared mock HTTP | `/health`, `/unready`, `/unauthorized`, `/limited`, `/error`, `/missing`, `/broken`, `/artifact` | No actual auth, quotas or request log; fixed IDs |
| Shared mock TLS | Correct trust/name, wrong name, missing CA | Self-signed local test only, not production PKI |
| Delayed HTTP fixture | Client deadline expires after TCP connection | Application delay, not physical network impairment |
| UDP echo fixture | One exact datagram response | No statistical loss rate |
| Lesson 35 instrumented fixture | `/health`, `/unready`, `/error` with unique in-run IDs and event lines | Log categories describe synthetic behavior, not root cause |
| Supplement below | 403 and 200 containing multiple JSON values | Additional synthetic responses only |

The original shared fixture does not implement 403 or multiple JSON documents. To exercise these two missing cases without changing the original, save this small supplied supplement as `extra_mock.py` in a fresh private directory. It is only a teaching fixture, not the learner's solution. Run under the same ordinary-user, loopback-only, bounded lifetime procedure. It accepts no user-supplied destination, uses no secrets and makes no external calls.

```python
from http.server import BaseHTTPRequestHandler, HTTPServer

class Extra(BaseHTTPRequestHandler):
    def setup(self):
        super().setup()
        self.connection.settimeout(3)

    def log_message(self, *args):
        pass

    def do_GET(self):
        if self.path == '/forbidden':
            status, body = 403, b'{"error":"synthetic_forbidden"}'
        elif self.path == '/multiple':
            status, body = 200, b'{"status":"degraded","request_id":"first"}\n{"status":"ok","request_id":"second"}'
        else:
            status, body = 404, b'{"error":"missing"}'
        self.send_response(status)
        self.send_header('Content-Type', 'application/json')
        self.send_header('Content-Length', str(len(body)))
        self.end_headers()
        self.wfile.write(body)

with HTTPServer(('127.0.0.1', 0), Extra) as server:
    print(server.server_port, flush=True)
    try:
        server.serve_forever()
    except KeyboardInterrupt:
        pass
```

### 6.3 Independently build the admission contract

Design a small manifest of fixture label, expected namespace, actual endpoint, permitted paths, allowed method, trust mode and test budget. Prefer fixed fixture-specific constants over arbitrary input; validate port as decimal 1024–65535 with no leading zeros and require independently verified ownership. A valid numeric port is not authorization. If a remote host is allowed, validate the exact approved name/address, not simply private-address syntax. No `eval`, unreviewed shell expansion, dynamic command strings, arbitrary curl arguments or user-supplied proxy addresses. Record actual UTC, tool versions, file digest of each fixture and its path relative to the submission, and the expected outcomes before executing. Create a plan for all scenarios in §11, including unavailable cases. Independently distinguish TCP connection from UDP echo evidence and record at least one owned TCP baseline. Follow Lab 02 for UDP, not a UDP port scan.

## 7. Milestone B — implement the diagnostic controller

### 7.1 Design before implementation

Construct `diagnose.sh` and supporting Bash functions in your own `scripts/` directory. Reuse lesson 34's guided checker as a reference, not as your complete project. Define a fixed interface such as `diagnose.sh FIXTURE CASE` where labels are selected from the reviewed manifest and resolved internally. Reject unknown labels and arguments before any network action. Keep the HTTP command, validation, diagnostics and evidence publication separately testable. A setup failure must not execute a probe. Prefer `if command; then ... else ... fi` with immediate status capture to a chain of commands whose final exit hides a previous error. Do not rely on `set -e` alone. Quoted arrays are preferable to dynamically assembled shell strings. Avoid accidental pipeline exit masking. Define a documented exit contract that distinguishes successful health, transport, HTTP contract, JSON contract, local failure and invalid input; preserve raw curl/jq statuses separately. Use `not_run` where a stage was skipped. Decide how classifier errors are distinguished from application failures and defend it. Do not label a tool timeout as network congestion.

Proposed input/output schema (you implement validation):

| Field | Meaning |
|---|---|
| `run_id`, `case_id`, `fixture_version` | Local attempt identity and admitted fixture provenance |
| `evidence_kind`, `vantage` | Actual local, actual remote, simulated, documented, blocked; client or server |
| `start_utc`, `end_utc` | Observed interval, time source and uncertainty |
| `target_label`, `protocol`, `method`, `trust_mode` | Safe labels, not arbitrary URLs or credentials |
| `resolve_rc`, `route_rc`, `tcp_rc`, `tls_rc` | Individual diagnostic results or `not_run` |
| `curl_rc`, `http`, `jq_rc` | Actual result of each applicable stage; HTTP string `000` allowed only as a diagnostic indicator |
| `lookup_s`, `connect_s`, `appconnect_s`, `starttransfer_s`, `total_s` | Curl cumulative timings in seconds, or unavailable |
| `request_id`, `body_bytes`, `verdict`, `layer` | Sanitized contract fields; no ID invention or raw content export |
| `hypothesis`, `next_test`, `owner`, `stop_reason` | Bounded diagnostic reasoning and escalation |

For each case use a new private directory with no existing body or status file. Write `body.part` and metadata privately. Capture statuses immediately; never read a stale body from a previous attempt. Retain a known-good result in a distinct verified output location. On any failed or incomplete stage, write a separate sanitized incident record and preserve the prior good record unchanged, including its timestamp. Do not rename an unvalidated body into the published evidence area. A result record must distinguish `failed` from `blocked` and `inconclusive`.

### 7.2 Guided primitive: one HTTP observation

In terminal B of an admitted Path A workspace, with the actual owned mock already running, enter the observed port, check syntax and inspect its listener. **Do not run the next block until ownership, binding and scope have been independently confirmed**. These are guided primitives, not the full controller. Use a new directory for every request. This example uses explicit loopback only; `--noproxy '*'` is not permission to bypass a real proxy or organization policy.

```bash
read -r -p 'Actual verified loopback fixture port: ' PORT
[[ $PORT =~ ^[1-9][0-9]{0,4}$ ]] && (( PORT >= 1024 && PORT <= 65535 )) || exit 64
ss -ltnp "sport = :$PORT"
```

Once the listener is admitted, use the fixed `/health` route. `curl -q` must place `-q` first to ignore user curl startup config. `--proto '=http'` limits this specific HTTP phase; TLS uses `=https` instead. Do not follow redirects. A default curl invocation can return zero even for HTTP 4xx/5xx. We deliberately do not use `--fail` here because the project needs to distinguish transfer status from HTTP contract independently. Record errors privately. The outer deadline can return 124 rather than a curl-specific status; record whether the wrapper killed the command and do not pretend that code was emitted by curl. Normal curl total deadline is shorter than the wrapper's.

```bash
CASE_DIR=$(mktemp -d "$LAB_DIR/http-case.XXXXXXXX") || exit 1
if timeout -k 2s 8s curl -q --noproxy '*' --proto '=http' -sS \
    --connect-timeout 2 --max-time 4 --max-filesize 4096 \
    -o "$CASE_DIR/body.part" \
    -w '%{http_code}\t%{time_namelookup}\t%{time_connect}\t%{time_appconnect}\t%{time_starttransfer}\t%{time_total}\n' \
    "http://127.0.0.1:$PORT/health" >"$CASE_DIR/metrics.tsv" 2>"$CASE_DIR/curl.err"; then
    transfer_rc=0
else
    transfer_rc=$?
fi
printf 'command_exit=%s\n' "$transfer_rc"
```

Review the one-line metadata shape and actual return status before using any body. Check file type, ownership, no symlink and size 1–4096 bytes. If transfer failed, stop application classification and record the failed transport/local stage. If transfer succeeded but status is not exactly `200`, classify HTTP and skip the health predicate. If output missing or ambiguous, record local failure, not an HTTP outcome. Only if all those checks succeeded, execute the predicate below against that attempt's body. It is a test of the predicate only; the complete orchestration and metadata validation are your assignment. The type guard avoids indexing a scalar, slurp requires exactly one value, and `-e` rejects false/null. Do not use a stream of booleans with only the last one determining the result. Preserve immediate parser status; parser errors, timeouts or invalid output must not count as healthy. This validator accepts additional object fields and string IDs, including empty strings per §3.1.

```bash
timeout -k 1s 2s jq -es 'length == 1 and (.[0] | if type == "object" then .status == "ok" and (.request_id | type == "string") else false end)' "$CASE_DIR/body.part"
validation_rc=$?
printf 'validation_exit=%s\n' "$validation_rc"
```

Independently compare the fixed mock response to the expected object from the roadmap. Explain why that fixture identity check is stronger than the general minimum predicate and why the two tests have different purposes. Implement a synthetic unit-test table with success, array, scalar, null, missing ID, numeric ID, degraded, empty input, malformed, multiple values with last healthy and optional extra field; explicitly test the empty-string contract. Include local failure injection without harming files: a fresh empty output file or deliberately invalid metadata in a disposable test record is sufficient. Do not use real sensitive inputs.

### 7.3 TLS, proxy and retry branch

Use Lab 03's exact certificate setup with `lab.test` DNS SAN, one-day validity, private key mode 600, and a fresh explicit trust file. Verify cert dates, SAN and fingerprint offline. On the admitted TLS listener, run strict OpenSSL `s_client` using `-servername lab.test -verify_hostname lab.test -verify_return_error -CAfile cert.pem` with explicit loopback connect address, external deadline and closed stdin. Use `curl --cacert cert.pem --resolve "lab.test:$TLS_PORT:127.0.0.1"` plus the HTTP probe limits, `--proto '=https'`, and the URL `https://lab.test:$TLS_PORT/health`. Do not use `-k`, global trust imports or verification disabling. Make one wrong-name request mapped to the same owned port and one untrusted-certificate request against the fresh certificate using the same correct name but without adding the test trust anchor. Verify that your default trust does not already include the new certificate; stop if trust overrides make the negative control ambiguous. A curl TLS error may have several causes; inspect bounded private diagnostic output before identifying which, rather than assuming exit 60 is always hostname mismatch. Do not share raw session output.

Inspect only the presence of `http_proxy`, `https_proxy`, `all_proxy`, `no_proxy` and their uppercase variants; do not print values or whole environment. Explain curl's special lower-case `http_proxy` behavior, the effect of NO_PROXY, and the difference between an approved explicit proxy and an unexpected inherited proxy. For this local project ignore proxy settings only for the admitted loopback fixture as in the example. For an independent simulated proxy case, use the supplied facts in §11 (no external proxy contact). Optional actual proxy-failure exercise: only if separately admitted, use an independently confirmed closed loopback proxy port in a single explicit request to the owned loopback target, suppress inherited no-proxy exclusions for that command only, and record connection failure rather than inferring remote API failure. Do not change global variables or organization security policy. No live external proxies.

The default controller must not retry. For one independent, documented safe GET transient scenario (for example synthetic 500), design a maximum one additional request, record each attempt separately and apply a total outer deadline. A persistently failing mock may never recover; that is a valid result, not permission for more retries. A 429 response should result in stop/escalation and reviewed service limits in this project; actual `Retry-After` behavior is not implemented by the mock. A 401 category indicates a request authentication problem in an HTTP service; 403 indicates refusal to fulfill an understood request and may reflect authorization policy. The mock responses are only category examples (the simple 401 mock does not implement a full authentication challenge). Do not invent or replace credentials. Do not retry POST or use general retry-all-errors. Verify number of attempts, separate timeouts and count cap, and leave retry disabled for the TLS/401/403/429 cases.

## 8. Milestone C — remote service investigation and evidence correlation

### 8.1 Separate administrative connectivity from application health

On an authorized Tier B server, use Lab 04's verified host fingerprint and still-authorized key, separate strict profile and fresh connection. Do not resurrect a revoked test identity. Use `ssh -F "$SSH_CONFIG" -G lab-server` for effective settings (private review, not a full published dump); confirm exact HostName, User, Port, trust file, identities, BatchMode for unattended probes and no connection sharing. A successful TCP probe to the SSH port proves neither host trust nor user authentication. Remote exit status 7 from an intentional command is not SSH authentication failure. Exit 255 can indicate a connection/SSH failure; distinguish through scoped diagnostics. Use the negative key example only under Lab 04's admission and attempt budget, not brute force or changing host keys. Record actual identity failure or mark pending if credentials/logs unavailable.

Compare server-local and client observations of the same synthetic application. Standard mock binds to server loopback; it must not be directly accessible on server NIC. If using a tunnel, reuse Lab 06's **separately approved forwarding profile** because the baseline profile clears forwardings; exact local bind and destination port must be independently authorized. Verify tunnel listener ownership. If using an instructor-prepared private-bound service, record its distinct fixture contract and expected target. Do not expose the standard mock by editing its bind address. Negative direct-connect results are informative only with a healthy service baseline, known route and scope. A different path, protocol, proxy, TLS identity or fixture contract invalidates a direct comparison; document the difference rather than claiming identical measurements.

Perform read-only inspection in the authorized server session: actual account, exact listener address/port, matching PID and relevant process identity, `systemctl status lab-demo.service --no-pager` only if that approved unit exists, and a fresh server-local application check. For a user unit use `systemctl --user` and matching `journalctl --user` options. Check effective service state versus port and health; active (including active/exited) is not proof of listening or readiness. On a container without systemd, record unavailable manager and use owned foreground output instead. Do not start systemd, restart the daemon or elevate privileges for evidence. If an application is down, the next test should discriminate between process failure, bind conflict, permission and configuration, not change all of them at once.

For an admitted systemd unit, choose a small explicit UTC start/end window surrounding the run. Inspect with a bounded read-only command such as the following in the authorized server shell; replace the example time window by the actual verified one, and use only the named synthetic unit. `-n 30` bounds entries, not bytes; inspect privately, stop if the input is not safely bounded, and never publish the full journal. Unit status output may include log text and command arguments: do not publish it wholesale. Approved access is required; a permission-denied result is evidence of visibility limitation, not service failure.

```bash
# Only on the admitted server with the actual approved unit and reviewed UTC window.
# Set START_UTC and END_UTC to the actual 'YYYY-MM-DD HH:MM:SS UTC' values first.
: "${START_UTC:?set reviewed window start}" "${END_UTC:?set reviewed window end}"
timeout -k 2s 8s journalctl -u lab-demo.service --since "$START_UTC" \
    --until "$END_UTC" --utc -n 30 --no-pager
```

### 8.2 Correlation contract and independent implementation

The original mock suppresses log messages. Copy the separate lesson 35 `log_demo.py` and run it in a fresh private workspace; its port is emitted on stderr, its JSONL event records on stdout. Stop the fixture before processing stable log files. Use its three known GET cases, `/health`, `/unready`, `/error`, under the same budgets. Capture actual client IDs/status and times, including failures where the instrumented body contains a safe ID. `response_written` means the server wrote to its local socket; it is not proof the client received or accepted the response. IDs repeat across fixture restarts; match same run and service, not merely ID. If actual remote log support is missing, local instrumented evidence supports the correlation skill; the remote branch remains pending.

Design your own `correlate` stage based on lesson 35's schema. Require a stable owned regular input, no symbolic link, at most 16 KiB and 30 records, exactly one valid object per physical nonempty line, allowlisted service `lab-demo`, event `response_written`, matching HTTP/category and valid fixture IDs `lab-NNNN` (four digits). Reject invalid/missing fields, duplicate IDs within this run, blank interior lines, ambiguous timestamps and unexpected categories. Distinguish calendar validity from regex syntax. Canonical UTC timestamp shape includes milliseconds and `Z`; normalize with the source offset when analyzing other supplied formats. Validate known values before projection, not simply removing fields named `token`. Compare exactly one matching same-run request and status, category and plausible timestamp interval. A missing ID stays unmatched. Missing/duplicate/mismatched/out-of-window records fail correlation; unavailable clock-offset evidence makes temporal interpretation inconclusive. Do not derive causation from proximity.

Example supplied synthetic event, for reasoning only (not actual execution):

```json
{"ts":"2026-01-01T12:00:00.125Z","service":"lab-demo","request_id":"lab-0002","event":"response_written","http":200,"category":"not_ready"}
```

Suppose the client records HTTP 200, body `status=degraded` and ID `lab-0002` in a request from 12:00:00.100Z to 12:00:00.150Z on a synchronized clock. The matching event supports a readiness-contract failure, not an established underlying dependency outage. In independent testing change exactly one aspect of a copied synthetic record (ID, HTTP, duplicate, timestamp or category); predict and verify rejection. Include a synthetic extra field containing a harmless dummy string to test that it never appears in the projected evidence. Do not use actual credentials, tokens or prompts even for redaction tests. Review the entire small projection before transfer. Free-form text cannot be assumed safe just because a few keys were removed.

### 8.3 Secure evidence collection and transfer

Assemble a small reviewed sanitized evidence package with exact file set, size and digest. Use Lab 05 and Project 02's trusted manifest and separate destination staging. For the remote path, transfer only the projection and approved metadata with verified SSH, verify digest and byte count against independently retained source manifest, and prevent overwrite of an existing result. Raw journals, command histories, TLS/session material and private key files stay outside the evidence tree. A checksum proves byte consistency against a trusted reference, not correctness of claims or safe content. If no remote transport exists, complete local copy/digest comparison and label it local. Require a reviewer to inspect the sanitized payload and its provenance before sharing.

## 9. Milestone D — diagnosis, safe remediation and runbook

### 9.1 Work from observations, not assumed causes

Build your own decision tree with each edge justified by a test result. The following questions are scaffolding, not an answer key for the independent scenarios.

- Was the target admitted and the configured name resolved to the intended address? If not, stop before active communication.
- Does the selected route match the intended namespace and interface? If not, inspect the authorized topology and escalate to its owner; no route changes merely to get a passing result.
- Is the expected socket available and owned by the intended process? Is it bound to the correct address? A listener on the wrong interface can explain a reachability difference only when the test and binding evidence agree.
- Is the connection attempted against the intended endpoint? If refused or timed out, inspect complementary server-side evidence. A refusal may come from a closed socket or active rejection; a timeout may involve routing, filtering, service delay or other causes. Do not declare a firewall problem from curl exit 7 or 28 alone.
- If HTTPS, did certificate trust, validity and hostname verification succeed? Stop if not; use independent certificate and identity evidence.
- Did curl finish successfully and did an actual HTTP response arrive? Classify HTTP only if the transfer and metadata gates justify it. Interpret 401, 403, 429, 404, 500 separately; a 200 alone is insufficient.
- Does the exact body contract pass? If not, inspect content shape privately and compare to the versioned expected contract. A degraded response or malformed JSON requires application evidence, not blind retry.
- Can the event be correlated with same-run logs, timing and service state? If not, report missing visibility, not fabricated cause.

If failure is confirmed, record symptom, layer, hypothesis, evidence supporting/refuting it, next minimal test, authorized owner, stop condition and residual uncertainty. Use `observed`, `supported`, `confirmed-in-fixture`, `unresolved` and `contradicted` consistently; a simulated input cannot confirm real infrastructure state. A synthetic case has a known injected fault, but your classification must still be supported by observations. Do not infer model failure from a readiness category or HTTP error.

### 9.2 Recovery and escalation

Design two controlled remediation demonstrations: restore the owned mock after the known stopped-listener test and return to the correct local TLS name/trust configuration after a negative certificate test. These are explicitly scoped fixture changes. Use a new actual port if restarted and confirm PID, bind and expected identity. For the wrong-host case use the correct admitted identity, not certificate bypass. For the conflict case release only the owned test port-holder via its own foreground termination or let its cap expire; do not kill unknown processes. Independently re-run the original health test in a fresh directory, compare contract results, verify prior evidence retained and report whether the original symptom disappeared. Do not assume a single recovery observation establishes sustained availability.

For actual unknown failures, collect minimal evidence before a proposed change. Escalate DNS to the resolver owner, route or policy to the network owner, host identity to the security/host owner, SSH account issues to the authorized administrator, HTTP authorization to the application identity owner, 429 to the service/quota owner, malformed/degraded/500 responses to the application owner, and inconclusive log access to the service or observability owner. Assign an appropriate owner in your actual runbook; these are role examples, not proof of responsibility. Do not restart by default, disable authentication, change firewall or global trust, or generate repeated expensive requests. A production change would require an approved change plan, rollback and independent checks; this project does not authorize one.

### 9.3 Quantitative reasoning and optional network observations

Curl times are cumulative seconds from request start. For a fresh non-reused connection with no redirect, compute approximate connection phase = `time_connect - time_namelookup`; TLS phase for HTTPS = `time_appconnect - time_connect`; post-handshake-to-first-byte = `time_starttransfer - time_appconnect` (HTTP without TLS uses `time_connect`); response completion interval = `time_total - time_starttransfer`. They are elapsed phases, not isolated network RTT, pure server compute, token latency or throughput. Reject impossible negative intervals after accounting for measurement precision, absent/zero fields for stages not reached, connection reuse or changed proxy/redirect path. Do not subtract a TLS field in plain HTTP as if a TLS handshake occurred.

Worked **simulated** fresh HTTPS timings: lookup 0.010 s, connect 0.030 s, TLS complete 0.080 s, first byte 0.200 s, total 0.250 s. Approximate phase differences: 20 ms connection after lookup, 50 ms TLS, 120 ms post-handshake-to-first-byte, 50 ms response completion. Sum with lookup 10 ms = 250 ms. The 120 ms interval is not pure inference time. Independently calculate actual observed intervals for at least one local HTTP and one HTTPS request, and explain why loopback values cannot represent production. If three total durations are 2, 3, 4 ms, mean is 3 ms and range is 2 ms; this tiny sample does not justify percentile/SLO claims. Measure at most a few matched sequential requests with fixed fixture, method, connection settings and budget. Avoid introducing active capture during timing baseline.

For optional admitted private network performance diagnosis, reuse Lab 08's exact rate and time limits: 5 Mbit/s TCP for 5 s corresponds to a theoretical 3,125,000 application-target bytes; 2 Mbit/s UDP for 5 s corresponds to 1,250,000. These are targets, not measured wire bytes. Loss example 3 missing of 100 transmitted datagrams = 3%; no percentage if actual transmitted count is unknown. A TCP retransmission count is not a loss rate. Capture at most 12 packets, 96 bytes per packet, 10 seconds; classic pcap bound under those conditions = 24 + 12 × (16 + 96) = 1,368 bytes, excluding filesystem overhead. A restricted snaplen can still include payload. Use only authorized traffic and omit raw capture from shared evidence. No live impairment required. If tools or permissions are absent, analyze supplied synthetic observations with explicit provenance and mark live performance/capture pending or optional not undertaken as appropriate.

## 10. Bash automation design and runbook contract

Write the controller and the test harness yourself. Your controller should separate admission, one probe, response interpretation, correlation, projection, publication and cleanup. Use functions with explicit input/output, stable labels, quoted variables and documented exits. Review dependencies before running. Keep curl/wrapper status and HTTP status separate in machine-readable output; never turn `000` into a server code. Record a new attempt ID even for a retry. Make parse/test errors unambiguous. Do not interpolate remote shell strings from untrusted data; use fixed reviewed remote commands and approved profile. Test paths before reading/writing: owned regular files in private workspace, no symlink surprises, strict size caps and no existing accepted output overwritten. Use a single exclusive writer for the private staging and publication exercise; concurrent publication and crash durability are deferred. A final rename alone cannot make the underlying record correct. Keep an independently verified last-good record and separate current failure observation.

Define a reproducible command inventory with versions and relevant flags (including differences between Netcat variants, TLS backends, systemd user units and GNU timeout). Create tests before the final controller and compare their outputs to a separately constructed oracle; avoid using the same code to generate and verify the result. Record explicit checks for actual exit code, expected HTTP value, required semantic gate, published state and unchanged prior digest. Include unsupported dependencies and blocked conditions. Repeat the available cases in a fresh workspace using independently reviewed fixture code and new ports; no hidden reliance on prior run files. The harness must not be allowed to call arbitrary endpoints or mutate the acceptance tests. Do not provide solutions to the independent tasks until after your own implementation attempt.

Your `runbook.md` should contain: symptom and severity scope; supported environment and service contract; dependency/topology map; prerequisites and admission; step-by-step decision tree with exact safe command references; expected versus actual evidence fields; stop/escalation boundaries; redaction and transfer policy; controlled remediation and recovery verification; cleanup, failure and rollback; known limitations and change/version history. Include a one-page first-response checklist, but do not replace the decision tree with a blind sequence of commands. Provide a concise example incident report after executing your own scenario. It should answer what is observed, what was tested, what remains unknown, and which owner can act. The runbook is operational documentation, not an incident report about a real system.

## 11. Independent implementation and test plan

Use this matrix as an acceptance specification. The injected condition is supplied; the exact classifier result, command outputs, distinguishing tests, escalation and proof are to be derived independently. The table states required evidence rather than completed results. Complete all available local cases, the simulated mandatory cases if corresponding live facilities are absent, and the remote cases in an admitted VM before claiming remote mastery. Every case gets its own attempt ID, expected contract, actual observations and evidence classification. Do not manufacture results.

| ID | Controlled scenario | Required test/evidence (not an observed result) | Path |
|---|---|---|---|
| T01 | Healthy original mock | Same-request transfer, exact 200 and semantic gate; independently compare expected fixture object | Local actual |
| T02 | Incorrect/missing DNS result | Instructor lab resolver or supplied simulation; compare NSS/answer to intended address; no external lookup | Live if admitted; otherwise simulated |
| T03 | Missing/unsuitable route | Read-only lookup or supplied simulation; record selected/missing route; no route mutation | Live if admitted; otherwise simulated |
| T04 | Owned listener stopped, former port closed | Verify absence/no reuse and one bounded request; capture actual failure; restart only own fixture then recheck | Local actual |
| T05 | Delayed HTTP response | Reuse one-shot 3 s fixture, 1 s deadline; record transfer result and connect/total times; distinguish application delay | Local actual |
| T06 | Owned port conflict | Lab 02 controlled competing bind; verify original listener unaffected and independent health | Local actual |
| T07 | Wrong service bind address | Compare healthy loopback and authorized private peer path; inspect bind/owner; no wildcard binding | Remote actual or simulated pending |
| T08 | Correct TLS trust/name | Disposable certificate, strict verification and valid HTTPS body | Local actual |
| T09 | Wrong TLS hostname | Same owned listener and test CA, different mapped hostname; no verification bypass | Local actual |
| T10 | Untrusted certificate | Correct mapped hostname and fresh test cert absent from default trust; no global changes | Local actual |
| T11 | SSH authentication failure | Approved single negative identity, host verified; distinguish local key not available from actual server rejection | Remote actual or simulated pending |
| T12 | Proxy mismatch | Presence-only inspection, supplied synthetic case or approved closed loopback proxy; no external proxy | Conceptual required; actual optional |
| T13 | 401 and 403 categories | Original `/unauthorized`, supplement `/forbidden`; prove transfer and status separation, no credential invention | Local actual |
| T14 | 429 rate limit category | `/limited`; no automatic retry; distinguish mock from actual quota enforcement | Local actual |
| T15 | 500 and 404 categories | `/error`, `/missing`; HTTP classification and preserved previous output; at most one reviewed transient GET retry in separate scenario | Local actual |
| T16 | HTTP 200 degraded | `/unready`; verify valid syntax but failed health contract | Local actual |
| T17 | Malformed and multiple JSON | `/broken`, supplement `/multiple`; include empty, scalar, wrong ID and extra-field parser cases | Local actual |
| T18 | Remote health and correlated logs | Server-local/client or tunnel check, scoped service state, exact request correlation and secure evidence transfer; test mismatches | Remote actual; local correlation separately |
| T19 | Recovery and output integrity | Independent healthy retest after stopped service/TLS correction; reject modified evidence, preserve last-good digest on every failure | Local actual and remote as applicable |
| T20 | Performance and UDP awareness | One exact UDP echo; compare matched HTTP times; bounded capture/iperf only when admitted | Local actual UDP/timing; optional performance |

The supplied fixture cases must be tested with actual commands, not simply read from the table. T02/T03/T07/T11/T12 fallback cards below are fictional inputs, not command output; analyze them independently and explain which evidence is still needed. T18 local log processing cannot establish remote execution. T19 requires independent replay, not merely copying the first record.

| Synthetic card | Given facts |
|---|---|
| S01 — name mismatch | Approved private target 192.168.56.20; simulated lab resolver returns 192.168.56.30; no request made |
| S02 — unsuitable route | Approved peer .20; simulated lookup selects a different interface from the admitted lab interface; no packet sent |
| S03 — bind mismatch | Server-local exact contract passed; simulated listener bound only to server's 127.0.0.1; direct private-NIC request fails |
| S04 — SSH | Simulated host fingerprint matches, intended signing key available and offered, server rejects it; API has not been tested |
| S05 — proxy | Simulated inherited proxy points to an unapproved endpoint; no request sent; owned direct loopback baseline was previously valid |
| S06 — clock | Client records 12:00:00.100–.150Z; matching server log appears 12:00:02.125Z; no measured offset or synchronization evidence |

For each card write your own minimal next test, what it would establish, possible explanations, what is not established, owner and safe stop condition. Do not probe any sample address unless it is independently admitted in your actual lab. For actual DNS exercise use only the provided lab resolver; no `dig` of public domains or missing names that could trigger external queries. For live route failure do not delete or replace routes; use instructor-prepared isolated conditions or simulation.

Additional independent variations: (1) send a valid object with empty string ID and explain why it passes the minimum health predicate but cannot satisfy correlation; (2) change metadata after recording a successful transfer and demonstrate fail-closed behavior; (3) produce two JSON values with the last healthy and test the exact-one rule; (4) feed a mismatched ID/status/time to your correlator; (5) remove one required field in the evidence copy; (6) test that an unknown input label is rejected before any socket action; (7) use a different admitted ephemeral port and independently repeat the matrix; (8) give an oral or written defense without AI assistance of why each observation supports only its stated conclusion. Do not run multiple failure injections simultaneously: change one condition, record the baseline and restore/verify it before the next case.

## 12. Deliverables, evidence and reproducibility

Your submission is a private directory with a separately reviewed sanitized export. The following tree specifies learner-produced artifacts, not curriculum filenames. Retain original fixture code and small synthetic evidence; never include private keys, raw journals, TLS dumps, secrets, real prompts, full environment or command history. If a file is unavailable, record the exact pending reason in the evidence index instead of inventing content.

```text
diagnostics-submission/
├── requirements.md
├── topology.md
├── health-contract.md
├── fixtures/                 # reviewed synthetic code only; no TLS keys
├── scripts/                  # learner controller, validator, tests
├── evidence/
│   ├── inventory-and-versions.md
│   ├── test-matrix.tsv
│   ├── request-results.tsv
│   ├── timing-summary.tsv
│   ├── synthetic-events.jsonl
│   ├── correlation-summary.tsv
│   ├── remote-service-observations.md
│   ├── diagnostic-findings.md
│   ├── recovery-and-cleanup.md
│   └── limitations.md
├── decision-tree.md
├── runbook.md
├── reproducibility.md
└── evidence.sha256
```

`test-matrix.tsv` must map T01–T20 and additional cases to requirement IDs, predeclared expected observations, actual statuses, evidence kind, evidence path, conclusion and result. `request-results.tsv` contains attempt-specific data per §7.1, not raw bodies; do not embed tabs/newlines from arbitrary values. Use a strict serialization method and quote/validate fields. `synthetic-events.jsonl` contains only approved fixture events from the separate instrumented run, projected to safe fields; if using the lesson's JSON array output convert deliberately into one validated object per line and confirm count. `correlation-summary.tsv` contains exact matched/unmatched state, run ID, timestamp window, clock assumptions and status agreement. The remote observations file includes both viewpoints and actual or pending unit/journal state. `diagnostic-findings.md` distinguishes observed symptom from inferred or confirmed cause. `limitations.md` lists unavailable tools, blocked permissions, untested variants, simulated data and remaining uncertainties.

In `reproducibility.md` record exact fixture source paths/digests, environment and tool versions, admission and isolation, launch order, actual selected ports privately (share synthetic labels only), expected exit contracts, replay steps and known version limitations. Hash only the approved small stable export after review. Restrict manifest entries to exact reviewed relative names and validate them before verification; reject symlinks, absolute/traversal paths, missing and unexpected files. Independently calculate selected source digests and verify destination file set, size and bytes. A manifest stored next to a maliciously modified artifact is not a trusted reference. Keep the source independently, avoid manifest self-reference, verify again after publication/transfer and intentionally alter a disposable copy to demonstrate rejection. The last-good digest must be unchanged after failed attempts. Cleanup records must reflect actual observations, not promises. A reviewer should be able to reproduce the case without accessing secrets or arbitrary targets.

## 13. Acceptance criteria and mastery decision

These gates are proposed project-specific operational criteria consistent with the roadmap, not an original numeric grading scheme. Every mandatory gate requires actual evidence appropriate to the scope. A local pass plus pending remote branch is a partial outcome, not full remote project approval. Simulations support conceptual reasoning only. Optional advanced measurements are not prerequisites for local health-contract acceptance, but do not claim their practical competence without evidence.

| Gate | Mandatory outcome | Evidence and rejection condition |
|---|---|---|
| G01 | Authorization and safe scope | T01–T20 scope recorded, owned targets, limits; any unauthorized target, unsafe mutation or exposed credentials fails gate |
| G02 | Network/transport diagnosis | T02–T07/T20 evidence and distinction between resolver, route, TCP, UDP, bind, owner; simulations marked |
| G03 | Strict TLS verification | T08–T10 correct trust/name accepted, wrong name and untrusted certificate rejected; any bypass fails |
| G04 | Correct HTTP/JSON gate | T01/T13–T17 actual transfer, exact 200 and one-object predicate; degraded, malformed, multiple and error status rejected |
| G05 | Deadline, retry and proxy discipline | T05/T12/T14/T15 count and time evidence, no unsafe retries; proxy controls preserved |
| G06 | Independent remote access and state | T07/T11/T18 verified live host, account, scoped listener and service status when applicable; missing remote evidence pending |
| G07 | Request correlation | T18 same-run exact IDs/status/window, negative mismatch and duplicate tests; no invented events; remote branch explicitly pending if unavailable |
| G08 | Secure evidence handling | Approved projection, complete reviewed inventory, trusted digest, independent copy/transfer verification, dummy-field removal and corruption rejection |
| G09 | Failure classification and escalation | Each negative case evidence supports its category; root causes not asserted without confirmation; safe next action and owner |
| G10 | Recovery and preservation | T19 healthy independent retest, original valid output protected, failed attempt separate, owned cleanup verified |
| G11 | Reproducible independent implementation | Controller, tests and runbook implement requirements, rejects unknown input, handles local errors, fresh replay and limitations |
| G12 | Independent technical defense | Explain each gate, why simpler tests are insufficient, trade-offs, uncertainties and safe change policy without copying guided solution |

Mark each gate `not-assessed`, `pass`, `fail/remediate`, `pending`, or `blocked` with evidence and next action. Report local, remote, optional and simulated outcomes separately. Any safety breach invalidates practical acceptance regardless of other successes. If actual prerequisites are absent, stop the blocked path, complete safe alternatives, then repeat the live gate in an appropriate admitted environment. Do not lower the gate or convert simulated results to actual evidence. A separate reviewer must inspect the evidence and replay at least one positive and one negative case independently. Keep a remediation ledger and re-evaluate changed sections. No learner pass is declared by this file.

## 14. Cleanup, trade-offs and common mistakes

At the end stop only the owned foreground fixtures and verified tunnel using their own control terminal or documented scoped procedure; confirm the matching listener disappeared and was not replaced by another process. If a cap expired, verify actual state before any retry. Do not use broad kill commands. Keep administrative access intact; do not revoke an unrelated key. Remove disposable TLS private key and certificate from their exclusive owned workspace after listener termination, remove temporary bodies and unsanitized logs after authorized review, keep only approved sanitized evidence and manifest. Removal is not a guarantee of secure erasure on snapshots or SSDs. No global configuration should have changed. If instructor preparation did change something, use its reviewed recovery plan and independently verify baseline access and service state; do not claim restoration from a no-change test. Record what was stopped, retained, removed, restored or remains uncertain. If a remote artifact was copied, verify receiver-side cleanup as well as client-side cleanup. Escalate any suspected leakage rather than attempting to conceal it.

| Engineering trade-off | Decision to defend |
|---|---|
| Cheap readiness check versus functional inference test | Low-cost, exact synthetic health contract now; real inference accuracy deferred |
| Retry versus latency, duplicate requests and cost | Bounded one safe GET retry at most; no blanket retry policy |
| Verbose diagnostics versus confidentiality | Minimal metadata, private raw synthetic evidence, reviewed projection |
| DNS diagnosis versus explicit mapping | NSS/DNS evidence separate from TLS `--resolve`; mapping cannot certify resolver health |
| Client-side versus server-side measurements | Complementary evidence, matched contract, explicit route/proxy/clock differences |
| Mock determinism versus realism | Safe reproducible category tests, no real policy or infrastructure claims |
| Local fallback versus remote competence | Local results useful but remote gates remain pending |
| Strict failure versus diagnostic convenience | Missing status or uncertain ownership fails closed; no best-guess healthy output |

Common mistakes to investigate in your independent defense: interpreting `ip route get` as a reachability test; equating a ping or TCP connect with application health; assuming UDP send implies delivery; treating `000` as an HTTP status; allowing last JSON document to determine health; using only `curl -f` or only jq; calling 401 and 403 real credential-policy tests in a mock; treating 429 as permission for repeated requests; equating SNI with hostname verification; bypassing trust or proxy policy; confusing SSH login and app access; copying an entire journal; correlating repeated IDs across runs; declaring root cause from one log line; restarting before diagnosis; accepting stale last-good evidence as current; claiming a small timing sample establishes SLO. For each, point to the specific evidence that would resolve the uncertainty in this project.

## 15. Environment fallback and downstream handoff

Complete Path A first, then Path B only when admitted. Where a tool is missing, record its version/availability and use the corresponding fallback without changing permissions or contacting external systems. Read-only process and interface observations, exact local mock HTTP/TLS and parser tests, and instrumented local logs can be valuable independently. Simulated DNS, route and proxy cases can assess reasoning; remote SSH, server journal, transfer and tunnel evidence cannot be fabricated. Report a conditional result when evidence is unavailable. This project does not require live impairment, production observability, distributed tracing, load testing, AI model performance optimization, real model invocation, billing or orchestration. Those disciplines are downstream.

Use [Projects README](README.md) for project sequence and [project acceptance criteria](project-acceptance-criteria.md) for the integrated project review as those files become available. Continue to the [module README](../README.md) and [mastery assessment](../mastery-assessment.md) only after reviewing all three projects and outstanding practical gates. Retain unresolved learning gaps for module 05 performance monitoring and the integrated Linux capstone. Do not treat file generation or a completed guided demonstration as learner mastery.
