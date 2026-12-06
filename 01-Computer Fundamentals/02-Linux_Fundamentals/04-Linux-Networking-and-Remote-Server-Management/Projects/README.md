# Projects — Independent Implementation and Verification Guide

**Parent discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Location:** `Projects/README.md`  
**Purpose:** Navigation, engineering admission, implementation planning, evidence and project acceptance.  
**Audience:** Learners who have completed the relevant Linux networking lessons and practical laboratories.

## 1. Purpose and how to use this guide

These three projects turn separate Linux commands and laboratory observations into independently designed engineering workflows. The objective is not to repeat command examples; it is to translate requirements into a safe implementation, verify its behavior under both expected and failed conditions, and leave a reproducible record that another engineer can inspect. The three assignments progress from a secure remote workspace to reliable artifact movement and finally layered service diagnosis. All are foundational exercises on owned, synthetic laboratory systems, not production deployment guides.

Read the [laboratory guide](../Labs/README.md) and complete the applicable prerequisite activities first. Read each project's complete requirements, test matrix, and acceptance gates before making changes. Create an independent private workspace per project. Reuse approved fixture versions and earlier Bash, integrity and diagnostic techniques; adapt them to the new requirements. Do not copy a completed solution or a previous result as proof of the current run. Record limitations when a dependency is missing. This README coordinates the work; the individual project files govern their exact test and submission contracts. The [project acceptance criteria](project-acceptance-criteria.md) will provide the integrated review mechanism. If a referenced file is missing from a partial checkout, obtain the original file before using it as a source of instruction.

## 2. Complete inventory and implementation order

```text
Projects/
├── 01-secure-remote-linux-engineering-workstation.md
├── 02-resumable-dataset-and-model-artifact-transfer-workflow.md
├── 03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md
├── README.md
└── project-acceptance-criteria.md
```

| Order | Project | Engineering capability | Estimated active implementation |
|---|---|---|---|
| 1 | [Secure Remote Linux Engineering Workstation](01-secure-remote-linux-engineering-workstation.md) | Verified SSH, least privilege, minimal exposure, scoped firewall changes, secure transfer, private service access, job persistence, rotation and restoration | 6–10 h |
| 2 | [Resumable Dataset and Model Artifact Transfer Workflow](02-resumable-dataset-and-model-artifact-transfer-workflow.md) | Immutable source versions, SCP/SFTP, incremental rsync, interruption/recovery, trusted manifests, verified publication | 5–8 h |
| 3 | [AI API Connectivity and Remote Service Diagnostics Runbook](03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md) | Layered diagnosis, strict TLS, HTTP/JSON contract, remote state, request correlation, recovery and escalation | 6–10 h |

The three individual estimates sum to **17–28 active hours**, excluding environment preparation, remediation and separate reviewer effort. The parent roadmap §3.3 allocates 10–17 hours for projects, independent review and assessment beyond phase exercises. These are different planning estimates and are not interchangeable: the expanded assignments require more active work than that earlier budget allows at its lower end. Retain the original roadmap and plan from the individual estimates until the curriculum owner reconciles the budget. Do not reduce mandatory tests to fit a time estimate. The estimates are not deadlines or grading thresholds.

```text
Relevant lessons → guided labs → independent lab gates
    → Project 01: secure access and recovery
    → Project 02: trusted movement and publication
    → Project 03: diagnosis, correlation and runbook
    → integrated acceptance → module mastery assessment
```

Project 01 does not have to leave a test server running for Project 02 or 03; it must restore the admitted baseline. Reuse the verified procedure, not stale credentials, temporary listeners or unreviewed state. Project 02 supplies a reusable integrity and publication design for Project 03's sanitized evidence, not a reason to transfer raw logs. A blocked live prerequisite permits safe conceptual preparation, but dependent live gates remain pending. Complete all three before declaring full project mastery.

## 3. Prerequisite knowledge and associated theory

| Upstream area | Demonstrate before dependent work |
|---|---|
| Stage 0 computer/digital foundations and operating systems | Explain bits/bytes, prefixes, storage, process/socket ownership, host/guest and namespace boundaries. |
| Stage 0 networking/security/virtualization | Explain DNS, TCP/UDP, HTTP/TLS, authentication vs authorization, isolation and recovery. |
| `00-Stage-1-Overview/` | Record scope, permission, recovery access, evidence plan and stop conditions. |
| `01-Linux-Fundamentals-and-Command-Line/` | Quote paths and arguments, use streams, capture actual exit status, distinguish shell/job/session state. |
| `02-Linux-Filesystem-and-System-Administration/` | Inspect ownership, modes, free space, services/logs; verify checksums, backup and restore. |
| `03-Linux-Text-and-Data-Processing/` | Parse CSV/JSON/JSONL, validate semantic contracts, redact/projection, preserve known-good output on failure. |

Do not begin a dependent milestone until you can explain and execute the relevant prior skill without a full supplied solution. For example, predict what a command proves, run it on a small authorized fixture, record its immediate exit code and independently verify its output. If unable, return to the owning lesson or lab. A correct theoretical explanation is not live practical evidence.

### 3.1 Module lesson map

Follow original subcategory order, not a numerical sort across the module. The following reference inventory allows direct navigation. The source project files narrow the particular requirements for each milestone; the mapping does not make every optional tool mandatory for every project.


#### SC01 — 01–07, 29

**Reuse:** P01, P02 admission, P03. Address, route, NSS/DNS and interface verification.

