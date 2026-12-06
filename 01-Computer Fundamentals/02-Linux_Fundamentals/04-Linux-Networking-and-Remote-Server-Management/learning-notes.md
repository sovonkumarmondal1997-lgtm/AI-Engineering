# Linux Networking and Remote Server Management — Learning Notes

**Discipline:** `01-Computer Fundamentals/` · **Stage:** `02-Linux_Fundamentals/` · **Module:** `04-Linux-Networking-and-Remote-Server-Management/` · **Reference version:** 1.0 (review candidate)

## 1. Purpose and study method

These notes consolidate the 37 technical lessons into a single mental model. They support revision, not a replacement for the individual lessons, [command cheat sheet](command-cheat-sheet.md), [recall and troubleshooting drills](command-recall-and-troubleshooting-drills.md), [laboratory guide](Labs/README.md), [project guide](Projects/README.md), or independent [mastery assessment](mastery-assessment.md). Begin with the [module README](README.md). Learn the concept, explain its mechanism without notes, predict an observation, check the installed command's documentation, run only an admitted test, and interpret the result. Record each lesson and lab in section 13; revisit after each subcategory and before projects and assessment.

Prerequisites are Stage 0 computer systems, operating systems, networking and security foundations, and Linux modules 00–03: shell use, processes, permissions, system service basics, files, Bash quoting, structured text and jq. Reuse those skills instead of relearning their entire roadmaps. Later modules own deeper performance profiling, orchestration, distributed system design and production AI infrastructure.

**Evidence vocabulary:** conceptual explanation; documented behavior; theoretical calculation; illustrative example; simulated observation; actual local execution; actual authorized remote execution; independent reproduction; blocked/pending. All diagrams, numerical examples and example outputs below are teaching illustrations or calculations, not measured results. A command summary is a reference, not an instruction to execute a whole table. The notes draw on the original curriculum roadmap and available lesson/lab/project content; unavailable prerequisite bodies and missing environments limit cross-file and execution verification. Future links identify intended curriculum paths, not a guarantee that every file is present in a partial checkout.

## 2. One mental model: the request and its evidence

A networked application has dependencies at different layers. An engineer can isolate them without blindly changing infrastructure. The following TCP-based model is conceptual; UDP, local IPC, proxy routing, HTTP/3 and connection reuse can differ. This module uses simple HTTP/1.x and TLS-over-TCP fixtures; deeper protocols are awareness only.

```text
Application intent: GET /health, transfer artifact, remote command
    |  application-selected name / proxy / cached address
    v
Name lookup (NSS, local mapping, DNS or app-specific resolver)
    |  chosen address and address family
    v
Kernel route lookup -> source address / outgoing interface / next hop
    |  link-layer delivery to on-link neighbor where applicable
    v
Transport endpoint (TCP connection or UDP datagrams)
    |  TLS or SSH trust and authentication where applicable
    v
HTTP response / remote command / transfer protocol
    |  application authorization and expected data contract
    v
Independent verification: status + content + provenance + recovery
```

| Observation | What it establishes | What remains unproven |
|---|---|---|
| Interface configured | Address and interface state at inspection | Peer delivery and unique addressing |
| Resolver answer | A lookup mechanism returned data | Correct destination, freshness, reachability |
| Route lookup | Kernel-selected path for supplied context | Actual packet delivery |
| Listening TCP socket | A transport listener exists in the observed namespace | Owner identity, external reachability, readiness |
| Successful TLS or SSH handshake | Negotiation and, if checked correctly, authenticated identity | User authorization and application correctness |
| HTTP 200 | Successful HTTP status from the responding endpoint | Semantic readiness and correct result |
| Matching trusted digest | Artifact matches expected digest | Authenticity of an untrusted manifest, durability |
| Logs match a request | Supporting evidence of an event | Complete causal explanation |

**Operational pattern:** observation → hypothesis → competing hypothesis → smallest authorized discriminating test → actual result → supported conclusion or uncertainty → escalation or reviewed remediation → independent re-verification. Do not mistake the observed layer of failure for its root cause. One fault can mask another. The smallest safe test may be purely read-only.

## 3. SC01 — Interfaces, addressing, routing, DNS and configuration

### 3.1 Address and interface fundamentals (01, 02)

An interface is a network attachment point as seen by a network stack (physical, virtual or loopback). The link layer carries frames on a local segment. A MAC address is a link-layer identifier, not a globally reliable machine identity. An IP address is a network-layer identifier assigned to an interface in a particular context. A prefix identifies the network portion of an address. An interface may carry several addresses and both IP families. Administrative UP, carrier/operational state, assigned addresses and successful communication are different facts. An interface may be operationally unknown yet usable (loopback is a common case).

IPv4 uses 32-bit addresses; IPv6 uses 128-bit addresses. IPv4 loopback uses 127.0.0.0/8 (commonly 127.0.0.1); IPv6 loopback is ::1. Loopback stays within the network namespace and is not a shortcut to a different VM. IPv6 link-local addresses are scoped to a link; a scope identifier may be required to disambiguate the interface. IPv4 RFC1918 private ranges are 10/8, 172.16/12 and 192.168/16; private addressing does not guarantee isolation or permission. IPv6 documentation prefix 2001:db8::/32 is for examples, not deployed destinations.

**Theoretical subnet example (new revision input):** 192.168.56.147/28. Host bits = 32 − 28 = 4; 16 addresses, mask 255.255.255.240. Last-octet block boundaries are multiples of 16. 147 belongs to 144–159, so network address .144 and broadcast .159; conventional host range .145–.158, 14 addresses. /31 point-to-point links and /32 host routes are exceptions to the usual host count. IPv6 /64 has 2^64 addresses; no IPv4-style broadcast or universal subtract-two rule. The prefix describes addressing/routing; it does not imply every address is assignable or active.

| Concept | Reference formula |
|---|---|
| IPv4 total addresses | 2^(32 − prefix length) |
| Conventional IPv4 host count (/0–/30) | Total − 2, subject to address reservations and actual scope |
| Network prefix | Address bitwise AND subnet mask |
| IPv4 broadcast | Network prefix OR inverse mask |
| IPv6 total address count | 2^(128 − prefix length) |

### 3.2 Routing, gateways and neighbors (02, 05)

A route describes how the kernel should handle a destination prefix. A connected route points to an on-link network; a gateway is an on-link next hop for a routed network. A default route covers destinations without a more specific applicable route. Within a selected routing table, the most specific matching prefix generally wins; policy rules can select other tables, and metrics and multipath behavior matter. `ip route get` evaluates a particular route lookup; it does not send a probe. A route can exist even when a peer, gateway or service is unreachable.

```text
Illustrative client A: 192.168.56.10/24
  on-link server S: 192.168.56.20/24 -> local delivery via chosen interface
  off-link destination -> approved next-hop route, if one exists
  no matching usable route -> routing failure / unreachable disposition
```

ARP for IPv4 and Neighbor Discovery for IPv6 associate on-link network addresses with link-layer neighbors where applicable. The neighbor for a distant routed destination is generally the next-hop router, not that remote host. A neighbor cache is dynamic; STALE is not necessarily a fault, INCOMPLETE/FAILED suggest unresolved delivery at the observation time, and an empty cache may simply reflect no traffic. Do not flush caches to diagnose.

| Command summary (observational) | Reason to select it |
|---|---|
| `ip -br link`; `ip -br addr` | Separate link from address inventory |
| `ip route show`; `ip -6 route show`; `ip rule show` | Inspect route and policy context |
| `ip route get 127.0.0.1` | Demonstrate local route choice |
| `ip neigh show` | Inspect on-link neighbor state |
| `ip -s link show dev lo` | Observe interface counters, not application health |

