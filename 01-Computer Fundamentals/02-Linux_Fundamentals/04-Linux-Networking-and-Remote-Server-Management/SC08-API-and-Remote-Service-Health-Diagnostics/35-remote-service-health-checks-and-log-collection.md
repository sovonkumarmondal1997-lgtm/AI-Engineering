# Remote Service Health Checks and Log Collection

**Parent discipline:** `01-Computer Fundamentals/`  
**Parent stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC08-API-and-Remote-Service-Health-Diagnostics/`  
**Original lesson:** 35 · **Scheduled file:** 37/57

## 1. Purpose and learning outcomes

An engineer responsible for a remote inference server receives a report: “The API is not working.” That report is a symptom, not a diagnosis. The server may be running while the application is not ready, the client may be resolving the wrong address, or a request may be refused by an application policy. The correct response is to narrow the problem using evidence from the client, the server and the service, not to restart the server immediately.

This lesson connects the networking and SSH skills developed in this module with the service management, logging, structured-data and integrity skills developed earlier. It is the final technical lesson before the laboratory files. You will learn to investigate a remote service methodically and produce a small, reproducible, privacy-aware diagnostic report.

After studying and practising this lesson, you should be able to:

- Verify the intended remote host, account and network path without weakening SSH or TLS trust.
- Locate the service, inspect its bind address and owning process, and interpret systemd runtime state separately from application readiness.
- Compare a client-side request with a server-side request to the intended local endpoint.
- Collect bounded, authorized journal or file-based log excerpts; distinguish missing evidence from evidence of absence.
- Normalize timestamps, correlate request identifiers and interpret clock-skew limitations.
- Preserve command exit statuses, distinguish transport errors from application responses and validate the application contract from lesson 34.
- Minimize and redact diagnostic evidence before secure transfer, verify received bytes independently, and document provenance.
- Separate observations, hypotheses, contributing factors and verified causes; choose safe remediation or escalation and verify recovery.
- Construct an operational runbook suitable for the subsequent labs and Project 03.

Estimated active study: 2–3 hours plus lab preparation and remediation. This is foundational remote operations, not an advanced observability or incident-command curriculum. No paid API, proprietary model, public server, GPU or production logs are required.

## 2. Prerequisites and study method

Use earlier lessons instead of relearning every command here. You should be able to explain the relevant output without AI assistance before executing the integrated workflow.

| Reuse area | Prerequisite capability | Quick admission check |
|---|---|---|
| Computer and Digital Foundation | Processes, OS, virtualization, networks, trust | Explain the difference between a process, socket and application request. |
| Stage overview and Linux command-line module | Shell quoting, status, streams, safe workspace, timeout | Save stdout and stderr separately and capture a failing command's actual exit status. |
| Filesystem and system administration | systemd, permissions, logging, checksums, backups | Explain active vs enabled; identify approved log access and restore plan. |
| Text and data processing | JSON/JSONL, jq, filtering, redaction, manifests | Reject malformed JSON and calculate a file hash without publishing unverified output. |
| SC01 and SC02 | Name resolution, routes, interfaces, listening sockets, process ownership | Explain why an IP route and listening socket are insufficient proof of reachability. |
| SC03 and SC04 | HTTP, TLS, proxy, verified SSH, remote quoting and debug | Distinguish curl error 60 from HTTP 401; explain which shell expands a quoted command. |
| SC05 and SC06 | Secure transfer, private tunnels, persistent sessions, firewall and hardening | Explain why a private service may be deliberately loopback-only. |
| SC07 | Capture boundaries, RTT, retransmissions, namespaces | Explain why a capture and retransmission counter are not conclusive root-cause evidence. |
| [Lesson 34](34-api-endpoint-health-checks-with-curl-and-jq.md) | Exact HTTP 200 plus single JSON object and field semantics | Predict rejection of `/unready` despite HTTP 200. |

Revision references: [socket inspection](../SC02-Sockets-Ports-and-Connectivity-Testing/08-ss-listening-sockets-connections-and-port-inspection.md), [process ownership](../SC02-Sockets-Ports-and-Connectivity-Testing/09-lsof-network-sockets-and-process-ownership.md), [SSH diagnostics](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/27-ssh-connectivity-authentication-and-verbose-debugging.md), [secure transfer](../SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/22-scp-and-sftp-secure-file-transfer.md), [firewall verification](../SC06-Firewalls-and-Remote-Access-Hardening/37-basic-firewall-rule-configuration-and-verification.md), [network namespaces](../SC07-Network-Capture-Performance-and-Container-Networking/33-network-namespaces-and-container-networking-awareness.md).

Learning rhythm: understand → predict → inspect → test one layer → compare evidence → test a competing hypothesis → record a bounded conclusion → verify recovery. If a prerequisite is missing, revise it rather than executing a command you cannot interpret. Reading a procedure is not proof of practical mastery. For a missing remote environment, complete the local and synthetic parts and explicitly record the remote skills as pending.

## 3. Mental model: service health is a chain of dependencies

A remote service is an application or component accessible across a network. An API service often includes an accepting process, an HTTP listener, application routing, authentication, dependencies and workload readiness. A process supervisor such as systemd may start and monitor a process without knowing whether a specific business operation is working.

```text
Client vantage point                        Server vantage point
  resolve approved name                       service manager (systemd)
        |                                               |
  route / local policy                       service process and account
        |                                               |
  TCP to intended endpoint --> network --> interface / firewall
        |                                               |
  TLS identity (if HTTPS)                    bind address / listening socket
        |                                               |
  HTTP status and body <-------------------- application / dependencies
        |                                               |
  client UTC time, status, ID                scoped service event and UTC time
        +------------------- correlation -------------+
