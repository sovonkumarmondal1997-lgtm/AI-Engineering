# Linux curl: Query Parameters, JSON Bodies and File Downloads

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/` — Stage 1  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/`  
**Lesson:** 12 · Scheduled file 13/57  
**Suggested study time:** 5–7 hours, including independent practice and review.

## 1. Purpose, prerequisites and learning outcomes

A network connection can succeed while an API request is semantically wrong. A download may complete while producing a corrupt, incomplete or unexpected artifact. Engineers therefore need more than the ability to send a curl command: they must construct the intended request, preserve data through shell and HTTP boundaries, validate the response and protect existing files.

This lesson extends `11-curl-http-methods-headers-and-response-codes.md`. Reuse the shell quoting, streams and exit-status skills from Module 01; filesystem permissions, safe paths and checksums from Module 02; and structured JSON processing from Module 03. Recall `ss` listener inspection and endpoint ownership from SC02. If any of these are unfamiliar, revisit the relevant upstream lesson before attempting the practical work. You do not need to implement Python servers, use a cloud account or purchase API access.

By the end, you should be able to:

- Separate URL components and identify which portion is sent to the server.
- Encode arbitrary *synthetic values* without accidentally changing query structure; distinguish shell quoting from URI encoding and JSON escaping.
- Select an appropriate method, send literal or file-based JSON and independently verify the response with jq.
- Distinguish HTTP rejection, malformed JSON, missing fields, incorrect value types and application-level contract violations.
- Download a small immutable fixture into a fresh private staging path; check transport status, HTTP status, content type, exact size, independent checksum and bytes before publication.
- Diagnose redirect, overwrite, partial-file and provenance risks without bypassing trust controls.
- Explain why successful transport and HTTP 200 are necessary but not sufficient conditions for successful data acquisition.

The lesson covers local HTTP and tiny files only. Detailed retry/timing and credential practices belong to Lesson 13, download resumption to Lesson 14, TLS to Lesson 15, proxy configuration to Lesson 16, and API health contracts to Lesson 34.

## 2. URL anatomy and request construction

A URL identifies a resource and the means of accessing it. Study the following *illustrative, non-executable* address; `PORT` is a placeholder for the actual owned mock port, not a number to guess.

```text
http://127.0.0.1:PORT/echo?q=blue%20sky&limit=2#notes
|----| |-------| |--| |--| |-----------------| |---|
scheme    host    port path       query         fragment
```

| Component | Role | Engineering implication |
|---|---|---|
| Scheme | `http` or `https` | Selects protocol; HTTPS adds TLS protection and peer verification |
| Host | Name or IP literal | Identifies destination; hostname may require resolution |
| Port | Optional service endpoint number | Must match the authorized listener; default usually 80 for HTTP, 443 for HTTPS |
| Path | Resource identifier | Not necessarily a filesystem path on the server |
| Query | Application-defined data following `?` | Commonly parsed as key-value pairs, but URI syntax does not mandate that grammar |
| Fragment | Client-side reference after `#` | Not sent as part of an ordinary HTTP request target |

An IPv6 literal in a URL requires brackets, such as `http://[::1]:PORT/`. This lesson uses only IPv4 loopback. A host may resolve to multiple addresses; a proxy or redirect may change the connection path. Never assume that a familiar-looking URL proves authorization. Avoid user-info credentials in URLs; query strings may appear in browser history, logs, proxy traces and process arguments. HTTPS protects traffic in transit to the authenticated peer, not against logging at the peer itself.

The request target for the illustrated URL in typical HTTP/1.1 direct-origin communication is `/echo?q=blue%20sky&limit=2`. The `#notes` fragment remains client-side. HTTP versions and proxy request forms differ; the semantic distinction still holds.

### 2.1 Query versus path versus headers versus body

Consider a hypothetical model registry API. `/models` identifies a collection, `?family=vision&limit=10` selects a result subset, `Accept: application/json` expresses a representation preference, and a JSON body might describe a newly requested model job. Do not use this hypothetical API in the lab.

A parameter name or type is an API contract, not a rule inferred from the URL alone. Some APIs use repeated keys; others use arrays or comma-separated values. Missing, empty and null may have different meanings. A number in a query string is still textual until the application parses and validates it. Query parameters are not a secure place for credentials. A GET with a body has no generally defined semantics; use the API's specified method instead of relying on a server accepting such a request.

## 3. Percent encoding and shell quoting

Percent encoding represents an octet as `%` followed by two hexadecimal digits. The unreserved URI characters are ASCII letters, digits, hyphen, period, underscore and tilde. Reserved characters may act as delimiters in a particular component; encode data when those characters would otherwise be interpreted structurally. Do not percent-encode an entire URL as one value, since doing so would destroy its scheme and separators.

| Raw data character | Encoded data example | Why it matters in a query value |
|---|---|---|
| space | `%20` | Not a literal space in an ordinary URI |
| `&` | `%26` | Often separates parameters |
| `=` | `%3D` | Often separates key and value |
| `#` | `%23` | Would otherwise begin a fragment |
| `+` | `%2B` | Form-style decoders often interpret bare plus as space |
| `%` | `%25` | Introduces percent-encoded octet |
| `/` | `%2F` | May be meaningful in application parsing; encode as value data |
| `é` | `%C3%A9` | Two UTF-8 octets before encoding |