### 3.3 Name resolution and DNS (03, 07)

A hostname is a configured name; an FQDN is a fully qualified DNS name. A hostname is not automatically a DNS record. System name resolution may use NSS, which consults sources according to the `hosts:` policy, including files and DNS. DNS is a distributed naming system; recursive resolvers obtain/cache answers from the hierarchy and authoritative servers serve zone data. DNS TTL controls caching lifetimes, not a guarantee of immediate convergence. A/AAAA records return IPv4/IPv6 addresses; CNAME aliases a name; PTR supports reverse lookup. More than one address can be returned. Applications can use alternative resolvers, caches or proxies.

```text
getent -> system NSS policy -> /etc/hosts or configured resolver(s)
                                 |
                                 +-> DNS resolver -> cache / authoritative answer
explicit dig query -> selected authorized DNS server (different lookup path)
```

| Observation | Interpretation boundary |
|---|---|
| NXDOMAIN | Queried name does not exist according to DNS response |
| NOERROR with no requested record | Name may exist without that record type |
| SERVFAIL | Server could not complete the query |
| REFUSED | Server refused operation under its policy |
| Timeout | No usable response within deadline, not proof of nonexistence |
| `getent` succeeds while `dig` differs | Lookup path, address family, cache, files or resolver may differ |

`getent hosts localhost` demonstrates system lookup, not necessarily DNS. `dig -r @"$LAB_DNS" "$LAB_NAME" A +time=2 +tries=1` is a template for an independently authorized lab server; inspect RCODE, answers, TTL and server, not exit code alone. `host` and `nslookup` are other DNS clients with implementation differences. `dig` can exit zero even for a DNS error response. Never query unknown infrastructure to satisfy an exercise.

### 3.4 ICMP, path investigation and saved configuration (04, 06, 29)

ICMP carries network control/error messages; echo request/reply supports ping. RTT includes both directions and processing/queueing. A lost or filtered echo response is not proof that TCP is unavailable. A missing raw-socket capability is an execution blocker, not measured packet loss. Traceroute uses probes with limited TTL/hop limit to elicit intermediate responses; missing replies, asymmetric paths and rate limiting complicate interpretation. Tracepath can provide path/MTU clues; mtr aggregates repeated observations. An intermediate hop's nonresponse can coexist with downstream replies. Use bounded counts and deadlines, never scan a subnet or assume every path tool uses ICMP.

NetworkManager distinguishes device state, active connections and persistent profiles. systemd-networkd, Netplan, systemd-resolved and other managers can be involved depending on distribution. A generated configuration file may be a symlink or a representation of other settings. Diagnose the actual owner before planning any change. `nmcli device status` and `nmcli connection show --active` are read-only when NetworkManager is used; avoid secret-displaying options. Never activate/deactivate the primary host's network profile in this module.

| Configuration association | Concept to remember |
|---|---|
| `/etc/hosts` | Local name/address entries |
| `/etc/nsswitch.conf` | Lookup source ordering and actions |
| `/etc/resolv.conf` | Resolver configuration or generated stub/symlink |
| `/etc/NetworkManager/system-connections/` | Saved profiles, potentially sensitive |
| `/etc/systemd/network/`, `/etc/netplan/` | Distribution-specific managed configuration, not universal owners |

**Revision checkpoint:** explain why interface UP, route present and name resolved can all be true while an HTTP request fails. Draw the route and next-hop choice for a new prefix example. Use Lab 01 for the practical checks; no configuration mutations are needed for revision.

## 4. SC02 — Sockets, ports and connectivity testing

A socket is an operating system communication endpoint. A TCP connection is identified by local/remote addresses and ports within protocol and namespace context. A port number distinguishes transport endpoints, not automatically a service name or process identity. TCP and UDP have separate port spaces. A TCP server binds an address/port, listens and accepts connections; accepted sockets are distinct from the listening socket. TCP provides a reliable ordered byte stream subject to failure, not message boundaries or application correctness. UDP sends datagrams, preserves datagram boundaries at its interface, and does not guarantee delivery, order or duplicate suppression. A connected UDP socket can have a selected peer without a TCP-style handshake.

```text
TCP: client SYN -> server
     client <- SYN+ACK server
     client ACK -> server
     bytes / acknowledgments / termination (or reset)
UDP: client datagram -> server (optional application reply)
```

| Bind address | Scope and caveat |
|---|---|
| `127.0.0.1` | IPv4 loopback within this namespace |
| `::1` | IPv6 loopback within this namespace |
| specific private address | Only that bound address (subject to actual socket and routing policy) |
| `0.0.0.0` | All local IPv4 addresses; broader exposure risk |
| `::` | IPv6 wildcard; IPv4-mapped behavior depends on socket/system settings |

`ss -ltn` selects TCP listeners, `ss -lun` selects UDP sockets, `ss -tn state established` selects established TCP connections. UDP UNCONN commonly represents an unconnected datagram socket, not a failed connection. `-p` can expose process ownership when permitted; missing PID data may reflect permissions, namespace or a race. `lsof` associates open files/sockets with processes; `ps` corroborates identity. Port conflicts typically arise when bind rules overlap, not only when exactly the same textual address appears. A legitimate second process may use a port under special socket reuse rules; inspect actual context. Never kill an unknown process merely to free a port.

An authorized TCP probe with Netcat checks transport establishment. A refusal can be caused by no listener or an active rejection; a timeout can be filtering, routing, delay or another issue. Neither by itself names the cause. UDP needs a bounded application exchange and verification of response source and bytes; absence of a reply is inconclusive. Use the actual owned fixture and implementation-specific `nc` options from Lab 02. A synthetic successful TCP probe says nothing about authorization, HTTP status or JSON content.

**Revision checkpoint:** distinguish listener, accepted connection, process and application. Predict what a loopback-only listener means to a peer VM, then identify which observations would test that claim. Do not expose a wildcard listener to make an exercise work.

## 5. SC03 — HTTP, HTTPS, downloads, TLS and proxies

### 5.1 HTTP contract and client behavior (11, 12)

HTTP defines request methods, target, fields and response status/content. GET retrieves a representation; HEAD requests metadata without response content; POST asks a resource to process supplied content. PUT and DELETE have idempotent method semantics but can still have side effects. Safe and idempotent are distinct properties. A method's semantics do not guarantee that an arbitrary server implementation is correct. Headers describe media type, negotiation, authorization, caching and other metadata. Query parameters need correct percent encoding; JSON requires a valid representation and usually an appropriate Content-Type. URL query strings, headers, verbose logs, process arguments and shell history may leak secrets.

| Response category | Revision interpretation |
|---|---|
| 2xx | Protocol success category; application contract may still fail |
| 3xx | Redirection or other response semantics; check exact status, do not follow unknown destinations |
| 401 | Authentication required or invalid credentials under applicable semantics |
| 403 | Request understood but refused; policy/authorization investigation |
| 404 | Resource not found or existence not disclosed |
| 429 | Rate-limit category; inspect policy, do not automatically retry |
| 5xx | Server-side error category, not a diagnosed root cause |

Curl transport exit status, HTTP status and content validation are separate. Without failure-on-HTTP options, curl can exit zero after receiving HTTP 404. `--fail` and `--fail-with-body` change treatment of many HTTP error responses, not the expected exact 200 contract or JSON semantics. A displayed `000` is a diagnostic indicator, not an HTTP server status. Use bounded local requests with curl `-q` first to avoid unintended config, approved proxy policy, fresh output and no real token. `-G --data-urlencode` is useful for query encoding; `--data-binary` preserves supplied request bytes. Read detailed examples in lessons and Lab 03.

### 5.2 Timeouts, retry and downloads (13, 14)

