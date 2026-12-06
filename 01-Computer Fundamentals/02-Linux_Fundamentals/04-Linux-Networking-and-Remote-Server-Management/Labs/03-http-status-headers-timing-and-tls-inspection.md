# Lab 03 — HTTP Status, Headers, Timing, and TLS Inspection

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Location:** `Labs/03-http-status-headers-timing-and-tls-inspection.md`  
**Level:** beginner to independent foundational diagnosis  
**Suggested duration:** 120–180 minutes, excluding environment provisioning and optional exercises.

## 1. Purpose and engineering problem

An engineer can reach a service's listening port yet receive an authentication error, rate-limit response, incomplete artifact, misleading success body or a TLS identity error. Your task is to collect sufficient evidence to distinguish these conditions instead of treating all failed requests as network outages. Use a deterministic local HTTP server, then a separate HTTPS instance of the same fixture. Verify the response against a known independent expectation rather than merely trusting a successful transfer.

By the end, you should be able to select GET, HEAD or POST for a defined purpose; distinguish a curl process exit status from HTTP status and application semantics; inspect request and response metadata; encode query values and serialize JSON; validate a downloaded artifact byte-for-byte; calculate elapsed phases from cumulative curl timings; bound retries and understand their cost; inspect TLS certificates and independently demonstrate trusted-name success and trust/name failures; explain proxy boundaries; and produce reproducible sanitized diagnostic evidence. This is an HTTP/TLS diagnostic lab, not an API implementation, production PKI, cryptographic algorithm, authentication-server or network load-testing lesson.

## 2. Prerequisites and associated lessons

Review Lab 02 before proceeding. You should be able to identify a loopback socket, recognize your own fixture, use a fresh private directory, record `$?` immediately and distinguish a listener from a functioning application. Reuse prior shell quoting, redirection, permissions, process lifecycle, checksum and JSON knowledge; do not redesign those upstream topics here.

| Required lesson (relative to module root) | Skill applied here |
|---|---|
| [11 — curl HTTP methods, headers and response codes](../SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/11-curl-http-methods-headers-and-response-codes.md) | GET, HEAD, POST and status interpretation |
| [12 — Query parameters, JSON and file downloads](../SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/12-curl-query-parameters-json-body-and-file-downloads.md) | Query encoding and exact response verification |
| [13 — Timeouts, retries, timing and credentials](../SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/13-curl-timeouts-retries-timing-and-safe-credential-handling.md) | Bounded execution and safe evidence |
| [14 — Wget, resume and integrity](../SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/14-wget-downloads-resume-and-integrity-verification.md) | Independent checksum and staged output |
| [15 — TLS certificates and s_client](../SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/15-http-https-tls-certificates-and-openssl-s-client.md) | Trust and identity verification |
| [16 — Proxy environment and no-proxy](../SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/16-proxy-environment-variables-and-no-proxy.md) | Distinguish direct and mediated paths |
| [Lab 02](02-localhost-port-and-http-endpoint-testing.md) | Owned listeners and negative TCP cases |
| [34 — API health checks](../SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md) | Exact HTTP and JSON contract, not a port probe |

Entry check: explain why `curl` returning 0 after HTTP 404 does not mean the resource exists; why HEAD is different from downloading then discarding a GET body; and why comparing a downloaded file with a second copy from the same server alone is insufficient proof of the expected artifact. If any is unclear, revisit the associated lesson before attempting the independent tasks.

## 3. Computing environment, tools and authorization

Use Tier A: an ordinary user in an explicitly authorized isolated Linux lab, with two dedicated Bash terminals A (server) and B (client) in the same network namespace and account. No VM pair, root account, system service, paid API, cloud instance or external DNS is necessary. A disposable Linux VM is preferred. WSL, containers and shared hosts may expose localhost differently; only proceed if the isolation and ownership requirements are satisfied. Do not try to repair permission restrictions by escalating privileges. If a tool is missing, consult approved package sources for a disposable VM or use the conceptual fallback in section 15 and keep live evidence pending.

| Tool | Representative Debian/Ubuntu package | Use |
|---|---|---|
| Bash, mktemp, timeout, cmp, stat, wc, sha256sum, date | bash, coreutils, diffutils | Workspace, deadlines, exact bytes and evidence |
| curl | curl | Requests, metadata, timing and TLS verification |
| jq | jq | Parse and validate a complete JSON response |
| OpenSSL | openssl | Temporary certificate and strict TLS inspection |
| GNU Wget (optional comparison) | wget | Independent HTTP download |
| Python 3 | python3 | Provided mock only; no new Python programming required |
| ss, ip | iproute2 | Verify actual local binding and namespace context |
| ps | procps | Correlate listener ownership |

In each dedicated shell, use `umask 077`. Confirm account, utilities and versions. The following read-only inventory deliberately avoids printing full environment variables or unrelated network metadata. Check local help for options used below; versions vary. `--fail-with-body` requires curl 7.76.0 or newer, `--max-filesize` handles previously unknown download size during transfer from 8.4.0, and `%{num_retries}` requires 8.9.0. If unsupported, use the stated alternative or mark the corresponding evidence pending. The fixed fixture emits small known lengths, but never extrapolate that property to arbitrary servers. This lab uses GNU timeout and GNU Wget; other implementations may not support these options.

```bash
id -u
for tool in bash curl jq openssl python3 ss ip timeout mktemp stat wc cmp sha256sum ps; do
    command -v "$tool" || printf 'Missing required tool: %s\n' "$tool"
done
curl --version | head -n 1
jq --version
openssl version
python3 --version
ss -V
bash --version | head -n 1
timeout --version | head -n 1
if command -v wget >/dev/null; then wget --version | head -n 1; fi
```

Record a dated admission statement: owner, environment label, account type, authorization, loopback-only target, expected fixture, maximum lifetime, allowed request count, expected outputs and cleanup plan. Abort if UID is 0, ownership is uncertain, network namespace differs, or the fixture might be exposed outside the approved isolated environment. Do not use unrelated listeners for convenience.

## 4. Topology, fixture and test contracts

```text
Terminal B (ordinary user)                      Terminal A (same user)
 curl / jq / wget / openssl                       Python mock_api.py
                 |                                      |
                 +------- 127.0.0.1 : actual port ------+
                           TCP then HTTP
       separate TLS phase: same fixture + local lab certificate
       lab.test --resolve to 127.0.0.1, TLS, then HTTP
                     no proxy / no external DNS / no egress
```

The service chooses an ephemeral TCP port and prints it. Use that actual port for the specific process, never a guessed address or a previous run's port. The fixture has no external calls and no real credentials or data. It does not enforce rate limits, authenticate users, redirect, support Range, or run an AI model. Some protocol details are intentionally simplified: `/unauthorized` is a synthetic 401 without an actual authentication challenge; a conforming real HTTP 401 response includes an applicable `WWW-Authenticate` challenge. `/limited` does not include Retry-After. Neither proves an authentication mechanism or a real rate limiter.

| Request | Expected fixture response |
|---|---|
| GET `/health` | 200, one JSON object `{"status":"ok","request_id":"lab-01"}` |
| HEAD `/health` | 200, headers describing representation, no response content |
| GET `/unready` | 200, degraded application status |
| GET `/missing` | 404, synthetic missing error |
| GET `/limited` | 429, synthetic rate-limited error |
| GET `/unauthorized` | 401, synthetic unauthorized error |
| GET `/error` | 500, synthetic server error |
| GET `/broken` | 200, declared JSON but body `not JSON` |
| GET `/echo?q=...` | 200, JSON with decoded `q` |
| POST `/echo` | 200, echoes a valid small JSON value |
| GET `/artifact` | 200, 13 fixed bytes `id,value\n1,5\n` |