In common form-style query processing, `+` can represent a space; generic URI percent encoding does not universally assign this meaning. The roadmap mock uses Python's `parse_qs`, which implements form-style parsing. Encoding a value before handing it to an encoder a second time changes its meaning: `%20` becomes `%2520`, which decodes once to the literal string `%20`, not to a space. Encode the original logical value exactly once at the correct boundary.

There are three separate transformations:

```text
Shell source -> argument vector -> curl URI/body construction -> HTTP bytes
      quoting       one value              encoding
                                                    |
                                                    v
                                      server parsing -> logical value
```

Shell quotes preserve argument boundaries and prevent shell expansion where appropriate. They are removed by the shell and are not transmitted as HTTP quotes. They do not percent-encode the data inside a query. For example, the argument `"q=$value"` expands the variable as one argument but does not encode it. Use a fixed key plus curl's `--data-urlencode` to encode the value. Never build a command string and execute it with `eval`; do not let untrusted input choose the host, port, option names or output path.

Bash single quotes preserve literal characters except the single quote delimiter itself. Double quotes allow parameter expansion while keeping a variable's value in one argument. Avoid unquoted expansions because they may undergo word splitting and filename expansion. Curl also has its own URL glob syntax involving braces and brackets; `--globoff` disables that feature. Shell quoting alone does not disable curl's URL globbing.

## 4. Curl query construction

The recommended pattern for this laboratory is `-G` (or `--get`) with one `--data-urlencode 'key=value'` argument per parameter. `-G` moves the data options into the query instead of the default POST body. In the `name=value` form curl encodes the value; the name is expected to be appropriately encoded already. Keep names fixed and simple. Multiple data options are joined with ampersands in the constructed query. `--url-query` is an alternative in supporting curl versions (introduced in 7.87.0); check the installed manual before relying on it. Do not mix query construction and body options without checking method semantics.

For `q=a b&c`, the intended encoded value is `a%20b%26c`. The resulting query is `q=a%20b%26c`. An unsafe manual string `q=a%20b&c` would allow the ampersand to become a delimiter. In a hypothetical application the second token could be interpreted as a separate key; the roadmap mock ignores other keys and returns only the first `q`. This limitation is useful for showing that a successful echo does not prove all parameters were processed. Repeated `q` keys are accepted by its parser, but the mock deliberately returns just the first value. An empty or absent `q` yields an empty string. These are fixture behaviors, not general API rules.

Always inspect the API specification: allowed keys, allowed value length, type, repetition rules, pagination and server limits. URI length limits vary across servers and intermediaries; do not assume a universal maximum. Use only short synthetic queries in this lesson. Never move real passwords, bearer tokens or sensitive input into query parameters simply to make an API easy to call.

## 5. JSON request bodies and method selection

JSON is a text-based representation of structured values: objects, arrays, strings, numbers, booleans and null. Keys in objects are strings; values may be any JSON type. JSON requires double quotes around strings and object keys, escape sequences for quotes, backslashes and control characters, and no trailing commas. UTF-8 is the interoperable encoding for JSON exchanged between systems. Duplicate object keys are an interoperability hazard; parsers can disagree on their treatment. Avoid them.

```json
{"name":"sample model","count":2,"enabled":true,"labels":["demo","local"],"note":null}
```

`2` is a number, `"2"` is a string, `true` is a boolean, and `null` is not the string `"null"`. A valid JSON document may still violate the API's expected schema, range or business rules. For instance, an integer count might need to be positive and within a service limit. The mock echoes any small parseable JSON value; it does not enforce a model-specific schema or authenticate the caller.

| Option | Behavior and trade-off |
|---|---|
| `-H 'Content-Type: application/json'` | Declares request representation; does not serialize or validate it |
| `-H 'Accept: application/json'` | Requests a JSON response preference; server may reject or ignore it |
| `--data-binary '...json...'` | Sends literal bytes; generally selects POST unless method changed |
| `--data-binary @request.json` | Reads file content, including newlines, without the transformations of `--data @file` |
| `--data-raw` | Similar to `--data`, but does not interpret initial `@` as filename |
| `--json` | Convenience option introduced in 7.82.0; uses binary-data behavior and JSON Content-Type/Accept headers, but does not validate JSON |
| `-X METHOD` | Overrides request-method string; does not automatically make other options semantically appropriate |

Curl normally chooses POST when data is supplied; adding `-X POST` is unnecessary in the ordinary echo example. Use GET for the read-only query and POST for the authorized synthetic echo. Do not practice PUT, PATCH or DELETE against arbitrary services, as these may modify real state. Method choice follows the API's contract, not the developer's preference. `-d` without explicit Content-Type commonly uses form media type rather than JSON. When reading a file with `--data`, curl removes carriage returns and newlines and NUL bytes; `--data-binary` preserves the bytes. Do not manually set `Content-Length`; let curl compute framing for the request it actually sends.

### 5.1 Safe serialization

Do not interpolate a variable directly inside JSON text such as `'{"name":"'"$value"'"}'`. Embedded quotes, backslashes and newline characters may break syntax or alter meaning. Use jq to construct JSON from typed arguments. `jq -n` starts with no input value; `--arg name "$value"` supplies a string, while `--argjson count 2` supplies a parsed JSON number. Use a fixed jq filter, not one generated from untrusted text. When passing a file as a request body, inspect its source and size first, restrict permissions, and verify it is the intended regular file, not a symlink to sensitive data. Only the explicitly created synthetic file is used here.

## 6. Response validation using jq