```

The diagram is conceptual: a load balancer, proxy, namespace, TLS terminator or tunnel may separate the apparent endpoint from the final application process. A client response from one replica does not prove another replica is healthy. Always identify the actual observed path and request scope before comparing results.

| Evidence | What it supports | What it does not establish |
|---|---|---|
| Verified SSH login | Administrative access to a verified host/account | Correct app port, app identity or API readiness |
| `ip route get` result | Kernel route lookup for given inputs | Packet delivery or return path |
| `systemctl is-active` | Manager reports unit active | All dependencies or application operations work |
| `ss` listener | A socket exists at that local endpoint in this namespace | External accessibility or correct app response |
| TCP connection accepted | A transport connection reached a listener | TLS identity, authorization or payload correctness |
| HTTP 200 | A completed response reports HTTP success | Expected JSON, readiness or correct model inference |
| Valid JSON with expected fields | This response meets the defined contract | Future uptime, all users' access or every function |
| Matching service log ID | Evidence from the same request, if identity and propagation are verified | Every internal action or a verified underlying cause |

For ML infrastructure, a server may accept HTTP while model weights are loading or an accelerator is unavailable. An inference result can be syntactically valid but semantically wrong. For data pipelines, an ingestion endpoint may be accepting requests while its downstream store is unavailable. The readiness contract must be designed for the service, and a functional verification must be a separate, authorized, non-destructive test. Do not send real prompts, customer records or model requests in this module.

### 3.1 Symptoms, hypotheses and verified causes

- **Observation:** A client obtained curl exit 28, with no usable response. Record time, target, deadline and path. This is not itself a firewall diagnosis.
- **Hypothesis:** An ingress rule blocks new TCP connections. Other explanations include routing, delays, server overload and proxy path differences.
- **Discriminating evidence:** From the approved server, inspect binding and local response; from the intended peer, compare a bounded request. Review the relevant authorized policy. A matching rule counter may support the hypothesis but a shared counter alone may not identify your request.
- **Verified cause:** A narrowly scoped, authorized change with a safe counterfactual test shows the hypothesized cause and explains the observations. If several conditions changed or the failure disappeared spontaneously, record uncertainty rather than claim causality.

A contributing factor (for example, high CPU) may coexist with a distinct failure (for example, incorrect TLS hostname). Do not confuse correlation with causation. Preserve observations before changes, unless immediate safety or containment takes priority under the incident owner.

## 4. Lab admission, authorization and resource limits

Two paths are provided. Path A is the primary remote workflow for an authorized two-VM lab. Path B is a local non-root equivalent for request/log correlation and diagnostic processing. Path B cannot pass remote-access, systemd, or remote-transfer gates.

| Requirement | Path A: isolated private VMs | Path B: isolated single host/guest |
|---|---|---|
| Accounts | Ordinary authorized test account; operator console | Ordinary test account |
| Network | Private virtual switch, no public ingress or unapproved forwarding | Loopback only, no public ingress |
| Service | Instructor-prepared private or loopback demo, known unit if systemd | Provided small Python fixture |
| Tools | OpenSSH, iproute2, curl, jq, GNU coreutils, optional nc/lsof/systemd | Python 3, Bash, iproute2, curl, jq, GNU coreutils |
| Recovery | Verified console, known-good SSH path, snapshot before mutation | Foreground fixture stop; new private workspace |
| Traffic | One known endpoint at a time; at most 10 requests per scenario counting failures | Same; guided path uses three requests plus one stopped-service test |

Before executing any steps:

1. Identify the authorized hosts, account, exact IP/hostname, SSH and API ports, protocol, unit name, approved log source, allowed time window and data-handling owner. Do not use the illustrative addresses as discovered values.
2. Verify the test account and host identity from the independent console channel. Check installed manuals and versions; do not add unknown package repositories or install services on your primary machine.
3. Confirm tool availability, no production traffic, no real credentials or sensitive payloads in the exercise, and approved private storage. Do not collect the entire journal, environment, SSH configuration, packet data or an application's full request bodies.
4. Prefer read-only inspection. Bounded active tests send traffic and may create logs; count them in the budget. Do not scan ports or repeatedly retry. Do not disable firewalls, host-key checks, TLS verification, SELinux or AppArmor. Do not modify routes or system services in this lesson.
5. For any optional later remediation, obtain owner approval, validate change/rollback and console availability before applying anything. Stop on unexpected identity, target, exposure, permissions or inability to restore the baseline.

Recommended local limits: 2-second connection deadline, 4-second curl transfer deadline, 8-second local SSH command deadline (plus termination grace, not a remote cancellation guarantee), at most 30 log records per narrow window, at most 16 KiB of synthetic log input per processing operation and 4 KiB per mock response. These are proposed lesson limits, not universal security guarantees. A line limit does not bound bytes; a time limit does not make a privileged operation safe. Treat unexpected sizes or untrusted records as stop conditions. Use no paid or third-party service.

In a fresh Bash shell on each participating lab machine:

```bash
umask 077
LAB_DIR=$(mktemp -d "$HOME/linux-net-lab.XXXXXXXX") && cd "$LAB_DIR" && export LAB_DIR
```

Check that the directory exists, is owned by your account and is private; if creation or `cd` fails, stop. Keep source and destination workspaces separate. A new empty directory prevents accidental overwrite. Use separate fresh directories for repeated exercises and never reuse a name containing existing evidence. Do not record private keys or user home paths in published output.

```bash
id -u
uname -r
for tool in ip ss curl jq timeout date sha256sum; do
    command -v "$tool" || printf 'missing: %s\n' "$tool"
done
curl --version | head -n 1
jq --version
```

For remote work additionally confirm SSH and scp client, authorized server and intended service manager. `systemctl --version` only identifies the utility, not whether the systemd manager is running. If using WSL, a container, a restricted user or non-systemd distro, read section 16 first. Do not elevate just to obtain otherwise inaccessible logs. Ask the service owner to provide a scoped sanitized export or mark the live requirement pending.

## 5. Path A — establish the client-side evidence

### 5.1 Inventory name resolution and route selection

Example topology (illustrative, not a configuration recipe): client `192.168.56.10/24`, server `192.168.56.20/24` on the approved isolated switch. A private service might be `192.168.56.20:8080`, or a deliberately private service `127.0.0.1:8080` in the server namespace. SSH often uses 22 but use the verified actual port. For HTTPS, retain the expected hostname and approved certificate trust; do not substitute an IP in a URL that requires hostname verification. If no approved name/DNS fixture exists, use the numerical private endpoint for the HTTP-only exercise and mark DNS testing pending.

In the client terminal, set `LAB_SERVER` and `LAB_NAME` from your approved inventory (not arbitrary external input). The following Bash block uses the values already set by the learner; stop if either is not the recorded lab target. Do not query unrelated names. Use `timeout` to bound name lookup.

```bash
timeout -k 1s 4s getent ahosts "$LAB_NAME"
lookup_rc=$?
printf 'lookup_rc=%s\n' "$lookup_rc"
ip route get "$LAB_SERVER"
route_rc=$?
printf 'route_rc=%s\n' "$route_rc"
```

For an IPv6 peer, use the correct address family and `ip -6 route get` where appropriate. Verify output `dev`, `src` and `via` against the topology. `getent` follows the system's configured lookup path; an application may use a different resolver or proxy. A correct lookup does not prove the returned endpoint serves the expected application. Route lookup is observational and does not send a packet to the destination. No automatic gateway or DNS edit is justified. A local DNS failure might be scoped to one application or proxy, so verify the actual request path before escalation.

If a separate transport check is necessary, use one `nc -z -w 2 "$LAB_SERVER" "$LAB_API_PORT"` on the known authorized TCP port only, with an outer deadline and after confirming the installed netcat variant. No scan, no UDP inference. A curl request may already provide the needed evidence; avoid an extra probe merely to complete a checklist.

### 5.2 Verify remote administrative access

Reuse the private, already verified `lab-ssh.conf` and known-hosts file from lessons 17–20. Keep the fresh diagnostic `$LAB_DIR` separate from the existing private SSH workspace. Set `SSH_CONFIG` to the exact approved absolute path of the existing reviewed `lab-ssh.conf`; do not copy private keys into the diagnostic workspace. Inspect effective `HostName`, `User`, `Port`, identity selection and host-key file locally; do not publish the complete configuration. Verify the host fingerprint independently before trusting it. Do not copy an unknown host key from an unverified network and treat it as proof.

```bash
ssh -F "$SSH_CONFIG" -G lab-server
```

Inspect locally, not in a shared transcript. Stop if destination/account/trust differs. Fresh login check (read-only remote command, active authorized network operation):

```bash
timeout -k 2s 8s ssh -T -F "$SSH_CONFIG" \
    -o BatchMode=yes -o StrictHostKeyChecking=yes \
    -o ConnectTimeout=3 -o ControlMaster=no -o ControlPath=none \
    -o ForwardAgent=no -o ClearAllForwardings=yes \
    lab-server 'id -un'