For HEAD the server reports the representation length that GET would send, not the length of the HEAD message body. Headers describe representations and behavior but can be incorrect; validate the body separately. The exact fixture is the shared module harness. The timeout activity additionally reuses Lab 02's one-request delayed fixture to control one application-level failure without changing the network.

## 5. Safety, execution budgets and workspace

| Boundary | Limit |
|---|---|
| Targets | Only the verified owned loopback fixtures; names `lab.test` and `other.test` resolved explicitly to loopback in TLS tests |
| Fixture duration | HTTP/TLS 180 seconds each plus at most 2 seconds termination grace; delayed fixture 30 seconds plus grace |
| Normal request | Connection phase 2 s, overall curl attempt 4 s; no redirects or retries by default |
| Retry experiment | GET only; 1 additional attempt, 3 s per attempt, 5 s retry window, outer 12 s plus 2 s grace |
| TLS inspection | One s_client connection per test, 8 s outer deadline plus 2 s grace |
| Response body | At most 4 KiB for curl; mock artifact exactly 13 bytes |
| POST body | At most 4 KiB, example under 100 bytes |
| Active test attempts | Sequential, at most 10 per scenario, including failures and retries; no load or concurrency |
| Certificate | Self-signed synthetic key, 1 day validity, private local files only |

Treat caps as design limits for this small fixture, not universal guarantees. Stop on unexpected binding, status, permission, resource use or external connection. No disabling TLS verification, no global CA installation, no real bearer tokens or passwords, no broad proxy bypass, no public listeners, no firewall changes. `--noproxy '*'` is approved only because these specific commands target the owned loopback fixture. Do not follow redirects even if the HTTP code is 3xx; review the destination and authorization first. Restrict output: no packet capture, traces of real authentication, complete environment, unrelated logs or private keys in evidence.

In A create the workspace once. Do not reuse an earlier run's directory; all output paths below are new. If a command fails, stop that step; do not blindly continue. `umask` is a shell setting, not a permission repair for existing files.

```bash
umask 077
LAB_DIR=$(mktemp -d "$HOME/linux-net-lab.XXXXXXXX") && cd "$LAB_DIR" && export LAB_DIR || exit 1
[[ $(id -u) != 0 && -O "$LAB_DIR" ]] || exit 1
stat -c 'uid=%u mode=%a type=%F' "$LAB_DIR"
printf 'Private workspace: %s\n' "$LAB_DIR"
```

Check mode permits no group/other access (0700 or inherited set-group-ID 2700 are examples). Share the actual directory path privately with B, not in public evidence. In B enter it, confirm ownership and isolation. Use this dedicated shell throughout. Do not source unknown files.

```bash
umask 077
read -r -p 'Verified private LAB_DIR from A: ' LAB_DIR
[[ -d "$LAB_DIR" && -O "$LAB_DIR" && ! -L "$LAB_DIR" && $(id -u) != 0 ]] || exit 1
cd "$LAB_DIR" && export LAB_DIR || exit 1
stat -c 'uid=%u mode=%a' "$LAB_DIR"
readlink /proc/self/ns/net
```

The namespace identity in A must match B. Check permissions manually before starting. In A save the exact fixture below as `mock_api.py` in the fresh workspace, with your text editor (do not overwrite an existing file). Treat it as provided laboratory equipment; study the HTTP behavior rather than modifying it to make tests pass.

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

## 6. Guided activity A — start the HTTP mock and establish the baseline

In A start the owned service in foreground. Record the actual printed port and time. The timeout wrapper bounds the process; restarting prints a different port. Do not share the terminal output outside the lab if it contains identifying data. Use Ctrl-C in A when the phase finishes; let the deadline expire if you cannot safely intervene.

```bash
# A: start HTTP fixture
readlink /proc/self/ns/net
timeout -k 2s 180s python3 mock_api.py
```

In B verify the actual port. The port must be a nonprivileged integer, with no leading zero and within 1024–65535. Inspect the precise socket and its owned process, not the entire socket table. Match the actual Python PID to the fixture in A; inspect that PID using `ps -p PID -o pid=,uid=,comm=` (replace PID after verifying it). If process details are restricted, use the known foreground process and instructor verification, otherwise leave ownership pending. Do not run an active request just to check readiness if the fixture's lifetime is about to end. A different namespace's listener is not proof of this fixture.

```bash
read -r -p 'Actual HTTP fixture port: ' PORT
if ! [[ $PORT =~ ^[1-9][0-9]{0,4}$ ]] || (( PORT < 1024 || PORT > 65535 )); then
    printf 'Invalid port; stop.\n' >&2
    exit 1
fi
BASE="http://127.0.0.1:$PORT"
ss -ltnp "sport = :$PORT"
ip -4 route get 127.0.0.1
```

Expected local binding: `127.0.0.1:PORT`, not `0.0.0.0:PORT`, `*:PORT`, `[::]:PORT` or another address. If the listener disappears, stop, restart the owned fixture in A and re-verify the new port. Reuse the following evidence-collection helper only in B, after admission. Each call gets a fresh private directory. It deliberately collects curl status rather than returning that status to the shell, so you must inspect the recorded `rc` and metadata. The function accepts only the fixed lab endpoint paths; options are the literal ones shown in this lab, never untrusted arguments or arbitrary URLs. It does not accept a real server. Its final `printf` status does not mean the request succeeded.

```bash
# B: HTTP helper (define once in this shell)
http_case() {
    local label=$1 path=$2 rc
    shift 2
    if ! [[ ${PORT:-} =~ ^[1-9][0-9]{0,4}$ ]] || (( PORT < 1024 || PORT > 65535 )); then
        printf 'Invalid port; stop.\n' >&2; return 2
    fi
    [[ ${BASE:-} == "http://127.0.0.1:$PORT" ]] || return 2
    [[ $label =~ ^[a-z][a-z0-9-]*$ ]] || return 2
    case $path in
        /health|/unready|/missing|/limited|/unauthorized|/error|/broken|/echo|/artifact) ;;
        *) return 2 ;;
    esac
    CASE_DIR=$(mktemp -d "$LAB_DIR/$label.XXXXXXXX") || return 2
    timeout -k 2s 8s curl -q --noproxy '*' --proto '=http' -sS \
        --connect-timeout 2 --max-time 4 --max-filesize 4096 \
        -D "$CASE_DIR/headers" -o "$CASE_DIR/body" \
        -w 'http=%{http_code}\nconnect_s=%{time_connect}\nfirst_byte_s=%{time_starttransfer}\ntotal_s=%{time_total}\nbytes=%{size_download}\n' \
        "$@" "$BASE$path" > "$CASE_DIR/meta" 2> "$CASE_DIR/error"
    rc=$?
    printf '%s\n' "$rc" > "$CASE_DIR/rc"
    printf 'case=%s curl_or_wrapper_exit=%s\n' "$label" "$rc"
    cat "$CASE_DIR/meta"
}
```

`-q` is the first curl argument so the normal curl startup configuration file is ignored. `--proto '=http'` restricts allowed URL protocol; explicit loopback URL and no redirect following restrict the intended destination. `-sS` removes progress output but preserves errors. `-D` and `-o` keep headers and body separate; `-w` writes metadata after transfer. The outer timeout can yield a wrapper code rather than a curl code, e.g. 124 on deadline. Do not label 124 as an HTTP or curl protocol response. Header/body files may be absent or partial after a failure; check before reading. Only the fixed small synthetic fixture is approved. A response limit is not a universal bound on headers or CPU usage.

## 7. Guided activity B — methods, headers and status codes

Predict both HTTP and curl results before every command. Use this as the method/status scenario, seven active attempts maximum as shown (or six if unsupported fail-with-body). Request headers indicate desired representation or supplied body type; response headers describe actual response. An Accept header expresses a preference; it does not guarantee content type. Content-Type identifies declared media type; parsing and semantics still need checks.