Separate these checks: (1) curl's exit status, (2) the HTTP status required by the contract, (3) media type, (4) syntactic JSON validity, (5) expected structure and types, (6) application meaning. The fact that a response is parsable is not proof that it is correct. An HTML 404 response can be valid HTTP without being JSON; a valid JSON error object can have HTTP 200; an empty body might be normal for another endpoint but not for a JSON echo endpoint.

`jq '.'` displays parsed JSON. `jq -r '.name'` emits the unquoted string form when the value is a string; missing fields may produce `null`. `jq -e` uses the last output value to set its status: normally 0 for a result other than false/null, 1 for false/null and 4 when no valid result is produced; parse and other failures have nonzero statuses. A filter returning `0` or an empty string can still be truthy in jq. Make a Boolean assertion instead of assuming any printed value is success. A stream may contain multiple JSON values; `jq -s` collects the parsed values into an array. The exercises use `jq -es 'length == 1 and ...'` for an exact single-document contract. Keep response size bounded before slurping. `jq` is not a complete business-schema validator; apply schema and domain validation where required.

A pipeline can obscure the failure of the first command because Bash ordinarily reports the last command's status. `set -o pipefail` propagates failure from a stage; Bash's `PIPESTATUS` provides individual status values if captured immediately. Even then, curl can exit 0 on HTTP 404 unless failure handling is enabled. Prefer capture to a fresh file, check status and headers, then parse the file. This keeps protocol metadata separate from JSON and supports safe failure analysis. Do not append status text to the JSON stream sent to jq. Do not print credentials or real response bodies in diagnostic evidence.

## 7. Safe file download lifecycle

A file download is a data acquisition operation. It may create local state even when the HTTP method is GET. `curl -o filename URL` selects an explicit local output path. `-O` derives a name from the URL; `-J` with remote naming can incorporate server-provided filename metadata. Avoid automatic names in this lesson: choose fixed local names in a new private directory. Never use a server-controlled name as a destination without validation. Shell quoting avoids splitting but does not prevent traversal or overwriting an existing file.

```text
Approved source and trusted expected manifest
           |
           v
Fresh private directory -> artifact.part -> transfer status + HTTP 200
                                                |
                                                v
                               media type -> size -> SHA-256 -> byte/format checks
                                                |
                                  failure ------+------ success
                                     |                      |
                              quarantine/stop        publish new name only
                                                            |
                                                    preserve prior artifact
```

A partial filename is only a convention, not a guarantee of completeness. Curl can create or truncate an output file before an error occurs; an HTTP failure may leave no file, an empty file or partial data depending on behavior and options. Do not publish or load the `.part` file simply because it exists. Avoid piping downloads into a shell, package installer, model loader or deserializer. An untrusted serialized model can be unsafe even when its checksum matches an untrusted manifest. Provenance and format safety must be independently assessed.

| Check | What it establishes | What it cannot establish alone |
|---|---|---|
| curl status | Transfer tool's reported result | Application content correctness |
| Exact HTTP status | Required response semantics | File contents or authenticity |
| Content-Type | Server's declared representation | Actual valid format |
| `wc -c` | Exact stored byte count | Same-size corruption |
| SHA-256 | Strong integrity comparison against trusted expected digest | Trust if digest was obtained from same untrusted source |
| `cmp` against independent fixture | Byte equality in this lab | Producer identity outside the lab |
| Parser/domain checks | Format and task-specific validity | Complete provenance and security |

For the known fixture use 13 bytes, a locally reconstructed reference and a digest calculated from that reference, not from the downloaded file itself. In a real workflow acquire the expected hash from an authenticated, authorized manifest or independently trusted release channel; signatures and verification of the signing key may be required. A 200 HTML login page or error page can otherwise be mistaken for a CSV, model checkpoint or dataset. Filename extension and Content-Type are useful signals, not proof.

Plan the path before sending a request. Use `umask 077` and a new `mktemp -d` directory on a filesystem you own. Do not use shared writable directories for output except to create a protected unique subdirectory. Check available space for larger authorized artifacts; use storage quotas, expected size and bounded transfers. This lab restricts curl transfers to 4096 bytes and four seconds, with no retries. curl's `--max-filesize` checks size where supported; since 8.4.0 it also aborts when the ongoing transfer exceeds the limit even if size was not known initially. Older implementations can behave differently; this option is not a universal disk-quota or resource-exhaustion guarantee. Only use the known tiny mock endpoints. No decompression or archive extraction is part of the lab.

### 7.1 Publication and recovery

Keep staging and publication on the same filesystem. In a controlled directory, rename can publish a complete verified file atomically with respect to name visibility, but a normal rename can replace an existing name. Atomic visibility does not imply crash durability; durable publication requires additional filesystem-specific synchronization. `mv -n` may skip existing files without an error on some versions, so never treat status zero alone as proof that publication occurred. In this exercise use GNU `ln -T -- artifact.part artifact.csv` without `-f` to create a new name for the verified regular file, failing when the destination already exists. This is a deliberate no-replace alternative to rename, requiring hard-link support on the same filesystem. The `-T` option avoids interpreting a destination directory as a target container. Once published, remove only the owned staging name; the verified bytes remain through the final name. Never edit the staging inode after publication. If hard links are unsupported, stop and choose an approved no-replace publication method rather than weakening the collision check. Keep the previous valid artifact intact on failures. A new version should use an explicit new versioned path rather than overwriting the old version silently.

## 8. Redirects and error interpretation

