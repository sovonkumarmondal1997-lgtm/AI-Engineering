# 34 — API Endpoint Health Checks with curl and jq

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC08-API-and-Remote-Service-Health-Diagnostics/`  
**Original lesson:** 34 | **Scheduled file:** 36/57  
**Learning level:** beginner to advanced foundational diagnostics  
**Suggested study time:** 2–3 hours, excluding preparation and remediation.

## 1. Purpose and learning outcomes

Imagine you have deployed an AI inference service to a Linux workstation. Your application cannot obtain a usable answer. A colleague reports that the machine responds to ping; another says that the port is open; a third shows an HTTP 200 response. None of these observations independently establishes that the service is ready to process an inference request. A health check must ask a precisely defined question and verify the answer, not just establish that something responded.

This lesson integrates Linux networking, curl, JSON processing with jq, safe credential handling, bounded execution and evidence-based troubleshooting. You will create a deterministic local mock API, inspect its responses, and build a small Bash health checker that fails safely. No paid API, actual model, GPU, cloud account or production credentials are required. The code is a learning aid, not a production monitoring agent.

After completing this lesson, you should be able to:

- Distinguish connectivity, liveness, readiness, availability and functional correctness; identify the vantage point and expected contract of a health check.
- Select DNS/NSS, route, socket, TCP, TLS and HTTP diagnostics in an appropriate order and interpret their limits.
- Separate command exit status, HTTP status, response metadata, JSON parse validity, response structure, field types and semantic correctness.
- Capture a small response in a fresh private file and validate exactly one JSON object with jq.
- Design bounded timeouts, understand retry and rate-limit behavior, and avoid logging sensitive credentials or response bodies.
- Implement a reliable, scoped Bash check with meaningful exit codes and negative tests, without equating successful execution with production readiness.
- Collect reproducible, redacted evidence for the remote service diagnostics lesson and later runbook project.

Scope: endpoint checks and foundational troubleshooting. Detailed server-side log collection belongs to lesson 35. Deployment orchestration, distributed tracing, monitoring platforms, service meshes, production SLO engineering and actual model-serving/evaluation are downstream topics. Do not deploy a monitoring loop or modify infrastructure to complete this lesson.

## 2. Prerequisites and learning method

| Reuse | Admission check |
|---|---|
| Stage overview and module 01 shell fundamentals | Explain quoting, stdout/stderr, command substitution, conditional commands, exit status and private workspaces. |
| Module 02 system administration | Inspect process/service status; explain permissions and safe ownership. |
| Module 03 text and data processing | Parse JSON with jq, distinguish one document from JSONL, explain pipeline failure and safe staging. |
| SC01 lessons 01–07 and 29 | Distinguish an address, name lookup, route decision and actual packet delivery. |
| SC02 lessons 08–10 | Identify TCP listener, bind address, port and process; interpret a bounded connection attempt. |
| SC03 lessons 11–16 | Explain HTTP methods/status, curl options, TLS identity, proxy scope and retry risks. |
| SC06 lessons 28, 36, 37 | Explain why firewall changes need separate authorization and recovery; do not weaken controls. |
| SC07 lessons 30–33 | Interpret timing, observation scope and network namespace boundaries. |

Revisit [11 — curl HTTP methods](../SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/11-curl-http-methods-headers-and-response-codes.md), [13 — curl timeouts and credentials](../SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/13-curl-timeouts-retries-timing-and-safe-credential-handling.md), [15 — TLS](../SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/15-http-https-tls-certificates-and-openssl-s-client.md) or [33 — namespace awareness](../SC07-Network-Capture-Performance-and-Container-Networking/33-network-namespaces-and-container-networking-awareness.md) if your prediction is uncertain. Reuse upstream knowledge instead of relearning every command. Passing a reading exercise does not demonstrate a practical prerequisite.

Study rhythm: define contract → predict outcome → observe one layer at a time → inspect a guided example → build the checker → test negative cases → independently verify → clean up → document. Record missing capabilities rather than trying to bypass restrictions.

## 3. Health is a contract, not a port number

An API (application programming interface) exposes operations with agreed request and response behavior. An endpoint is a particular addressable operation, such as a GET to `/health` on an HTTP service. A URL alone is not its complete contract: the method, identity, accepted response status, representation, semantics, deadline and observation context also matter.

| Concept | Question answered | What it cannot prove alone |
|---|---|---|
| Network reachability | Can traffic reach a particular network endpoint along a permitted path? | Correct application protocol or data. |
| Transport connectivity | Can a TCP connection be established to this address and port? | HTTP/TLS success, identity or readiness. |
| Liveness | Is the component alive and able to make its defined minimal progress? | It is ready for work or all dependencies work. |
| Readiness | Can this component currently accept the intended work according to its contract? | Every request is correct or future requests succeed. |
| Startup | Has initialization completed sufficiently for the configured startup condition? | The system will remain healthy. |
| Availability | Over a defined interval, what fraction of eligible requests or observations met an agreed success criterion? | A universal guarantee for all clients and workloads. |
| Functional correctness | Does a representative operation return the independently expected result? | All possible inputs, security, capacity or quality are correct. |

Endpoint names are conventions, not magic. `/live`, `/ready`, `/health` and `/healthz` can mean different things in different systems. A shallow check may merely return a constant; a deeper check might test dependency access or model initialization. A readiness check can fail while liveness passes: for example, the service is responsive but the model has not finished loading. Restarting it blindly may delay recovery. In a later orchestrated deployment, different checks may trigger different actions; no automatic restart or traffic routing is implemented here.

A good readiness contract is inexpensive, bounded and meaningful for the service. Too shallow a check misses dependency failures; too deep a check adds cost, load and coupling. Avoid making every probe invoke paid inference, expensive queries or state-changing operations. Design separate controlled functional checks if they are needed. Authentication and authorization still apply to health endpoints; do not expose internal dependency details publicly.

### 3.1 The learning contract

For the local mock API in this lesson only, the expected healthy response is:

- Method: GET, on the verified loopback address and actual fixture port.
- Path: `/health`.
- curl exits successfully; no incomplete transfer or local write failure.
- HTTP status is exactly `200` (not merely any 2xx or a successful curl exit).
- Body is at most 4,096 bytes, parsed as exactly one JSON value, which is an object.
- `.status` is the string `ok`; `.request_id` is a string. This roadmap contract accepts an empty string; a real contract may require a nonempty or well-formed ID. Do not silently change the contract.
- The guided fixture sends `Content-Type: application/json`. Inspect this metadata; the core checker assesses the roadmap's status/body predicate, not a full header-policy validator. An actual API contract may additionally require a particular media type or schema version.
- Connection phase deadline 2 seconds; overall curl request deadline 4 seconds; no redirects or retries. The script also bounds jq execution.

Expected successful body (illustrative):

```json
{"status":"ok","request_id":"lab-01"}
```

An endpoint returning this exact body is not thereby a validated model server. It only passes the agreed probe at that moment, from that client. The fixture deliberately contains no real inference, authentication, quota enforcement or dependency checks.

## 4. Follow the request through the layers

```text
client process (curl, in one network namespace)
  | URL -> application name lookup (if hostname used)
  | route selection -> outgoing interface / next hop
  | firewall, routing, proxy and other path controls
  | TCP handshake (HTTP/1.1 or HTTP/2 over TCP in this lesson)
  | TLS handshake and peer-name verification (HTTPS only)
  | HTTP request: method + target + headers
  v
server listener -> HTTP handler -> application / dependencies
  |
  | response status + headers + body
  v
