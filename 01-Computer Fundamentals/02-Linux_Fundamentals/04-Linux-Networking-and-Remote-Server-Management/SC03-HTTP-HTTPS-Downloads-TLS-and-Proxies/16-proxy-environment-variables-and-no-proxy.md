# Proxy environment variables and no_proxy

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/` (Stage 1)  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/`  
**Lesson:** 16 | **Scheduled position:** 17/57  
**Suggested study budget:** 3–5 hours, split between theory, guided laboratory work and independent practice.

## 1. Purpose, prerequisites and learning outcomes

A model-serving client on a Linux workstation reports a connection error. The same URL succeeds from another machine. The IP route looks valid, DNS returns an address, and the service operator says the service is healthy. Before concluding that a firewall or server is broken, determine which endpoint the application actually contacts. It may be connecting to an intermediary selected by inherited environment settings. A second possibility is that the program is not using the approved proxy when it should. Both can create operational failures; the second can also violate an organization's network policy.

This lesson teaches client-side proxy awareness, not how to deploy a general-purpose proxy or evade network restrictions. You will learn to reason about the selected path and test that reasoning with controlled local evidence. The next subcategory introduces SSH server identity and secure remote access. Neither proxies nor later SSH tunnels should be used to circumvent security policy.

**Prerequisites:** Lesson 03 (NSS, DNS and resolver configuration); Lessons 05 and 08–10 (routes, sockets, port ownership and TCP connectivity); Lessons 11–15 (HTTP methods and status, request construction, curl and Wget, timeouts, credentials and TLS verification). Recall shell assignment versus exported variables from the command-line module. Review shell quoting and process inheritance if necessary. You do not need to know Python to use the supplied demonstration. Read the code as a description of lab behavior rather than a new programming lesson.

After studying this file, you should be able to:

- Trace direct, forward-proxied and tunneled requests; identify which peer the client socket actually reaches.
- Explain HTTP, HTTPS-to-proxy and SOCKS differences, including where resolution may occur and which connection must be trusted.
- Interpret `http_proxy`, `https_proxy`, `all_proxy`/`ALL_PROXY` and `no_proxy`/`NO_PROXY` without exposing their values.
- Predict curl's precedence and matching rules, distinguish them from Wget and recognize version-dependent behavior.
- Inspect proxy-related failures using bounded command execution, sanitized metadata, HTTP status and independent service-response checks.
- Make temporary changes only inside an explicitly approved isolated laboratory; restore the original execution context without changing organizational configuration.
- Distinguish a successful proxy selection, accepted tunnel, verified TLS and correct application response. Explain what evidence is still missing.

## 2. What a proxy is and why engineers use it

A forward proxy is an intermediary selected by or on behalf of clients. Instead of the client opening a connection to an origin server, it opens a connection to the proxy. Depending on the protocol, the proxy can serve a cached response, deny a request, send a request onward or establish a tunnel. A proxy may require authentication before providing service. Corporate egress gateways, artifact caches and access-control services can use this pattern to enforce policy, reduce duplicate retrievals and centralize operational evidence. These are potential capabilities, not features every proxy supplies.

```text
Direct access (where explicitly permitted)
  application -- TCP or other transport --> origin
  client resolves/locates origin; kernel selects route to origin address

Forward proxy
  application -- connection A --> proxy -- connection B --> origin
  client locates proxy             proxy locates/selects origin
  client sees peer A               origin often sees proxy's egress address
```

The logical HTTP URL still refers to the intended origin even when the transport socket reaches the proxy. The proxy can sometimes answer without contacting the origin; for example, an authorized cache can serve a previously stored representation. Therefore, successful delivery from a proxy cannot alone establish current reachability or freshness at the origin. Use a contract-appropriate cache policy and approved origin-side evidence when it matters. Origin applications may receive forwarding metadata, but that depends on proxy configuration and trust; do not assume a particular header exists or identifies the original client reliably.

Distinguish a **forward proxy**, which represents a client-side path to destinations, from a **reverse proxy** or gateway, which presents a service-facing endpoint and can route requests to backend servers. A load balancer, API gateway or service mesh may incorporate proxy functions. A network address translation gateway is not necessarily an application proxy: rewriting IP addresses and ports does not by itself parse HTTP messages or select application requests. A firewall decides whether traffic is permitted; it may be combined with a proxy but is not identical. Transparent/interception intermediaries can exist even when an application has no explicit proxy settings. No-proxy configuration therefore cannot prove that all intermediate network controls are absent.

Forward proxies can improve efficiency and observability but add another dependency and trust boundary. A proxy outage can affect many services simultaneously. Capacity, queueing, caching behavior and access policies can change latency. Centralized logs can aid incident response but also expose sensitive metadata unless governed. A failed request might reflect a client configuration error, proxy health, proxy authorization, upstream DNS, upstream routing, TLS verification or origin application failure. Avoid equating all of these with the same root cause.

## 3. HTTP proxies, HTTPS proxies, CONNECT and SOCKS

An HTTP forward proxy typically accepts an HTTP request whose target is an absolute URI. For plain HTTP, the intermediary can read the request, including headers and content, and may modify fields as permitted by protocol and policy. Ordinary direct HTTP/1.1 requests generally use origin-form paths instead. The diagrams omit optional fields and details of persistent connections.

```http
GET http://lab.test:18080/health HTTP/1.1
Host: lab.test:18080
```

The example is illustrative, not an executable remote target. The request method remains GET. The absolute request target tells an HTTP intermediary which resource is requested. This is distinct from a direct request beginning `GET /health HTTP/1.1`. A forward proxy may respond itself rather than forward that request.

For HTTPS through a conventional HTTP proxy, a client commonly requests a tunnel using CONNECT. The proxy can authenticate the client and enforce destination/port restrictions before accepting it. A successful 2xx CONNECT response changes the connection into a tunnel. Only then does the client normally negotiate TLS for the origin within it. The tunnel is not itself encryption; TLS supplies protection between its TLS endpoints.

```text
Client                    HTTP proxy                        Origin
   | -- TCP connect --------> |                                |
   | -- CONNECT name:443 ---> | -- policy + upstream connect -> |
   | <-- 2xx tunnel ready --- |                                |
   | ===== TLS handshake for origin through tunnel ===========> |
   | ===== encrypted HTTP request ============================> |
   | <==== encrypted HTTP response ============================ |
```

CONNECT target is authority-form host:port, not a normal URL path. A non-2xx response means no successful tunnel was established. A 407 challenge can be returned before the origin handshake. Even a successful tunnel does not authenticate the origin, prove successful application authorization or guarantee a valid response. Do not try different ports or alternate tunnels to evade a denial. This lesson's simulator deliberately rejects CONNECT and never forwards bytes; successful tunnels are described conceptually only.

**Two meanings of HTTPS proxy configuration:** `https_proxy=http://approved-proxy:PORT` selects an HTTP proxy for HTTPS destination URLs. The environment variable's name indicates the destination URL scheme. The scheme in the variable's value specifies the proxy protocol and, where supported, whether the client-to-proxy leg uses TLS. By contrast `https_proxy=https://approved-proxy:PORT` asks a supporting client to establish TLS to the proxy itself. This can yield two distinct TLS relationships: client-to-proxy TLS and inner origin TLS. A trust check for the former does not replace the latter. Client features and certificate stores differ. In curl, `--proxy-cacert` is for HTTPS proxy trust, `--cacert` for origin trust. Use only administrator-approved trust material. No real proxy configuration is supplied in this file.

