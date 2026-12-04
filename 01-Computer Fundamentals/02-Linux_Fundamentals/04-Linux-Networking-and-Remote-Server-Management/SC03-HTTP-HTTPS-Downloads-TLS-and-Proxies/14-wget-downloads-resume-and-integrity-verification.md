# Wget downloads, resume and integrity verification

**Discipline:** 01-Computer Fundamentals · **Stage:** 1 — Linux Fundamentals · **Module:** 04-Linux-Networking-and-Remote-Server-Management · **Subcategory:** SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies

**File:** `14-wget-downloads-resume-and-integrity-verification.md`  
**Scheduled position:** 15/57. Suggested study: 3–5 hours including independent practice (adjust to mastery, not time).

## 1. Purpose, prerequisites and learning outcomes

A dataset or model weight file may take hours to download, and a network disconnection may leave only its beginning on disk. Starting again wastes time, network capacity and potentially money. Continuing from the existing bytes is efficient only when those bytes belong to exactly the same remote representation. A file can have the correct size and a successful command exit code while containing corrupted or malicious data. This lesson teaches a disciplined download lifecycle that distinguishes transfer completion, byte integrity, provenance and usability.

Prerequisites: lessons 01–07 (interfaces, DNS and routing), 08–10 (socket state and authorized endpoint testing), 11–13 (HTTP status, curl, file staging, timeouts and retry reasoning). Reuse Module 02 file permissions, absolute/relative paths, `mkdir`, `mktemp`, `wc`, `cmp`, `sha256sum`, permissions and backup practices; Module 03 shell quoting and status handling. If you cannot explain the difference between stderr and a saved file or interpret `sha256sum --check`, revise those topics first. The provided Python harness is a lab instrument, not a new programming prerequisite; you need not implement HTTP servers to learn this lesson.

By the end, you should be able to select GNU Wget or curl for a task, identify the actual local target before a transfer, construct a bounded noninteractive download, distinguish HTTP 200/206/416 and Wget's exit status, choose resume only with a trusted stable source and compatible partial file, reject same-size corruption, compare a download against an independently trusted manifest, safely publish verified data, diagnose failures without weakening security, and explain engineering trade-offs to a reviewer. Never load an untrusted model merely because a transfer succeeded.

Study in order: read §§2–7 and predict the examples, review admission checks in §8, run the supplied fixture (§9–10), record evidence (§11), connect to engineering decisions (§12–13), and complete independent work (§14–15). No real network service, subscription, paid API, GPU, personal token or remote infrastructure is needed. All practical work requires a disposable authorized Linux environment and an ordinary user account.

## 2. GNU Wget and the internal download lifecycle

GNU Wget is a command-line program that retrieves remote resources. Unlike a browser, it does not require a graphical interface; it is useful in scripts and batch workflows. GNU Wget 1.x supports HTTP and HTTPS and other protocols such as FTP, depending on build and version; this lesson uses only HTTP(S). Wget2 and BusyBox wget are different implementations; flags and exit codes are not interchangeable. Unlike `curl`'s default body-to-stdout behavior, Wget normally creates files. Progress and diagnostic messages commonly go to stderr, not into the downloaded data. An output destination of `-` changes that behavior to stdout. Do not assume Wget is a browser or model registry client; it does not understand a dataset's schema or establish that a checkpoint is safe to deserialize.

A single HTTP download generally proceeds through these layers (recall the earlier lessons):

```text
User's approved URL and destination
          |
          v
Wget: parse options and configuration, select proxy if applicable
          |
   hostname resolution (if needed)
          |
   route lookup, interface and next-hop selection
          |
   kernel socket / TCP connection establishment
          |
   TLS negotiation + certificate checks for HTTPS
          |
   HTTP GET request ---> authorized server or cache
          |                    |
          |<--- status, response headers, response body
          v
   read socket buffers -> write bytes to staged local file
          |
   check transfer status and close file
          v
Independent byte count + trusted digest / manifest + optional cmp
          |
   accepted? yes -> publish via controlled no-replace operation
             no  -> retain private evidence, reject publication
```

DNS, TCP and TLS can be reused or affected by proxies, and not every request creates a fresh connection. Wget uses OS socket and filesystem interfaces, so insufficient disk space, permission errors or process interruption can fail a transfer even if networking works. HTTP status 200 establishes a server response, not that the application delivered the intended artifact. The file write path can buffer bytes; completion alone does not establish power-loss durability. Verification and publication are separate operations. This lesson does not design a production storage engine or re-teach routing and TLS.

Wget is often useful for downloading a fixed released artifact in a terminal or CI job, and can resume a compatible file after interruption. Curl is usually more flexible for custom API methods, headers, JSON, write-out timing and structured diagnostics. Neither tool verifies the intended file digest automatically unless the workflow separately performs that check. Both require a defined source, request budget, authorization, secure transport, output handling and evidence.

## 3. Command syntax, naming and safe destinations

General syntax (reference only; URLs in all executable exercises are generated by the owned loopback fixture): `wget [options] URL`. An option changes how Wget works; the URL selects the remote resource. Quote variables so the shell does not split or expand special characters. Do not accept user-supplied options or multiple URLs into a trusted transfer script without validation. Avoid passwords, tokens and signed URLs in command history and logs (Lesson 13). Use a fresh private directory with `umask 077` and `mktemp -d`; check its ownership and available space. Do not write to `/usr`, shared system directories, a serving model directory or a location containing prior valid files.

| Option | Meaning | Important qualification |
|---|---|---|
| `--version`, `--help` | Inspect installed implementation and options | Check GNU Wget, not assumed aliases or BusyBox |
| `-O FILE`, `--output-document=FILE` | Direct body to explicitly named file | Opens/truncates destination in ordinary full-download mode, even before success; multiple URLs concatenate; never point at prior valid data |
| `-P DIR`, `--directory-prefix=DIR` | Choose retrieval directory for normal naming | Not a security boundary and not a substitute for a private directory; explicit `-O` controls its own destination |
| `-c`, `--continue` | Continue prior file based on local length | Assumes the file is a valid prefix; may restart, decline or corrupt depending on response and version |
| `-nc`, `--no-clobber` | Avoid certain duplicate retrievals | Skipping an existing file does not verify it; with `-O` there are version-specific restrictions; not atomic publication |
| `-S`, `--server-response` | Print response headers | May reveal sensitive header values; use only synthetic responses here |
| `--timeout=3` | Set DNS, connect and read timeouts | Read timeout concerns idle time, not total execution time |
| `--tries=1` | Allow one retrieval try | Not one extra retry; 0 means unlimited; redirects and protocol transactions differ from tries |
| `--limit-rate=512k` | Request an approximate rate cap | GNU Wget suffixes use binary units; pacing is not an exact link-speed measurement or byte quota |
| `--max-redirect=0` | Disallow following redirects | Does not prevent initial request or guarantee a successful response |
| `--no-config` | Ignore Wget startup configuration | Check support locally; prevents inherited recursive or other options |
| `--no-netrc`, `--no-cookies` | Avoid implicit credential/cookie use in this lab | Do not use actual credentials in any exercise |
| `--no-proxy` | Disable proxy for this invocation | Only for the explicitly admitted owned loopback endpoint, not a means to evade enterprise policy |
| `--compression=none` | Request ordinary uncompressed behavior | Confirm representation and encoding with server; no automatic assumption of identity across versions |
| `--no-use-server-timestamps` | Avoid applying server-provided modification time | Does not verify content |

