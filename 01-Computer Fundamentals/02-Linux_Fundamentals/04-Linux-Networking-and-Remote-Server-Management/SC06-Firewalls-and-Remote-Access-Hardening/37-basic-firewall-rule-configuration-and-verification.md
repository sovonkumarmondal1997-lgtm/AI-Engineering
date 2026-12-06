# 37 — Basic firewall rule configuration and verification

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC06-Firewalls-and-Remote-Access-Hardening/`  
**Scheduled file:** 31/57 (original lesson number 37)  
**Study estimate:** 2–3 hours, excluding VM provisioning and remediation.

## 1. Purpose and learning outcomes

Imagine a remote Linux workstation used by an AI engineer. SSH must remain available from the authorized management client, a temporary demonstration API must be reachable only from one approved peer, and every other peer must remain unable to reach that API. The administrator needs to establish that this is true, not merely report that a firewall command succeeded.

This lesson turns the firewall inspection and secure-access principles of lessons 28 and 36 into a controlled administrative change. You will learn to:

- Translate an access requirement into precise direction, interface, address family, source, destination, protocol, port and connection-state criteria.
- Predict how rule order, default policies and other filtering mechanisms affect a packet.
- Make one narrowly scoped change with UFW **or** firewalld in a recoverable, authorized laboratory, and independently verify its behavior.
- Explain nftables rule construction, placement, validation, handle-based removal and persistence at awareness level.
- Distinguish saved configuration, effective kernel policy, transport reachability and correct application behavior.
- Preserve management access; verify positive and negative cases; restore the baseline and document actual evidence.

**Scope:** foundational host firewall administration, not an enterprise firewall redesign. Do not change production systems, your primary host, existing management policies, forwarding/NAT configuration or real cloud access controls. Do not enable a dormant firewall simply to follow this lesson. No real AI model, paid API, public IP, or GPU is required.

## 2. Prerequisites and study method

| Earlier material | Reuse here |
|---|---|
| Stage 0 networking and security | IP addressing, TCP/UDP, authentication versus authorization, isolation |
| `00-Stage-1-Overview/` | Lab authorization, safe commands, evidence and mastery gates |
| Modules 01–03 | Bash quoting, exit status, sudo, service state, backups, permissions, redaction |
| SC01 lessons 01–07 and 29 | Interface, prefix, address family, routing and persistent network configuration |
| SC02 lessons 08–10 | Listening socket, bind address and bounded TCP tests |
| SC03 lessons 11–16 | HTTP response, timeouts, proxy behavior and TLS trust |
| SC04 lessons 17–21 and 27 | Verified SSH host and account, fresh authentication, remote diagnostics |
| SC05 lessons 22–26 | Artifact transfers, private forwarding and remote jobs |
| [Lesson 28](28-firewall-basics-ufw-firewalld-and-nftables-awareness.md) | Firewall architecture, policy, manager ownership and stateful filtering |
| [Lesson 36](36-secure-server-access-hardening-and-key-rotation-awareness.md) | Management access matrix, recovery console, credential continuity and fresh login tests |

Admission self-check: explain why a successful ping does not imply TCP reachability, why a listener on `127.0.0.1` cannot directly serve another VM, why an existing SSH session is insufficient evidence of fresh login, and why a host-based firewall does not authenticate a user. Revisit only the relevant prior lesson if you cannot explain these distinctions.

Study sequence: requirement → packet path → policy prediction → authorization and recovery → baseline observations → preview → one change → independent tests → rollback → evidence. Perform the paper exercises even if the privileged lab is unavailable; record live competence as pending until actually demonstrated.

## 3. Translate engineering requirements into rules

A firewall rule is a conditional decision about traffic. It is not just a port number. Start with the business requirement, identify the actual traffic, and select the narrowest policy that supports the legitimate function. Avoid changing an entire firewall merely to support one application.

| Rule dimension | Example in this lesson | Why it matters |
|---|---|---|
| Direction | inbound to the server | A request to a local service traverses input filtering, not forwarded traffic in the simple direct topology. |
| Ingress interface | `lab0` (illustrative name) | Do not accept traffic from unrelated adapters. |
| Address family | IPv4 | IPv6 needs separate consideration. |
| Source address | `192.168.56.10/32` | Only the designated client address matches. |
| Destination address | `192.168.56.20/32` | Limit access to the intended server address. |
| Transport | TCP | UDP port 8080 is a different transport endpoint. |
| Destination port | 8080 | A mock HTTP service, not the management service. |
| Connection state | new requests permitted; legitimate replies supported by baseline | Stateful policies may accept established traffic separately. |
| Action | allow matching packets | Other flows remain governed by existing rules and default policy. |
| Lifetime | temporary test, removed after verification | Prevent unnecessary long-term exposure. |

An ingress rule matches the source address as the server sees it, not necessarily the address originally configured on the client if NAT or a proxy is in the path. An address restriction is not proof of personal identity. Shared egress addresses, address reassignment, compromised hosts and application vulnerabilities remain relevant. Continue enforcing SSH authentication and application authorization independently.

### 3.1 Worked example: CIDR scope

These calculations are theoretical. IPv4 has 32 address bits. A `/32` leaves zero host bits: `2^0 = 1` address, so `192.168.56.10/32` selects only `.10`. A `/24` leaves eight host bits: `2^8 = 256` addresses, from `.0` to `.255` within the example subnet. Although conventional `/24` host assignments exclude network and broadcast addresses, the firewall prefix itself matches the whole address block. Replacing `/32` with `/24` broadens the match from one address to 256 address values. That is not equivalent to granting one client access. An IPv6 `/128` similarly denotes one address; IPv6 addresses are 128 bits.

Suppose a client uses ephemeral source TCP port 49152 to reach server port 8080. The request has source `.10:49152`, destination `.20:8080`; the reply reverses the endpoints. Do not confuse the service's destination port with a particular client's temporary source port. The normal stateful baseline permits appropriate return traffic; do not add a broad inbound ephemeral-port rule as a shortcut.

### 3.2 Specify expected behavior before implementation

Use this illustrative access matrix. Actual addresses and ports must come from the lab inventory, not blind copying.

| Flow | Baseline | After scoped change | After rollback |
|---|---|---|---|
| Approved management client A → server SSH actual port | Fresh authenticated access succeeds | Succeeds | Succeeds |
| A → server IPv4 TCP 8080 | Denied | Allowed; exact mock response | Denied |
| Authorized negative-test client B → same IPv4 TCP 8080 | Denied | Denied | Denied |
| Server local check of private-address mock | Healthy | Healthy | Healthy until fixture stopped |
| Other interfaces, address families, ports and outgoing policy | Existing approved behavior | No unintended change | Baseline |

A denied source in this table is an authorized participant in the lab, not an invitation to test an unrelated machine. Never add a second broad allow merely to make a negative test easier. A firewall permitting TCP 8080 does not guarantee a correct HTTP response or authentic API server.

## 4. Reason about packet paths and rule ordering

```text
Client A (.10) ----+
                   | isolated virtual switch ---- server lab NIC (.20)