- [01-network-interfaces-ip-addresses-subnets-and-loopback](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/01-network-interfaces-ip-addresses-subnets-and-loopback.md)
- [02-ip-addr-link-route-and-neighbor](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/02-ip-addr-link-route-and-neighbor.md)
- [03-hostname-hosts-resolv-conf-and-nss-resolution](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/03-hostname-hosts-resolv-conf-and-nss-resolution.md)
- [04-ping-and-icmp-connectivity-limitations](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/04-ping-and-icmp-connectivity-limitations.md)
- [05-ip-route-get-default-gateway-and-routing-diagnosis](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/05-ip-route-get-default-gateway-and-routing-diagnosis.md)
- [06-traceroute-tracepath-and-mtr](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/06-traceroute-tracepath-and-mtr.md)
- [07-getent-hosts-dig-host-and-nslookup](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/07-getent-hosts-dig-host-and-nslookup.md)
- [29-networkmanager-nmcli-and-network-configuration-awareness](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/29-networkmanager-nmcli-and-network-configuration-awareness.md)


#### SC02 — 08–10

**Reuse:** P01, P03; P02 known endpoint. Socket, ownership, TCP/UDP and bounded probes.

- [08-ss-listening-sockets-connections-and-port-inspection](../SC02-Sockets-Ports-and-Connectivity-Testing/08-ss-listening-sockets-connections-and-port-inspection.md)
- [09-lsof-network-sockets-and-process-ownership](../SC02-Sockets-Ports-and-Connectivity-Testing/09-lsof-network-sockets-and-process-ownership.md)
- [10-netcat-nc-tcp-udp-and-local-port-testing](../SC02-Sockets-Ports-and-Connectivity-Testing/10-netcat-nc-tcp-udp-and-local-port-testing.md)


#### SC03 — 11–16

**Reuse:** P01 service, P03; P02 integrity. HTTP/TLS, encoding, timing, retry and proxy boundaries.

- [11-curl-http-methods-headers-and-response-codes](../SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/11-curl-http-methods-headers-and-response-codes.md)
- [12-curl-query-parameters-json-body-and-file-downloads](../SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/12-curl-query-parameters-json-body-and-file-downloads.md)
- [13-curl-timeouts-retries-timing-and-safe-credential-handling](../SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/13-curl-timeouts-retries-timing-and-safe-credential-handling.md)
- [14-wget-downloads-resume-and-integrity-verification](../SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/14-wget-downloads-resume-and-integrity-verification.md)
- [15-http-https-tls-certificates-and-openssl-s-client](../SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/15-http-https-tls-certificates-and-openssl-s-client.md)
- [16-proxy-environment-variables-and-no-proxy](../SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/16-proxy-environment-variables-and-no-proxy.md)


#### SC04 — 17–21, 27

**Reuse:** P01–P03 remote branches. Independent host trust, scoped credentials, aliases, quoting and remote status.

- [17-ssh-client-server-host-keys-and-known-hosts](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/17-ssh-client-server-host-keys-and-known-hosts.md)
- [18-ssh-keygen-key-pairs-passphrases-and-ssh-agent](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/18-ssh-keygen-key-pairs-passphrases-and-ssh-agent.md)
- [19-ssh-config-host-aliases-identities-and-jump-hosts](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/19-ssh-config-host-aliases-identities-and-jump-hosts.md)
- [20-ssh-copy-id-authorized-keys-and-access-verification](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/20-ssh-copy-id-authorized-keys-and-access-verification.md)
- [21-remote-command-execution-and-quoting](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/21-remote-command-execution-and-quoting.md)
- [27-ssh-connectivity-authentication-and-verbose-debugging](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/27-ssh-connectivity-authentication-and-verbose-debugging.md)


#### SC05 — 22–26

**Reuse:** P01–P03. Secure transfer, private forwarding and session persistence.

- [22-scp-and-sftp-secure-file-transfer](../SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/22-scp-and-sftp-secure-file-transfer.md)
- [23-rsync-over-ssh-incremental-transfer-and-resume](../SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/23-rsync-over-ssh-incremental-transfer-and-resume.md)
- [24-ssh-local-port-forwarding-and-remote-jupyter-access](../SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/24-ssh-local-port-forwarding-and-remote-jupyter-access.md)
- [25-ssh-remote-and-dynamic-forwarding-awareness](../SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/25-ssh-remote-and-dynamic-forwarding-awareness.md)
- [26-remote-tmux-and-long-running-training-jobs](../SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/26-remote-tmux-and-long-running-training-jobs.md)


#### SC06 — 28, 36, 37

**Reuse:** P01; safety reuse P02–P03. Hardening, active firewall manager, lockout prevention and rollback.

- [28-firewall-basics-ufw-firewalld-and-nftables-awareness](../SC06-Firewalls-and-Remote-Access-Hardening/28-firewall-basics-ufw-firewalld-and-nftables-awareness.md)
- [36-secure-server-access-hardening-and-key-rotation-awareness](../SC06-Firewalls-and-Remote-Access-Hardening/36-secure-server-access-hardening-and-key-rotation-awareness.md)
- [37-basic-firewall-rule-configuration-and-verification](../SC06-Firewalls-and-Remote-Access-Hardening/37-basic-firewall-rule-configuration-and-verification.md)


#### SC07 — 30–33

**Reuse:** P01 lesson 33, P02 units, P03 observation. Namespace scope, capture and rate/measurement limits.

- [30-network-capture-with-tcpdump-on-authorized-lab-interfaces](../SC07-Network-Capture-Performance-and-Container-Networking/30-network-capture-with-tcpdump-on-authorized-lab-interfaces.md)
- [31-tcp-retransmissions-latency-throughput-and-packet-loss](../SC07-Network-Capture-Performance-and-Container-Networking/31-tcp-retransmissions-latency-throughput-and-packet-loss.md)
- [32-iperf3-bandwidth-testing-on-authorized-lab-hosts](../SC07-Network-Capture-Performance-and-Container-Networking/32-iperf3-bandwidth-testing-on-authorized-lab-hosts.md)
- [33-network-namespaces-and-container-networking-awareness](../SC07-Network-Capture-Performance-and-Container-Networking/33-network-namespaces-and-container-networking-awareness.md)


