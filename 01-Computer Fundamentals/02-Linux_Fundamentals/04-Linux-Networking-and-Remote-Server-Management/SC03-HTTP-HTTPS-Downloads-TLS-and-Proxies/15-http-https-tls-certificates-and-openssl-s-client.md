# HTTP, HTTPS, TLS certificates and OpenSSL s_client

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/` (Stage 1)  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/`  
**Lesson:** 15 | **Scheduled position:** 16/57  
**Suggested study budget:** 3–5 hours, including independent practice; divide into shorter sessions as needed.

## 1. Purpose, prerequisites and outcomes

A model-serving endpoint responds on port 443, yet an inference client reports a certificate verification failure. Is the server down? Is its certificate expired, is the requested name incorrect, or is the issuing CA absent from the client's trust configuration? TCP connectivity alone cannot distinguish these conditions. The engineer must verify the identity of the service and the secure transport before sending any application secrets. The lesson develops this skill using an isolated, disposable HTTPS mock instead of a real service.

Prerequisites: Stage 0 network and security fundamentals; Module 02 filesystem permissions, process ownership and SHA-256 verification; SC01 interfaces, addresses, NSS/DNS and routes; SC02 listening sockets and TCP tests; SC03 lessons 11–14 HTTP methods/status, query construction, request validation, deadlines, retries and artifact integrity. You need to be able to quote a shell variable, interpret an exit status, create a private directory and distinguish a listening socket from a successful application operation. If these are not comfortable, revisit the relevant earlier lesson. The supplied Python is a lab tool, not a new programming prerequisite.

At the end, you should independently be able to:

- Describe how TLS changes HTTP communication and what it does not protect.
- Trace a typical full certificate-authenticated TLS handshake and distinguish key agreement, signature verification, certificate path validation, service identity and application authorization.
- Interpret a leaf certificate, intermediate CA, trust anchor, SAN, dates, fingerprint and negotiated protocol/cipher.
- Explain the difference between connecting to an address, sending SNI and verifying the expected name.
- Use bounded `openssl s_client`, `openssl x509`, `openssl verify` and curl tests without disabling validation.
- Reproduce correct lab trust/name, wrong name and missing trust; isolate validity errors with offline time-based validation.
- Independently check HTTP status and application payload after verified TLS, handle failures without security downgrades, and remove throwaway resources.

This is foundational operational TLS troubleshooting. Production certificate issuance, ACME automation, CA administration, HSMs, certificate transparency monitoring, advanced cryptographic mathematics, mTLS deployment, service-mesh configuration and reverse proxy design belong to later roadmaps. Lesson 16 covers proxy configuration; Lesson 34 integrates API-health contracts.

## 2. HTTP and HTTPS: what changes and why

HTTP defines requests, methods, fields, representations and responses. HTTPS is HTTP carried over authenticated secure transport using TLS. It preserves HTTP semantics while adding protections for the messages in transit. HTTP/1.1 and HTTP/2 HTTPS ordinarily use TLS over TCP. HTTP/3 uses QUIC over UDP with integrated TLS 1.3 handshake functionality, not the same TCP-plus-TLS stack. The lab uses HTTP/1.x over TCP on loopback.

```text
HTTP over TCP                         HTTPS over TCP
Application: GET /health              Application: GET /health
       |                                      |
       | plaintext HTTP                       | protected TLS records
       v                                      v
TCP reliable byte stream              TLS record protection + handshake
       |                                      |
IP routing                            TCP -> IP routing
       |                                      |
Link/loopback                         Link/loopback
```

A server normally listens on a socket, and the client establishes a connection. A conventional HTTP port is 80 and HTTPS port is 443, but these numbers alone do not determine the protocol. A lab HTTPS server can listen on an ephemeral high port; a service on 443 may still be misconfigured. The scheme and actual protocol behavior matter. A plain HTTP client sent to a TLS-only listener will not complete a proper HTTP exchange; do not mistake that for an application bug.

TLS provides confidentiality (an intermediary without the session keys should not be able to read protected application contents), integrity and authentication of protected messages, and in a normal certificate-authenticated HTTPS handshake, server identity when the client performs the required checks. TLS does not conceal every network observation: source/destination addresses, traffic volume, timing and typically unencrypted ClientHello metadata such as ordinary SNI may remain observable. Encrypted ClientHello is a separate capability. TLS protects between the particular TLS endpoints; if a load balancer terminates TLS, the backend leg is another connection whose protection must be assessed separately.

| Property | HTTP without TLS | Correctly verified HTTPS |
|---|---|---|
| Confidentiality in transit | Not provided by HTTP | Protected between TLS endpoints |
| Integrity in transit against active tampering | No cryptographic HTTP transport protection | Authenticated record protection |
| Service identity | Not established cryptographically by HTTP | Certificate path and expected identity, subject to trust and policy |
| Application authorization | Separate mechanism | Still separate mechanism |
| Correctness of response | Must independently validate | Must independently validate |
| Encryption at rest | Outside scope | Outside scope |

A valid HTTPS connection to an endpoint does not guarantee the endpoint is safe to use, the program is bug-free, the API key is authorized, or the model output is correct. A malicious service can have a legitimate certificate for its own name. Never send real credentials simply because a padlock or status 200 is present. Verify the intended service identity, scope and approved origin first.

## 3. TLS handshake and record protection

A full handshake agrees on cryptographic parameters and establishes shared traffic keys, authenticates the peer as appropriate, and confirms that the handshake has not been tampered with. Think of it as establishing both a protected communication channel and evidence about who is at its other end. An encrypted conversation with an unverified peer can still be insecure.

The following simplified diagram depicts a fresh TLS 1.3 full handshake with ephemeral key agreement and server certificate authentication; it omits optional extensions, HelloRetryRequest, session resumption, early data, client certificate authentication and other variants.

```text
Client                                         Server
  |----- TCP connection establishment ----------->|
  |----- ClientHello ---------------------------->|
  |      supported versions, key share, SNI       |
  |<---- ServerHello (selected parameters) -------|
  |      both derive handshake traffic secrets    |
  |<==== EncryptedExtensions ====================|
  |<==== Certificate (leaf, optional issuers) ====|
  |<==== CertificateVerify (signature) ===========|
  |<==== Finished ===============================|
  |      verify chain, expected identity,          |
  |      signature and transcript confirmation    |
  |===== Finished ==============================>|
  |<==== Protected application messages =========>|
  |      HTTP request and HTTP response            |
```

`====` indicates handshake messages protected with derived keys or subsequent application traffic; it does not mean all handshake metadata is hidden. Both endpoints derive secrets independently from negotiated key material; private keys are not sent to the peer. The certificate binds a public key to identifiers and issuer assertions. CertificateVerify proves possession of the corresponding private key by signing handshake-related data; it is not the same signature as the issuer's signature on the certificate. Finished authenticates the handshake transcript using a derived key. Record protection uses symmetric traffic keys and authenticated encryption; the certificate's RSA or elliptic-curve key is not ordinarily encrypting every HTTP body. Ephemeral Diffie–Hellman key agreement is commonly used in a full modern handshake and can provide forward secrecy when ephemeral secrets are destroyed; it does not protect against a currently compromised endpoint. Resumption can omit fresh certificate messages and uses previously established trust/session material. Do not infer the entire handshake from a single diagnostic line.