Client B (.30) ----+                                   |
                                                        v
                                             routing: local destination
                                                        |
                                             input firewall policy
                                                        |
                                             TCP socket at .20:8080
                                                        |
                                             synthetic HTTP response
                                                        |
                                             output / return path
```

The management SSH connection uses a different destination port and the existing approved management rule. Forwarded packets (for example traffic routed to another namespace) need a different policy analysis. Loopback or locally generated traffic follows local paths and can encounter different rules; testing from the server alone does not prove inbound access from a peer. The exercise deliberately uses a directly attached, isolated IPv4 network, without NAT, proxies, containers or routing between clients.

### 4.1 Default policy and matching

In a simplified ordered input chain, consider the following paper policy:

```text
1. allow loopback
2. allow established/related connections
3. allow approved management client to actual SSH port
4. allow A to server TCP 8080 on the lab interface
5. default deny remaining new incoming traffic
```

A new TCP request from A to 8080 matches rule 4. A new TCP request from B to 8080 reaches the default deny. A new SSH connection from A matches rule 3. UDP to 8080 does not match the TCP condition. These predictions assume no other chains, forwarding, address translation or earlier rules alter the result.

Order matters. A broad earlier deny can shadow the specific allow. A broad earlier allow can make a narrow deny ineffective. An established connection may continue after a change because an earlier connection-state rule accepts it. Test with **fresh** connections rather than reusing pooled sockets or existing SSH transports. Conntrack states are not identical to TCP socket states. UDP can also be tracked despite lacking a TCP-style handshake.

In real Linux filtering, decisions can traverse multiple hooks, base chains and manager-generated rules. An nftables `accept` verdict can be followed by another chain's drop. A rule list displayed by a frontend may omit related rules installed elsewhere. Do not infer complete policy from one listing or adjust a different manager to override it. The effective packet path, policy inspection and behavioral evidence must agree.

### 4.2 Allow, deny, drop and reject

Allow lets matching packets continue through applicable processing. Drop silently discards packets. Reject attempts to inform the sender of the refusal (for example TCP reset or an ICMP error, depending on implementation and rule). UFW's `deny` normally drops, while `reject` requests a refusal; firewalld's zone target and rich rules determine behavior. A refusal, reset, ICMP error or timeout is a symptom, not a unique signature of a firewall. Application failures, missing routes, no listener and client-side policy can produce similar observations. Do not block all ICMP or ICMPv6 to make a host appear secure; necessary network control functions depend on them.

## 5. Laboratory admission: Tier C only

Use one disposable server VM, a client A VM, and a separate approved negative-test source B (prefer another lightweight VM; an instructor-prepared isolated source may substitute). The physical host is not a target. Use an internal virtual switch, no bridge to the real LAN, no public ingress, no external routing, no published ports. Verify each machine's console independently. The roadmap's Tier B examples use `.10` and `.20`; this exercise adds `.30` as a proposed third peer. Interface names are examples. Confirm no collisions and use actual owner-approved values.

A lightweight server and clients with a supported Linux distribution are enough. The roadmap suggests 1–2 vCPU and 1–2 GiB RAM per guest as a starting estimate; actual availability and distribution needs govern. Do not buy extra resources. Use instructor-supplied machines if needed. If there is only one VM, complete policy reasoning and local fixture checks, not the live peer enforcement gate. A loopback test is not a substitute for two independent peer-source results.

**Mandatory stop conditions before any rule change:**

- No explicit authorization, verified private network, exact target inventory or working independent console.
- No known-good fresh SSH login, no preserved administrative session, no authorized snapshot/backup and restoration procedure, or an ongoing workload that cannot safely be interrupted.
- No confirmed single owner of the firewall policy, or UFW/firewalld inactive or unhealthy, or conflicting rules/container runtime/network manager controls make behavior uncertain.
- The intended test rule already exists; baseline TCP 8080 is reachable from either client; an explicit earlier denial prevents the planned addition; the baseline cannot be safely restored.
- Wrong IP family, route, bind address, zone, source classification, unexpected listeners, or unverified client B routing/egress.

If any condition holds, stop the live branch. Ask the lab owner to prepare a clean, active baseline; do not disable security or reset rules to manufacture it. Use an instructor-admitted VM with existing default deny for unsolicited incoming test traffic, preserved loopback/local checks, correct SSH rule and return traffic policy. Prepare any needed packages through approved distribution repositories before isolating the test network. Do not install competing firewall managers or elevate privileges on a shared runner.

| Operation | Classification and permission |
|---|---|
| `ip`, `ss`, `command -v`, version and status queries | Read-only, ordinary account when permitted; manager/kernel listings may need approved sudo. |
| Test `curl`/fresh SSH | Active authorized network test; bounded single endpoint, ordinary test user. |
| Start private demo listener | State-changing, ordinary test user, only confirmed private lab address, bounded lifetime. |
| UFW dry run / nft check | Privileged validation without applying intended rule; still only admitted VM. |
| Add/remove rule, permanent change, reload or snapshot restoration | Privileged and potentially disruptive; exact owner-reviewed change, console and backup mandatory. |

Use at most one request at a time, no more than ten HTTP requests per scenario, connection timeout 2 seconds and total request timeout 4 seconds. No scans, loops over ports, floods, packet capture, public requests, real secrets or paid APIs. Stop fixture after at most 180 seconds per run. If the exercise takes longer, restart it deliberately, check readiness again and record new fixture start time. Never infer a blocked request after the fixture expired.

## 6. Baseline inventory and recovery plan

### 6.1 Identify the actual host and owner

At server console as the ordinary lab user, run only available commands; review local manual pages (`man ufw`, `man firewall-cmd`, `man firewalld.richlanguage`, `man nft`, `man ss`, `man curl`). Record the actual OS, kernel, installed tool version, relevant network interface, IP family, service port and owner. Do not share identifying host details or unrelated rule listings.

```bash
id -un
uname -r
cat /etc/os-release
ip -br link
ip -br addr
ip route show
ip -6 route show
command -v ufw
command -v firewall-cmd
command -v nft
```

`command -v` success means a tool is discoverable, not that it is running or owns the policy. An absent command normally returns nonzero. A status service may be loaded but not active; an inactive manager does not prove no filtering. If systemd is present, inspect the relevant manager's unit with `systemctl status UNIT --no-pager` after substituting the inventoried unit. Do not start or enable services here. Inspect the selected manager per lesson 28 and sections 9–11. If approved, inspect the effective backend rules as supporting evidence without editing them. UFW can use an iptables interface backed by nftables on some distributions; firewalld can use different backends. Installed tools need not imply independent policy ownership.

### 6.2 Document and preserve the baseline

Create a fresh private directory in a dedicated lab Bash shell, using the stage workspace contract. Use no existing evidence path.

```bash
umask 077
LAB_DIR=$(mktemp -d "$HOME/linux-net-lab.XXXXXXXX") &&
  cd "$LAB_DIR" && export LAB_DIR