curl: transfer outcome + metadata -> private staged body
  |
  v
jq: parse -> exactly one value -> object -> types -> semantics
  |
  v
check verdict + bounded, redacted evidence
```

A real client may reuse connections, use an HTTP proxy, select IPv6, negotiate a different protocol (HTTP/3 uses QUIC over UDP), or encounter a gateway that responds instead of the backend. The picture is a simplified direct TCP-based request; it is not a universal protocol stack. Establish which client, namespace, address family, port and proxy path are actually under test. A response from a load balancer does not prove that every backend instance works.

### 4.1 Layered investigation without changing the network

The following are diagnostic categories, not commands to run blindly against a public service. For the practical activity use only the admitted local fixture (section 9). The literal `127.0.0.1` requires no hostname DNS lookup.

| Layer | Appropriate evidence | Common interpretation error |
|---|---|---|
| Name resolution | `getent ahosts localhost` for an authorized local name; compare direct DNS results only for a supplied lab resolver/name | Assuming DNS and application lookup are always identical. |
| Interface and route | `ip -br addr show dev lo`, `ip route get 127.0.0.1` | A route is a local decision, not proof of packet delivery. |
| Local socket | `ss -ltn` with known port filter, namespace and permitted process evidence | A listener on loopback is not necessarily externally accessible. |
| TCP | One bounded `nc -z -w 2` to the known lab port on compatible netcat, or the curl connection itself | Refused means no listener *or* explicit rejection; timeout has multiple causes. |
| TLS | Normal verified HTTPS request, or bounded `openssl s_client` with proper trust and expected hostname | Handshake completion or SNI alone is not identity verification. |
| HTTP | Status, selected response headers, body and curl exit status | HTTP status is not the curl exit code. |
| JSON and semantics | jq parse, object and exact predicate | Valid JSON or HTTP 200 means healthy. |

Do not run every diagnostic for every successful request. Start with the cheapest relevant observation; if the health check fails, select the next test based on the symptom. More probes create traffic, logs and potentially cost. An ICMP reply does not establish TCP service health; a missing ICMP reply does not establish unavailability. A process in another namespace may use a different loopback address and route table. Review [namespace awareness](../SC07-Network-Capture-Performance-and-Container-Networking/33-network-namespaces-and-container-networking-awareness.md) before assuming that a service bound to localhost is accessible from the observing client.

## 5. HTTP responses, authentication and interpretation

HTTP response status describes the protocol-level outcome of a request as reported by the responding server or intermediary. It is not an independent guarantee about the server's internal state. Different APIs define different success contracts. For example, `204` may be valid for an empty success response but fails this lesson's JSON contract; `202` means accepted for processing, not necessarily complete. A `200` with an error object or degraded status can be a perfectly valid HTTP exchange that fails the readiness contract.

| Status | Meaning in diagnosis | Safe next action |
|---|---|---|
| 200 | Request succeeded at HTTP level | Check representation and semantic contract. |
| 204 | Successful response without content | Accept only if the endpoint contract permits it. |
| 301/302/307/308 | Redirect to another location | Inspect approved target privately; do not follow automatically in this lab. |
| 400 | Request was rejected as invalid | Check method, path, parameters and serialization. |
| 401 | Valid authentication credentials are missing or not accepted | Verify approved credential mechanism and expiry without printing secrets; inspect challenge where relevant. |
| 403 | Request understood but refused | Check permitted scopes, policy or application restrictions; do not bypass. |
| 404 | Resource not found or existence not disclosed | Confirm expected path, API version, routing or access policy. |
| 429 | Rate limit reported | Stop; review quota and Retry-After if supplied; do not immediately retry. |
| 500 | Unexpected server-side failure reported | Record request identifier and escalate to service owner. |
| 502/503/504 | Gateway/backend failure, service unavailable or gateway timeout | Correlate proxy/backend evidence; do not assume a unique root cause. |

Authentication establishes identity or valid credentials according to a mechanism; authorization determines permitted actions. A 401 versus 403 distinction is helpful, but implementation details may obscure the real reason. This mock's 401 has no real credential check or challenge; it is a synthetic status illustration, not a complete implementation of HTTP authentication. A mock 429 does not implement or measure rate limiting.

Response headers can include `Content-Type` (media type and sometimes parameters), `Content-Length` (when present, message-content length under applicable HTTP framing rules), `Retry-After` (delay in seconds or HTTP date), `Location`, `WWW-Authenticate`, or a service-specific request ID. Header names are case insensitive. Content-Type is a declaration, not validation; an HTML error page can claim JSON. A JSON API might also use `application/problem+json` or another documented media type. Do not assume the media-type prefix alone is sufficient for a real contract. Content-Length is not always present; it is not a universal response-size guard. Do not print cookies, authorization headers, signed URLs or full error pages in shared diagnostics. Inspect only allowlisted metadata when the source is real.

## 6. curl: transfer result versus HTTP status

Recall from lesson 11 that curl transfers data. Its default success criterion does not reject every HTTP error response. HTTP 404 may arrive as a successfully completed HTTP transfer and curl may exit 0. `--fail` typically maps HTTP 400 and above to exit 22 and suppresses the error body; `--fail-with-body` retains it while reporting an HTTP error (available on supporting versions). Neither enforces exactly 200; a 3xx without following redirects can still be a successful transfer. Some authentication exchanges have special failure behavior, so explicit status verification is the reliable contract mechanism here.

| curl option | Purpose in this lesson |
|---|---|
| `-q` first | Suppress automatic curl config-file reading. It does not remove every environment influence. |
| `--noproxy '*'` | Direct connection ONLY to the explicitly authorized loopback fixture; never a corporate-policy bypass. |
| `--proto '=http'` | Restrict protocols to HTTP for this plain-HTTP local mock. HTTPS has a separate verified workflow. |
| `-sS` | Hide progress meter but retain error diagnostics. |
| `--connect-timeout 2` | Bound connection-establishment phase, including relevant DNS/transport/TLS work. |
| `--max-time 4` | Bound this transfer (without retries). |
| `--max-filesize 4096` | Limit response size on supporting curl versions. Versions before 8.4.0 cannot enforce this during transfers with unknown size. Use trusted tiny fixtures only and a separate post-download check before slurp. |
| `-H 'Accept: application/json'` | Request a JSON representation. The server may ignore it. |
| `-D path` | Save headers to a private file rather than mix them with the body. |
| `-o path` | Save response body, not diagnostics. Destination must be a new controlled file. |
| `-w '...'` | Print selected transfer metadata independently of the body. |

The checker intentionally omits `-f` to keep transfer failure and HTTP failure as separate decisions. It never uses `-L`, `-k`, unbounded retries, shell evaluation or real secrets. The URL is constructed from a verified numeric port and fixed allowlisted path, not arbitrary user-supplied URL text. In real scripts, untrusted URL input can cause unexpected outbound requests or access to internal resources; endpoint allowlisting and authorization are necessary.

### 6.1 Common exit codes and evidence limitations

| curl exit code | Common meaning |
|---:|---|
| 0 | Transfer completed according to curl; inspect HTTP and application data next. |
| 5 / 6 | Proxy / target name resolution failure, respectively. |
| 7 | Connection failed; inspect address, route, socket and filtering. |
| 18 | Partial file transfer detected. Do not parse partial body as success. |
| 22 | HTTP error when a fail option is active. |
| 23 | Write error; investigate local staging and disk permissions/capacity. |
| 28 | Operation deadline reached; inspect the phase and other evidence. |
| 35 | TLS connection error (not necessarily certificate verification). |
| 60 | Peer certificate verification failure. |
| 63 | Maximum file size exceeded. |

Use the installed manual for exact version-specific behavior. Error text and status may vary. `000` in `%{http_code}` is a curl indicator that no final HTTP response code was obtained in the common case, not an HTTP status sent by the server. A nonzero transfer exit with a previously received 200 is possible, e.g. an incomplete body. Transfer failure has precedence over body validation. An HTTP response code alone cannot determine the cause of a connection or TLS failure.

## 7. jq: parse, structure, type and semantic validation

JSON is a representation format. A response can be well-formed JSON but have an incorrect type, missing required fields, wrong values or extra documents. An API normally returns one JSON value per response, not a stream of unrelated values. Reuse module 03 jq concepts.

| Body (illustrative) | Valid JSON value? | Expected health result |
|---|---|---|
| `{"status":"ok","request_id":"lab-01"}` | Yes, object | Accept with status 200 and transfer success |
| `{"status":"degraded","request_id":"lab-02"}` | Yes | Reject — status value |
| `{"status":"ok","request_id":7}` | Yes | Reject — request ID type |
| `{"status":"ok"}` | Yes | Reject — request ID missing |
| `null` | Yes | Reject — not object |
| `[]` | Yes | Reject — not object |
| `not JSON` | No | Reject — parse failure |
| Empty or whitespace-only | No document | Reject — no value |
| Two consecutive valid objects | Two JSON values | Reject — not exactly one value |

A plain `jq . body.json` is useful for viewing synthetic data, not deciding health. jq typically exits successfully for a valid `false` result without `-e`. With `-e`, the last output value controls success (false/null fail, no result is distinct). If you filter multiple input values without slurping, an early false followed by a true can produce success. Use `-s` to collect the tiny bounded input into an array and evaluate exactly once. This is safe only after bounding input size; slurp loads the entire input into memory.

Study the predicate used throughout this lesson:

```jq
length == 1 and
(.[0] | if type == "object" then
    .status == "ok" and (.request_id | type == "string")
 else false end)