ssh_rc=$?
printf 'ssh_rc=%s\n' "$ssh_rc"
```

An agent-loaded approved test identity or other configured noninteractive auth must already work. Do not weaken policy to pass this command. `-T` avoids allocating a terminal; `BatchMode=yes` avoids interactive auth prompts, but is not proof of a particular authentication method. Disabling connection sharing here checks a fresh connection. `ClearAllForwardings=yes` prevents accidental configured port forwards for this diagnostic session. This is not the command to create a tunnel. `ConnectTimeout` bounds connection/initial handshake behavior, not full remote execution. The external `timeout` bounds the local client; if the connection is killed, remote process completion may be unknown. Remote commands below are read-only and preferably individually bounded on the remote side too. SSH generally propagates remote command status, or returns 255 for an SSH error; a remote command may itself return 255. A timeout wrapper can return 124 (deadline) or other statuses; do not treat these as a remote unit status.

Expected: username matches the authorized test account and exit status 0. If failure: distinguish route/DNS, TCP connect, host identity, auth, authorization and remote command status (lesson 27). Stop immediately for a host-key mismatch and use the approved console channel. If SSH is down but API responds, the application may still work; escalate the management-access issue separately. If SSH succeeds but API fails, continue at the application layer.

## 6. Path A — inspect the server and listening service

Use a verified server console or verified SSH session. In the remote shell, set `LAB_PORT` to the known service port after inventory. Do not assume it is 8080. Check it is a decimal port in 1024–65535 for the demo. Use the correct namespace; if a service is in a container, a host-level socket view may not show its socket. Use only an approved read-only container view if already taught/available; otherwise request the runtime owner's evidence. Do not enter unknown namespaces.

```bash
ip -br link
ip -br addr
ip route show
ip -6 route show
ss -ltn "sport = :$LAB_PORT"
ss -ltnp "sport = :$LAB_PORT"
```

These observations may contain internal addresses, PIDs or process names. Inspect locally, save only permitted fields under redacted labels. `ss -ltn` lists listening TCP sockets; `-p` requests process information, which can be restricted or absent. `lsof -nP -iTCP:"$LAB_PORT" -sTCP:LISTEN` is an alternative where installed. Correlate with the known service PID and user; never kill a process just because a port is listed. PID reuse and namespace visibility may matter. `ss` can return zero without any matching row. Verify the row, address, port and namespace, not just exit status.

Illustrative socket output:

```text
State  Recv-Q Send-Q Local Address:Port Peer Address:Port
LISTEN 0      128    127.0.0.1:8080    0.0.0.0:*
```

A loopback listener can be reached within that namespace, not directly via the server's private NIC address. If intentional (e.g. private Jupyter behind authorized SSH forwarding), this is correct. Do not change it to wildcard simply to make the remote check pass. If expected to be privately reachable from the client, verify deployment requirements before any change. `0.0.0.0` indicates IPv4 wildcard, not necessarily public access; `[::]` may have dual-stack implications. Firewall, routing, namespace and host policy affect actual accessibility.

For a routing hypothesis, inspect the server's selected route back to the inventoried peer using `ip route get "$LAB_CLIENT"` with the verified client address. Asymmetric routing, NAT and policy routing can affect the actual flow. Do not add routes as a diagnostic shortcut. If filter inspection is required, reuse lesson 28 for the selected firewall manager and get authorized rule evidence from its owner. No mutation in this lesson.

## 7. Path A — interpret systemd status and service state

A systemd unit describes an object managed by systemd; a service unit defines process execution and supervision. A service's unit name need not match the executable name. A system service is managed by the system manager; a user service is managed by the user's manager. Do not query the wrong manager. An enabled unit is configured for a startup relationship, not necessarily currently running; an active unit is not necessarily enabled, and active can mean `exited` for a oneshot service.

This example assumes an instructor-prepared **existing** `lab-demo.service`. Confirm its exact name first. Do not create or start a new system unit merely to satisfy the exercise. On the server:

```bash
systemctl status lab-demo.service --no-pager --lines=5
status_rc=$?
printf 'status_rc=%s\n' "$status_rc"
systemctl is-active lab-demo.service
active_rc=$?
printf 'active_rc=%s\n' "$active_rc"
systemctl show lab-demo.service --no-pager \
    -p LoadState -p ActiveState -p SubState -p MainPID \
    -p Result -p ExecMainCode -p ExecMainStatus
show_rc=$?
printf 'show_rc=%s\n' "$show_rc"
```

`status` is a human summary and may include recent logs, command lines and sensitive details; only inspect the instructor-approved unit privately. `is-active` returns zero if a queried unit is active (check one exact unit, not a wildcard). `show` exposes selected manager properties and is more suited to controlled inventory. Success of `show` indicates a query succeeded, not that the service is healthy. Check `LoadState` and expected unit identity. A nonzero status can reflect inactive/failed/missing manager or other conditions; interpret actual stderr and state; do not infer a root cause from a number alone. Service-type properties vary with version and state. `MainPID=0` can mean there is no current main process; `ExecMainStatus` is interpreted together with `ExecMainCode` and service type, and may be stale from a prior invocation. `Result` is manager state, not the HTTP result.

For an explicitly approved user unit, repeat with `systemctl --user` and corresponding `journalctl --user` commands. A remote session may not have access to the expected user bus; do not start a new manager or log in as root to work around it. If systemd is absent, use the known supervisor or foreground fixture, own process status and its controlled logs.

Illustrative cases:

| Load | Active/Sub | MainPID | Meaning and next observation |
|---|---|---:|---|
| loaded | active/running | 2400 | Running according to manager; inspect socket and actual API. |
| loaded | active/exited | 0 | Could be an intended oneshot; check unit type and expected contract. |
| loaded | failed/failed | 0 | Manager reports failure; inspect scoped result and logs. |
| not-found | inactive/dead | 0 | Check exact unit name and manager; no evidence of a crash yet. |

Do not run `restart`, `reload`, `reset-failed`, `daemon-reload` or enable/disable commands just to investigate. Restart may destroy useful state, interrupt ongoing jobs or fail to restore service. Do not clear logs. If a recovery operation is required, escalate through section 15 and use an independently verified plan.

## 8. Path A — compare local and remote application checks

Record a UTC start and end around each test. First compare the exact expected API endpoint from the client with the appropriate server-local endpoint. Use the existing lesson 34 checker for the approved loopback mock on the server; it deliberately accepts only `127.0.0.1` and approved paths. Do not change its destination guard for remote use. For a privately bound instructor-provided HTTP mock (separate from the loopback fixture), use the same transfer/HTTP/body checks in a private workspace with the verified URL. Do not use a public URL or bypass an organization's proxy. If the service is supposed to be reachable via an SSH tunnel, first verify the intended tunnel from lesson 24, not a public bind. A local request may use a different proxy, hostname, auth or backend; compare only equivalent requests and document differences.

One bounded example for an instructor-approved **HTTP-only** endpoint with a tiny trusted response. Before execution verify `$APP_URL` equals the recorded lab service URL including intended path `/health`. Use a fresh private directory with no `response.body`/`response.err`. On HTTPS use the approved hostname and trust, select `--proto '=https'` instead; keep verification enabled. The HTTP example uses the lab's approved direct network configuration, not a global proxy bypass. On loopback only, the lesson 34 checker explicitly uses `--noproxy '*'`. Do not run against arbitrary data or add credentials to the command.

```bash
# In a fresh private workspace; APP_URL is the inventoried lab HTTP URL.
date -u +'%Y-%m-%dT%H:%M:%SZ'
if meta=$(curl -q --proto '=http' -sS --connect-timeout 2 --max-time 4 \
    --max-filesize 4096 -o response.body \
    -w '%{http_code} %{time_connect} %{time_starttransfer} %{time_total}' \
    "$APP_URL" 2>response.err); then
    rc=0
else
    rc=$?
fi
printf 'curl_rc=%s meta=%s\n' "$rc" "$meta"
date -u +'%Y-%m-%dT%H:%M:%SZ'
if (( rc == 0 )) && [[ ${meta%% *} == 200 ]] && [[ -f response.body ]]; then
    bytes=$(wc -c < response.body)
    if [[ $bytes =~ ^[0-9]+$ ]] && (( bytes <= 4096 )); then
        timeout -k 1s 2s jq -es 'length == 1 and (.[0] |
          if type == "object" then .status == "ok" and
          (.request_id | type == "string") else false end)' response.body >/dev/null
        contract_rc=$?
        printf 'contract_rc=%s\n' "$contract_rc"
    fi