`--no-hsts` in the supplied local-only fixture prevents modification of a user's HSTS database and is used only with deliberately cleartext numeric loopback mock URLs. Never generalize it to real HTTPS requests or use it to bypass HTTPS security. A secure organizational configuration may intentionally supply proxy and trust settings; do not discard them in real environments. No recursive retrieval, mirroring, background downloads, arbitrary URL lists, global configuration edits or unknown endpoints are in scope.

Normal URL-derived naming can preserve a previous file by creating `name.1`, and may be influenced by URL path, server headers or options. An existing `name.bin.1` is not necessarily the intended file. Do not use `--content-disposition` or `--trust-server-names` for untrusted names. A local directory prefix and an output filename are different. In the resume activity, intentionally use the exact URL basename `stable.bin` in a dedicated new directory, with one known partial file. In the full-download activity, intentionally use `wget-artifact.part` as the explicit target. Do not mix `-O` and resume options casually; this module uses unambiguous URL-derived naming for continuation.

`-O -` can stream bytes to stdout for a small verified workflow, but piping unknown data into an interpreter, shell, archive extractor or model loader is unsafe. A stream that is consumed before validation cannot generally be rolled back. Separate retrieval and validation into stages. Avoid quiet mode during diagnosis; capture the exit code immediately or use a conditional, not a later `echo $?` after another command has changed it. Shell `set -e` does not replace explicit failure-handling branches. Quote known paths and validate regular files, ownership and absence of unwanted links; do not blindly delete arbitrary names printed by a server.

## 4. HTTP, HTTPS and redirect behavior

A GET request asks for a representation. HTTP response status, headers and body provide protocol evidence; a valid data file also requires application-specific integrity. `Content-Length` (where present and applicable) is a message/body length in octets, not a guarantee of the expected dataset length or disk allocation. HTTP framing, compression and content negotiation can change the relationship between transmitted and stored bytes. `Content-Type` is useful context but not proof of the actual file type. HTTP caches and proxies may serve a representation other than the origin's current bytes. For an immutable artifact, pin a version and verify the expected identity rather than relying on a mutable `latest` URL.

HTTPS protects traffic in transit and verifies server identity when certificate and hostname checks succeed. It cannot establish that a publisher's file is correct, licensed, benign, or the version intended by the job. Never disable certificate verification, blindly import a CA, reuse personal credentials or switch to HTTP to resolve a real certificate error. Stop and investigate the trusted endpoint, hostname, clock and authorized CA policy; Lesson 15 owns certificate diagnostics. Plain HTTP is acceptable here solely for the private synthetic mock, not for production artifacts or credentials.

A redirect is an HTTP response (for example 302) that specifies another target in the `Location` header. Wget can follow redirects automatically; destinations may change scheme, hostname, port, path or authority. A maximum redirect count limits following, not destination identity. For real downloads review redirect policy with the owner and allow only approved destinations and HTTPS as required. A URL that looks trusted is not a guarantee that a redirect is trusted. Avoid forwarding sensitive headers or credentials to an unexpected host. A redirected signed URL may itself be a secret. Do not log it. In the lab default behavior is `--max-redirect=0`. One separate exercise allows exactly one known relative redirect served by the owned mock; the fixture contains no external location.

| Observation | Interpretation and next action |
|---|---|
| 200 OK | A full response was received at protocol level; validate file, size and expected digest. |
| 206 Partial Content | Server returned a selected range; check `Content-Range`, prefix and full final digest. |
| 302 Found | Server suggests another location; stop unless the exact destination is authorized. |
| 401/403 | Missing or rejected authorization; use approved access path, never guess or expose secrets. |
| 404 | Resource unavailable at that URL; check pinned release, access policy and exact path. |
| 416 Range Not Satisfiable | Requested range cannot be served for this representation; inspect length, version and range. Do not conclude the existing file is complete. |
| 429 or 5xx | Rate limit or service failure; follow bounded policy and backoff from Lesson 13. |
| no usable HTTP status | DNS, route, TCP, TLS or local process failure may have occurred; isolate the failing stage. |

## 5. Interruption, HTTP ranges and resume internals

A partial file contains the bytes written before interruption. Its length does not say whether those bytes are correct. A network read can fail because the peer disconnects, the read timer expires, the process is interrupted or local writes fail. Wget may retry transient failures and continue the same invocation when configured; `-c` specifically tells a new invocation to use an existing local file. Do not confuse an HTTP message ending normally without a known total with a verified complete artifact. A partial file must be kept out of production readers.

For a stable representation of length N and a known local prefix of length P, the next missing byte has zero-based offset P. The last offset is N−1. An open-ended byte range requests from P onward. For a 4096-byte artifact and a 1024-byte prefix:

```http
GET /stable.bin HTTP/1.1
Host: 127.0.0.1:PORT
Range: bytes=1024-
```

Illustrative server response (PORT is a placeholder, not a real endpoint):

```http
HTTP/1.0 206 Partial Content
Content-Type: application/octet-stream
Accept-Ranges: bytes
ETag: "lab-v1"
Content-Range: bytes 1024-4095/4096
Content-Length: 3072
```

Offsets are inclusive: 4095−1024+1 = 3072. Wget appends the returned suffix to a compatible prefix when it successfully continues. Verify response range and the final entire file. An `Accept-Ranges: bytes` header advertises support but does not promise every future request will return 206; servers may ignore the range. Absence of the header does not prove no support. This lesson uses single ranges only, not multipart ranges or parallel chunk downloading.

```text
Verified source: [ bytes 0 ... 1023 ][ bytes 1024 ... 4095 ]
Local partial:   [ exact prefix    ]
HTTP 206:                              [ requested suffix ]
Candidate:       [ exact prefix    ][ received suffix     ]
Final gate:      size == 4096 AND digest == trusted full digest
```

A server may return 200 with the full representation instead of 206. GNU Wget 1.25 can discard/overwrite the partial and restart when continuation is unsupported. This may cost the full transfer again. Therefore use a staging file and never resume into a published file. If 416 occurs, the server may supply `Content-Range: bytes */4096` describing current length. A local partial of length 4096 or larger is not automatically correct. A same-length old version is also unsafe: a client may decide there is no new work. A server can return the same length or same URL for different bytes. Verify final hash independently even if Wget prints an apparently reassuring message or exits 0. Explicitly distinguish the HTTP protocol result from Wget's process status. Avoid manually concatenating a 200 response to a partial prefix.