```

With `jq -es`, the input is an array containing all parsed values. `length == 1` enforces one document; `.[0]` selects it; the `if` guard avoids applying object-field operations to unrelated types. `.status == "ok"` is a string equality check, not a substring search. `.request_id | type` returns the field's type (a missing field yields null in this object context). jq uses the final boolean to set its exit status. The filter permits additional fields and empty string request IDs by design; it is not a full JSON Schema validator and does not enforce unique object member names. A real schema might require exact keys, nonempty identifiers, model/version or freshness constraints. Do not promote an arbitrary body to valid evidence merely because it contains the word `ok`.

### 7.1 Guided parser exercise (no network)

Create a fresh private directory before the exercises. Run this in a dedicated Bash shell in a writable, non-shared Linux home; do not use existing filenames. If any preparation command fails, stop and investigate. `mktemp` creates a unique directory. No privilege is needed.

```bash
umask 077
LAB_DIR=$(mktemp -d "$HOME/linux-api34.XXXXXXXX") && cd "$LAB_DIR" && export LAB_DIR
```

If this line returns nonzero, do not continue. Confirm your working directory with `pwd`, and ownership with `stat -c '%U %a %n' "$LAB_DIR"`. Keep it private. Verify available tools and versions:

```bash
for tool in curl jq python3 timeout ip ss getent wc; do
    command -v "$tool" || printf 'Unavailable: %s\n' "$tool" >&2
done
curl --version
jq --version
python3 --version
timeout --version
```

If curl/jq/Python or GNU timeout are unavailable, use the supplied synthetic evidence and the conceptual exercises; mark live steps pending. Install only via your approved distribution package manager in an admitted lab, not by executing downloaded scripts. See the tool-specific installed manuals. Run examples once in the fresh workspace or create another workspace rather than overwriting evidence.

```bash
printf '%s\n' '{"status":"ok","request_id":"lab-01"}' > good.json
printf '%s\n' '{"status":"degraded","request_id":"lab-02"}' > degraded.json
printf '%s\n' '{"status":"ok","request_id":7}' > wrong-type.json
printf '%s\n' 'not JSON' > broken.json
: > empty.json
printf '%s\n' '{"status":"degraded","request_id":"x"}' \
    '{"status":"ok","request_id":"y"}' > multiple.json
```

Predict each outcome before testing. For comparison, these two jq invocations show why multiple values matter:

```bash
jq -e '.status == "ok"' multiple.json
printf 'last-result-only rc=%s\n' "$?"
jq -es 'length == 1 and (.[0] | if type == "object" then
  .status == "ok" and (.request_id | type == "string") else false end)' multiple.json
printf 'single-document rc=%s\n' "$?"
```

Expected: the first prints false then true and exits 0 on compatible jq; the second prints false and exits 1. This demonstrates a real bug pattern, not a technique for hiding failure. Now evaluate each file individually, capture the status immediately and compare with the predicted contract. Errors should not be interpreted as healthy, even if an earlier value was true.

```bash
for f in good.json degraded.json wrong-type.json broken.json empty.json multiple.json; do
    if jq -es 'length == 1 and (.[0] | if type == "object" then
      .status == "ok" and (.request_id | type == "string") else false end)' "$f" >/dev/null; then
        printf '%s accepted\n' "$f"
    else
        rc=$?
        printf '%s rejected (jq=%s)\n' "$f" "$rc"
    fi