A SOCKS proxy generally operates below HTTP semantics, requesting a relay for a transport connection. SOCKS5 supports addressing by IPv4, IPv6 or domain name and supports UDP association in the protocol; actual clients and networks may not support every operation. For curl, `socks5://` normally resolves the destination locally, while `socks5h://` requests destination resolution by the proxy. These are curl URI conventions, not universal environment-variable semantics. SOCKS alone does not guarantee encryption or verified service identity. The application still needs appropriate transport security. Deployment, public proxies, protocol tunneling and SOCKS authentication mechanisms are outside this foundational lesson; do not attempt them as an alternative to required corporate controls.

| Destination and path | What the intermediary normally receives | Origin protection |
|---|---|---|
| HTTP via HTTP forward proxy | HTTP request target, headers and body | Plain HTTP supplies no cryptographic confidentiality |
| HTTPS via conventional HTTP CONNECT | CONNECT authority, then tunnel traffic | Verified origin TLS within tunnel |
| HTTPS via TLS-protected HTTPS proxy | TLS-protected proxy messages, then tunnel traffic | Separate verified origin TLS normally needed |
| HTTPS via SOCKS5 relay | Relay destination and traffic | Verified application TLS still needed |
| Authorized TLS inspection | Proxy terminates one TLS session and makes another upstream | Separate client-to-inspector and inspector-to-origin trust/security relationships |

## 4. Environment variables: inheritance, case and scope

An environment variable is a name/value entry passed to a process. In Bash, `NAME=value` creates or updates a shell variable; `export NAME` marks it for inheritance by subsequently started children. `NAME=value command ...` supplies a temporary assignment for that command's execution context, rather than permanently exporting the value from the parent shell for ordinary external commands. A process that was already running does not automatically inherit later changes. A service manager, container runtime, IDE, notebook kernel or SDK may supply different settings from the interactive shell. The kernel routing table does not interpret `http_proxy`; a user-space program or library reads it and decides which address to connect to. The kernel then routes traffic toward that chosen peer.

| Variable | Typical curl meaning | Important nuance |
|---|---|---|
| `http_proxy` | Proxy for HTTP URLs | Curl deliberately accepts lowercase only for this scheme |
| `HTTP_PROXY` | Not used by curl for HTTP proxy selection | Other tools may differ; not a universal rule |
| `https_proxy` / `HTTPS_PROXY` | Proxy for HTTPS URLs | Value may name an HTTP or another supported proxy type |
| `all_proxy` / `ALL_PROXY` | Fallback proxy when the URL scheme has no specific configured proxy | Not a universal fallback across clients |
| `no_proxy` / `NO_PROXY` | Destination exclusions from explicit proxy use | Case precedence and pattern rules depend on program/version |

Variable names are case sensitive on ordinary Linux shells. Do not treat `NO_PROXY` and `no_proxy` as one variable that automatically stays synchronized. For curl, lowercase settings generally take precedence over corresponding uppercase settings when both have usable values; the HTTP-specific uppercase exception is intentional. It prevents a class of CGI-related problems where a request header named Proxy could be represented as `HTTP_PROXY` by a web server and inadvertently become a proxy setting for an invoked client. Do not assume every HTTP library mitigates this in the same way. Avoid conflict instead of relying on an unclear empty-string or version-specific precedence rule.

Use the following **read-only** inspection in a trusted Bash session. It emits only fixed variable names and set/unset state. It does not show values or make requests. Run it with tracing disabled; a set shell variable is not necessarily exported to the child. An empty but set variable is still reported as set. Do not run broad `env`, `printenv`, `set`, `export -p`, `/proc/PID/environ` or an equivalent diagnostic for this task if values could contain credentials. Do not paste process environments into tickets or AI assistants.

```bash
(
  set +x
  for name in http_proxy HTTP_PROXY https_proxy HTTPS_PROXY all_proxy ALL_PROXY no_proxy NO_PROXY; do
    if [[ -v "$name" ]]; then
      printf '%s set\n' "$name"
    else
      printf '%s not set\n' "$name"
    fi
  done
)
```

This Bash-specific variable-existence test requires a version supporting `-v`. If unavailable, use a documented presence-only facility or stop and reason from a supplied inventory. Do not implement a workaround that exposes the value. Compare with the approved launch configuration and authorized service-owner information; a presence-only inspection does not prove a valid proxy URL, correct export status or effective settings in another process. A name shown as set could be an unexported shell variable or a deliberately blank setting.

Temporary assignment pattern (paper example, not a network request): `http_proxy=SYNTHETIC_VALUE command arguments`. A subshell also provides a separate context: `(export http_proxy=SYNTHETIC_VALUE; command arguments)`. In both examples, replace `command` only with a known authorized lab operation, not a real corporate destination. Do not unset global variables, edit `/etc/environment`, shell startup files, systemd unit overrides, container definitions or organization-managed settings to solve an error. Restarting an application with a new approved configuration may be necessary, but it is a service change requiring its owner's procedure, not a default exercise.

## 5. Curl proxy selection and no-proxy matching

For an ordinary new curl invocation with no conflicting configuration, first identify the URL scheme and intended hostname. An explicit `--proxy` (`-x`) setting can override the selected proxy address; otherwise curl consults scheme-specific environment variables and then the all-protocol fallback. An explicit empty proxy address can disable proxy selection; that must not be used to bypass required policy. Exclusion rules apply even when an explicit proxy is supplied. The `--noproxy` option overrides exclusion environment settings. A nonmatching exclusion permits proxy use if a proxy is selected; an empty exclusion list can explicitly permit proxy selection for every target, but does not itself create a proxy. Use wildcard `*` only with the verified local lab fixture as authorized in the roadmap. Avoid persistent blanket exceptions.

The exact sequence can also depend on curl configuration files and command-line option order. `-q` as the first option suppresses reading the default curl configuration file. It does not remove inherited environment variables or all other possible configuration. An explicitly approved per-command configuration file remains a separate source of settings. The laboratory constructs a small child environment instead of inheriting unknown settings. The following table explains commands and operands; it is not permission to run them against arbitrary targets.

| Option or pattern | Meaning | Limitation |
|---|---|---|
| `curl -q ...` | Disable default curlrc loading | First option; environment still matters |
| `--proxy PROXY_URL` | Choose a proxy explicitly | Approved proxy only; exclusions may still apply |
| `--noproxy LIST` | Replace exclusion patterns for the invocation | Tool-specific matching; never broaden a real policy |
| `--noproxy '*'` | Exclude every destination from explicit proxy selection | Quote `*`; only used for approved loopback exercise |
| `--noproxy ''` | No exclusions in this invocation | Does not select a proxy by itself; simulator only |
| `--resolve NAME:PORT:ADDRESS` | Supply a curl address mapping for the URL host/port | Does not necessarily control upstream proxy resolution |
| `--connect-timeout SECONDS` | Bound connection phase | Does not replace per-transfer limit |
| `--max-time SECONDS` | Bound one transfer | Does not guarantee a whole workload deadline |
| `--write-out FORMAT` | Report selected metadata after transfer | Inspect exit status, HTTP and CONNECT status separately |
| `--proxy-cacert FILE` | Approved CA material for HTTPS-proxy TLS | Backend/version dependent, not origin CA option |

Common curl no-proxy pattern forms (documentation-level): comma-separated names, domain suffixes, literal IPv4 or IPv6 addresses, `*` as the all-destinations pattern, and CIDR networks beginning with curl 7.86.0. The entire exclusion string is passed as one shell argument. Use names approved by the service owner and narrow matches. A domain token matches the name and its dot-delimited subdomains, not an arbitrary string suffix; a leading dot is commonly used for domain matching. The lab verifies this behavior in the installed curl. Do not assume `*.example` glob expressions, scheme URLs, port-specific entries or whitespace conventions work in another client. In curl exclusion lists, write an IPv6 address without URL brackets (unlike an IPv6 URL). Test the exact version; do not assume CIDR support in every utility.