Validators: an ETag identifies a representation according to server semantics; a strong validator may be useful for conditional requests. `Last-Modified` may be less precise; neither is necessarily a cryptographic digest. HTTP `If-Range` can request a range only if a validator matches, otherwise a full representation can be sent. It requires correct validator semantics, and a weak ETag is not appropriate for If-Range. Do not assume Wget automatically binds `-c` to a trusted version or checks existing bytes. In a real artifact store pin a release ID, verified digest and representation (including compression/encoding). Where compatible with client/server, use approved validators and range logic; this basic fixture deliberately does not implement If-Range. If the source changed, reject the partial, create a new stage for the verified version, and restart rather than splicing incompatible content. A byte range describes the chosen representation, so offsets from a decompressed local file may not match a compressed remote representation.

Example: old prefix `AAAA` and new full file `BBBBCCCC`; continuing at byte 4 can produce `AAAACCCC`. Size is correct (8), suffix correct, transport successful, full hash wrong. A hash calculated over the corrupt candidate itself is not proof of correctness. Only compare with a separately trusted expectation. For a real partial, a full digest alone cannot validate the prefix without the full content; a trusted chunk manifest or independent reference can. If no trusted way to establish version and prefix exists, prefer a fresh full download rather than blindly resume.

## 6. Timeouts, retry and bandwidth controls

Wget's `--timeout=3` sets multiple timeout categories; use `--dns-timeout`, `--connect-timeout` and `--read-timeout` when the distinction matters. A read timeout is an idle limit, not an entire transfer deadline: receiving some bytes before each idle period expires may let an operation last much longer than three seconds. `--tries=1` requests one try for a retrieval; GNU Wget may retry transient failures when permitted, whereas fatal errors may fail immediately. `--waitretry=SECONDS` limits its linear wait between retrieval retries (consult the installed manual); server responses, implementation details and policy matter. Do not treat an option as a hard packet, HTTP request or billing limit. Do not retry indefinitely; if source identity changed, a retry alone cannot fix the mismatch.

Use an outer deadline independent of network idle timers, for example the supplied `timeout -k 1s 45s python3 wget_lab.py` enclosing all lab work. Per-command subprocess deadlines are also present. GNU `timeout` may report 124 for a time limit and other statuses for invocation or signals; a kill-after grace is not a precise wall-clock guarantee under scheduling or uninterruptible I/O. Distinguish wrapper status from Wget's own code. In the fixture, no actual timeout is deliberately induced; early EOF is a different failure. An interactive Ctrl-C interrupts only your own foreground process, not every process named wget. Never use `killall`, `pkill`, force-kill unknown PIDs or change firewall/security policy to make a transfer work.

`--limit-rate=512k` requests pacing near 512 KiB/s, not 512 kbit/s. It is not a total byte limit. Throughput depends on disk, transport, CPU, contention, protocol overhead, server behavior and sleep scheduling. GNU Wget's quota option is not a hard individual-file size limit; do not rely on it to protect disk for arbitrary downloads. This exercise uses a fixed small server payload (13 or 4096 bytes), known sizes, bounded process time and a fresh workspace. For large real artifacts allocate sufficient staging space, use filesystem quotas or an approved streaming limit if required, cap concurrency, monitor usage, and account for old copies, partials and temporary files. Do not benchmark shared systems with uncontrolled network traffic. For one 2 GiB model at a nominal 8 MiB/s, a simple size/rate estimate is 256 seconds before overhead. §13 expands this calculation.

Typical Wget exit status categories (GNU Wget 1.x, consult local version):

| Status | Category |
|---|---|
| 0 | No failure reported by Wget; not integrity proof |
| 1 | Generic failure |
| 2 | Parse error (options/configuration) |
| 3 | File I/O error |
| 4 | Network failure |
| 5 | TLS verification failure |
| 6 | Authentication failure |
| 7 | Protocol error |
| 8 | Server returned an error categorized as such by Wget |

Multiple failures and implementation-specific handling can alter which code is reported. Do not assume every non-2xx status maps to 8. Wget can regard a range failure as an already-completed retrieval in certain cases; the fixture explicitly tests an unsatisfied range and checks its content regardless of status. A server can return HTTP 200 before truncating the body; the process may then fail. Curl's statuses differ (recall 7, 22 and 28); never map one tool's numeric status blindly to the other. Capture stderr, HTTP status and file size separately. For real workflows classify errors from evidence and avoid exposing secrets in verbose logs.

## 7. Integrity, provenance and safe publication

Integrity means that stored bytes match the expected bytes. Provenance means there is trustworthy evidence of origin and release identity. Usability means the artifact passes format/schema/security checks appropriate to the workload. These goals are related but not identical. A checksum does not certify safety. SHA-256 maps input bytes to a 256-bit digest displayed as 64 hex digits; a changed byte typically changes the digest substantially. It is computationally difficult to find a matching alternative for a trusted SHA-256 digest, but the digest must be trusted independently. SHA-256 is not encryption and cannot reconstruct missing bytes. A digest copied from the same compromised host as the malicious file might match perfectly. Verify publisher-signed release metadata or an independently controlled immutable registry; use approved signature verification and trust policies (advanced supply-chain security belongs to downstream modules).

For the roadmap's exact 13-byte CSV fixture, independently construct expected bytes using `printf 'id,value\n1,5\n'` (the line endings are LF, not CRLF). `wc -c < expected.csv` returns the number of bytes. `sha256sum expected.csv` computes the digest and name. To verify a downloaded file using a trusted digest, put the expected digest and the actual controlled filename into a local manifest, then `sha256sum --check manifest`. Never apply an unreviewed remote manifest to arbitrary local paths: inspect filenames, restrict to the expected relative name, reject traversal, unexpected absolute paths, symlinks and extra files. A manifest computed solely from the candidate only proves repeatability of that candidate, not source correctness. `cmp` compares bytes with a trusted local reference: status 0 equal, 1 different, greater than 1 error (check installed tool). Equal size alone is a weak check. SHA-256 plus size and byte comparison provide independent ways to verify this synthetic fixture; a real large artifact may have only trusted signed metadata, not a second copy.

Safe staging procedure:

1. Identify authorized URL, immutable version, expected length and trusted manifest. Check disk capacity and intended destination; never overwrite an existing verified artifact.
2. Create a fresh private working directory on the planned filesystem. Keep partials private and not readable by production jobs. Use exact filenames under that directory. Record expected identity before transfer.
3. Download with a bounded single URL. Preserve status and minimal header evidence. Treat every failure as a candidate requiring explicit investigation, including unexpected successful outcomes.
4. If resuming, validate the partial identity and prefix as far as the trusted reference allows, inspect range response, and verify the entire resulting object. If unsupported or source changed, choose a fresh stage and restart.
5. Check file size and trusted digest; compare bytes if independent reference exists. Validate format/schema and provenance before any downstream consumption. Reject missing, extra or untrusted files.
6. Publish only after all checks succeed. For the single-file lab, a hard link from staged file to a new name in the same private directory has no-replace semantics: it fails if the destination already exists. Both names refer to the same inode; do not mutate it through either link after publication. This is not a backup or a durable distributed commit. Real storage systems may need approved atomic rename/no-replace, locking, fsync or versioned object-store semantics.
7. Record sanitized evidence; keep only permitted manifest, size, digest, status and version. Remove only owned scratch data or quarantine a rejected file under explicit policy. Preserve previous valid artifacts. Cleanup is not secure erasure, and abnormal termination can leave private files for later inspection.