A connect timeout limits the connection phase including relevant resolution/handshakes; total transfer deadline covers the whole transfer. An outer process deadline is separate. A retry multiplies attempts, cost, load and elapsed time. Retry only when semantics and scope permit, and do not retry certificate, credential or authorization failures blindly. The curriculum permits at most one reviewed additional safe GET, never automatic paid inference retries. Inspect request counts, not only the final exit status. A transport failure does not show whether a remote side effect occurred.

Curl timing fields are cumulative elapsed seconds within the request. For a simple new direct HTTPS connection, differences between `time_namelookup`, `time_connect`, `time_appconnect`, `time_starttransfer` and `time_total` can approximate successive intervals. Redirects, proxies, cached resolution, connection reuse and other variations break simple decomposition. First-byte time includes more than server compute; total time includes receiving the body. A single loopback timing is not an inference latency benchmark.

**Illustrative timing example:** connection completes at 0.018 s, TLS at 0.053 s, first byte at 0.091 s, total at 0.105 s. TLS interval after connection = 35 ms; first-byte interval after TLS = 38 ms; body completion interval = 14 ms. These values are synthetic; they do not prove where server computation occurred.

Curl and Wget can retrieve files into private staging. Resume depends on server and client support (HTTP range responses, stable representation and correct offset). An existing partial file does not prove valid resumption; verify stable source and final content. The original mock has no actual range support. Output paths can truncate or overwrite; use unique owned files. Do not follow unapproved redirects; the Wget example uses reviewed `--no-config`, `--max-redirect=0` and bounded timeouts. Compare bytes/size and a trusted SHA-256 manifest before publication; hash equality with a manifest obtained from the same untrusted source does not establish provenance. Preserve the previous valid artifact on failure.

### 5.3 TLS identity and proxy boundaries (15, 16)

HTTPS carries HTTP over a protected transport; this module uses TLS over TCP. TLS negotiates parameters and keys, protects data confidentiality/integrity in transit and authenticates the peer according to trust policy. A server certificate binds names and a public key to a signed assertion; chain validation, time validity, intended usage and hostname verification are separate checks. Trust anchors define acceptable issuers; the client verifies the intended hostname (typically certificate SAN). SNI tells a TLS server which name the client wants; it is not identity verification. For the disposable fixture, trust only the specifically supplied certificate for that experiment and keep normal name checks enabled. An application with mutual TLS has additional client-certificate authentication; not required here.

```text
URL hostname -> SNI / expected name -> server presents certificate chain
             -> client checks approved trust + name + validity
             -> authenticated encrypted channel -> HTTP request/response
```

`openssl s_client` is a diagnostic client; use `-servername`, `-verify_hostname`, `-verify_return_error`, and the fixture's `-CAfile` together with a bounded approved connection. Curl `--resolve` can set a temporary name-to-address mapping while preserving the intended hostname in the URL and TLS check; it is not a resolver-file edit. Do not use `-k`, ignore host mismatch or change global trust stores. A successful TLS connection does not prove application authorization.

A forward proxy changes the communication path; HTTPS commonly uses CONNECT for a tunnel through an HTTP proxy. Proxy variables such as `http_proxy`, `https_proxy`, `ALL_PROXY` and `NO_PROXY` influence some clients, with case and matching behavior depending on implementation. A proxy can resolve the destination instead of the client, so local DNS observations may differ. Never dump proxy values that can contain credentials. The fixture's explicit `--noproxy '*'` is allowed only for the independently approved isolated loopback exercise, not for bypassing organizational policy.

**Revision checkpoint:** explain why curl exit zero, HTTP 200 and TLS verification each answer different questions. Predict the consequences of a wrong hostname, untrusted certificate and HTTP 200 with invalid JSON. Reuse Lab 03 and the cheat sheet rather than inventing a new TLS configuration.

## 6. SC04 — SSH authentication, configuration and remote execution

### 6.1 SSH trust and identity (17, 18, 20)

SSH is a secure remote communication protocol. The client connects to the server's authorized port, negotiates a protected channel and checks server identity; user authentication then establishes an approved account identity. The server host key and user key have different roles. A fingerprint is a compact digest of a key, useful for comparison against an independently trusted value, not an independent source of trust. Initial trust and changes must be checked against a trusted server console or authorized administrator. A key obtained from an unauthenticated network probe (including `ssh-keyscan`) is not independently verified merely because it has a plausible fingerprint.

```text
Client                                  Server
  expected host fingerprint <--------- independently verified host key
  known_hosts                 checks   server identity during SSH exchange
  protected user private key --------> signature proving possession
                                       authorized_keys / account policy
                                       -> permitted user session
```

The private user key stays with its owner; the public key is authorized on the server. Public-key authentication demonstrates possession without sending the private key. A passphrase protects key material at rest; `ssh-agent` can perform signing operations without repeated passphrase entry. An agent socket is itself sensitive. Agent forwarding exposes signing capability to the remote side and is disabled in these exercises. `ssh-add -l` inspects agent identities; `ssh-keygen -lf KEY.pub` displays a fingerprint, not a trust decision. `ssh-copy-id` uses existing authorized access to add a public key; it does not bypass authentication. Check account, expected public key and authorization path; modes such as private directory 700 and private key 600 are typical, but effective ownership and server policy matter. Never put private keys in submissions.

### 6.2 Configuration, precedence and remote command semantics (19, 21, 27)

SSH aliases group connection parameters; they are not DNS records. `HostName`, `User`, `Port`, `IdentityFile`, `IdentitiesOnly`, and `UserKnownHostsFile` select destination, user, credentials and trust record. The first obtained value for most options wins, with command-line options, user and system files considered in precedence order; some options (e.g. IdentityFile) accumulate. Inspect actual settings with `ssh -G` before connecting. `ProxyJump` adds an intermediary path, not an automatic substitute for final host identity verification. Use only approved jump hosts; this topic is awareness rather than an instruction to extend the lab network.

| Configuration | Key distinction |
|---|---|
| Client `~/.ssh/config`, `/etc/ssh/ssh_config` | Connection policy and client defaults |
| Server `/etc/ssh/sshd_config` and applicable includes | Authentication, forwarding and server rules |
| `known_hosts` | Expected server host identities |
| `authorized_keys` or effective configured authorization mechanism | Permitted user public keys, potentially with restrictions |
| Private lab `lab-ssh.conf` | Scope-specific configuration, not an excuse to bypass mandatory system policy |

Using `ssh -F` with an alternate configuration can bypass system-wide client configuration. Use only the approved lab profile and retain all mandatory trust, revocation and security settings. `StrictHostKeyChecking yes` requires prior verified host trust. `IdentitiesOnly yes` narrows offered identities to configured/default identities as applicable, not necessarily exactly one key. Disable agent forwarding and connection sharing for independent tests. A successful reused connection does not prove a fresh key was accepted. Lab 04 revokes its temporary credential: later labs and projects must use a still-authorized key verified by a fresh connection.

Remote execution involves two shell contexts. The local shell can expand variables before the SSH command is sent; the remote command is interpreted on the server. For a fixed remote command, single quotes prevent local expansion: `ssh -F "$SSH_CONFIG" lab-baseline 'id -un'` is a reference to the verified baseline alias, not a runnable command without admission and a bounded wrapper. Avoid interpolating untrusted text; use fixed reviewed commands and pass data through a validated mechanism. Remote shell startup, environment and working directory may differ from the local shell. A remote command normally returns its own exit status through SSH, but 255 can also indicate an SSH error. A local timeout does not guarantee remote processes ended.

Troubleshoot in order: target scope and route; connection; host trust; key selection; user authentication; account restrictions; remote command result. Use scoped `ssh -v` diagnostics only without secrets and do not publish raw verbose output. An unexpected host fingerprint is a stop condition; do not delete trust records or disable host verification just to connect.