```bash
# B: GET and response contract
http_case health /health --verbose -H 'Accept: application/json' || exit 1
GET_CASE=$CASE_DIR
[[ $(cat "$GET_CASE/rc") == 0 ]] && grep -qx 'http=200' "$GET_CASE/meta" || { printf 'Unexpected GET result\n' >&2; exit 1; }
# Allowlisted outgoing request metadata from this synthetic, credential-free call only.
grep -E '^> (GET /health HTTP/|Accept: application/json)' "$GET_CASE/error"
grep -iE '^(HTTP/|Content-Type:|Content-Length:)' "$GET_CASE/headers"
[[ -f "$GET_CASE/body" ]] && (( $(wc -c < "$GET_CASE/body") <= 4096 )) || exit 1
timeout -k 1s 2s jq -es 'length == 1 and .[0] == {status:"ok",request_id:"lab-01"}' "$GET_CASE/body"
printf 'GET exact contract exit=%s\n' "$?"
```

The `--verbose` flag is restricted to this credential-free loopback request; it writes outgoing and incoming diagnostic lines to the private error file. Record only the allowlisted method/request-header lines and the selected response headers. Do not publish the raw verbose file or use this flag on real credential-bearing requests. Expected 200, curl 0, `application/json`, and exact parsed object. The actual fixture uses JSON serialization with whitespace; exact object equality intentionally ignores insignificant serialization whitespace. Do not confuse object equality with byte equality. `jq -s` reads all JSON values into an array; `length == 1` rejects an empty or multiple-document response. `-e` returns failure if the final predicate is false or parsing fails. A successful jq command is not enough without the HTTP and transfer checks. Record the actual header values and body size, and compare Content-Length with actual saved bytes for this noncompressed fixed response.

HEAD asks for response metadata without representation content; `-I` sets curl's HEAD behavior (unlike `-X HEAD` alone). Save headers and discard curl's normal HEAD output so it is not mistaken for a response body. `size_download` is the measured content size in this request, not Content-Length of the corresponding GET representation. This client-side observation does not constitute a packet-level proof of server conformance.

```bash
# B: HEAD
HEAD_CASE=$(mktemp -d "$LAB_DIR/head.XXXXXXXX") || exit 1
timeout -k 2s 8s curl -q --noproxy '*' --proto '=http' -sS -I \
    --connect-timeout 2 --max-time 4 -D "$HEAD_CASE/headers" -o /dev/null \
    -w 'http=%{http_code}\nbytes=%{size_download}\n' "$BASE/health" > "$HEAD_CASE/meta" 2> "$HEAD_CASE/error"
head_rc=$?
printf '%s\n' "$head_rc" > "$HEAD_CASE/rc"
printf 'HEAD exit=%s\n' "$head_rc"
cat "$HEAD_CASE/meta"
grep -iE '^(HTTP/|Content-Type:|Content-Length:)' "$HEAD_CASE/headers"
```

Expected HTTP 200, curl 0 and zero content downloaded. Compare headers to the GET response. HEAD is not GET followed by removal of the body; it has its own defined semantics. Safe methods are intended to be read-only in requested effect, not free of logging, resource consumption or quota use.

```bash
# B: compare failure policy
http_case missing-default /missing || exit 1
MISSING_DEFAULT=$CASE_DIR
http_case missing-fail /missing --fail || exit 1
MISSING_FAIL=$CASE_DIR
# Run the following two lines only when the installed curl supports --fail-with-body.
http_case missing-with-body /missing --fail-with-body || exit 1
MISSING_WITH_BODY=$CASE_DIR
http_case limited /limited || exit 1
LIMITED=$CASE_DIR
http_case unauthorized /unauthorized || exit 1
UNAUTHORIZED=$CASE_DIR
```

| Case | Expected curl code | Expected HTTP | Body interpretation |
|---|---:|---:|---|
| default `/missing` | 0 | 404 | JSON error, not a healthy response |
| `--fail` `/missing` | 22 | 404 | error body suppressed; file may not exist |
| `--fail-with-body` `/missing` | 22 | 404 | error body retained for controlled diagnosis |
| `/limited` default | 0 | 429 | simulated rate limit |
| `/unauthorized` default | 0 | 401 | simulated missing/invalid authentication |

If older curl lacks `--fail-with-body`, omit that call and keep the contrast between default and `--fail`; use a separate default call to retain an approved synthetic error body if needed, within the count limit. Do not combine `--fail` and `--fail-with-body`. Inspect each case's `rc`, `meta` and actual body presence. `--fail` is not a universal exact-success checker, especially with authentication/redirect edge cases. Require the specific expected HTTP code, body type and semantics regardless. For 401 and 429, explain likely classes of issue, not a diagnosis that your particular credentials or quota were invalid: the fixture does not implement these controls. 403 means refusal; it is not always interchangeable with 401. 500 indicates server-side failure, not necessarily an outage of all endpoints. A 3xx may give a Location header; do not follow it without verifying the target. Method behavior can change on some redirects; 307/308 preserve method, unlike some 301/302/303 client behavior. This fixture does not implement redirect responses, so the redirect discussion is conceptual only.

## 8. Guided activity C — encoded query values and JSON POST

Begin a new approved data/representation scenario on the same verified listener, or restart if the fixture deadline is near. A URI query often uses `&` to separate fields; if the intended data value contains spaces and ampersands, encode it as data. Quoting protects shell interpretation, but quoting alone does not URI-encode. `-G` with `--data-urlencode` causes curl to encode the value and append the query to a GET request. Do not put a real token, identity, prompt or sensitive data in a URL; URL paths and query strings are frequently logged.

```bash
# B: encoded GET
http_case query /echo -G --data-urlencode 'q=a b&c' -H 'Accept: application/json' || exit 1
QUERY_CASE=$CASE_DIR
[[ $(cat "$QUERY_CASE/rc") == 0 ]] && grep -qx 'http=200' "$QUERY_CASE/meta" || exit 1
timeout -k 1s 2s jq -es 'length == 1 and .[0] == {q:"a b&c"}' "$QUERY_CASE/body"
printf 'Query equality exit=%s\n' "$?"
```

Expected original text appears as one decoded value, not two parameters. The wire representation can encode space as `%20` or `+` depending on form/query convention; the intended decoded value is the independent oracle. The fixture uses Python `parse_qs`, not every server's parsing convention.

Now build a JSON request independently of the server. `jq --arg` passes a value as a string safely, while `--argjson` parses a supplied JSON value; here the count is a fixed number. Do not assemble JSON by concatenating untrusted strings. `--data-binary @file` sends exact file bytes and selects POST in this invocation; no `-X POST` required. The mock parses JSON and serializes it back, so compare parsed values, not formatting. The content type explicitly identifies the request representation. Real APIs impose their own schema, side effects and authentication.

```bash
# B: POST, no retry
POST_INPUT=$(mktemp -d "$LAB_DIR/post-input.XXXXXXXX") || exit 1
jq -n --arg label 'lab & learning' '{label:$label,count:2}' > "$POST_INPUT/request.json" || exit 1
(( $(wc -c < "$POST_INPUT/request.json") <= 100 )) || exit 1
http_case post /echo -H 'Content-Type: application/json' \
    -H 'Accept: application/json' --data-binary "@$POST_INPUT/request.json" || exit 1
POST_CASE=$CASE_DIR
[[ $(cat "$POST_CASE/rc") == 0 ]] && grep -qx 'http=200' "$POST_CASE/meta" || exit 1
timeout -k 1s 2s jq -es --slurpfile expected "$POST_INPUT/request.json" \
    'length == 1 and ($expected | length) == 1 and .[0] == $expected[0]' "$POST_CASE/body"
printf 'POST semantic equality exit=%s\n' "$?"
```

Observe transfer success, exact HTTP 200, correct content type and one expected JSON object. Check number versus string independently (`count:2` versus `count:"2"`). Never retry an ambiguous POST automatically: a server might have processed or billed the request even if the response was lost. In production, a documented idempotency key/deduplication contract, budget and retry policy are necessary; no such mechanism is implemented by this mock. The echo endpoint is not a general API design example.