Example predictions with a synthetic list `.lab.test,127.0.0.1` and an already selected authorized laboratory proxy:

| URL host | Predicted curl match | Explanation |
|---|---|---|
| `lab.test` | Yes | Apex domain |
| `sub.lab.test` | Yes | Dot-delimited descendant |
| `notlab.test` | No | Not a descendant despite text suffix |
| `127.0.0.1` | Yes | Literal numeric entry |
| `127.0.0.2` | No | Different literal address |
| `::1` | No | IPv6 literal absent from list |

**Important CIDR distinction:** for the tested curl, exclusion matching evaluates the URL host. With `127.0.0.0/8`, a URL containing literal `127.0.0.1` is excluded; a URL containing `lab.test` is not automatically excluded just because a local resolution override points to `127.0.0.1`. This is one reason a client might choose the proxy despite a correct `getent` or `ip route get` result. Do not use an IP range as a substitute for reviewing explicitly approved host patterns. CIDR matching can select far more destinations than an individual host; in production only use a reviewed policy and compatible tool.

```text
Illustrative decision model for a fresh curl invocation
URL scheme + host -> explicit setting or scheme proxy or all-proxy fallback
                                  |
                                  v
                   applicable exclusion list (option or environment)
                        | match                | no match
                        v                      v
             direct selected, if policy   selected proxy, if configured
             permits actual direct access     otherwise direct
```

This is an explanatory model, not a production policy engine. Application-level config, OS-managed proxies, SDK defaults and network interception can change the real path. Never change settings merely to achieve a desired path without authorization.

## 6. DNS, routing, TLS and failure attribution

Revisit Lesson 03: `getent hosts NAME` queries the system's configured host lookup path; it is not proof that a separate process uses that exact resolver. In a direct HTTP client, the origin name is typically resolved at the client or supplied through an authorized address override. For a proxy-mediated HTTP exchange, the client locates the proxy and sends the origin name as part of the request. The proxy may resolve the origin from its own network context or delegate further. CONNECT typically carries a host and port for the proxy to connect to. SOCKS may resolve at either side as discussed above. Proxies can use split DNS, caches and independent policy. There is no single universal name-resolution location for all proxies. A failed local origin lookup might not prevent an authorized proxy-mediated request; a successful local lookup does not imply upstream proxy resolution succeeds.

For direct requests, `ip route get` of the verified origin address can show the kernel route selection. For a proxied request, inspect the route to the approved proxy address instead. This read-only lookup is not a connectivity test. A socket entry from `ss` can establish the peer address at that time and in that namespace. Curl's `%{remote_ip}` and `%{remote_port}` report the connected peer, which can be the proxy; after certain failures these fields may be blank or zero. It does not mean the origin has that IP, nor that there was no earlier connection. Avoid printing unapproved infrastructure endpoints; in the fixture all addresses and ports are synthetic.

For TLS, preserve all controls from Lesson 15. An authorized organization may operate TLS inspection: it terminates the client's TLS connection and creates a separate upstream TLS connection. The client verifies the presented certificate for the intended service using the organization's approved trust mechanism; the inspector must also validate upstream identity according to policy. The intermediary can see protected HTTP contents at termination. The certificate issuer and actual path may differ from an uninspected direct connection. Do not install arbitrary root certificates, accept certificates received from an unknown peer as trust anchors, disable verification or use a direct connection as a workaround. Obtain approved CA configuration and escalation guidance from the responsible administrator. If a deployment uses certificate pinning or mutual TLS, consult its owner before any changes; this lesson does not implement those systems.

A TLS error may involve the proxy TLS layer, origin TLS layer or an approved inspection chain. Collect evidence of which handshake failed before assigning cause. Corporate proxy authentication failure is not automatically an origin API key problem. TLS verification is not HTTP authentication, and neither is proof that application responses meet the service contract. Never send a real bearer token over plain HTTP or into an untrusted proxy path; use only synthetic fixture data here.

## 7. Credentials, proxy authentication and safe diagnostics

An HTTP 407 response challenges the client to authenticate to a proxy. The `Proxy-Authenticate` header describes the offered authentication scheme. The client may send `Proxy-Authorization` to the proxy according to the approved scheme. An origin's 401 challenge instead uses `WWW-Authenticate` and `Authorization`; origin authentication is separate. A 403 may indicate policy refusal or another application decision. Do not respond to a 407 by changing an API token or to a 401 by sending a proxy password to an origin. A proxy may also return 502, 503 or 504 for intermediary/upstream problems, but a code alone is not proof of which component failed. Confirm which peer issued the response and consult permitted logs.

Example (synthetic challenge; no actual password):

```http
HTTP/1.1 407 Proxy Authentication Required
Proxy-Authenticate: Basic realm="synthetic-lab"
Content-Length: 0
```

The simulator sends a small JSON body rather than this zero-length illustrative response. It does not validate credentials or accept a CONNECT tunnel. Basic authentication's encoded value is not encryption. In production, use the organization-approved authenticated proxy protocol and credential store; even when the final destination is HTTPS, credentials sent to an HTTP proxy during CONNECT may not themselves have TLS protection on that leg. Kerberos/Negotiate, NTLM and other proxy schemes have tool/build dependencies; they are awareness topics here. Do not test with real credentials in a laboratory.

A proxy URL can contain user information. A URL such as the nonfunctional schematic `http://USER:SECRET@PROXY:PORT` is a risk, not an example to copy with real values. Expanded command arguments can be visible to process observers. Exported variables can be inherited by children and included in crash dumps, debug telemetry or service configuration; shell history, command tracing, terminal recordings, curl `-v`/trace and proxy access logs can expose authentication headers, URLs, addresses and contents. Depending on the client, even redaction of some common authorization headers does not cover all sensitive fields. Do not rely on a particular tool's default redaction. Query strings can contain secrets as well. Avoid storing proxy credentials in a persistent shell profile, repository or plaintext shared config. Use an approved secret-injection mechanism with scoped permissions, minimal lifetime, and review of logs. If a protected local config is explicitly required, ensure private directory, restricted file mode, least-privilege owner and secure lifecycle as in Lesson 13; it still does not protect against a compromised same-user or privileged process.

If disclosure is suspected, stop the affected request workflow, protect the evidence without spreading credentials, notify the responsible security/service owner, revoke or rotate the affected credential through approved procedures, remove it from active configuration and confirm recovery with authorized testing. Do not publish the secret or attempt deletion of organizational logs. No actual credential challenge response or enterprise integration is tested below.

## 8. Tool comparison and laboratory admission

| Tool/context | Documented or conceptual behavior | Evidence needed |
|---|---|---|
| curl/libcurl | Scheme-specific proxy, all-proxy fallback and versioned exclusion patterns | Version, invocation settings, connected peer and response |
| GNU Wget 1.x | Documents lowercase `http_proxy`, `https_proxy`, `ftp_proxy`, `no_proxy`; supports `--no-proxy` | Installed version and explicit tests; do not assume curl's fallback or CIDR rules |
| Python/Java/other SDKs | May read environment, library config, OS settings or explicit client settings | Exact runtime/library documentation and service launch context |
| systemd service/container/notebook | Process may have different inherited settings or namespace than shell | Authorized service-owner configuration review and scoped diagnostics |
| Browser/PAC/managed policy | May choose proxies based on policy independent of shell variables | Administrator-approved browser diagnostics |