**Revision checkpoint:** distinguish host trust from user authorization and explain how you would verify that a replacement key, rather than a cached connection or an alternate key, was used. Reuse Lab 04 and its verified baseline-only profile.

## 7. SC05 — Secure transfer, forwarding and remote sessions

### 7.1 Artifact transfer and recovery (22, 23)

SCP and SFTP provide secure file operations over SSH; current OpenSSH SCP uses SFTP by default (legacy versions or explicit legacy mode differ). SFTP can perform file and directory operations, including supported resume operations. An SFTP partial copy must match the original source for correct resume; do not assume a length proves that. Rsync compares source/destination metadata by default, optionally uses checksum-based selection, and can reconstruct changed files from matching blocks and literal data. Its internal transfer verification is not the same as independent trusted-manifest verification. Both sides need compatible rsync for remote operation.

| Mechanism | Main benefit | Important limit |
|---|---|---|
| SCP | Simple one-off copy | No general partial-resume workflow; direction and path must be reviewed |
| SFTP | File-operation and batch interface | Partial resume assumes matching source/retained bytes |
| Rsync over SSH | Repeatable incremental synchronization | Dry run previews, not actual success; quick check can miss equal-size/equal-mtime changes |
| SHA-256 manifest | Expected-content verification | Requires trusted provenance and validated file inventory |

A trailing slash on an rsync directory source changes directory-versus-contents semantics. Archive mode preserves selected attributes (not all metadata by default), and receiver privileges/filesystem support matter. `--dry-run` with `--itemize-changes` previews selection; `--checksum` adds content inspection for selection; `--partial-dir=.rsync-partial` can preserve data for future reconstruction. Local whole-file mode may skip delta reuse; Lab 05 uses `--no-whole-file` for its local experiment. Record actual matched and literal data, not inferred restart offsets. `--bwlimit=512` in the reviewed rsync implementation is a target in KiB/s; consult installed manual. Avoid `--delete`, `--inplace` and unreviewed destination changes in this module.

```text
trusted immutable source + expected manifest
  -> reviewed dry run -> private staging -> transfer outcome
       failure -> retain approved partial data -> inspect receiver quiescence
               -> revalidate source -> at most one reviewed recovery
  -> independently verify exact inventory + types + size + SHA-256 + metadata
  -> publish approved version, preserve previous valid version
```

Reject absolute/traversal paths, unexpected entries, symlinks and unapproved types before using a manifest; treat source and staging as protected. A checksum proves agreement with the expected bytes, not semantic validity or source authenticity by itself. Validate data contracts separately (record count/schema/content where defined). A same-filesystem directory rename can provide atomic visibility of a new name but may replace certain destinations; it does not guarantee crash durability or concurrent no-overwrite. Project 02 uses a fresh version destination and exclusive writer assumption. Do not overwrite published artifacts during incremental replay. A backup is valuable only if recovery can be verified. Partial retention without verified reuse is not evidence of delta recovery; a documented restart is distinct from resume.

### 7.2 SSH forwarding and private services (24, 25)

Local forwarding opens a client-side listening endpoint and relays through SSH to a destination as seen from the server. In the lab the client listener binds `127.0.0.1`, the destination is server loopback, and only a reviewed service port is allowed. The server-side endpoint is relative to the SSH server's network context, not the client's loopback. Remote forwarding listens on the server side and connects through the client context; dynamic forwarding provides a SOCKS interface. Remote/dynamic are conceptual only; no public listener or policy bypass is authorized.

```text
Client VM                                      Server VM
127.0.0.1:LOCALPORT [SSH local listener]
         -> encrypted SSH transport ----------> SSH daemon
                                                -> 127.0.0.1:SERVERPORT
                                                   owned mock or approved service
```

The Lab 04 baseline profile uses `ClearAllForwardings yes`, which removes local, remote and dynamic forwardings, including command-line specifications. Lab 06 uses a separate approved forwarding profile (`ClearAllForwardings no` with no unrelated forwardings), strict host trust, explicit loopback binding, no agent forwarding and no reused connection. Server-side forwarding policy must also authorize the destination. `ExitOnForwardFailure yes` addresses setup failure; it does not guarantee the ultimate destination is listening or healthy. Inspect local listener, remote target, actual request, negative peer and teardown separately. A real Jupyter server needs its own authentication and application security even through an SSH tunnel; the mock is not a real notebook.

### 7.3 Persistent terminal sessions and job recovery (26)

A tmux server maintains sessions containing windows and panes. A tmux client attaches to the server; detaching removes the interactive client without normally terminating the session. SSH disconnection can leave tmux running, subject to host policy, system failure and logout behavior. The program inside a pane is not the session itself. Reattach to the actual existing server/session/pane identity (not just a reused name), verify job state and actual exit status, and avoid duplicate launch. Use the lab's private socket and unique attempt directories. Do not stop a whole tmux server or another user's session.

A progress log is an observation, not necessarily a durable checkpoint. A completed five-step synthetic loop needs all steps and a final success record. Missing final status means unknown; a live session may contain a failed job. A timeout status and evidence of actual termination must be distinguished. On host reboot, OOM termination or filesystem failure, tmux does not supply durable workload recovery. Restart only from a verified compatible checkpoint with known input/model/code state; ensure idempotent output handling and exclusive ownership. No real training or checkpoint restore is required here.

**Revision checkpoint:** draw the boundary between SSH connection, tmux session, job process and durable artifacts. Explain why a local forwarding listener and a completed rsync process each need separate functional tests. Reuse Labs 05–07; keep old valid outputs and never retry an uncertain remote workload blindly.

## 8. SC06 — Firewalls and remote access hardening

### 8.1 Filtering and configuration ownership (28, 37)

A firewall enforces a network policy by inspecting packet/flow properties and applying actions. Incoming local traffic, outgoing local traffic and forwarded traffic traverse different paths. Stateful filtering uses connection-tracking information to distinguish traffic such as NEW and ESTABLISHED; it does not inspect or authorize arbitrary application semantics. Stateless rules evaluate packet properties independently. A deny may drop traffic silently or reject it with a response; that distinction can affect observed timeout/refusal. A firewall is not a replacement for host identity, user authorization, filesystem permissions or TLS.

```text
packet arrives -> routing decision -> local input -> local service
                               \--> forward path -> other interface
local process -> output path -> selected interface
(each relevant path may have filtering; exact hooks and chains vary)
```

| Tool | Role | Important concept |
|---|---|---|
| UFW | Higher-level firewall management | Policy/rule inspection, ordering and persistent management |
| firewalld | Zone/policy-based firewall management | Active zones; runtime vs permanent configuration |
| nftables | Linux packet-filtering rule framework | Tables, base chains, hooks, priorities, rules and policy |

Identify the actual manager and packet path, not simply whether a tool is installed. Do not mix managers or edit their generated rules directly. `ufw status verbose`, `firewall-cmd --get-active-zones`, `nft list ruleset` are privileged inspection references for the admitted VM only; output may include sensitive infrastructure data. Runtime and saved policy can diverge. First-match behavior depends on the relevant chain/control flow; do not assume all managers or chains apply rules identically. A shown rule or successful syntax check does not establish actual enforcement. Additional host, hypervisor, NAT and external security controls can affect observed access. IPv4 and IPv6 both require scope review.

### 8.2 Security and recovery (36, 37)