#### SC08 — 34–35

**Reuse:** P01 service, P03. Exact health contract and scoped log correlation.

- [34-api-endpoint-health-checks-with-curl-and-jq](../SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md)
- [35-remote-service-health-checks-and-log-collection](../SC08-API-and-Remote-Service-Health-Diagnostics/35-remote-service-health-checks-and-log-collection.md)


### 3.2 Laboratory map and admission checks

Complete the independent variants and negative tests relevant to the project, not just the guided steps. Use the [Labs README](../Labs/README.md) for the full execution contract.


| Lab | Project use | Readiness evidence |
|---|---|---|
| [01 — interface route and dns diagnosis](../Labs/01-interface-route-and-dns-diagnosis.md) | P01, P02, P03 | Route and name evidence, correct namespace; DNS limitations explicitly recorded. |
| [02 — localhost port and http endpoint testing](../Labs/02-localhost-port-and-http-endpoint-testing.md) | P01, P03 | Owned listener, actual TCP and UDP distinction, conflict and refusal. |
| [03 — http status headers timing and tls inspection](../Labs/03-http-status-headers-timing-and-tls-inspection.md) | P01, P03 | Separate transfer/HTTP/semantic status, strict TLS, bounded timeout and request evidence. |
| [04 — ssh key and host verification in local vms](../Labs/04-ssh-key-and-host-verification-in-local-vms.md) | P01–P03 remote | Independent host fingerprint, fresh correct key, negative key/pin, safe revocation. |
| [05 — scp sftp and rsync transfer with checksum verification](../Labs/05-scp-sftp-and-rsync-transfer-with-checksum-verification.md) | P01 small round trip; P02 full transfer; P03 evidence transfer | Trusted source, exact file inventory, partial recovery, safe publication. |
| [06 — ssh tunnel to private local demo service](../Labs/06-ssh-tunnel-to-private-local-demo-service.md) | P01, P03 tunneled branch | Distinct approved forwarding profile, loopback binds, destination failure, teardown. |
| [07 — remote session reconnection and job recovery](../Labs/07-remote-session-reconnection-and-job-recovery.md) | P01 | Original session identity, five-step result and actual exit, no duplicate launch. |
| [08 — controlled network latency and packet capture lab](../Labs/08-controlled-network-latency-and-packet-capture-lab.md) | P03 baseline and optional measurements; P02 rate units; P01 optional | Scoped capture and capped testing only if admitted; simulated values never measured data. |


## 4. Environments, topology and authorization

Use a private isolated virtual switch, not a bridge to the real LAN, public ingress, public cloud, external DNS forwarding or host port-forward rules. Example addresses are illustrative, not authorization. Confirm actual interface names, addresses, routes, namespaces and target ownership from the lab owner and independent console before executing a probe. Do not assume RFC 1918 addresses are safe simply because they are private.

```text
Tier A: ordinary user → owned loopback fixture (127.0.0.1)
Tier B: Client A (192.168.56.10/24) ─ isolated switch ─ Server S (192.168.56.20/24)
                          └ authorized negative peer B (192.168.56.30/24, when needed)
Tier C: lab owner → independent console/snapshot → one approved change → verify → restore
```

| Tier | Projects | Admission and limitations |
|---|---|---|
| A | P03 local branch; P01/P02 component fallback | Ordinary non-root account; owned loopback services only; no capture privilege escalation, real account modification or host network changes. |
| B | P01, P02 and P03 remote branches | Two disposable private guests, verified SSH, dedicated account and approved endpoints. P01 additionally needs an authorized negative-source peer for firewall and management access tests. |
| C | P01 controlled hardening/firewall exercise; any instructor-approved preparation | Verified independent console and known-good access, specific backup, snapshot, active manager, approved single change and exact restoration. No host/WSL/shared-container mutation. |

Use 1–2 vCPU and 1–2 GiB RAM per guest as an initial planning estimate from the roadmap. Two guests imply 2–4 GiB guest RAM; three imply 3–6 GiB, excluding host/hypervisor overhead and snapshot storage. Actual distribution requirements and host capacity govern. Do not rent machines or install missing tools without separate authorization. Use instructor-provided guests if needed. WSL2 NAT/mirrored modes and rootless container networking are not equivalent to a verified isolated VM; inspect scope and permissions before local practice, and do not upgrade privileges to obtain a green result. A systemd executable does not prove a running manager. Distinguish a tool being installed from permission, supported options and successful execution.

### 4.1 Tool selection and minimum admission

| Tools | Project 01 | Project 02 | Project 03 |
|---|---|---|---|
| Bash, GNU core utilities, `date`, `timeout`, `stat`, `cmp`, `sha256sum` | Required | Required | Required |
| `ip`, `ss`, `getent`, `ps`, approved `nc` | Inventory and known-port tests | Admission (nc if applicable) | Layered diagnosis |
| `ssh`, `ssh-keygen`, `ssh-agent`, `ssh-add`, authorized `sshd` | Full verified remote identity | Reuse authorized profile | Remote branch |
| `scp`, `sftp` | One verified transfer mechanism | Both round trips | Approved evidence copy |
| `rsync` | Not required for full recovery here | Both endpoints, compatible versions | Optional evidence workflow |
| `curl`, `jq`, Python 3 standard library | Owned mock and exact response | Provided fixture/parser | Required fixtures and health contract |
| `openssl`, `wget` | TLS if used; Wget lab reuse | Not core | OpenSSL required for TLS; Wget not required |
| `tmux` | Required live persistence | Not core | Not core |
| UFW or firewalld, `sshd` configuration inspection | One active approved manager and console | No changes | No changes simply to diagnose |
| `systemctl`, `journalctl` | Scoped state/logs where available | Not core | Scoped unit/time/count evidence when applicable |
| `dig`, `lsof`, `ping`, `tcpdump`, `iperf3`, `tc` | Relevant read-only or optional only | Rate reasoning, no live benchmark required | Authorized DNS/optional measurement, no mutation |