```text
Source + trusted release metadata -> private .part -> validation gate
    failure or mismatch -> reject, preserve prior good version
    verified bytes + provenance -> approved publish -> read-only consumer
```

## 8. Practical admission and environment preparation

Use native Linux or a disposable VM approved for local socket tests. WSL2/container loopback refers to that environment; host and container may have different network namespaces, proxy settings, filesystem semantics and permissions. Do not run on a remote production host or a shared machine with unrelated local clients. Never use root, `sudo`, public endpoints or real account credentials. Require explicit permission and isolation; if the only environment lacks it, use paper examples instead. Use GNU Wget with the listed flags, GNU coreutils, Python 3 standard library, `ss` (iproute2), curl and `cmp` (diffutils). Missing tools: stop that branch, consult the distribution's approved installation process in a disposable VM; no global installation is needed for this lesson. Verify the interpreter and commands are trusted system binaries, not unexpected aliases/scripts. This exercise relies on GNU/Linux process and socket behavior. No privilege escalation is needed.

Read-only inventory (run in Bash):

```bash
id -u
for tool in wget curl python3 ss timeout sha256sum wc cmp mktemp; do
    command -v "$tool" >/dev/null || { printf 'Missing %s\n' "$tool" >&2; exit 1; }
done
wget --version | head -n 1
curl --version | head -n 1
python3 --version
ss -V
timeout --version | head -n 1
```

Root UID 0 is a stop condition. Check that `wget --help` lists `--no-config`, `--no-netrc`, `--no-hsts`, `--no-cookies`, `--no-proxy`, `--max-redirect`, `--compression` and `--no-use-server-timestamps`. Review organization policy before executing even local proxy exclusion; no global proxy settings are edited. The fixture uses numeric loopback addresses and OS-allocated ephemeral ports only, checks the exact listener and PID using `ss`, and confines files to an auto-created mode-0700 workspace. The original server is an unmodified simple teaching fixture not hardened against unrelated local clients; isolation is a prerequisite, not guaranteed by loopback alone. The supplementary range server serves only fixed bytes and known paths, and records synthetic request metadata. No actual artifact registry, authentication, inference, billing or TLS is implemented by these tests.

Create a fresh private working directory for the two script source files (only after admission):

```bash
umask 077
LAB_SRC=$(mktemp -d) || exit 1
cd -- "$LAB_SRC" || exit 1
printf 'Private script directory: %s\n' "$LAB_SRC"
```

Save the following two code blocks to the exact named files in that directory. Do not use existing files or paste code into a privileged shell. Read the code first: all HTTP requests go to the two owned loopback servers, there are no external redirects, no real tokens, no arbitrary file-serving paths, and all writes are private. If your installed version lacks an option or the ownership check fails, stop; do not remove the guard to force a pass.

## 9. Supplied laboratory fixtures

### Original shared mock (`mock_api.py`)

Preserve this source from the module roadmap. Use HTTP mode only here. `/artifact` returns the fixed 13-byte CSV and does not implement Range. Its optional TLS mode is reserved for Lesson 15; do not create keys or invoke it now.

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

### Supplementary controlled Range laboratory (`wget_lab.py`)

The script below starts the original mock and independently generates a known reference, then runs the range fixture. The stable synthetic binary contains 4096 bytes, with byte value `i mod 256` at offset i. The partial is 1024 bytes. The second server has fixed responses for `/stable.bin`, `/ignore.bin`, `/interrupted.bin` and one local redirect. It handles only the narrow range grammar used by this lab; not a general HTTP range server. A deliberately truncated body tests real server-side early EOF, not an actual user-interrupted transfer. The bad-prefix branch is a deliberately unsafe operation **only on a throwaway synthetic file** to demonstrate the danger, never a procedure to follow on valuable data. All checks are independent of the command's exit status; inspect the output and stop if any assertion fails.