Defense in depth means independent controls: verified host identity, approved user account, least privilege, key-based authentication, restricted binds, narrow network policy, software maintenance and scoped audit evidence. Reduce exposure without sacrificing recoverability. A credential inventory records role, owner, purpose, status and review date; distinguish user-key rotation from server host-key rotation. A new authorized user key must be tested in a fresh connection before precisely revoking the old project authorization. Verify old-key rejection and replacement success; an agent removal alone is not server-side revocation. Host key rotation needs independent distribution/verification of the new host identity. If credentials leak, stop, notify the owner and follow authorized containment/revocation procedures; don't retain secrets in evidence.

For any privileged change: Tier C disposable isolated VM, independent local/hypervisor console, working recovery access, specific backup/snapshot, baseline observations, one reviewed change, syntax/effective policy checks, independent fresh access test, positive and negative data-plane checks, rollback and restored-baseline validation. Do not disable firewall or weaken SSH/TLS verification to troubleshoot. Preserve management access while testing a narrow service rule. Use a separate approved test service bound to the private NIC; the shared API mock remains loopback-only. Verify rule restoration while the test service is still healthy; a stopped listener cannot prove a deny rule works. Restore exact original configuration, not an assumed default or blanket flush. Lesson 37 owns actual procedures; these notes provide no mutation recipe.

**Revision checkpoint:** explain why a source-scoped allow rule, a running listener and authenticated SSH do not independently prove the intended access matrix. Identify the recovery step before a reviewed change. Reuse Project 01 and lesson 37; all safety gates remain mandatory.

## 9. SC07 — Packet capture, performance and namespaces

### 9.1 Packet observation and TCP reliability (30, 31)

A capture records observations available at one interface and time, subject to capture privileges, filter, snapshot length, packet drops and offload behavior. tcpdump uses libpcap capture filters; `-i` selects interface, `-nn` avoids address/port-name conversion, `-c` limits captured packet count, `-s` selects retained bytes, `-w` writes capture and `-r` reads an existing capture. These options describe observation, not authorization. Capture only owned synthetic traffic on admitted disposable VMs; no broad interfaces, public Wi-Fi, payload dumps or sensitive packets. Use a specific approved port/address filter and both count and wall-time caps. A small snapshot length can still retain payload. Pcap is private evidence; submit sanitized summaries, not raw captures.

TCP sequence numbers track bytes in the stream; acknowledgments generally identify the next expected byte, and selective acknowledgment can describe noncontiguous received blocks. SYN and FIN consume sequence space. Repeated sequence ranges may indicate retransmission; ACK behavior, timing, reordering, capture duplicates, offloads and missing vantage points complicate diagnosis. Retransmission can follow loss or suspected loss, not automatically congestion. Distinguish network loss from packets dropped by the capture mechanism and from unobserved packets due to filter/sampling. A capture ending before FIN is not proof of abnormal termination. UDP has no TCP sequence/ACK mechanism; application or test-specific counts are needed for loss analysis.

### 9.2 Metrics, units and calculations (31, 32)

| Metric | Meaning and unit |
|---|---|
| One-way latency | Time to deliver in one direction; meaningful clock synchronization required for timestamp comparison |
| RTT | Round-trip elapsed time, often ms |
| Delay variation / jitter | Variation in delay using a specified estimator; range alone is not a standardized jitter metric |
| Bandwidth | Capacity or configured rate in a stated context |
| Throughput | Delivered amount per unit time at specified measurement layer |
| Goodput | Useful application payload per unit time |
| Packet loss | Missing packets relative to defined transmitted/expected count |
| Retransmissions | Repeated TCP transmissions; count not a direct packet-loss fraction |

Use decimal b/s for network rates, binary KiB/MiB for sizes when specified. One byte = 8 bits, 1 KiB = 1024 bytes, 1 MiB = 1,048,576 bytes, 1 Mbit/s = 1,000,000 bit/s. Specify direction, observation point, duration and whether sender or receiver data is used.

| Calculation | Formula |
|---|---|
| Mean RTT | Sum of valid RTT samples / number of samples |
| RTT sample range | Maximum − minimum |
| Packet loss percentage | (sent − received unique expected packets) / sent × 100; sent must be positive |
| Throughput (Mbit/s) | Delivered bytes × 8 / seconds / 1,000,000 |
| Ideal transfer duration | Bytes × 8 / useful rate in bit/s |
| Bandwidth-delay product (bytes) | Rate in bit/s × RTT in seconds / 8 |
| Relative change | (new − baseline) / baseline × 100; baseline must be nonzero |
| Classic pcap maximum bytes | 24 + N × (16 + snaplen); assumes classic format and each retained packet at most snaplen |

**Worked theoretical revision examples (distinct from independent drill answers):**

- RTT samples 7, 9, 14 ms: mean 10 ms; range 7 ms. With 50 transmitted packets and 48 distinct expected replies, loss = 4%. If the probe never sent packets or counts are unknown, the calculation is unavailable.
- 750,000 useful bytes delivered in 3 s: 2.0 Mbit/s. At 4 Mbit/s and RTT 25 ms, bandwidth-delay product = 12,500 bytes. BDP gives a scale for in-flight data, not actual congestion window or a tuning instruction.
- A 2 MiB binary at ideal useful 256 KiB/s needs 8 seconds, excluding protocol, connection, checksum and disk overhead.
- A classic pcap with eight records retained to at most 80 bytes has an upper bound of 792 bytes (24 + 8 × 96). This is a calculation, not actual capture evidence.

### 9.3 Bounded measurement and comparison (32)

iperf3 uses a client/server test, with a TCP control connection even for UDP traffic. TCP reports transfer/rate and sender retransmission information when available; UDP reports offered/received rate, loss and jitter with direction and implementation caveats. Receiver and sender figures are not interchangeable. Use single-stream, private authorized endpoints, one-off server with explicit bind, five-second trials at TCP target 5 Mbit/s or UDP target 2 Mbit/s. The rate is a pacing/target setting, not an instantaneous network wire-rate ceiling. Reverse mode reverses data direction, not the ownership and authorization requirements. No public test server or saturation test.

For five seconds the theoretical target data is 3,125,000 bytes (TCP) or 1,250,000 bytes (UDP), not a measured payload volume. Compare repeated matched trials with identical endpoint, protocol, direction, offered rate, duration and stream count. Control CPU, disk, virtualization and capture overhead; record versions and limitations. The goal is to characterize a bounded workload, not establish link capacity. Capture separately from the baseline performance test. Netem can simulate delay/loss/reordering through queueing discipline, but Lab 08 requires simulated impairment comparison rather than learner-executed qdisc mutation. `tc qdisc show dev lo` is read-only; dynamic counters differ from structural configuration. Do not delete a qdisc to guess at restoration.

### 9.4 Namespaces and container networking (33)

Linux network namespaces isolate networking resources, including interfaces, routes, addresses, ports/sockets and firewall state. Each has its own loopback context. A veth pair connects two virtual interfaces, commonly across namespaces; a bridge forwards frames between attached ports. Routing connects IP networks, NAT changes address/port information where configured, and port publishing can expose container services to host interfaces. None of these automatically creates a comprehensive security boundary. Namespace-specific DNS or resolver files and container runtime rules can change the path. Inspect the actual vantage point; `ip netns list` lists named namespaces, not every namespace in existence. `readlink /proc/self/ns/net` identifies the current namespace reference; output is not proof of the whole topology. Optional namespace creation is permitted only in lesson 33's disposable VM branch; no changes in the primary host or shared container.

```text
Host namespace: host interfaces / route / firewall / optional published port
                     |
               bridge or routed path (runtime-dependent)
                     |
              host veth <-> container veth
                        container namespace: own lo / address / routes / sockets
```

**Revision checkpoint:** compare a capture loss counter with a UDP loss report and a TCP retransmission count. Explain how measuring from the wrong namespace can make a service appear absent. Reuse Lab 08 for actual permitted measurements; treat missing tools and privileges as pending evidence.