## 9. Guided activity D — artifact retrieval and independent integrity

Use the same data scenario (GET query, POST, artifact, optional Wget: four attempts). Establish the expected artifact before requesting it from the fixture: header `id,value`, record `1,5`, and one LF after each line. This is an independent expectation from the fixture specification, not a digest learned from the download. Use a new private directory and stage received content; do not overwrite any existing good artifact. Use `--fail` for the download but additionally require HTTP 200 and exact content.

```bash
# B: independent artifact oracle and download
ART_ORACLE=$(mktemp -d "$LAB_DIR/oracle.XXXXXXXX") || exit 1
printf 'id,value\n1,5\n' > "$ART_ORACLE/expected.csv"
wc -c "$ART_ORACLE/expected.csv"
(cd "$ART_ORACLE" && sha256sum expected.csv > expected.sha256 && sha256sum -c expected.sha256) || exit 1
http_case artifact /artifact --fail || exit 1
ART_CASE=$CASE_DIR
[[ $(cat "$ART_CASE/rc") == 0 ]] && grep -qx 'http=200' "$ART_CASE/meta" || exit 1
[[ -f "$ART_CASE/body" ]] && [[ $(wc -c < "$ART_CASE/body") == 13 ]] || exit 1
cmp "$ART_ORACLE/expected.csv" "$ART_CASE/body" || exit 1
expected_digest=$(sha256sum < "$ART_ORACLE/expected.csv") || exit 1
actual_digest=$(sha256sum < "$ART_CASE/body") || exit 1
[[ $expected_digest == "$actual_digest" ]] || exit 1
printf 'artifact byte count and digest verified: %s\n' "$actual_digest"
```

Expected byte arithmetic: `id,value` is 8 bytes, first LF is 1, `1,5` is 3, final LF is 1; total `8+1+3+1=13`. CRLF instead of LF would produce 15 bytes, so opening a text editor with platform-specific newline conversion can change the checksum. SHA-256 is a 256-bit digest, displayed as 64 hexadecimal digits. `cmp` compares exact bytes, `sha256sum` compares digest; do not use `diff` line output as the only verification of binary artifacts. Content-Type alone, file extension and HTTP 200 do not ensure the content matches the expected data. A checksum from an attacker-controlled origin is not independent authentication. If publishing into a project, first verify to a separate path, then use a reviewed atomic same-filesystem publication process that preserves the previous version; this lab does not need to publish.

Optional Wget comparison: run only on this exact local artifact, if GNU Wget supports the flags. It disables startup config, proxying and redirects for this approved loopback test, attempts one request and uses a fresh output filename. Timeout applies to individual network operations; outer timeout provides the additional whole-command limit. `-O` truncates its output path; the unique directory matters. The known fixture returns 13 bytes; Wget is not a universal response-byte limiter here.

```bash
# B: optional GNU Wget comparison
WGET_CASE=$(mktemp -d "$LAB_DIR/wget.XXXXXXXX") || exit 1
timeout -k 2s 8s wget --no-config --no-proxy --max-redirect=0 --tries=1 --timeout=3 \
    -O "$WGET_CASE/artifact.part" "$BASE/artifact" > "$WGET_CASE/stdout" 2> "$WGET_CASE/stderr"
wget_rc=$?
printf '%s\n' "$wget_rc" > "$WGET_CASE/rc"
printf 'wget_or_wrapper_exit=%s\n' "$wget_rc"
[[ $wget_rc == 0 && -f "$WGET_CASE/artifact.part" ]] || exit 1
cmp "$ART_ORACLE/expected.csv" "$WGET_CASE/artifact.part" || exit 1
cmp "$ART_CASE/body" "$WGET_CASE/artifact.part" || exit 1
printf 'Wget artifact matches independent oracle and curl download.\n'
```

No `wget -c` exercise against this fixture: it does not implement Range, validators or a stable production resource contract. For a resume exercise later use the separately authorized Range-capable fixture specified in lesson 14, verify the partial prefix and independent whole digest. No recursion, remote URLs or large downloads in this lab.

## 10. Guided activity E — timing and bounded retries

Start a fresh approved timing/retry scenario and recheck that the HTTP fixture is still yours (restart A if necessary, set BASE from its new port). Inspect cumulative time fields from a single bounded GET. Do not confuse an elapsed timestamp with duration of a standalone phase. Record units in seconds or convert consistently to milliseconds. No repeated performance benchmarks or external network claims.

```bash
# B: timing fields
http_case timing /health || exit 1
TIMING_CASE=$CASE_DIR
[[ $(cat "$TIMING_CASE/rc") == 0 ]] && grep -qx 'http=200' "$TIMING_CASE/meta" || exit 1
cat "$TIMING_CASE/meta"
```

Illustrative values only: `connect_s=0.001`, `first_byte_s=0.020`, `total_s=0.024`. TCP connected 1 ms after start; elapsed connect-to-first-byte is `(0.020-0.001)*1000 = 19 ms`; elapsed first byte to completion is `(0.024-0.020)*1000 = 4 ms`; total is 24 ms. First-byte time includes upstream application processing and network transfer, not just network latency; the difference includes multiple effects. The numeric loopback address avoids ordinary external name resolution. With HTTPS, `time_appconnect` records completion of the TLS handshake (cumulative), so subtract connect time only when appropriate for a fresh direct HTTPS connection. Reuse, proxying, redirect and failed request paths complicate interpretation. One local observation is not an SLA or a capacity benchmark.

Retry reasoning: `--connect-timeout` bounds connection establishment (including relevant name resolution/TLS stages), `--max-time` bounds each transfer attempt, `--retry-max-time` limits when retrying can continue rather than interrupting the final transfer. An outer timeout caps total command wall time. A retry increases request count and resource use; treat it as an additional attempt even if no response was delivered. The following deliberate 429 example is limited to the owned GET-only synthetic service; real 429 responses may contain Retry-After and need service-specific backoff, quotas and escalation. Do not apply this example to real paid APIs. It intentionally repeats a deterministic error once, not to recover the service.

```bash
# B: one permitted retry; requires curl >= 8.9.0 for num_retries
RETRY_CASE=$(mktemp -d "$LAB_DIR/retry.XXXXXXXX") || exit 1
timeout -k 2s 12s curl -q --noproxy '*' --proto '=http' -sS \
    --connect-timeout 2 --max-time 3 --max-filesize 4096 \
    --retry 1 --retry-delay 1 --retry-max-time 5 --fail-with-body \
    -o "$RETRY_CASE/body" \
    -w 'http=%{http_code}\nnum_retries=%{num_retries}\ntotal_s=%{time_total}\n' \
    "$BASE/limited" > "$RETRY_CASE/meta" 2> "$RETRY_CASE/error"
retry_rc=$?
printf '%s\n' "$retry_rc" > "$RETRY_CASE/rc"
printf 'retry curl_or_wrapper_exit=%s\n' "$retry_rc"
cat "$RETRY_CASE/meta"
```

Expected with supported curl: final HTTP 429, curl 22, one retry (two attempts). If curl does not support `%{num_retries}`, omit that field and mark actual retry count pending unless separately instrumented; if `--fail-with-body` unavailable, use `--fail` and expect no body. If wrapper times out, record wrapper status instead. Do not infer exact retry count merely from elapsed duration. `time_total` is the reported transfer timing, not a guaranteed command wall clock including retry waits. Curl writes body to a named file so it can handle previous partial output; do not append multiple failed attempts to an existing artifact. No automatic `--retry-all-errors` or retry on POST. A repeatable 429 is a controlled observation, not evidence that actual quota is depleted. Report the policy, result and what remains unknown.