On native Linux and virtual machines, loopback refers to the current network namespace, not every host. In WSL and containers, a host proxy bound to its own loopback may be inaccessible or require a different approved path. Do not replace loopback with a wildcard or bridge interface to make the lesson work. A managed environment may prohibit any such local overrides; use the paper exercises in that case. No package installation, external DNS query, external API, cloud VM, GPU or credentials are required. GNU Wget, curl, Python 3, Bash, GNU timeout and iproute2 `ss` are the only lab tools. Use installed trusted binaries. If any required tool or option is missing, mark the corresponding practice pending and use prediction tables; do not weaken security or install software on the primary machine just to finish the lesson.

**Admission:** run only in an explicitly authorized isolated disposable Linux lab, ordinary user, no real proxy values supplied, no untrusted clients. The two supplementary responders bind only 127.0.0.1 on kernel-assigned ports; the original mock also binds loopback. No forwarding, upstream DNS, proxy authentication, CONNECT tunneling, general destination input or real TLS handshake is implemented by the responders. The one HTTPS URL demonstration is designed to stop at a 407 challenge before TLS. The direct origin mock uses numeric loopback or reserved `.test` names mapped to the exact owned loopback address/port. Do not replace the names, targets, ports, commands or isolation boundaries. This is active local HTTP testing, not a production proxy. The shell inventory is read-only. The process creation and disposable files are temporary local state changes. No firewall, DNS, system trust, routing, security policy or persistent environment changes occur. Keep the session under 45 seconds plus the one-second kill-after safeguard for the driver; individual curl attempts have a three-second limit (four seconds for the exact roadmap command), Wget uses one try and a two-second I/O timeout with an independent five-second subprocess timeout. Requests are sequential, payloads tiny, no redirects, no retries, no concurrency of requests, no open forwarding. If the session unexpectedly fails, stop rather than retry automatically. The lab assumes a quiet isolated namespace; another local user could interact with loopback services on a shared machine. Do not run on such a machine.

### Create a private workspace

In a dedicated lab shell, first inspect only version and availability. Do not proceed if any required tool is missing or the expected GNU Wget and compatible curl options are unavailable. The script assumes Linux and compatible `ss` output; it stops if it cannot confirm listener identity. Use a fresh directory you own. The following block only inventories versions; it does not start a listener.

```bash
(
  set -e
  for tool in curl wget python3 ss timeout; do
    command -v "$tool" >/dev/null || { printf 'PENDING: missing %s\n' "$tool"; exit 1; }
  done
  curl -V | head -n 1
  wget --version | head -n 1
  python3 --version
  ss -V
  timeout --version | head -n 1
)
```

In the approved disposable lab, create a fresh private directory using `umask 077; mktemp -d` and note its exact returned path privately. Change into that exact directory (quote the path; do not guess it). Save the two complete code blocks below as `mock_api.py` and `proxy_lab.py` respectively. Inspect that the files contain exactly the supplied source and that no unrelated files are present. Do not use a directory containing credentials. The driver creates its own additional temporary workspace, uses a minimal child environment and removes that workspace on normal exit. Your two source files remain in your chosen directory for revision; do not remove any directory recursively without checking ownership and contents.

## 9. Complete controlled laboratory fixture

### 9.1 Shared origin fixture: `mock_api.py`

The following is the roadmap's original small HTTP/HTTPS mock, reproduced unchanged for consistent `/health` contract. The driver starts HTTP mode only. It prints its chosen port; the driver reads that port and checks the owning PID and exact local socket. The TLS mode is for Lesson 15 and is not used here. Other mock endpoints remain unused by this proxy-selection exercise.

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

### 9.2 Response-selection driver: `proxy_lab.py`

The second file starts two local responders A and B with different JSON markers. They recognize only the exact synthetic absolute-form request targets, return markers or a 407 challenge and never contact another endpoint. This is intentionally not a forwarding proxy: it tests selection, not real relay behavior. It demonstrates the difference between direct origin JSON and intermediary-generated JSON. The driver independently inspects socket ownership, constructs a new environment per invocation, compares curl metadata and exact parsed marker/contract, checks responder event deltas, and verifies listener and private workspace cleanup. A separate Wget comparison uses marker and event evidence. The HTTP challenge includes a syntactically appropriate challenge header; no credentials are submitted. The simulator cannot establish a tunnel. The code is supplied to run, not a requirement to learn Python internals now.

