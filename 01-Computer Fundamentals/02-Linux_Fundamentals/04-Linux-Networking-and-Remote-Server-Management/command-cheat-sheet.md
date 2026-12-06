# Linux Networking and Remote Server Management — Command Cheat Sheet

**Discipline:** 01-Computer Fundamentals · **Stage:** Stage 1, `02-Linux_Fundamentals/` · **Module:** 04 · **Reference version:** 1.0 (learning reference)

## 1. How to use this reference

Use this alongside the [module guide](README.md), [laboratory guide](Labs/README.md) and [project guide](Projects/README.md). Recall the purpose and expected evidence of each command before looking up its flags. This is a compact operational reference, not an installation guide, a production configuration baseline or a replacement for the complete lessons. The upstream Stage 1 overview owns the general command-reference register; reuse it for shell, permissions and package-management fundamentals.

Each row gives a representative command, what to read and how to avoid a misleading conclusion. Command options refer to the named Linux implementation, not every Unix implementation. Record your installed version, environment, permissions and observed result in the register at the end. Reading a documented command is not executing it. A missing utility or permission is a blocker, not an instruction to escalate. Links follow the original curriculum tree; some target files may be absent in a partial checkout.

### Safety legend

| Code | Operation | Admission and limits |
|---|---|---|
| O | Observational, local | Read only; protect infrastructure details and inspect only relevant output. Some tools require approved visibility privileges. |
| A | Active request or probe | Only an explicitly authorized loopback fixture or isolated private lab endpoint; sequential, at most ten requests per scenario. |
| W | Private workspace write or owned process | Ordinary account; new owned paths, explicit size and lifetime limits; verify and remove only owned resources. |
| R | Remote operation | Tier B verified SSH identity, approved account, endpoint, path and command; may also be A or W. |
| P | Privileged inspection or configuration | Admitted disposable VM only; approved privilege; for changes require console, snapshot, specific backup, one reviewed change, independent verification and rollback. |
| C | Concept/syntax only | Read and reason; not a paste-and-run instruction. |

Tier A: ordinary-user local Linux environment, loopback-only services. Tier B: isolated client/server VMs (illustrative addresses `192.168.56.10/24`, `192.168.56.20/24`; approved negative-test peer `.30` if needed). Tier C: authorized disposable server VM with independent recovery console. No public hosts, shared systems, real LAN bridges, external scans, production credentials, paid API calls or global trust changes. Private IP addresses alone do not establish authorization. Do not run privileged configuration or capture commands on the host, WSL or shared containers.

### Workspace and notation

Use a dedicated Bash shell as an ordinary user. Create a separate workspace on each participating machine. The following is a local setup block, not network provisioning.

```bash
if [ "$(id -u)" -eq 0 ]; then
    printf 'Use an admitted ordinary account.\n' >&2
    exit 1
fi
umask 077
LAB_DIR=$(mktemp -d "$HOME/linux-net-lab.XXXXXXXX") &&
    cd "$LAB_DIR" && export LAB_DIR || exit 1
stat -c 'owner=%u mode=%a type=%F' "$LAB_DIR"
```

Expected: caller-owned directory, mode 700. Do not reuse paths with valid output. In the examples, `PORT` is the actual owned mock TCP port; `UDP_PORT` is the separate echo port; `BASE` is the independently verified `http://127.0.0.1:PORT` URL with the numerical port substituted; `TLS_PORT` is the approved local TLS port. `LAB_DNS`, `LAB_NAME`, `LAB_SERVER`, `LAB_CLIENT`, `LAB_IF`, `LAB_ZONE`, `SSH_PORT`, `SERVERPORT` and `LOCALPORT` come from actual admitted inventory, not guessed defaults. `SSH_CONFIG` refers to the private verified `lab-ssh.conf` from Lab 04; `FORWARD_CONFIG` is the separate approved profile from Lab 06. `RSH` is the reviewed fixed rsync SSH wrapper path from Lab 05 (no whitespace or shell metacharacters). `LAB_USER` is the approved ordinary account. All examples requiring these variables are templates until those values are established. Literal uppercase placeholders in syntax descriptions are not commands. No untrusted input is interpolated into remote shell strings.

Record utility versions with the applicable `--version`, `-V`, `-v` or manual (not interchangeable). For example:

```bash
for tool in ip ss hostname getent resolvectl dig host nslookup ping traceroute tracepath mtr nmcli \
    nc lsof curl wget jq openssl ssh ssh-keygen ssh-copy-id ssh-agent ssh-add \
    scp sftp rsync tmux ufw firewall-cmd nft tcpdump iperf3 tc systemctl journalctl timeout stat cmp sha256sum; do
    if command -v "$tool" >/dev/null 2>&1; then
        printf '%s available\n' "$tool"
    else
        printf '%s unavailable\n' "$tool"
    fi
done
```

Check `man TOOL`, installed help and actual implementation. `command -v` proves lookup only; it does not establish functional capability. Commands in separate rows are independent examples, not a script to run in sequence. A zero exit status generally means the utility completed its defined operation, not that the wider system is healthy. Capture status immediately (`rc=$?`) or use an `if` condition; avoid masking failure with later commands, pipelines, `tee` or stale files. GNU `timeout -k 2s 10s COMMAND` provides an outer deadline plus kill grace; typical timeout status 124, possible 137 if killed. It does not establish that remote descendants have terminated.

## 2. SC01 — Interfaces, routing, DNS and configuration

| Command / syntax (O unless marked) | Purpose / useful flags | Interpret, verify and avoid |
|---|---|---|
| `ip -br link` | Brief link state, interface name and link-layer address | UP is administrative/operational context, not application availability. Inspect LOWER_UP and actual link details. |
| `ip -br addr` | Compact address inventory | Assigned address/prefix does not prove uniqueness or peer reachability. Compare namespace and interface. |
| `ip -4 addr show`; `ip -6 addr show` | Family-specific addresses | Distinguish scope, IPv4/IPv6, link-local and tentative addresses. |
| `ip link show dev lo`; `ip addr show dev lo` | Loopback details | Each network namespace has its own loopback. |
| `hostname` | Current configured hostname | A hostname is not proof of a resolvable FQDN. `hostname -I` (implementation-specific) lists addresses, not the preferred route source. |
| `ip route show`; `ip -6 route show` | Routing tables | Inspect destination prefix, via, dev, metric; a default route is not the only route. |
| `ip route show default`; `ip rule show` | Default routes, policy rules | Multiple tables, policy and source selection can alter the chosen path. |
| `ip route get 127.0.0.1`; `ip -6 route get ::1` | Kernel route lookup | Read selected dev/src/via if present; not a packet probe. Missing IPv6 may be a legitimate environment limitation. |
| `ip route get "$LAB_SERVER"` | Lookup for approved private destination | Check numerical IP and actual scope before use; no proof of TCP success. |
| `ip neigh show`; `ip neigh show dev "$LAB_IF"` | IPv4 ARP / IPv6 neighbor cache | STALE is not necessarily failure, FAILED indicates unresolved neighbor state at observation. Routed remote destination may not be direct neighbor. |
| `getent hosts localhost`; `getent ahostsv4 localhost` | System NSS resolution (A if it consults network sources) | May use files, DNS or other NSS modules. Exit 2 commonly means requested key not found. A result is not proof of a DNS query. |
| `grep '^hosts:' /etc/nsswitch.conf` | NSS host lookup policy | Distribution and NSS modules matter; no modification. |
| `readlink -f /etc/resolv.conf` | Identify resolver-file target | May be managed symlink or stub; not necessarily actual upstream server. |
| `cat /etc/hosts`; `cat /etc/resolv.conf` | Inspect relevant local resolution entries privately | Never publish full files or overwrite managed configuration; use only admitted lab machines. |
| `resolvectl status` | systemd-resolved status if present | Per-link DNS, search domains and routing may differ; absent on non-resolved systems. |
| `dig -r @"$LAB_DNS" "$LAB_NAME" A +time=2 +tries=1` (A) | Query approved DNS directly | `-r` ignores .digrc; inspect question, SERVER, RCODE, TTL, answer; NXDOMAIN can have exit 0. Use AAAA for IPv6. Empty answer is not necessarily NXDOMAIN. |
| `timeout -k 1s 5s host "$LAB_NAME" "$LAB_DNS"` (A) | Direct DNS query with BIND host | Confirm query type and server; multiple lookups possible. Count actual queries within budget. |
| `timeout -k 1s 5s nslookup "$LAB_NAME" "$LAB_DNS"` (A) | DNS query against admitted server | Output and status vary; inspect DNS result rather than assume shell status tells all. |
| `timeout -k 1s 6s ping -c 3 -W 1 127.0.0.1` (A) | Three ICMP echo probes (iputils) | Record transmitted/received and RTT. Exit 0 success per ping criteria, 1 no/insufficient reply, 2 other error. Socket permission failure is not loss. |
| `timeout -k 1s 6s ping -6 -c 3 -W 1 ::1` (A) | IPv6 echo on admitted IPv6 loopback | No interface/routing changes to enable IPv6 for this test. |
| `timeout -k 1s 8s traceroute -n -m 3 -q 1 -w 1 127.0.0.1` (A) | Numeric path, three hops, one probe per hop | Default Linux traceroute generally uses UDP; `*` means no response to probe, not automatically outage. Flags/methods vary. |
| `timeout -k 1s 8s tracepath -n -m 4 127.0.0.1` (A) | Path/MTU clues | `-m` limits hops, not total probes. Use only with approved implementation and confirmed request budget; otherwise C. |
| `timeout -k 1s 8s mtr -n -r -c 3 -m 3 127.0.0.1` (A) | Three report cycles, max three hops | Loopback path only; verify mode and probe count before use. Intermediate loss may be ICMP rate limiting. |
| `nmcli general status`; `nmcli device status` | NetworkManager health and devices | Only on systems using NetworkManager. Do not infer from tool existence alone. |
| `nmcli connection show --active`; `nmcli connection show` | Active vs saved profiles | Saved profile may not match active settings; never use secret-display options. |
| `nmcli -f ipv4.method,ipv4.addresses,ipv4.gateway,ipv4.dns connection show "$LAB_PROFILE"` | Inspect approved named profile's selected fields | Actual profile identifier must be inventoried. No profile activation or modification here. |