done
```

All inputs are tiny local synthetic files, so slurp is appropriate here. Only good.json should pass. For malformed input, jq may produce a parse error and nonzero status; distinguish that from false predicate output. Do not depend on a single error number across every jq version. This diagnostic loop prints each result; its final shell status is not an aggregate test-suite verdict. The checker later explicitly returns a meaningful exit code.

## 8. Deadlines, retries, timing and privacy

### 8.1 Timeouts and retries

A health probe must finish in a bounded time so that an unhealthy service does not indefinitely occupy a worker. Distinguish connection deadline from overall request deadline. With retries, curl's transfer time limit can apply per attempt, and retry-window settings need not bound the final attempt. For an approved retry experiment in a different local scenario, use an external deadline such as GNU timeout, one permitted retry, a maximum attempt count and no concurrency. Do not combine this lesson's seven-case matrix with repeated retries. In the core checker retries are disabled.

A timeout is an observation, not a diagnosis. DNS, TCP, TLS, application processing, queuing or local resources can consume time. A transient error might justify a later bounded retry if the operation is safe and the service owner permits it. Persistent authentication errors, invalid requests, malformed data and certificate mismatch usually require investigation rather than repetition. GET is intended to be safe according to HTTP semantics, but may still incur billing, logs, compute and rate limits; actual APIs must be verified. Repeating a POST or other state-changing operation after a timeout can duplicate work or charges. Do not retry non-idempotent operations blindly. Review rate-limit guidance; `Retry-After` may be absent or specify a delay/date. Respect policy and overall time budget rather than sleeping indefinitely or ignoring the server. Do not trigger a paid model endpoint for health monitoring.

### 8.2 Interpreting cumulative curl timings

For a single direct fresh request, use the timing fields to locate a phase worth investigating. All examples in this table are theoretical, not measured. In redirects, reused connections, proxies or different protocols, these differences can have different meanings.

| Field | Example (seconds) | Interpretation |
|---|---:|---|
| `time_namelookup` | 0.010 | Time until name lookup completed. |
| `time_connect` | 0.040 | Time until connection to peer/proxy completed. |
| `time_appconnect` | 0.090 | Time until TLS handshake completed in this HTTPS example. Plain HTTP may report zero. |
| `time_starttransfer` | 0.300 | Time until first response byte; includes earlier phases and server/path delay. |
| `time_total` | 0.320 | Total elapsed transfer time. |

Worked reasoning: TCP phase approximation = (0.040−0.010) × 1,000 = 30 ms. TLS phase approximation = (0.090−0.040) × 1,000 = 50 ms. Time after TLS until first byte = (0.300−0.090) × 1,000 = 210 ms. This is **not** pure model-processing latency; request transmission, waiting, intermediate processing and return delay may contribute. Time after first byte = (0.320−0.300) × 1,000 = 20 ms. Total 320 ms. A numerical-IP URL may have negligible lookup time; that does not measure external DNS performance. Use [31 — network performance reasoning](../SC07-Network-Capture-Performance-and-Container-Networking/31-tcp-retransmissions-latency-throughput-and-packet-loss.md) for RTT and throughput distinctions.

A sample success rate: of 20 scheduled eligible checks, 18 met the specified success contract and two failed. `18 / 20 × 100 = 90%` for that sample, not a guarantee of service availability. If two checks were not run because the client was unavailable, distinguish missing observations from failures and define the denominator before reporting. This arithmetic is theoretical, not a reason to generate twenty requests in this lab. Latency thresholds and availability targets belong to service-specific requirements; no universal 4-second production SLA is implied.

### 8.3 Credentials and evidence boundaries

Use no real tokens in this lab. A real bearer token is typically sent in an Authorization header through an approved secret-injection mechanism and verified HTTPS. Do not put it in URLs, source code, command-line arguments, shell history, environment dumps, verbose traces, screenshots, logs or portfolio files. Environment variables are not automatically safe; same-user processes, crash dumps and accidental logging may expose them. Use the organization-approved secret store or restricted ephemeral config, minimal scopes, short lifetimes and appropriate rotation. Do not embed secrets in a health-check example. Do not disable TLS verification or bypass an approved proxy to debug a failure. Real request IDs can identify customer sessions; share only authorized, redacted references. Raw response headers and bodies may contain secrets, prompts, model outputs or proprietary data. Log fixed category labels, numeric codes, time, permitted endpoint labels and sanitized correlation data, not entire payloads. Do not assume a successful command exit authorizes further access.

## 9. Lab admission and controlled local service

The roadmap uses a local synthetic fixture with an ephemeral port. Run only on an authorized, otherwise isolated Linux guest or lab environment. Both terminals must share the same network namespace and private workspace. An ordinary account is sufficient; no sudo, firewall change, route modification or external service is needed. Do not use a shared/public host where other local processes could interfere. A WSL or container localhost may have additional host forwarding or isolation behavior; if you cannot establish who can reach it, use a disposable VM instead. Do not bind a wildcard address or change WSL/host firewall settings. Obtain permission before any non-loopback test. No public networking or paid API required. Use one request at a time; a maximum of 10 HTTP requests per scenario, counting failures. Restart the fixture for a new distinct scenario only after stopping and recording the previous one. Limit fixture lifetime to 180 seconds with GNU timeout, plus a two-second termination grace. The core response cap is 4 KiB. Synthetic fixture bodies are tiny, trusted, and contain no actual credentials. Do not point these commands at an arbitrary URL or accept unknown content.

Topology:

```text
isolated Linux guest / same namespace
  Terminal A: Python mock API (127.0.0.1 : ephemeral port)
                   ^     |
           GET     |     | HTTP status + tiny body
                   |     v
  Terminal B: curl -> private staged response -> jq -> verdict
  No external endpoint, proxy, real API token or model invocation
```

### 9.1 Prepare the shared mock

Reuse the roadmap's section 4.3 fixture below, supplied in full for convenience. It is a small standard-library Python harness, not a Python programming lesson. Copy the code to a **new** `mock_api.py` in the private `$LAB_DIR`. Do not install dependencies or expose it to other hosts. The optional TLS mode requires the local certificate preparation in section 14. The server is not production-ready; it has no real authentication or rate limiter and is intended only for one trusted learner. Its GET/HEAD endpoint behavior is sufficient for the health checker. Do not send POST requests for this lesson.

```python
import http.server
import json
import ssl
import sys
from urllib.parse import urlsplit, parse_qs

class Mock(http.server.BaseHTTPRequestHandler):
    def log_message(self, *args):
        pass

    def respond(self, send_body=True):
        url = urlsplit(self.path)
        status = 200
        data = {"status": "ok", "request_id": "lab-01"}
        if url.path == "/unready":
            data = {"status": "degraded", "request_id": "lab-02"}
        elif url.path == "/limited":
            status, data = 429, {"error": "rate_limited"}
        elif url.path == "/unauthorized":
            status, data = 401, {"error": "unauthorized"}
        elif url.path == "/error":
            status, data = 500, {"error": "synthetic_failure"}
        elif url.path == "/echo":
            data = {"q": parse_qs(url.query).get("q", [""])[0]}
        elif url.path not in ("/health", "/artifact", "/broken"):
            status, data = 404, {"error": "missing"}
        if url.path == "/artifact":
            body, kind = b"id,value\n1,5\n", "application/octet-stream"
        elif url.path == "/broken":
            body, kind = b"not JSON", "application/json"
        else:
            body, kind = json.dumps(data).encode(), "application/json"
        self.send_response(status)
        self.send_header("Content-Type", kind)
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        if send_body:
            self.wfile.write(body)

    def do_GET(self):
        self.respond()

    def do_HEAD(self):
        self.respond(False)

    def do_POST(self):
        try:
            n = int(self.headers.get("Content-Length", "0"))
        except ValueError:
            self.send_error(400)
            return
        if self.path != "/echo" or not 0 <= n <= 4096:
            self.send_error(400)
            return
        try:
            self.connection.settimeout(3)
            value = json.loads(self.rfile.read(n))
        except (ValueError, OSError):
            self.send_error(400)
            return
        body = json.dumps(value).encode()
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

with http.server.HTTPServer(("127.0.0.1", 0), Mock) as server:
    if sys.argv[1:] == ["--tls"]:
        context = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
        context.load_cert_chain("cert.pem", "key.pem")
        server.socket = context.wrap_socket(server.socket, server_side=True)
    elif sys.argv[1:]:
        raise SystemExit("Usage: mock_api.py [--tls]")
    server.socket.settimeout(3)
    print(server.server_port, flush=True)
    try:
        server.serve_forever()
    except KeyboardInterrupt:
        pass
```

In terminal A, enter the actual private directory. Start the fixture in the foreground:

```bash
cd "$LAB_DIR" && timeout -k 2s 180s python3 mock_api.py
```

The fixture prints its port only after construction of the listening server. Terminal B must have the same actual workspace path (if it is a separate terminal, set `LAB_DIR` from the verified path in terminal A, then `cd "$LAB_DIR"`). Confirm the printed number belongs to the fixture, and that the listener is bound to `127.0.0.1`, not `0.0.0.0` or an externally attached address. Use Bash `read` to enter the actual port rather than guessing.

```bash
read -r -p 'Actual fixture port: ' PORT
if [[ $PORT =~ ^[1-9][0-9]{0,4}$ ]] && (( PORT >= 1024 && PORT <= 65535 )); then
    BASE="http://127.0.0.1:$PORT"
    export PORT BASE
    ss -ltn "sport = :$PORT"
else
    printf 'Invalid lab port; stop.\n' >&2
    unset PORT BASE