```python
"""Bounded synthetic fixture. Run only on an authorized disposable Linux lab."""
import hashlib
import http.server
import os
from pathlib import Path
import re
import subprocess
import sys
import tempfile
import threading

# Server content and independent expected-file construction are separate.
DATA = bytes(range(256)) * 16
N = 4096
PREFIX = 1024
assert len(DATA) == N
BASE_OPTS = ['wget', '--no-config', '--no-netrc', '--no-hsts', '--no-cookies',
             '--no-proxy', '--timeout=3', '--tries=1', '--max-redirect=0',
             '--compression=none', '--no-use-server-timestamps', '--server-response']
checks = 0

def check(condition, label):
    global checks
    if not condition:
        raise AssertionError(label)
    checks += 1
    print('PASS:', label, flush=True)

def inspect(port, pid):
    p = subprocess.run(['ss', '-H', '-4', '-ltnp', 'src', '127.0.0.1',
                        'sport', '=', f':{port}'], capture_output=True, text=True, timeout=3)
    if p.returncode:
        raise RuntimeError('ss inspection failed')
    rows = [r for r in p.stdout.splitlines() if f'127.0.0.1:{port}' in r.split()]
    if pid is None:
        return not rows
    return len(rows) == 1 and bool(re.search(rf'\bpid={pid},fd=\d+\b', rows[0]))

def run_wget(directory, url, *args, redirects=False):
    opts = BASE_OPTS.copy()
    if redirects:
        opts[opts.index('--max-redirect=0')] = '--max-redirect=1'
    # All caller URLs are derived exclusively from owned fixture ports.
    p = subprocess.run(opts + list(args) + [url], cwd=directory,
                       capture_output=True, text=True, timeout=8)
    statuses = re.findall(r'^\s*HTTP/\d(?:\.\d)?\s+(\d{3})\b', p.stderr, re.M)
    ranges = re.findall(r'^\s*Content-Range:\s*(.+)$', p.stderr, re.M | re.I)
    print(f'wget status={p.returncode} HTTP={statuses} Content-Range={ranges}', flush=True)
    return p.returncode, statuses, ranges

def digest(path):
    return hashlib.sha256(path.read_bytes()).hexdigest()

def verify(path, reference):
    return (path.is_file() and path.stat().st_size == reference.stat().st_size
            and digest(path) == digest(reference)
            and path.read_bytes() == reference.read_bytes())

class RangeMock(http.server.BaseHTTPRequestHandler):
    def setup(self):
        super().setup()
        self.connection.settimeout(3)

    def log_message(self, *args):
        pass

    def do_GET(self):
        if self.path == '/redirect':
            self.send_response(302)
            self.send_header('Location', '/stable.bin')
            self.send_header('Content-Length', '0')
            self.end_headers()
            self.server.events.append((self.path, self.headers.get('Range'), 302, 0))
            return
        if self.path not in ('/stable.bin', '/ignore.bin', '/interrupted.bin'):
            self.send_error(404)
            return
        r = self.headers.get('Range')
        start, status = 0, 200
        if r and self.path != '/ignore.bin':
            m = re.fullmatch(r'bytes=(\d+)-', r)
            if not m or int(m.group(1)) >= N:
                self.send_response(416)
                self.send_header('Content-Range', f'bytes */{N}')
                self.send_header('Content-Length', '0')
                self.end_headers()
                self.server.events.append((self.path, r, 416, 0))
                return
            start, status = int(m.group(1)), 206
        body = DATA[start:]
        self.send_response(status)
        self.send_header('Content-Type', 'application/octet-stream')
        self.send_header('Content-Length', str(len(body)))
        self.send_header('ETag', '"lab-v1"')
        if self.path != '/ignore.bin':
            self.send_header('Accept-Ranges', 'bytes')
        if status == 206:
            self.send_header('Content-Range', f'bytes {start}-{N-1}/{N}')
        self.end_headers()
        # Deliberate server-side early EOF, not a user Ctrl-C experiment.
        sent = body[:PREFIX] if self.path == '/interrupted.bin' and not r else body
        self.wfile.write(sent)
        self.wfile.flush()
        self.server.events.append((self.path, r, status, len(sent)))
        self.close_connection = True


def main():
    if os.geteuid() == 0:
        raise SystemExit('Use a normal unprivileged lab account, not root')
    os.umask(0o077)
    os.environ['LC_ALL'] = 'C'  # Stable parsing of synthetic local diagnostics.
    with tempfile.TemporaryDirectory(prefix='wget-lab-') as tmp:
        root = Path(tmp)
        check(root.stat().st_mode & 0o777 == 0o700, 'private workspace mode')
        expected_csv = root / 'expected.csv'
        subprocess.run(['bash', '-c', "printf 'id,value\\n1,5\\n' > expected.csv"],
                       cwd=root, check=True, timeout=3)
        mock = Path(__file__).resolve().with_name('mock_api.py')
        # The outer timeout bounds this process and its direct child.
        proc = subprocess.Popen([sys.executable, str(mock)],
                                cwd=root, stdout=subprocess.PIPE, stderr=subprocess.DEVNULL,
                                text=True)
        try:
            import select
            if not select.select([proc.stdout], [], [], 3)[0]:
                raise RuntimeError('mock did not announce port')
            port = int(proc.stdout.readline().strip())
            check(proc.poll() is None and inspect(port, proc.pid), 'original mock owned listener')
            base = f'http://127.0.0.1:{port}'
            r = run_wget(root, base+'/artifact', '-O', 'wget-artifact.part')
            check(r[:2] == (0, ['200']), 'full original Wget HTTP 200 and exit 0')
            part = root / 'wget-artifact.part'
            check(verify(part, expected_csv), 'original artifact size, digest and byte equality')
            c = subprocess.run(['curl','-q','--noproxy','127.0.0.1','--proto','=http',
                                '--connect-timeout','2','--max-time','4','--fail',
                                '--silent','--show-error','-o','curl-artifact.part',base+'/artifact'],
                               cwd=root, timeout=6)
            check(c.returncode == 0 and verify(root/'curl-artifact.part', expected_csv)
                  and part.read_bytes() == (root/'curl-artifact.part').read_bytes(), 'curl/Wget independent comparison')
            w = subprocess.run(['wc','-c','wget-artifact.part'], cwd=root, timeout=3,
                               capture_output=True, text=True)
            check(w.returncode == 0 and w.stdout.split()[0] == '13', 'wc independently confirms 13 bytes')
            for left, right in [('expected.csv','wget-artifact.part'),
                                ('curl-artifact.part','wget-artifact.part')]:
                cmp = subprocess.run(['cmp',left,right], cwd=root, timeout=3)
                check(cmp.returncode == 0, f'cmp verifies {left} equals {right}')
            manifest = root / 'expected.sha256'
            manifest.write_text(f'{digest(expected_csv)}  wget-artifact.part\n')
            sha = subprocess.run(['sha256sum','--check','expected.sha256'], cwd=root, timeout=3, capture_output=True)
            check(sha.returncode == 0, 'trusted local manifest matches')
            altered = root/'altered.part'; altered.write_bytes(b'id,value\n1,6\n')
            check(altered.stat().st_size == 13 and not verify(altered, expected_csv), 'same-size corruption rejected')
            (root/'bad.sha256').write_text(f'{digest(expected_csv)}  altered.part\n')
            bad = subprocess.run(['sha256sum','--check','bad.sha256'], cwd=root, timeout=3, capture_output=True)
            check(bad.returncode == 1, 'sha256sum rejects wrong digest')
            print('CSV size=13 SHA256='+digest(part), flush=True)
            r = run_wget(root, base+'/missing', '-O','missing.part')
            check(r[:2] == (8,['404']), 'missing resource nonzero status')
            os.link(part, root/'artifact.csv')
            try:
                os.link(altered, root/'artifact.csv')
            except FileExistsError:
                check(verify(root/'artifact.csv', expected_csv), 'existing verified artifact preserved')
            else:
                raise AssertionError('unexpected overwrite')
        finally:
            proc.terminate()
            proc.wait(timeout=4)
            proc.stdout.close()
        check(inspect(port, None), 'original mock listener removed')

        expected = root/'expected-model.bin'
        expected.write_bytes(bytes(i % 256 for i in range(N)))
        server = http.server.HTTPServer(('127.0.0.1', 0), RangeMock)
        server.events = []
        port2 = server.server_port
        th = threading.Thread(target=server.serve_forever, daemon=True)
        th.start()
        try:
            check(inspect(port2, os.getpid()), 'range fixture owned listener')
            base2 = f'http://127.0.0.1:{port2}'
            # Separate directories prevent filename collision or accidental reuse.
            def stage(name):
                d = root/name; d.mkdir(mode=0o700); return d
            d = stage('resume'); f=d/'stable.bin'
            f.write_bytes(expected.read_bytes()[:PREFIX])
            check(f.read_bytes() == expected.read_bytes()[:PREFIX], 'known prefix matches before resume')
            r = run_wget(d, base2+'/stable.bin', '-c')
            check(r == (0,['206'],['bytes 1024-4095/4096']), 'resume HTTP 206 exact Content-Range')
            check(server.events[-1] == ('/stable.bin','bytes=1024-',206,3072), 'server observed correct requested offset and suffix size')
            check(verify(f, expected), 'resumed full artifact integrity')
            print('RESUME size=4096 SHA256='+digest(f), flush=True)
            d = stage('interrupted'); f=d/'interrupted.bin'
            r = run_wget(d, base2+'/interrupted.bin')
            check(r[0] != 0 and r[1] == ['200'] and f.stat().st_size == PREFIX, 'early EOF retains 1024-byte partial with failure status')
            check(f.read_bytes() == expected.read_bytes()[:PREFIX], 'interrupted prefix matches trusted reference')
            r = run_wget(d, base2+'/interrupted.bin','-c')
            check(r == (0,['206'],['bytes 1024-4095/4096']) and verify(f,expected), 'recovery after actual server-side early EOF')
            # Deliberately wrong prefix ONLY to demonstrate why exit 0 is insufficient.
            d = stage('bad-prefix'); f=d/'stable.bin'
            f.write_bytes(b'X'+expected.read_bytes()[1:PREFIX])
            r = run_wget(d, base2+'/stable.bin','-c')
            check(r[0]==0 and f.stat().st_size==N and not verify(f,expected), 'wrong prefix yields exit 0 but full checksum fails')
            # A Range-ignoring server can restart rather than append.
            d=stage('ignored-range'); f=d/'ignore.bin'; f.write_bytes(expected.read_bytes()[:PREFIX])
            r=run_wget(d,base2+'/ignore.bin','-c')
            check(r[:2]==(0,['200']) and server.events[-1]==('/ignore.bin','bytes=1024-',200,N), 'server ignored Range and sent full body')
            check(verify(f,expected), 'ignored Range replaced partial with verified full file')
            d=stage('range-416')
            r=run_wget(d,base2+'/stable.bin','--header=Range: bytes=4096-','-O','unsatisfied.part')
            check(r == (0,['416'],['bytes */4096']) and not verify(d/'unsatisfied.part',expected), 'unsatisfied Range 416 returns exit 0 but no verified artifact')
            d=stage('redirect-block')
            r=run_wget(d,base2+'/redirect','-O','redirect.part')
            check(r[0]!=0 and r[1]==['302'], 'redirect blocked by default lab policy')
            d=stage('redirect-allow')
            # This specific fixture has exactly one known relative redirect to itself.
            r=run_wget(d,base2+'/redirect','-O','redirect.part',redirects=True)
            check(r[:2]==(0,['302','200']) and verify(d/'redirect.part',expected), 'one explicitly authorized local redirect verified')
        finally:
            server.shutdown(); th.join(timeout=3); server.server_close()
        check(not th.is_alive() and inspect(port2,None), 'range fixture listener removed')
    check(not root.exists(), 'private temporary workspace removed')
    print(f'FINAL: {checks} assertions passed', flush=True)

if __name__ == '__main__':
    main()
```