Most `ip` show/get operations are ordinary-user read-only; output can differ by namespace and permissions. BIND, traceroute, tracepath, mtr, NetworkManager and iputils are distinct packages. `ping`/traceroute methods can require socket capabilities. Use local lookup evidence if missing; never alter resolver, routing or wireless settings merely to complete a recall exercise. Managed configuration associations: `/etc/hosts`, `/etc/nsswitch.conf`, `/etc/resolv.conf`, `/etc/NetworkManager/system-connections/`, `/etc/systemd/network/`, `/etc/netplan/` where applicable. Profiles may contain secrets; read selected fields, not full files. Persistent vs runtime configuration is not interchangeable.

Quick calculations: IPv4 `/24` contains 256 addresses (usually 254 usable host addresses on a conventional subnet); `/32` identifies one address; IPv6 `/128` identifies one address. Packet loss = `(sent - received)/sent × 100%` for a defined count and valid observations; RTT is round trip, not one-way delay. No calculation if sent is zero or probe permission failed.

**Lessons:** [01 interfaces and subnets](SC01-Network-Interfaces-Routing-DNS-and-Configuration/01-network-interfaces-ip-addresses-subnets-and-loopback.md) · [02 ip](SC01-Network-Interfaces-Routing-DNS-and-Configuration/02-ip-addr-link-route-and-neighbor.md) · [03 NSS](SC01-Network-Interfaces-Routing-DNS-and-Configuration/03-hostname-hosts-resolv-conf-and-nss-resolution.md) · [04 ping](SC01-Network-Interfaces-Routing-DNS-and-Configuration/04-ping-and-icmp-connectivity-limitations.md) · [05 routing](SC01-Network-Interfaces-Routing-DNS-and-Configuration/05-ip-route-get-default-gateway-and-routing-diagnosis.md) · [06 path tools](SC01-Network-Interfaces-Routing-DNS-and-Configuration/06-traceroute-tracepath-and-mtr.md) · [07 DNS](SC01-Network-Interfaces-Routing-DNS-and-Configuration/07-getent-hosts-dig-host-and-nslookup.md) · [29 nmcli](SC01-Network-Interfaces-Routing-DNS-and-Configuration/29-networkmanager-nmcli-and-network-configuration-awareness.md). Practice: [Lab 01](Labs/01-interface-route-and-dns-diagnosis.md).

## 3. SC02 — Sockets, ports and connectivity

| Command / classification | Purpose and flags | Evidence and pitfalls |
|---|---|---|
| `ss -ltn` (O) | Listening TCP sockets, numeric | Local address and port; wildcard vs loopback vs selected NIC. A listener is not a successful application result. |
| `ss -lun` (O) | UDP sockets selected by listen filter | UDP has no TCP LISTEN handshake; UNCONN is common for bound UDP endpoints. |
| `ss -tn state established` (O) | Established TCP connections | Read local/peer endpoints; established is transport state only. |
| `ss -ltnp "sport = :$PORT"` (O) | Inspect owned TCP listener and process | Process/PID may be hidden; verify exact port and namespace. |
| `ss -lunp "sport = :$UDP_PORT"` (O) | Inspect owned UDP socket | Compare source protocol, address and PID. |
| `lsof -nP -iTCP:"$PORT" -sTCP:LISTEN` (O) | Network open-file ownership | Numeric output, TCP LISTEN filter; exit 1 may mean no match or error. |
| `lsof -nP -a -p "$MOCK_PID" -i` (O) | Intersect owned PID and network files | `-a` ANDs selection; verify PID ownership and reuse risk. |
| `ps -p "$MOCK_PID" -o pid,comm` (O) | Corroborate PID and program | Not proof of unique ownership or correct application response. |
| `timeout -k 1s 4s nc -z -w 2 127.0.0.1 "$PORT"` (A) | One TCP connection attempt, no data | Exit 0 generally successful connect; nonzero needs diagnostic text. Use only known port, no ranges or scans. |
| `printf 'lab-udp'` piped to `nc -u -w 2 127.0.0.1 "$UDP_PORT"` under a four-second outer timeout (A) | Send known UDP payload to approved echo fixture | Netcat implementations differ in EOF behavior. Verify exact echo and source with Lab 02 client; timeout may follow a received echo. Never infer UDP delivery from zero-I/O status. |

Netcat OpenBSD/traditional/Ncat/BusyBox flags differ; check `nc -h` before use. For a port-conflict test use only an owned disposable holder from Lab 06. A failed bind may indicate address collision or insufficient permission; inspect the actual socket and errno. Never terminate an unrelated listener. `0.0.0.0` is IPv4 wildcard binding, `::` is IPv6 wildcard (dual-stack behavior depends on configuration), `127.0.0.1` and `::1` are local to the namespace. No wildcard fixture listener or packet-sending tests on real shared networks.

**Lessons:** [08 ss](SC02-Sockets-Ports-and-Connectivity-Testing/08-ss-listening-sockets-connections-and-port-inspection.md) · [09 lsof](SC02-Sockets-Ports-and-Connectivity-Testing/09-lsof-network-sockets-and-process-ownership.md) · [10 nc](SC02-Sockets-Ports-and-Connectivity-Testing/10-netcat-nc-tcp-udp-and-local-port-testing.md). Practice: [Lab 02](Labs/02-localhost-port-and-http-endpoint-testing.md).

## 4. SC03 — HTTP, HTTPS, downloads, TLS and proxies