fi
```

Stop if the port is invalid, not your verified fixture port, or the actual socket does not match. `ss` can return zero with no matching rows; inspect the row. These are read-only diagnostic commands (the next HTTP requests are active network tests):

```bash
getent ahosts localhost
ip -br addr show dev lo
ip route get 127.0.0.1
ss -ltn "sport = :$PORT"
```

Observe name/address output separately from the actual URL; DNS is not needed for the literal-IP fixture. A route lookup doesn't send a probe. An optional `nc` test to the known port may replace a basic curl connectivity test if compatible; do not scan or probe other ports. It still cannot validate HTTP. Avoid gratuitous probes if the curl request itself provides sufficient evidence.

## 10. Guided exercise A — inspect one response end to end

Use the verified actual `$BASE`, with terminal A active. Confirm your working directory is the fresh private directory and that `response.body` and `response.headers` do not exist. Stop if not; use a new directory. This bounded GET writes two files and performs one HTTP request. `-q` must appear first. The only proxy override is for this known loopback mock.

```bash
if [[ $BASE == "http://127.0.0.1:$PORT" && $PORT =~ ^[1-9][0-9]{0,4}$ ]] &&
   (( PORT >= 1024 && PORT <= 65535 )) &&
   [[ ! -e response.body && ! -L response.body && ! -e response.headers && ! -L response.headers ]]; then
    meta=$(curl -q --noproxy '*' --proto '=http' -sS \
        --connect-timeout 2 --max-time 4 --max-filesize 4096 \
        -H 'Accept: application/json' -D response.headers -o response.body \
        -w 'http=%{http_code} connect=%{time_connect} first=%{time_starttransfer} total=%{time_total}\n' \
        "$BASE/health")
    rc=$?
    printf 'curl=%s %s\n' "$rc" "$meta"
else
    printf 'Preflight failed; no request.\n' >&2
fi
```

Expected: curl 0, HTTP 200; timing values depend on environment. If rc is nonzero, stop processing the body and diagnose. Only on successful transfer inspect the synthetic header and body:

```bash
grep -Ei '^(HTTP/|Content-Type:|Content-Length:)' response.headers
wc -c < response.body
```

Observe the declared media type, size if supplied, and actual stored body byte count. Reject a body exceeding 4,096 bytes before jq; the mock is known tiny, but an older curl does not cap unknown-length responses during download. Header/body inspection is local and observational. Never substitute unredacted real headers here.

```bash
if [[ -f response.body ]] && (( $(wc -c < response.body) <= 4096 )); then
    jq -es 'length == 1 and (.[0] | if type == "object" then
      .status == "ok" and (.request_id | type == "string") else false end)' response.body
    printf 'jq exit=%s\n' "$?"
fi
```

This predicate validates the staged body only. To declare the response healthy, additionally require the recorded curl status 0 and exact HTTP 200. Do not reuse an earlier successful file after a failed request. An interactive demonstration that prints statuses is not the same as a script that exits with the correct verdict.

Compare the body to the mock contract independently: `jq -r '.request_id' response.body` should yield `lab-01` for the known fixture, and `jq -r '.status' response.body` should yield `ok`. These checks are intended for synthetic data; real fields may be sensitive. Compare expected versus observed rather than trusting the same predicate as the only oracle.

## 11. Guided exercise B — implement the bounded checker

This script is the lesson's central artifact. It accepts only the actual verified local port and a fixed path from the roadmap mock. It does not accept arbitrary URLs, follow redirects or request real credentials. It uses a fresh temporary directory for each run, restricts file permissions, separates status and body, bounds the body before slurp, and removes owned files on exit. Run only as an ordinary learner in the admitted lab. A user must still independently confirm that the port belongs to the fixture; input validation alone does not prove ownership.

Save as a new `health_check.sh` in the lab directory. It needs Bash, curl, jq, GNU timeout, mktemp, wc, rm and rmdir. `-q` suppresses default curlrc; `--noproxy '*'` is authorized only for this local fixture. No special privileges required. Run with `bash health_check.sh "$PORT" /health`, not `sudo`.

```bash
#!/usr/bin/env bash
# Learning checker: authorized roadmap HTTP fixture only.
# Exit contract: 0=healthy; 10=transfer; 11=HTTP; 12=body contract;
# 13=local setup or processing failure; 64=invalid input.
umask 077
if (( $# != 2 )); then
    printf 'Usage: bash health_check.sh PORT PATH\n' >&2
    exit 64
fi
port=$1
path=$2
if ! [[ $port =~ ^[1-9][0-9]{0,4}$ ]] || (( port < 1024 || port > 65535 )); then
    printf 'invalid_port\n' >&2
    exit 64
fi
case $path in
    /health|/unready|/broken|/unauthorized|/limited|/error|/missing|/artifact) ;;
    *) printf 'invalid_path\n' >&2; exit 64 ;;
esac
for tool in curl jq timeout mktemp wc rm rmdir; do
    if ! command -v "$tool" >/dev/null 2>&1; then
        printf 'missing_tool=%s\n' "$tool" >&2
        exit 13
    fi
done
work=$(mktemp -d) || { printf 'staging_failed\n' >&2; exit 13; }
cleanup() {
    # Only paths created in the newly allocated private directory.
    rm -f -- "$work/body" "$work/curl.err" "$work/jq.err" || return 1
    rmdir -- "$work"
}
on_exit() {
    local original=$?
    if ! cleanup; then
        printf 'cleanup_failed; review private temporary directory\n' >&2
        if (( original == 0 )); then original=13; fi
    fi
    exit "$original"
}
trap on_exit EXIT
trap 'exit 130' INT
trap 'exit 143' TERM

url="http://127.0.0.1:$port$path"
if meta=$(curl -q --noproxy '*' --proto '=http' -sS \
    --connect-timeout 2 --max-time 4 --max-filesize 4096 \
    -H 'Accept: application/json' -o "$work/body" \
    -w '%{http_code} %{time_namelookup} %{time_connect} %{time_starttransfer} %{time_total}' \
    "$url" 2>"$work/curl.err"); then
    curl_rc=0
else
    curl_rc=$?
fi
if (( curl_rc != 0 )); then
    printf 'result=failed stage=transfer curl=%d\n' "$curl_rc" >&2
    exit 10
fi
read -r http lookup connect first total extra <<< "$meta"
if ! [[ $http =~ ^[0-9]{3}$ ]] || [[ -n $extra || -z $lookup || -z $connect || -z $first || -z $total ]]; then
    printf 'result=failed stage=metadata\n' >&2
    exit 13
fi
printf 'http=%s lookup_s=%s connect_s=%s first_s=%s total_s=%s\n' \
    "$http" "$lookup" "$connect" "$first" "$total"
if [[ $http != 200 ]]; then
    printf 'result=failed stage=http\n' >&2
    exit 11
fi
if [[ ! -f $work/body ]] || ! bytes=$(wc -c < "$work/body"); then
    printf 'result=failed stage=local_body\n' >&2
    exit 13
fi
if ! [[ $bytes =~ ^[0-9]+$ ]]; then
    printf 'result=failed stage=local_size\n' >&2
    exit 13
fi
if (( bytes > 4096 )); then
    printf 'result=failed stage=body_size\n' >&2
    exit 12
fi
# Tiny, trusted fixture only; timeout bounds parser execution too.
if timeout -k 1s 2s jq -es 'length == 1 and
    (.[0] | if type == "object" then
      .status == "ok" and (.request_id | type == "string")
     else false end)' "$work/body" >/dev/null 2>"$work/jq.err"; then
    printf 'result=healthy\n'
    exit 0