## 10. SC08 — API and remote service diagnostics

### 10.1 Application contract (34)

Liveness means the service can respond under a defined test; readiness means it can serve intended traffic under the required contract. Availability is an observation over a period, and correctness requires relevant functional evidence. Process existence, listening socket, transport, TLS, HTTP status and JSON semantics are distinct gates. For the module's original mock, accept only a successful curl transfer, exact HTTP 200, and a body containing exactly one JSON object with `.status == "ok"` and `.request_id` of string type. String type permits an empty string under the minimum predicate; correlation is a separate stricter nonempty identifier check. Additional fields are not prohibited by the minimum contract.

The following is a **parser-only worked demonstration**, using synthetic data and no networking. It checks the JSON part, not HTTP status or transfer exit. It intentionally uses a new request ID rather than the mock's fixed ID. The bounded `-s` slurp makes it possible to validate the number of JSON values before applying semantics; `-e` maps the final truth value to an exit result. In a real lab, validate the entire small fresh response file and the other contract gates independently.

```bash
printf '%s\n' '{"status":"ok","request_id":"revision-01"}' |
    jq -es 'length == 1 and (.[0] | if type == "object" then .status == "ok" and (.request_id | type == "string") else false end)'
```

Expected parser output is `true` and exit 0. If the same predicate receives empty input, multiple JSON documents, an invalid structure/type, or degraded status, it must not accept; malformed input can have a distinct parse exit. Do not use parser success alone as a health verdict. Check actual curl result, exact HTTP status, body freshness and bounded size, JSON gate and any stronger functional contract. Do not publish an unverified result or overwrite a previous good record. Capture exit statuses immediately, not after an unrelated command or a pipeline that masks failure.

The original mock returns fixed `lab-01` for its health response and suppresses request logging. Its 401, 429 and 500 categories are synthetic, not real authentication, quota enforcement or model behavior. Lesson 35 supplies a separate instrumented logging fixture; Project 03 adds supplementary 403 and multi-document cases. Do not claim the original fixture supports all these cases or provides actual correlated logs. Use no real tokens or paid inference calls.

### 10.2 Remote service state and log correlation (35)

Observe client side and server side separately. Client: authorized target/name, selected route, transport test, verified TLS, HTTP response/semantics and timing. Server: verified SSH transport and host, interface and route, relevant listener/owner, service manager if applicable, and server-local functional test. `systemctl status` or `systemctl is-active` refers to manager state, not necessarily readiness; a unit can be active with no listener or a broken application. Non-systemd environments use approved foreground fixture/process evidence. Do not assume systemd is running because the binary exists. Use scoped `journalctl -u lab-demo.service --since '-5 min' --no-pager -n 30 --utc` only for the actual approved unit (or corresponding user unit) and authorized journal access; the relative window is an illustrative reference, use explicit UTC bounds for reproducibility where appropriate.

A request ID plus compatible endpoint/status/time window supports correlation. Clock skew, duplicate identifiers, buffered writes, sampling, filtering, log rotation and missing permissions affect interpretation. Matching identifiers do not establish causation or complete chronology. Preserve run provenance and UTC; reject mismatched IDs/status, mark missing or ambiguous matches inconclusive. The synthetic logging fixture gives bounded request-specific events; keep those separate from real journal observations. Collect selected redacted metadata only, not credentials, request bodies, prompts, full logs, or raw network traces. Transfer diagnostic records using verified SSH, private staging and trusted checksum verification.

| Observation | Next question (not a guaranteed cause) |
|---|---|
| Name resolution fails | Which approved resolver path and name were used? |
| Route unsuitable | Is the actual network context or intended route correct? |
| Transport refused/timed out | Is the service listening in the right namespace, and what do path and policy observations show? |
| TLS trust/name failure | Does independent identity and approved trust match? Stop before bypass. |
| HTTP 401/403/429 | Which approved identity, authorization or limit category is evidenced? |
| HTTP 500 | What scoped correlated application evidence exists? |
| HTTP 200 with bad content | Did the application violate its health/representation contract? |
| Server-local check succeeds, client fails | Is the difference due to bind, path, policy, proxy or trust context? |
| No matching log | Is the observation window/source correct, or is evidence incomplete? |

**Revision checkpoint:** explain the smallest verification for each layer and what a successful result cannot establish. Describe a safe escalation when a required server-side observation is unavailable. Reuse Projects 01–03 and the [integrated acceptance criteria](Projects/project-acceptance-criteria.md).

## 11. Safety, reliability and engineering trade-offs

Use the module's admitted environments: Tier A ordinary-user local observations and owned loopback fixtures; Tier B authorized isolated VMs for remote tests; Tier C separately authorized privileged operations in disposable VMs with independent console, snapshot and specific backup. A simulated case supports conceptual reasoning only. Example topology is client 192.168.56.10/24, server .20, optional authorized test peer .30; use actual approved inventory, never presume the example addresses are yours. No real LAN bridge, public ingress, public targets, production credentials or cloud spend. WSL2, containers, different distributions and limited capabilities may change results. A missing command or permission is a blocker, not permission to install software on an unmanaged host or grant capabilities.

| Shared resource contract | Bound in this curriculum |
|---|---|
| Active requests | Sequential, up to 10 per scenario; one reviewed additional safe GET retry at most |
| HTTP connection / normal transfer | 2 s / 4 s, body at most 4 KiB; use fresh private output |
| Synthetic fixture | Typically 180 s per admitted phase, explicit owner and cleanup |
| Transfer | Artifact at most 4 MiB, reviewed rsync rate target 512 KiB/s, normal deadline 30 s plus grace |
| SSH | 3 s connection timeout in the verified profile; bounded foreground tunnel 120 s plus grace |
| Synthetic job | Five numbered four-second steps, actual outcome required |
| Logs | 30 selected records; 16 KiB synthetic processing input in the project |
| Capture | 12 packets, snaplen 96 bytes, 10 s deadline plus grace |
| Performance | One stream, TCP 5 Mbit/s or UDP 2 Mbit/s target for 5 s |

These bounds are instructional resource controls, not hard real-time guarantees or production defaults. Privileged inspection/capture and any configuration changes require their own admission. Use fresh caller-owned private directories with mode 700, `umask 077`, verified paths and no overwrite of evidence. Keep private keys, tokens, usernames, real topology, raw captures, prompt payloads, command history and full logs out of portfolio notes. If handling sensitive private evidence is explicitly authorized, store it separately under the owner's policy. Do not publish full config files or secret-bearing environment output. Record relevant redacted observations and exact scope/version. After tests, terminate only owned tasks, remove only approved scratch files, revoke temporary credentials through verified replacement/recovery procedures, and verify restored access and configuration. A local deadline is not proof of remote termination.

| Engineering decision | Benefit | Cost / risk | Verification |
|---|---|---|---|
| Loopback-only binding | Minimize direct exposure | Remote users need approved access path | Check bind context, positive local and negative peer test |
| Strict SSH/TLS trust | Prevent mistaken/impersonated identity | Trust onboarding and rotation require coordination | Independent fingerprint/certificate name checks |
| Bounded retries | Recover from selected transient faults | Extra traffic/cost; possible duplicate effects | Log actual attempts, scope and outcome |
| Checksum-based rsync selection | Detect changed content despite equal metadata | More disk/CPU I/O | Compare actual transfer stats and trusted full digests |
| Private staging + version publication | Avoid exposing incomplete files | Temporary storage and coordination | Exact set/type/digest checks; preserve previous version |
| tmux | Reattach to interactive session | Not a durable scheduler/checkpoint mechanism | Verify session identity, job status and artifacts |
| Narrow firewall change | Reduce attack surface | Misconfiguration can lock out operators | Independent console, live allow/deny and restoration |
| Packet capture | Precise protocol clues at selected vantage | Privacy, overhead, visibility limitations | Filter and caps, corroborate with other evidence |
| Small capped performance trial | Low-cost repeatable baseline | Not maximum capacity or production SLA | Matched conditions and receiver-side metrics |
| Local mock vs remote VM | Cheap deterministic experiments | Cannot reproduce remote trust/policy and actual provider behavior | Label actual local vs remote vs simulated evidence |