Use the original loopback mock in lesson 34 or Lab 03. It supports synthetic `/health`, `/unready`, `/broken`, `/unauthorized`, `/limited`, `/error`, `/missing`, `/echo`, `/artifact` as documented. Do not assume redirects, authentication, rate enforcement, HTTP Range or production behavior. All examples use fresh files in a private directory. For each active request, verify the actual fixture and port before starting. `-q` must be first curl argument to skip default curlrc. `--noproxy '*'` and Wget `--no-proxy` are exclusively for the approved direct loopback fixture, never a policy bypass. Do not follow redirects without new scope review. For old curl without reliable size-limit handling, use the known tiny fixture only, not arbitrary responses; confirm installed documentation (8.4.0 and later enforce max-filesize for downloads whose size was initially unknown).

### 4.1 Requests and downloads

For brevity the following ordinary-user Bash array holds options common to the explicitly approved HTTP fixture. Its elements are individually quoted and no external commands are executed by the assignment. Do not reuse it for real APIs.

```bash
HTTP=(curl -q --noproxy '*' --proto '=http' -sS
      --connect-timeout 2 --max-time 4 --max-filesize 4096)
```

| Command / classification | Purpose and options | Verify and avoid |
|---|---|---|
| `"${HTTP[@]}" "$BASE/health"` (A) | GET, display tiny synthetic response | Transfer exit alone insufficient. Validate HTTP and JSON as in section 9. |
| `"${HTTP[@]}" -D - -o /dev/null "$BASE/health"` (A) | GET, headers only retained | Does send GET; not HEAD. Never print real credentials or cookies. |
| `"${HTTP[@]}" -I "$BASE/health"` (A) | HEAD | Expect headers, not downloaded content; server must support HEAD. |
| `"${HTTP[@]}" -f "$BASE/missing"` (A) | HTTP-error fail policy | Typically exit 22 for HTTP 404, suppress body; does not reject 3xx by itself. |
| `"${HTTP[@]}" --fail-with-body "$BASE/missing"` (A) | Fail while retaining error body | curl 7.76.0+; keep error body private. |
| `"${HTTP[@]}" -G --data-urlencode 'q=a b&c' "$BASE/echo"` (A) | Query encoding | Compare decoded value, not naive string concatenation. |
| `"${HTTP[@]}" -H 'Content-Type: application/json' --data-binary '{"count":2}' "$BASE/echo"` (A) | Synthetic POST | Confirm response semantics; no automatic POST retries. |
| `jq -n --arg name 'lab & learning' '{name:$name}'` (O) | Construct JSON safely | jq handles string encoding. No real secrets as arguments. |
| `"${HTTP[@]}" -f -o artifact.part "$BASE/artifact"` (A/W) | Download to new staging path | Check command exit, exact expected bytes and trusted digest; never overwrite a good artifact. |
| `timeout -k 1s 8s wget --no-config --no-proxy --max-redirect=0 --timeout=3 --tries=1 -O wget-artifact.part "$BASE/artifact"` (A/W) | GNU Wget bounded download | Confirm support for `--no-config` and `--max-redirect=0`; timeout is per network operation; external deadline limits whole command. `-O` truncates existing file. Fixture is 13 bytes; no arbitrary large download. |
| `cmp artifact.part wget-artifact.part` (O) | Exact byte comparison | 0 equal, 1 different, >1 error. Both downloads still need independent source verification. |
| `sha256sum artifact.part`; `sha256sum -c artifact.sha256` (O) | Digest / trusted manifest verification | Use verified expected basename in manifest; validate manifest before reading its paths. Digest equality does not alone establish provenance. |
| `wget -c URL` (C, A/W only in admitted Range-capable lab) | Continue an immutable HTTP artifact | URL is notation; original mock has no Range contract. Verify supported range and stable source, bound size/time, verify full digest. No recursive mirroring. |

GNU Wget normally returns 0 success, 4 network failure, 5 SSL verification failure, 8 server error (other categories exist). curl and Wget options and environment handling differ. Do not interpret identical exit numbers across utilities as identical causes.

### 4.2 Timing, failure handling and retries

```bash
"${HTTP[@]}" -o /dev/null -w 'http=%{http_code} dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} first=%{time_starttransfer} total=%{time_total}\n' "$BASE/health"
rc=$?
printf 'curl_exit=%s\n' "$rc"
```

Timing fields are cumulative seconds from request start; subtract relevant successive events only when present for the applicable protocol. Zero TLS time for plain HTTP is not a TLS latency measurement. Connection reuse and proxies alter interpretation. A single loopback sample is not a benchmark or inference latency.

For one documented transient mock GET case only, use separately recorded attempts or this bounded reference:

```bash
timeout -k 1s 12s "${HTTP[@]}" --retry 1 --retry-max-time 5 \
    -f -o retry-body.part "$BASE/error"
rc=$?
printf 'retry_command_exit=%s\n' "$rc"
```

Use a new `retry-body.part`. The HTTP 500 fixture continues to fail; maximum one additional attempt, not guaranteed recovery. Retry window controls whether a new retry may begin; it is not a total deadline, hence the external timeout. Review actual attempts; stop on unexpected behavior. No blind authentication retry, no POST retry, no paid call. A partial result must never replace known-good data.

### 4.3 TLS and certificate inspection

Use Lab 03's temporary certificate and server; cert/key paths refer to the owned private TLS workspace. Key generation is a W operation, and requires fresh paths, umask 077 and no real credentials. Inspect certificate rather than dumping private key.

```bash
openssl x509 -in cert.pem -noout -subject -issuer -dates -ext subjectAltName
openssl x509 -in cert.pem -noout -fingerprint -sha256
openssl verify -CAfile cert.pem -verify_hostname lab.test cert.pem
```

```bash
timeout -k 1s 8s openssl s_client \
    -connect "127.0.0.1:$TLS_PORT" -servername lab.test \
    -verify_hostname lab.test -verify_return_error -CAfile cert.pem </dev/null
```

```bash
curl -q --noproxy '*' --proto '=https' -sS --connect-timeout 2 \
    --max-time 4 --max-filesize 4096 --cacert cert.pem \
    --resolve "lab.test:$TLS_PORT:127.0.0.1" \
    -w '\nhttp=%{http_code}\n' "https://lab.test:$TLS_PORT/health"
```

First block O; handshake and HTTPS A. `-servername` selects SNI, `-verify_hostname` checks expected identity, `-verify_return_error` prevents silent continuation after verification failure. `--resolve` fixes approved address mapping while retaining URL hostname. `--cacert` supplies explicit trust for this request. Neither SNI nor a displayed certificate proves identity alone. Negative tests from Lab 03: wrong hostname with same address and certificate, or lack of explicit trust for the self-signed certificate. Both should fail under that fixture's trust assumptions. Never disable verification or import the temporary certificate into the global store. Raw TLS output may contain session details: inspect privately, retain only selected metadata. Version-check OpenSSL `-ext`, verification options and supported TLS backend. Configuration associations: curlrc, wgetrc, system CA bundle, per-request trust; no global edits.

### 4.4 Proxy and credential inspection

```bash
for name in http_proxy https_proxy HTTPS_PROXY ALL_PROXY all_proxy no_proxy NO_PROXY; do
    if [[ -v $name ]]; then
        printf '%s set\n' "$name"
    else
        printf '%s unset\n' "$name"
    fi
done
```

O: report presence only, not values. curl accepts lowercase `http_proxy` for HTTP proxy selection, other names may have uppercase variants. Matching, precedence, CIDR support and application-specific configuration vary. `NO_PROXY` exclusions do not authorize bypassing corporate policy. `curl -v`/`--trace` can expose authorization, cookies, request bodies and environment information; use only bounded credential-free fixtures, sanitize before retention. Never put actual API keys in command arguments, URL parameters, shell history or shared logs. Do not source unfamiliar config files.

**Lessons:** [11 HTTP](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/11-curl-http-methods-headers-and-response-codes.md) · [12 encoded requests](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/12-curl-query-parameters-json-body-and-file-downloads.md) · [13 timeouts](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/13-curl-timeouts-retries-timing-and-safe-credential-handling.md) · [14 Wget](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/14-wget-downloads-resume-and-integrity-verification.md) · [15 TLS](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/15-http-https-tls-certificates-and-openssl-s-client.md) · [16 proxy](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/16-proxy-environment-variables-and-no-proxy.md). Practice: [Lab 03](Labs/03-http-status-headers-timing-and-tls-inspection.md).