else
    jq_rc=$?
    case $jq_rc in
        2|3|124|125|126|127|137)
            printf 'result=failed stage=local_parser jq_or_timeout=%d\n' "$jq_rc" >&2
            exit 13 ;;
        *)
            printf 'result=failed stage=body_contract jq_or_timeout=%d\n' "$jq_rc" >&2
            exit 12 ;;
    esac
fi
```

### 11.1 Why this ordering matters

1. Validate the exact target scope first. Reject arbitrary path text and malformed port; leading zeros are excluded to avoid Bash octal arithmetic surprises. Shell quoting preserves strings as data.
2. Allocate a unique private directory; no known-good artifact is overwritten. `trap` removes only the named files and its own directory, not unrelated files. The EXIT trap preserves failure and changes a successful exit to local error if cleanup fails. A forceful kill or machine failure may prevent traps from running; inspect only your own lab directory afterwards.
3. Curl's response body goes to a file; selected metadata goes to stdout. The command substitution in an `if` captures its actual status; no pipeline masks errors. The code checks transfer success before accepting even an observed HTTP 200.
4. A successful curl transfer with 429 or 404 returns checker status 11, not healthy. Check exactly 200 rather than accepting every 2xx.
5. Bound the staged body before using slurp. Parser deadlines do not replace the response-size cap. On curl versions older than 8.4.0, the cap may not be enforced during unknown-size transfers; use only the trusted fixture whose sizes are small. Do not deploy this checker against arbitrary remote content.
6. jq evaluates one boolean over exactly one document. The code reports contract failure separately from recognizable parser/tool failures; some jq parse/runtime errors share nonzero codes, so the category is not a complete root-cause classifier. It deliberately does not print raw stderr from curl or jq, which could contain sensitive data. The shown timing metadata consists of curl-generated fields, not arbitrary response text.
7. The final exit code, not the presence of a line saying `healthy`, is authoritative. A cleanup error can still make the run fail. Always capture the exit code immediately after invoking the script. Signals can also interrupt the check. Never accept missing or partial results as success.

The script does not check response content type as an enforced condition, inspect TLS, authenticate, enforce latency SLOs, reject duplicate object keys, implement retries, manage concurrency or store production telemetry. Those are deliberate scope boundaries. Its exact-status-and-body decision matches the roadmap contract. Extending it requires an agreed contract, controlled destination and new negative tests. For the exercise, `bash -n health_check.sh` validates shell grammar, not runtime behavior.

## 12. Guided verification matrix — positive and negative cases

Before running the tests, predict the expected outcomes. Use one mock server session, one request per case, and no automatic retries. The seven cases below plus the optional artifact case and section 10 request stay within the 10-request scenario limit. If interrupted, do not keep retrying; record it and stop. If the 180-second fixture lifetime expires, stop and begin a fresh admitted session with a new verified port. The mock generates these statuses intentionally; no actual credentials or quotas are evaluated.

| Path | Expected curl | HTTP | Expected checker exit | Reason |
|---|---:|---:|---:|---|
| `/health` | 0 | 200 | 0 | Exact contract passes. |
| `/unready` | 0 | 200 | 12 | Correct JSON, degraded status. |
| `/broken` | 0 | 200 | 12 | Invalid JSON. |
| `/unauthorized` | 0 | 401 | 11 | Synthetic HTTP authentication failure. |
| `/limited` | 0 | 429 | 11 | Synthetic rate-limit response. |
| `/error` | 0 | 500 | 11 | Synthetic server error. |
| `/missing` | 0 | 404 | 11 | Missing path. |
| `/artifact` (optional) | 0 | 200 | 12 | CSV bytes, not the required JSON object. |

Use the following test harness for the seven core cases. The expected values are an independent table of the mock's defined behavior, not the outputs of the checker itself. Save as new `test_health.sh` or execute in a dedicated Bash subshell from the lab workspace. It consumes seven requests. Do not run it if ownership or port verification failed.

```bash
#!/usr/bin/env bash
if (( $# != 1 )); then exit 64; fi
port=$1
if ! [[ $port =~ ^[1-9][0-9]{0,4}$ ]] || (( port < 1024 || port > 65535 )); then exit 64; fi
paths=(/health /unready /broken /unauthorized /limited /error /missing)
expected=(0 12 12 11 11 11 11)
failures=0
for i in "${!paths[@]}"; do
    if bash health_check.sh "$port" "${paths[i]}"; then actual=0; else actual=$?; fi
    if (( actual == expected[i] )); then
        printf 'PASS %s exit=%s\n' "${paths[i]}" "$actual"
    else
        printf 'FAIL %s expected=%s actual=%s\n' "${paths[i]}" "${expected[i]}" "$actual" >&2
        failures=$((failures + 1))
        # Transport/local setup failure suggests the fixture is unavailable.
        if (( actual == 10 || actual == 13 || actual >= 128 )); then break; fi
    fi
done
printf 'mismatches=%d\n' "$failures"
(( failures == 0 ))
```

Run `bash test_health.sh "$PORT"`; verify its final exit immediately, not just a printed PASS. If it stops early, record unattempted cases as pending. A match to the expected code for an unhealthy scenario is a successful **test of failure detection**, not a healthy endpoint. The printed HTTP timing lines can help localize failures; do not claim the fixture predicts production latency. Independently inspect the status line printed for each case and ensure it matches the contract matrix. Record both the observed and expected values, not only a green test flag. For independent tests, vary the body offline as described in section 17 without increasing network traffic.

### 12.1 Negative transport test and input rejection

After the main matrix, stop the exact fixture in terminal A (Ctrl-C or allow timeout). Verify `ss -ltn "sport = :$PORT"` has no listener. If a different service appears, do not test the port. In the same otherwise isolated guest, make one bounded request via `bash health_check.sh "$PORT" /health` only if the now-unused port is still reserved for your lab; expected checker exit 10 (curl commonly 7 for refusal). If a firewall drops or other local condition occurs, the precise curl error may differ. This demonstrates transport-failure handling, not firewall enforcement. Invalid ports and paths should exit 64 without contacting anything. Try one invalid input offline, for example `bash health_check.sh 0 /health` and inspect the immediate status.

## 13. Diagnostic decision tree and operational examples

```text
Probe failed
  |
  +-- input/setup/local IO error? -> fix local test setup; no network assumption
  +-- curl nonzero? -> inspect error category, route / name / socket / TLS as relevant
  |                    do not validate partial data
  +-- HTTP not exactly expected? -> classify status; verify auth, path, quota,
  |                               gateway or service-owner evidence
  +-- body cannot parse / wrong document count? -> inspect approved representation
  +-- valid JSON but predicate false? -> inspect application contract / readiness
  +-- all pass? -> report this probe succeeded; scope and time still apply
```

| Observation | Competing possibilities | Next safe discriminator |
|---|---|---|
| Lookup fails for a known lab name | NSS configuration, missing mapping, resolver failure | Compare permitted local lookup and approved lab DNS result; check exact name. |
| No route or wrong source address | Wrong namespace, missing route, wrong destination | `ip route get` in client namespace; compare inventory. |
| TCP refused | No listener, incorrect bind, rejection policy | Server-side authorized `ss` and bind-address inspection; never disable firewall. |
| TCP connect times out | Filtering, path failure, unavailable peer, resource pressure | Verify local route and permitted peer evidence; collect bounded observations. |
| HTTPS verification fails | Wrong expected name, untrusted issuer, expiry, time or proxy | Verify trust/name and time against approved certificate policy; never use insecure flags. |
| 401/403 | Credential absent, expired, wrong scope, policy, gateway | Consult approved auth configuration and service owner; no guessing tokens. |
| 429 | Rate, quota, concurrency or application policy | Stop; review approved limits/Retry-After, request budget. |
| 502/504 | Proxy upstream issue, backend connection/response timeout | Correlate allowed service status and scoped logs in lesson 35. |
| 200 with invalid JSON | HTML intermediary response, wrong endpoint, corrupt or unexpected representation | Compare selected headers, parse error and documented response contract. |
| 200 with `degraded` | Service responding but dependency/state not ready | Inspect readiness definition; escalate with correlation evidence. |
| High time to first byte | Application work, queueing, request transfer, proxy/path or local load | Compare matched timings, server logs and controlled baseline; not proof of congestion. |
| 200 with correct response | Contract passes at this moment | Continue normal operations; no global claim of correctness or availability. |

A diagnostic hypothesis is a possible explanation; a verified cause requires independent evidence. One failed test cannot establish a specific firewall rule, DNS configuration, server process or model-loading error. Choose a discriminator that changes only one observation, not the production system. If you cannot safely inspect a dependency, escalate with redacted evidence. Never restart an unknown service as a first diagnostic action.

### 13.1 AI engineering application examples

- **ML/MLOps:** an inference worker can be live before its model weights are loaded. A readiness contract should match intended model availability; actual inference correctness requires a separate controlled functional test and evaluation. Model quality is not HTTP status.
- **Data engineering:** a pipeline API can return 200 with stale data. A freshness requirement, expected record count or version may be part of its own documented contract. This lesson's `status` alone does not validate datasets.
- **Generative AI and agents:** model API requests can incur charges, invoke tools or create side effects. Probe a documented inexpensive health endpoint when available. A provider 429 may mean limits or quota; don't create retry storms or use another credential to bypass policy.
- **Backend and distributed systems:** a gateway may respond while one dependency is unavailable. Observe the client and server context, request IDs and exact contract. A load balancer's healthy backend subset is not proof of all instances.
- **DevOps/SRE/platform and infrastructure:** use bounded readiness probes and record time and scope. Automatic remediation decisions require policy, controlled failure tests, observability and rollback, not a single shell command. Deep checks trade coverage for latency and resource use.

## 14. Optional HTTPS identity verification using the same local fixture

Plain loopback HTTP was chosen to isolate the response contract. For actual HTTPS, server authentication and encryption must be checked before interpreting the application response. Use the earlier TLS lesson and the roadmap's short-lived lab certificate procedure. This optional exercise is separate from the HTTP matrix; use a fresh private directory, ordinary user, no global trust modification, no real keys and a new admitted fixture session. Ensure OpenSSL and curl versions support the flags. Only the synthetic fixture certificate is trusted for this invocation. Never use a real private key or use `--insecure`. The self-signed key is deliberately unencrypted at rest only for this throwaway fixture, protected by directory permissions and deleted afterwards.

In terminal A (after the previous fixture has stopped), create a new private directory under `$LAB_DIR` and copy the exact fixture into it. If any command fails, stop. Do not rerun into existing certificate paths.

```bash
TLS_DIR=$(mktemp -d "$LAB_DIR/tls.XXXXXXXX") &&
cp -- "$LAB_DIR/mock_api.py" "$TLS_DIR/mock_api.py" &&
cd "$TLS_DIR" && umask 077 &&
openssl req -x509 -newkey rsa:2048 -nodes -days 1 -subj /CN=lab.test \
  -addext 'subjectAltName=DNS:lab.test' -keyout key.pem -out cert.pem
```

Check ownership/modes locally; protect the key. Start in terminal A:

```bash
timeout -k 2s 180s python3 mock_api.py --tls
```

In terminal B set `TLS_DIR` to the actual verified directory, then `cd "$TLS_DIR"`. Read the actual TLS port printed by the server; verify the numeric range and listener as before. The following uses curl's `--resolve` to map the synthetic expected name to the explicitly approved loopback address, not external DNS. Both names must be mapped locally. Check the local version and TLS backend; do not use a wildcard hostname or install the cert into the system store.

```bash
read -r -p 'Actual TLS fixture port: ' TLS_PORT
if [[ $TLS_PORT =~ ^[1-9][0-9]{0,4}$ ]] && (( TLS_PORT >= 1024 && TLS_PORT <= 65535 )); then
    ss -ltn "sport = :$TLS_PORT"
else
    unset TLS_PORT
    printf 'Invalid port; stop.\n' >&2
fi
```

After verifying that this listener is the fixture, run the following from the fresh TLS directory. Stop if `tls.body` already exists or if the port/certificate is unverified. This is one authorized TLS request. An HTTPS-specific checker would require all the same exact HTTP and JSON checks in addition to normal TLS verification. The local script in section 11 intentionally does not accept HTTPS URLs.

```bash
if [[ ${TLS_PORT:-} =~ ^[1-9][0-9]{0,4}$ ]] && (( TLS_PORT >= 1024 && TLS_PORT <= 65535 )) &&
   [[ -f cert.pem && ! -e tls.body && ! -L tls.body ]]; then
    tls_http=$(curl -q --noproxy '*' --proto '=https' -sS \
      --connect-timeout 2 --max-time 4 --max-filesize 4096 \
      --cacert cert.pem --resolve "lab.test:$TLS_PORT:127.0.0.1" \
      -o tls.body -w '%{http_code}' "https://lab.test:$TLS_PORT/health")
    tls_rc=$?
    printf 'curl=%s http=%s\n' "$tls_rc" "$tls_http"
    if (( tls_rc == 0 )) && [[ $tls_http == 200 ]] && [[ -f tls.body ]] &&
       (( $(wc -c < tls.body) <= 4096 )); then
        timeout -k 1s 2s jq -es 'length == 1 and (.[0] | if type == "object" then
          .status == "ok" and (.request_id | type == "string") else false end)' tls.body
        printf 'jq exit=%s\n' "$?"
    fi
fi
```

Expected: correct name and explicit trust allow HTTPS and the body contract passes. A second request using `other.test` in both `--resolve` and URL, retaining the same certificate and CA option, should fail hostname verification. A third request to `lab.test` without `--cacert cert.pem` should fail trust verification when the test certificate is not otherwise trusted. For these two negative tests use distinct new body paths, no follow redirects, the same bounds and check curl's actual status. Do not change any trust setting to make them pass. A name mismatch or unknown issuer is a different layer from HTTP authentication. Failure details depend on TLS backend; typical curl status is 60. A `time_appconnect` measurement is not itself a verification result. If no OpenSSL or TLS fixture can be admitted, explain these cases conceptually and mark execution pending.

Stop the exact TLS fixture before cleanup, confirm its listener is gone, then remove only your lab key/certificate, fixture and synthetic output in the verified TLS directory. No certificate should be installed into global trust, and no private key should be placed in evidence. Deletion is ordinary filesystem removal, not a guarantee of secure physical erasure; the key is only a short-lived disposable lab credential.

## 15. Compatibility, safety, cleanup and recovery

| Environment | Consideration |
|---|---|
| Native Linux or authorized VM | Use the admitted ordinary-user loopback lab. Ubuntu/Debian package names usually include curl, jq, python3, coreutils, iproute2 and openssl. Check versions and distribution policy. |
| WSL | Linux localhost may interact with Windows networking depending on mode. Use verified isolation, not assumptions. Prefer a disposable VM if exposure is uncertain. |
| Container | Loopback belongs to that network namespace, unless sharing host/another network context. Minimal images may lack tools. Do not add privileged mode to make the lesson work. |
| Cloud/remote server | No cloud required. Do not run the lab on production hosts or expose test services. Authorized remote diagnosis belongs in lesson 35. |
| Different curl/jq versions | Confirm local options, especially max-filesize semantics, TLS backend, jq exit statuses and version-specific fields. Use a trusted tiny fixture and mark missing functionality pending. |

No privileged actions are required. The fixture starts a temporary listening socket, so it changes local process/socket state; explicit lab authorization is required. The script creates and deletes files in a fresh private directory; the `rm` calls only target its own files. Stop if a command reaches an unexpected address, writes outside the workspace, encounters an unknown listener, exceeds its resource budget or prompts for real credentials. Do not escalate privileges, disable filtering or change resolver/proxy/TLS policy to complete an exercise.

At the end: stop terminal A's owned fixture, confirm its specific listener disappeared, collect only sanitized outputs and numeric observations, and remove only disposable files from the known lab path. Do not use recursive deletion of a variable path, broad process killing, network resets or firewall changes. Check the actual working directory first; preserve any approved evidence in a separate private location. For interrupted checker cleanup, verify the private directory and exact files before removing them manually; do not clean arbitrary `/tmp` contents. A learner report may use the fixed endpoint labels and exit codes, not complete headers, secret-bearing bodies or unrelated system inventory. If unexpected exposure occurs, stop, isolate the lab via approved recovery and notify the owner.

## 16. Evidence template and supplied fallback

Use this template after each distinct scenario. Do not claim expected data as observed.

| Field | Record |
|---|---|
| Time and environment | UTC date/time, OS/kernel, curl/jq versions, namespace/vantage point, permitted fixture label |
| Authorization and budget | Approved lab, target/port, number of attempts, deadline, no real credentials |
| Contract | HTTP 200, one JSON object, exact status `ok`, string request_id, tiny body |
| Prediction | Expected transfer status, HTTP status, checker result |
| Observation | Actual curl status (if known), HTTP code, selected timing metrics, jq/checker status |
| Independent validation | Exact expected fixture response or negative oracle, fresh stage, listener scope |
| Interpretation | What the result supports, alternatives, unresolved cause |
| Evidence kind | Actual local fixture execution, illustrative, simulated, theoretical or pending |
| Cleanup | Fixture stopped, specific listener gone, private scratch files removed or retained with reason |

If tools or authorized environment are unavailable, use this explicitly simulated set of observations for reasoning. It is not a measured run.

| Case | curl | HTTP | Response evidence | Your predicted decision |
|---|---:|---:|---|---|
| A | 0 | 200 | `{"status":"ok","request_id":"r1"}` | Determine using contract |
| B | 0 | 200 | `{"status":"degraded","request_id":"r2"}` | Determine using contract |
| C | 28 | 000 | No complete response | Determine first failed layer |
| D | 0 | 429 | `{"error":"rate_limited"}` | Determine safe action |
| E | 60 | 000 | Verification failure on HTTPS | Determine safe action |
| F | 18 | 200 | Truncated body | Determine why status is insufficient |

Record actual and simulated results separately. A simulation can demonstrate reasoning but cannot pass a practical execution requirement. A mock response actually received locally is an actual local observation of a synthetic service; it is not a measurement of real API authentication, model quality or billing.

## 17. Independent exercises — attempt before requesting solutions

Complete these without copying the guided solutions; use only the authorized fixtures and offline data. Plan and predict first. Do not create additional network requests if the scenario budget is exhausted. The assessment rubric below describes required evidence, not complete solutions.

1. Draw a layered diagram of a client communicating with a service in another namespace. Identify where a local versus remote bind address changes the interpretation of `ss` and curl.
2. Write a service-specific readiness contract for a synthetic model server that must have loaded a particular version. Explain what shallow liveness could check instead and which checks would be too expensive.
3. Construct a tiny valid JSON file with a missing `status`, one with an array, and one with an empty string request ID. Predict which satisfy the original contract and explain the difference from your proposed stronger contract.
4. Create a multiple-document JSON file where the last value satisfies the predicate. Compare a naive jq result with a one-document test. Record both exit statuses and justify the correction.
5. Given HTTP 204, HTTP 302, 200 with invalid JSON, and 200 with a valid degraded object, predict the checker decisions. Use offline fixtures where the mock lacks an endpoint. Do not contact external URLs.
6. Write a Bash conditional that preserves curl's failure code and does not publish stale output. Explain why `curl ... | jq ...` can mask a failed transfer without additional checks. Test locally with synthetic data only.
7. Calculate the approximate phases for name lookup 0.008 s, connect 0.023 s, TLS 0.055 s, first byte 0.250 s, total 0.280 s. State which intervals cannot be interpreted as pure application or network latency.
8. A health check returns 401 on one client and 200 on another. Propose three plausible explanations and a safe evidence plan; no credential guessing, copying secrets or disabling policy.
9. Design a bounded retry policy for a documented safe local GET and contrast it with a paid non-idempotent inference or tool-execution request. Identify maximum attempts, deadline, retryable conditions and stop conditions without executing retries.
10. Compare 8 successful checks, 1 failure and 1 missing observation in a hypothetical interval. Specify the denominator and missing-data handling before reporting a sample rate. Explain why it is not a production SLA.
11. Without changing the network, propose a diagnostic sequence for a verified lab service that returns 200 locally but times out from a permitted peer. Separate possible causes and necessary evidence.
12. Independently design a new negative test for the checker (offline parser fixture or explicitly authorized local fixture), document the expected outcome, run it safely if admitted and verify cleanup. Do not reuse the original successful body as your oracle.

## 18. Mastery gate and downstream handoff

Proposed lesson-specific gate (not a new module-wide scoring rule): pass each mandatory criterion with actual evidence when execution is required. Missing environment or authorization is pending, not failure of the learner and not a practical pass.

| Required competence | Acceptance evidence |
|---|---|
| Conceptual distinction | Explain reachability, TCP connection, TLS identity, HTTP status, JSON syntax/semantics, liveness/readiness and functional correctness without conflation. |
| Layered diagnostics | Select a relevant read-only/authorized test for at least four distinct failure layers; state what is not established. |
| Bounded implementation | Write or explain the checker, validate scope, timeouts, exit status, exact HTTP 200 and one-object predicate; no credentials, external calls or insecure TLS. |
| Positive and negative tests | Actual mock healthy result, rejected degraded and malformed bodies, non-200 handling, transport failure and one independently devised invalid-input or body case. |
| Evidence integrity | Correctly record actual versus expected outcomes, command statuses, scope, interpretation and missing tests. |
| Timing reasoning | Correctly compute and interpret timing differences; no unsupported network latency or availability claim. |
| Safety and cleanup | Demonstrate owned fixture stopped, specific listener removed and private data handling. |

Optional HTTPS practical evidence strengthens TLS diagnosis; if unavailable, mark live TLS exercise pending and revisit the prerequisite. Do not declare full module mastery based on this lesson alone. Review missing skills and repeat only the failed or pending admitted activities using a fresh fixture and clear oracle. Independent execution and reasoning matter more than memorizing curl flags.

The next scheduled lesson is [35 — remote service health checks and log collection](35-remote-service-health-checks-and-log-collection.md), where you correlate client-side evidence with authorized service/socket state and scoped logs. Retain the redacted health-check matrix for [Project 03 — AI API connectivity and remote service diagnostics runbook](../Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md) and the later mastery assessment. The supporting files may not yet be generated; these are original curriculum paths. No further file is created as part of this lesson.