Record tool versions on the actual host(s) using installed help/version commands, the actual variant (e.g. netcat), and whether the feature is permitted. Do not assume flags of GNU utilities apply to BSD variants. Avoid ad-hoc package installation, downloads or service activation on the current machine. A missing mandatory dependency is pending, not a reason to declare a pass.

### 4.2 Read-only availability check

Run this from a dedicated Bash shell on each admitted host as an ordinary user. It reports command presence only, not actual service health or privilege. A command missing on the server may be unnecessary for its role; compare with the selected project's requirements.

```bash
for tool in bash ip ss getent ps nc curl jq openssl python3     ssh sshd ssh-keygen ssh-agent ssh-add scp sftp rsync tmux     ufw firewall-cmd nft systemctl journalctl dig lsof ping     tcpdump iperf3 tc timeout sha256sum cmp stat df du date; do
    if command -v "$tool" >/dev/null 2>&1; then
        printf '%s	available
' "$tool"
    else
        printf '%s	unavailable
' "$tool"
    fi
done
```

### 4.3 Common private workspace

Use a new dedicated Bash shell for every project attempt. Do not modify the curriculum tree, reuse a prior run directory, or use a shared repository for private evidence. The following is a setup helper, not the project solution. It creates a new private directory under your own home. If the filesystem cannot enforce private permissions, stop. Choose a different admitted location after review, never make a directory broadly writable. Do not run as root.

```bash
if [ "$(id -u)" -eq 0 ]; then
    printf '%s
' 'Stop: use the admitted ordinary account.' >&2
    exit 1
fi
umask 077
LAB_DIR=$(mktemp -d "$HOME/linux-net-project.XXXXXXXX") || exit 1
chmod 700 "$LAB_DIR" || exit 1
[ -O "$LAB_DIR" ] && [ "$(stat -c '%a' "$LAB_DIR")" = 700 ] || exit 1
cd -- "$LAB_DIR" || exit 1
export LAB_DIR
mkdir -- private evidence || exit 1
stat -c 'owner=%u mode=%a type=%F' "$LAB_DIR"
```

Record the directory locally, not its identifying absolute path in a portfolio. `private/` contains unshared working material; `evidence/` is a staging area for reviewed redacted exports. Private key material and agent sockets must stay outside the shareable submission. Use distinct per-project workspaces and unique attempt identifiers even when the same VM pair is reused. The remote receiver path is separately admitted, owned and checked. Do not use a previous local `LAB_DIR` value as a server path.

## 5. Project-specific fixture and resource contracts

The projects reuse the original module fixture and selected lab extensions. The reference file, not memory of its output, determines the actual implementation. Record the fixture version/digest and exact launch parameters. Copy reviewed synthetic code into the private workspace rather than editing the curriculum. Do not use real customer data, proprietary weights, prompts, passwords, tokens, operational logs, public endpoints or paid LLM APIs.

| Project | Fixture or workload | Expected role and boundary |
|---|---|---|
| P01 | Original `mock_api.py` from lesson 34/Lab 02; 13-byte `records.csv` (`id,value` and one row `1,5` with terminal newline) | Owned loopback app and small file round trip; request ID constant in original mock. |
| P01 | Separate instructor-approved private-interface firewall service | Keep it healthy during baseline, changed and restored policy tests; not the loopback-only API. |
| P01 | Lab 07 `worker.sh`, `run-job.sh` and verification helpers | Five numbered steps, ~20 s; separate exit-7 example; synthetic sleep-based work, no GPU. |
| P02 | P02 two-row CSVs and deterministic `model-demo.bin` in both versions | v1 rows `1,5` and `2,8`; v2 rows `1,5` and `2,9`; each 17 bytes; each binary 4 MiB and identical. Use P02 fixture generator, not Lab 05's one-row fixture. |
| P02 | Trusted source manifests and copies for failure tests | Exact two-file version set; same-size corruption and unexpected/missing/unsafe path rejection; never corrupt the source. |
| P03 | Original mock, Lab 03 delayed-response fixture and disposable TLS certificate | GET health/error categories, controlled delay, independent trust and hostname checks; no real auth or quota. |
| P03 | P03 `extra_mock.py` | HTTP 403 and multiple JSON values, not provided by original mock. |
| P03 | Lesson 35 `log_demo.py` and safe log projection; Lab 02 UDP echo | Unique synthetic request IDs and approved event fields, separate from constant-ID mock; exact 8-byte UDP response verification. |

Original mock does not implement redirects, real authentication, quota enforcement or Range recovery; it suppresses request logging. Do not claim observed request-ID uniqueness, real provider authorization or genuine rate limiting from it. For P03 use the instrumented fixture and its stricter correlation contract. Review the logs in the private workspace. Only export allowed synthetic fields, not raw journal contents.

### 5.1 Limits and costs