HTTP redirects can identify a different resource via `Location`, which may be relative or absolute. By default curl does not follow redirects. `-L` (`--location`) enables following; `--max-redirs` caps the number; `--proto-redir` restricts allowed schemes, not hosts. A 301 or 302 can cause curl to change a POST to GET, and 303 ordinarily instructs retrieval of a different resource; 307 and 308 preserve the method. Curl method overrides or `--post301` and related options can alter behavior. Replaying a body may create additional operations or costs. Never automatically follow an unreviewed URL or forward secrets to another origin. Even a permitted scheme and hostname are not proof of authorization. Verify the resolved destination and redirect chain under the applicable policy. For this lab do not use `-L`; the mock does not implement redirects. Inspect a synthetic 302 on paper and decide whether its destination is in scope. HTTP 304 is a cache-validation response, not a normal file download. A partial 206 response is not a complete artifact by default; Lesson 14 covers range and resume behavior.

| Failure | First diagnostic question | Appropriate response |
|---|---|---|
| curl 6 or 7 | Resolution or connection failure? | Reuse DNS, route and socket inspection; no random retries |
| curl 22 | HTTP failure option rejected response? | Inspect code and safe metadata; correct authorized request |
| HTTP 400 | Invalid request syntax or parameters? | Validate serialized JSON, key names and documented types |
| HTTP 415 | Wrong representation? | Compare Content-Type and API contract |
| HTTP 422 | Valid syntax but invalid semantics? | Inspect required fields and domain constraints |
| HTTP 3xx | New destination? | Stop, review Location and authorization; no auto-follow |
| curl 18 or 23 | Partial transfer or local write problem? | Keep staging untrusted; check storage and file permissions |
| curl 28 | Timeout? | Separate connection and transfer; Lesson 13 covers timing |
| curl 63 | Configured maximum file size exceeded? | Stop, review expected size and resource limit |
| jq nonzero | Parse or contract failure? | Distinguish syntax, no output, wrong type and false assertion |

Codes are common interpretations, not universal root causes. Use the installed curl manual for exact exit-code meanings. Do not retry malformed requests blindly, disable certificate checks, increase all timeouts or grant broad filesystem permissions. This lab uses no authenticating headers, credentials or confidential inputs.

## 9. Laboratory admission and shared mock

Use a disposable authorized Linux VM or isolated container with Bash, curl, jq, Python 3, GNU coreutils, `ss` and `ps`. Reuse the original roadmap mock from Lesson 11; the exact source is reproduced below for convenience, not redesigned. The fixture uses only IPv4 loopback and a kernel-assigned port; it has no real authentication, rate enforcement, inference, redirect endpoint, Range handling or upstream calls. Do not expose it to other users or services. It is single-threaded and not hardened against concurrent/untrusted traffic. The server socket timeout in the fixture is not a guarantee against all slow clients; limit the process lifetime externally. No root access, packages, external host, paid API, GPU or cloud resource is required. If a utility is absent, stop and arrange approved installation separately; do not replace a missing tool with a claim of successful verification.

Before running the blocks, launch a fresh dedicated Bash session in terminal B (`bash --noprofile --norc`), create a new private working directory as described in Block A, and save the following supplied code as `mock_api.py` **inside that directory** using your editor. In terminal A, navigate to the same directory using the exact printed path, confirm it contains your source and start `timeout -k 1s 180s python3 mock_api.py`. Record the actual printed port, and identify the exact Python PID using scoped `ss` and `ps` inspection. The socket must be in your UID and network namespace, and you must independently confirm the PID and command belong to your mock. Do not send anything if ownership or endpoint is ambiguous. After the fixture expires, obtain a new port and repeat admission. Do not blindly use a stale port. The exercise blocks each check that the admitted PID still owns the exact listening endpoint. This is a snapshot check, not a guarantee against hostile local process races; an isolated lab is a prerequisite.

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

## 10. Guided activities: predict, execute and verify

Run the blocks in order in the dedicated terminal B session. Stop on failure; each dependent block is intended to run only after its predecessor succeeds. All outputs described in this section are *expected fixture behavior*, not guaranteed results on your machine. Record actual outputs separately. Do not copy real infrastructure addresses or sensitive content into notes.

### Activity A — create a private workspace and verify tools

```bash
# A: new dedicated Bash session; before starting server in terminal A.
set -euo pipefail
umask 077
for tool in curl jq python3 ss ps mktemp wc sha256sum cmp ln timeout awk grep id head rm; do
    command -v "$tool" >/dev/null || { printf 'Missing %s\n' "$tool" >&2; exit 1; }
done
LAB=$(mktemp -d)
cd -- "$LAB"
printf 'Private lab: %s\n' "$LAB"
curl --version | head -n 1
jq --version
```

`set -euo pipefail` is appropriate here because this is a dedicated session: a failed assertion stops dependent execution; expected failures are explicitly handled using `if`. Do not paste into a shell managing unrelated work. Use the fresh path printed in A for both terminals. Save the supplied mock and start it as above before B. Avoid automatic shell cleanup that might delete unknown files; the learner retains the isolated directory for evidence.

### Activity B — verify endpoint ownership and constrain the helper