```

Check command status; if workspace creation or `cd` fails, stop. Record the exact authorized configuration source and startup mechanism. UFW commonly stores user rules under `/etc/ufw/` and defaults in `/etc/default/ufw`; firewalld custom configuration generally resides under `/etc/firewalld/` with vendor defaults elsewhere; native nftables may load `/etc/nftables.conf` or distribution-specific includes/unit files. Paths vary. Record runtime-only rules and effective kernel policy as well as persistent files. Back up specific owner-identified files, including metadata and permissions, using the approved privileged backup workflow from module 02. Keep backups restricted; do not put privileged config or private keys into the learner evidence bundle. Never assume a runtime listing alone restores persistent state or other managers' policies.

Take a verified VM snapshot at a quiescent, known-good state and confirm that the hypervisor console and documented restoration procedure work before mutation. Snapshot restoration may discard later data or stop services; this is why only disposable isolated VMs are admitted. Record the exact rule removal, management tests and rollback trigger before adding anything. Preserve a verified SSH session and obtain a second fresh authenticated login from A using the trusted profile from lesson 36 (no multiplexing/fallback). If negative test source B has no SSH authorization, do not attempt guessing credentials. Maintain console access throughout.

### 6.3 Inventory addresses without blindly copying sample values

Use Bash variables for **reviewed** actual values in each machine's dedicated lab shell. The following are illustrative assignments for the stated topology only; do not execute unless these exact values were verified. `LAB_IF` is the server's test interface, not the client interface. `LAB_SERVER` is a numeric IPv4 address, not a DNS name. The reserved `LAB_PORT` is the actual unused test port (8080 in this scenario); choose a different approved unoccupied port only if the entire plan and rule/test matrix are updated. Never stop an unknown listener.

```bash
LAB_IF=lab0
LAB_SERVER=192.168.56.20
LAB_CLIENT_A=192.168.56.10
LAB_CLIENT_B=192.168.56.30
LAB_PORT=8080
```

Server console: verify `ip -br addr show dev "$LAB_IF"` shows the intended address and `ss -ltn "sport = :$LAB_PORT"` shows no pre-existing listener. On each client independently set verified variables, inspect `ip -br addr` and `ip route get "$LAB_SERVER"`. Confirm source address and outgoing interface are correct; a route query is not proof of delivery. Verify direct topology from hypervisor inventory. On client A and B, prove the intended lab path using an already authorized harmless reachability check (for example an approved bounded ICMP check if baseline permits it, or existing authorized test endpoint). If unavailable, use owner-provided path evidence and record uncertainty; without adequate independent path evidence, a negative test cannot establish firewall causality. Do not change baseline policy to force ping success.

## 7. Prepare a controlled private service

The shared roadmap mock fixture binds to loopback and is unsuitable for verifying remote ingress. Prefer an instructor-prepared mock bound to the verified private server address. The following small standard-library Python fixture is a proposed alternative learning aid, not a Python lesson or production web server. It has one fixed endpoint, no files served, no external calls, no authentication secrets, no state-changing methods, and a bounded process lifetime. Only use inside the admitted isolated server VM. Use plain HTTP only for synthetic lab data; actual sensitive applications require appropriate authentication and secure transport.

In the server's fresh private workspace, save as `firewall_demo.py` (do not overwrite another file):

```python
import ipaddress
import sys
from http.server import BaseHTTPRequestHandler, HTTPServer

address = ipaddress.IPv4Address(sys.argv[1])
port = int(sys.argv[2])
private_lab_ranges = tuple(map(ipaddress.IPv4Network, (
    "10.0.0.0/8", "172.16.0.0/12", "192.168.0.0/16",
)))
if not any(address in net for net in private_lab_ranges):
    raise SystemExit("Use the verified private IPv4 lab address")
if not 1024 <= port <= 65535:
    raise SystemExit("Use an approved unprivileged test port")

class Demo(BaseHTTPRequestHandler):
    def setup(self):
        self.request.settimeout(3)
        super().setup()

    def log_message(self, *args):
        pass

    def do_GET(self):
        if self.path == "/health":
            status, body = 200, b"firewall-lab-ok\n"
        else:
            status, body = 404, b"not-found\n"
        self.send_response(status)
        self.send_header("Content-Type", "text/plain")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

with HTTPServer((str(address), port), Demo) as server:
    print(f"Lab fixture listening on {server.server_address}", flush=True)
    server.serve_forever()