## 5. SC04 — SSH authentication, configuration and remote execution

Tier B required for every live connection. Establish independent host fingerprint verification using the recovery console before the first connection; strict checking for subsequent connections. Use the baseline or another still-authorized key, not a revoked Lab 04 key. Confirm exact client identity, remote account, address and port. The ordinary client account owns its private config, known-hosts and private keys. `ssh -p` specifies port, lowercase; SCP/SFTP `-P` uppercase. Don't use real hostnames or secrets in shared records.

| Command / classification | Purpose and flags | Verification / caveat |
|---|---|---|
| `ssh -V` (O) | Installed OpenSSH version | Typically prints on stderr. Client/server versions differ. |
| `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` (O, server console) | Fingerprint actual offered host public key | Verify algorithm and fingerprint independently. Path example; actual offered host key may differ. |
| `ssh-keygen -F "$LAB_SERVER" -f "$LAB_DIR/known_hosts"` (O) | Find pinned host entry | Nondefault port normally uses `[host]:port`; HostKeyAlias can change lookup. Presence alone doesn't establish trust. |
| `ssh-keygen -t ed25519 -f "$LAB_DIR/lab_ed25519" -C lab-only` (W) | Create passphrase-protected test key | Use new absent basename and `.pub`; enter passphrase privately. Ed25519 availability depends on policy/build. Never overwrite existing key. |
| `ssh-keygen -lf "$LAB_DIR/lab_ed25519.pub"` (O) | User public-key fingerprint | This is not the server host fingerprint. |
| `stat -c '%a %U %n' "$LAB_DIR/lab_ed25519"` (O) | Private-key permission/ownership inspection | Expected mode 600 and intended owner; file mode alone not encryption. |
| `ssh-agent -s` (W, syntax awareness) | Create agent, emit environment assignments | Use the dedicated agent startup/cleanup procedure in Lab 04, not arbitrary eval of untrusted output. |
| `ssh-add -t 900 "$LAB_DIR/lab_ed25519"` (W) | Add unlocked key for 15 minutes | Only dedicated agent socket; do not expose agent forwarding. |
| `ssh-add -l` (O); `ssh-add -T "$LAB_DIR/lab_ed25519.pub"` (O, agent signing test) | List fingerprints / check signing availability | Exit 1 can mean no identities/test failed, 2 cannot contact agent. Signing ability is not server authorization. Check version. |
| `ssh-add -d "$LAB_DIR/lab_ed25519.pub"` (W) | Remove selected key from dedicated agent | Does not revoke the server authorization. Confirm alternate access before revoking server key. |
| `ssh -F "$SSH_CONFIG" -G lab-server` (O) | Evaluate effective client configuration | Inspect approved fields privately: hostname, port, user, identities, trust, forwarding, multiplexing. No login is performed; trusted profile only (Match exec may run local commands). |
| `ssh-copy-id -i "$LAB_DIR/lab_ed25519.pub" -F "$SSH_CONFIG" lab-server` (R/W) | Install selected public key via existing access | Check distribution wrapper supports flags; only approved bootstrap identity/profile, backup and review exactly one added key; Lab 04 precise manual alternative. Not a way to bypass missing credentials. |
| `timeout -k 2s 15s ssh -F "$SSH_CONFIG" -T -o BatchMode=yes -o ConnectTimeout=3 -o ConnectionAttempts=1 lab-server 'id -un'` (R/A) | Verify fresh remote identity | Approved fixed command; compare expected account and actual host trust. BatchMode prevents interaction, not credential verification. |
| `timeout -k 2s 15s ssh -F "$SSH_CONFIG" -T -o BatchMode=yes lab-server 'printf "%s\n" lab-marker; exit 7'` (R/A) | Fixed remote command / exit status | Capture 7 and expected marker; SSH transport failure often 255; remote command may itself return 255. |
| `timeout -k 2s 15s ssh -F "$SSH_CONFIG" -T -v -o BatchMode=yes lab-server 'true'` (R/A) | Diagnose handshake and auth | Private bounded logs only; verify host match, offered key vs accepted key, final status. One reviewed negative-key test only, no guessing. |
| `ssh -F "$SSH_CONFIG" -t lab-server` (R/A) | Interactive authorized remote shell | Human-controlled session; explicit exit, no unattended indefinite commands. Scope and time from lab. |
| `ssh -J APPROVED_JUMP TARGET` (C) | Jump host syntax awareness | Both endpoints must be explicitly authorized and independently verified; no external live jump exercises or agent forwarding. |

SSH uses a remote shell for command strings; single-quote fixed remote commands to avoid local expansion. Never concatenate untrusted values or assume SSH transports argument boundaries unchanged. Use approved fixed commands rather than `eval`. Prefer no PTY (`-T`) for machine-readable output; `-t` for genuine interactive operations. Use one attempt and explicit deadlines for noninteractive tests; connection timeout alone doesn't bound remote execution. `ServerAliveInterval`/`ServerAliveCountMax` concern responsiveness, not job completion. Disable connection multiplexing for fresh authentication tests; otherwise a reused connection can make the wrong key appear to work.

Config associations: private `lab-ssh.conf`, `known_hosts`, public/private user key files; user `~/.ssh/config`, system `/etc/ssh/ssh_config`, server `/etc/ssh/sshd_config` and includes, `AuthorizedKeysFile` (often `~/.ssh/authorized_keys`). `~/.ssh` normally 700, private key/authorized_keys normally 600, ownership and server policy matter. Use Lab 04's independent recovery process for exact authorization changes. Never transfer private user keys or delete all authorized keys. Host rotation and user-key rotation are different. Unexpected host mismatch: stop and independently investigate; no blind pin replacement. `ssh-keyscan` only retrieves offered keys, not verified trust; `ssh-keygen -R HOST` removes matching entries, not a safe automatic fix. Don't disable host-key checking or discard known-hosts. Never enable weaker algorithms just to make login succeed.

**Lessons:** [17 host trust](SC04-SSH-Authentication-Configuration-and-Remote-Execution/17-ssh-client-server-host-keys-and-known-hosts.md) · [18 keys and agent](SC04-SSH-Authentication-Configuration-and-Remote-Execution/18-ssh-keygen-key-pairs-passphrases-and-ssh-agent.md) · [19 config](SC04-SSH-Authentication-Configuration-and-Remote-Execution/19-ssh-config-host-aliases-identities-and-jump-hosts.md) · [20 deployment](SC04-SSH-Authentication-Configuration-and-Remote-Execution/20-ssh-copy-id-authorized-keys-and-access-verification.md) · [21 quoting](SC04-SSH-Authentication-Configuration-and-Remote-Execution/21-remote-command-execution-and-quoting.md) · [27 debug](SC04-SSH-Authentication-Configuration-and-Remote-Execution/27-ssh-connectivity-authentication-and-verbose-debugging.md). Practice: [Lab 04](Labs/04-ssh-key-and-host-verification-in-local-vms.md).

## 6. SC05 — Secure transfers, forwarding and remote sessions

### 6.1 Transfer reference

Use verified SSH baseline profile and immutable synthetic source. Receiver staging directory must already be exclusively owned and empty for initial transfer. Paths shown are illustrative approved relative paths, not existing user data. Confirm no symlinks or destination overwrite, inspect exact filenames, capacity and metadata; 4 MiB maximum test artifact, no compression unless comparing reviewed behavior. For `rsync`, both endpoints need compatible installed utilities and the `RSH` wrapper from Lab 05. Never run an unreviewed wrapper or use user-supplied shell strings. Scope each operation to a private stage.