Example arithmetic: if 4 requests each cost 1 hypothetical credit and each is retried once, there can be 8 attempts and up to 8 credits if charged per attempt, twice the original maximum. With one initial attempt and one retry at 3 s each plus an illustrative 1 s wait, expected planned upper transfer-plus-wait duration is 7 s, subject to actual behavior and the separate 12 s deadline. A server's Retry-After or startup cost may change the elapsed time. All examples use synthetic data; there are no actual costs.

## 11. Guided activity F — controlled response timeout

Stop the HTTP fixture in A, verify it disappeared using `ss -H -ltn "sport = :$PORT"`, then start this separate one-shot delay fixture. It is the supplied delayed server from Lab 02, not a network impairment. Save as `delay_api.py` in the fresh workspace. No active readiness probe: it accepts one request only. Verify binding with `ss` and owned process before the one allowed request.

```python
import http.server
import time

class Delayed(http.server.BaseHTTPRequestHandler):
    def log_message(self, *args):
        pass

    def do_GET(self):
        time.sleep(3)
        body = b'{"status":"ok"}'
        try:
            self.send_response(200)
            self.send_header("Content-Type", "application/json")
            self.send_header("Content-Length", str(len(body)))
            self.end_headers()
            self.wfile.write(body)
        except (BrokenPipeError, ConnectionResetError):
            print("Client disconnected before delayed response", flush=True)

with http.server.HTTPServer(("127.0.0.1", 0), Delayed) as server:
    server.timeout = 20
    print(server.server_port, flush=True)
    server.handle_request()
```

```bash
# A: start delayed HTTP fixture
timeout -k 2s 30s python3 delay_api.py
```

```bash
# B: enter newly printed port
read -r -p 'Verified delayed fixture port: ' DELAY_PORT
[[ $DELAY_PORT =~ ^[1-9][0-9]{0,4}$ ]] && (( DELAY_PORT >= 1024 && DELAY_PORT <= 65535 )) || exit 1
ss -ltnp "sport = :$DELAY_PORT"
```

After verifying ownership and exact loopback binding, perform one GET (no retry):

```bash
# B: controlled application timeout
DELAY_CASE=$(mktemp -d "$LAB_DIR/delay.XXXXXXXX") || exit 1
timeout -k 2s 5s curl -q --noproxy '*' --proto '=http' -sS \
    --connect-timeout 2 --max-time 1 --max-filesize 4096 \
    -o "$DELAY_CASE/body" -w 'http=%{http_code}\nconnect_s=%{time_connect}\ntotal_s=%{time_total}\n' \
    "http://127.0.0.1:$DELAY_PORT/health" > "$DELAY_CASE/meta" 2> "$DELAY_CASE/error"
delay_rc=$?
printf '%s\n' "$delay_rc" > "$DELAY_CASE/rc"
printf 'delay curl_or_wrapper_exit=%s\n' "$delay_rc"
cat "$DELAY_CASE/meta"
```

Expected curl 28, HTTP indicator 000 (not an HTTP status), successful connection time field and total around 1 s because the fixture delays 3 s before responding. If curl 7 occurs instead, the listener may not be running; that is a different outcome. Wait for the fixture to finish or stop only its own foreground process. Verify its listener disappeared. The deliberately delayed response supplies a known cause for this scenario; a timeout elsewhere could happen in DNS, TCP, TLS, proxy or application processing. Do not alter network settings to manufacture an error. Stop if timing or ownership is unexpected. A failed transfer with partially received content is not accepted merely because some headers exist.

## 12. Guided activity G — establish the HTTPS trust boundary

Start a separate TLS phase after all plain HTTP fixtures have stopped. TLS protects data in transit and authenticates the server when trust, service identity and certificate policy are checked. In ordinary HTTPS a trusted root anchors a path from a leaf certificate through intermediate(s), which may be sent by the server; the root is often not sent. The lab deliberately uses a directly trusted self-signed certificate instead of a real intermediate CA chain. That demonstrates verification mechanics but does not exercise multi-intermediate path building, revocation, mutual TLS, production certificate lifecycle or renewal. Never transfer this key to another environment.

```text
lab.test URL (expected identity)
   | explicit local DNS mapping to 127.0.0.1
   | TCP connection to actual TLS port
   | ClientHello / SNI lab.test
   | presented certificate with DNS SAN lab.test
   | client checks trust, validity, service identity
   | encrypted application request and response
   +-- only then evaluate exact HTTP and JSON contract
```

SNI helps server certificate selection; it does not itself verify the name. A certificate may be readable and still untrusted, expired or issued for a different service. `-showcerts` displays certificates sent by the server, not an assertion that the list forms a verified path. `-verify_return_error` is important because s_client by default can continue after printing verification errors. Correct local clock matters for certificate validity; do not change system time to force a pass. The synthetic key is unencrypted at rest solely for this short-lived disposable nonproduction experiment. Never publish the private key, paste it into a console, add it to a repo or reuse it. Delete it after the fixture stops; normal filesystem deletion is not secure physical erasure.

In A generate a fresh directory and copy the exact mock. Check `openssl req -help` for `-addext` and `-nodes` (modern `-noenc` equivalent). Only the fixture certificate is trusted for individual commands; do not add to system trust. `openssl req` creates a test self-signed certificate with a SAN, valid for one day. `RSA:2048` is a fixture choice, not a general production cryptographic policy recommendation.

```bash
# A: TLS setup, fresh private directory
TLS_DIR=$(mktemp -d "$LAB_DIR/tls.XXXXXXXX") || exit 1
cp -- "$LAB_DIR/mock_api.py" "$TLS_DIR/mock_api.py" || exit 1
cd "$TLS_DIR" || exit 1
umask 077
openssl req -x509 -newkey rsa:2048 -nodes -days 1 -subj /CN=lab.test \
    -addext 'subjectAltName=DNS:lab.test' -keyout key.pem -out cert.pem || exit 1
stat -c '%n uid=%u mode=%a' key.pem cert.pem
[[ $(stat -c %a key.pem) == 600 && -O key.pem && ! -L key.pem ]] || exit 1
printf 'TLS directory (private): %s\n' "$TLS_DIR"
```

Expected key mode 600, certificate private by umask (certificate itself is public information in ordinary TLS, but keep this workspace private). Verify the actual clock, certificate date and intended name independently before connecting. In A launch the TLS mock:

```bash
# A: TLS start
timeout -k 2s 180s python3 mock_api.py --tls
```

In B set `TLS_DIR` to the actual A directory privately, and enter the actual new printed port. Check modes and ownership, inspect the precise listener. Do not reuse HTTP port or certificate from another run. Keep all diagnostic files under private workspace. You may execute the TLS phase in a new dedicated B shell after admission.

```bash
# B: TLS target selection
read -r -p 'Verified TLS directory: ' TLS_DIR
[[ -d "$TLS_DIR" && -O "$TLS_DIR" && ! -L "$TLS_DIR" ]] || exit 1
cd "$TLS_DIR" || exit 1
[[ -f cert.pem && -O cert.pem && ! -L cert.pem ]] || exit 1
read -r -p 'Actual TLS fixture port: ' TLS_PORT
[[ $TLS_PORT =~ ^[1-9][0-9]{0,4}$ ]] && (( TLS_PORT >= 1024 && TLS_PORT <= 65535 )) || exit 1
ss -ltnp "sport = :$TLS_PORT"
```

## 13. Guided activity H — strict OpenSSL verification and curl HTTPS tests

Inspect the locally generated certificate (no private key content is needed):

```bash
# B: offline certificate inspection and name/path check
openssl x509 -in cert.pem -noout -subject -issuer -dates -ext subjectAltName -fingerprint -sha256
openssl verify -CAfile cert.pem -verify_hostname lab.test cert.pem
printf 'Offline verify exit=%s\n' "$?"
```