```python
import contextlib
import http.server
import json
import os
from pathlib import Path
import re
import select
import shutil
import subprocess
import sys
import tempfile
import threading

# This program is a selection simulator, NOT a forwarding proxy.
# No handler connects to any destination or relays any bytes.
assert os.geteuid() != 0, 'Run as an ordinary user in an authorized isolated lab'
TOOLS = {name: shutil.which(name) for name in ('curl', 'wget', 'ss')}
if not all(TOOLS.values()):
    raise SystemExit('PENDING: curl, GNU Wget and iproute2 ss are required')
COUNT = 0

def check(condition, name):
    global COUNT
    if not condition:
        raise AssertionError(name)
    COUNT += 1
    print('PASS:', name, flush=True)

class Stub(http.server.BaseHTTPRequestHandler):
    def setup(self):
        super().setup()
        self.connection.settimeout(2)
    def log_message(self, *args):
        pass
    def respond(self, code, body, challenge=False):
        raw = json.dumps(body).encode()
        self.send_response(code)
        self.send_header('Content-Type', 'application/json')
        self.send_header('Content-Length', str(len(raw)))
        if challenge:
            self.send_header('Proxy-Authenticate', 'Basic realm="synthetic-lab"')
        self.end_headers()
        self.wfile.write(raw)
    def do_GET(self):
        # Only the exact synthetic lab target is admitted. Never forward.
        if self.path not in self.server.allowed:
            self.respond(403, {'error': 'not_allowed'})
            return
        self.server.events.append(('GET', self.path))
        if self.path.endswith('/auth'):
            self.respond(407, {'error': 'proxy_auth_required'}, True)
        else:
            self.respond(200, {'path': self.server.label})
    def do_CONNECT(self):
        if self.path != self.server.connect_target:
            self.respond(403, {'error': 'not_allowed'})
            return
        self.server.events.append(('CONNECT', self.path))
        # Deliberate challenge, never establish a tunnel.
        self.respond(407, {'error': 'proxy_auth_required'}, True)

with tempfile.TemporaryDirectory(prefix='proxy-selection-') as tmp:
    # Fresh, minimal child environment: never print or propagate real proxy values.
    env0 = {'PATH': os.defpath, 'HOME': tmp, 'LC_ALL': 'C'}
    def run(name, args, extra=None, limit=5):
        env = dict(env0)
        env.update(extra or {})
        return subprocess.run([TOOLS[name], *args], env=env, cwd=tmp,
                              stdin=subprocess.DEVNULL, capture_output=True,
                              text=True, timeout=limit)
    def listener(port, pid):
        r = run('ss', ['-H', '-ltnp', f'sport = :{port}'])
        return (r.returncode == 0 and any(
            line.split()[3] == f'127.0.0.1:{port}' and
            re.search(rf'\bpid={pid},fd=\d+\b', line)
            for line in r.stdout.splitlines() if len(line.split()) >= 5))
    with contextlib.ExitStack() as stack:
        mock = Path(__file__).with_name('mock_api.py').resolve()
        origin = subprocess.Popen([sys.executable, str(mock)], cwd=tmp, env=env0,
                                  stdout=subprocess.PIPE, stderr=subprocess.DEVNULL,
                                  text=True)
        def stop_origin():
            if origin.poll() is None:
                origin.terminate()
                try:
                    origin.wait(timeout=3)
                except subprocess.TimeoutExpired:
                    origin.kill(); origin.wait(timeout=3)
            origin.stdout.close()
        stack.callback(stop_origin)
        if not select.select([origin.stdout], [], [], 3)[0]:
            raise RuntimeError('origin startup timed out')
        port = int(origin.stdout.readline().strip())
        assert 1 <= port <= 65535 and origin.poll() is None
        check(listener(port, origin.pid), 'owned origin listener')
        hosts = ['127.0.0.1', 'lab.test', 'sub.lab.test', 'notlab.test']
        urls = {h: f'http://{h}:{port}/health' for h in hosts}
        auth_url = f'http://127.0.0.1:{port}/auth'
        stubs = []
        for label in ('A', 'B'):
            server = stack.enter_context(http.server.HTTPServer(('127.0.0.1', 0), Stub))
            server.allowed = set(urls.values()) | {auth_url}
            server.connect_target = f'lab.test:{port}'
            server.label, server.events = label, []
            thread = threading.Thread(target=server.serve_forever, daemon=True)
            thread.start()
            def stop_stub(s=server, t=thread):
                s.shutdown(); t.join(timeout=3)
                assert not t.is_alive()
            stack.callback(stop_stub)
            check(listener(server.server_port, os.getpid()), f'owned stub {label} listener')
            stubs.append(server)
        a, b = stubs
        A, B = (f'http://127.0.0.1:{s.server_port}' for s in stubs)
        print(f'Lab ports: origin={port}, A={a.server_port}, B={b.server_port}')
        def curl_case(name, host='127.0.0.1', extra=None, options=(), expected='origin',
                      path='/health', https=False, status=200, exit_code=0, connect=0):
            # Every possible direct URL resolves to the exact owned origin socket.
            # Proxy values are exclusively the two owned stubs.
            assert host in hosts and path in ('/health', '/auth')
            scheme = 'https' if https else 'http'
            url = f'{scheme}://{host}:{port}{path}'
            args = ['-q', '-sS', '--globoff', '--proto', '=http,https',
                    '--connect-timeout', '1', '--max-time', '3', '--max-filesize', '4096',
                    '--retry', '0', '--http1.1', '--write-out',
                    '\n%{http_code}|%{http_connect}|%{remote_ip}|%{remote_port}\n']
            if host != '127.0.0.1':
                args += ['--resolve', f'{host}:{port}:127.0.0.1']
            if status == 407 or https:
                args += ['--dump-header', str(Path(tmp) / 'challenge.headers')]
            before = [len(s.events) for s in stubs]
            r = run('curl', args + list(options) + [url], extra)
            raw, meta = r.stdout.rstrip('\n').rsplit('\n', 1)
            http, tunnel, addr, peer = meta.split("|")
            target = {'origin': port, 'A': a.server_port, 'B': b.server_port}[expected]
            counts = [len(s.events)-n for s,n in zip(stubs,before)]
            expected_counts = [int(expected == 'A'), int(expected == 'B')]
            if status == 407 or https:
                # Inspect selected public response metadata, never credentials.
                hdr = Path(tmp) / 'challenge.headers'
                # Header file is written by curl below for challenge cases.
                check('proxy-authenticate: basic realm="synthetic-lab"' in hdr.read_text().lower(), name + ' challenge header')
            if https:
                # A rejected CONNECT may not expose remote_ip/port after failure.
                # Independent stub event and CONNECT status establish selection.
                valid = (r.returncode != 0 and int(tunnel) == connect and
                         http == '000' and counts == expected_counts and
                         a.events[-1] == ('CONNECT', f'lab.test:{port}'))
            else:
                want = ({'status':'ok','request_id':'lab-01'} if expected == 'origin'
                        else {'error':'proxy_auth_required'} if status == 407
                        else {'path': expected})
                valid = (r.returncode == exit_code and int(http) == status and
                         int(tunnel) == 0 and addr == '127.0.0.1' and int(peer) == target and
                         json.loads(raw) == want and counts == expected_counts)
            check(valid, name)
            print(f'  curl={r.returncode} HTTP={http} CONNECT={tunnel} selected={expected} events={counts}')
        curl_case('clean child environment is direct')
        curl_case('lowercase http_proxy', extra={'http_proxy': A}, expected='A')
        curl_case('uppercase HTTP_PROXY ignored by curl', extra={'HTTP_PROXY': A})
        curl_case('ALL_PROXY fallback', extra={'ALL_PROXY': A}, expected='A')
        curl_case('lowercase all_proxy fallback', extra={'all_proxy': A}, expected='A')
        curl_case('scheme-specific variable overrides ALL_PROXY', extra={'http_proxy': B,'ALL_PROXY': A}, expected='B')
        curl_case('explicit proxy overrides environment', extra={'http_proxy': A}, options=('--proxy', B), expected='B')
        curl_case('lowercase no_proxy exact numeric', extra={'http_proxy': A,'no_proxy': '127.0.0.1'})
        curl_case('uppercase NO_PROXY exact numeric', extra={'http_proxy': A,'NO_PROXY': '127.0.0.1'})
        curl_case('lowercase no_proxy wins over uppercase', extra={'http_proxy': A,'no_proxy': 'lab.test','NO_PROXY': '127.0.0.1'}, expected='A')
        curl_case('explicit noproxy star overrides inherited test selection', extra={'http_proxy': A}, options=('--noproxy','*'))
        curl_case('explicit empty noproxy enables stub selection', extra={'http_proxy': A,'no_proxy': '*'}, options=('--noproxy',''), expected='A')
        curl_case('CIDR matches literal IP', extra={'http_proxy': A,'no_proxy': '127.0.0.0/8'})
        curl_case('CIDR does not match resolved DNS name', host='lab.test', extra={'http_proxy': A,'no_proxy': '127.0.0.0/8'}, expected='A')
        curl_case('domain suffix matches child', host='sub.lab.test', extra={'http_proxy': A,'no_proxy': '.lab.test'})
        curl_case('domain suffix matches apex', host='lab.test', extra={'http_proxy': A,'no_proxy': '.lab.test'})
        curl_case('domain suffix does not match unrelated name', host='notlab.test', extra={'http_proxy': A,'no_proxy': '.lab.test'}, expected='A')
        curl_case('HTTP proxy authentication challenge', extra={'http_proxy': A}, expected='A', path='/auth', status=407)
        curl_case('HTTP 407 with fail-with-body', extra={'http_proxy': A}, options=('--fail-with-body',), expected='A', path='/auth', status=407, exit_code=22)
        curl_case('HTTPS_PROXY selected for HTTPS and CONNECT rejected', host='lab.test', extra={'HTTPS_PROXY': A}, expected='A', https=True, connect=407)
        # Exact roadmap direct-only command, with owned synthetic proxy in child.
        before = [len(s.events) for s in stubs]
        direct = run('curl', ['-q','--noproxy','*','--max-time','4','-fsS',urls['127.0.0.1']], {'http_proxy':A})
        check(direct.returncode == 0 and json.loads(direct.stdout) == {'status':'ok','request_id':'lab-01'} and before == [len(s.events) for s in stubs], 'exact roadmap direct-only loopback command')
        # Wget comparison; no redirects, no credentials, one attempt, tiny mock payload.
        def wget_case(name, extra, options, expected):
            before = [len(s.events) for s in stubs]
            r = run('wget', ['--no-config','--no-netrc','--tries=1','--timeout=2',
                             '--max-redirect=0','-q','-O','-',*options,urls['127.0.0.1']], extra)
            want = {'status':'ok','request_id':'lab-01'} if expected == 'origin' else {'path':expected}
            check(r.returncode == 0 and json.loads(r.stdout) == want and
                  [len(s.events)-n for s,n in zip(stubs,before)] ==
                  [int(expected=='A'),int(expected=='B')], name)
            print(f'  wget={r.returncode} selected={expected}')
        wget_case('Wget lowercase http_proxy', {'http_proxy': A}, (), 'A')
        wget_case('Wget lowercase no_proxy', {'http_proxy': A,'no_proxy':'127.0.0.1'}, (), 'origin')
        wget_case('Wget explicit no-proxy for owned lab', {'http_proxy': A}, ('--no-proxy',), 'origin')
        wget_case('Wget ALL_PROXY is not curl fallback', {'ALL_PROXY': A}, (), 'origin')
        ports = [port, a.server_port, b.server_port]
    for p in ports:
        r = run('ss', ['-H','-ltn',f'sport = :{p}'])
        check(r.returncode == 0 and not r.stdout.strip(), 'owned listener removed')
check(not Path(tmp).exists(), 'private workspace removed')
print(f'FINAL: {COUNT} assertions passed')
```