fi
```

This is an interactive diagnostic block, not a reusable production checker: absence of a contract verdict is not success; the last shell status does not encode the combined verdict. Preserve all three outcomes and inspect the exact contract. On older curl versions, `--max-filesize` may not cap an unknown-size transfer; use only the trusted tiny mock, and inspect staged bytes before slurping. No redirects or retries in this demonstration. Do not print raw body or stderr if it could contain confidential data. On the known synthetic fixture, a safe request-ID value can be extracted after schema and value checks. Timing values are cumulative seconds from curl start, not independent phase durations. Time to first byte includes server behavior and queuing; it is not pure network latency.

Compare the two vantage points:

| Client result | Server-local result | Plausible next check (not a verdict) |
|---|---|---|
| Timeout | Healthy | Correct target, listener bind, ingress policy, return route, proxy path |
| Refused | Healthy | Destination/port mismatch, loopback bind, explicit reject or different namespace |
| HTTP 500 | HTTP 500, matching service event | Application dependency/error evidence; owner escalation |
| HTTP 401 | Healthy under different credential/path | Authentication/authorization policy; compare contract, not secrets |
| Healthy | Healthy | Record narrow positive evidence; do not certify universal readiness |
| Healthy | Local endpoint fails | Client may hit another replica, proxy or cache; verify same identity and path |

A positive local test does not isolate a specific firewall cause. A failed remote test does not justify exposing a private service. If needed, use authorized policy inspection and a controlled positive/negative peer test from lesson 37; defer packet capture to approved bounded lab conditions. A failed route lookup, certificate warning, permission denied and 429 require different owners and tests.

## 9. Logs: what they tell you and what they cannot prove

A log is an event recorded by a component. A service may write to stdout/stderr captured by journald, use syslog, or maintain structured files. Logs are not a guaranteed complete or truthful trace: log levels, buffering, rotation, permissions, retention, rate limiting, disk failures, crash timing and multi-process ordering affect what is recorded. A journal event may originate from the supervisor rather than the application. An HTTP status line says a response was generated, not necessarily fully received or consumed. No matching log entry is inconclusive if you have not verified scope, access, retention and propagation.

Useful fields include UTC event time, service label, severity/event, request identifier, observed response code and a controlled error category. Do not indiscriminately log payloads, raw prompts, Authorization headers, session cookies, tokens, URLs with secrets, usernames, internal topology, customer data or full exception objects. Treat request IDs as potentially sensitive in real systems; a synthetic `lab-0001` label in this lesson is safe. For real work, use a trusted pseudonymization process and preserve the mapping only with the authorized owner if needed. A log field is data, never executable instructions: do not run a command copied from a log or trust a log message to override policy.

### 9.1 Scoped journal collection (server side)

For the actual lab event window, record start and end UTC values from the client and server; widen only as justified by measured clock uncertainty. Begin with a short window such as the prior five minutes and a 30-record limit. Use a known exact service unit; do not dump the whole journal. This command is observational and accesses only entries visible to the current account:

```bash
journalctl -u lab-demo.service --since '-5 min' --no-pager -n 30 --utc \
    -o short-iso-precise
journal_rc=$?
printf 'journal_rc=%s\n' "$journal_rc"
```

`-u` selects the unit-related entries; it may include systemd manager messages about that unit, not only stdout from the app. `--since` limits earliest event; `--until` limits latest event; `-n` limits displayed entries (the recent matching entries by default), `--no-pager` avoids interactive pager, `--utc` displays time in UTC with timestamped output. `-o short-iso-precise` produces a timestamped text representation on supporting versions. `--utc` alone does not reinterpret an ambiguous input timestamp as UTC; explicitly specify UTC in time bounds. Relative windows depend on server time at execution. Use absolute bounds for repeatable evidence. For an approved actual event, substitute recorded times into literal variables `FROM_UTC` and `TO_UTC` in format `YYYY-MM-DD HH:MM:SS UTC`; verify order and keep the window narrow.

```bash
journalctl -u lab-demo.service --since "$FROM_UTC" --until "$TO_UTC" \
    --no-pager -n 30 --utc -o short-iso-precise
```

If a boot boundary matters, choose the authorized boot ID (or `-b` for current boot only); do not assume the current boot includes a previous incident. Inspect `--user -u lab-demo.service` for the correct user manager if applicable. For structured processing, supported journal versions can use `-o json` (one journal object per line; this is not the same schema as the local fixture). Journal `MESSAGE` may be text, a structured representation, array or encoded bytes depending on the field and format; do not assume every message contains a parseable JSON object. `__REALTIME_TIMESTAMP` is the journal entry realtime timestamp in microseconds since epoch, not necessarily the application event timestamp. Do not export raw JSON journals; map only necessary approved fields after inspecting the schema. For example, a service may store the application's JSONL text inside `MESSAGE`; parse it only after checking type and trusting the fixture. Other records must be handled separately, not silently dropped if needed for diagnosis.

Journal access depends on account, ACLs, distro and service settings. Exit status and absence of entries must be interpreted with diagnostics and known permissions. A successful query can contain no entries; verify source, window, unit and access. Do not add yourself to broad privileged groups or use unrestricted sudo; ask the owner for a sanitized export. Use an external deadline for remote collection where needed. The record cap is not a byte cap; only use this exercise for small synthetic logs. For unknown/high-volume logs request a provider-side bounded export with size and privacy constraints instead.

### 9.2 File-based logs and supervisor alternatives

For a known lab-owned `events.jsonl` file in the private workspace, use an explicit path (not a glob). Check it is a regular file under your ownership and not a symlink; confirm writers are stopped or the snapshot is stable before taking a hash. Use `stat` or `wc -c` for size and `tail -n 30 -- events.jsonl` only after confirming the file is small and synthetic. `tail` reads the last lines, not a reliable time filter. Rotation may move records to an earlier file; confirm the precise authorized file and time window. Do not recursively enumerate `/var/log`, read other users' logs, use indefinite `tail -f`, or process unbounded content.

A service can log UTC events directly to a JSONL file or foreground stdout. For environments without systemd, the local fixture in section 11 provides a controlled application-event stream and listener evidence. It does not simulate systemd supervision or demonstrate journal access. In production, forward requests for missing evidence to the service owner, rather than modify logging configuration mid-incident without approval.

## 10. Correlating timestamps and request identifiers

UTC (Coordinated Universal Time) is a shared representation, not proof of synchronized clocks. Timezone changes change the display of an instant; skew is a difference between clocks. `date -u +'%Y-%m-%dT%H:%M:%S.%3NZ'` prints UTC with millisecond precision on GNU date. Precision of formatting is not accuracy. Time sync status may be investigated with previously taught `timedatectl` or `chronyc` on supported hosts; do not adjust the clock during diagnosis. Capture the client's request start/end and server's event time; consider clock uncertainty and request-ID propagation.

Worked example (theoretical): a client at UTC+05:30 records 15:30:00.250 local time on a particular date. Subtract 5 h 30 min = 10:00:00.250 UTC on that date. Server reports 10:00:00.370 UTC. Difference = 120 ms between timestamps, not a measured one-way network delay. If the server clock is ahead by 80 ms, the corrected difference is approximately 40 ms, assuming the offset is known and stable; it still includes any application processing and measurement boundaries. Clock drift can make correction unreliable. If the client records a start 10:00:00.250 and completion 10:00:00.450, elapsed wall-clock difference is 200 ms provided there was no clock step. Use curl's measured elapsed duration for the request rather than infer it from cross-host event timestamps. A server log may occur after a client receives bytes or before it completes; buffering affects arrival order.

Request ID is a correlation label, not a security token. It may be created by the client, proxy or application; confirm who assigns it and whether it is propagated across hops. Some systems use separate trace IDs, spans or retries with a reused ID. A single ID is not necessarily globally unique; correlate service, environment, instance, attempt and time where available. Do not invent or assume missing IDs. In this lesson the instrumented local fixture returns one ID per request and logs the same ID in a bounded stream; IDs repeat across fixture restarts, so record run identity separately. A match does not prove exactly-once processing or successful business completion.

## 11. Path B — controlled local service with request-correlated logs

The earlier lesson's mock API intentionally suppresses default request logging. Here the separate synthetic fixture demonstrates one narrow application log format and request-ID propagation, not real authentication, rate limiting, model execution or systemd. It binds only IPv4 loopback on an ephemeral port, accepts a few synthetic GET paths, logs only allowlisted fields and uses a bounded socket timeout. Run as an ordinary account in an isolated lab, never on a public/shared server. Do not supply real credentials. Python is only a supplied fixture; you do not need to know Python programming yet.

Save the following code as new `log_demo.py` in the private workspace. The diagnostic run label is the fresh workspace itself; never merge logs from different runs without recording provenance. The fixture logs `response_written` only after a successful write and flush to the local socket, not proof of client delivery. `request_id` identifies each handled request in this run, and the safe event category is part of the fixture contract. The program emits the port on stderr and only JSON events on stdout. Errors may appear on stderr; inspect only synthetic output privately.

```python
import datetime
import http.server
import itertools
import json
import sys