Expected subject/issuer identify `lab.test`, SAN contains `DNS:lab.test`, validity brackets current UTC time, and offline verification reports OK when policy allows direct trust. This is not proof the running service actually presents that certificate. Record the public fingerprint privately for comparison if desired, not any private key bytes. Actual date and fingerprint change across runs.

After verifying TLS listener ownership, make a strict diagnostic handshake. The explicit connect address is loopback; `-servername` sends SNI and `-verify_hostname` supplies the expected identity separately. `-CAfile` supplies the lab trust anchor. The external timeout is needed because s_client is an interactive diagnostic tool and might otherwise wait for input. Save the synthetic output privately; diagnostic output may contain session material, so never publish it. Do not enable session-key logging. `</dev/null` ends stdin; do not use `-ign_eof` here.

```bash
# B: s_client strict handshake
SSL_CASE=$(mktemp -d "$LAB_DIR/s-client.XXXXXXXX") || exit 1
timeout -k 2s 8s openssl s_client -connect "127.0.0.1:$TLS_PORT" \
    -servername lab.test -verify_hostname lab.test -verify_return_error \
    -CAfile cert.pem </dev/null > "$SSL_CASE/out" 2> "$SSL_CASE/error"
ssl_rc=$?
printf '%s\n' "$ssl_rc" > "$SSL_CASE/rc"
printf 's_client_or_wrapper_exit=%s\n' "$ssl_rc"
grep -E 'Verification:|Verify return code:|^New,|^Protocol' "$SSL_CASE/out" || :
```

Expected strict verification OK, commonly return code 0, and a successful command exit. Some versions label output differently; inspect only safe relevant lines. An EOF/close-notify or timeout error is not a pass solely because verification printed OK; record both status and interpretation. Verify live leaf fingerprint independently from the public certificate displayed in the handshake (extract the first PEM certificate only into a fresh private file):

```bash
# B: compare live public certificate to known certificate
[[ $(cat "$SSL_CASE/rc") == 0 ]] || exit 1
awk '/-----BEGIN CERTIFICATE-----/{emit=1} emit{print} /-----END CERTIFICATE-----/{exit}' \
    "$SSL_CASE/out" > "$SSL_CASE/leaf.pem"
local_fp=$(openssl x509 -in cert.pem -noout -fingerprint -sha256) || exit 1
peer_fp=$(openssl x509 -in "$SSL_CASE/leaf.pem" -noout -fingerprint -sha256) || exit 1
[[ $local_fp == "$peer_fp" ]] || exit 1
printf 'Presented leaf fingerprint matches the independent lab certificate.\n'
```

If the installed version does not print a PEM leaf by default, mark this comparison pending or use a reviewed `-showcerts` invocation with the same strict verification flags and one additional connection within budget. Do not confuse equality of fingerprint with trust chain verification: both are checked separately in this exercise. The server may log a benign disconnect because s_client opens TLS but sends no HTTP request. It is a handshake test, not an application health check.

Now perform three independent HTTPS cases, each with a fresh private evidence directory. Use `--resolve` with both lab names so the requests do not require external DNS. The helper is for these two exact synthetic hosts and fixed `/health` path only; it accepts the indicated trust selection and no arbitrary URL or flags. `--proto '=https'` prohibits other URL protocols. No redirect following or disabling verification. Confirm the disposable certificate is not already in any global trust bundle, and check whether CA override variables are set without printing values. For the omitted-CA case the normal configured trust must not already include this brand-new certificate. If an unexpected trust configuration exists, stop and consult the lab administrator; do not change global settings to force a failure.

```bash
# B: inspect presence of trust overrides only
for name in CURL_CA_BUNDLE SSL_CERT_FILE SSL_CERT_DIR; do
    if [[ -v $name ]]; then printf '%s is set; review trust scope privately\n' "$name"; fi
done
```

```bash
# B: HTTPS helper
https_case() {
    local label=$1 name=$2 trust=$3 rc
    local -a ca=()
    [[ $label =~ ^[a-z][a-z0-9-]*$ ]] || return 2
    [[ $name == lab.test || $name == other.test ]] || return 2
    [[ ${TLS_PORT:-} =~ ^[1-9][0-9]{0,4}$ ]] && (( TLS_PORT >= 1024 && TLS_PORT <= 65535 )) || return 2
    [[ -f "$TLS_DIR/cert.pem" && -O "$TLS_DIR/cert.pem" ]] || return 2
    case $trust in
        lab) ca=(--cacert "$TLS_DIR/cert.pem") ;;
        default) ca=() ;;
        *) return 2 ;;
    esac
    CASE_DIR=$(mktemp -d "$LAB_DIR/$label.XXXXXXXX") || return 2
    timeout -k 2s 8s curl -q --noproxy '*' --proto '=https' -sS \
        --connect-timeout 2 --max-time 4 --max-filesize 4096 \
        "${ca[@]}" --resolve "$name:$TLS_PORT:127.0.0.1" \
        -D "$CASE_DIR/headers" -o "$CASE_DIR/body" \
        -w 'http=%{http_code}\nconnect_s=%{time_connect}\ntls_complete_s=%{time_appconnect}\nfirst_byte_s=%{time_starttransfer}\ntotal_s=%{time_total}\n' \
        "https://$name:$TLS_PORT/health" > "$CASE_DIR/meta" 2> "$CASE_DIR/error"
    rc=$?
    printf '%s\n' "$rc" > "$CASE_DIR/rc"
    printf 'case=%s curl_or_wrapper_exit=%s\n' "$label" "$rc"
    cat "$CASE_DIR/meta"
}
```

```bash
# B: trusted hostname success
https_case tls-good lab.test lab || exit 1
TLS_GOOD=$CASE_DIR
[[ $(cat "$TLS_GOOD/rc") == 0 ]] && grep -qx 'http=200' "$TLS_GOOD/meta" || exit 1
[[ -f "$TLS_GOOD/body" ]] && (( $(wc -c < "$TLS_GOOD/body") <= 4096 )) || exit 1
timeout -k 1s 2s jq -es 'length == 1 and .[0] == {status:"ok",request_id:"lab-01"}' "$TLS_GOOD/body"
printf 'HTTPS exact contract exit=%s\n' "$?"
```

```bash
# B: two distinct negative verification cases
https_case tls-wrong-name other.test lab || exit 1
TLS_WRONG=$CASE_DIR
https_case tls-untrusted lab.test default || exit 1
TLS_UNTRUSTED=$CASE_DIR
```

| Case | Trust selection | Expected name | Expected observation |
|---|---|---|---|
| tls-good | explicit lab cert | lab.test | verified connection, HTTP 200, exact JSON object |
| tls-wrong-name | same lab cert | other.test | name verification fails, commonly curl 60, HTTP indicator 000 |
| tls-untrusted | default trust, no lab CA option | lab.test | untrusted self-signed certificate, commonly curl 60, HTTP indicator 000 |

Inspect the actual `rc`, `meta`, and safe error category privately; do not assert failure reason from numeric code alone. A connection refusal or deadline is not proof of a certificate validation failure. If either negative case succeeds, stop: check which endpoint, expected name and trust configuration were actually used, and mark unresolved rather than disabling verification. Curl backend wording and code can vary; do not force the expected outcome by editing the trust store. The two failures have the same high-level error category but different causes; use the observed diagnostic reason, correct positive baseline and offline name/path information to distinguish them. No HTTPS request should follow a failed TLS verification. Any HTTP indicator 000 is not a real HTTP response. This phase uses four connections (one strict handshake plus three curl cases), or five if optional PEM retrieval is required.

Compare cumulative timings of trusted HTTPS with the plain GET only as a controlled observation, not as a conclusion that TLS adds a fixed latency. For illustrative fresh direct HTTPS `time_connect=0.002`, `time_appconnect=0.009`, `time_starttransfer=0.013`, `time_total=0.014` seconds: estimated interval from connection to handshake completion = 7 ms; interval from handshake completion to first byte = 4 ms; remainder = 1 ms. Actual values differ by backend, protocol and scheduling. A failed handshake may leave a zero completion field; do not calculate a completed handshake duration from a failed run.