```bash
# B: enter actual values after independent ownership inspection.
read -r -p 'Verified mock port: ' PORT
read -r -p 'Verified mock Python PID: ' MOCK_PID
[[ $PORT =~ ^[1-9][0-9]{0,4}$ ]] && (( PORT <= 65535 )) || exit 2
[[ $MOCK_PID =~ ^[1-9][0-9]*$ ]] || exit 2
BASE="http://127.0.0.1:$PORT"
check_owner() {
    local row uid
    uid=$(ps -p "$MOCK_PID" -o euid=) || return 1
    [[ ${uid//[[:space:]]/} == "$(id -u)" ]] || return 1
    row=$(ss -H -ltnp "src 127.0.0.1 and sport = :$PORT") || return 1
    [[ $(awk 'END {print NR}' <<< "$row") == 1 ]] || return 1
    [[ $(awk '{print $4}' <<< "$row") == "127.0.0.1:$PORT" ]] || return 1
    [[ $row == *"pid=$MOCK_PID,fd="* ]] || return 1
}
check_owner
labcurl() {
    local path=${1-}
    case "$path" in /echo|/artifact|/health|/broken|/missing) ;; *) return 2;; esac
    shift
    check_owner || return 2
    curl -q --noproxy '*' --proto '=http' --globoff \
        --connect-timeout 2 --max-time 4 --max-filesize 4096 \
        -sS "$@" "$BASE$path"
}
printf 'Admitted owned fixture\n'
```

The scoped `ss` filter checks a single endpoint and the exact PID token; the independent manual ownership confirmation remains mandatory. `-q` first suppresses the default curl configuration; `--noproxy '*'` applies only to the approved local mock, not to a corporate or external proxy policy; `--proto '=http'` permits only HTTP. `--globoff` prevents curl URL glob expansion. The helper is not a general security sandbox: it accepts options as arguments. Use only the exact reviewed calls below; do not add arbitrary URLs, config-file options, redirects, credentials or proxy settings. Do not reuse this function for other targets. All files below are fresh names in the new directory; never rerun a block with an existing output filename without inspecting and choosing a new workspace.

### Activity C — query value round trip

Predict whether the ampersand is part of the value or a separator. Compare the original value after server parsing; inspect the actual effective URL only because all data is synthetic.

```bash
# C
value='a b&c'
meta=$(labcurl /echo -f -G --data-urlencode "q=$value" \
    -o query.json -w '%{http_code}\n%{url_effective}')
code=${meta%%$'\n'*}
effective=${meta#*$'\n'}
[[ $code == 200 ]]
printf 'Synthetic effective URL: %s\n' "$effective"
jq -es --arg value "$value" 'length == 1 and .[0] == {q:$value}' query.json
jq '.' query.json
printf 'Query HTTP=%s\n' "$code"
```

Expected parsed response: `{"q":"a b&c"}` (serialization whitespace may differ). If the value returned is only `a b`, review the encoder rather than changing DNS or routing. The curl request used one query value. The effective URL displays the actual client encoding; a form-style space may be represented with `+` rather than `%20`. The parsed-value assertion is the decisive check. `-f` rejects many HTTP errors, and the explicit 200 assertion additionally rejects unexpected successful or redirect statuses.

### Activity D — reserved characters, UTF-8 and repeated keys

```bash
# D
value='a+b#c=é%20'
code=$(labcurl /echo -f -G --data-urlencode "q=$value" \
    -o special.json -w '%{http_code}')
[[ $code == 200 ]]
jq -es --arg value "$value" 'length == 1 and .[0] == {q:$value}' special.json
code=$(labcurl /echo -f -G --data-urlencode 'q=first' \
    --data-urlencode 'q=second' -o repeated.json -w '%{http_code}')
[[ $code == 200 ]]
jq -es 'length == 1 and .[0] == {q:"first"}' repeated.json
code=$(labcurl /echo -f -G --data-urlencode 'q=' -o empty.json -w '%{http_code}')
[[ $code == 200 ]]
jq -es 'length == 1 and .[0] == {q:""}' empty.json
```

Expect the exact original string, including literal `%20`, then the fixture's first-value behavior and empty value behavior. Do not infer that another API accepts repetitions, ignores other keys or accepts empty input. Compare the encoding of a literal `%` with an already encoded value.

### Activity E — fixed JSON POST and exact contract

```bash
# E
code=$(labcurl /echo -f -H 'Content-Type: application/json' \
    -H 'Accept: application/json' --data-binary '{"count":2}' \
    -D post.headers -o post.json -w '%{http_code}')
[[ $code == 200 ]]
grep -Eiq '^Content-Type: application/json[[:space:]]*$' post.headers
jq -es 'length == 1 and .[0] == {count:2}' post.json
jq '.' post.json
```

Expected `{"count": 2}`. A different whitespace layout is acceptable because the object values agree. No method override is necessary. A server can return a representation that differs from the raw request bytes while preserving JSON semantics. Header names are case insensitive; this exact fixture uses a simple media type with no parameters. Production parsers must handle parameters and possible multiple response header blocks appropriately.

### Activity F — serialize a variable, send a file and compare parsed values

```bash
# F
value=$'lab "quoted" \\ path\nsecond line'
jq -n --arg name "$value" --argjson count 2 \
    '{name:$name,count:$count}' > request.json
[[ -f request.json && ! -L request.json ]]
(( $(wc -c < request.json) <= 4096 ))
jq -es --arg name "$value" 'length == 1 and .[0] == {name:$name,count:2}' request.json
code=$(labcurl /echo -f -H 'Content-Type: application/json' \
    -H 'Accept: application/json' --data-binary @request.json \
    -D filepost.headers -o filepost.json -w '%{http_code}')
[[ $code == 200 ]]
grep -Eiq '^Content-Type: application/json[[:space:]]*$' filepost.headers
jq -es --slurpfile request request.json \
    'length == 1 and ($request|length) == 1 and .[0] == $request[0]' filepost.json
```