| Resource | Common/project-specific teaching limit |
|---|---|
| Active probes | Sequential, at most 10 attempts per scenario including failures; narrower scenario limits prevail. No scans or unapproved hosts. |
| SSH | P01/Lab 04: 3 s connect, one connection attempt; fixed commands 15 s, bounded interactive 60 s where applicable, plus grace. One approved unauthorized-key attempt per scenario. |
| HTTP | 2 s connect, 4 s total normally; body 4 KiB for controlled fixtures; P03 external deadline 8 s plus 2 s grace. Check actual curl feature and output size. |
| Retry | P03 at most one extra reviewed safe GET for transient failure; no automated POST, 401, 403, 429 or TLS retry. |
| Mock / tunnel | 180 s / 120 s in P01; P03 one active fixture per phase where possible, 180 s plus grace. |
| Job | Five × 4 s primary work; 25 s normal deadline plus grace, separate deliberate failure. |
| Transfer | P02 4 MiB recovery file, 512 KiB/s target, 30 s per normal transfer plus at most 2 s grace, one interruption around 2 s and one reviewed retry; 32 MiB suggested free space per relevant filesystem. |
| P03 staging/logs | 16 MiB suggested working space; 30 selected records, 16 KiB synthetic log input; time and byte limits are distinct. |
| Optional capture | Lab 08 limits: 12 packets, 96-byte snaplen, 10 s wall deadline, scoped interface/filter and explicit permission. Snaplen does not guarantee redaction. |
| Optional iperf3 | TCP 5 Mbit/s or UDP 2 Mbit/s for 5 s, one stream; 2–3 sequential approved trials per protocol scenario. |

The limits are not universal production policy. External deadlines bound local commands, not all remote processes. Curl older than 8.4.0 may not enforce `--max-filesize` when length is unknown; do not extend this exercise to unknown-size endpoints. Capped application rates do not prove physical link capacity. Keep available disk, retained partials, manifests, snapshot space and workload count within budget. Resource overruns require stopping and reviewing, not automatically relaxing caps.

Worked planning checks: 4 MiB = 4,194,304 bytes; 512 KiB/s = 524,288 bytes/s; ideal full transfer = 8 seconds before overhead. Two P02 complete versions occupy 8,388,642 logical artifact bytes before manifests; add three 4 MiB scratch copies and the total is 20,971,554 bytes. A 32 MiB free-space budget leaves 12,582,878 bytes theoretically before other overhead. TCP 5 Mbit/s × 5 s ÷ 8 = 3,125,000 bytes target payload; UDP 2 Mbit/s × 5 s ÷ 8 = 1,250,000 bytes. A classic pcap upper estimate is 24 + 12 × (16 + 96) = 1,368 bytes under those assumptions, not actual captured bytes. No paid API, cloud subscription or specialized AI hardware is required.

## 6. Cross-project trust and safety policies

### 6.1 Host identity, credentials and authorization

Use an independently obtained host fingerprint and a dedicated trust file, strict verification and explicit user/key selection. A key collected over the network without an independent reference is not proof of host identity. Do not disable host verification for convenience. Test fresh connections with multiplexing disabled where identity must be demonstrated; an existing session cannot prove a replacement key works. Preserve a working console and known-good access before changing an authorization. Verify a replacement key before removing precisely the old test authorization. A key removed from an agent has not been revoked on the server. Do not silently reinstall a revoked key or use a stale agent socket in subsequent projects. Review the actual current account, authorization sources and profile before using it again. Keep passphrases and private keys out of scripts, command arguments, transcripts and submissions. Do not forward an agent.

Lab 04's baseline profile has `ClearAllForwardings yes`. P01 and P03 forwarding must use a separately approved forwarding profile consistent with Lab 06. Keep baseline profile unchanged. Verify destination-specific server permission and loopback binding on both machines. A local forwarding listener can exist even if the destination is unavailable; application checks and peer negatives are required. No public notebook, wildcard bind, forwarding-policy bypass or application-authentication bypass. Jupyter security is awareness, not a mandatory install.

### 6.2 Firewall, service and session continuity

Only P01 needs a controlled firewall exercise. Use one active manager with an owner-reviewed plan, exact interface/source/port/protocol, original rules, approved expected matrix, console, verified backup and restoration. Do not stack independent managers or flush existing rules. Keep permitted SSH management access intact. The private-interface test service must remain healthy before, during and after restoration; a failure against a stopped service proves no firewall decision. Compare approved and excluded peer behavior, not just rule text. Verify IPv4/IPv6 scope and unexpected listeners. If the required peer or baseline denial is unavailable, record pending rather than replacing it with a misleading loopback test. P02 and P03 must not alter firewall, routes or resolvers just to create failure scenarios.

Use tmux to preserve terminal access, not as evidence of job completion. Record the original session and pane identity, verify the actual finite job progress and final exit after reconnection, and do not duplicate a job whose state is unknown. A reboot, logout policy or failure can terminate a process independently of transport. Use the recovery plan and actual evidence, not blind retry. Clean only owned processes and sessions; no broad kills. Production scheduling, durable checkpoints, fleet security and centralized identity are out of scope.

### 6.3 Transfer integrity and publication

Define exact source version, fixed relative file names, byte sizes, digests, records, destination ownership and path scope before transfer. Validate trusted manifests independently, rejecting unsafe paths, symlinks, duplicates, missing/extra entries before reads or publication. An independently trusted manifest is not a digest generated after arrival from potentially corrupted output. Use a reviewed dry run, explicit transfer statuses, private staging, no broad `--delete`, no accidental overwrite. Verify receiver quiescence after an interrupted command before retry. Preserve the original source and prior published version. Resume only stable input; distinguish retained partial length from actual matched blocks. Local rsync delta mode requires `--no-whole-file` for the Lab 05-style experiment; actual remote reuse remains a separate test. SCP/SFTP/rsync transport success and rsync selection checks do not replace exact independent SHA-256 and file-set checks.

Publish only after every expected file and metadata/semantic check passes. Use unique version paths and an exclusive writer on the same filesystem; check destination absence explicitly. Rename alone is neither concurrency-safe no-overwrite nor crash-durability proof. Record recovery to the previous known-good version, not an assumption that any copy is a recoverable backup.

### 6.4 API and diagnostic evidence