| Command / classification | Purpose and options | Verification / caveat |
|---|---|---|
| `timeout -k 2s 30s scp -F "$SSH_CONFIG" ./artifact.csv lab-server:stage-in/artifact.csv` (R/A/W) | Upload selected file | Modern OpenSSH 9.0+ SCP defaults to SFTP; older versions differ. `-O` legacy mode awareness only; no globbing. |
| `timeout -k 2s 30s scp -F "$SSH_CONFIG" lab-server:stage-in/artifact.csv ./restored.csv` (R/A/W) | Download to new path | Verify exit and digest independently; no recursive copy or overwrite. `-p` preserves times/modes where supported. |
| `sftp -F "$SSH_CONFIG" lab-server` (R/A/W) | Interactive SFTP file operations | Human-controlled admitted session; `lpwd` local, `pwd` remote, `ls` remote. `put artifact.csv stage-in/artifact-sftp.csv`, `get stage-in/artifact-sftp.csv restored-sftp.csv`, `bye`. No unrelated paths. |
| `timeout -k 2s 30s sftp -F "$SSH_CONFIG" -b transfer.batch lab-server` (R/A/W) | Reviewed fixed batch file | Batch mode needs noninteractive approved auth; check every command result and destination. No ignore-error prefixes. `reget`/`reput` only for known matching partials and supported versions. |
| `timeout -k 2s 30s rsync -avn --itemize-changes -e "$RSH" payload/ lab-server:stage-in/` (R/A, dry run) | Plan synchronization, `-a` archive, `-n` dry run | Trailing slash means contents of source directory. Preview not actual transfer. Inspect all file types and paths. |
| `timeout -k 2s 30s rsync -av --itemize-changes --partial-dir=.rsync-partial --bwlimit=512 -e "$RSH" payload/ lab-server:stage-in/` (R/A/W) | Approved bounded transfer | `--bwlimit=512` uses KiB/s convention; target average rate, not hard wire cap. No `--delete`, `--inplace`, indiscriminate append or forced legacy mode. |
| Same reviewed rsync command with `--checksum` (R/A/W) | Compare content for update selection | More read/CPU cost; still compare independent trusted SHA-256 manifest. Dry run first. |
| `timeout -k 2s 30s ssh -F "$SSH_CONFIG" lab-server 'sha256sum stage-in/artifact.csv'` (R/A) | Receiver-side digest | Compare to trusted source digest; don't trust a destination-generated manifest alone. |
| `cmp artifact.csv restored.csv`; `sha256sum -c artifact.sha256` (O) | Verify round trip and trusted manifest | Manifest must reference exact intended safe basename; reject extra/missing files and invalid types. |
| `stat -c '%s %a %u %y %n' artifact.csv` (O) | Size, mode, ownership and mtime | Permissions/ownership may differ legitimately; compare stated contract. |

Rsync normal quick check uses size and mtime. `--partial-dir` retains data when supported; interruption does not guarantee a partial or exact restart offset. In the controlled Lab 05 exercise interrupt only the owned transfer (or bounded two-second attempt), inspect actual receiver quiescence, verify source unchanged, retry once, verify full digest; for local fallback enable `--no-whole-file` to demonstrate delta reconstruction. `--append-verify` is specialized, not general recovery. `-a` can preserve symlinks and other attributes, so restrict fixture inventory to exact regular files. Exit 0 is tool success, 23 partial transfer due to error, 24 vanished source (not accepted for immutable inputs), 30 data timeout; wrapper deadline 124 is distinct. SCP/SFTP nonzero failure requires investigation; transport encryption does not prove artifact correctness. No publication until complete inventory, metadata and independently trusted digest pass. Use same-filesystem exclusive-writer staging and reviewed publication workflow; rename alone is not crash durability or concurrent no-overwrite safety.

### 6.2 Private SSH forwarding

The baseline Lab 04 profile uses `ClearAllForwardings yes`, which clears even command-line requests. Do not use that profile unchanged for forwarding. Obtain the separately reviewed Lab 06 profile with the same verified host identity and permitted account, destination-specific authorization and `ClearAllForwardings no`. Inspect it with `ssh -G`. `LOCALPORT` must be a verified free port on client (illustrative 18888); `SERVERPORT` actual owned service port on server (not necessarily 8888). The server's mock remains bound to its own loopback.

```bash
timeout --foreground -k 2s 120s ssh -F "$FORWARD_CONFIG" -N -T \
    -o ExitOnForwardFailure=yes \
    -L "127.0.0.1:$LOCALPORT:127.0.0.1:$SERVERPORT" lab-server
```

R/A/W: foreground, explicit client loopback bind; `-N` no remote command, `-T` no PTY. In separate client terminal, inspect `ss -ltnp "sport = :$LOCALPORT"`, then one bounded direct loopback curl request to `http://127.0.0.1:$LOCALPORT/health`, applying exact contract in section 9. Check no wildcard exposure; use authorized peer check only in Lab 06. `ExitOnForwardFailure` covers setup, not later destination success. Close owned tunnel with Ctrl-C and confirm listener disappears and baseline access persists. Tunnel closure does not necessarily stop remote service. Jupyter remains independently authenticated; don't disable tokens or share token-bearing URLs.

| Awareness syntax (C; no live operation) | Listener | Destination |
|---|---|---|
| `ssh -L BIND:PORT:HOST:PORT TARGET` | Client | Server reaches fixed host/port |
| `ssh -R BIND:PORT:HOST:PORT TARGET` | Server | Client reaches fixed host/port |
| `ssh -D BIND:PORT TARGET` | Client SOCKS listener | Application selects destination through server |

No wildcard binding, public ingress, remote or dynamic live forwarding, arbitrary proxy usage or access-policy bypass. `AllowTcpForwarding`, `PermitOpen`, `PermitListen`, `GatewayPorts` and key restrictions affect actual behavior; authorization is separate from encryption.

### 6.3 tmux and bounded job recovery

On authorized server VM (or local fallback), use Lab 07's private tmux socket (`SOCKET`), unique owned session (`SESSION`) and finite workload. Confirm socket/name unused, use no user startup config for the teaching session. The following commands are independent references, not an automated session lifecycle. `-S` targets an explicit socket; `=NAME` uses exact session matching where supported.

| Command / classification | Purpose | Evidence / caution |
|---|---|---|
| `tmux -V` (O) | Version | Check support for format fields and exact targeting. |
| `tmux -S "$SOCKET" -f /dev/null new-session -d -s "$SESSION"` (W, R on server) | Start new isolated session | Confirm no prior socket/session; one bounded synthetic workload only. |
| `tmux -S "$SOCKET" list-sessions -F '#{pid}:#{session_id}:#{session_created}:#{session_name}'` (O) | Verify session/server identity | Compare previous evidence and boot context; name alone insufficient. |
| `tmux -S "$SOCKET" list-panes -s -t "=$SESSION" -F '#{pane_id}:#{pane_pid}:#{pane_dead}'` (O) | Pane identity and state | Pane PID is not necessarily training process. |
| `tmux -S "$SOCKET" has-session -t "=$SESSION"` (O) | Check exact session | Nonzero can mean missing socket/session/error; verify rather than infer job status. |
| `tmux -S "$SOCKET" attach-session -t "=$SESSION"` (W, R on server) | Reattach | Default detach `Ctrl-b d`; verify actual prefix. Close SSH and reconnect fresh, do not start job again. |
| `tmux -S "$SOCKET" kill-session -t "=$SESSION"` (W) | Terminate owned completed test session | Confirm identity and no useful running jobs before killing; never global kill-server. |

Reuse Lab 07's five-step nominal 20-second workload, separate status file, independent verifier, duplicate-launch guard and deadline. The simple `tmux ls` / `tmux attach -t lab-job` references refer to the default socket, not the private lab socket. tmux may survive network disconnect but not host failure, OOM, logout cleanup policy or workload crash. Record final exit and progress, not just session existence. Missing final record = unknown. Model checkpoint/restart and schedulers are later topics; no real GPU job required. Configuration associations: `.tmux.conf`, explicit socket, SSH server policy and logind policy, not generic changes to login management.