## 14. Guided activity I — proxy and credential reasoning (no proxy traffic)

A direct connection and an authorized proxy-mediated connection may have different DNS resolution, connectivity, timing, trust and authentication boundaries. HTTPS via an HTTP proxy often uses CONNECT for a tunnel, after which the client negotiates TLS to the origin (or a separately authorized inspecting proxy). A proxy may have its own authentication and certificate trust requirements. Do not try to defeat an organizational proxy, inspect other users' traffic or install an unknown CA to solve an error.

```text
Approved direct loopback:
  client -----------------> owned local mock

Conceptual production path:
  client -> authorized proxy -> authorized destination
             | routing / policy / CONNECT where applicable
             + separate authentication and possibly trust policy
```

Review only whether the relevant environment variables are present; their values might contain credentials or private infrastructure information. Curl honors lowercase `http_proxy` rather than uppercase `HTTP_PROXY`; other names and precedence vary. `NO_PROXY` entries and CIDR matching depend on tool/version. The following check sends no traffic. Do not export fake proxy values and then run a command accidentally against an unintended host. The explicit no-proxy option in this lab exists to keep the known owned loopback request local, not bypass a required policy.

```bash
# B: presence only; no proxy network activity
for name in http_proxy https_proxy all_proxy no_proxy HTTP_PROXY HTTPS_PROXY ALL_PROXY NO_PROXY; do
    if [[ -v $name ]]; then printf '%s is set\n' "$name"; else printf '%s is unset\n' "$name"; fi
done
```

For real service access, use approved short-lived credential injection, secret stores or restricted config files under organizational policy. Tokens in URLs, command-line arguments, history, env dumps, verbose traces or raw response headers can leak. Files mode 600 restrict other ordinary users but do not prevent the owning account, privileged actors, backups or monitoring systems from accessing them. Do not print Authorization, Proxy-Authorization, cookies, Set-Cookie, keys or sensitive data. The lab does not require any token, even a fake bearer value. For your diagram, label `Authorization: [REDACTED]` as hypothetical; do not send it. Keep actual fixture diagnostic artifacts private; share only allowlisted fields, synthetic error categories and verified summaries. No real credentials, proxy access or API billing is tested.

## 15. Troubleshooting and conceptual fallback

First classify the failed layer, then design the smallest authorized test that discriminates between hypotheses. Do not restart a service, change firewall rules, disable certificate verification, alter DNS or retry repeatedly as a diagnostic reflex.

| Observation | Supported inference | Next bounded diagnostic |
|---|---|---|
| curl 7, HTTP 000 | Connection could not be established | Verify fixture process, namespace, actual port and listener |
| curl 28, HTTP 000 | Transfer exceeded deadline | Compare connection and handshake timing fields with fixture state; do not assume congestion |
| curl 0, HTTP 401 | Received synthetic authentication-category response | Inspect contract and safe auth metadata; no real token test |
| curl 0, HTTP 429 | Received synthetic rate-limit response | Check documented retry policy; no uncontrolled retries |
| curl 22, HTTP 404 | Fail option classified HTTP error | Compare default policy, path, and body retention |
| curl 0, HTTP 200, jq fails | Transfer and HTTP succeeded, JSON/body contract did not | Validate size, syntax, document count and semantics |
| curl 60 with name diagnostic | Peer identity check failed | Compare URL hostname, SAN, SNI and known certificate |
| curl 60 with self-signed diagnostic | Trust validation failed | Check scoped CA selection; never bypass verification |
| download exit 0, cmp fails | Received bytes differ from oracle | Inspect content type/length and independent trusted expected bytes |
| wrapper 124 | External deadline expired | Record wrapper result; inspect whether child exited and clean up |

If a required capability is unavailable, use the following supplied **simulated** records to practice categorization. They are not measurements, not proof of real authentication or TLS enforcement, and must never appear in evidence marked actual. Predict interpretation and next test yourself before consulting the table above.

```text
SIMULATED: GET /missing default: curl=0 http=404
SIMULATED: GET /broken: curl=0 http=200 body=not JSON
SIMULATED: GET /limited: curl=0 http=429
SIMULATED: TLS positive: curl=0 http=200 name=lab.test trust=explicit-lab
SIMULATED: TLS negative: curl=60 http=000 category=hostname mismatch
SIMULATED: TLS negative: curl=60 http=000 category=untrusted certificate
SIMULATED: delay: curl=28 http=000 connect_s=0.001 total_s=1.002
```

If jq is unavailable, manual inspection alone does not meet the exact parsing gate; defer live JSON validation. If OpenSSL or local HTTPS cannot be executed, draw the trust path and classify the simulated TLS errors but mark the live TLS gate pending. If wget is unavailable, the exact curl download remains mandatory; optional comparison is pending. WSL/container port visibility and certificate stores may differ; verify platform-specific behavior rather than assuming identical options. If GNU timeout is absent and no equivalent approved external deadline exists, do not run unbounded processes. Real deployment evidence requires authorized endpoint-specific tests and goes beyond this lab.

## 16. Independent activities — attempt without solutions

Perform independent practice only after completing the guided activities. Start a new workspace/fixture phase as needed, predict outcomes before execution and record the actual command, exit status, HTTP indicator, body predicate and evidence classification. Use the same fixed fixture or a different instructor-approved synthetic fixture, not an external site. Apply the same attempt limits, verified binding and cleanup. Do not copy the guided matrix as if it were independent execution. No complete solutions are provided.

1. Compare GET and HEAD on an approved endpoint other than `/health`; explain which headers should remain comparable, how the response body differs and whether the result establishes readiness.
2. Build a query containing whitespace, an ampersand and a literal plus sign. Demonstrate that the decoded response preserves the original value. Explain shell quoting versus URI encoding.
3. Construct a small JSON object with a nested field, a boolean and an integer, send it once to `/echo`, and verify semantic equality without relying on display formatting. Explain why retrying an ambiguous POST is unsafe.
4. Diagnose three independent conditions: a 429, a verified certificate failure and a 200 with malformed JSON. For each, report the actual evidence layer, whether a retry is justified, what is unknown and one safe next action.
5. Obtain a new copy of `/artifact` and independently validate exact bytes and digest. Create a separate intentionally modified synthetic copy (never alter the good artifact), then show that integrity validation rejects it. Preserve the original.
6. Use one bounded request to record connect, first-byte and total times and convert to milliseconds. Repeat once only under identical conditions if needed; explain why a local difference does not prove a network bottleneck. Design a bounded GET retry policy on paper, including worst-case attempt count.
7. Generate a fresh disposable test certificate in a new directory, establish a separate HTTPS baseline and conduct distinct wrong-name and omitted-trust negative tests. Explain trust versus service identity, and prove cleanup. Do not reuse the first key.
8. Draw the direct and proxy-mediated request paths for an imagined private AI API. Identify where name resolution, TLS trust, status handling and credential redaction may occur. No proxy traffic, real endpoints or keys are required.

Reasoning review: Why might 200 with `Content-Type: application/json` still fail parsing? Why is a certificate fingerprint match insufficient as a general PKI policy? What distinguishes curl transfer status, HTTP status and business outcome? Why might total command time exceed `--retry-max-time`? When does the independent SHA-256 oracle establish consistency but not authenticity? Explain these in your own words; do not memorize status tables without connecting them to observations.

## 17. Deliverable and independent evidence verification

Produce **`http-tls-matrix.md`** in a fresh private evidence directory under LAB_DIR. This is your lab deliverable, not another curriculum file. Include UTC timestamp, environment alias, ordinary-user admission, exact tool versions, annotated topology, approved targets and deadlines, prediction, redacted command, expected result, actual result (or pending), curl/wrapper code, HTTP indicator, body predicate, relevant timing units, certificate verification outcome, independent verification method, interpretation, unknowns and cleanup. Keep actual/simulated/documented/pending clearly distinct. Do not publish raw headers, bodies from real APIs, TLS private keys, secret environment values or system identifiers. Include only synthetic allowlisted observations.