counter = itertools.count(1)
CASES = {
    "/health": (200, "ok", "healthy"),
    "/unready": (200, "degraded", "not_ready"),
    "/error": (500, "error", "synthetic_failure"),
}

class Demo(http.server.BaseHTTPRequestHandler):
    def setup(self):
        super().setup()
        self.connection.settimeout(3)

    def log_message(self, *args):
        pass

    def do_GET(self):
        code, state, reason = CASES.get(self.path, (404, "error", "missing"))
        rid = f"lab-{next(counter):04d}"
        data = json.dumps({"status": state, "request_id": rid}).encode("utf-8")
        self.send_response(code)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(data)))
        self.end_headers()
        self.wfile.write(data)
        self.wfile.flush()
        stamp = datetime.datetime.now(datetime.timezone.utc).isoformat(timespec="milliseconds")
        print(json.dumps({"ts": stamp.replace("+00:00", "Z"),
                          "service": "lab-demo", "request_id": rid,
                          "event": "response_written", "http": code,
                          "category": reason}), flush=True)

with http.server.HTTPServer(("127.0.0.1", 0), Demo) as server:
    print(f"PORT={server.server_port}", file=sys.stderr, flush=True)
    try:
        server.serve_forever()
    except KeyboardInterrupt:
        pass
```

Terminal A: use the new private workspace, no existing `events.jsonl`; use noclobber for the new output file. Start in the foreground and note the port printed on stderr. Stop with Ctrl-C once the requested cases complete, or allow the deadline to end it. The socket timeout is not a guarantee of total request lifetime; the outer process deadline bounds the fixture.

```bash
cd "$LAB_DIR" && (set -o noclobber; timeout -k 2s 180s python3 log_demo.py >events.jsonl)
```

Terminal B: enter the same fresh workspace. Enter the actual printed port; verify the listener row belongs to this fixture, not another process. Only then proceed. No other listeners, no wildcard bind, no external requests.

```bash
read -r -p 'Actual fixture port: ' PORT
if [[ $PORT =~ ^[1-9][0-9]{0,4}$ ]] && (( PORT >= 1024 && PORT <= 65535 )); then
    ss -ltn "sport = :$PORT"
else
    printf 'Invalid port; stop.\n' >&2
    unset PORT
fi
```

### 11.1 Collect a request with its ID and verdict

The following small Bash script uses the same exact-health contract as lesson 34, plus a stricter synthetic ID format and a separate metadata record for correlation. Unlike the earlier general fixture, these paths always return a known tiny JSON object. It performs one request and emits a single safe JSON record on successful collection; verdict failure remains a nonzero exit status even when evidence is emitted. Raw errors/body are not published. Save as a new `observe_request.sh`. A successful collector exit means the narrow health contract passed; a nonzero status does not mean the network or application root cause is known. Use one request at a time, no retries. The script stages files only in its own private temporary directory. A process kill or cleanup error can leave temporary files; inspect owned paths, do not bulk-delete.

```bash
#!/usr/bin/env bash
umask 077
if (( $# != 2 )); then exit 64; fi
port=$1
path=$2
if ! [[ $port =~ ^[1-9][0-9]{0,4}$ ]] || (( port < 1024 || port > 65535 )); then exit 64; fi
case $path in /health|/unready|/error|/missing) ;; *) exit 64 ;; esac
for tool in curl jq timeout date mktemp wc rm rmdir; do
    command -v "$tool" >/dev/null || exit 13
done
work=$(mktemp -d) || exit 13
cleanup() {
    local rc=$?
    if ! rm -f -- "$work/body" "$work/error" || ! rmdir -- "$work"; then
        printf 'cleanup_failed\n' >&2
        if (( rc == 0 )); then rc=13; fi
    fi
    exit "$rc"
}
trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM
start=$(date -u +'%Y-%m-%dT%H:%M:%S.%3NZ') || exit 13
if meta=$(curl -q --noproxy '*' --proto '=http' -sS --connect-timeout 2 \
    --max-time 4 --max-filesize 4096 -o "$work/body" \
    -w '%{http_code} %{time_total}' "http://127.0.0.1:$port$path" 2>"$work/error"); then
    curl_rc=0
else
    curl_rc=$?
fi
end=$(date -u +'%Y-%m-%dT%H:%M:%S.%3NZ') || exit 13
read -r http total extra <<< "$meta"
if ! [[ $http =~ ^[0-9]{3}$ && $total =~ ^[0-9]+([.][0-9]+)?$ && -z $extra ]]; then exit 13; fi
rid=''
state=''
verdict=transfer_failed
result=10
if (( curl_rc == 0 )); then
    verdict=body_failed
    result=12
    [[ -f $work/body ]] || exit 13
    bytes=$(wc -c < "$work/body") || exit 13
    if [[ $bytes =~ ^[0-9]+$ ]] && (( bytes <= 4096 )); then
        if parsed=$(timeout -k 1s 2s jq -ces '
          if length == 1 and (.[0] | type == "object") then
            .[0] | select((.request_id | type == "string") and
              (.status | type == "string")) |
            select((.request_id | test("\\Alab-[0-9]{4}\\z")) and
              (.status == "ok" or .status == "degraded" or .status == "error")) |
            {request_id, status}
          else empty end' "$work/body" 2>"$work/error"); then
            rid=$(jq -r '.request_id' <<< "$parsed") || exit 13
            state=$(jq -r '.status' <<< "$parsed") || exit 13
        else
            parse_rc=$?
            case $parse_rc in 2|3|124|125|126|127|137) exit 13 ;; esac
        fi
    fi
    if [[ $http != 200 ]]; then
        verdict=http_failed
        result=11
    elif [[ $state == ok && -n $rid ]]; then
        verdict=healthy
        result=0
    fi
fi
# HTTP is kept as a string to preserve curl's 000 indicator.
jq -cn --arg start "$start" --arg end "$end" --arg path "$path" \
    --arg http "$http" --arg total "$total" --arg rid "$rid" --arg state "$state" \
    --arg verdict "$verdict" --argjson curl_rc "$curl_rc" \
    '{start_utc:$start,end_utc:$end,path:$path,http:$http,total_s:($total|tonumber),
      request_id:$rid,status:$state,verdict:$verdict,curl_rc:$curl_rc}' || exit 13