**Lessons:** [22 SCP/SFTP](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/22-scp-and-sftp-secure-file-transfer.md) · [23 rsync](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/23-rsync-over-ssh-incremental-transfer-and-resume.md) · [24 local forwarding](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/24-ssh-local-port-forwarding-and-remote-jupyter-access.md) · [25 forwarding awareness](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/25-ssh-remote-and-dynamic-forwarding-awareness.md) · [26 tmux](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/26-remote-tmux-and-long-running-training-jobs.md). Practice: [Lab 05](Labs/05-scp-sftp-and-rsync-transfer-with-checksum-verification.md), [Lab 06](Labs/06-ssh-tunnel-to-private-local-demo-service.md), [Lab 07](Labs/07-remote-session-reconnection-and-job-recovery.md).

## 7. SC06 — Firewall inspection, hardening and reviewed changes

All entries in this section are restricted to the admitted server console. No copy-and-apply configuration. Determine actual active firewall owner first; UFW, firewalld and native nftables may use overlapping backends. Pick one reviewed branch, never activate a dormant firewall to complete a lesson. Policy output alone is not enforcement evidence.

| Command (P, inspection) | Purpose | Caveat |
|---|---|---|
| `sudo ufw status verbose`; `sudo ufw status numbered` | UFW active/default/user-rule view | Rule order and lower layers matter; never delete by stale number. |
| `sudo firewall-cmd --state`; `sudo firewall-cmd --get-active-zones` | firewalld state and zone membership | Actual sources/interfaces/policies matter. |
| `sudo firewall-cmd --zone="$LAB_ZONE" --list-all` | Runtime zone view | Default zone is not necessarily ingress zone. |
| `sudo firewall-cmd --permanent --zone="$LAB_ZONE" --list-all` | Saved zone view | Runtime may differ; no generic reload as undo. |
| `sudo firewall-cmd --check-config` | Check saved configuration | Not a dry run of an arbitrary runtime rich rule or proof of connectivity. |
| `sudo nft -a list ruleset` | Native nftables rules and handles | Read privately; multiple chains/hooks can affect same packet. |
| `sudo nft -c -f candidate.nft` | Check reviewed candidate without applying | Owned table/chain, admitted capabilities and exact file required; no packet guarantee. |
| `sudo sshd -t` | Validate daemon config and key availability | Requires installed server and approved privilege; not behavioral evidence. |
| `sudo sshd -T` | Effective daemon settings | Match rules may require `-C user=...,host=...,addr=...` with actual context; inspect selected fields only. |

State-changing reference (P/W), only after Lesson 37's full admission, active default-deny baseline, verified management connection, exact absent test rule, independent console, backup and snapshot. `LAB_CLIENT_A` is actual approved IPv4 client, `LAB_PORT` is separate private-address test service port, not the management port. Service must be running and independently healthy throughout policy tests. Use the exact narrow UFW syntax in lesson 37 (narrower than roadmap's `to any`).

| Phase | UFW example (not a sequence to paste) |
|---|---|
| Preview | `sudo ufw --dry-run allow in on "$LAB_IF" proto tcp from "$LAB_CLIENT_A/32" to "$LAB_SERVER" port "$LAB_PORT"` |
| Apply one reviewed rule | `sudo ufw allow in on "$LAB_IF" proto tcp from "$LAB_CLIENT_A/32" to "$LAB_SERVER" port "$LAB_PORT"` |
| Inspect | `sudo ufw status numbered` |
| Restore exact newly added rule | `sudo ufw delete allow in on "$LAB_IF" proto tcp from "$LAB_CLIENT_A/32" to "$LAB_SERVER" port "$LAB_PORT"` |

Alternative firewalld branch only: `RICH_RULE` is exact instructor-reviewed family/source/destination/TCP-port rule from lesson 37, not arbitrary user text; verify zone membership and absent runtime/permanent state before adding. Query `sudo firewall-cmd --zone="$LAB_ZONE" --query-rich-rule="$RICH_RULE"` (0 yes, 1 no for valid query; other errors not absence). Apply `sudo firewall-cmd --zone="$LAB_ZONE" --add-rich-rule="$RICH_RULE" --timeout=120s` only after admission. Inspect runtime and permanent separately; if still present and owned, restore with `sudo firewall-cmd --zone="$LAB_ZONE" --remove-rich-rule="$RICH_RULE"`. Timeout not guaranteed recovery, and expiry during testing invalidates comparison. No `--permanent` with timeout; permanent and runtime changes are distinct. Native nftables branch is check-only here; actual apply/delete syntax awareness in lesson 37, not required live. No flush, reset, disable, broad allow, policy replacement or default-policy changes. Do not copy native rules into frontend-owned tables.

Before/after tests: fresh authorized management login; server-local service health; approved client A permitted only during change; approved peer B denied; restored baseline with service still healthy and fresh SSH success. A refused or timed-out connection alone does not prove firewall enforcement. `sudo systemctl reload` of an actual verified SSH unit belongs only to the lesson 36 reviewed change workflow; validate `sshd -t` and effective settings, maintain recovery access, use supported distro-specific reload, test a fresh login, roll back if failure. No blind restart. Directives awareness: `PermitRootLogin`, `PasswordAuthentication`, `KbdInteractiveAuthentication`, `PubkeyAuthentication`, `AllowUsers`, `AllowAgentForwarding`, `AllowTcpForwarding`, `PermitOpen`. Never disable alternative access before testing replacement credentials. Rotation: new protected key → scoped authorization → fresh positive test → precise old-key removal → old denied/new succeeds → restore baseline. Host-key replacement requires independent fingerprint verification. Config associations: `/etc/ufw/`, `/etc/firewalld/`, `/etc/nftables.conf`, actual SSH daemon config and includes; distribution-dependent.

**Lessons:** [28 firewall basics](SC06-Firewalls-and-Remote-Access-Hardening/28-firewall-basics-ufw-firewalld-and-nftables-awareness.md) · [36 access hardening](SC06-Firewalls-and-Remote-Access-Hardening/36-secure-server-access-hardening-and-key-rotation-awareness.md) · [37 firewall rule verification](SC06-Firewalls-and-Remote-Access-Hardening/37-basic-firewall-rule-configuration-and-verification.md). Integration: [Project 01](Projects/01-secure-remote-linux-engineering-workstation.md).

## 8. SC07 — Packet capture, performance and namespace awareness

Read-only counters and measurements belong to different categories. A capture is privacy-sensitive even if no payload is displayed. Packet count limits and timeouts are complementary. Do not use a packet capture capability on the host or shared infrastructure. Only capture dedicated synthetic traffic in an admitted disposable VM with approved privilege; no promiscuous capture on real networks, broad `any` captures, payload dumps or credential traffic. Store raw capture privately and retain only redacted metadata. No benchmark against public servers.

### 8.1 Capture and interpretation

| Command / classification | Purpose / flags | Evidence and limitations |
|---|---|---|
| `sudo timeout -s INT -k 2s 10s tcpdump -i lo -p -nn -c 12 -s 96 "tcp port $PORT"` (P) | Scoped local TCP capture | `-p` no promiscuous-mode request, numeric output, up to 12 packets, 96-byte snaplen. Confirm actual owned loopback service and absence of unrelated traffic. |
| `sudo timeout -s INT -k 2s 10s tcpdump -i lo -p -nn -c 12 -s 96 "udp port $UDP_PORT"` (P) | Separate UDP capture | No TCP handshake; corroborate exact echo independently. |
| `sudo timeout -s INT -k 2s 10s tcpdump -i lo -p -nn -c 12 -s 96 -w "$CAPTURE_PATH" "tcp port $PORT"` (P/W) | Optional private classic pcap capture | `CAPTURE_PATH` must be absent under an approved private writable capture directory. Capture-user privilege drop may affect access; use lesson 30's reviewed ownership procedure, not permissive modes. |
| `tcpdump -nn -c 12 -r "$CAPTURE_PATH"` (O) | Decode owned capture offline | No elevated capture permission needed if readable; do not use payload dumps. Check valid capture and termination. |
| `ss -tin state established` (O) | TCP internal state; RTT, retransmission and congestion fields where supported | Select only relevant flow; output depends on kernel/version, and counters may be cumulative. |
| `ip -s link show dev "$LAB_IF"` (O) | Interface packet/error/drop counters | Snapshot before/after matching interval; other traffic can contribute. Not equivalent to application loss. |
| `tc qdisc show dev "$LAB_IF"` (O) | Read queueing-discipline configuration | No change. Counters may vary independently of policy. |