Suggested evidence table (fill from your own execution):

| Case | Evidence kind | Expected | Actual curl/wrapper | HTTP | Body or trust predicate | Interpretation/limitation |
|---|---|---|---|---|---|---|
| GET and HEAD | pending | | | | | |
| Default/fail policy | pending | | | | | |
| Encoded query | pending | | | | | |
| JSON POST | pending | | | | | |
| Artifact oracle | pending | | | | | |
| Timing/retry | pending | | | | | |
| Controlled timeout | pending | | | | | |
| Strict TLS handshake | pending | | | | | |
| HTTPS positive and two negatives | pending | | | | | |
| Independent variant | pending | | | | | |

For independent verification, compare saved observations against original expectations, re-run the jq predicates against saved synthetic bodies when applicable (without a new network request), recalculate timing differences, compare the original local oracle using `cmp` and `sha256sum`, check public certificate fingerprint and actual verification outcomes separately, and have another learner or reviewer reproduce at least one successful and one negative scenario from a fresh state. Record both discrepancies and resolved corrections, not only successes. A second local copy from the same source is not independent provenance; a checksum manifest created after falsification does not certify truth. For the matrix itself, create a checksum after completion; a new manifest on revision must be created in a new evidence directory, not silently replace previous evidence. No private keys are included.

```bash
# B: create evidence directory and print its path; write matrix with editor before next block
EVIDENCE_DIR=$(mktemp -d "$LAB_DIR/evidence.XXXXXXXX") || exit 1
printf 'Evidence directory: %s\n' "$EVIDENCE_DIR"
```

```bash
# B: after authoring the sanitized matrix and completing cleanup record
(
    cd "$EVIDENCE_DIR" || exit 1
    [[ -f http-tls-matrix.md && ! -L http-tls-matrix.md ]] || exit 1
    set -o noclobber
    sha256sum http-tls-matrix.md > SHA256SUMS || exit 1
    sha256sum -c SHA256SUMS
)
printf 'Evidence manifest verification exit=%s\n' "$?"
```

Record the checksum verification status. If verification fails, do not claim acceptance. Do not copy raw fixture directories or keys into evidence. Use `cmp` or an independently computed digest on the known artifact, not just a hash of the written report. If revising the matrix after manifest creation, produce a new version and new manifest in a fresh directory. Preserve only approved synthetic summaries in the final learner evidence bundle.

## 18. Cleanup, rollback, recovery and portability

Stop each exact foreground fixture in A with Ctrl-C or wait for its deadline. A stopped process is not inferred from an error response; verify the original port no longer has the owned listener with `ss -H -ltn "sport = :$PORT"` (substitute actual variables for TLS and delay). If an unrelated listener has reused the port, do not terminate it; verify process identity and record that observation. If a process did not stop normally, escalate in the authorized lab and use the preplanned recovery path; never kill unrelated processes, reset networking or change firewall/trust configuration. No persistent system state changes are necessary, so rollback is limited to own temporary files/processes. A VM snapshot is not required for this ordinary-user activity, but recoverable isolated environment and owner approval are prerequisites.

After the TLS fixture has stopped and all certificate comparisons have finished, delete only the known disposable key and certificate in the verified TLS directory. Do not delete a general key directory, user's SSH material or real trust anchor. Review path and owner explicitly before executing. Do not run the block if TLS_DIR is missing, points outside LAB_DIR, is a symlink or is not your exact created directory. File cleanup does not remove traces from backups or guarantee physical erasure; never use real secret material here.

```bash
# B: run only after owned TLS fixture is confirmed stopped
[[ -n ${TLS_DIR:-} && -n ${LAB_DIR:-} && -O "$TLS_DIR" && ! -L "$TLS_DIR" ]] || exit 1
[[ $TLS_DIR == "$LAB_DIR"/tls.* && ${TLS_DIR#"$LAB_DIR"/} != */* ]] || exit 1
[[ -f "$TLS_DIR/key.pem" && -O "$TLS_DIR/key.pem" && ! -L "$TLS_DIR/key.pem" ]] || exit 1
[[ -f "$TLS_DIR/cert.pem" && -O "$TLS_DIR/cert.pem" && ! -L "$TLS_DIR/cert.pem" ]] || exit 1
rm -- "$TLS_DIR/key.pem" "$TLS_DIR/cert.pem" || exit 1
[[ ! -e "$TLS_DIR/key.pem" && ! -L "$TLS_DIR/key.pem" && ! -e "$TLS_DIR/cert.pem" && ! -L "$TLS_DIR/cert.pem" ]] || exit 1
printf 'Disposable TLS key and certificate removed.\n'
```

Remove the copied public leaf and raw handshake output after extracting allowed evidence, and other temporary synthetic outputs after verification. Review each specific path before removal; do not use broad recursive deletion on a variable or wildcard. Keep only sanitized `http-tls-matrix.md` and its manifest, plus approved minimal supporting evidence if required. Verify no fixture listeners remain and no global CA, proxy, firewall, route, DNS or service changes were made. Complete the cleanup record before hashing the matrix. Unavailable tools or abnormal failures require explicit pending/blocked evidence; they are not learner failures solely because of environment, but cannot count as live passes. If no trusted TLS implementation is available, do not fall back to insecure HTTPS. If time or permissions are limited, complete allowed work and defer the missing gates.

## 19. Acceptance criteria and next learning step

A lab reviewer must be able to reproduce the safe scope and distinguish actual observations from illustrative outputs. Pass each applicable core practical and safety-critical gate; do not average a security violation away. An optional Wget comparison may be pending without invalidating the exact curl artifact test. A mandatory missing capability is pending, not a pass. Learner mastery requires independent work, not just reading this lab.

| Gate | Acceptance evidence |
|---|---|
| G1 Scope and admission | Authorized ordinary user, verified loopback ownership, exact dynamic ports, limits, no real secrets |
| G2 HTTP methods/headers | Actual GET and HEAD observations, header and content-length interpretation |
| G3 Status and transfer | Actual 404 default/fail contrast, 401/429 and separate codes; no real auth claims |
| G4 Query and JSON | Exact decoded value, POST semantic equality, no blind retry |
| G5 Artifact integrity | 13 bytes, independent oracle, cmp and digest agreement; modified independent copy rejected |
| G6 Timing and retry | Actual bounded timings, correct units, retry policy and result, controlled timeout interpretation |
| G7 TLS certificate | Private throwaway key mode, SAN and validity inspection, strict handshake and identity evidence |
| G8 TLS positive/negative | Verified healthy HTTPS, wrong hostname and omitted-trust failure separately explained; no bypass |
| G9 Proxy/credential awareness | Correct direct/proxy diagram, approved local exception, no real credentials or proxy traffic |
| G10 Independent reasoning | Independent different input/fixture and negative cases, hypotheses and limitations, no copied solutions |
| G11 Evidence and cleanup | Sanitized matrix, independently checked manifest, verified listener removal and lab credential cleanup |

Any unauthorized target, credential leak, global trust modification, disabled verification, fabricated evidence or disruptive host change invalidates acceptance until stopped and appropriately remediated and re-tested. Pending gates remain visible. After acceptance, carry your identity-verification reasoning to [Lab 04 — SSH key and host verification in local VMs](04-ssh-key-and-host-verification-in-local-vms.md). TLS certificate trust and SSH host-key trust are different mechanisms, but independently verifying peer identity before trusting a secure connection is a common engineering principle. Reuse the integrity evidence in Lab 05 and the HTTP/TLS diagnostic matrix in later service-health projects. Do not advance the practical mastery gate until the required observations and independent verification are recorded.