The Bash ANSI-C quoting syntax `$'...'` creates an actual newline and a backslash in the synthetic value. jq serializes those into valid JSON escapes. `--slurpfile` loads the reference document as an array of parsed values; comparison checks semantic equality and single-document cardinality. The echo does not expose raw transmitted bytes, so this proves parsed-value preservation, not wire-level byte equality. Byte preservation of `--data-binary @file` is documented curl behavior. The supplied mock limits POST content to 4096 bytes; the client guard ensures the file fits. Never upload arbitrary files to an API.

### Activity G — malformed request and malformed response

```bash
# G: intentionally invalid synthetic JSON; do not use a real service.
if code=$(labcurl /echo --fail-with-body -H 'Content-Type: application/json' \
    --data-binary '{"count":}' -o bad-request.body -w '%{http_code}'); then
    printf 'Unexpected acceptance\n' >&2; exit 1
else
    rc=$?
    [[ $rc == 22 && $code == 400 ]]
    printf 'Malformed request HTTP=%s curl=%s\n' "$code" "$rc"
fi
code=$(labcurl /broken -f -o bad-response.json -w '%{http_code}')
[[ $code == 200 ]]
if jq -es 'length == 1' bad-response.json; then
    printf 'Unexpected parse success\n' >&2; exit 1
else
    printf 'Expected malformed JSON response; jq=%s\n' "$?"
fi
# A valid JSON document can still violate a local numeric-field contract.
printf '%s\n' '{"count":"two"}' > bad-type.json
if jq -es 'length == 1 and .[0] == {count:2}' bad-type.json; then
    printf 'Unexpected contract success\n' >&2; exit 1
else
    rc=$?
    [[ $rc == 1 ]]
    printf 'Expected valid JSON but false contract; jq=%s\n' "$rc"
fi
```

Expected HTTP 400 and curl 22 for the malformed request; HTTP 200 and a nonzero jq parse result for `/broken`. `--fail-with-body` (7.76.0 or later) retains the response body on many HTTP errors; never assume this body is JSON. The fixture's `send_error` response is HTML. Production APIs may return different status codes and error schemas. For a valid but semantically invalid request, consider `{"count":"two"}` on paper; the echo mock is not a schema validator and may accept it. The final local assertion verifies this difference without sending another POST: the valid JSON value fails the numeric-field contract with jq status 1.

### Activity H — create independent download oracle and stage

```bash
# H: new names in the private directory only.
printf 'id,value\n1,5\n' > expected.csv
[[ $(wc -c < expected.csv) == 13 ]]
expected_hash=$(sha256sum -- expected.csv)
expected_hash=${expected_hash%% *}
printf 'Expected SHA-256: %s\n' "$expected_hash"
code=$(labcurl /artifact -f -D artifact.headers -o artifact.part -w '%{http_code}')
[[ $code == 200 ]]
grep -Eiq '^Content-Type: application/octet-stream[[:space:]]*$' artifact.headers
[[ -f artifact.part && ! -L artifact.part ]]
[[ $(wc -c < artifact.part) == 13 ]]
actual_hash=$(sha256sum -- artifact.part)
actual_hash=${actual_hash%% *}
[[ $actual_hash == "$expected_hash" ]]
cmp -- expected.csv artifact.part
printf 'Verified 13 bytes and SHA-256: %s\n' "$actual_hash"
```

The trusted oracle is the fixture specification, reconstructed independently of the received file. The curl command uses `-o` for the body and `-D` for headers, so neither status text nor headers pollute the artifact. `cmp` success is silent; the following message is printed only after all gates pass. Inspect the two CSV lines (header `id,value`, row `1,5`) in the synthetic fixture. In a real CSV workflow use a suitable parser, not ad hoc splitting of quoted CSV. This fixture is not a general CSV parser test.

### Activity I — publish without replacing, verify collision handling

```bash
# I: same private directory, after H passed.
[[ ! -e artifact.csv && ! -L artifact.csv ]]
ln -T -- artifact.part artifact.csv
cmp -- expected.csv artifact.csv
printf 'Published verified artifact\n'
# Attempt a second publication using a DIFFERENT owned synthetic file.
printf 'unapproved replacement\n' > candidate.part
if ln -T -- candidate.part artifact.csv; then
    printf 'Unexpected replacement\n' >&2; exit 1
else
    printf 'Expected destination collision; existing artifact retained\n'
fi
cmp -- expected.csv artifact.csv
# Remove only the now-published staging name, not the final artifact.
rm -- artifact.part
[[ ! -e artifact.part && -f artifact.csv ]]
cmp -- expected.csv artifact.csv
```

The second `ln` must fail; independent `cmp` must still show the original contents. Do not use `ln -f`, overwrite options or `rm` on the final artifact. The staging file is the same inode until the staging name is removed; do not modify it. Keep `candidate.part` as a rejected synthetic example until cleanup. If the link operation fails for an unsupported filesystem, stop rather than substituting an overwrite command.

### Activity J — reject a successful but incorrect download