```

The RFC1918-address check does not prove isolation; a real corporate LAN may also use private addresses. Verify the hypervisor boundary first. Run in a dedicated foreground terminal from the workspace, with previously verified values; never run as root. `timeout` bounds execution and `HTTPServer` handles requests sequentially. Stop with Ctrl-C or timeout. If bind fails, stop and diagnose ownership/port; do not substitute `0.0.0.0` or `::`.

```bash
timeout 180 python3 firewall_demo.py "$LAB_SERVER" "$LAB_PORT"
```

In another server terminal with the same verified variables, inspect `ss -ltn "sport = :$LAB_PORT"`. Expected: exact IPv4 private-address listener, no wildcard/IPv6 listener for this fixture. If a different process appears or the listener is absent, stop. A failed local request requires diagnosis; do not change firewall policy to force the fixture to work. If a local service policy intentionally denies local checks, coordinate an approved alternative with the instructor before continuing.

## 8. A reusable bounded test and expected baseline

Run the following in a dedicated Bash shell on the server and on each approved peer, after defining actual `LAB_SERVER`, `LAB_PORT` and a fresh private `LAB_DIR` on that machine. Consult local curl help first. The function creates a unique output file; it does not mutate firewall state. The explicit `--noproxy '*'` is permitted **only** for this directly connected isolated mock; never use it to bypass an organizational proxy. `-q` first avoids a local curl config changing the request. Numeric IPv4 address, no redirect-following option, GET only, no credentials. `--connect-timeout` bounds connection setup; `--max-time` bounds the whole attempt. HTTP status and exit status are captured separately. `cmp` checks exact response bytes, including newline, against an independently defined constant.

```bash
probe_health() {
  local body code rc
  body=$(mktemp "$LAB_DIR/probe.XXXXXXXX") || return 2
  code=$(curl -q --noproxy '*' --ipv4 --silent --show-error \
    --connect-timeout 2 --max-time 4 \
    --output "$body" --write-out '%{http_code}' \
    "http://$LAB_SERVER:$LAB_PORT/health")
  rc=$?
  printf 'curl_rc=%s http_code=%s\n' "$rc" "$code"
  if [[ $rc -eq 0 && $code == 200 ]] &&
     printf 'firewall-lab-ok\n' | cmp -s - "$body"; then
    printf 'exact mock response verified\n'
    return 0
  fi
  printf 'expected response not verified\n' >&2
  return 1
}
```

Use `probe_health; probe_rc=$?; printf 'probe_rc=%s\n' "$probe_rc"` in an ordinary interactive Bash shell without `errexit`, or use `if probe_health; then ...; else ...; fi` with real actions rather than literal ellipses. No retries. Curl status 7 can indicate connect failure, 28 timeout; other errors exist. HTTP code `000` is curl's no-response indicator, not an HTTP status transmitted by a server. A nonzero function status also occurs for a malformed or unexpected response; it does not automatically indicate denial. Curl success with status 404 proves an HTTP response arrived but not the expected endpoint correctness. The exact body is an application test oracle, not cryptographic server identity.

Expected initial behavior: server local request succeeds; A and B cannot connect; fresh A SSH still succeeds. On each client check `ip route get "$LAB_SERVER"` and the actual source selected. Where supported, an approved single-port TCP probe (`nc -z -w 2 "$LAB_SERVER" "$LAB_PORT"`, verify installed variant) can complement HTTP; use `timeout 4` if needed. Do not run against other targets or use UDP scan as an equivalent test. A client that receives any HTTP response has reached an application: an HTTP 403/404 is **not** a network-layer firewall denial. Stop if baseline differs. Record time and sanitized output, retain relevant private evidence, and recheck server listener if a negative observation occurs.

## 9. Guided practical branch A — UFW

Choose this branch only when the admitted server has **active UFW as owner** and an instructor-confirmed baseline. Do not combine with branch B or native nftables changes. Ubuntu commonly provides UFW, but it need not be installed or active; other distributions differ. The frontend manages persistent user rules and effective filtering; it is not a separate firewall layer to add indiscriminately.

### 9.1 Read-only and preview

At server console (approved sudo only):

```bash
sudo ufw status verbose
sudo ufw status numbered
sudo ufw show added
sudo ufw show raw
```

`status verbose` shows active status/defaults and user-facing rules; numbered output supports inspection, not blind deletion; `show added` describes configured user rules and `show raw` exposes lower-level state for review. Outputs can contain private topology. Compare earlier rules, IPv6 settings, before/after chains and other owners. Ensure no duplicate or overlapping allow, and no shadowing explicit deny, with baseline behavior from section 8. If you cannot interpret it, stop. UFW's rule order matters within the applicable chain; don't use the status display as the whole packet path.

Use a narrowly scoped allow matching the actual private interface, source and destination and TCP port. This intentionally narrows the roadmap's illustrative `to any` to the actual server address. Shell quotes preserve values as arguments; `/32` is appended to the known IPv4 source. No broad port rule, default policy change, or IPv6 expansion is required.

```bash
sudo ufw --dry-run allow in on "$LAB_IF" proto tcp \
  from "$LAB_CLIENT_A/32" to "$LAB_SERVER" port "$LAB_PORT"
```

Dry-run prints intended changes without applying the rule. Read output and confirm no broader match. Nonzero status or unexpected output → stop; never proceed by guessing. Dry-run is not evidence of network behavior. The administrative access rule is unchanged. If the source is already allowed or rule is duplicated, do not add or later delete it.

### 9.2 Apply exactly one reviewed rule

Only after admission, baseline, snapshot, known-good new SSH login, preserved session and successful preview, from the **server console**, run the following as the authorized administrator:

```bash
sudo ufw allow in on "$LAB_IF" proto tcp \
  from "$LAB_CLIENT_A/32" to "$LAB_SERVER" port "$LAB_PORT"