### 9.3 Run the driver

From the fresh private source directory, as an ordinary user (not root), after confirming authorization and the exact source, run:

```bash
(
  set -eu
  umask 077
  [[ $(id -u) != 0 ]] || { printf 'Ordinary user required\n'; exit 1; }
  [[ -f mock_api.py && -f proxy_lab.py && ! -L mock_api.py && ! -L proxy_lab.py ]] || exit 1
  timeout -k 1s 45s python3 proxy_lab.py
)
```

A successful final line is `FINAL: 35 assertions passed` in the tested version. That count includes setup, selected public challenge headers and cleanup, not 35 network requests. Do not assume success merely because the process exits zero: read the named checks and compare them with your predictions. A missing assertion or a timeout means the lab is incomplete. No production proxy was used, no upstream connection was made, and no actual forwarded traffic or TLS relay was validated. If the observed output differs, capture only the relevant synthetic check label and status. Do not run again without investigating why the check failed. If the outer timeout interrupts execution, normal Python cleanup is not guaranteed: stop and use the isolated lab's console to verify the exact owned processes/ports recorded by the driver before cleaning up. The driver does not grant permission to kill any unrelated PID or service. Recreate the disposable VM if ownership or cleanup is uncertain. Never use broad process termination or clear machine-wide proxy settings.

## 10. Guided activities: predict, observe, interpret

Complete these eight activities in order. Activities 1–7 use the same single driver run; do not rerun the entire suite for each activity. Activity 8 uses a paper scenario and the cleanup evidence. The table is an **expected** result for compatible versions, not a claim about your own run. If the installed version behaves differently, mark that result unverified or unexpected, retain the other observations, and consult its local help and approved documentation. Do not change the fixture to force agreement.

**Activity 1 — Inventory and path model.** Run the presence-only block in §4 and the version block in §8. Draw the direct and proxy-mediated paths for the synthetic case. For every step identify whether it is observational, active or a temporary state change. Explain why an environment variable does not change a kernel route. Record only variable presence, version and the expected endpoint categories; the inventory is not proof of what another program inherited.

**Activity 2 — Direct versus selected intermediary.** Before running the driver, predict `clean child environment is direct`, `lowercase http_proxy` and `exact roadmap direct-only loopback command`. The direct case should match the original mock health JSON. The A case should return the marker `{"path":"A"}` rather than healthy origin content. For the exact roadmap invocation `curl -q --noproxy '*' --max-time 4 -fsS "$BASE/health"`, BASE must refer to the verified loopback origin and must never refer to an outside endpoint. The driver runs this invocation with a synthetic proxy assignment and confirms no responder events. This is the only context here where the broad no-proxy wildcard is permitted. Do not apply it to organization-managed access.

**Activity 3 — Case, fallback and precedence.** Predict lower `http_proxy`, upper `HTTP_PROXY`, `ALL_PROXY`, lower `all_proxy`, scheme-specific plus fallback, and explicit proxy options. Compare the A/B markers and peer endpoints. If two settings disagree, the test demonstrates one particular implementation's selection; it is not a recommendation to maintain conflicting settings. Explain the CGI security reason for uppercase HTTP exception. Compare the Wget result for the same uppercase fallback; identify the exact tested version.

**Activity 4 — Exclusions and domain boundaries.** Predict both exact numeric exclusions, conflicting nonempty lower and upper exclusions, wildcard, empty explicit exclusion list, `.lab.test` apex/child/nonmatch. Use expected events to show that an excluded request reaches the origin directly in the authorized fixture, whereas a nonmatch reaches the simulator. Distinguish an empty explicit list from an unset value. Avoid printing or editing real no-proxy configuration. For a possible approved real policy, propose the narrowest reviewed match; do not apply it.

**Activity 5 — CIDR and DNS-location reasoning.** Predict the two cases with `127.0.0.0/8`: one URL contains a literal IPv4 address, the other contains `lab.test` mapped to loopback by curl. Observe that the numeric case selects the origin, while the named case selects A. Draw where lookup would occur in a genuine forward proxy. The simulator does not resolve upstream names; the observation is about curl's selection before a remote DNS lookup, not proof of remote DNS behavior. No external DNS traffic is required. Explain why comparing a local `getent` result with `NO_PROXY` may be insufficient.

**Activity 6 — Proxy authentication and CONNECT.** Predict a synthetic HTTP 407 with default curl, then with `--fail-with-body`; observe status and body separately. The challenge header is validated from the response. Predict an HTTPS URL with `HTTPS_PROXY` set to the local simulator: the CONNECT request reaches A, which refuses with 407. Verify the CONNECT status separately from the final origin HTTP response. No TLS session, origin request, successful authentication or tunnel occurred. Do not attempt to provide credentials, use an alternative path or disable verification. Explain how you would escalate an unexpected corporate 407 without revealing a password.

**Activity 7 — Wget comparison.** Predict the lowercase `http_proxy` and `no_proxy` cases and the explicit `--no-proxy` case. The driver uses `--no-config`, `--no-netrc`, `--tries=1`, `--timeout=2`, `--max-redirect=0` and `-O -` for the small synthetic response only, with an independent subprocess limit. Wget's `ALL_PROXY` result differs from curl on the tested version. Explain why reading one tool's manual is not sufficient to configure every program. Do not infer all Wget uppercase, SOCKS or CIDR rules from these four tests.

**Activity 8 — Synthesize and verify recovery.** Review the final owned-listener removal and workspace-removal assertions. Verify that there has been no change to parent-shell proxy settings (the driver constructs separate child environments; optionally compare the presence-only inventory, not values). If the original application error persists in an actual workplace, identify the responsible network or service owner and collect approved redacted evidence, not credentials or broad config dumps. Produce a small diagnostic report with observations, inference, confidence and unresolved questions. For this activity, retain the simulator's synthetic log only as long as needed; check the two known source files and remove only those you no longer need from the private source directory. If removal of the now-empty directory is desired, `rmdir` on the verified directory is safer than a recursive deletion.