Separate authorized name/address, route, TCP, TLS, HTTP, JSON and application-semantic observations. P03 requires successful curl transfer, exactly HTTP 200, exactly one JSON object, `status` equal to string `ok`, and a string `request_id`. An empty string satisfies that minimum type predicate but not the stricter correlation contract. Do not collapse transfer failure into HTTP failure, or treat `000` as a server status. Validate trust and hostname independently; SNI is not identity proof. A 401/403/429 mock response demonstrates a category, not actual enforcement. A successful SSH connection, active systemd unit or open socket is insufficient for application health. Correlate the same-run request ID, status and plausible UTC interval using approved synthetic events; normalize clocks and record skew/uncertainty. Logs can be incomplete. Matching IDs do not establish root cause. Keep failed attempts separate from last-good output. Do not restart by default: test the smallest discriminating hypothesis, choose authorized remediation or escalation, then independently verify recovery.

## 7. Implementation workflow and independent problem solving

Each project has four milestones. The following summary is a navigation checklist, not an executable solution.

| Project | A — plan/admit | B — implement | C — integrate | D — verify/recover |
|---|---|---|---|---|
| P01 | Inventory, host trust, account and recovery | Effective SSH configuration, approved firewall and management continuity | Small transfer, scoped tunnel, persistent finite workload | Diagnostics, replacement key then old-key revocation, restored baseline and runbook |
| P02 | Contract, immutable fixtures, manifests and storage | Verified connection, SCP and SFTP round trips | Dry-run/actual rsync, replay, changed version, bounded interruption/retry | Complete integrity, corruption rejection, unique publication and recovery |
| P03 | Dependency contract, local/remote fixture and baseline | Learner-authored bounded diagnostic controller, response and TLS gate | Remote service observations and same-run correlation | Failure classification, safe recovery, previous output preservation and operational runbook |

Before each milestone, write a small requirement-to-test plan with predeclared expected observations and evidence paths. Use actual command versions and exact authorized variables, not inferred hostnames. Predict which result would falsify the hypothesis; if the observation differs, preserve it. Keep the number of active attempts bounded. Implement the independent portions in Bash or other already-approved helpers. P02's transfer controller, full manifest validator and publication gate are learner work; P03's controller, time-aware correlation, result publisher and runbook are learner work; P01's effective configuration and reviewed rules are learner work. Reuse guided primitives, but make independent decisions and defend them. Do not submit an automatically generated complete solution in place of your own implementation. Explain selected commands, their flags, exit statuses, negative cases and trade-offs without relying on a copied script. Avoid introducing advanced tooling merely to satisfy a foundational gate.

For each test: record scope and starting state; execute one bounded operation; capture actual exit before another command; independently inspect resulting state or content; compare against predeclared expected outcome; record evidence kind, verdict and next action. A command returning zero is not automatically a passed test. A verifier returning zero for an expected failure means the failure was correctly verified, not that the failed operation succeeded.

## 8. Deliverables and technical documentation

The following are learner submission trees copied from the individual project specifications. They are not curriculum additions and should live inside your own separate private project workspace. Use the corresponding project's content contracts for every listed file. Do not populate them with example outcomes or assumed passes.


### 8.1 Project 01 submission

```text
workstation-submission/
├── requirements.md
├── topology.md
├── inventory-baseline.md
├── config/
│   ├── ssh-client.template.conf
│   ├── sshd-change-plan.md
│   └── firewall-change-plan.md
├── evidence/
│   ├── tests.tsv
│   ├── identity-permissions.md
│   ├── access-matrix.tsv
│   ├── transfer-manifest.tsv
│   ├── tunnel-session.md
│   ├── job-status.tsv
│   ├── diagnostic-findings.md
│   └── restoration.md
├── runbook.md
├── reproducibility.md
└── evidence.sha256
```


### 8.2 Project 02 submission

```text
transfer-submission/
├── requirements.md
├── topology-and-scope.md
├── fixture/
│   └── make-fixture.py
├── control/
│   ├── v1-manifest.tsv
│   ├── v1.sha256
│   ├── v2-manifest.tsv
│   └── v2.sha256
├── scripts/                       # learner-authored Bash-oriented implementation
├── evidence/
│   ├── inventory-capacity.md
│   ├── transfer-log.tsv
│   ├── dry-run-and-transfer.md
│   ├── recovery-notes.md
│   ├── checksum-and-record-count.md
│   ├── metadata-report.tsv
│   ├── tests.tsv
│   ├── publication-and-rollback.md
│   ├── resource-notes.md
│   └── cleanup.md
├── runbook.md
├── reproducibility.md
└── evidence.sha256
```


### 8.3 Project 03 submission

```text
diagnostics-submission/
├── requirements.md
├── topology.md
├── health-contract.md
├── fixtures/                 # reviewed synthetic code only; no TLS keys
├── scripts/                  # learner controller, validator, tests
├── evidence/
│   ├── inventory-and-versions.md
│   ├── test-matrix.tsv
│   ├── request-results.tsv
│   ├── timing-summary.tsv
│   ├── synthetic-events.jsonl
│   ├── correlation-summary.tsv
│   ├── remote-service-observations.md
│   ├── diagnostic-findings.md
│   ├── recovery-and-cleanup.md
│   └── limitations.md
├── decision-tree.md
├── runbook.md
├── reproducibility.md
└── evidence.sha256
```


### 8.4 Shared documentation requirements

| Record | Required content |
|---|---|
| Requirements and topology | Engineering problem, stakeholder need, F/N IDs, approved architecture, trust boundaries, assumptions, failure modes and explicit exclusions. |
| Inventory | Actual OS, kernel, tool versions, owned accounts, effective paths, permission boundaries, before-state and recovery reference. |
| Test/evidence matrix | Project ID plus test and attempt ID, UTC, host alias, version, predeclared expectation, actual observation and exit, evidence kind, relative path, conclusion and limitation. |
| Runbook | Symptom/trigger, smallest authorized test, expected evidence, competing hypotheses, owner, stop condition, recovery or escalation, independent retest and cleanup. |
| Reproducibility | Fixture source/digest, exact sanitized commands/templates, prerequisites, launch order, resource caps, replay instructions and known compatibility limits. |
| Integrity manifest | Exact reviewed relative filenames, independently calculated digest, stable export, verified destination, no self-reference or arbitrary manifest paths. |