```

This is a privileged persistent configuration change and may modify kernel filtering immediately. Examine status and output before any other change. A duplicate/skipped rule message, nonzero exit status or unclear partial result is a stop condition; inspect actual state before deciding recovery. Recheck `sudo ufw status numbered` and `sudo ufw status verbose`; the expected user rule is a single source-specific IPv4 TCP allow. Illustrative human interpretation (not actual output): incoming on lab interface, A/32 to server IPv4 port 8080 TCP, ALLOW IN. Re-evaluate ordering and default. Do not enable, reset, disable, reload or edit low-level generated chains merely to make this test work.

Immediately perform section 12 tests. UFW ordinary CLI user-rule edits are persistent; a reboot is not required for this exercise. Keep the temporary purpose separate from persistence: because UFW writes configuration, removing the test rule is necessary even after the fixture stops. Never assume closing the service removes its allow rule.

### 9.3 Exact rollback

After testing, or immediately if unexpected behavior occurs, inspect the actual owned rule and verify it is the precise one newly added by this lesson. Use the original values from the change record, not guessed variables or a stale rule number. From console, if ownership and state are confirmed:

```bash
sudo ufw delete allow in on "$LAB_IF" proto tcp \
  from "$LAB_CLIENT_A/32" to "$LAB_SERVER" port "$LAB_PORT"
```

Review any prompt and status. Do not approve deletion of a pre-existing rule. Rule numbers may shift; exact rule syntax avoids stale-index selection, and specific IPv4 addressing avoids deleting an unrelated IPv6 sibling. If removal fails, do not retry by broadening deletion. Use approved snapshot/configuration recovery from console, with owner validation. Re-run status and the baseline checks (section 13) before closing the preserved SSH session. No blanket reset, global flush or firewall disable.

## 10. Guided practical branch B — firewalld

Choose this branch **instead of UFW** on a separately admitted server with active firewalld as owner. Firewalld groups rules by zones and may also use policies; sources and interfaces can determine classification. A port or service opened for a whole zone may include all of its members. Use a rich rule with source, destination, family and transport, in the actual selected zone. The proposed topology assumes both A and B enter the same isolated interface-assigned zone, no source-zone override, no other interface assigned to that zone for this exercise, and no conflicting policies or priorities. If these preconditions cannot be established, stop and use paper analysis. Rich rules do not directly match an ingress interface in this example; zone classification and exclusive lab interface assignment supply that boundary.

### 10.1 Read-only inventory and build the candidate

```bash
sudo firewall-cmd --state
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --get-zone-of-interface="$LAB_IF"
sudo firewall-cmd --list-all-zones
sudo firewall-cmd --permanent --list-all-zones
```

Check local version and manual for policies and other active mechanisms. In a firewalld release supporting policies, inspect `sudo firewall-cmd --get-active-policies` and the relevant policies using installed help. Check runtime and permanent zone configuration, interface/source assignment, zone target, services, ports, rich rule priorities and policy effects. Source binding may override assumptions from an interface lookup; do not simply assume the default zone. Do not move interfaces, change zone targets or edit policy to satisfy admission. If baseline runtime differs from permanent configuration, record it; do not reload to erase differences. An instructor must explicitly confirm this scenario is safe.

Set `LAB_ZONE` to the verified name (the following value is only illustrative; do not create a zone to match it). Construct the rich rule with quoted shell variables. All values must be inventoried fixed lab data, never arbitrary user input. The final rich-language string is one argument.

```bash
LAB_ZONE=lab-private
RICH_RULE="rule family=\"ipv4\" source address=\"$LAB_CLIENT_A/32\" destination address=\"$LAB_SERVER/32\" port port=\"$LAB_PORT\" protocol=\"tcp\" accept"
printf '%s\n' "$RICH_RULE"
sudo firewall-cmd --zone="$LAB_ZONE" --list-all
sudo firewall-cmd --permanent --zone="$LAB_ZONE" --list-all
sudo firewall-cmd --zone="$LAB_ZONE" --query-rich-rule="$RICH_RULE"
sudo firewall-cmd --permanent --zone="$LAB_ZONE" --query-rich-rule="$RICH_RULE"
```

A supported query returns 0/yes if the rule is present, 1/no if absent. Check each result immediately; errors or mismatched runtime/permanent state require review. Do not treat every nonzero exit as absence. The rule must be absent in both. Rich rules with priority zero are organized by firewalld's rule categories, not simply an arbitrary printed order; nonzero priorities affect placement. Do not choose a priority to bypass an existing denial. Review rule syntax manually against installed `firewalld.richlanguage(5)`. `firewall-cmd --check-config` checks saved configuration, not a candidate runtime rich rule or connectivity. There is no assumption of a universal firewalld dry-run equivalent to UFW. Runtime mutation must be guarded by the same recovery conditions.

### 10.2 Apply a bounded runtime-only change

After confirming admission and the baseline, at server console:

```bash
sudo firewall-cmd --zone="$LAB_ZONE" \
  --add-rich-rule="$RICH_RULE" --timeout=120s