TLS 1.2 has different handshake message ordering, cipher-suite definitions and protection boundaries; TLS 1.3 modernizes the design and eliminates many legacy constructions. SSL and TLS 1.0/1.1 are obsolete for normal modern service use. Use organization-approved current TLS policies, ordinarily TLS 1.3 and permitted TLS 1.2 compatibility. A protocol-version alert may mean no mutually supported secure version, incompatible cryptographic policy or a wrong endpoint. Do not lower security policy to make a connection pass. Check the effective versions at both endpoints and fix the configuration through the owning team. `openssl s_client -tls1_2` and `-tls1_3` select exact versions in the controlled test, not a recommended production downgrade workflow. A negotiated TLS 1.3 suite such as `TLS_AES_256_GCM_SHA384` names record protection and the associated hash; it does not by itself name the server certificate signature algorithm or key exchange group.

SNI (Server Name Indication) is a ClientHello extension that can help a server select the certificate and virtual service appropriate for a DNS name on a shared listener. ALPN (Application-Layer Protocol Negotiation) lets peers select an application protocol such as HTTP/2. Neither extension proves application health. A simple mock may have only one certificate and no ALPN selection; lack of ALPN does not alone mean a TLS handshake failed. A production HTTPS service can support HTTP/1.1 without negotiated HTTP/2.

## 4. Certificates, public-key infrastructure and trust paths

A certificate is signed structured metadata (commonly X.509) containing public identity and key information. A private key must remain under its authorized owner's control. A Certificate Authority (CA) issues certificates under an appropriate identity validation policy, signing data with its private key. A certificate trust store holds trust anchors and associated trust policy. Trusted anchors are established independently of the server being contacted, not simply accepted because the server sent them. A browser, curl build, container, JVM and OS may use different trust stores.

```text
Certificate path (conceptual production example)

  Local, independently trusted root CA / anchor
          |  signs issuing CA certificate
          v
  Intermediate CA certificate (CA=true)
          |  signs service certificate
          v
  Leaf certificate (server authentication, SAN=api.example.test)
          |  binds public key + identities
          v
  Server proves possession of corresponding private key in handshake

  Server usually sends leaf + intermediates; client already has
  appropriate trust anchor, constructs and validates a path.
```

This is a simplified hierarchy, not a claim there is a unique path. Cross-signing, alternate intermediates, local policies and cached issuers can produce other valid paths. A trust anchor need not be the last certificate transmitted; servers typically need not send the root. Adding the server-supplied root to trust just because it appeared in a transcript defeats the independent trust decision. Distinguish *path construction* (find a potential route from leaf to trusted anchor) from *path validation* (verify signatures, dates, issuer/CA constraints, key usage, purposes, name constraints and applicable policy). Intermediates are not implicitly trusted merely because they are available to build a path. A missing intermediate may cause a path failure even if the root is trusted; client caches and issuer-fetching capabilities vary. No need to install or download a new CA just to diagnose an incomplete chain. The server owner must deploy the correct chain, or the trust owner supply approved trust material through established processes.

| Field | What it tells you | What it does not prove |
|---|---|---|
| Subject | Certificate subject information | That the expected DNS name matches |
| Issuer | Issuer identity metadata | That issuer is a trusted anchor |
| Serial | Identifier under issuer's namespace | Globally unique service ID |
| Public key | Key type and public key material | Private key possession by peer, without handshake |
| Not Before / Not After | Certificate validity interval | Correct clock, trust or name |
| SAN | Typed identifiers, including DNS and IP | Valid trust path by itself |
| Basic Constraints | CA status and possible path length constraints | Trusted issuer by itself |
| Key Usage / Extended Key Usage | Permitted key uses and purposes | Successful application authorization |
| Signature algorithm | Algorithm used to sign certificate | Negotiated TLS record cipher |
| SHA-256 fingerprint | Digest of DER-encoded certificate | Authorization or authenticity without trusted reference |

PEM is a text encoding of DER data using base64 and boundary lines; it is not encryption. The `cert.pem` used here contains public certificate material. `key.pem` contains an unencrypted private key and must never be exported to evidence, a repository, chat, log or portfolio. Do not use a production key for experiments. A certificate fingerprint is not the SHA-256 of the literal PEM text; whitespace and line endings can alter a PEM-file hash without altering the DER certificate fingerprint. Compare like representations. A fingerprint change can be ordinary certificate rotation, but an unexpected change is evidence to investigate with the owner, not a reason to trust the replacement automatically.

A self-signed certificate signs itself with its corresponding key. The lab explicitly uses a freshly generated self-signed certificate as its local trust reference for individual commands. This is not a public CA chain, not production CA deployment, and does not imply every self-signed cert is trusted. Self-issued (subject equals issuer) alone does not prove self-signature. In the lab you generated and protected the reference before connecting, so trust is scoped and independently established. Production trust requires approved CA and lifecycle management. Revocation policies, CRL/OCSP behavior and short-lived credentials differ by client; do not claim full revocation checking just because OpenSSL reports a successful path. In the exercise no revocation infrastructure is implemented or contacted.

## 5. Service identity: connection address, SNI and SAN

A reference identity is the name or IP address the client intends to authenticate (normally derived from the authorized URL or service configuration, not a name learned from the returned certificate). The SAN extension can contain multiple typed names. For DNS service identity, look for a matching dNSName SAN; for a literal IP reference, look for an appropriate iPAddress SAN matching that address. A DNS SAN containing `lab.test` is not an IP SAN for `127.0.0.1`, even if `lab.test` resolves to that IP. Modern service-identity rules use SAN, not Common Name as a fallback. Some implementations still support legacy CN fallback under certain conditions; do not rely on it. Wildcards are constrained, not arbitrary regular expressions: an eligible `*.example.test` can match `a.example.test` but not `example.test` or `a.b.example.test`. Policy or application-specific matching requirements can be stricter.

```text
Desired HTTPS URL: https://lab.test:PORT/health
                   |        |       |
                   |        |       +--> HTTP resource after verified TLS
                   |        +----------> actual listener port
                   +-------------------> expected DNS identity lab.test

Explicit lab address override: 127.0.0.1 (no external DNS lookup required)
TCP endpoint:                  127.0.0.1:PORT
ClientHello SNI:               lab.test
Identity validation target:    lab.test
Certificate SAN:               DNS:lab.test
```