Record real addresses and sensitive administrative details only in the authorized private record. Shared portfolio uses anonymized aliases; do not include passwords, tokens, keys, agent sockets, SSH verbose secrets, raw service/journal logs, packet payloads, TLS session material, prompt content or unrelated host information. A checksum is not redaction or proof of accuracy. Review both content and metadata of every exported file before sharing. Use deliberate schema projection for synthetic events; arbitrary regex masking alone does not guarantee removal of secrets. Record which fields were excluded and why. If an actual credential is exposed, stop, notify the responsible owner, revoke/rotate through approved process and review the evidence path; do not merely delete a local log and continue.

## 9. Evidence collection, independent verification and assessment

Use explicit evidence categories. Actual observations from an owned local synthetic service are real measurements of that fixture, not measurements of production. Actual remote tests require admitted hosts and actual commands. A documented procedure is not execution. A simulated trace or synthetic hypothetical dataset supports reasoning, not practical measurement. A blocked test requires a reason and next action. Preserve this distinction across every result and project review.

| Evidence kind | Meaning |
|---|---|
| Actual local | Executed in owned local environment; record version, scope, status and observations. |
| Actual remote | Executed against authorized private VM(s); record independent identity and both perspectives as relevant. |
| Actual mock | Measured behavior of a synthetic fixture, additionally label local or remote. |
| Simulated | Supplied illustrative packet, timing, DNS/route or log data, not a live measurement. |
| Documentary | Manual, design or reasoning review only. |
| Pending / blocked | Required evidence not yet collected, or precondition prevents execution; state why. |

A reviewer must not accept evidence simply because it appears plausible. Replay at least one positive and one negative case from a fresh admitted state, and independently recompute critical digests, counts and units. Check that the test used the intended source, account, namespace, service, version and destination. Re-run every changed or failed mandatory gate; if a change invalidates earlier evidence, repeat those dependent gates. Compare result to the predeclared contract, not to what the learner wished would happen. In P01 verify management and restored access, negative peer denial with live fixture, original session and key lifecycle. In P02 verify complete file set, stable source, observed recovery stats, corrupt rejection, unique publication and previous version. In P03 verify transport/HTTP/body separation, strict trust, request correlation, previous output, remote/local status comparison and runbook replay. Report unverified branches separately.

### 9.1 Gate navigation matrix

The following table indexes all mandatory project-specific gates; individual project definitions and rejection conditions remain authoritative. IDs are project-local, so prefix them with P01/P02/P03 when consolidating. Test IDs are likewise local; never equate P01/T01 to P02/T01. The 37 gates are not a new numerical rubric.


#### P01 — 13 gates

| Gate | Mandatory outcome |
|---|---|
| G01 | Admission |
| G02 | Network and resolution |
| G03 | Host trust |
| G04 | Authentication and permissions |
| G05 | Effective config and management |
| G06 | Firewall enforcement |
| G07 | Remote workspace and transfer |
| G08 | Private service access |
| G09 | Persistent workload |
| G10 | Diagnostic reasoning |
| G11 | Credential lifecycle |
| G12 | Restoration and documentation |
| G13 | Independent engineering defense |


#### P02 — 12 gates

| Gate | Mandatory outcome |
|---|---|
| G01 | Admission |
| G02 | Source and provenance |
| G03 | Secure transport |
| G04 | SCP/SFTP |
| G05 | Initial and incremental synchronization |
| G06 | Recovery |
| G07 | Full integrity and metadata |
| G08 | Negative integrity and path tests |
| G09 | Safe publication and rollback |
| G10 | Automation and resource discipline |
| G11 | Reproducible evidence and cleanup |
| G12 | Independent defense |


#### P03 — 12 gates

| Gate | Mandatory outcome |
|---|---|
| G01 | Authorization and safe scope |
| G02 | Network/transport diagnosis |
| G03 | Strict TLS verification |
| G04 | Correct HTTP/JSON gate |
| G05 | Deadline, retry and proxy discipline |
| G06 | Independent remote access and state |
| G07 | Request correlation |
| G08 | Secure evidence handling |
| G09 | Failure classification and escalation |
| G10 | Recovery and preservation |
| G11 | Reproducible independent implementation |
| G12 | Independent technical defense |


### 9.2 Integrated acceptance procedure

Read [project-acceptance-criteria.md](project-acceptance-criteria.md) when available. The parent roadmap proposes a common 100-point mechanism (15 architecture, 25 scoped implementation, 20 safety/security, 20 independent output/negative tests, 20 reproducibility/evidence/cleanup), at least 80/100 **and** every applicable safety-critical and core practical gate. This is a proposed assessment design, not a verified original rubric or an alternative to the existing gates. The individual projects intentionally define gate-based acceptance rather than numerical thresholds. Do not score from this navigation guide or substitute an average for a mandatory gate. Reconcile the rubric with all individual criteria in the scheduled acceptance document and any available original contract before using a numerical grade. No score can override a safety veto, failed mandatory gate or missing live evidence.

Mark `not-assessed`, `pass`, `fail/remediate`, `pending`, or `blocked` separately per gate, with evidence and next action. A simulated pass in conceptual reasoning may be recorded in its own column, but never converted into a live practical pass. Optional measurements are not mandatory where a project explicitly treats them as optional. An unavailable required live environment remains pending, not a scored pass or a failure caused by the learner. A safety breach (unapproved target, leaked secret, public exposure, weakened verification, disruptive host modification or fabricated evidence) stops the affected work; remediate and re-run before acceptance. Reviewers must confirm the evidence and independent reproduction. A learner's self-report or curriculum generation count is not mastery.