| Selected case | Expected peer / result | Independent check |
|---|---|---|
| No synthetic proxy settings | Origin, HTTP 200 | Original mock JSON, no A/B event |
| Lowercase HTTP proxy A | A, HTTP 200 | A marker and one event |
| Uppercase HTTP_PROXY only (curl) | Origin | Original mock JSON |
| ALL_PROXY A, http_proxy B | B | B marker and event |
| Exact no_proxy for literal loopback | Origin | No responder event |
| `.lab.test` with `notlab.test` | A | A event, absolute URI admitted |
| CIDR matching literal loopback | Origin | Independent peer and JSON |
| CIDR with mapped hostname | A | A event; no direct origin request |
| Proxy HTTP challenge default curl | HTTP 407, curl 0 | Challenge and expected error JSON |
| Proxy HTTP challenge with failure option | HTTP 407, curl 22 | Error JSON retained |
| Rejected CONNECT | CONNECT 407, nonzero curl, no final HTTP status | CONNECT event and challenge |
| Wget ALL_PROXY alone | Origin on tested GNU Wget | Mock JSON and no event |

## 11. Troubleshooting method and evidence interpretation

Use this sequence when diagnosing a real authorized service with the responsible owner. Do not directly test a real proxy or bypass it without permission. If the intended path is unknown, stop before initiating traffic and obtain the approved configuration. Record the relevant tool version, target class (synthetic or approved), process context, permitted expected path and time. Decide what evidence is needed before running any command. Observe tool and configuration presence first. Use numeric/status-only or owner-approved sanitized diagnostics. Confirm connection endpoint through scoped socket or transfer metadata when available. Determine which component responded. Validate TLS and expected identity where relevant, then inspect HTTP and application contract. Compare with independently available proxy/origin evidence, never assume a marker proves health.

| Symptom | Possible interpretation | Next safe check |
|---|---|---|
| Curl exit 5 | Proxy name resolution failed | Verify approved proxy name and client resolver context |
| Curl exit 6 | Could not resolve host (where client performs lookup) | Review intended path, resolver and exact host; not proof of upstream DNS failure |
| Curl exit 7 | Failed to connect to selected peer | Determine whether peer is proxy or origin; inspect authorized route and owner-provided listener evidence |
| Curl exit 28 | Operation timed out | Identify phase, timeout and proxy/origin logs; do not blindly increase limits |
| HTTP 407 | Proxy authentication challenge | Review challenge scheme and approved credential mechanism with owner |
| CONNECT 403/407 | Tunnel refused/challenged | Verify approved destination and policy; no tunnel established |
| Curl exit 56 | Receive/connection-related failure; can include refused CONNECT | Inspect CONNECT and transfer status, not exit alone |
| Curl exit 60 | Certificate verification problem | Determine TLS layer; verify intended name, dates and approved trust |
| HTTP 502/503/504 | Intermediary or service error | Correlate with proxy/origin evidence, not automatic retries |
| HTTP 200 but unexpected body | Proxy-generated content, degraded app or different response | Validate expected contract, content and authorized origin evidence |
| `NO_PROXY` seems ignored | Case conflict, unsupported syntax, wrong URL host or different client | Version and config review in approved lab |

`%{http_code}` is the final HTTP status observed by curl, not its process exit code. `%{http_connect}` is the status of a CONNECT response when one is available. `000` in curl metadata is a reporting sentinel, not an HTTP protocol code. In the simulator, ordinary HTTP 407 returns curl 0 unless an appropriate failure option is applied; a rejected CONNECT returns nonzero even though the proxy produced a real HTTP response. This is why a script must evaluate all relevant fields rather than only `$?`. Curl's `--fail` and `--fail-with-body` are useful in many HTTP cases, but do not substitute for independently checking expected status, origin identity and response schema. A program could also make no new connection because it reused a previous one, so a live `ss` snapshot may miss short-lived connections. The driver avoids this by using fresh invocations and responder-side counters.

```text
Is the expected path known and authorized?
  no -> stop and obtain policy/owner guidance
  yes -> inspect tool version + settings presence + actual process context
         -> identify expected peer and allowed diagnostic scope
         -> observe bounded transfer or approved existing evidence
         -> did connection reach expected peer?
             no -> distinguish config, DNS, routing and policy; escalate
             yes -> proxy challenge / CONNECT status if applicable
                    -> applicable TLS verification -> HTTP status -> body contract
                    -> compare independent evidence, classify uncertainty
```

A useful evidence record has: timestamp; test ID; tool/version; expected path and approval; set/unset names (no values); selected peer category; exit code, HTTP and CONNECT status; whether expected body contract passed; observed server-side counter (if you own the lab); cleanup result; unresolved items. Preserve evidence before altering an approved configuration. In real infrastructure, identifiers and paths themselves can be sensitive. Use placeholders in shared reports and never include credentials, raw authorization headers, sensitive URLs, private proxy addresses or full environment dumps. If you need such data, use the organization's protected channel with minimal disclosure. Expected outputs are not evidence of an executed command; explicitly label skipped and blocked tests.

## 12. Engineering applications, resource trade-offs and compatibility

**Software and backend engineering:** a build or package fetch may inherit proxy settings from a CI runner while the developer's shell uses another path. An allowed artifact cache can reduce repeated transfers. Validate artifact integrity using Lesson 14; proxy caching and a successful status do not establish provenance or freshness. Avoid embedding credentials in container layers or build logs. Review egress policy with infrastructure owners instead of modifying network settings ad hoc.

**Data engineering:** dataset acquisition jobs may run in a scheduler with independent environment configuration. Proxy limits, permitted destinations and timeouts can affect large downloads. Estimate storage and transfer requirements, use trusted manifests, and validate resumes independently. The route to the proxy and the proxy's route to storage are separate. If the proxy fails partway, do not publish partial data or assume `wget -c` authenticates the existing prefix.

**ML engineering and MLOps:** a model registry or package repository may be accessible through a managed proxy from a workstation but not a container or training node. Check execution context, allowed endpoint, trust and credential policy. Do not open unrestricted public access or disable certificate validation. A readiness check must verify the intended service response, not an intermediary-generated success page. Distinguish artifact caches from inference API responses, which may contain sensitive data and be subject to separate policy.

**Generative AI and agent engineering:** external LLM APIs, embedding endpoints and tool calls may share proxy infrastructure. Inconsistent proxy selection can cause retries, latency, failures and operational cost. A proxy can be an approved egress-control point, but it is not automatically a safe place to cache prompts or responses. Never expose credentials or private prompts in traces. Do not assume cached requests are billable or nonbillable; consult actual service contracts. Apply Lesson 13 retry and idempotency controls and validate JSON as in Lesson 12. No real APIs are invoked here.

**SRE and infrastructure:** a central proxy can become a shared bottleneck or single point of failure. Monitor approved latency, queueing, capacity, authentication errors and upstream error rates; distinguish client-to-proxy failure from proxy-to-origin failure. Authorized service owners should manage capacity, redundancy, policy and trust rotation; such system design is outside this module. Select a tool based on its documented compatibility rather than forcing one set of environment conventions. Compare with independent health evidence before remediation.

For learners without a compatible environment: draw the two paths, fill the prediction table, interpret the supplied expected results and calculate the examples below. Clearly mark actual curl/Wget selection, challenge verification and cleanup as pending. Paper practice is valuable but does not prove execution competency. No need to buy cloud resources or install an unknown proxy server.

## 13. Worked numerical and logical reasoning

These are illustrative models, not measured network performance. Use the concepts from the subnetting, latency and timeout lessons without repeating the entire theory.