## 10. Guided learning activities: predict, execute, verify

Run the complete harness after admission. It checks its own workspace permissions, uses an independent per-command process deadline and asserts cleanup. `timeout` also encloses the entire fixture, including its direct child. If a test fails before its normal cleanup completes, inspect only the recorded owned processes and private workspace; do not terminate unrelated services or remove unknown directories. Keep the source directory to review the exercise, not the transient artifacts. Execute only once unless you have a reason to repeat in a newly allocated stage.

```bash
[ "$(id -u)" -ne 0 ] || { printf 'Stop: root account\n' >&2; exit 1; }
timeout -k 1s 45s python3 ./wget_lab.py
rc=$?
printf 'Fixture/wrapper exit=%s\n' "$rc"
[ "$rc" -eq 0 ] || exit "$rc"
```

The harness runs the following activities, in order. First predict results without reading the illustrative outcomes. Then execute the single script and compare observations to your predictions. No extra live URLs are required. The commands in the activity descriptions are equivalent command patterns for explanation; the executable harness constructs argument arrays with no shell interpolation. Do not independently run them against a guessed port or copy a port from prior logs. The `BASE` below denotes the currently verified owned numeric loopback URL, never an internet address.

**Activity A — Full artifact and output selection.** Predict what happens if the destination already exists. The fixture intentionally chooses a fresh output and uses the roadmap's `wget --no-proxy --timeout=3 --tries=1 -O wget-artifact.part "$BASE/artifact"` pattern with extra local-only admission options. Identify HTTP status, Wget status, named destination and expected size. Independently compare `wget-artifact.part` with a reference produced by `printf 'id,value\n1,5\n'`. The program also downloads via curl with an explicit output filename, then compares both files against the reference. The expected size is 13 bytes and the expected SHA-256 is `0651cb0dd358dd3ae9a73649d227baaef80bdd29bdcfcc0236f2be543746203e`. A mismatch is failure even if both tools report success. Explain why two downloads from the same source alone would not be an independent oracle.

**Activity B — Integrity rejection and prior-file preservation.** The harness constructs a same-size CSV with a different value, checks a manifest containing the *trusted* expected hash and altered local name, and observes a failure. Compare size versus checksum reasoning. It then publishes verified content under the new name `artifact.csv`, attempts an intentional collision with the altered file, and confirms the original remains unchanged. Wget never writes directly to that published name. Explain why a hard link is not a duplicate copy and why a published link must not be edited through its stage name. A missing endpoint is also tested with the separate `missing.part` destination; any created empty/partial file must not be accepted.

**Activity C — Known partial and actual resume.** The second fixture uses a different private stage and `stable.bin` whose URL basename is known. The first 1024 bytes are taken from the independent expected file. Predict `Range: bytes=1024-` and response `206` with `Content-Range: bytes 1024-4095/4096`. The harness executes Wget with `-c` and the known local URL, not `-O`. It independently checks the server-observed Range value and the returned suffix byte count. Full file digest must equal `c8f5d0341d54d951a71b136e6e2afcb14d11ed8489a7ae126a8fee0df6ecf193`. The result proves this controlled continuation, not support for every server, encoding or Wget implementation.

**Activity D — Actual server-side interrupted body.** On the first GET to `/interrupted.bin`, the server advertises a full 4096-byte response and intentionally sends only 1024 bytes, then closes. A nonzero transfer status and retained compatible partial are expected in this GNU Wget version. A valid HTTP 200 does not contradict incomplete transfer. The script verifies the actual partial prefix before issuing a new `-c` retrieval, then checks HTTP 206 and final full hash/bytes. If another platform discards the partial, record that outcome and use a fresh full retrieval rather than pretending resume worked. This is not a Ctrl-C experiment and does not measure genuine congestion or a timeout.

**Activity E — Wrong-prefix trap.** Only the synthetic negative stage has a deliberately modified first byte. The server still serves the correct suffix for offset 1024. Predict the result of appending that suffix. The expected outcome is correct final length, possible success status and incorrect full hash. Reject it. A real resume workflow must not issue this request if the prefix fails its trusted checks; the deliberate exception exists only to demonstrate the failure. Explain how the same issue arises if a remote artifact is replaced with a different version. Never copy the corrupt staged file to a model or dataset destination.

**Activity F — Range ignored.** The `/ignore.bin` endpoint ignores the Range request and returns the full 4096-byte representation with status 200. GNU Wget may restart the download, overwriting the partial in its isolated stage. The harness verifies the server received the Range request but sent the full bytes, then checks final integrity. Record this as restart, not suffix reuse. Explain the added network cost and why a real production workflow should choose a new stage when range support is uncertain rather than relying on overwriting partial data.

**Activity G — Unsatisfied range.** A single explicit `Range: bytes=4096-` against the fixed 4096-byte file is unsatisfiable. The server returns `416` and `Content-Range: bytes */4096`. In the selected Wget version, this particular command reports exit 0; do not accept the unverified output file. The harness checks status, headers and failure of full verification. An implementation that reports a different Wget status is not necessarily wrong; collect evidence rather than editing checks until they pass. This explicit header exercise is not a normal resume workflow. Avoid manual Range headers in a production download unless the client/server protocol and output assembly are carefully designed.