The address is a delivery instruction. SNI helps choose a certificate. Name validation tests whether the certificate is appropriate for the intended service. Trust validation checks the path and policy. All three can be independently correct or wrong. `openssl s_client -connect 127.0.0.1:PORT -servername lab.test -verify_hostname lab.test` intentionally separates these inputs. The `-servername` flag alone does not enable expected-name matching; `-verify_hostname` performs the DNS-name check (with the implementation's matching rules), while `-verify_ip` performs an IP identity check. For the positive case supply the known lab CA file and strict error handling. A wrong name can be tested with the same address, same trust and same SNI but an alternate expected name. This isolates the identity failure. A multi-certificate SNI selection exercise would require a different fixture; the supplied mock always presents its one configured certificate, so it does not test SNI-based virtual-host selection.

Curl's `--resolve 'lab.test:PORT:127.0.0.1'` provides a scoped address mapping for the hostname/port combination; the URL name still drives hostname verification and normal HTTPS SNI. It does not install a DNS record, edit hosts, or disable TLS verification. The override must refer to the verified fixture, not to an unapproved service. The hostname must remain in the URL. Using a literal IP URL and only changing the HTTP Host header is not equivalent: TLS precedes HTTP, and curl would verify the IP reference. DNS success is also not proof of service identity; DNS tells the client where to try connecting, not whether the resulting certificate is valid.

## 6. Certificate validity, clock and lifecycle

Certificate validity uses absolute time (UTC representation in common diagnostic tools). A certificate is not valid before its `notBefore` time or after its `notAfter` time, according to the verifier's applicable rules. The path certificates also need applicable validity checks. Incorrect wall-clock time can make a good certificate appear not yet valid or expired; timezone display differences alone need not mean the underlying instant is wrong. Inspect `date -u` in the authorized environment and compare against an approved time source; do not reset clocks, stop NTP or change certificate validation policy to make a test pass. Clock synchronization and systemd-timesyncd/chrony administration are outside this lesson. VM suspension, snapshot restore, host synchronization issues and container time behavior can matter. A successful connection does not show how close expiry is; expiration monitoring and renewal verification are separate operational responsibilities.

For a public lab certificate already obtained through the trusted fixture, `openssl x509 -in cert.pem -noout -dates` displays both times; `-checkend 86400` evaluates whether the certificate expires within the next nominal 24 hours (exit 0 if it does not, nonzero if it does, or on error). It is an expiry-horizon check, not a chain/identity/notBefore validation. The lesson harness tests 0 and 172800 seconds. `openssl verify -attime UNIX_SECONDS ... cert.pem` validates the certificate path as of a specified offline instant. It does not change the system clock and does not establish a live connection. Use it only for the generated lab certificate to demonstrate both pre-validity and post-expiry rejection, not to accept an expired production certificate. For a real expired certificate, confirm system time, report the affected endpoint and renewal ownership, and have the authorized owner renew/redeploy and verify the new chain and name through the same client path. Do not blindly add expired or unrelated certificates to trust.

## 7. Command reference and interpretation

Use `openssl version`, `openssl s_client -help`, `openssl x509 -help`, `openssl verify -help`, `curl --version` and the installed manuals to determine supported behavior. Examples target OpenSSL 3.x with the shown flags, curl with HTTPS, a standard Linux shell, GNU timeout and iproute2. A version check is not proof the corresponding service configuration is correct. The controlled examples below are expressed as argument templates; the executable fixture supplies its own generated port and file paths.

| Command/option | Meaning and operational caveat |
|---|---|
| `openssl s_client -connect ADDRESS:PORT` | TLS client to the indicated endpoint; numeric IPv4 avoids DNS for this lab |
| `-servername NAME` | Sends DNS SNI; does not itself verify identity |
| `-verify_hostname NAME` | Checks expected DNS identity; supply correct name independently |
| `-verify_ip ADDRESS` | Checks an IP identity, not a DNS mapping |
| `-verify_return_error` | Stops on certificate verification errors rather than continuing diagnostic handshake |
| `-CAfile cert.pem` | Supplies trust material for this OpenSSL invocation; with supported `-no-CApath -no-CAstore`, excludes those other defaults in the lab |
| `-no-CAfile -no-CApath -no-CAstore` | Deliberately empty default trust for a **strict negative local test**; not a production workaround |
| `-showcerts` | Displays certificate list received from the server; not a verified path |
| `-brief` | Shorter negotiation diagnostics, generally on stderr; still protect diagnostic output |
| `-tls1_2`, `-tls1_3` | Exact protocol-selection tests for the owned fixture |
| `openssl x509 -in cert.pem -noout -subject -issuer -dates -ext subjectAltName` | Public certificate metadata inspection, offline; no trust decision |
| `openssl x509 -in cert.pem -noout -sha256 -fingerprint` | DER certificate digest, not arbitrary file checksum |
| `openssl verify -CAfile cert.pem -purpose sslserver -verify_hostname lab.test cert.pem` | Offline path and purpose/name verification; no live key possession or service proof |
| `curl --cacert cert.pem` | Supplies a known certificate bundle for this invocation; default additional trust sources depend on backend/configuration |
| `curl --resolve HOST:PORT:ADDRESS` | Supplies a per-invocation address mapping; preserves URL identity |
| `curl -q` (first option) | Disables implicit startup curl config; does not erase all environment influences |
| `curl --connect-timeout 2 --max-time 4` | Bounded establishment and transfer, not repeated attempts |
| `timeout -k 1s 8s ...` | Independent process duration safeguard, not a network packet-count cap |

In `s_client`, merely seeing a certificate, a cipher or a completed handshake is not sufficient. It is a diagnostic utility with behavior that can continue after verification errors unless strict error handling is requested. Do not use that permissive behavior as a normal test or a way to accept an invalid peer. Use `-verify_return_error`, appropriate trust and explicit identity checks together. Inspect actual process status immediately, then negotiation and verification results. A successful `Verify return code: 0 (ok)` is meaningful only in the context of the checks actually requested. It does not prove a name check was configured, all revocation policies applied, or an HTTP response was valid. The utility can finish with a different nonzero status due to other I/O or handshake errors; do not force a pass solely because a verification line appears. EOF on stdin can cause the diagnostic client to close; this is not a real HTTP GET. Full transcripts may include session identifiers, tickets or secret material, so the executable fixture extracts only selected public metadata and safe status lines. Do not enable key logging or attach raw trace/session outputs to a portfolio.

Expected categories (actual messages vary by implementation): unknown issuer or self-signed certificate not trusted; missing issuer/intermediate; certificate expired; not yet valid; hostname mismatch; IP mismatch; unsupported protocol/handshake alert; connection refusal; timeout. OpenSSL certificate error codes and process exit codes are different domains. Curl exit 60 commonly means peer certificate verification failed, 35 a TLS connection/handshake error, 7 connection failure and 28 timeout. Curl's `http_code=000` is not a valid HTTP status; it indicates no HTTP response status recorded in the examples. A TLS failure can occur before HTTP authentication is reached. An HTTP 401 or 403 after verified TLS should lead to credential/authorization diagnosis, not TLS-policy changes.

## 8. Laboratory admission and resource contract

Use only a disposable, authorized Linux VM or similarly isolated local lab with an ordinary unprivileged account. Do not run in production, on a shared corporate host or on an environment where another user can connect to your loopback fixture. Loopback is local to the network namespace, not a security boundary from other processes in that namespace. Confirm the intended local environment, tool ownership, system time, that Python/OpenSSL are trusted installed tools and no environment policy prohibits temporary local listeners. No package installation, root privileges, external endpoint, real token, GPU, paid API, global CA trust modification, `/etc/hosts` edit, firewall change, clock change or certificate verification bypass is required. If isolation, authorization, commands, exact options or a recovery plan are missing, stop active testing and use the supplied conceptual activities. A blocked test is not a negative certificate result. On an isolated machine create a private empty directory and save only the two supplied files; avoid an editor's cloud sync, backup or automatic publishing of transient keys. Confirm there are no valuable files named like the fixture's sources. The script creates its own separate unique temporary directory, uses `umask 077`, validates key mode, selects a kernel-assigned port, validates the listener's PID/endpoint, and contacts only that fixture. It runs nine bounded live client invocations (six strict diagnostic connections and three HTTPS GET attempts), no automatic redirects/retries, plus local certificate checks. The overall process cap is 60 seconds with one-second kill grace; per-tool deadlines are shorter. Each connection is sequential. Do not repeat tests rapidly. Use no arbitrary network target and do not try to force support for an unavailable protocol. On unexpected failure, stop, check the owned PID and private workspace, and record sanitized evidence; never terminate unrelated services. A forced kill can prevent finally/temporary directory cleanup: inspect and remove only your specific verified throwaway directory after confirming the process stopped. Normal file deletion is not cryptographic erasure on snapshot or journaled storage; that's why only disposable keys are used.

Start in a new Bash session, and execute this preflight before creating the supplied sources. If any tool is missing, do not install software on a primary host just to satisfy the lesson.

```bash
for tool in openssl curl python3 ss timeout; do
  command -v "$tool" >/dev/null || { printf 'PENDING: %s missing\n' "$tool"; exit 1; }
done
[ "$(id -u)" -ne 0 ] || { printf 'Use unprivileged lab account\n'; exit 1; }
openssl version
curl --version | head -n 1
date -u '+%Y-%m-%dT%H:%M:%SZ'
umask 077
```

Use an otherwise clean dedicated shell, review installed manuals and local policy, and keep the working location private. The script removes optional proxy/trust override and TLS keylog variables only from child environments; it does not modify the parent shell or system trust. This scope is authorized only for the local fixture, not organizational proxy avoidance. A provider/backend configuration can still influence trust and protocol behavior. The runtime must be trusted; this is not a sandbox against malicious local code.

## 9. Supplied laboratory: exact shared mock and verification harness

The first file is the module's original shared mock, unmodified. Save it as `mock_api.py`. Its `--tls` branch loads `cert.pem` and `key.pem` from its current directory, binds only IPv4 loopback and prints its actual ephemeral port. It is not a hardened concurrent server and has no real authentication, inference or external services. The driver below creates the lab files in a private directory and starts only the TLS branch. No private material is supplied or reused. Read the fixture once before running; the Python details are provided for reproducibility, not required as a programming lesson.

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

Save the second file as `tls_lab.py` alongside `mock_api.py` in the same private source directory. Its subprocess calls use argv lists rather than interpolated shell strings. It captures OpenSSL output in memory, verifies expected status and reason, and prints a small safe subset. The temporary directory and the generated certificate/private key are removed after normal completion; the supplied source files remain. If a check fails, it stops rather than claiming success. An actual exit 0 from the whole driver establishes only the assertions coded for that environment. Read the code and predict each result first.

```python
"""Run only in an admitted disposable local Linux lab; no public traffic."""
import hashlib
import json
import os
from pathlib import Path
import re
import select
import shutil
import ssl
import stat
import subprocess
import tempfile
import time

os.umask(0o077)
if os.geteuid() == 0:
    raise SystemExit("Use an unprivileged lab account.")
source = Path(__file__).resolve().with_name("mock_api.py")
if not source.is_file():
    raise SystemExit("Save the supplied original mock alongside this script.")
for tool in ("openssl", "curl", "ss", "timeout"):
    if not shutil.which(tool):
        raise SystemExit(f"PENDING: required tool {tool} unavailable")
# Do not inherit optional diagnostic key logging, trust overrides or proxy routes.
env = os.environ.copy()
for key in list(env):
    if key.lower().endswith("_proxy") or key in {
        "SSLKEYLOGFILE", "CURL_CA_BUNDLE", "SSL_CERT_FILE", "SSL_CERT_DIR"
    }:
        env.pop(key)
checks = 0

def check(condition, label):
    global checks
    if not condition:
        raise RuntimeError(f"FAILED: {label}")
    checks += 1
    print(f"PASS: {label}", flush=True)

def run(args, cwd, data=b"", seconds=8):
    return subprocess.run(args, cwd=cwd, env=env, input=data,
                          capture_output=True, timeout=seconds, check=False)

with tempfile.TemporaryDirectory(prefix="linux-tls-lab-") as name:
    work = Path(name)
    check(stat.S_IMODE(work.stat().st_mode) == 0o700, "private workspace")
    shutil.copyfile(source, work / "mock_api.py")
    cert = work / "cert.pem"
    key = work / "key.pem"
    result = run(["openssl", "req", "-x509", "-newkey", "rsa:2048", "-nodes",
                  "-days", "1", "-subj", "/CN=lab.test", "-addext",
                  "subjectAltName=DNS:lab.test", "-keyout", "key.pem",
                  "-out", "cert.pem"], work, seconds=15)
    check(result.returncode == 0 and cert.is_file() and key.is_file(), "certificate generated")
    check(stat.S_IMODE(key.stat().st_mode) == 0o600 and key.stat().st_uid == os.geteuid(), "key mode and ownership")
    result = run(["openssl", "x509", "-in", "cert.pem", "-noout", "-subject",
                  "-issuer", "-dates", "-ext", "subjectAltName", "-sha256", "-fingerprint"], work)
    check(result.returncode == 0 and b"DNS:lab.test" in result.stdout, "SAN inspection")
    print(result.stdout.decode().strip())  # public lab certificate metadata only
    check(run(["openssl", "x509", "-in", "cert.pem", "-noout", "-checkend", "0"], work).returncode == 0,
          "certificate has not expired")
    check(run(["openssl", "x509", "-in", "cert.pem", "-noout", "-checkend", "172800"], work).returncode == 1,
          "certificate expires within 48 hours")
    verify = ["openssl", "verify", "-CAfile", "cert.pem", "-no-CApath", "-no-CAstore",
              "-purpose", "sslserver", "-verify_hostname", "lab.test"]
    now = int(time.time())
    for label, instant, expected in [("current validity", now, None),
                                      ("offline not-yet-valid", now-172800, b"not yet valid"),
                                      ("offline expired", now+172800, b"has expired")]:
        r = run(verify + ["-attime", str(instant), "cert.pem"], work)
        check((r.returncode == 0) if expected is None else
              (r.returncode != 0 and expected in r.stderr), label)
        print(f"  verify exit={r.returncode}")
    server = subprocess.Popen(["python3", "-u", "mock_api.py", "--tls"], cwd=work,
                              env=env, stdin=subprocess.DEVNULL, stdout=subprocess.PIPE,
                              stderr=subprocess.DEVNULL)
    try:
        if not select.select([server.stdout], [], [], 5)[0]:
            raise RuntimeError("mock startup timed out")
        port = int(server.stdout.readline().strip())
        check(1 <= port <= 65535 and server.poll() is None, "live fixture startup")
        filt = ["ss", "-H", "-ltnp", f"src 127.0.0.1 and sport = :{port}"]
        r = run(filt, work)
        rows = r.stdout.decode().splitlines()
        check(r.returncode == 0 and any(
            len(row.split()) >= 5 and row.split()[3] == f"127.0.0.1:{port}" and
            re.search(rf"\bpid={server.pid},fd=\d+\b", row) for row in rows), "owned loopback listener")
        common = ["timeout", "-k", "1s", "8s", "openssl", "s_client", "-connect",
                  f"127.0.0.1:{port}", "-servername", "lab.test", "-verify_return_error",
                  "-CAfile", "cert.pem", "-no-CApath", "-no-CAstore"]
        r = run(common + ["-verify_hostname", "lab.test", "-showcerts", "-tls1_3"], work, seconds=10)
        check(r.returncode == 0 and b"Verify return code: 0 (ok)" in r.stdout, "strict s_client trusted identity")
        sent = re.findall(rb"-----BEGIN CERTIFICATE-----.*?-----END CERTIFICATE-----", r.stdout, re.S)
        check(len(sent) == 1 and ssl.PEM_cert_to_DER_cert(sent[0].decode()) ==
              ssl.PEM_cert_to_DER_cert(cert.read_text()), "one sent certificate matches local reference")
        for line in r.stdout.decode(errors="replace").splitlines():
            if line.startswith(("New, TLS", "Verify return code:")):
                print(line)  # no session state, keys, tickets or full transcript
        r = run(common + ["-verify_hostname", "other.test", "-brief"], work, seconds=10)
        check(r.returncode != 0 and b"hostname mismatch" in r.stderr.lower(), "strict wrong expected name, same SNI")
        print(f"  s_client wrong-name exit={r.returncode}")
        r = run(common + ["-verify_ip", "127.0.0.1", "-brief"], work, seconds=10)
        check(r.returncode != 0 and b"ip address mismatch" in r.stderr.lower(), "DNS SAN is not IP SAN")
        r = run(["timeout", "-k", "1s", "8s", "openssl", "s_client", "-connect",
                 f"127.0.0.1:{port}", "-servername", "lab.test", "-verify_hostname", "lab.test",
                 "-verify_return_error", "-no-CAfile", "-no-CApath", "-no-CAstore", "-brief"], work, seconds=10)
        check(r.returncode != 0 and b"self-signed certificate" in r.stderr.lower(), "strict s_client without trust anchors")
        print(f"  s_client untrusted exit={r.returncode}")
        for ver in ("1_2", "1_3"):
            r = run(common + ["-verify_hostname", "lab.test", "-tls"+ver, "-brief"], work, seconds=10)
            check(r.returncode == 0 and ("Protocol version: TLSv"+ver.replace("_", ".")).encode() in r.stderr,
                  f"strict TLS {ver.replace('_', '.')} negotiation")
        # curl uses the URL name for both identity checks and SNI, while --resolve
        # supplies the address. No automatic redirect, proxy, config or retries.
        def request(host, trust):
            args = ["curl", "-q", "--noproxy", "*", "--proto", "=https", "--connect-timeout", "2",
                    "--max-time", "4", "--max-filesize", "4096", "-fsS", "--resolve",
                    f"{host}:{port}:127.0.0.1", "-w", "\nhttp=%{http_code}\n"]
            if trust:
                args += ["--cacert", "cert.pem"]
            return run(args + [f"https://{host}:{port}/health"], work)
        r = request("lab.test", True)
        body, code = r.stdout.rsplit(b"\nhttp=", 1)
        check(r.returncode == 0 and code.strip() == b"200", "curl strict HTTPS and HTTP 200")
        check(json.loads(body) == {"status": "ok", "request_id": "lab-01"}, "independent health contract")
        print("  curl exit=0 http=200; mock contract accepted")
        for host, trust, label in [("other.test", True, "curl hostname mismatch"),
                                   ("lab.test", False, "curl omitted lab CA")]:
            r = request(host, trust)
            reason = (b"subject name" if trust else b"self-signed certificate")
            check(r.returncode == 60 and r.stdout.strip() == b"http=000" and reason in r.stderr.lower(), label)
            print(f"  curl exit={r.returncode} http=000")
    finally:
        if server.poll() is None:
            server.terminate()
            try:
                server.wait(timeout=3)
            except subprocess.TimeoutExpired:
                server.kill()
                server.wait(timeout=3)
        server.stdout.close()
    check(server.poll() is not None, "owned child reaped")
    r = run(filt, work)
    check(r.returncode == 0 and not r.stdout.strip(), "owned listening endpoint removed")
    fingerprint = hashlib.sha256(ssl.PEM_cert_to_DER_cert(cert.read_text())).hexdigest()
    r = run(["openssl", "x509", "-in", "cert.pem", "-noout", "-sha256", "-fingerprint"], work)
    shown = r.stdout.decode().strip().split("=")[-1].replace(":", "").lower()
    check(r.returncode == 0 and len(fingerprint) == 64 and shown == fingerprint, "independent DER SHA-256 fingerprint match")
check(not work.exists(), "private workspace and throwaway key removed")
print(f"TOTAL assertions={checks}; fixture complete", flush=True)
```

From the source directory, run once after admission. Do not run as root, and do not copy the output to a shared destination without reviewing it.

```bash
timeout -k 1s 60s python3 tls_lab.py
status=$?
printf 'Fixture exit=%s\n' "$status"
test "$status" -eq 0
```

The following exercises explain the driver's sequence; do not run a second manual server in parallel. A separately authorized manual replay can be performed by setting up the same disposable mock and new certificate with the exact parameters from the driver, keeping the owned child in a dedicated terminal under `timeout 180 python3 mock_api.py --tls`, validating the printed port against the actual listener and PID before each connection, and cleaning up only that child and its known temporary files. The manual command shapes in the next section are illustrative until such admission and setup; the driver is the complete executable procedure.

## 10. Guided activities: predict, observe, verify

For each activity write a hypothesis, expected success/failure, minimal test, actual observation, interpretation, one alternative explanation and cleanup outcome. A fixture pass is not the same as your independent mastery. The following expected results refer to the supplied synthetic certificate and mock, not other HTTPS services.

### A. Create and identify disposable trust

The driver generates a short-lived self-signed certificate using the roadmap's original parameters. Command shape, in a fresh directory with `umask 077`: `openssl req -x509 -newkey rsa:2048 -nodes -days 1 -subj /CN=lab.test -addext 'subjectAltName=DNS:lab.test' -keyout key.pem -out cert.pem`. `req -x509` creates the certificate directly instead of a certificate signing request; `-newkey rsa:2048` generates a fresh RSA key; `-nodes` is a legacy spelling for no private key encryption (modern OpenSSL may offer `-noenc`), permitted only for this isolated throwaway lab. `-days 1` requests a one-day validity period; `-addext` supplies the DNS SAN. Restrict permissions to owner access and never inspect the private-key bytes. Verify mode 0600 and ownership, compare public subject and issuer and SAN, then calculate the SHA-256 fingerprint from DER. A different key and fingerprint on each run is expected. Do not trust a new remote key based on resemblance of its subject name.

### B. Offline validity and identity reasoning

Inspect the public metadata using `openssl x509`. Predict results for checkend at zero seconds and at 48 hours for a fresh one-day certificate. Predict `openssl verify` for current time, two days earlier and two days later, with the lab reference and `sslserver` purpose. The driver uses `-attime` with calculated Unix timestamps; no clock changes. In your worksheet record exact UTC dates from the actual run, not from this lesson. A nonzero result due to an invalid time is an expected negative test; a parser or missing-file error is not equivalent. Check the reported error category and exit separately. Explain why checkend passing alone does not verify the SAN or certificate path.

### C. Strict connection and sent certificate

Predict that a trusted local certificate plus the correct name succeeds. The command shape for a separately admitted manual replay (after defining `TLS_PORT` from your live owned listener) is:

```text
 timeout -k 1s 8s openssl s_client -connect "127.0.0.1:$TLS_PORT" \
   -servername lab.test -verify_hostname lab.test -verify_return_error \
   -CAfile cert.pem -no-CApath -no-CAstore -showcerts -tls1_3 </dev/null
```

The driver performs this equivalent command with stdin EOF. It compares the single received certificate with the independently generated reference in DER format, checks exit status and the verification result, and extracts only protocol/cipher/verification summary. Expected: verification succeeds and the exact certificate matches. This is a one-certificate self-signed lab, not evidence of production intermediate path handling. `-showcerts` only displays what was sent. Do not install the received certificate as a new root. Use the reference obtained before connecting. If the server closes unexpectedly, preserve error category and investigate; do not ignore errors to satisfy the exercise.

### D. Isolate the expected-name failure

Keep the same address, `-servername lab.test` and explicit lab trust, but change only `-verify_hostname` to `other.test` in the strict test. Expected: nonzero process status and name mismatch. Then test `-verify_ip 127.0.0.1` instead of `-verify_hostname` with the DNS-only SAN. Expected: IP address mismatch. This demonstrates that address mapping, SNI and reference identity are separate. Do not change SAN, trust or time simply to turn this intentionally negative test into success. Restore the correct expected name for the next positive test. The mock uses a single cert so actual SNI-dependent certificate selection is not demonstrated.

### E. Isolate missing trust

Repeat strict name validation with the same intended name and SNI but no trust anchors, using OpenSSL 3.x's `-no-CAfile -no-CApath -no-CAstore` only for this negative lab. Strict verification remains enabled. Predict a self-signed/untrusted chain failure, not a hostname mismatch. The driver also performs a curl request omitting the lab CA file with its optional child trust overrides removed. The fresh lab reference is not globally installed. These are separate trust-failure checks: the OpenSSL negative has no default anchors; curl's negative uses the normal build's available default trust. On an unfamiliar backend the exact error message/status may vary. If an unexpected acceptance occurs, stop and inspect the effective trust configuration before proceeding. Do not remove or modify the system store.

### F. Protocol negotiation and output

For the owned fixture the driver tries `-tls1_2 -brief` and `-tls1_3 -brief` separately with strict trust and hostname verification. Expected on the tested modern stack: both supported versions succeed and the negotiated versions match. If one is disabled by approved policy, mark the corresponding branch blocked; do not lower policy. Record the actual protocol and permitted negotiated cipher metadata. Compare what the full TLS 1.3 handshake diagram teaches with the actual output: it does not expose every handshake stage. A successful negotiated version is not a complete security audit. Do not draw performance conclusions from one local connection, and do not run repeated handshakes as a benchmark.

### G. Verify HTTPS application outcome

The driver's curl positive case uses the exact generated port with this command shape:

```text
curl -q --noproxy '*' --proto '=https' --connect-timeout 2 --max-time 4 \
  --max-filesize 4096 -fsS --cacert cert.pem \
  --resolve "lab.test:$TLS_PORT:127.0.0.1" \
  -w '\nhttp=%{http_code}\n' "https://lab.test:$TLS_PORT/health"
```

Expected: curl exit 0, HTTP 200, exactly the expected decoded synthetic JSON object `{"status":"ok","request_id":"lab-01"}`. The driver splits the metadata line from body, parses JSON independently and compares to the exact expected object. It then repeats using `other.test` as both URL and override name with the same address and lab CA, and again using the correct name but omitting `--cacert`. Expected in the tested curl build: exit 60 and displayed HTTP code 000, with corresponding mismatch/untrusted error. No application success is inferred from a TLS-only probe. Use the verified request contract rather than a raw curl status in an AI monitoring workflow. Do not use insecure flags for either positive or negative cases, and do not send credentials even to the lab.

### H. Cleanup and evidence review

The driver stops its own child, reaps it, checks the filtered listening endpoint no longer exists and removes the exact private temporary directory. Record which results were actual, predicted, blocked or conceptual. Keep only the minimum sanitized evidence and the source files if desired. Confirm that the throwaway private key and TLS diagnostics are not in your working tree, shell history or portfolio. If normal cleanup did not complete, inspect only owned resources; stop the specific verified child through the recovery console and remove only the known throwaway directory. Do not kill processes by port or name and do not delete a parent directory. The driver does not test crash recovery or secure erasure. If no tools/authorized environment, sketch the diagram, classify expected statuses from §11, and mark hands-on gate pending rather than claiming a pass.

## 11. Evidence interpretation and diagnostic workflow

A practical diagnosis should minimize unknowns and change one variable at a time. Start with the approved target, purpose, expected identity, protocol and trust policy. Confirm clock and the listener/routing situation using previously learned read-only tools. Verify actual TCP connectivity before attributing a failure to certificate validity. For TLS, use the correct SNI, trusted reference and intended identity with strict error handling. Inspect the peer-sent certificate only as diagnostic input, not as a new trust anchor. If HTTPS succeeds, verify application response semantics separately. Stop before sending any real secret if the identity result is unresolved. The following table is an illustrative classification guide; compare against the actual output of your environment.

| Observation | Evidence-supported interpretation | Next minimal safe action |
|---|---|---|
| TCP refused or curl 7 | No connection established in that attempt | Verify owned listener, correct namespace, address/port; no change to TLS trust |
| Curl 28 | Time limit reached; stage not established by exit alone | Use scoped timings and prior connection evidence; distinguish handshake delay from application delay |
| Curl 35 / handshake alert | TLS establishment issue | Check protocol support, secure policy and correct endpoint; no downgrade |
| Strict verification reports self-signed cert or unknown issuer | Trusted path not established | Confirm approved trust source and sent intermediates; escalate to service/trust owner |
| Hostname mismatch with trusted chain | Expected DNS identity does not match under client rules | Verify URL, SNI, intended SAN and routing/proxy configuration |
| IP mismatch with DNS SAN | Certificate lacks matching IP identity | Use approved DNS identity or have owner issue correct IP SAN if service contract requires it |
| Not yet valid | Verifier time precedes validity or another path certificate invalid | Inspect UTC clock and all applicable certificate dates |
| Expired | Validity check failed | Verify clock and affected certificate, request authorized renewal/deployment |
| `Verify return code: 0` without explicit name check | Insufficient proof of service identity | Repeat strict test with correct expected identity and trust |
| Valid TLS, HTTP 401/403 | HTTP authentication/authorization issue in that transaction | Verify approved credentials and scopes without exposing them; not a CA workaround |
| Valid TLS, HTTP 200 with invalid body | Application contract failure | Validate JSON or artifact separately, escalate application owner |

```text
Approved endpoint and identity? -- no --> STOP
        |
        v
Name/address and route understood? -- no --> inspect in scope
        |
        v
TCP connection established? -- no --> listener/connectivity diagnosis
        |
        v
TLS negotiated under allowed policy? -- no --> protocol/endpoint diagnosis
        |
        v
Trusted path + time + reference identity verified? -- no --> STOP secrets;
        |                                               fix via owning team
        v
Expected HTTP status + body validated? -- no --> application diagnosis
        |
        v
Record bounded point-in-time evidence, cleanup; no availability claim
```

Common beginner mistakes: interpreting the `Issuer` string as proof of trust, assuming a public root must be transmitted, relying on a certificate CN, believing SNI validates identity, matching a DNS name to an IP SAN indirectly, using a browser's success as proof of container trust, assuming all errors 60 are expiration, accepting a completed handshake with verification warnings, disabling validation temporarily with real credentials, and interpreting a valid certificate as an authorization grant. A safe correction must target the actual failed layer. A production TLS incident should preserve approved config, identify whether clients see a load-balancer or backend certificate, confirm renewal rollout and verify the specific affected client environment. Do not modify global CA bundles or deployment settings in this lesson.

## 12. Engineering applications, trade-offs and portability

**Backend and distributed systems:** a client connects to a service through an ingress. Verify the external service identity and configured trust; a backend may see a separately protected leg. Two services may use private CAs. Production trust material must be supplied through a reviewed deployment mechanism, not copied from random diagnostic output. A health check that only sees TCP or TLS success misses failures in routing after termination, HTTP authorization and application contracts.

**DevOps/SRE and platform engineering:** certificate expiry, incomplete chains, incorrect SANs, rotated CAs and clock skew create incidents. Establish a renewal process with overlap when appropriate, test new certs against the actual client trust roots, validate rollout with an independent request, retain approved rollback, and monitor expiration without leaking session data. In an approved rollout, verify separately which certificate is active at each termination point and record versions. Avoid a permanent emergency trust exception that becomes an unreviewed root of trust.

**Data engineering, ML and MLOps:** artifact registries, storage services and dataset distribution use HTTPS. Verified TLS protects transport to the intended endpoint, not the provenance or semantic correctness of model weights or datasets. Continue the independent signed manifest/checksum and artifact contract practices of Lessons 12 and 14. A trust failure should prevent artifact publication, not trigger a plain HTTP fallback.

**GenAI and AI agents:** inference API tokens, prompts and retrieved private documents require verified transport and appropriate access controls. Agents must not autonomously bypass certificate errors, obtain arbitrary trust anchors, or retry failing requests without bounds. Report a categorized error with redacted diagnostics and escalate trust changes to an authorized human. Retries on persistent identity failures waste compute and can create false health signals. No paid service call is needed to learn these principles.

| Decision | Benefit | Constraint / trade-off |
|---|---|---|
| TLS 1.3 when supported | Modern handshake and security design | Older approved systems may need compatible TLS 1.2 policy |
| Scoped lab trust reference | Small, explicit trust change surface | Must not be reused or mistaken for public CA infrastructure |
| Central managed CA bundle | Consistent organization policy | Rotation and distribution require ownership and testing |
| Short-lived certs | Limits lifetime of stale credentials | Requires reliable renewal and deployment |
| Connection reuse | May reduce repeated handshake cost | Changes timing interpretation and may obscure newly deployed certificate until fresh connection |
| Strict verification and fail-closed | Protects data from unverified endpoint | Misconfigurations cause visible failure and require remediation |
| Minimal logs | Reduces disclosure risk | May require targeted additional approved diagnostics |

On Debian/Ubuntu, curl, openssl and ca-certificates are typical packages, but other Linux distributions may supply different builds and trust layouts. OpenSSL versions and libraries (GnuTLS, Schannel, Secure Transport, etc.) may have different options, default trust sources, messages and policies. WSL has its own Linux toolchain/trust behavior distinct from Windows applications; minimal containers may omit CA bundles or OpenSSL; a JVM or a language runtime can use its own TLS implementation. Network namespaces affect loopback and sockets. A cloud environment may route via a required proxy. Check the actual client's backend (`curl --version`), its approved trust configuration, clock and networking context, not a different machine's browser. Never change global trust on the host or container to satisfy this exercise. If flags or tools unavailable, use an instructor-approved supported disposable lab or supplied illustrative evidence. Lesson 16 addresses proxy-mediated connections in detail; here proxy exclusion is strictly for the authorized local fixture. TLS interception and trust of a corporate proxy need approved policy and independently provisioned trust; do not bypass them.

## 13. Worked numerical and logical reasoning

All examples in this section are illustrative, not a benchmark or a claim about actual production dates or charges.

**Example 1: validity window.** Certificate validity begins at 09:00 UTC on December 1 and ends at 09:00 UTC December 2 (one day). At 15:00 UTC December 1, six hours have elapsed, leaving 18 hours = 64,800 seconds. A checkend horizon of 12 hours (43,200 s) does not intersect expiry; a 24-hour horizon (86,400 s) does. Do not interpret an unexpired certificate as a verified path. The driver's 48-hour horizon is 172,800 seconds, safely beyond the one-day lab lifetime. If the verifier's clock is 30 hours behind the 15:00 example instant, it reads 09:00 UTC November 30, before notBefore; if 24 hours ahead, it reads 15:00 UTC December 2, after expiry. Correct time through approved operations only.

**Example 2: fingerprints.** SHA-256 produces 256 bits = 32 bytes = 64 hexadecimal digits. A colon-delimited uppercase representation contains 32 two-character octets and 31 colon separators = 95 characters excluding any prefix. Compare the normalized digest after removing only expected formatting and matching the correct representation (DER, not PEM file bytes). One matching digest does not prove authorization if the reference came from the unverified peer.

**Example 3: timing.** Assume a fresh direct HTTPS connection, no retries, redirects or reuse. The illustrative cumulative milestones are DNS 0.015 s, TCP ready 0.055 s, TLS ready 0.090 s, first byte 0.220 s and complete 0.300 s. Approximate post-DNS connection interval = 0.040 s = 40 ms; TLS increment = 0.090 − 0.055 = 0.035 s = 35 ms; remaining after first byte = 0.300 − 0.220 = 0.080 s = 80 ms. `time_appconnect − time_connect` approximates handshake increment under these simplifying conditions, not a universal TLS CPU cost. The cumulative fields must not be added: 0.015 + 0.055 + 0.090 + 0.220 + 0.300 = 0.680 s, not the actual 0.300 s total. A proxy, QUIC, reuse, redirects or failure may make this decomposition inappropriate. No measured TLS timing is claimed here.

**Example 4: resource boundaries.** Nine sequential live client invocations, six with diagnostic outer timeout 8 s and three curl transfers with 4 s limits, have a nominal sum of 60 s of these configured budgets, before setup and offline checks. The independent 60 s fixture process deadline may stop the run earlier than that sum plus overhead; it is not a guaranteed completion time. There are no configured retries, no external service calls and no per-token charges for the fixture. A single live command may still exchange multiple TLS records or packets; invocations are not packet counts. A policy of two retries on each of three independently retrying layers could yield 3^3 = 27 attempts per logical request in a worst-case nested model; persistent trust errors should not trigger these retries.

**Example 5: trust logic.** Consider three required booleans for a simplified fresh certificate-authenticated connection: path trusted, name matches, time valid. Only all three true allows that subset of verification to pass. With 2^3 = 8 combinations, seven fail at least one check. Other protocol, key proof and policy checks still apply. If trust succeeds but name fails, encryption alone is not enough. This logical model is not a replacement for real certificate validation.

## 14. Independent practice and mastery preparation

Attempt without copying the guided driver or asking AI for a complete solution. For executable variants use a fresh, isolated authorized fixture only, re-establish scope and verify the owned endpoint. A conceptual answer is acceptable where tooling is absent but does not count as actual practical mastery. Do not weaken verification or change real infrastructure. Submit predictions, minimal commands, actual/expected labels, interpretation and cleanup. Do not publish private keys, raw session logs or secrets.

1. Draw the difference between HTTP/TCP and HTTPS/TCP. Explain which data remains potentially visible and what TLS cannot prove.
2. Explain issuer certificate signatures, server CertificateVerify and Finished without confusing their roles. Identify the distinction between traffic keys and certificate private key.
3. Given a leaf for `api.example.test`, intermediate and locally trusted root, draw the proposed path and label the source of each certificate. Explain why the sent list alone cannot determine trust.
4. A leaf has DNS SAN `api.example.test`, the connection address is `192.0.2.10` (documentation-only, do not probe), and the expected identity is that DNS name. Write the conceptual connection/SNI/identity plan. Predict what changes if the client expects the literal IP instead.
5. Explain the difference between `*.example.test`, `example.test` and `a.b.example.test` under normal wildcard matching constraints.
6. In a fresh lab variant use a new approved `.test` name and one-day disposable certificate. Predict and reproduce correct reference, wrong reference with same SNI, and missing trust. Do not reuse the previous key. Include exact exit status and independently checked reason.
7. Select appropriate `openssl x509` options to inspect SAN, issuer, subject, dates and SHA-256 fingerprint. Explain how to compare DER fingerprint with an independent reference.
8. For a certificate valid from 08:30 UTC to 20:30 UTC on the same day, calculate remaining seconds at 14:00 and classify two proposed verification times before and after the validity interval. Use offline `-attime` on a disposable certificate if available; never change system time.
9. A TLS diagnostic displays a cipher and a certificate but also a trust error. Design a strict retest and explain what you will refuse to do. No live unapproved target.
10. Compare a TLS-only successful probe with HTTPS GET and valid mock JSON. Define a minimal three-layer evidence contract for an AI service health check.
11. Given curl statuses 7, 28, 35, 60, 22 and 0, describe the next discriminating check for each; status alone must not be your final diagnosis. Include one HTTP 200 wrong-body example.
12. A host application succeeds and a container fails with an unknown-issuer error. Create an evidence-first investigation plan accounting for client backend, namespace, trust configuration and clock. Do not import arbitrary CA material.
13. Given cumulative HTTPS timings of 12, 42, 75, 160 and 250 ms for the corresponding milestones, calculate non-overlapping connection/TLS increments and explain limitations of inference. Identify why summing these fields is incorrect.
14. Create an incident-response note for an expiring certificate at an AI gateway, with ownership, planned renewal, independent verification and rollback. Do not change a real certificate or disclose provider credentials.
15. In a new authorized local run, explain and defend each evidence item without reading the fixture: actual endpoint, expected name, SNI, trust source, protocol, validation failure reasons, HTTP body, cleanup and remaining limitations. State which failures are unverified if tools or environment prevent a run.

## 15. Evidence, cleanup, mastery gate and downstream integration

Recommended record format: UTC date/time, approved scope and local endpoint label, versions, exact command/options with private paths redacted, intended identity, trust-source provenance (generated fixture), expected case, actual exit status, safe verification/error category, negotiated protocol and selected public cipher info, HTTP code and independent synthetic contract result if applicable, limitations, resource budget, cleanup confirmation and outcome (`actual pass`, `actual expected negative`, `blocked`, `conceptual`). Avoid raw TLS session dumps, keys, bearer tokens, host identities from real infrastructure, full verbose traces or screenshots showing secrets. Keep the exact generated test cert private to the lab lifecycle; public metadata alone may be sufficient for evidence. Verify owned listener removal before deleting disposable files. Preserve the original source and earlier valid artifacts. If interrupted, inspect only the specific owned process and temporary directory; if not sure which belongs to you, stop and escalate. No broad process kill, trust-store reset or clock modification.

| Mastery criterion | Required independent evidence |
|---|---|
| Explain security properties and limits | Accurate layered diagram and explanation; identity vs encryption vs authorization |
| Explain PKI and certificate fields | Correct leaf/intermediate/anchor distinction, SAN/date/fingerprint interpretation |
| Distinguish routing, SNI and identity | Correct address/name plan plus DNS vs IP distinction |
| Strict TLS positive case | Correct intended name, independently generated trust, verification status and negotiated version |
| Two strict negative cases | Wrong-name and missing-trust errors correctly classified, no bypass |
| Validity reasoning | Correct time calculations; offline time-check evidence or explicit pending practical branch |
| HTTPS functional result | Separate curl status, HTTP code and parsed expected mock body |
| Safe execution | Bounded owned loopback only, no real credentials or global trust changes, verified cleanup |
| Independent defense | New safe variant, justified commands and conclusions without AI assistance |

Security veto: disabling peer or host verification to make the test succeed, accepting an unreviewed trust anchor, using a real private key or token, contacting an unauthorized endpoint, exposing a listener, or sharing raw sensitive TLS records prevents mastery acceptance. If practical tools are missing, complete the conceptual work, mark the corresponding gate pending and perform the practical check later in an admitted lab. A guided fixture pass does not itself establish learner mastery. Revisit Lesson 13 for deadline/timing/credential protection; Lesson 14 for independent artifact integrity. Next scheduled lesson: `16-proxy-environment-variables-and-no-proxy.md` in the same subcategory; it explains how proxy selection changes the connection path and trust context. Later, the HTTP/TLS lab and API diagnostics project consolidate these skills. Continue only after independent mastery checks or explicitly recorded pending practical requirements.
