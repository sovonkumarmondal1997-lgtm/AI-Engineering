# Linux curl: HTTP Methods, Headers and Response Codes

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/`  
**Original lesson number:** 11 · **Scheduled file:** 12/57  
**Status:** Review candidate; consult the separate review report for remaining verification requirements.  
**Suggested study time:** 3–5 active hours (instructional estimate).

## 1. Purpose, prerequisites and outcomes

A service listens on a port. Netcat connects successfully. Yet the client still cannot obtain a useful result. The server might require authentication, reject the requested operation, return an error or report that a dependency is unavailable. The TCP connection itself cannot answer these questions. HTTP defines an application-level language for requesting operations and describing responses; curl is a command-line client that can speak that language.

This lesson develops a layered diagnostic method. It does not teach implementation of production APIs, browser programming, advanced HTTP caching, certificate management or model serving. The supplied Python program is a laboratory fixture; understanding its implementation is not an admission requirement.

| Prerequisite | Reuse in this lesson |
|---|---|
| Stage 0 networking and operating systems | Protocol layers, sockets, processes, client/server model |
| Module 00 | Lab admission, authorization, local help, evidence and safe execution |
| Module 01 | Bash quoting, stdout/stderr, shell exit codes, redirection, foreground jobs |
| Module 02 | Private workspace, process ownership, safe temporary files |
| Module 03 | Text and JSON interpretation, pipeline status, exact comparison |
| SC01 lessons 01–07 and 29 | Addresses, routes, DNS, resolver and interface state |
| [Lesson 08](../SC02-Sockets-Ports-and-Connectivity-Testing/08-ss-listening-sockets-connections-and-port-inspection.md) | Listening address, port, TCP state |
| [Lesson 09](../SC02-Sockets-Ports-and-Connectivity-Testing/09-lsof-network-sockets-and-process-ownership.md) | Associate a known socket with its process |
| [Lesson 10](../SC02-Sockets-Ports-and-Connectivity-Testing/10-netcat-nc-tcp-udp-and-local-port-testing.md) | Transport success versus a correct application response |

Before starting, explain why `nc -z` cannot validate JSON, distinguish stdout from stderr, and demonstrate safe workspace creation. If you cannot, revisit the relevant earlier lesson. Read this file in order: understand, predict, execute one bounded request, inspect, compare independent evidence, explain and repeat with a new scenario.

By completion you should be able to choose an appropriate method, identify request and response fields, interpret status and exit codes independently, separate headers from content, send a small synthetic POST, diagnose an unhealthy response without blindly retrying, and record evidence without exposing sensitive information.

## 2. Client-server communication and protocol layers

A client initiates a request. A server receives it, interprets the target and method, applies relevant access controls and business logic, and returns a response. A resource is the thing identified by the request target, not necessarily a file. It may represent a health check, a dataset, a task or a model-inference operation. An API is a contract for interacting with functionality; HTTP is a protocol often used to implement that contract.

```text
Client application (curl)
    | URL -> name lookup if needed -> route and source address
    | transport establishment (TCP for this lab)
    | optional TLS for HTTPS (not used by this HTTP mock)
    | HTTP request: method + target + fields + optional content
    v
Server listener -> HTTP parser -> handler -> application/dependency
    ^
    | HTTP response: status + fields + optional content
    |
Client receives response -> checks transfer -> checks status -> checks meaning
```

This is an illustrative logical sequence, not a claim that every request creates a new connection or performs DNS again. DNS may be cached, an existing connection reused, and a proxy may choose the origin or resolve the name. HTTP/1.1 and HTTP/2 commonly operate over TCP; HTTP/2 has binary framing and multiplexed streams. HTTP/3 maps the HTTP semantics onto QUIC (over UDP). HTTPS authenticates the server under the applicable trust policy and protects traffic in transit using TLS; it does not make a faulty or unauthorized application correct. Certificate inspection belongs to Lesson 15.

HTTP is stateless in its protocol semantics: each request can be interpreted on its own terms. Applications may maintain state through cookies, tokens, databases and server-side sessions. A persistent transport connection is not a login session, and a login session is not a TCP connection.

### 2.1 Anatomy of an endpoint

Illustrative URL: `http://127.0.0.1:49152/health`. The scheme is `http`, host is `127.0.0.1`, port is `49152`, path is `/health`. This port is an example only, never a target to copy. The fixture prints its real port. Conventional default ports are 80 for HTTP and 443 for HTTPS, but neither is required. A path selects a logical target; query parameters add information; a URL fragment is normally client-side and is not sent as an HTTP request target. Detailed encoding belongs to Lesson 12.

`127.0.0.1` is the current namespace's IPv4 loopback. A server bound there is not automatically reachable from other namespaces or hosts. Local processes within the same namespace may still connect; admission and isolation are necessary even for loopback. Never confuse the example URL with permission to contact a service.