**Activity H — Controlled redirects and cleanup.** Default maximum redirects is zero; the mock redirect should not be followed. The separately authorized local redirect branch allows one known relative Location `/stable.bin` served by the same fixture, and verifies the response sequence and artifact. A finite redirect count is not a general destination allowlist. The script terminates only its original mock child, stops its own server thread, closes its listeners and verifies that the ephemeral listeners and temporary workspace are gone. A failed cleanup assertion is a failure even when previous data checks succeeded.

### Expected observations versus your actual evidence

The table is a prediction for the supplied version-compatible fixture, not a claim about your own machine. Use the actual output when recording evidence.

| Activity | Expected protocol result | Expected verification |
|---|---|---|
| A | 200, exit 0 | 13 bytes, reference matches Wget and curl |
| B | 404 for missing URL | Incorrect digest rejected; prior artifact unchanged |
| C | 206, range 1024–4095/4096 | 3072 bytes sent by server, 4096 bytes after resume, digest matches |
| D | initial 200 with incomplete body, then 206 | 1024-byte retained prefix checked; full hash after recovery |
| E | 206 may still exit 0 | Final length correct; hash and byte comparison fail |
| F | 200 despite Range request | Full data sent, restart not continuation, final digest matches |
| G | 416 with current total length | No verified output even if exit 0 |
| H | 302 blocked; then 302→200 for allowed local redirect | Valid artifact only on authorized branch; listeners removed |

## 11. Evidence capture and independent diagnostic reasoning

Create a short sanitized evidence record (in your existing learning notes or private study directory; do not change the curriculum tree). Record environment, Wget version, ordinary UID, admission and isolation scope, logical endpoint labels, expected/actual statuses, actual Range and Content-Range for the synthetic fixture, expected and actual size/hash, whether bytes were reused or fully sent, independent verification outcome, error interpretation, safe follow-up, and cleanup. Record a blocked test as blocked or unperformed, not as a pass. Avoid sharing absolute home paths, environment dumps, proxy secrets, cookies, full signed URLs or raw response logs from real services. Test-run IDs and time can be included if allowed. Preserve verified artifacts in approved storage, not in evidence bundles containing secret model data.

A small diagnostic table for independent reasoning:

| Symptom | First hypothesis | Minimal safe discriminating evidence | Action |
|---|---|---|---|
| DNS failure | Hostname cannot be resolved | Prior name-resolution lesson on authorized host | Fix approved resolver/URL; do not switch arbitrary DNS |
| Connection refused | No listener or explicit rejection | Owned endpoint and `ss`, route lookup | Confirm correct service and port; do not kill another listener |
| Read timeout | Idle response or network stall | Distinguish elapsed time, server logs and transport status | Bound retries; inspect service with owner |
| HTTP 200, partial file | Early EOF, write error or incorrect response | Wget status, byte count and trusted expected size | Reject publication; decide if resume compatible |
| HTTP 206, wrong hash | Stale partial, changed version, wrong encoding | Trusted manifest and prefix/version evidence | Reject, stage fresh verified version |
| HTTP 200 after Range | Server ignored range or conditional validator changed | Observe Range request/response; compare bytes | Classify restart; verify whole file |
| HTTP 416 | Offset unsatisfiable or version changed | Content-Range total, actual local size, trusted identity | Never assume complete; fresh stage if uncertain |
| TLS verification failure | Clock, hostname, chain or approved trust issue | Lesson 15 checks | Stop, repair approved trust; no verification bypass |
| File I/O failure | Permissions, storage exhaustion or wrong destination | `df`/file permissions on own paths | Allocate staging; preserve valid outputs; do not chmod system paths |
| Digest mismatch | Corruption or wrong origin/version | Independently trusted manifest, correct filename and version | Reject/quarantine; investigate source, do not bless new hash |

When presenting a diagnosis, say what the evidence establishes and what remains uncertain. A 416 is not proof of network failure, 200 not proof of complete body, 206 not proof of correct prefix, and 0 not proof of correct bytes. A single slow download is not proof of congestion. Avoid changing DNS, firewall, proxy or TLS settings just to make a command succeed. When in doubt, stop and escalate to the artifact owner or platform engineer. Re-run only a controlled test that can distinguish hypotheses; repeated blind downloads consume resources and may obscure the cause.

## 12. Engineering applications, trade-offs and compatibility

| Engineering context | Application and decision |
|---|---|
| Data engineering | Acquire a pinned release of a dataset into private staging, compare manifest and record count, then ingest. Resume only a compatible version. Do not parse or decompress untrusted inputs before safety checks. |
| ML engineering | Retrieve an immutable checkpoint for evaluation, compare known digest, then validate format. Model serialization can execute code; apply approved loader and supply-chain policy. |
| MLOps/ML platform | CI jobs stage artifacts, validate and publish versioned copies; failed downloads do not replace serving versions. Use a registry client when it offers verified identity and policy. |
| Generative AI engineering | Download tokenizer, weights and configuration as a consistent versioned set. A correct digest for one file does not establish compatibility of the whole set. Follow licensing and access constraints. |
| AI infrastructure | Limit concurrency and bandwidth; avoid fetching identical huge artifacts on every worker. Consider controlled caches with integrity and access isolation rather than trusting stale copies. |
| DevOps/SRE | Use bounded retries, deadlines, stage checks and sanitized logs; define when a failed rollout keeps the old artifact and escalates. |
| Solution engineering | Provide reproducible proof of version, bytes and digest without sharing customer data or signed URLs. |

Wget vs curl: Wget is convenient for one known file and continuation with standard naming; curl is useful for explicit request control, typed JSON APIs, header and timing inspection, and can also resume with `--continue-at` when supported. Neither is a complete deployment or backup tool. Avoid recursive downloading even though Wget supports it; it violates this lesson's bounded single-resource objective. A package manager, content-addressed registry or approved model hub client may be preferable for signed releases, manifest handling, access governance, deduplication and version dependencies. Later transfer lessons cover SSH/SFTP/rsync; their transport security and continuation semantics are different. Do not assume they reuse the same byte-offset procedure.

Trade-offs: full restart is simpler and may be safest when version identity or partial prefix is unknown, but wastes bandwidth. Resume can save time and bytes, but adds validation complexity and dependence on server behavior. Hashing costs CPU and disk reads; it protects against many corruption modes and prevents much more expensive failed training or serving incidents. A local reference doubles storage; production can use a signed digest instead when trusted. Keeping prior versions improves rollback but requires storage and retention policy. Atomic local visibility does not imply crash durability, cross-host consistency or object-store atomicity. Multiple concurrent jobs can race to publish, so use approved version naming/locking and avoid mutable `latest` aliases as proof of identity.

On Debian/Ubuntu GNU Wget is commonly installed as `wget`, but minimal containers, WSL distributions, Fedora/RHEL and other environments vary. Inspect actual implementation and flags, filesystem type and permissions; don't assume `--no-config`, `--compression`, `ss` output or Wget exit statuses are available unchanged. WSL-mounted filesystems and container mounts may differ in permission behavior and hard-link support. If hard links are not supported, don't silently switch to an overwrite operation; stop and use an approved no-replace publication mechanism. The supplied fixture assumes Linux `/proc`/socket visibility sufficient for own PID inspection and normal local filesystem semantics. Restricted containers may block socket creation or visibility; record the limitation and reason through the examples. No need to install kernel capabilities, open ports, or grant elevated privileges for a learner test.