exit "$result"
```

The script separates curl status, HTTP status and body semantics. `jq -s` consumes the tiny response and verifies exactly one object; `-e` provides a meaningful result status. `test` uses absolute string anchors (`\A` and `\z` in the regex) to match only the fixture's ID syntax (not an actual security guarantee). `--arg` treats strings as data; `--argjson` is used only for the captured numeric exit status. Expected curl `000` is not an HTTP status: it means no usable HTTP response code in this result. A body from a partial transfer is never trusted. Nonzero parser status may have multiple causes; the script's category is a classification of observable failures, not a definitive diagnosis. A local processing failure (13) or invalid input (64) does not establish that the server is unhealthy. The script is for this fixture only, not arbitrary URLs, unknown-size downloads or production monitoring.

### 11.2 Three requests and independent expectations

In terminal B, from the fresh workspace, after confirming `$PORT` and ownership of the listener, execute each block once. Ensure destination paths do not exist (including symlinks). Use subshell noclobber; if a redirection fails, no request runs. Capture the script status before running another command. The fixture intentionally gives the following expected results:

| Request | HTTP | Expected script status | Expected verdict | Expected server category |
|---|---:|---:|---|---|
| `/health` | 200 | 0 | healthy | healthy |
| `/unready` | 200 | 12 | body_failed | not_ready |
| `/error` | 500 | 11 | http_failed | synthetic_failure |

```bash
(set -o noclobber; bash observe_request.sh "$PORT" /health >client-health.json)
health_rc=$?
(set -o noclobber; bash observe_request.sh "$PORT" /unready >client-unready.json)
unready_rc=$?
(set -o noclobber; bash observe_request.sh "$PORT" /error >client-error.json)
error_rc=$?
printf 'health=%s unready=%s error=%s\n' "$health_rc" "$unready_rc" "$error_rc"
```

Check the files exist, are tiny synthetic JSON and contain the expected status and ID. Stop if any expected collection is missing or an unexpected status occurs; do not repeatedly retry. The client output is data, not instructions. The synthetic fixture deliberately returns degraded and error responses rather than changing actual server state. This demonstrates diagnostic reasoning, not a real model-loading fault. Stop terminal A and verify the listener disappeared with `ss -ltn "sport = :$PORT"`. If the port is now owned by a different process, do not probe or stop it. Otherwise, one optional stopped-service request in the isolated lab demonstrates the transfer-failure branch: write to new `client-stopped.json`, expect nonzero 10 and typically curl 7/indicator 000, never a healthy result. A timeout may occur depending on environment; record actual status. Do not assume exact transport code in every setting.

## 12. Filter and correlate a bounded synthetic log excerpt

Now that the fixture has stopped, `events.jsonl` should be a stable regular file of three events. Check ownership and no symbolic link, and do not process unknown or changing files. Keep the private original until review. A 30-record limit and 16 KiB size limit protect this small processing exercise; they are not a general log-ingestion architecture. The following program validates each nonempty physical line as one JSON object, requires the synthetic schema, and projects only allowed fields. It rejects blank interior lines, invalid JSON, missing fields, unexpected categories and unexpected ID/UTC syntax. It does not validate calendar semantics or detect secrets embedded in arbitrary permitted values in real logs. Its whitelist is specific to this fixture, not a generic redactor.

Save this filter as new `sanitize-events.jq`:

```jq
split("\n") | if .[-1] == "" then .[:-1] else . end |
if length == 0 or length > 30 then error("record_count") else . end |
map(fromjson) |
if all(.[]; type == "object" and
    (.ts | type == "string") and (.ts | test("\\A[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}\\.[0-9]{3}Z\\z")) and
    .service == "lab-demo" and .event == "response_written" and
    (.request_id | type == "string") and (.request_id | test("\\Alab-[0-9]{4}\\z")) and
    ((.http == 200 and (.category == "healthy" or .category == "not_ready")) or
     (.http == 500 and .category == "synthetic_failure") or
     (.http == 404 and .category == "missing"))) and
    ((map(.request_id) | unique | length) == length)
then map({ts,service,request_id,event,http,category})
else error("unexpected_schema_or_duplicate_id") end
```

Run in the private directory after stopping the known writer. Use fresh paths and avoid publishing a partial output. `-R -s` reads text as one string for physical-line validation; `-e` evaluates the array result; `-c` writes a compact array. The output is JSON array, not JSONL. Any parser failure leaves only a staged file; discard it after review. Do not print unknown parser errors into a shared report.

```bash
if [[ -f events.jsonl && ! -L events.jsonl && -O events.jsonl && \
      ! -e sanitized.part && ! -L sanitized.part && \
      ! -e sanitized.json && ! -L sanitized.json ]]; then
    bytes=$(wc -c < events.jsonl)
    if [[ $bytes =~ ^[0-9]+$ ]] && (( bytes > 0 && bytes <= 16384 )); then
        if (set -o noclobber; timeout -k 1s 2s jq -Rcse -f sanitize-events.jq events.jsonl >sanitized.part); then
            mv -n -- sanitized.part sanitized.json
        else
            printf 'Log validation failed; do not publish staged data.\n' >&2
        fi
    fi
fi
```

Check `sanitized.json` exists, `sanitized.part` is absent, the actual projected array is correct, and there are exactly the expected records. GNU `mv -n` can report success even when a destination already exists, so verify the source disappeared and the intended new file is present. In a fresh private directory there should be no other writer. This block is interactive; no final shell status alone proves publication. If any prerequisite fails, stop. Before creating any transfer artifact, inspect the entire small sanitized file privately; unexpected fields, values or event counts require review. Do not assume that deleting named secret fields is adequate redaction for real text logs. The safer pattern is data minimization, allowlisted export, human review, restricted access and escalation if uncertain.

### 12.1 Match the exact request rather than a substring

`grep` can be useful for simple text triage, but a substring can match an unrelated ID or payload. A structured equality query is more precise. The client record from `/unready` should match exactly one `lab-demo` event, HTTP 200, category `not_ready`. Use the observed client ID and record both paths; do not assume it is always lab-0002 if the request order differed. This guided query uses one known synthetic client file and the stable sanitized array; keep both tiny. It checks exact match cardinality and code agreement before returning the allowlisted event. Missing/duplicate or mismatched data is failure, not healthy.

```bash
timeout -k 1s 2s jq -ce --slurpfile client client-unready.json '
  if ($client | length) != 1 then error("client_count") else
    $client[0] as $c |
    if ($c.request_id | type) != "string" or $c.request_id == "" then error("no_id") else
      map(select(.service == "lab-demo" and .request_id == $c.request_id)) |
      if length == 1 and (.[0].http | tostring) == $c.http then
        .[0] | {request_id,ts,http,category,event}
      else error("missing_duplicate_or_mismatched_event") end
    end
  end' sanitized.json
correlation_rc=$?
printf 'correlation_rc=%s\n' "$correlation_rc"
```

Expected for this fixture: one event with category `not_ready`, HTTP 200 and the same ID. Verify actual client verdict `body_failed`, exact ID and category independently. Repeat conceptually for `/health` and `/error`, then practise one independent variant. Request correlation establishes a matching event in the same controlled run; it does not prove that every event was retained, that clocks are synchronized or that a real application is unhealthy for the same reason.

If you compare timestamps, check the logged event falls within a plausible request window allowing for post-write logging and clock uncertainty. Do not require strict ordering of log delivery across machines. For a missing request ID, record `unmatched`; do not manufacture a mapping from proximity alone. When real services emit different timestamp formats, normalize using the original timezone and preserve provenance before sorting. Avoid blindly converting microseconds to milliseconds (divide by 1,000) or interpreting seconds as milliseconds (multiply by 1,000 only when units are known).

## 13. Secure diagnostic artifact transfer and integrity verification

A useful evidence bundle is small, minimal, reproducible and scoped: include the approved sanitized events, a client-side verdict summary, UTC window, evidence classifications, tool versions and a note about limitations. Do not send raw application logs, secrets, private keys, packet captures or the entire workspace. Separate raw private evidence from published evidence. Redaction precedes transfer. The synthetic local path below rehearses the integrity principle; the actual remote transfer uses the established SSH path from SC05.

On the **source** lab server after validation, from the directory containing the stable reviewed `sanitized.json`, create a new manifest (only after confirming it is the intended file):

```bash
(set -o noclobber; sha256sum -- sanitized.json >sanitized.sha256)
manifest_rc=$?
printf 'manifest_rc=%s\n' "$manifest_rc"
wc -c -- sanitized.json
```

Review manifest contains one expected digest and filename. Independently record the expected hash and size through the verified channel; do not trust an arbitrary supplied manifest or follow unexpected paths in it. The digest identifies bytes, not accuracy, provenance by itself or proof of safe content. A compromised source can alter both file and manifest. SSH host identity plus authorized source, prior digest observation and reviewed scope are essential. Keep raw data on its originating system according to retention policy.

**Remote exercise (Path A only):** Have the authorized server owner prepare a new private `stage-out` directory in the test account's home with only the reviewed `sanitized.json` and `sanitized.sha256`. Verify both names, size and permissions through the approved server session. The local client prepares a new empty diagnostic directory, with the reviewed `$SSH_CONFIG` path available. Copy only those two exact names; do not use recursive transfer or wildcards. Ensure the host alias is verified and the identity policy is the same as before. The commands use an external local deadline; unknown completion requires inspection rather than an automatic overwrite. Do not use legacy protocol merely to fix an error. If an existing path is present, create a fresh directory, not an overwrite. For older OpenSSH check version-specific scp behavior in lesson 22.

```bash
timeout -k 2s 12s scp -F "$SSH_CONFIG" -o BatchMode=yes \
    -o StrictHostKeyChecking=yes -o ConnectTimeout=3 \
    -o ControlMaster=no -o ControlPath=none -o ForwardAgent=no \
    lab-server:stage-out/sanitized.json ./sanitized.json