## 3. HTTP message structure

For HTTP/1.1 a textual representation of a request is shown below (illustrative, not wire capture). Lines end with CRLF on the wire. The empty line separates the header section from any following content.

```http
GET /health HTTP/1.1
Host: 127.0.0.1:49152
Accept: application/json
User-Agent: example-client/1

```

The start line contains a method, target and protocol version. `Host` identifies the intended authority, which can matter even when multiple names resolve to one IP. The request headers carry metadata and instructions. HTTP field names are case-insensitive; field values have their own syntax and may be case-sensitive. The body is optional, depending on method, message framing and the application contract.

Illustrative response (the mock's actual server version and date may differ):

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 38

{"status":"ok","request_id":"demo-01"}
```

The exact compact example body above is 38 bytes (no trailing newline). Do not copy that header length for a different representation. If a server instead declared 40 and sent only 38 before closing, the length-delimited response would be incomplete. This is a hypothetical failure scenario, not an executed malformed-message test. In HTTP/1.x status line includes a version and three-digit code, and may include a reason phrase. Numeric status is authoritative for protocol semantics, not the wording. HTTP/2 and HTTP/3 encode this metadata differently; curl presents it in a readable form, not necessarily the literal network bytes.

### 3.1 Framing and content boundaries

`Content-Length` counts octets, not characters, tokens, packets or header bytes. In an ordinary length-delimited response it describes content size; HEAD may carry the length a GET would have returned while transmitting no body. Responses such as 204 and 304 have no message content. HTTP/1.1 can also use chunked transfer coding; curl normally decodes transfer framing. A connection close can delimit some responses. Do not manually construct contradictory length/framing headers. Curl's ordinary data options and server library should handle framing. A complete content transfer is different from a valid data schema or correct operation.

## 4. Methods: choose the operation before choosing flags

| Method | Typical intent | Safe semantics? | Idempotent semantics? | Example (conceptual) |
|---|---|---|---|---|
| GET | Retrieve representation | Yes | Yes | Read `/health` |
| HEAD | Retrieve metadata without response content | Yes | Yes | Inspect `/artifact` metadata |
| POST | Submit data for resource-specific processing | No | Not guaranteed | Submit a job |
| PUT | Create/replace state at a specified target | No | Yes | Replace a synthetic resource |
| PATCH | Apply a partial modification | No | Not guaranteed | Modify a single setting |
| DELETE | Remove association of target with current functionality | No | Yes | Remove a test resource |
| OPTIONS | Discover communication options | Yes | Yes | Inspect allowed capabilities |

**Safe** refers to requested semantics, not permission, cost, harmlessness, absence of logging or guaranteed correct server implementation. Even GET can trigger expensive computation or consume a request quota. **Idempotent** means the intended effect of repeated identical requests is equivalent to one request. It does not guarantee identical status codes, body, logs or charges. A DELETE might return 204 once and 404 later while the target remains absent. Repeating a POST that creates jobs might create multiple jobs. PATCH can be designed to be idempotent, but the method alone does not promise that. A real PUT may require a complete representation, not just changed fields. Consult the API contract and authorization before operating.

A synthetic application example: an imaginary `/jobs/42` has priority 2 and state `queued`. GET reads it, HEAD inspects metadata, PUT replaces its defined representation, PATCH might set priority to 3, DELETE removes access to that resource. A POST to `/jobs` might create another job. None of those example job targets exists in the supplied fixture. Do not send these imagined state-changing requests to a real server. This lesson executes only mock GET, HEAD and a fixed small POST to `/echo`; PUT/PATCH/DELETE are paper exercises. The mock has no job state, actual user data or inference implementation.

### 4.1 HEAD is not GET with output discarded

`curl -I` selects HEAD behavior: curl expects headers without a response body. `curl -o /dev/null` still performs the request (GET if no other method selection) and discards output locally; the body may have been transmitted. `curl -X HEAD` changes the method string but does not necessarily change curl's transfer handling. Use `-I` for HEAD. Servers may respond differently to HEAD; verify the server contract. A HEAD 200 is not proof of functional GET success.

## 5. Request and response fields

| Field | Typical direction | Meaning and caution |
|---|---|---|
| Host | Request | Intended HTTP/1.1 authority; generated by curl from URL |
| Accept | Request | Desired response media types; server may negotiate or reject |
| Content-Type | Either | Media type of the associated content; not proof of schema or safety |
| Content-Length | Either | Content size in octets under applicable framing rules |
| User-Agent | Request | Client identification; not a credential |
| Authorization | Request | Credentials or authentication material; never log real values |
| WWW-Authenticate | Response | Authentication challenge; required for a standards-conforming 401 |
| Location | Response | URI reference for redirect or created resource, depending on code |
| Retry-After | Response | Suggested delay or HTTP date in applicable responses; not permission to retry |
| Cache-Control | Either | Cache directives; does not guarantee application freshness |
| ETag | Response | Representation validator; not necessarily a cryptographic digest |
| Date | Response | Message origination time; not a guarantee of clock synchronization |
| Set-Cookie | Response | Cookie instructions; may include session secrets |
| X-Request-ID | Either (convention) | Application-defined correlation identifier; not a universal HTTP requirement |

`Accept: application/json` expresses a preference for JSON; `Content-Type: application/json` describes a message's content as JSON. Neither establishes valid JSON. A server may send a malformed response or an HTML error page with an inappropriate media type. Validate content independently. Later Lessons 12 and 34 cover serialization and semantic JSON checks using jq.

Never add real bearer tokens, session cookies or passwords to this lab. Header lines can be sensitive even if the body is harmless. Curl verbose diagnostics can expose outgoing fields, incoming cookies and identifying addresses. Read only your synthetic fixture traffic; do not record full verbose logs from a real API.

## 6. HTTP response codes

HTTP status is a protocol outcome chosen by the responding component. That component may be an origin, cache, gateway or intermediary. Use the code to select a hypothesis and next check, not to assert a root cause from a number alone.

| Class | General meaning | Example |
|---|---|---|
| 1xx | Informational; further processing/response may follow | 100 Continue |
| 2xx | Successful according to method semantics | 200 OK |
| 3xx | Redirection or other resource-selection/cache handling | 302 Found; 304 Not Modified |
| 4xx | Request cannot be fulfilled as submitted | 400, 401, 403, 404, 429 |
| 5xx | Server or upstream processing failure | 500, 502, 503, 504 |

| Code | Interpret it as | Next safe question |
|---|---|---|
| 200 | Request succeeded at HTTP layer | Is the returned representation actually correct? |
| 201 | Resource created | Does the returned identifier refer to the intended object? |
| 202 | Request accepted, processing not necessarily complete | How does the API specify status checking? |
| 204 | Successful without response content | Did the intended state actually change? |
| 206 | Partial content | Is this expected range behavior? |
| 301 / 308 | Permanent redirect | Is the new destination trusted and authorized? |
| 302 / 307 | Temporary redirect | Is following it permitted? |
| 303 | Retrieve another resource as a separate retrieval | Is that destination within scope? |
| 304 | Conditional retrieval can reuse cached representation | Is the cache validator and representation correct? |
| 400 | Invalid request as interpreted by server | Method, headers, body, syntax or API contract? |
| 401 | Missing or unacceptable authentication credentials | Is an approved authentication method required? |
| 403 | Server refuses the request | Is the account authorized for this action? |
| 404 | Target not found or existence not disclosed | Is the route/resource correct and access allowed? |
| 405 | Method not supported by this target | Check Allow field and contract |
| 409 | Conflict with resource state | Is there a version or state conflict? |
| 413 | Content too large | Does the request meet documented size limits? |
| 415 | Unsupported media type | Is content encoded and labeled correctly? |
| 422 | Content understood but instructions cannot be processed | Are semantic fields valid? |
| 429 | Too many requests | Check quota/rate policy and optional Retry-After |
| 500 | Unexpected server error | Collect scoped request ID, escalate with evidence |
| 502 | Gateway received an invalid upstream response | Which upstream dependency is implicated? |
| 503 | Service currently unable to handle request | Read readiness/maintenance evidence |
| 504 | Gateway did not receive timely upstream response | Which dependency or time budget is involved? |

A status 429 is not proof of a particular billing plan, and 503 does not prove overload. A 200 response may contain an application-level failure or degraded status. A 202 does not guarantee eventual completion. A 404 response may intentionally conceal a protected resource. Do not brute-force alternate credentials or paths. The synthetic `/unauthorized` response illustrates 401 semantics only: it lacks the required WWW-Authenticate challenge and is not a complete standards-conforming authentication exchange. `/limited` contains no real rate limiter or billing logic. `/error` contains no real failing dependency.

## 7. curl: syntax, streams and exit status

Curl is a command-line data-transfer program supporting several protocols; libcurl is its underlying library. It reads options and a URL, establishes the applicable connection, sends a request, receives a response, and writes output to chosen destinations. Use explicit HTTP schemes. Shell quoting is processed before curl sees the arguments. Curl also has its own URL globbing syntax; use fixed URLs in this lesson and do not paste untrusted URL lists. The curl configuration file can add options; `-q` as the first argument suppresses the default config lookup.

General pattern (syntax, not an execution target): `curl [options] URL`.

| Option | Meaning | Important distinction |
|---|---|---|
| `-q` | Disable default curlrc when first | Not a general sandbox or environment reset |
| `-sS` | Hide progress, preserve errors | Does not suppress body |
| `-I` | HEAD | Not GET with discarded body |
| `-i` | Include response headers in output | Mixes headers with content; not clean JSON |
| `-D FILE` | Write received headers to file or `-` | May include multiple response blocks |
| `-o FILE` | Write body to file | Can overwrite; use new private files |
| `-H 'Name: value'` | Add/replace request field | Review sensitive values; fixed synthetic data only |
| `--data-binary DATA` | Send bytes as given; ordinarily selects POST | `@file` reads a file; do not pass untrusted values |
| `-X METHOD` | Set request method string | Does not infer body, HEAD mode or safe semantics |
| `-w FORMAT` | Emit transfer metadata at completion | Use separate body output when collecting status |
| `-f` | Fail on HTTP error responses, normally discard error body | Not exact-200 or schema validation; authentication exceptions exist |
| `--fail-with-body` | Fail for HTTP >=400 while retaining content | Supported from curl 7.76.0; verify installed help |
| `-v` | Show request/response diagnostics on stderr | Synthetic traffic only; not a packet capture |
| `--connect-timeout 2` | Bound connection establishment | Not entire request |
| `--max-time 4` | Bound transfer attempt | Not a general request-rate limit |
| `--noproxy '*'` | Do not use configured proxy for this invocation | Only for admitted loopback fixture; never general policy bypass |
| `--proto '=http'` | Restrict permitted protocol to HTTP | Does not by itself restrict host or port |
| `-L` | Follow redirects | Not used in the live lab; can send requests elsewhere |

Stdout normally contains response content; stderr contains diagnostics and progress. Redirection `2>` selects stderr and `>` selects stdout. Capture `$?` immediately or use an explicit `if` branch. Do not rely on `$?` after another command or an unexamined pipeline. Curl code and HTTP response code occupy different namespaces.

| curl exit code | Typical meaning |
|---|---|
| 0 | Transfer completed according to selected curl options |
| 3 | Malformed URL |
| 5 | Proxy name resolution failed |
| 6 | Host name resolution failed |
| 7 | Connection failed |
| 18 | Partial file/transfer |
| 22 | HTTP error under fail behavior |
| 23 | Local write error |
| 28 | Timeout |
| 35 | TLS connect error |
| 47 | Too many redirects |
| 52 | Empty reply from server |
| 56 | Receive error |
| 60 | Peer certificate verification failure |

Consult installed `man curl` and `curl -q --help all`; codes are not exhaustive. A write failure or partial transfer can occur after receipt of an HTTP status. `000` displayed by `%{http_code}` often means no HTTP status was obtained; it is not a server-issued HTTP status code. `--fail-with-body` is not an exact-status policy: 3xx and other codes below 400 can still yield exit 0. Never use a general curl failure to claim that DNS, firewall or server is definitely broken.

## 8. Redirects and operational trade-offs

An HTTP redirect commonly returns a status plus Location reference. Relative references resolve against the original URL. 301 and 302 can allow a POST to become GET in client behavior; 303 generally directs retrieval via GET (or HEAD); 307 and 308 preserve method when followed. Exact behavior depends on client flags and the original method. `curl -L` follows redirects; with `-X` the explicit method string can be retained unexpectedly even when other request handling changes. Do not combine these blindly. A redirect may lead to another origin, different trust context or billing boundary. Custom headers may be sent again on redirects; do not use `--location-trusted` to broadly forward credentials. Do not follow redirects in this lab. Inspect the received code and Location, authorize the target and method separately. 304 is not an instruction to follow a new URL.

Paper example: a mock service replies 307 with `Location: /new-jobs` to an imaginary POST. The next request could repeat a state-changing method. Before following, check target, idempotency, credentials and whether the application contract permits it. A 302 response to a POST is not sufficient to predict a method without knowing the client. No live redirect fixture is provided by the roadmap; these are reasoning exercises only. Retry rules are covered in Lesson 13.

## 9. Laboratory admission and shared fixture

Use the roadmap's local mock, ordinary non-root account, isolated authorized Linux guest, same network namespace for client and server. No paid APIs, secrets, public endpoints, DNS queries, wildcard listeners, production data or package installations are required. Record authorization, tool versions, actual port and owner, expected output, request limits and cleanup. Stop if another untrusted process could access the fixture. Do not run as root or grant additional capabilities. Record only synthetic data.

Confirm `command -v curl`, `command -v python3`, `command -v ss`, `command -v timeout`; inspect local help for supported flags. Representative packages on Debian/Ubuntu: curl, python3, iproute2, coreutils. Use the Stage 1 installation matrix and approved distro repositories only if a tool is absent; do not install on a shared host. This fixture uses Python's standard library only. Fedora and minimal containers may package utilities differently. WSL and containers may alter localhost forwarding; do not assume isolation. Prefer a disposable VM with no external forwarding. If the tools or admission checks are unavailable, use illustrative results and mark execution pending.

In a new dedicated Bash shell on the lab machine, create a fresh private workspace (`umask 077; LAB_DIR=$(mktemp -d "$HOME/linux-http-lab.XXXXXXXX") && cd "$LAB_DIR"`); verify the path and ownership before saving any file. Use the same workspace for both terminals. No prior valuable filenames should exist. Copy the following roadmap fixture into a new `mock_api.py`. Do not modify it for state-changing operations. TLS mode exists for later work; do not activate it here. This is a single-user, bounded, synthetic HTTP server, not secure production software.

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

Start terminal A in the private workspace: `timeout -k 1s 180s python3 mock_api.py`. It prints an ephemeral port. Do not assume any example port. In terminal B, same namespace, run Block A below to enter the actual printed port; then inspect the listener using the Lesson 08/09 methods: `ss -ltnp "sport = :$PORT"`. Do not issue any requests until ownership is confirmed. Verify exact `127.0.0.1:$PORT`, process identity and ownership by your terminal/fixture; no wildcard. A missing owner requires investigation, not sudo. Do not continue if the endpoint is ambiguous or if the fixture has stopped. Close only the owned foreground server with Ctrl-C; after each scenario verify the listener is absent. TIME-WAIT connections can remain normally. Each scenario below uses at most ten sequential requests and a 180-second server cap. Restart with a new printed port when necessary. Never retry automatically. Re-establish the port and ownership checks on every restart.

### 9.1 Setup a scoped curl helper

In terminal B, after reading the actual printed port, run this setup block. Before using the function for any request, complete the ownership check in §9. The function takes a fixed path as first argument and accepts only the reviewed options shown below. It is not a security sandbox or general-purpose URL handler; do not pass arbitrary arguments or untrusted input. Its purpose is to avoid repeatedly typing common local flags. The path restriction and port validation prevent accidental use of the illustrative URL. Reconfirm port if the server is restarted; don't reuse a stale variable.

```bash
# Block A: interactive setup; enter only the verified fixture port.
read -r -p 'Verified owned loopback fixture port: ' PORT
if [[ $PORT =~ ^[1-9][0-9]{0,4}$ ]] && (( PORT <= 65535 )); then
    BASE="http://127.0.0.1:$PORT"
    printf 'Lab base: %s\n' "$BASE"
else
    unset PORT BASE
    printf 'Invalid port; stop and check fixture.\n' >&2
fi
labcurl() {
    local path=${1-}
    [[ -n ${BASE-} && $BASE =~ ^http://127\.0\.0\.1:[1-9][0-9]{0,4}$ ]] || return 2
    case "$path" in
        /health|/unready|/missing|/unauthorized|/limited|/error|/echo|/broken) ;;
        *) printf 'Unexpected lab path\n' >&2; return 2 ;;
    esac
    shift
    curl -q --noproxy '*' --proto '=http' --connect-timeout 2 --max-time 4 -sS "$@" "$BASE$path"
}
```

If setup printed an invalid-port message or the listener check is not satisfied, stop. Use only this lesson's fixed calls. Do not add another URL, `-L`, `-K`, proxy options, credentials or file-upload options to the helper. It accepts options as shell arguments and cannot protect against arbitrary added flags. The actual command options and path must still be reviewed. The same lesson can be executed using the full curl invocation rather than the helper; the helper changes no system settings.

## 10. Guided activities: predict, observe, compare

Outputs and values in this section are expected examples unless explicitly collected by you. Do not assume the port, server version, date or request duration will match. Keep a written record of what you predicted and actually observed. Each block is independent in purpose but uses Block A's helper in the same terminal and admitted server. For the first group B–F there are six requests total. For G–H there are five; run in a fresh fixture scenario with a verified new port. The separate review report documents author verification, not your mastery.

### 10.1 GET and exact status (Block B)

Predict the method, body and status. Then run:

```bash
labcurl /health -H 'Accept: application/json' -w '\nhttp=%{http_code}\n'
rc=$?
printf 'curl=%s\n' "$rc"
```

Expected: the health mock returns JSON containing `status` equal to `ok`, request_id `lab-01`, status 200 and curl exit 0. Here output contains both content and metadata, so it is not a clean JSON document. Inspect fields manually; separate outputs for machine parsing. No inference or real dependency was tested.

### 10.2 Header-only GET output (Block C)

```bash
labcurl /health -D - -o /dev/null
rc=$?
printf 'curl=%s\n' "$rc"
```

Expected: response status and fields, no displayed body. This is still GET; content is discarded, not prevented. `/dev/null` is a deliberate sink, not a storage location. Inspect Content-Type, Content-Length, server version, Date. A later request may have a different Date.

### 10.3 HEAD (Block D)

```bash
labcurl /health -I
rc=$?
printf 'curl=%s\n' "$rc"
```

Expected: a response header section, no content. Compare the Content-Length with the GET response. A HEAD response may describe the would-be GET body size. The fixture implements HEAD using the same response logic with body emission disabled. A real server may omit certain fields or implement HEAD differently. `-I` output itself is headers; nonempty stdout does not mean a body was transmitted.

### 10.4 Headers plus body and synthetic verbose request (Block E)

```bash
labcurl /health -i
rc=$?
printf '\ncurl=%s\n' "$rc"
labcurl /health -v -H 'Accept: application/json' -o /dev/null
rc=$?
printf 'curl=%s\n' "$rc"
```

Expected: `-i` produces header lines followed by the JSON body. `-v` displays request and response diagnostics on stderr (usually outgoing `>` and incoming `<` markers for this HTTP/1.x case). It is not literal captured bytes or proof of delivery of each TCP segment. Review only the fixed synthetic request, never log real authentication. Note that the request line usually says HTTP/1.1 while this Python fixture defaults to HTTP/1.0 responses.

### 10.5 Fixed synthetic POST (Block F)

```bash
labcurl /echo -H 'Content-Type: application/json' --data-binary '{"count":2}' -w '\nhttp=%{http_code}\n'
rc=$?
printf 'curl=%s\n' "$rc"
```

Expected: the fixture parses the small JSON value and responds with an object containing `count: 2`, possibly reformatted with whitespace. Data input selects POST without needing `-X POST`. Single quotes preserve the JSON text against Bash expansion. This is not a general serialization lesson and does not submit a real job. The mock echoes valid JSON; it does not enforce a complete API schema. Do not replace the input with personal data, token strings or a file. Sending a POST to `/health` is not part of this exercise.

### 10.6 Three error-handling modes (Block G)

Restart the admitted fixture and reconfigure Block A if needed. Predict outcomes before execution. The final command requires curl 7.76.0 or newer and local option confirmation; if unavailable, skip it and record pending.

```bash
labcurl /missing -w '\nhttp=%{http_code}\n'
rc=$?
printf 'default curl=%s\n' "$rc"
labcurl /missing -f -w '\nhttp=%{http_code}\n'
rc=$?
printf 'fail curl=%s\n' "$rc"
if curl -q --help all | grep -q -- '--fail-with-body'; then
    labcurl /missing --fail-with-body -w '\nhttp=%{http_code}\n'
    rc=$?
    printf 'fail-with-body curl=%s\n' "$rc"
else
    printf 'PENDING: fail-with-body not available\n'
fi
```

Expected default: HTTP 404, JSON error body and curl exit 0. `-f`: HTTP 404, error diagnostic, exit 22, body suppressed. `--fail-with-body`: HTTP 404, error content retained, exit 22. Both failure modes may still emit write-out data; inspect streams separately. The exit codes recorded are those of curl, not the final printf command. For automation use explicit branching; these teaching blocks intentionally continue to display all three outcomes.

### 10.7 A 200 response can be unhealthy (Block H)

```bash
labcurl /unready -w '\nhttp=%{http_code}\n'
rc=$?
printf 'curl=%s\n' "$rc"
labcurl /error -w '\nhttp=%{http_code}\n'
rc=$?
printf 'curl=%s\n' "$rc"
```

Expected `/unready`: HTTP 200 and curl 0, but status degraded. `/error`: HTTP 500 and default curl 0, synthetic error content. Neither is healthy according to the fixture health contract. This establishes why exact response predicates matter. Do not infer real server dependencies from synthetic results. Optional paper variants: classify the supplied mock 401 and 429, and predict the `/broken` result (HTTP 200 but invalid JSON). If you execute additional requests, use a new admitted scenario, with the same limits and cleanup. Never interpret the mock as a real credential or rate-limiter test.

## 11. Worked reasoning and calculations

### 11.1 Count bytes rather than visual characters

Example compact JSON `{"count":2}` contains 11 ASCII characters (one byte each), or 11 bytes = 88 bits. Python may serialize it back as `{"count": 2}`, 12 bytes because of the added space. Both parse to the same JSON value. The string `é` in UTF-8 uses two bytes despite being one Unicode code point. A body consisting of five ASCII characters followed by `é` is seven bytes in UTF-8. Content length does not include the header section or transport overhead. No claim about packet count follows from the body length.

### 11.2 Separate status and application outcome

Illustrative independent cases, not measured service reliability:

| Case | curl rc | HTTP | Body meaning | Decision |
|---|---:|---:|---|---|
| A | 0 | 200 | status ok | Meets this mock's simple contract |
| B | 0 | 404 | missing | Transfer success, target failure |
| C | 22 | 404 | retained error | Failure policy triggered |
| D | 0 | 200 | degraded | Functional check fails |
| E | 7 | 000 | no response | No HTTP status; connection failed |
| F | 0 | 200 | not JSON | Parser/contract fails |

If 8 of 10 illustrative requests return 2xx, HTTP 2xx proportion = 8/10 × 100 = 80%. If only 6 return the expected application result, functional success proportion = 6/10 × 100 = 60%. This is a small-sample calculation, not an availability SLO or measured uptime. Never mix requests with different expected statuses into one success metric without defining the denominator and contract. For instance, the expected 404 negative test passes the test even though it is an application failure for a caller requesting that resource.

### 11.3 Cost and timing awareness

A connect timeout of two seconds and max-time of four seconds do not give a six-second transfer budget: connection time is within the transfer attempt budget. Ten sequential attempts capped at four seconds have a nominal sum of attempt limits of 40 seconds, plus command/process overhead, not a guaranteed exact wall-clock bound. The fixture process has a separate 180-second lifetime. Do not increase request count to measure speed. If an imaginary provider charged 2 units per submitted operation, repeating an unprotected POST three times could cost 6 units instead of 2, an extra 4, assuming all three accepted and billed. This is a theoretical example, not a provider price. Do not call a paid API for this lesson.

## 12. Troubleshooting and engineering applications

Use evidence in order, with an expected contract and an authorized target. Do not indiscriminately restart processes or retry writes.

```text
Admitted target and correct namespace?
  no -> stop; establish scope
  yes -> correct URL, method and client options?
    no -> correct local invocation; no network change
    yes -> name/routing evidence if applicable (SC01)
      -> owned listener / transport check (SC02)
      -> HTTPS trust if applicable (Lesson 15)
      -> curl transfer outcome and HTTP status
         no HTTP response -> investigate connection/transfer evidence
         HTTP response -> classify status and method semantics
            -> check content type, parse, expected fields and values
            -> correlate scoped request ID / service evidence
            -> safe remediation or authorized escalation
```

| Symptom | Plausible hypotheses | Safe next step |
|---|---|---|
| curl code 3 | Incorrect local URL syntax | Inspect quoting and scheme, no retry needed |
| code 6 | Resolver or wrong name | Reuse Lesson 07 within approved scope |
| code 7 | No listener, refused connection, failed path | Compare endpoint, namespace, routing and owned listener |
| code 28 | DNS, connection, handshake or response delay | Identify phase with Lesson 13; don't assume packet loss |
| code 60 | Name/issuer/clock/trust mismatch | Stop; verify trust using Lesson 15, never `-k` |
| 401 | Missing or invalid authentication | Confirm permitted auth contract; no real credentials here |
| 403 | Operation refused | Check intended identity and authorized permissions |
| 404 | Incorrect path or concealed resource | Verify exact documented route and scope |
| 429 | Request limit | Stop; inspect policy, not an uncontrolled retry loop |
| 5xx | Handler or upstream dependency issue | Record correlation evidence and escalate |
| 200 but degraded | Semantic readiness condition failed | Compare expected contract, not just status |
| 200 invalid JSON | Error page or invalid representation | Inspect safe content and media type; reject malformed output |

Engineering uses: backend engineers distinguish routing errors from handler failures; data engineers check response codes before ingesting datasets; MLOps engineers verify a model service's readiness separately from TCP connectivity; AI engineers distinguish API acceptance from inference correctness and control request cost; SRE engineers collect scoped timestamps, codes and request identifiers before escalating. A mock `/health` response cannot validate model quality, GPU availability, security, actual provider quotas or latency under load.

Trade-offs: verbose diagnostics improve visibility but increase disclosure risk; headers-only views reduce output but omit body evidence; automatic failure flags simplify shell control but need explicit status and semantic checks; HEAD can avoid content transfer but is not a functional GET check; explicit timeouts bound attempts but may reject legitimately slow workloads. Avoid teaching advanced retries or production monitoring here. Use one known endpoint at a time, synthetic content and minimal necessary evidence.

## 13. Independent exercises (attempt before asking for review)

Do not copy complete guided answers into your record. Work from the contract and installed documentation. Use paper scenarios for endpoints not implemented by the fixture; any live variant must be authorized, bounded and use the same loopback safety conditions. No live credentials, external redirects, state-changing targets or unapproved service modifications.

1. Draw a request/response sequence from URL to application verification. Label where DNS, transport and HTTP evidence differ.
2. Identify the method, authority, path, request fields and expected body semantics in a new illustrative HTTP/1.1 request.
3. Suppose the compact body in §3 is sent with Content-Length: 40 and no trailing newline. Calculate the discrepancy, and explain why the header does not count TCP packets.
4. Choose methods for reading a resource, retrieving metadata, replacing its state, applying a partial change, creating a job and removing a resource. Explain safety and idempotency separately.
5. Explain why a repeated DELETE might return a different code yet still have idempotent intended semantics.
6. Compare GET with body discarded against a proper HEAD. Predict how a Content-Length value can remain nonzero for HEAD.
7. Use a fresh admitted fixture to inspect response headers without mixing them with body output; record exact command, code and field interpretation.
8. Predict and demonstrate the default curl 404 result, then select a fail policy that preserves the diagnostic body if supported.
9. On paper, analyze a 307 response to POST and a 303 response to POST. Explain why blindly following either is not acceptable.
10. Classify hypothetical 400, 401, 403, 404, 429, 502 and 503 responses. Give one alternative hypothesis and a safe next check for each.
11. Contrast curl rc 22 with HTTP 22 (not a valid three-digit HTTP response code); contrast displayed `000` with HTTP 500.
12. Predict `/broken` versus `/unready`, and define the evidence needed to reject both as healthy. Optional local observation only after fixture admission.
13. Given nine illustrative requests with eight HTTP 200 responses but five correct application results, compute both proportions and explain the denominator.
14. Write a redacted diagnostic evidence record for a mock error; specify what you would exclude if it came from a production API.
15. Explain how a model-inference API could return a 200 response while producing an unusable output. Propose the separate functional check without actually invoking a model.

Self-check method: articulate the prediction before executing, verify actual response status and curl exit separately, compare with the stated contract, explain the conclusion and the uncertainties. For paper tasks justify the reasoning rather than invent observed results. Seek review only after attempting the tasks; no full solutions for these independent variants are supplied.

## 14. Evidence, cleanup and portability

Use a small private evidence file or learning notes, not an unredacted full trace. Record UTC time, lab authorization, actual version, namespace and endpoint label, expected method/status/body behavior, command (redacted), observed exit status, observed HTTP code, relevant safe fields, content interpretation, independent check, competing hypothesis, limits and cleanup. Mark unavailable activity as pending. Synthetic responses remain synthetic even when actually received. A conceptual answer does not satisfy a practical gate.

Example blank record:

| Field | Learner entry |
|---|---|
| Date/time and lab scope | |
| Tool and version | |
| Fixture identity and actual port (private) | |
| Expected behavior and reason | |
| Observed curl status and HTTP code | |
| Relevant headers / body predicate | |
| Independent verification and interpretation | |
| Unresolved conditions | |
| Cleanup observation | |

Stop terminal A with Ctrl-C or allow the bounded timeout to expire. Inspect only the previously verified fixture port with `ss -ltnp "sport = :$PORT"`; confirm the owned listener is gone (a different process could later acquire a port; never kill it). Close your temporary shell; unset variables and function if keeping it (`unset BASE PORT; unset -f labcurl`). Keep only necessary private synthetic notes. Remove only the exact created fixture and your own reviewed temporary files if no longer needed, never recursive deletion of an unknown directory. No system changes are needed, so configuration rollback is not applicable. Stop/escalate if unexpected processes, external addresses, credentials or real service data appear.

Curl features vary across versions, distributions and builds (TLS backend, HTTP/2 or HTTP/3 support, option availability). On Linux use the verified binary and version; on Windows a shell alias may refer to a different tool, and WSL/VM/container namespace and proxy behavior differ. Do not treat a package name or successful `--version` as proof of network access. The exact commands here target an admitted Linux Bash environment and compatible curl, not arbitrary PowerShell or BusyBox shells. If `--fail-with-body` is unavailable, inspect status separately and use supported mechanisms; do not silently treat a fallback as the same tested behavior.

## 15. Mastery gate and downstream handoff

Use this proposed file-level checklist with the parent stage's actual mastery contract. Pass only after independent evidence, not merely reading or authoring a file.

- [ ] Explain the client-server model and the HTTP message structure without assistance.
- [ ] Choose GET, HEAD, POST, PUT, PATCH and DELETE appropriately; distinguish safe and idempotent semantics.
- [ ] Interpret Content-Type, Accept, Content-Length and Location, including HEAD's lack of response body.
- [ ] Classify common response codes and distinguish HTTP status from curl exit status.
- [ ] Safely execute and independently verify mock GET, HEAD, POST and 404 handling in an admitted environment.
- [ ] Reject a 200 degraded response using the intended application contract; explain the need for JSON validation.
- [ ] Explain redirect risk, timeout scope, and why retrying a state-changing operation may duplicate effects.
- [ ] Demonstrate private evidence, bounded execution and cleanup, with all unverified branches explicitly labeled.

Remediate specific gaps: if curl fails before HTTP, revisit SC01/02; if shell status is lost, revisit Module 01; if body interpretation is weak, revisit Module 03. If the environment is unavailable, complete theory now and obtain actual practical evidence before marking the gate satisfied. No mandatory threshold is invented beyond the parent requirements; the checklist is a study aid.

Next: [Lesson 12 — curl query parameters, JSON body and file downloads](12-curl-query-parameters-json-body-and-file-downloads.md). It extends this request/response foundation to safe encoding, serialization, temporary artifact staging and integrity verification. Lessons 13–16 then address timeouts, retries, downloads, TLS and proxies. Lab 03 consolidates HTTP and TLS; later Lesson 34 and Project 03 integrate exact HTTP status and application-health predicates. Do not start subsequent work until this lesson's prerequisite capability is demonstrated or explicitly recorded as pending under the parent progression policy.