```bash
# J: known alternate mock endpoint, not an arbitrary URL.
code=$(labcurl /health -f -D wrong.headers -o wrong.part -w '%{http_code}')
[[ $code == 200 ]]
if [[ $(wc -c < wrong.part) == 13 ]] && cmp -s -- expected.csv wrong.part; then
    printf 'Unexpected artifact match\n' >&2; exit 1
else
    printf 'Rejected HTTP 200: artifact contract mismatch\n'
fi
# A same-size altered reference also fails byte comparison.
printf 'id,value\n1,6\n' > altered.part
[[ $(wc -c < altered.part) == 13 ]]
if cmp -s -- expected.csv altered.part; then
    printf 'Unexpected byte match\n' >&2; exit 1
else
    printf 'Expected same-size corruption detected\n'
fi
altered_hash=$(sha256sum -- altered.part)
[[ ${altered_hash%% *} != "$expected_hash" ]]
# Deliberately lower the known download limit to 12 bytes (last option wins).
if labcurl /artifact -f --max-filesize 12 -o limited.part; then
    printf 'Unexpected size-limit success\n' >&2; exit 1
else
    rc=$?
    [[ $rc == 63 ]]
    printf 'Expected size-limit failure; curl=%s\n' "$rc"
fi
cmp -- expected.csv artifact.csv
```

A successful status is not publication authorization. The wrong endpoint returns JSON; the byte checks reject it and the prior good artifact remains intact. The altered CSV has the same size but a different value. The second negative case demonstrates why a size check is insufficient. The third test sets a limit smaller than the known Content-Length: expect curl 63 and no publishable result, regardless of whether an output name exists. Do not attempt an actual interrupted external download or increase network load for this experiment.

## 11. Worked calculations and reasoning

### 11.1 Encoding expansion

The string `a b&c` contains five ASCII bytes. Space and ampersand each become three ASCII characters in their percent-encoded representation. The other three characters occupy three bytes, giving `3 + 2 × 3 = 9` encoded bytes for the value. Including `q=` yields eleven bytes in the query. The original value still decodes to five bytes. `é` uses two UTF-8 bytes (`C3 A9`); the encoded representation `%C3%A9` uses six ASCII bytes. Encoding the literal `%20` produces `%2520` (five bytes). This demonstrates why character counts, UTF-8 byte counts and URL text lengths must not be confused.

### 11.2 JSON and file sizes

The compact JSON string `{"count":2}` has eleven ASCII bytes. The mock serializes `{"count": 2}` with twelve bytes; the added space does not change the value. The CSV consists of nine bytes for `id,value\n` and four for `1,5\n`, totaling 13 bytes or 104 bits. If the newline is omitted, the size becomes 12 bytes. A same-size change from 5 to 6 changes one of 13 bytes (about 7.69%) yet is still a corrupted artifact according to the reference. A SHA-256 digest is 256 bits, represented conventionally as 64 hexadecimal digits. The digest is not the data itself, and comparing the downloaded file's hash with a hash calculated from the same downloaded file does not provide independent integrity evidence.

### 11.3 Resource and cost reasoning

If a hypothetical artifact is 10 MiB (10 × 1024² = 10,485,760 bytes), at an ideal sustained payload rate of 5 MiB/s the theoretical transfer time is two seconds, excluding overhead and delays. Staging one new copy beside the old valid 10 MiB artifact requires approximately 20 MiB of payload storage plus filesystem overhead; a hard link itself does not duplicate payload blocks on a normal supporting filesystem. Real quotas, filesystem compression and allocation vary. Do not download such an artifact in this lab. Three separate attempts capped at four seconds have a nominal twelve-second transfer-budget sum, not a complete wall-clock or billing guarantee; retry policies are deferred to Lesson 13. One repeated POST may repeat a billable or side-effecting operation. All lab calls are tiny, local and no-cost in provider charges.

## 12. Diagnostic workflows and industry application

```text
Request not producing intended outcome?
  |-- No HTTP code obtained: reuse route, listener, name and transport checks
  |-- Unexpected HTTP status: check method, target, query, media type and API contract
  |-- Expected code, bad JSON: inspect safe metadata and parse outcome
  |-- Valid JSON, wrong values: check serialization, type, repeated keys and schema
  |-- Download exists but fails checks: leave unpublished, preserve previous version
  `-- All checks pass: record provenance, version, evidence and publish safely