## 12. Cross-topic revision and readiness checkpoints

The following table is a revision map, not a solution key to the separate drill bank. Use it after an independent attempt and consult the lesson or local manual for exact syntax. Observe the safety classification in the [command cheat sheet](command-cheat-sheet.md). Do not paste placeholders or run all commands in order. Active operations need independently inventoried endpoints and deadlines.

| Conceptual relationship | Useful command family | Distinction to explain in your own words |
|---|---|---|
| Interface → address → route → next hop | `ip -br link`, `ip -br addr`, `ip route get`, `ip neigh show` | Configuration is not delivery |
| Name → resolver → address | `getent`, `dig`, `host`, `nslookup` | System lookup is not the same as direct DNS |
| Probe → reply → path clue | `ping`, `traceroute`, `tracepath`, `mtr` | No reply is not an established outage |
| Saved profile → current network | `nmcli device status`, `nmcli connection show --active` | Profile is not necessarily active kernel state |
| Listener → connection → process | `ss`, `lsof`, `ps`, scoped `nc` | Open port is not application health |
| Request → status → content | `curl`, `jq` | Transfer success is not HTTP/JSON success |
| Download → staged file → digest | `wget`, `curl`, `sha256sum`, `cmp` | Byte count is not integrity or provenance |
| Certificate → trust → name | `openssl s_client`, curl verified HTTPS | SNI is not authentication |
| Host trust → user key → remote command | `ssh -G`, `ssh-keygen -lf`, `ssh-add -l`, verified `ssh` | Host authentication is distinct from user authorization |
| Transfer → recovered content → publication | `scp`, `sftp`, `rsync`, `sha256sum` | Dry run/partial data is not successful recovery |
| Forwarding listener → ultimate destination | SSH `-L`, `ss`, bounded curl | Tunnel setup is not destination health |
| Session → pane → process → checkpoint | private-socket `tmux`, scoped process/log inspection | Session persistence is not job success |
| Effective policy → actual traffic → restored access | admitted `ufw`, `firewall-cmd`, `nft` inspection | Listed rule is not enforcement |
| Capture → protocol observation → matched metrics | admitted `tcpdump`, `ss -ti`, `iperf3`, `tc qdisc show` | Captured sequence or bitrate is not root cause/capacity |
| Namespace → bind/route → reachability | `readlink /proc/self/ns/net`, `ip netns list` | Host and container loopback are not interchangeable |
| Client request → service state → scoped event | verified `ssh`, `systemctl`, `journalctl`, `jq` | Active unit or matching log is not full readiness/causation |

### Integrated revision checkpoints

| Checkpoint | Demonstrate before progressing |
|---|---|
| After SC01–02 | Calculate fresh CIDR examples, reason about route and resolver, identify an owned listener and explain TCP/UDP differences. Revisit Labs 01–02. |
| After SC03 | Explain exact HTTP health/status, safe retry and strict TLS checks, verify a staged download. Revisit Lab 03. |
| After SC04–05 | Independently explain trusted host and user credentials, transfer/recovery, local forwarding and terminal versus job state. Revisit Labs 04–07. |
| After SC06 | Explain authorization, effective policy, narrow change plan, rollback and credential lifecycle. Never execute a change to satisfy recall alone. |
| After SC07–08 | Calculate rate/loss/RTT with explicit units; explain capture limits, namespace scope and layered service diagnostics. Revisit Lab 08. |
| Before Projects 01–03 | Review all lab evidence, identify pending remote gates, preserve trusted credentials and verify project-specific fixture contracts. |
| Before module exit | Attempt the independent drills, practice questions and mastery assessment; use the proposed roadmap thresholds and mandatory safety/practical gates. |

No new scoring policy is introduced. The module README and project acceptance criteria retain the proposed 80% closed-notes knowledge threshold and 80/100 per-project rubric with all mandatory gates and safety requirements. Use [practice questions](practice-questions.md) for formative review, not as substitute for practical evidence. Target identified gaps with earlier lessons, not with unrelated advanced topics. Then proceed only when the module's actual readiness requirements are satisfied to Linux Performance Monitoring and Troubleshooting, followed by Integrated Capstone and Linux Readiness.

## 13. Personal lesson and laboratory learning records

Keep one entry per lesson and lab using the index below. Copy the blank entry template for each ID into your private learner-owned notes; keep sanitized revision summaries here if desired. Do not pre-fill observed results or pass statuses. Each entry may link to a private, explicitly authorized evidence record instead of duplicating raw data. Record both the original attempt and corrected attempt, including limitations; review after each subcategory and before project/assessment. Use conceptual alternatives when blocked, but leave practical gates pending. A source URL or installed manual and exact tool version belongs in your personal entry; do not disclose private identifiers.

### Reusable entry template (blank)

```text
Entry ID / lesson or lab:
Attempt number and date/time (UTC):
Prerequisite or upstream gap to revisit:
Source URL or installed manual / version:
Environment, authorized scope, tool version, evidence kind:
Concept in my own words (what, why, mechanism, when):
Diagram, algorithm or calculation (with assumptions/units):
Command or approved method (redacted):
Expected behavior and exit status:
Actual observation and exit status (redacted, or pending):
What surprised me / competing explanation:
Controlled negative test and expected observation:
Actual negative-test result or reason blocked:
Independent verification / reviewer evidence reference:
Common mistake / correction / revised attempt:
Performance: units, direction, duration, conditions; theoretical vs measured:
Security: scope, independent trust basis, backup/recovery and stop conditions:
Cleanup/restoration verification:
Remaining uncertainty, tool unavailability and conceptual alternative:
Next gate, review date and status (not assessed / pending / reviewed):
```

### Lesson and lab index

All entries are deliberately unassessed. Each file is linked at its original path, in curriculum order. The status is a personal learning record, not curriculum generation or freeze status.