SYN → SYN-ACK → ACK is the usual TCP establishment sequence. FIN/RST relate to teardown/abort; a bounded capture may omit them. Repeated sequence range can suggest retransmission, not necessarily prove loss or congestion; duplicate captures, out-of-order arrival, offload and capture loss are competing explanations. tcpdump statistics can report capture drops, not necessarily packets lost on the path. Inspect actual filtered packet count and command status; timeout 124 is not itself a successful complete trace. A 96-byte snaplen may still include payload. For classic pcap, theoretical maximum captured file bytes = `24 + 12 × (16 + 96) = 1368`; actual file may be shorter, different format or filesystem overhead. No assertion of actual capture from the formula.

### 8.2 Bounded private iperf3 tests

Tier B, separate owned private network interface and single verified port `PERF_PORT` from Lab 08. Confirm installed iperf3 client/server options, TCP rate cap support, receiver authorization and no existing listener. Stop if the required cap is unavailable. Use one foreground one-off server per trial, one stream, 5-second test, no parallel flood, reverse or indefinite testing. Recreate the server for the next approved trial; do not use a generic TCP probe against one-off server (may interfere with test). Verify server readiness from local listener inspection.

```bash
# Server console, separate owned foreground session:
timeout -k 2s 25s iperf3 -s -B "$LAB_SERVER" -p "$PERF_PORT" -1
```

```bash
# Client, one approved TCP trial:
timeout -k 2s 15s iperf3 -c "$LAB_SERVER" -p "$PERF_PORT" -t 5 -b 5M -P 1
```

```bash
# Client, separate approved UDP trial with fresh one-off server:
timeout -k 2s 15s iperf3 -c "$LAB_SERVER" -p "$PERF_PORT" -u -t 5 -b 2M -P 1
```

A/R/W. `-B` binds server address, `-p` selects port, `-1` one-off, `-t` duration, `-b` target bitrate, `-P 1` one stream, `-u` UDP data (TCP control connection still exists), `-J` optional JSON for private staging. Check client and server status and actual results, ensure both terminate and port closes. A configured bitrate is a target, not a hard physical wire cap; protocol overhead, bursts, timing and implementations vary. Two to three short comparable trials, separate from capture, record sender/receiver rates, TCP retransmissions if reported, UDP receiver loss/jitter and exact environment. Unsupported options or incomplete output = pending measurement, not zero performance. No throughput claim from a rate-limited command alone.

| Calculation | Worked reference (theoretical) |
|---|---|
| Decimal bitrate | `bytes × 8 / seconds / 1,000,000` Mbit/s |
| TCP target application data | `5,000,000 × 5 / 8 = 3,125,000` bytes |
| UDP target application data | `2,000,000 × 5 / 8 = 1,250,000` bytes |
| 4 MiB at 512 KiB/s | `4,194,304 / 524,288 = 8` seconds ideal |
| Loss percentage | `(sent - received) / sent × 100`, only valid defined counts |
| Mean RTT | `sum(RTT samples) / sample count`, exclude missing samples explicitly |
| Relative bitrate change | `(modified - baseline) / baseline × 100`, baseline positive |

RTT, jitter, throughput, goodput and application latency are different. Capped tests don't measure maximum link capacity. Compare same protocol, direction, scope, duration, rate, workload and environment. `tc netem` delay/loss semantics are awareness only in this reference; Lab 08 uses simulated impairment and read-only qdisc inspection. No qdisc add/change/delete/reset commands. If an instructor makes an explicitly approved Tier C change, restoration must return the actual recorded baseline, not blindly delete root qdisc.

### 8.3 Network namespaces and containers

| Command / classification | Purpose | Caveat |
|---|---|---|
| `readlink /proc/self/ns/net` (O) | Current network namespace identity | Compare namespace IDs on the same host/boot context; not an authorization check. |
| `ip netns list` (O) | Named namespaces | Empty list does not mean no other namespaces. |
| `ip -br link`; `ip -br addr`; `ip route show` (O) | Current namespace view | Host and guest/container loopback differ. |
| `sudo ip netns exec "$LAB_NS" ip -br addr` (P) | Inspect specifically owned pre-existing namespace | Only Lesson 33 admitted disposable VM and approved exact namespace; not a command to create one. |

Namespace creation, veth, bridge and NAT configuration are not generic cheat-sheet operations. Lesson 33 includes an optional instructor-owned isolated veth experiment and precise cleanup. No host/WSL/shared-container changes, broad bridge or NAT setup, or privileged-container workaround. Container orchestration, production congestion-control tuning and distributed-training communication are downstream scope.

**Lessons:** [30 tcpdump](SC07-Network-Capture-Performance-and-Container-Networking/30-network-capture-with-tcpdump-on-authorized-lab-interfaces.md) · [31 metrics](SC07-Network-Capture-Performance-and-Container-Networking/31-tcp-retransmissions-latency-throughput-and-packet-loss.md) · [32 iperf3](SC07-Network-Capture-Performance-and-Container-Networking/32-iperf3-bandwidth-testing-on-authorized-lab-hosts.md) · [33 namespaces](SC07-Network-Capture-Performance-and-Container-Networking/33-network-namespaces-and-container-networking-awareness.md). Practice: [Lab 08](Labs/08-controlled-network-latency-and-packet-capture-lab.md).

## 9. SC08 — API and remote service diagnostics

### 9.1 Exact application-health reference

For the original loopback fixture only; `HTTP` array and `BASE` established in section 4. This is a small reference primitive, not a complete production checker. Run in a fresh private directory with no existing `health.part`; do not publish the response. Capture curl transfer status, exact HTTP code and exactly one JSON object. The contract from lesson 34 is `status == "ok"` and a string-type `request_id` (empty string is technically permitted by this minimum contract; correlation in lesson 35 is stricter). A valid JSON body after a failed transfer must not pass.

```bash
if [ -e health.part ] || [ -L health.part ]; then
    printf 'Use fresh staging.\n' >&2
elif code=$("${HTTP[@]}" -o health.part -w '%{http_code}' "$BASE/health"); then
    if [ "$code" = 200 ] &&
        timeout -k 1s 2s jq -es 'length == 1 and (.[0] | if type == "object" then .status == "ok" and (.request_id | type == "string") else false end)' health.part >/dev/null; then
        printf 'healthy synthetic response\n'
    else
        printf 'HTTP or JSON contract failed (http=%s)\n' "$code" >&2
    fi
else
    rc=$?
    printf 'transfer failed (curl_exit=%s http=%s)\n' "$rc" "$code" >&2
fi
```

A/W: `jq -e` checks final result truthiness, `-s` reads all JSON values into an array; use only bounded tiny response. This example prints an outcome and is **not an exit-status-returning health-check script**; use lesson 34's dedicated checker or independently implement Project 03 for automation. Do not infer healthy from the surrounding block's final printf status. For HTTPS use section 4's strictly verified trust/hostname options with the same status/body contract. Never overwrite known-good output. Fixture's expected healthy body is one object with `status: ok` and `request_id: lab-01`. Negative cases `/unready`, `/broken`, `/unauthorized`, `/limited`, `/error`, `/missing`; extra mock in Project 03 provides 403 and multiple JSON values. A request can be HTTP 200 yet fail the JSON contract. Synthetic 401/429 do not test real authentication or rate-limiting. `jq -e` typical exits: 0 truthy, 1 false/null, 4 no valid result, other nonzero syntax/runtime errors; installed jq may report 5 on malformed input. Do not rely on one exact parser-error number across versions.

### 9.2 Server-local and client-side comparison