copy_rc=$?
printf 'copy_rc=%s\n' "$copy_rc"
```

Only after status 0 and checking exact destination path and size, copy the manifest into a new name using the same restrictions:

```bash
timeout -k 2s 12s scp -F "$SSH_CONFIG" -o BatchMode=yes \
    -o StrictHostKeyChecking=yes -o ConnectTimeout=3 \
    -o ControlMaster=no -o ControlPath=none -o ForwardAgent=no \
    lab-server:stage-out/sanitized.sha256 ./sanitized.sha256
manifest_copy_rc=$?
printf 'manifest_copy_rc=%s\n' "$manifest_copy_rc"
```

For the approved manifest containing exactly `sanitized.json`, verify the expected file and hash before checking with `sha256sum -c` (a malicious manifest could reference unrelated paths). Compare to the digest recorded independently from the source and validate the content contract again. A failed copy can leave a partial file; never publish it or blindly rerun into the same path. Use a fresh staging directory after inspecting your own failed artifacts. For the local alternative, rehearse the same check with an owned new directory and two tiny copies, not an actual remote transfer. Verify success, then create a deliberately modified *separate* copy and demonstrate rejection by the original digest. Do not alter the valid evidence file.

```bash
sha256sum -- sanitized.json
sha256sum -c -- sanitized.sha256
verify_rc=$?
printf 'verify_rc=%s\n' "$verify_rc"
```

If the actual source digest and destination digest disagree, stop; investigate wrong path, incomplete transfer or source mutation. Do not trust the manifest just because the copy exited zero. A local checksum exercise cannot satisfy the remote secure-transfer competency.

## 14. Diagnostic matrix and integrated reasoning

Use this supplied matrix as a guided runbook starter, not universal truth. Every outcome is an illustrative scenario unless you reproduce it in the admitted lab. Do not create real TLS, routing, firewall or credential failures on the primary machine.

| Symptom | Evidence to collect | Safe next action / owner | Do not conclude |
|---|---|---|---|
| DNS failure | approved `getent`, actual name, resolver/proxy context, curl code 6 | verify expected mapping, escalate to resolver/network owner | entire DNS system down |
| No suitable route | route lookup, actual interface and peer prefix | compare approved topology, escalate routing issue | app crashed |
| TCP refusal (often curl 7) | exact target/port, server listener, matching policy | verify bind and service owner; distinguish reject from no listener | definitely firewall |
| Timeout (curl 28) | phase timing, actual deadlines, local/peer response, scoped policy | isolate phase, consider load/path, stop retries | definitely congestion or drop |
| TLS cert mismatch/untrusted (often curl 60) | expected hostname, approved trust, cert/time evidence from lesson 15 | stop and notify trust/service owner; keep verification enabled | TLS should be disabled |
| SSH host-key mismatch | independently verified host identity | stop; verify approved rotation/rebuild | safe to remove key blindly |
| SSH permission denied | expected account, identity selection, permitted auth evidence | use approved recovery channel | server unreachable |
| HTTP 401 | status and approved auth contract | verify credential configuration without sharing secrets | invalid password conclusively |
| HTTP 403 | status, authorization policy and relevant event | escalate access policy; no probing for bypass | network-layer firewall denied |
| HTTP 429 | status, retry policy and quota contract | stop or bounded policy-approved retry for safe GET only | automatic retries are free |
| HTTP 500 | exact response, matching request event, dependency evidence | service owner investigation | known dependency failed without evidence |
| HTTP 200 degraded | exact JSON field/value, matching event, readiness contract | app owner checks readiness; avoid restart by default | healthy because 200 |
| HTTP 200 healthy | correct transfer, exact status, JSON semantics | record narrow verified result; separate functional check | all functions/replicas/users healthy |

Worked incident (simulated): client request to `/unready` completed in 0.205 s, HTTP 200, `status=degraded`, ID `lab-0002`. Server-local equivalent test also returned degraded under the same contract; matching log contains `category=not_ready`. Evidence supports readiness failure in the synthetic service, not a transport failure. It does not establish why a real model is unready. In a real environment, service owner must inspect model loading, dependency health, resource limits or deployment state. If the fixture is documented to intentionally return degraded, that controlled behavior explains the synthetic case. If the client instead timed out with no request ID, we cannot match it to the logged event solely using nearby time. Record as unresolved.

For measurement questions, reuse lesson 31 rather than create a bandwidth benchmark. Suppose cumulative curl connect=0.010 s, first byte=0.210 s, total=0.230 s. Time from connect to first byte = 0.200 s; from first byte to completion = 0.020 s; total = 230 ms. Those differences include more than network time. If the server event is timestamped later than client completion, buffering or clock differences may explain it. Do not derive one-way latency without appropriate measurement. If 9 out of 10 bounded observations meet a contract, sample pass rate is 90%, not proof of long-term availability/SLO. Do not inflate samples merely to claim reliability; count failures and report scope.

## 15. Safe remediation, escalation and post-remediation verification

The default activity is observation. Real service modification is a separate change decision. If a private service is healthy locally but blocked remotely, first confirm the intended access design. Correct action may be to use an already approved tunnel, not open a port. If the owner identifies incorrect config or a failed service dependency, a change plan must state exactly what, why, who approves, expected impact and rollback. If credentials are compromised, security containment may supersede routine availability work; use the incident/security owner. Never hide a host-key warning or erase logs to make a runbook pass.

```text
Record symptom and scope
       |
Verify identity and compare client/server observations
       |
Collect minimal, time-scoped events and test hypothesis
       |
Enough evidence for an approved safe change?
   no --> escalate with uncertainty and next discriminating test
   yes -> baseline + backup + known recovery route + change approval
       |
One controlled change by authorized owner
       |
Verify fresh admin path, correct listener, intended client, app contract,
required negative case, relevant logs and functional result
       |
Failure or unexpected exposure? -> stop, rollback via approved console, escalate
       |