| Entry | Source lesson / lab | My review date (UTC) | Evidence / gap reference | Status |
|---|---|---|---|---|
| L01 | [network interfaces ip addresses subnets and loopback](SC01-Network-Interfaces-Routing-DNS-and-Configuration/01-network-interfaces-ip-addresses-subnets-and-loopback.md) | — | — | Not assessed |
| L02 | [ip addr link route and neighbor](SC01-Network-Interfaces-Routing-DNS-and-Configuration/02-ip-addr-link-route-and-neighbor.md) | — | — | Not assessed |
| L03 | [hostname hosts resolv conf and nss resolution](SC01-Network-Interfaces-Routing-DNS-and-Configuration/03-hostname-hosts-resolv-conf-and-nss-resolution.md) | — | — | Not assessed |
| L04 | [ping and icmp connectivity limitations](SC01-Network-Interfaces-Routing-DNS-and-Configuration/04-ping-and-icmp-connectivity-limitations.md) | — | — | Not assessed |
| L05 | [ip route get default gateway and routing diagnosis](SC01-Network-Interfaces-Routing-DNS-and-Configuration/05-ip-route-get-default-gateway-and-routing-diagnosis.md) | — | — | Not assessed |
| L06 | [traceroute tracepath and mtr](SC01-Network-Interfaces-Routing-DNS-and-Configuration/06-traceroute-tracepath-and-mtr.md) | — | — | Not assessed |
| L07 | [getent hosts dig host and nslookup](SC01-Network-Interfaces-Routing-DNS-and-Configuration/07-getent-hosts-dig-host-and-nslookup.md) | — | — | Not assessed |
| L29 | [networkmanager nmcli and network configuration awareness](SC01-Network-Interfaces-Routing-DNS-and-Configuration/29-networkmanager-nmcli-and-network-configuration-awareness.md) | — | — | Not assessed |
| L08 | [ss listening sockets connections and port inspection](SC02-Sockets-Ports-and-Connectivity-Testing/08-ss-listening-sockets-connections-and-port-inspection.md) | — | — | Not assessed |
| L09 | [lsof network sockets and process ownership](SC02-Sockets-Ports-and-Connectivity-Testing/09-lsof-network-sockets-and-process-ownership.md) | — | — | Not assessed |
| L10 | [netcat nc tcp udp and local port testing](SC02-Sockets-Ports-and-Connectivity-Testing/10-netcat-nc-tcp-udp-and-local-port-testing.md) | — | — | Not assessed |
| L11 | [curl http methods headers and response codes](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/11-curl-http-methods-headers-and-response-codes.md) | — | — | Not assessed |
| L12 | [curl query parameters json body and file downloads](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/12-curl-query-parameters-json-body-and-file-downloads.md) | — | — | Not assessed |
| L13 | [curl timeouts retries timing and safe credential handling](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/13-curl-timeouts-retries-timing-and-safe-credential-handling.md) | — | — | Not assessed |
| L14 | [wget downloads resume and integrity verification](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/14-wget-downloads-resume-and-integrity-verification.md) | — | — | Not assessed |
| L15 | [http https tls certificates and openssl s client](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/15-http-https-tls-certificates-and-openssl-s-client.md) | — | — | Not assessed |
| L16 | [proxy environment variables and no proxy](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/16-proxy-environment-variables-and-no-proxy.md) | — | — | Not assessed |
| L17 | [ssh client server host keys and known hosts](SC04-SSH-Authentication-Configuration-and-Remote-Execution/17-ssh-client-server-host-keys-and-known-hosts.md) | — | — | Not assessed |
| L18 | [ssh keygen key pairs passphrases and ssh agent](SC04-SSH-Authentication-Configuration-and-Remote-Execution/18-ssh-keygen-key-pairs-passphrases-and-ssh-agent.md) | — | — | Not assessed |
| L19 | [ssh config host aliases identities and jump hosts](SC04-SSH-Authentication-Configuration-and-Remote-Execution/19-ssh-config-host-aliases-identities-and-jump-hosts.md) | — | — | Not assessed |
| L20 | [ssh copy id authorized keys and access verification](SC04-SSH-Authentication-Configuration-and-Remote-Execution/20-ssh-copy-id-authorized-keys-and-access-verification.md) | — | — | Not assessed |
| L21 | [remote command execution and quoting](SC04-SSH-Authentication-Configuration-and-Remote-Execution/21-remote-command-execution-and-quoting.md) | — | — | Not assessed |
| L27 | [ssh connectivity authentication and verbose debugging](SC04-SSH-Authentication-Configuration-and-Remote-Execution/27-ssh-connectivity-authentication-and-verbose-debugging.md) | — | — | Not assessed |
| L22 | [scp and sftp secure file transfer](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/22-scp-and-sftp-secure-file-transfer.md) | — | — | Not assessed |
| L23 | [rsync over ssh incremental transfer and resume](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/23-rsync-over-ssh-incremental-transfer-and-resume.md) | — | — | Not assessed |
| L24 | [ssh local port forwarding and remote jupyter access](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/24-ssh-local-port-forwarding-and-remote-jupyter-access.md) | — | — | Not assessed |
| L25 | [ssh remote and dynamic forwarding awareness](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/25-ssh-remote-and-dynamic-forwarding-awareness.md) | — | — | Not assessed |
| L26 | [remote tmux and long running training jobs](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/26-remote-tmux-and-long-running-training-jobs.md) | — | — | Not assessed |
| L28 | [firewall basics ufw firewalld and nftables awareness](SC06-Firewalls-and-Remote-Access-Hardening/28-firewall-basics-ufw-firewalld-and-nftables-awareness.md) | — | — | Not assessed |
| L36 | [secure server access hardening and key rotation awareness](SC06-Firewalls-and-Remote-Access-Hardening/36-secure-server-access-hardening-and-key-rotation-awareness.md) | — | — | Not assessed |
| L37 | [basic firewall rule configuration and verification](SC06-Firewalls-and-Remote-Access-Hardening/37-basic-firewall-rule-configuration-and-verification.md) | — | — | Not assessed |
| L30 | [network capture with tcpdump on authorized lab interfaces](SC07-Network-Capture-Performance-and-Container-Networking/30-network-capture-with-tcpdump-on-authorized-lab-interfaces.md) | — | — | Not assessed |
| L31 | [tcp retransmissions latency throughput and packet loss](SC07-Network-Capture-Performance-and-Container-Networking/31-tcp-retransmissions-latency-throughput-and-packet-loss.md) | — | — | Not assessed |
| L32 | [iperf3 bandwidth testing on authorized lab hosts](SC07-Network-Capture-Performance-and-Container-Networking/32-iperf3-bandwidth-testing-on-authorized-lab-hosts.md) | — | — | Not assessed |
| L33 | [network namespaces and container networking awareness](SC07-Network-Capture-Performance-and-Container-Networking/33-network-namespaces-and-container-networking-awareness.md) | — | — | Not assessed |
| L34 | [api endpoint health checks with curl and jq](SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md) | — | — | Not assessed |
| L35 | [remote service health checks and log collection](SC08-API-and-Remote-Service-Health-Diagnostics/35-remote-service-health-checks-and-log-collection.md) | — | — | Not assessed |
| LAB01 | [interface route and dns diagnosis](Labs/01-interface-route-and-dns-diagnosis.md) | — | — | Not assessed |
| LAB02 | [localhost port and http endpoint testing](Labs/02-localhost-port-and-http-endpoint-testing.md) | — | — | Not assessed |
| LAB03 | [http status headers timing and tls inspection](Labs/03-http-status-headers-timing-and-tls-inspection.md) | — | — | Not assessed |
| LAB04 | [ssh key and host verification in local vms](Labs/04-ssh-key-and-host-verification-in-local-vms.md) | — | — | Not assessed |
| LAB05 | [scp sftp and rsync transfer with checksum verification](Labs/05-scp-sftp-and-rsync-transfer-with-checksum-verification.md) | — | — | Not assessed |
| LAB06 | [ssh tunnel to private local demo service](Labs/06-ssh-tunnel-to-private-local-demo-service.md) | — | — | Not assessed |
| LAB07 | [remote session reconnection and job recovery](Labs/07-remote-session-reconnection-and-job-recovery.md) | — | — | Not assessed |
| LAB08 | [controlled network latency and packet capture lab](Labs/08-controlled-network-latency-and-packet-capture-lab.md) | — | — | Not assessed |

### Cross-file engineering handoff

- [secure remote linux engineering workstation](Projects/01-secure-remote-linux-engineering-workstation.md) — reuse your verified lesson/lab evidence; independently perform the project requirements.
- [resumable dataset and model artifact transfer workflow](Projects/02-resumable-dataset-and-model-artifact-transfer-workflow.md) — reuse your verified lesson/lab evidence; independently perform the project requirements.
- [ai api connectivity and remote service diagnostics runbook](Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md) — reuse your verified lesson/lab evidence; independently perform the project requirements.

Review this index against the [module completion register](README.md) after each subcategory. No missing, simulated or unreviewed observation should be marked as a practical pass.