sudo firewall-cmd --zone="$LAB_ZONE" --query-rich-rule="$RICH_RULE"
sudo firewall-cmd --permanent --zone="$LAB_ZONE" --query-rich-rule="$RICH_RULE"
```

Run the query commands only if addition succeeded as intended; otherwise stop. This applies a temporary runtime allow, with documented automatic expiration after 120 seconds on supporting versions. The permanent rule remains absent. The timeout is a supplementary safeguard, **not** a recovery guarantee. Record exact time of addition; perform section 12 within the rule's lifetime and while the fixture is running. Check the rule still exists when interpreting a negative result or a failed positive test. If time expires, do not keep extending it blindly; restore baseline, plan another approved bounded run and record the new timing. If the option is unsupported, skip live firewalld practice instead of improvising.

### 10.3 Runtime versus permanent and safe removal

| Operation | Intended effect | Risk/limit |
|---|---|---|
| `--add-rich-rule=RULE --timeout=120s` | Temporary runtime allow | Expires; not persistent; still a live change. |
| `--permanent --add-rich-rule=RULE` | Save precisely that rule for future load | Does not itself activate the runtime rule; requires separate approved activation plan. |
| `--reload` | Reapply permanent configuration as runtime | Can remove unrelated runtime-only changes; not a safe generic undo. |
| `--runtime-to-permanent` | Save current runtime configuration broadly | May persist unrelated changes; not used in this lesson. |
| `--check-config` | Validate saved configuration's structure/semantics | Not proof of desired packet behavior or future management access. |

Permanent-rule operations and reload are awareness only in this exercise. In an actual approved persistent change, review exact runtime and saved differences, validate the intended rule and permanent configuration, plan safe activation, verify fresh access and positive/negative tests after activation, and provide exact saved/runtime rollback. Do not combine `--permanent` with `--timeout`. A reload or reboot is not required merely to demonstrate runtime behavior; no live persistence change is made here.

At console verify the test rule's current status. If it is present and belongs to this lesson, remove that exact rule:

```bash
sudo firewall-cmd --zone="$LAB_ZONE" --remove-rich-rule="$RICH_RULE"
```

If it has already expired, record that observation and do not remove another rule. Query runtime and permanent state, then repeat section 13 baseline verification. If a warning, unknown state or residual exposure occurs, use the approved recovery plan; never flush all rules or reload unrelated changes as a reflex.

## 11. nftables configuration awareness — branch C (no live mutation required)

Native nftables expresses filtering in families, tables, chains, matches and actions. A base chain is attached to a hook and has a priority and policy; an ordinary chain only participates when reached by another chain. Table/chain names are administrator-defined. The `inet` family can match IPv4 and IPv6; `ip saddr` and `ip daddr` explicitly constrain the example to IPv4. A rule handle identifies the current rule for precise deletion; it is not a permanent identity across reloads. Rule position matters. A later base chain can still drop packets accepted in an earlier one.

The following is a hypothetical instructor-owned **native nftables** chain, not a ruleset to install. It shows the intended semantics for A and B. A real chain must include all necessary management, loopback, state, protocol and other requirements; never use this diagram to replace a working firewall.

```nft
# Illustrative excerpt only — not a complete deployable ruleset.
table inet lab_filter {
    chain lab_input {
        type filter hook input priority filter; policy drop;
        iifname "lo" accept
        ct state established,related accept
        iifname "lab0" ip saddr 192.168.56.10 ip daddr 192.168.56.20 tcp dport 22 accept
        iifname "lab0" ip saddr 192.168.56.10 ip daddr 192.168.56.20 tcp dport 8080 ct state new counter accept
    }
}
```

Assume SSH port 22 only for the diagram. The diagram omits required IPv6 control and other traffic, so deploying it as-is could break a host. Do not change default policy or create this table on a live machine. On an admitted native-nftables VM, inspect `sudo nft -a list ruleset` and, if the instructor confirms actual ownership and names, `sudo nft -a list chain inet lab_filter lab_input`. `-a` displays handles; `counter` is optional per rule and counts matching packets and bytes, not successful application requests. Counters can increase from retries/other matching packets and may reset across reloads.

For syntax awareness, imagine the above table and chain already exist with the first three rules, no explicit terminal drop in the chain, no conflicting policies or earlier denial, and the last rule is absent. A candidate file `candidate.nft` would contain one statement, with actual reviewed names/values substituted:

```nft
add rule inet lab_filter lab_input iifname "lab0" ip saddr 192.168.56.10 ip daddr 192.168.56.20 tcp dport 8080 ct state new counter accept
```

`add rule` normally appends (an explicit earlier terminal verdict would shadow it); `insert rule` and handle/position options permit different placement where supported, but are not a means to override a required denial. The candidate assumes established/related traffic is accepted by the existing baseline. A rule not matching IPv6 does not prove IPv6 exposure is absent; the entire actual policy must be reviewed. If the existing chain is not the explicitly owned chain, do not create it merely to validate this example.

In a native-nftables disposable VM only, the owner can save the reviewed single statement in a new private file, inspect it, and run a privileged check **without applying** the candidate:

```bash
sudo nft -c -f candidate.nft
```

`-c` checks validity and `-f` reads commands from a file; kernel capability and existing table/chain must be available. The check does not establish correct ordering, exclusivity, connection-state behavior, or safe administrative access. Read-only inspection and check-only validation suffice for this awareness branch. The actual application form would be `nft -f FILE` without `-c`, which changes kernel state; it is not an instruction to run here. In an independently authorized future change, capture the exact newly created rule handle from the actual ruleset and use `nft delete rule FAMILY TABLE CHAIN handle HANDLE` (syntax schematic, not a runnable command), validating ownership and handle immediately before deletion. Never delete a table or flush a ruleset to remove one rule. Restore the approved baseline if anything is unclear.

Native runtime rule changes normally need a separate distribution-specific saved ruleset/startup mechanism to survive reboot; a runtime listing is not an instruction to overwrite `/etc/nftables.conf`. Do not apply hand-written nftables commands into manager-generated UFW/firewalld tables. Advanced chain policy design and nftables deployment are deferred.

## 12. Independently verify the change

The rule itself is not the acceptance test. Perform the following once the chosen branch reports the intended change and the fixture is still listening. Use actual separate peers, not a source-address spoof or a server loopback simulation. Use the same test function and endpoint as baseline. A and B must be independently approved and inventoried. The existing trusted management session stays open until rollback is verified.

| Test ID | Origin | Expected result | What it establishes |
|---|---|---|---|
| V1 | Server console | Correct exact private listener, local mock body verified | Service available at time of test; not remote reachability. |
| V2 | A | Fresh HTTP connection, curl 0, HTTP 200, exact body | Approved client can use this synthetic application. |
| V3 | B | Fresh TCP/HTTP attempt does not reach application, with route/egress evidence | Denied peer cannot reach this endpoint in the observed test. |
| V4 | A | Fresh verified SSH authentication using established trusted profile | New management access preserved; existing connection alone insufficient. |
| V5 | Server console | Intended precise runtime rule; expected persistence state; no unrelated difference | Configuration evidence, not a substitute for V1–V4. |
| V6 | Server console and approved peers as applicable | No unintended change to IPv6, other bindings or manager ownership | Scope check; any untested family/path stays explicitly unverified. |

Repeat a fresh positive test if necessary after V3 to establish that the service was still available during the negative case. Check rule still active if using firewalld timeout. Record `curl_rc`, `http_code`, and `probe_rc`; classify a connection failure separately from an HTTP mismatch. Optional `nc` test targets only the same known port, with supported flags. Do not run tests on unrelated services or every port to prove exclusivity. Verify actual fresh SSH via the profile established in lesson 36, including host identity and no reused multiplexed transport. Do not change SSH configuration in this exercise. If using the same terminal for several commands, capture status immediately; later `echo`/`printf` changes `$?`.

A negative case is meaningful only if the client can normally reach the lab path and the same endpoint is demonstrably healthy for the allowed peer. If client B has no route, wrong source address, local egress policy or a failed fixture, do not count it as a verified firewall denial. Where available, inspect scoped relevant counters or already-enabled firewall logs for corroboration. Do not turn on broad logging or capture packets in this lesson. No counter change can be inconclusive; lack of a log is not proof traffic was accepted. Do not claim the exact dropping rule without supporting evidence. Compare the before/after/rollback pattern and report limitations explicitly.

## 13. Rollback, cleanup and recovery verification

After completing the selected branch's exact rule removal, or recording confirmed expiry for the firewalld rule, perform these steps before stopping the mock:

1. Compare runtime and saved policy to the recorded baseline. Ignore expected dynamic counters/timestamps only with explanation; do not ignore a changed rule, priority, default or zone binding.
2. Verify the server is still listening and its mock response is correct. Confirm fresh A and B connections to TCP 8080 again fail to reach the service; distinguish transport failures from application responses. Keep the fixture active throughout these checks. Confirm a fresh legitimate SSH login and expected account while the old session is still available.
3. If unexpected access, failure or uncertain ownership remains, stop new tests, maintain console and preserved access, and use the authorized exact rollback or snapshot restoration procedure. Snapshot restoration is disruptive; ensure no important data will be lost. Reverify baseline service/management state after restoration. If still unresolved, escalate to the owner rather than improvising.
4. Stop only the dedicated mock in its foreground terminal with Ctrl-C (or confirm timeout has stopped it). Check `ss -ltn "sport = :$LAB_PORT"` and confirm your test listener has disappeared. A stopped service does not prove firewall rollback; step 2 had to occur while it was listening. Do not terminate unrelated processes.
5. Preserve a minimal sanitized evidence summary, discard only your known temporary response files under the lab workspace according to the stage cleanup procedure, secure snapshots/backups and close the preserved session only after access recovery is confirmed. The test account and SSH key lifecycle follow lesson 36 and the lab owner's plan; do not revoke a key needed for recovery. No real secrets, full rulesets or actual host identifiers in shared notes.

If expiry, server timeout or unavailable peer interrupts a required observation, mark it pending and repeat under approved conditions later. Never fill in a missing result from expected behavior. A configuration change may have been accepted while an independent behavioral check remains incomplete.

## 14. Troubleshooting and operational judgment

| Observation | Plausible explanations | Safe next action |
|---|---|---|
| Both clients time out after allow | Wrong address/interface/zone, earlier deny, fixture down, client route or output filtering, expired rule | Check server listener and local health, rule lifetime and path, then compare relevant policy. Stop if unknown. |
| A receives connection refused | No listener at intended address, reject action, port mismatch | Verify socket and exact bind/port; review policy, not blind rule broadening. |
| B receives HTTP 403 | Application authorization denied; TCP/HTTP path reached application | Treat network-denial test as failed; inspect overlapping allow/zone classification. |
| B receives correct response | Overbroad permission, wrong test source, other manager/NAT path | Stop; exact rollback; review actual source and rule ownership. |
| A has SSH session but cannot open fresh one | Existing state/multiplexing, changed network path, auth/config failure | Keep console/session; restore intended baseline; diagnose per lesson 27/36. |
| Rule query says present, but A cannot connect | Different effective path, earlier/later filtering, wrong listener, timeout | Review scope and effective policy; do not claim success. |
| Firewalld runtime rule disappeared | Timeout, reload or manager state change | Check recorded timing and permanent state; restart exercise only after reviewed baseline. |
| IPv4 test passes, IPv6 policy unknown | Different address family, listener or rules | Record IPv6 pending or no relevant IPv6 fixture exposure; inspect family-specific policy. |
| Tool or permission unavailable | Different distribution, restricted namespace, missing capabilities | Use paper policy and supported environment later; no privilege escalation workaround. |

For a real service, reason from interface and route through transport, firewall and listening socket to TLS/SSH identity, authorization and application response. A firewall is only one layer. Do not disable it temporarily to diagnose a failed request. A successful `curl` exit with correct mock body verifies only the tested endpoint at the tested instant. The lesson does not certify production service security or availability.

## 15. Configuration ownership, portability and persistence

| Environment | Practical implication |
|---|---|
| Supported Ubuntu/Debian guest with active UFW | Use UFW as owner; inspect installed version, generated backend and IPv6 configuration. |
| Fedora/RHEL-style guest with active firewalld | Check zone/source mappings, policy and runtime/permanent differences; use the rich-rule branch. |
| Native nftables guest | Inspect and validate only within explicitly owned configuration; check startup service/includes separately. |
| WSL, shared hosts, restricted containers | Guest network and host/Hyper-V filtering or container capabilities may differ. Do not attempt privileged exercises there. |
| Containerized or cloud workloads | Host firewall may not be the only enforcement point; port publishing, NAT, network namespaces and external controls can alter paths. No actual cloud/network changes here. |

Do not treat UFW, firewalld and nftables as interchangeable scripts or install all three just to complete a lesson. Use the installed release's manuals and approved repositories; upstream current options can differ from an older guest. A rule that survives a restart is not automatically a desirable rule. Persist only a reviewed requirement and verify restored behavior after any separately approved reload/reboot. The actual persistent firewalld and native-nftables activation paths are deferred rather than pretending the runtime exercise certifies them.

## 16. Engineering applications and trade-offs

| Application | Minimum exposure and verification |
|---|---|
| Remote AI workstation | Permit management only from approved access paths; keep notebooks private via authorized tunnels; verify fresh SSH and notebook authorization separately. |
| Data engineering artifact transfer | Restrict the required SSH/service path rather than opening storage indiscriminately; verify manifest integrity independently after transfer. |
| Backend API or inference service | Open only required endpoints to approved callers; distinguish transport success from exact response contract, authentication and readiness. |
| DevOps/SRE/platform operations | One reviewed policy change, change record, positive/negative acceptance tests and exact rollback; avoid drift between persistent and effective policy. |
| Agentic systems | Limit network access and tool permissions according to approved workflows; network restrictions do not replace tool-level authorization or identity controls. |

Narrow rules reduce exposure but can break legitimate clients if addresses change. A broad allow is easier to operate but expands the trust boundary. Runtime expiry limits lasting drift but can interrupt legitimate short-lived tests. Persistent rules are predictable across startup only when desired configuration is validated and actually loaded. Excessive logging consumes storage and may reveal sensitive network metadata; collect scoped evidence and use approved retention. A rule count alone says little about performance or security. Large policies, segmentation, cloud security groups, Kubernetes networking and automated fleet management belong to subsequent disciplines. For this stage, prefer small isolated changes and proof of required behavior.

## 17. Independent exercises — attempt before requesting review

These exercises deliberately omit full solutions. Use paper scenarios first; complete any live variant only in an admitted disposable environment and after the owner approves the exact change and restoration plan.

1. Design a rule for one authorized IPv4 client accessing a private service on TCP 9090. Specify interface, source prefix, destination, protocol, direction, port, existing management rule and lifetime. Explain why a subnet-wide rule would be unnecessarily broad.
2. Given an earlier broad deny followed by a narrow allow, predict the result for the designated client in a simplified chain. Explain what evidence you would collect before proposing any ordering change. Do not insert a rule to defeat an existing security policy.
3. Compare a firewalld temporary rich-rule change, a saved permanent change and a UFW user rule. Identify what may happen after reload/reboot and the exact scope of a rollback. Explain why a broad runtime-to-permanent operation is not equivalent to saving one rule.
4. In a provided hypothetical nftables policy, identify the family, table, base chain, hook, priority, match and verdict. Explain why `accept` in one base chain may not be the final outcome. Describe handle-based rollback without executing it.
5. A server has a verified IPv4 restriction but also a wildcard IPv6 listener. Design a read-only verification plan; distinguish actual IPv6 reachability from assumptions. Do not change IPv6 policy in this exercise.
6. A succeeds, B times out and the server fixture stopped immediately afterward. What additional evidence is required before crediting the negative case? Describe a bounded repeat that avoids false conclusions.
7. Design a one-rule change record for a different synthetic port in your approved lab. Specify expected baseline, independent source and destination evidence, a fresh SSH check and exact rollback. If admitted, carry out the owner-reviewed UFW or firewalld branch with the new values and record actual pre/post/rollback results. If blocked, submit paper plan and pending execution status.
8. Explain how you would distinguish a TCP rejection, timeout, HTTP 403 and malformed successful response. For each, name one next safe test and one conclusion that cannot yet be drawn.
9. Given a failed post-change management login and a still-open earlier SSH session, describe stopping, console recovery, configuration comparison, exact rollback and fresh verification. Do not close the earlier session prematurely.

## 18. Evidence record and acceptance gate

Keep this private record for each exercise. Use redacted labels in any shared version; do not store private keys, real API tokens, unrelated rules or raw production logs. Label illustrative and simulated results as such. Capture actual exit status and relevant outputs only when executed.

```text
UTC time / run ID / authorized owner and scope:
OS, kernel, manager, backend and tool versions:
Topology (sanitized), actual verified family/interface/addresses/ports:
Recovery console, snapshot, protected backup, known-good fresh SSH:
Baseline runtime and saved policy, listener and A/B path evidence:
Intended rule, classification, preview or candidate check:
Expected and actual result (or pending) / command status:
V1 local response / V2 allowed peer / V3 denied peer:
V4 fresh verified SSH / V5 policy / V6 family and scope checks:
Counter or scoped log evidence if available:
Actual observation versus hypothesis / limitations:
Exact rollback or expiry evidence and final policy comparison:
Post-rollback A/B tests with fixture alive; fresh SSH; cleanup:
Unresolved issue, next safe action and owner/reviewer:
```

Proposed lesson acceptance gate (not an original numerical grading requirement):

- Independently explain packet direction, state, protocol, address family, port, rule scope, ordering and policy interaction; calculate `/32` versus `/24` correctly.
- Correctly identify one firewall policy owner and explain the differences among UFW, firewalld and native nftables. Interpret runtime/persistent state and explain safe rollback for each.
- Produce an approved narrow change plan, positive/negative matrix, console/snapshot/backup evidence and management-access preservation plan.
- In an admitted lab, demonstrate one actual scoped UFW **or** firewalld change, appropriate validation, local health, successful allowed-peer test, meaningful denied-peer test and fresh verified SSH. Inspect effective and saved policy as applicable. Explain any unverified family or path.
- Remove the exact test rule or verify its expiration; show baseline policy and behavior restored while the fixture remains available, then prove test listener cleanup. Do not accept a failed request after the service is stopped as rollback evidence.
- Explain native nftables candidate validation and exact handle-based removal without performing unauthorized mutations; live native nftables deployment is not a gate of this awareness-level branch.
- Provide privacy-safe, reproducible evidence and independently solve the reasoning tasks. If the VM, tool, permission, negative test source or recovery prerequisites are unavailable, mark the corresponding live competency pending. Reading or simulation alone cannot satisfy the practical gate.

## 19. Next learning steps

This completes the intended SC06 lesson sequence, not the module's practical mastery or freeze approval. Next study [30 — Network capture with tcpdump on authorized lab interfaces](../SC07-Network-Capture-Performance-and-Container-Networking/30-network-capture-with-tcpdump-on-authorized-lab-interfaces.md), following the original non-numerical order. Reuse the verified SSH access and firewall plan in [Project 01 — Secure remote Linux engineering workstation](../Projects/01-secure-remote-linux-engineering-workstation.md). Later [Project 03 — AI API connectivity and remote service diagnostics runbook](../Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md) integrates layered failures, logs and health evidence. The linked later files may not yet exist in your local copy; use them when supplied.

**Core takeaway:** A good firewall change is minimal, explicitly authorized, validated before application, verified with fresh positive and negative tests, safe for management access and precisely reversible. A rule listing is evidence of configuration, not proof of service accessibility, security or application correctness.