## 13. Worked mathematical and logical examples

1. **CSV byte count:** header `id,value` is 8 ASCII characters + LF = 9 bytes; data `1,5` is 3 + LF = 4 bytes. Total 13; 13 × 8 = 104 bits. CRLF instead of LF changes both byte count and digest.
2. **Range arithmetic:** N = 4096, P = 1024. Last zero-based offset = 4095. Suffix length = 4095−1024+1 = 3072 bytes. Local prefix is 1024/4096 = 25%; suffix is 75%. If the server ignores the range, it may send 4096, which is 1024 extra bytes relative to successful continuation. The final local candidate should still be 4096, not 5120; validate instead of appending a 200 response manually.
3. **Model transfer time:** 2 GiB = 2048 MiB = 2,147,483,648 bytes. At sustained payload rate 8 MiB/s, ideal time = 2048/8 = 256 s = 4 min 16 s. Suppose 512 MiB is a trusted compatible prefix: remaining 1536 MiB, ideal time 192 s, saved 64 s. These exclude hashing, setup, retry delays and contention; no live performance claim.
4. **Rate conversion:** 512 KiB/s = 512×1024 bytes/s = 524,288 bytes/s = 4,194,304 bits/s (about 4.19 Mbit/s decimal). A 32 MiB download at that rate ideally takes 32×1024/512 = 64 s. Do not confuse kbit/s and KiB/s. A pacing option limits intended transfer speed, not total storage or network cost.
5. **Storage:** Old verified artifact 2 GiB, new staged complete artifact 2 GiB, and separately kept independent reference 2 GiB require 6 GiB logical bytes, before metadata and headroom. If the reference is a trusted small manifest rather than a second full copy, two full versions use 4 GiB. Hard-link publication within one filesystem need not allocate another data copy; inode, metadata and filesystem-specific effects remain.
6. **Integrity:** SHA-256 produces 32 bytes (256 bits), 64 hex characters. Changing one byte out of 4096 alters 1/4096 ≈ 0.0244% of the bytes. The file size can remain exactly equal; no acceptable probability of integrity can be derived from that percentage. Compare the full digest, not a sample or digest prefix.
7. **Nominal operation budget:** An outer limit 45 s plus kill-after grace 1 s gives a nominal 46 s limit; actual scheduling/signal handling can differ. Three ideal 8-second transfers with 1-second waits between them would be 26 s, excluding overhead. It is incorrect to multiply read-idle timeout by tries and call the result a strict total timeout.
8. **Cost illustration:** If an artifact is 4 GiB and a compatible partial is 3 GiB, a successful range retrieves 1 GiB instead of 4 GiB, saving 75% of payload. If a hypothetical approved network policy charges 2 units per GiB of transferred payload, ideal extra cost of a restart is 6 units. Actual metering may include other traffic, cache behavior and retries; this is not a provider quote. No paid resources are used.

## 14. Independent practice and mastery preparation

Do these without copying the guided answers. Use only synthetic data and the same admitted environment; for scenarios requiring unavailable tools or real services, produce a paper plan with expected evidence and label it unexecuted. Do not extend the fixture to expose external interfaces, use arbitrary URLs or serve local files. Independent activities are not permission to change system networking.

1. Describe the download path from user command to kernel socket and local file. Mark where transfer completion and integrity differ.
2. Compare Wget and curl for an API response versus one immutable model artifact. Propose bounded commands using placeholders only.
3. Review a proposed `wget -O` command aimed at an existing valid file. Identify the risk and design a fresh staged path and admission check.
4. For a 12,345-byte file and known 2,500-byte prefix, derive the expected single range and suffix size. Explain why 200 instead of 206 changes interpretation.
5. Explain why an advertised Accept-Ranges header and a successful command exit do not establish continuation or correctness.
6. Predict what could happen if remote content changes but its name and total size stay constant. Specify the evidence that would make resume admissible or require restart.
7. Use a different local synthetic reference (no network needed) to design a same-size corruption test with `sha256sum --check`. Record expected vs actual exit and reject policy.
8. Design a safe plan for a 416 response with local size equal to the remote length. Distinguish what is known and what must be verified before publication.
9. Interpret an HTTP 200 response that advertised 4096 bytes but transferred only 1024, then exited with a nonzero status. Plan recovery without assuming a timeout.
10. Propose a redirect policy for an artifact URL whose Location points to a different hostname. Address source approval, HTTPS, credentials and maximum redirect count.
11. Estimate ideal duration and additional storage for a new 6 GiB artifact with 2 GiB already verified as a compatible prefix at 12 MiB/s. Clearly state assumptions.
12. Explain why a hash supplied by the same untrusted server does not authenticate the artifact. Design a trusted metadata approach appropriate to a model registry.
13. Compare the intended effect of `--timeout`, `--tries`, `--limit-rate` and an outer process deadline. Identify what each does *not* bound.
14. Design a failure-preserving publication workflow for two competing download jobs. Identify filesystem dependencies, no-overwrite behavior, cleanup ownership and evidence.
15. Write a one-page diagnostic record for the supplied fixture or a paper alternative: environment, predicted/actual status, response range, prefix check, full hash, decision, cleanup and limitations. Defend why each test is sufficient for its claimed conclusion and not broader claims.

## 15. Cleanup, mastery gate and downstream integration

After normal execution, the automated harness verifies owned listeners removed and its generated temporary workspace deleted. The two reviewed script files remain in the source directory you created. Keep them only in the approved private location or remove those two known files and the empty directory after your study. Do not use broad recursive deletion or kill by name. If interrupted, inspect your own recorded workspace, ownership and listener identifiers before cleanup. If identity cannot be established, stop and ask the lab owner; do not assume any matching port belongs to your process. Save only sanitized evidence, not real tokens, private logs or unapproved artifacts.

Self-assessment gate (not a claim of achieved mastery): demonstrate that you can independently retrieve the exact roadmap CSV with Wget, compare it against curl and an independent trusted reference, reject an invalid digest and preserve an existing valid file; explain Range support, 200/206/416 and local prefix assumptions; interpret exit statuses and distinguish early EOF, timeout, server errors and verification failure; show a successful controlled resume with range evidence if an admitted fixture is available, or provide a clearly labeled conceptual plan and mark execution pending; justify source provenance and no TLS bypass; reason through the numerical examples with units; and defend a bounded safe workflow without relying on an AI-generated answer. If any applicable item fails, revise §§2–7, repeat only authorized local tests and record the pending gate. Do not claim competence merely because the fixture prints PASS.

Downstream: the next lesson, `15-http-https-tls-certificates-and-openssl-s-client.md`, deepens verified transport identity. Proxy handling follows it. Later secure transfer, rsync and artifact-transfer projects reuse the staging, immutable-version, trusted-manifest and recovery principles learned here, but require their own protocol and environment verification. The final module assessments require independent diagnosis and evidence rather than memorized commands.