| Command / classification | Purpose | Evidence / cautions |
|---|---|---|
| `timeout -k 2s 15s ssh -F "$SSH_CONFIG" -T -o BatchMode=yes lab-server 'ss -ltn'` (R/A/O) | Inspect server TCP listeners | Read only relevant test listener; fixed command. No assumption client and server loopback coincide. |
| `systemctl status lab-demo.service --no-pager -n 0` (O, server) | Inspect approved system service if it exists | Unit must be real and approved; active status != readiness. `-n 0` avoids extra log lines. May expose unit data; sanitize. |
| `systemctl is-active lab-demo.service` (O) | State check | 0 for active according to manager; nonzero not proof process crashed. |
| `systemctl show lab-demo.service -p LoadState -p ActiveState -p SubState -p MainPID -p Result` (O) | Selected manager properties | Version/unit-type dependent. Inspect process ownership separately; MainPID may be 0. |
| `journalctl -u lab-demo.service --since '-5 min' --until now --no-pager -n 30 --utc` (O, approved log privilege if required) | Scoped unit records | Count limit not byte limit; real unit only, no global journal dump. Use approved UTC window and selected events. |
| `systemctl --user is-active lab-demo.service`; matching `journalctl --user -u lab-demo.service --since '-5 min' --no-pager -n 30 --utc` (O) | User-manager equivalent | Unit and journal availability depend on login session and permissions. |
| `date -u '+%Y-%m-%dT%H:%M:%SZ'` (O) | UTC observation timestamp | Timezone normalization does not correct clock skew. Record client/server times and uncertainty. |

`systemctl` executable may exist without systemd running as PID 1. Use actual authorized unit only, not a guessed unit name. Check process and socket separately, perform same contract on server loopback and approved client remote/tunneled path. If loopback-only service is intentionally inaccessible directly, use approved forwarding or document expected isolation, not a firewall edit. Service manager status can be nonzero for inactive or unknown unit; inspect load/substate rather than guess. Unit files and drop-ins are distro-specific; no direct reading of secret-bearing Environment settings, no restart as diagnostic default. `journalctl --utc` formats displayed times in UTC; use explicit absolute UTC start/end for replay. A rolling window can omit the event, logs may be filtered/rotated/inaccessible; absence of a record isn't proof no request occurred.

For the instrumented `log_demo.py` from lesson 35, reuse its exact validated projection and matching workflow. Original `mock_api.py` suppresses logs and reuses IDs. Correlate unique fixture ID, expected HTTP status, UTC interval, service/run context and event category; handle duplicate, missing and conflicting matches as inconclusive. Use at most 30 selected synthetic records, 16 KiB input as in Project 03, inspect actual byte/record limit before parsing. Never export raw headers, prompt text, API tokens, full journals, TLS session material or host-identifying data. Share only allowlisted synthetic fields after validation. Compare trusted hashes of sanitized evidence via the transfer workflow. `jq` field projection is not a universal redactor. If no systemd use owned foreground synthetic event fixture; remote gate remains pending. Correlation does not prove causation.

**Lessons:** [34 health checks](SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md) · [35 remote health/logs](SC08-API-and-Remote-Service-Health-Diagnostics/35-remote-service-health-checks-and-log-collection.md). Integration: [Project 03](Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md).

## 10. Quick exit-status and troubleshooting index

Read the original diagnostic text privately, then classify the observation. Do not treat command status as a universal root-cause classifier. Values below are typical for the named implementations and explicit options.

| Observation | Meaning / next minimal check |
|---|---|
| getent 2 | Requested key missing; inspect NSS and separately admitted DNS. |
| dig 0 + NXDOMAIN | DNS response received but name does not exist according to that resolver; inspect RCODE and question. |
| ping 1 | No/insufficient replies under iputils criteria; check route and permission context; not application failure. |
| ping 2 | Other error, e.g. socket permission; no loss rate unless transmission proven. |
| nc nonzero | Connection attempt unsuccessful or tool error; inspect listener, route, actual diagnostic. |
| curl 5 / 6 | Proxy name / target name resolution failed; verify approved proxy/direct path. |
| curl 7 | Connection failed; inspect known listener and route; not proof of firewall block. |
| curl 22 | HTTP error with fail option; inspect actual HTTP status. |
| curl 28 | Deadline reached; separate connection and response timing. |
| curl 35 | TLS connect/handshake category; inspect TLS evidence. |
| curl 60 | Certificate verification failure; inspect name/trust, never bypass verification. |
| curl 63 | Max file size exceeded; reject partial output. |
| HTTP 000 in curl | No HTTP status obtained; not a response status from server. |
| HTTP 301/302 etc. | Redirection; don't follow outside scope. |
| HTTP 401 / 403 | Authentication-related challenge/refusal vs refusal of request; inspect authorized policy, no blind retry. |
| HTTP 404 / 429 | Missing resource / rate-limit category; mock only, escalation and review. |
| HTTP 500 / 503 | Server-error category / unavailable; inspect logs and readiness. |
| HTTP 200 + jq false | Transport/status passed, application contract failed. |
| ssh 255 | SSH error or ambiguous remote exit; examine host/auth/transport and remote marker. |
| ssh 7 with expected marker | Intended fixed remote failure, not necessarily SSH failure. |
| rsync 23 / 24 | Partial transfer / vanished source; reject incomplete immutable artifact. |
| sha256sum -c nonzero | Missing/unreadable/mismatched file or bad manifest; no publication. |
| cmp 1 / >1 | Different bytes / comparison error. |
| timeout 124 | GNU timeout triggered (or command returned same value); inspect provenance and process state. |
| tmux present, no final result | Job outcome unknown; inspect owned process and progress; avoid duplicate launch. |
| systemctl active, HTTP unhealthy | Manager state differs from application state. |
| journalctl no matching rows | Insufficient scoped evidence, not proof no incident. |

### Minimal decision order

```text
Scope, target, identity and baseline admitted?
  -> no: STOP / resolve admission
  -> yes: interface/address + NSS/DNS as appropriate
     -> route lookup -> socket/process -> bounded connection
     -> TLS identity/trust if HTTPS -> HTTP transfer + status
     -> JSON/application contract -> scoped independent service evidence
     -> verify hypothesis -> approved recovery/escalation -> cleanup
```

Use the next smallest discriminating test, not every command in this sheet. Expected, simulated, documented, actual local and actual remote evidence are separate. A healthy point-in-time mock check does not establish sustained availability, production security, SLO attainment or model correctness.

## 11. Personal versioned recall and verification register

Use one row per relevant command family, split further for variants and scenarios. Blank entries are unassessed, not failed or passed. For every executed test retain tool/version, exact scope, safety code, expected and actual status, evidence path, limitations and a next step. If unavailable mark `documented only` or `blocked`; do not memorize invented flags or mark practical mastery. Recheck the installed manual when updating versions. The following starter register is intentionally unfilled.

| Command family | Installed version / environment | Expected / actual outcome | Evidence / status / next action |
|---|---|---|---|
| ip, hostname, NSS | | | |
| dig, host, nslookup | | | |
| ping, traceroute, tracepath, mtr | | | |
| nmcli, resolvectl | | | |
| ss, lsof, nc | | | |
| curl, wget, jq | | | |
| OpenSSL, TLS | | | |
| SSH, keys, agent, config | | | |
| SCP, SFTP, rsync | | | |
| SSH forwarding | | | |
| tmux | | | |
| UFW, firewalld, nft, sshd | | | |
| tcpdump, ss TCP info, tc | | | |
| iperf3, namespaces | | | |
| systemctl, journalctl, log correlation | | | |
| sha256sum, cmp, stat, timeout | | | |

After guided practice, close this sheet and predict a command and its expected evidence from a symptom. Revisit the [command recall and troubleshooting drills](command-recall-and-troubleshooting-drills.md), update [learning notes](learning-notes.md), and complete [practice questions](practice-questions.md). Reuse the [project acceptance criteria](Projects/project-acceptance-criteria.md) and [module mastery assessment](mastery-assessment.md) for independent review. Never confuse this reference's completion with learner mastery. Restore owned lab resources and retain only reviewed sanitized evidence; do not delete unrelated files or modify a shared configuration to fix a failed exercise.