**Example A — exclusion scope.** An IPv4 `/8` has 32−8 = 24 host-position bits, so its numerical range contains 2^24 = 16,777,216 addresses. `127.0.0.0/8` spans `127.0.0.0` through `127.255.255.255`. This is a count of bit patterns, not a count of reachable services. A single IPv4 literal covers one address in the selection rule; an IPv4 `/32` also denotes one address. `127.0.0.1` is in the `/8`, and `128.0.0.1` is not. A broader domain suffix can similarly match more names than an exact expected service. Use the narrow policy appropriate to the actual client and owner; this lesson uses the broader range only as a synthetic matching test.

**Example B — distinct latency components.** In a simplified serial cold request, assume client-to-proxy connection 20 ms, proxy policy processing 5 ms, proxy-to-origin connection 30 ms, origin processing 40 ms and combined remaining transfer 15 ms. Total = 20+5+30+40+15 = 110 ms. A hypothetical direct path of 35 ms setup + 40 ms processing + 15 ms transfer totals 90 ms. Difference = 20 ms, or 20/90 × 100 = 22.22% relative to direct. Do not treat this as a prediction about real proxies. Caching, connection reuse, protocol negotiation, multiplexing, congestion and overlapped phases change the result; a proxy can be faster or slower. Do not add cumulative curl timing milestones as though they were independent phase durations.

**Example C — cost and retry bounds.** If ten logical requests each have at most one additional eligible retry, that yields at most 10×2 = 20 attempts at that layer, not necessarily 20 accepted/billable requests. With a three-second transfer cap and a five-second independent subprocess timeout, the outer process budget includes all time before exit but does not guarantee exactly five seconds of network work. The driver uses zero retries; its 20 selection curl cases, one exact roadmap curl command and four Wget commands yield 25 bounded invocations, not 25 successful origin requests. The separate challenge assertions count header checks rather than network requests. A 45-second outer timeout with one-second kill-after is a nominal 46-second termination budget, not a guarantee of instantaneous kernel/process cleanup. The actual fixture count can be recomputed from the source and compared with observed events.

**Example D — hypothetical approved artifact cache.** Suppose five jobs each need the identical immutable 8 MiB artifact. With no cache, payload from the origin is 5×8 = 40 MiB. With one successful origin fetch and four valid cache hits, origin payload is 8 MiB and 32 MiB is avoided, or 80% of that baseline. Client-side payload remains 40 MiB in this simple model. 8 MiB = 8×1,048,576 = 8,388,608 bytes. The cache adds storage and must be governed for freshness, integrity and permissions. Do not infer actual monetary savings or use this model for confidential or non-cacheable API requests.

## 14. Independent practice and mastery preparation

Complete without looking up the guided answers first; use installed documentation afterward to resolve uncertainty. Do not conduct external or state-changing tests. For unavailable tools submit a paper prediction and mark execution pending. Evidence should contain your own reasoning, not only the expected output copied from the lesson.

1. Draw a direct and an HTTP-proxy-mediated request and annotate the logical URL versus actual TCP peer.
2. Explain forward versus reverse proxy, NAT and firewall using one distinct example for each.
3. Draw a CONNECT sequence and mark when origin TLS identity is verified, including what a 407 means.
4. Compare `https_proxy=http://...` with `https_proxy=https://...` using fictional labels only. Identify each trust relationship.
5. Compare `socks5://` and `socks5h://` at awareness level. Explain why neither guarantees encrypted HTTP.
6. Predict curl's path for a hypothetical environment with `HTTP_PROXY` only, then one with lower `http_proxy` plus `ALL_PROXY`. Explain the security reason for the difference.
7. Given the synthetic exclusion `.example.test`, classify `example.test`, `a.example.test`, `notexample.test`, and `192.0.2.15` without sending requests.
8. Compute the size of an IPv4 `/24` and contrast its exclusion scope with one literal IPv4 address. Explain why a resolved hostname might not match a literal CIDR rule.
9. Explain set/unset, exported/unexported, empty value and child-only assignment. Describe how to inspect presence without revealing secrets.
10. Interpret these hypothetical outcomes: curl 0/HTTP 407, curl 56/CONNECT 407/final HTTP 000, curl 60/HTTP 000, and HTTP 200 with wrong application JSON. Do not give a one-size-fits-all root cause.
11. Explain how to investigate different proxy behavior in a systemd-managed service or container without dumping process environments or editing the service.
12. Describe an approved TLS-inspection incident response in which the presented issuer differs from the expected origin CA. Identify evidence and owner escalation; preserve verification.
13. Compare curl and Wget in the supplied test results and list at least two behaviors not established by the test. If you have the lab, compare one result from your own run with the expected table and explain any mismatch.
14. Calculate hypothetical origin payload saved when twelve jobs each use a 20 MiB immutable artifact with one approved cache fetch and eleven valid hits. State assumptions and what savings are not established.
15. Write a short incident runbook for an AI API client that fails with a proxy-related error: admission, safe observations, layered diagnosis, application verification, credential hygiene, cleanup and escalation. Keep all values fictional; do not propose a policy bypass.

## 15. Cleanup, mastery gate and downstream integration

Normal driver cleanup stops only its owned origin subprocess, shuts down its two responder threads and sockets, independently checks that the three recorded listeners are absent, and removes its temporary directory. The outer timeout limits the driver but forced termination cannot guarantee cleanup. In an isolated lab, use the console and known ownership records to inspect any leftover listener or process; if uncertain, stop and recover the disposable environment through its approved lifecycle. Do not run `killall`, change the firewall, delete arbitrary directories, alter global proxy settings or restart shared services. Parent shell settings have not been changed by the driver. Close the dedicated shell and preserve only sanitized synthetic evidence and any source files you deliberately keep. No real proxy, credential, global config or certificate is created by this exercise.

Before advancing, demonstrate the following measurable gate. This is a learner assessment, not a statement that you have passed. Mark each criterion independently as pass, needs revision or blocked. The mandatory authorization/security conditions must pass; execution-dependent items remain blocked if a compatible environment is unavailable.

| Gate | Required evidence |
|---|---|
| Conceptual model | Correct direct/proxy/CONNECT paths and DNS-location explanation without notes |
| Configuration reasoning | Correct predictions for at least six distinct case/precedence/exclusion examples, including literal CIDR vs hostname |
| Tool distinctions | Explain curl and Wget differences using exact tool versions, no universal assumptions |
| Local execution | All intended compatible fixture assertions pass, or explicitly document blockers and retry only after authorized remediation |
| Failure diagnosis | Correctly separate HTTP 407, CONNECT 407, TLS failure and wrong application body |
| Security | No real credential exposure, security downgrades or unauthorized proxy-policy changes; articulate escalation path |
| Evidence | Actual outcomes separated from expected/theoretical outputs; independent peer/response checks |
| Cleanup | Owned resources removed; parent/global environment unchanged; interrupted-run recovery explained |
| Independent understanding | Complete all fifteen questions in your own words and defend two diagnostic decisions without relying on memorized commands |

If a conceptual gate fails, revisit §§2–7 and redraw the path before another lab attempt. If a tool is absent, practice with supplied paper examples but leave the live verification requirement unresolved. If a security gate fails, stop the exercise and follow the responsible owner's incident procedure before any further practice. Do not weaken controls to pass an assessment. The following original subcategory is `SC04-SSH-Authentication-Configuration-and-Remote-Execution/`, beginning with `17-ssh-client-server-host-keys-and-known-hosts.md`. It introduces verified server identity and authenticated remote access. Later Labs 03 and Project 03 integrate HTTP/TLS and service diagnostics; Lessons 24–25 introduce authorized SSH forwarding separately, not as proxy-policy workarounds. Do not begin them until the relevant prerequisites and mastery evidence are satisfied.