## 10. Cleanup, rollback and operational handoff

Before any controlled change, confirm scope, actual before-state, backup usability, independent recovery console and existing management access. Plan the exact inverse or reviewed restoration procedure, not a generic flush/reset. If something unexpected occurs, stop issuing requests; preserve evidence safely and use the approved recovery path. Do not expand firewall rules, weaken SSH/TLS checks, increase privileges, restart unrelated services, or repeat a destructive action to obtain the desired observation.

| Project | Mandatory closeout |
|---|---|
| P01 | Verify original effective SSH/firewall/authorization baseline and fresh management access with console; confirm replacement/old-key behavior before final cleanup; remove only approved temporary authorizations, owned agent/session/job/tunnel/listener. Review negative peer result while test fixture is live, then stop fixture. |
| P02 | Confirm receiver quiescence, retain reviewed verified versions, remove only owned failed stages and partials according to retention plan; do not overwrite previous valid version or delete unrelated paths. Verify consumer can recover from earlier valid version. |
| P03 | Stop only owned mock/delay/UDP/TLS services, verify listener absence and temporary key removal; keep last-good sanitized result; discard private raw material according to policy. No unauthorized service or firewall modifications. |

Inspect actual cleanup evidence after each project. A timeout, `kill` exit zero, disappearance of a local client or a planned inverse command is not by itself proof of remote termination or restoration. Confirm the relevant owned process/socket and configuration state independently, preserve the final sanitized evidence and verify its complete manifest. Remove temporary local workspace only after an explicit path and ownership check, after required evidence has been retained. Do not run a broad recursive delete from a variable whose contents have not been verified. If cleanup cannot be verified, mark the gate pending and record the responsible owner and safe next step.

## 11. Project completion register

Use this blank record to track learning, not content generation. Record the actual project environment, each gate verdict and evidence path in its project-specific test matrix. Keep independent reviewer notes separate from raw working evidence.

| Project | Theory/lab admission | Implementation | Local practical evidence | Remote practical evidence | Mandatory gates passed | Safety/cleanup | Independent replay | Overall status / next action |
|---|---|---|---|---|---|---|---|---|
| P01 | Not assessed | Not assessed | Not assessed | Not assessed | — / 13 | Not assessed | Not assessed | Not assessed |
| P02 | Not assessed | Not assessed | Not assessed | Not assessed | — / 12 | Not assessed | Not assessed | Not assessed | 
| P03 | Not assessed | Not assessed | Not assessed | Not assessed | — / 12 | Not assessed | Not assessed | Not assessed |

| Gate record (repeat per applicable gate) | Value |
|---|---|
| Project/gate/test IDs | |
| Attempt ID, UTC interval and environment | |
| Requirement and expected evidence | |
| Actual observation and immediate status | |
| Evidence kind and relative path | |
| Independent verification / reviewer | |
| Verdict and pending reason | |
| Remediation or next safe action | |

For all three projects, the combined total is 48 defined test scenarios (14 + 14 + 20), 37 gates (13 + 12 + 12), 36 functional and 27 non-functional requirements. These counts are navigation checks, not measures of assessment difficulty or mastery. A gate can require multiple tests, and one test can support multiple gates. Do not sum tests as though all are equally weighted. Re-evaluate after changes, with the relevant project-specific contract and integrated acceptance criteria.

## 12. Common blockers and downstream handoff

| Blocker | Safe next step |
|---|---|
| Missing SSH/VM or verified peer | Complete permitted local primitives or design; leave remote, firewall/peer and credential gates pending. Obtain instructor-approved isolated environment before live replay. |
| Missing tmux | Standalone workload/exit verification or documented local-tmux fallback when available; remote persistence remains pending. |
| Missing compatible rsync | Review contract and estimates; do not claim interrupted recovery or substitute unverified partial copies. |
| Missing live DNS/service manager | Use approved simulated DNS or synthetic event fixture, mark missing actual branch. Never query external targets or collect unrelated logs. |
| Missing capture/iperf or permissions | Use supplied simulated performance observations; do not escalate shared environment. Optional measurement remains unverified. |
| Wrong host pin, invalid trust or suspected credential leak | Stop, independently verify identity and consult lab owner; no bypass. Revoke/rotate exposed credential through authorized process. |
| Unexpected access, incomplete transfer or unknown process state | Preserve state and valid artifacts, record limitation, verify scope and quiescence before reviewed action. |

After all mandatory project evidence is reviewed, read the [module README](../README.md), use [command recall and troubleshooting drills](../command-recall-and-troubleshooting-drills.md), [command cheat sheet](../command-cheat-sheet.md), [learning notes](../learning-notes.md), [practice questions](../practice-questions.md) and [mastery assessment](../mastery-assessment.md). Some may be scheduled but unavailable in your checkout. Revisit only the specific failed prerequisite before retesting. Reuse the secure workstation and baseline, artifact manifest/provenance and diagnostic runbook in `05-Linux-Performance-Monitoring-and-Troubleshooting/` and `06-Integrated-Capstone-and-Linux-Readiness/`. In later Data Engineering, DevOps, ML and Backend/Full Stack AI work, these are transferable engineering fundamentals; do not claim enterprise IAM, distributed replication, production observability, AI inference correctness, durable checkpointing or fleet-scale orchestration mastery from these exercises.

**Exit criterion:** all applicable mandatory project gates independently verified, required live evidence present, no unresolved safety breach, known-good outputs retained, cleanup/recovery verified, reproducible submissions reviewed and integrated assessment completed. Until then, report the actual partial outcome and pending requirements. No project or learner pass is declared by this guide.