```

For ML engineering, downloading a model artifact is a dependency acquisition process. Compare immutable version metadata, expected file type, trusted digest and safe loading policy. Never load a random object file because it has the right suffix. For data engineering, a 200 CSV response may contain a login page or stale dataset; check schema, size, digest and freshness. For MLOps, keep previous model versions available and promote only verified artifacts to a versioned path. For GenAI application engineering, a request with a string where a numeric limit is required may be rejected or silently coerced by a provider; verify actual parsed request and response semantics. For SRE and backend work, separate request construction, transport, application rejection and data validation so incident evidence identifies the failing boundary. For solution engineering, communicate the precise contract and proof rather than reporting that an API 'works' solely because a command exited zero.

Trade-offs: capturing responses in files makes diagnostics reproducible but needs permissions, storage and retention controls. Streaming into jq uses less persistent storage but requires pipeline status handling and size limits. Encoding functions reduce injection and delimiter ambiguity but cannot validate business meaning or authorize destinations. A strong checksum provides high confidence in byte consistency only if its expected value is trustworthy. Preserving artifacts during a failed replacement consumes storage, but avoids deploying incomplete or corrupt versions. Use approved versioned release workflows for production rather than copying this disposable lab directly.

## 13. Independent exercises — complete without AI assistance first

For every exercise record a prediction, exact reviewed command or paper reasoning, observed result, interpretation, and limitations. Do not use real endpoints, credentials, cloud APIs or confidential files. Any additional local calls must use the same owned fixture, bounds and fresh output names. If a capability cannot be tested safely, mark it pending and explain why; do not invent output. No complete answer key is provided here.

1. Label scheme, host, port, path, query and fragment for an illustrative URL with a fragment. Explain what the server receives.
2. Predict encoding for a value containing space, `&`, `=`, `#` and `%`; verify the exact decoded value against the owned `/echo` endpoint using a new filename.
3. Explain why shell quoting alone cannot preserve query semantics. Construct a safe fixed-key value without `eval`.
4. Compare a repeated parameter and an empty parameter. Explain which behaviors are mock-specific and which require an API contract.
5. Compute percent-encoded length for a synthetic mixed ASCII and UTF-8 value; verify it independently using a local calculation.
6. Construct a JSON object with one string containing quotes, one numeric field, one boolean and one array. Validate exact types before sending the synthetic POST.
7. Demonstrate how a JSON string `"2"` differs from number `2` under an explicit jq Boolean assertion; do this with local data only.
8. Create a file-based synthetic JSON request in a fresh private workspace, predict its byte length, send it to `/echo`, verify parsed equality and explain why this is not raw-wire verification.
9. Explain how `Content-Type` and `Accept` differ. Predict a possible response to an unsupported representation; do not claim the mock implements that rejection.
10. Diagnose a supplied hypothetical 400 with an HTML error body versus a 200 malformed JSON body. Identify separate curl, HTTP and parser outcomes.
11. Given a synthetic 307 pointing to a different host, write an authorization-first decision plan. Do not follow it or contact that host.
12. Stage and validate the known CSV in a new directory. Derive its expected size and digest from the fixture specification, then compare exact bytes.
13. Design a same-size corruption example in a new local file. Explain why the size alone is insufficient and demonstrate a byte or digest mismatch.
14. Demonstrate a no-replace collision using only owned synthetic files, then verify the prior valid destination remains unchanged. Explain recovery after a failed download.
15. Write a concise diagnostic runbook for an AI artifact download returning HTTP 200 with an unexpected media type. Include provenance, resource limits, publication criteria, evidence and stopping conditions. Defend the runbook without AI assistance.

## 14. Evidence, cleanup and platform compatibility

Use an evidence table with fields: activity, predicted outcome, observed curl status, HTTP status, media type, parser result, expected and actual bytes/digest (where applicable), authorization check, decision, and limitation. Mark actual, expected, illustrative or pending; do not turn an expected output into a claimed measurement. For the artifact record version/source as `roadmap local mock /artifact`, and retain the independently created expected file, exact digest and comparison status. Record curl and jq versions. Use synthetic-only data; redact real identifiers if they inadvertently enter logs. Do not save verbose traces of genuine secrets or raw private API responses.

Stop the mock by returning to terminal A and interrupting your own process, or wait for its bounded lifetime. Do not terminate a process based on port alone. Verify the scoped `ss` inspection no longer shows the original owned listener; another process could reuse a port, so distinguish identity from absence of all sockets. Preserve the verified artifact and the evidence needed for review. Delete rejected files only after confirming the private path and exact names; do not run recursive deletion or wildcard deletion. If a test failed, retain the previous valid version and investigate before any retry. Use a new directory for each attempt to prevent unintended truncation. The private directory can be removed when all owned evidence files have been explicitly removed and no processes use it. Stop if there is an unexpected owner, a changed endpoint or any ambiguity.

On native Linux and ordinary VMs, GNU utilities and glibc-based tools usually work as shown if installed. On WSL, run Linux Bash/curl/jq rather than Windows aliases and prefer the Linux filesystem for permission and hard-link exercises; host port forwarding can alter isolation assumptions. In containers, loopback is namespace-local; do not use host networking or publish a port just to run this lab. Minimal images may omit jq, ss or coreutils. On non-GNU platforms `ln -T`, `timeout` and option support may differ; stop and verify the local equivalent rather than guessing. Filesystem support for hard links must be checked. Curl flags such as `--fail-with-body`, `--json` and `--url-query` require compatible versions; use `curl --version` and `curl --help all` to confirm. This lesson does not require changing a firewall, network manager, resolver, proxy or trust store.

## 15. Mastery gate and downstream handoff

Before proceeding, demonstrate without copying an AI-generated answer: (a) explain URL components and the three escaping boundaries; (b) predict and verify a reserved-character query round trip; (c) create valid typed JSON with jq and validate a file-based echo; (d) independently identify HTTP failure, parse failure and semantic failure; (e) stage the artifact, verify its expected 13 bytes, trusted local digest and exact content, then publish without replacing an existing valid artifact; (f) demonstrate rejection of a wrong or corrupted file; (g) explain why an unchecked redirect or retry can cross authorization and cost boundaries; (h) clean up the owned service and protect evidence. A critical safety failure, unverified artifact publication, credential exposure or inability to explain the result blocks practical mastery. If a required tool or lab is unavailable, document the gap and obtain suitable authorized practice before claiming mastery.

Submit a short evidence summary with the specific outcomes you actually observed. Do not equate reading the lesson with completion. The next lesson, `13-curl-timeouts-retries-timing-and-safe-credential-handling.md`, develops bounded request execution, timing interpretation, retry safety and credential protection. Lesson 14 builds on the staging and integrity workflow for Wget and controlled resumption. Lesson 34 later reuses JSON validation for API health checks.