Success? -> document observed recovery and unresolved risks
```

In this lesson do not change unit files, reload or restart services, update firewall/SSH policy, change clocks, increase resource limits or perform destructive tests. The local fixture stop/restart is an owned disposable workload and is not production remediation. For the separate project, if an authorized change is needed, preserve baseline state and evidence first, validate syntax, verify safe administrative access, use the relevant earlier lesson's approved change and rollback plan, and retest independently. A restart can mask evidence, duplicate workload or lose in-memory state; it does not prove root cause. Do not rerun unknown state-changing remote commands after an SSH interruption.

Independent post-remediation checks use the original approved client path and contract, not only the server loopback; include exact status and application semantics, fresh management access when relevant, expected negative exposure/access controls, time-stamped evidence and cleanup. Reuse known good and known bad fixtures, record every attempt, no unlimited retries. A recovery of one request does not establish sustained availability. If a cause was not verified, say `recovered; cause unresolved` instead of retrospectively inventing one.

## 16. Compatibility, safety and engineering trade-offs

| Environment | Implication | Safe alternative |
|---|---|---|
| Native systemd Linux or VM | systemd/journal available only if actual manager and access are present | inspect exact authorized unit |
| Non-systemd distro | different supervisor, no systemd manager | supervisor's scoped status or owned foreground process logs |
| Rootless container | host and container namespace, PID visibility and log routing differ | inspect approved runtime context or request owner's export |
| WSL | network mode and Windows/Hyper-V controls may differ; systemd support depends on configuration | local fixture in approved isolated environment, no host policy change |
| Shared server | access/logs and other workloads are sensitive | no privileged enumeration; service-owner export only |
| Cloud VM | cloud network controls, proxies and billing may differ from host firewall | local VMs first; no public resources required |

Tool options vary with distribution and version. `ss -p` may omit details without permissions. `journalctl --utc`, output modes and timestamps must be checked with installed help; old versions may differ. For a user unit, use matching manager/context, not arbitrary sudo. If `jq`, `curl`, SSH or Python is unavailable, use the documented example/supplied synthetic evidence, record the missing capability and defer live competency. Do not install packages or use root just to reproduce a screenshot. A private IP is not necessarily isolated. Verify actual routing and access policy.

Trade-offs:

- More logs can increase diagnostic detail but consume disk, expose private data and add processing overhead. Collect only the necessary window and fields; protect and expire raw logs.
- More frequent health checks improve detection only if the check is useful; they can create traffic, inference cost, rate-limit pressure or load. Use cheap bounded readiness signals and separately authorized functional tests.
- A deep functional check may validate more than a TCP check but can have side effects or require credentials. Use a read-only synthetic contract now; later design production health endpoints around workload and cost.
- Centralized monitoring improves correlation but introduces access control, storage, ingestion and retention requirements. These are downstream topics, not a reason to build an observability platform here.
- Automated remediation may reduce outage duration yet worsen an incident if evidence is ambiguous. At this stage prefer documented human-approved actions, minimal changes and verified rollback.

Industry handoffs: software/backend engineering uses service contracts and failure layers; data engineering reuses integrity manifests and scoped pipeline diagnostics; DevOps/SRE uses unit states, evidence and runbooks; AI/MLOps uses readiness and model-loading diagnostics; agentic systems later reuse evidence-bound escalation and human approval; AI infrastructure later extends resource and performance diagnosis. No claim of production readiness follows from this single lesson.

## 17. Evidence, documentation and cleanup

Use one private record per investigation. The following template is a proposed lesson evidence contract, not an observed report.

```text
Investigation ID / run label:
Authorization, allowed endpoints and account (redacted labels):
Expected topology, namespace and service contract:
UTC start/end, timezone, clock uncertainty:
OS, tools and versions:
Request cap / timeouts / log limits:
Observation #, vantage point, exact approved command (redacted):
Expected behavior / actual exit status / actual sanitized result:
HTTP status, contract verdict, request ID (synthetic or approved pseudonym):
Service manager state / listener binding / scoped log event:
Evidence classification: actual / documented / illustrative / simulated / pending
Hypothesis / competing hypothesis / discriminating test:
Confirmed cause (or unresolved):
Approved action or escalation owner:
Post-action positive and negative verification:
Transferred artifact names, recorded source hash, verified destination hash:
Unverified layers, exclusions and limitations:
Cleanup, recovery and evidence retention status:
```

Document not only successful observations, but also failed and blocked tests, no-data outcomes and what they do not establish. Keep raw timestamps and evidence privately with permission; publish only redacted minimal results. Never put actual secrets into this template. An exact checksum verifies bytes, not meaning or authenticity. For the local lab, record actual script exits, matched ID, event category and source/destination digest; mark remote SSH/systemd and remote transfer pending. The learner's result is not assumed to equal the expected example.

Cleanup: stop only your foreground fixture (Ctrl-C or deadline); verify no own listener remains. If a tunnel was used, terminate only the approved test tunnel and verify local listener removed. Do not kill arbitrary PIDs or `killall`. Keep required sanitized evidence in private storage until assessment; remove only named disposable lab artifacts in the verified owned workspace when allowed. Do not delete journals or server logs. If a temporary checker directory remains after forced termination, inspect ownership and exact path before cleanup. Use the owner-approved retention rule, not blanket deletion. Any authorized configuration change in a later project must be restored or documented according to its change plan, with fresh access and service verification. Record `cleanup complete`, `partial` or `pending`; do not infer restoration from a successful removal command.

## 18. Independent practice — attempt before requesting solutions

Complete the following in an authorized environment or on supplied hypothetical data. Predict before testing. The guided exercises above are not complete answers to these independent tasks.

1. Draw client → proxy (if applicable) → server → listener → app → dependency and label where each of five diagnostic observations is made. Explain why evidence from one point cannot prove the full path.
2. Given `ActiveState=active`, `SubState=exited`, `MainPID=0`, decide what additional service configuration and functional evidence you need. Do not assume failure or health.
3. For a private lab service, compare a server-local response with a permitted remote client result. Explain how a loopback-only bind could be intentional; use a verified path and no exposure change. If no VM, draw predicted observations and mark pending.
4. Create a separate small synthetic JSONL fixture with two safe request IDs and an extra unexpected field. Demonstrate that your export retains only necessary fields. Add a malformed line and verify refusal; do not modify the original good file.
5. Supply a client record with a missing or incorrect ID and explain what evidence is required to establish correlation. Test the failure behavior using a separate synthetic copy.
6. Convert a local timestamp at UTC+05:30 and a UTC timestamp representing the same instant; calculate a cross-host difference under specified skew and explain why it is not a measured one-way delay.
7. Given three cumulative curl timings, calculate the connection-to-first-byte and first-byte-to-completion durations. State at least two competing explanations for a slow first byte.
8. Build your own symptom/evidence/escalation matrix for DNS failure, TCP refusal, TLS mismatch, 401, 429, 500, 200-degraded and healthy. Include an explicit stop condition and avoid automatic retries.
9. Collect a short approved unit-scoped journal excerpt using actual UTC bounds; if no manager or rights, use a supplied file-based log and document the missing gate. Explain the effect of log rotation or a reboot on evidence completeness.
10. Transfer a tiny approved sanitized artifact using the verified lab SSH path, compare digest to independently recorded source, and prove rejection of a deliberately modified separate copy. No real data. Local fallback is partial evidence only.
11. Design a change-and-rollback plan for an incorrect service bind that meets an explicit private-access requirement. Do not implement on the primary host; identify a safer alternative if the service was intentionally private.
12. Produce a one-page runbook for a synthetic AI inference service returning HTTP 200 with degraded state. Include a competing hypothesis, matching evidence, safe owner escalation, independent post-recovery checks, limits and cleanup. Explain your conclusions without relying on memorized commands.

## 19. Mastery gate and downstream handoff

A proposed lesson-level gate: pass each mandatory outcome using actual approved evidence or record the practical item as pending. No numerical grade is assumed from the original roadmap. The theoretical assessment is separate from execution and the upcoming module-level mastery assessment. Passing one local exercise cannot certify all remote skills.

| Competency | Required evidence |
|---|---|
| Layered diagnosis | Correct independent matrix with eight required cases, observations distinguished from causes |
| Verified remote access | Fresh authorized SSH login with expected account and host trust, actual status; pending if no VM |
| Network and service inspection | Actual relevant route, listener/binding and owner or explicit visibility limitation; manager state with correct scope or supported alternative |
| Application health | Correct expected healthy and degraded/error outcomes using transfer/status/body contract; same intended client and server paths in remote exercise |
| Log collection | Scoped UTC window and unit/file evidence; no secrets; verified access and retention limits |
| Correlation | One correct ID match and one rejection of missing/mismatched evidence; time calculations and uncertainty explained |
| Integrity | Reviewed sanitized evidence, source digest and independently verified destination; actual remote copy required for remote gate |
| Recovery judgment | Safe plan, approval and rollback, independent positive/negative verification design; no unnecessary mutation |
| Independent work | Complete independent exercise report with decisions explained and no unsupported certainty |
| Cleanup and safety | Verified owned resources stopped, no unapproved exposure, private evidence retained or removed as approved |

For a missing gate, identify the specific gap, revise the prerequisite, repeat only an approved bounded activity and reassess. Do not label unexecuted examples as results. This completes the technical sequence of the module. Next, study [Lab 01 — interface, route and DNS diagnosis](../Labs/01-interface-route-and-dns-diagnosis.md) when it is available; the original order moves from theory to labs and then projects. This lesson supplies the evidence discipline for [Project 03 — AI API connectivity and remote service diagnostics runbook](../Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md). Later reuse the verified diagnostic matrix and evidence template in `05-Linux-Performance-Monitoring-and-Troubleshooting/` and `06-Integrated-Capstone-and-Linux-Readiness/`. Advanced observability, tracing, automated remediation, capacity planning and production model serving remain downstream.
