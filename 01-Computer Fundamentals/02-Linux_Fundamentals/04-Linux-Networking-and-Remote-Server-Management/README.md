# 04-Linux-Networking-and-Remote-Server-Management

**Parent discipline:** `01-Computer Fundamentals/`  
**Parent stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Level:** foundational to independent applied Linux networking and remote operations.

## 1. Start here: purpose and outcomes

This module teaches you to establish how a Linux system communicates, verify each layer of a communication path, access a remote engineering environment securely, transfer artifacts reliably, maintain a remote job and collect trustworthy diagnostic evidence. It is the bridge from local command-line and system administration skills to reliable remote development and AI engineering workflows. You do not need to train a model, buy a GPU or pay for an API.

The central engineering problem is not simply choosing a command. It is establishing what the command proves, what it does not prove, and how to proceed safely when its evidence is incomplete. An IP address, successful ping, TCP connection, valid certificate, SSH login, HTTP 200, running process and correct application response establish different properties. Your job is to distinguish these properties, verify the relevant one and report the remaining uncertainty.

By the end, independently demonstrate:

- Interface, subnet, address, route, neighbor and resolver diagnosis; calculate an IPv4 prefix and translate bit/byte units.
- Scoped TCP and UDP tests, listener/process identification, meaningful transport and application failure classification.
- Bounded HTTP/HTTPS requests, encoded data, status/body validation, safe download integrity, timeout/retry reasoning, certificate trust and hostname verification.
- Independent SSH host identity verification, protected user-key authentication, remote command quoting and status handling, secure file transfers, private forwarding and session recovery.
- Approved basic firewall and hardening work in a disposable isolated VM with independent access, change review, positive/negative verification and rollback.
- Bounded network capture and performance reasoning, namespace awareness and remote service/log diagnosis with reproducible sanitized evidence.
- Three integrated engineering projects that prove secure access, reliable artifact transfer and systematic API diagnosis; independent engineering defense and cleanup.

The module has 37 technical lessons in eight subcategories, eight practical labs plus their guide, three projects plus their guide and acceptance criteria, and six root supporting documents including this README: **57 curriculum files**. A file existing or having been read is not proof of competency. This README is an orientation and navigation guide, not a replacement for any lesson, lab, project or upstream admission gate.

### Quick navigation

Use the exact original learning order in §3–4. Start with admission in §2 and the environment in §5. Use [Labs/README.md](Labs/README.md) before practical work, [Projects/README.md](Projects/README.md) before implementation, and [project acceptance criteria](Projects/project-acceptance-criteria.md) for review. Return to §10 for the completion register and §11 for exit criteria. Supporting documents in §9 are used throughout the module once present, not only at the end.

## 2. Curriculum position and prerequisite admission

The discipline contains `01-Computer & Digital Foundation/` and `02-Linux_Fundamentals/`. This module is in the latter stage. Its upstream dependencies are deliberate: do not restart the entire earlier curriculum, but remediate any failed prerequisite before dependent practice.

```text
01-Computer Fundamentals/
├── 01-Computer & Digital Foundation/
└── 02-Linux_Fundamentals/
    ├── 00-Stage-1-Overview/
    ├── 01-Linux-Fundamentals-and-Command-Line/
    ├── 02-Linux-Filesystem-and-System-Administration/
    ├── 03-Linux-Text-and-Data-Processing/
    ├── 04-Linux-Networking-and-Remote-Server-Management/  ← this module
    ├── 05-Linux-Performance-Monitoring-and-Troubleshooting/
    └── 06-Integrated-Capstone-and-Linux-Readiness/
```

### 2.1 Stage 0 knowledge reuse

| Foundation area | What you reuse | Admission demonstration |
|---|---|---|
| C01 Computing and Digital Foundations | Binary representation, prefixes, bits and bytes | Convert a simple binary prefix and a bitrate to bytes per second. |
| C02 Computer Hardware and Processor Architecture | NICs, virtual devices, CPU/memory/storage constraints | Distinguish physical and virtual interfaces; explain why disk or CPU can limit a transfer. |
| C03 Operating Systems, Runtimes and Virtualization | Processes, descriptors, files, namespaces, host and guest | Explain which process owns a socket and why loopback may differ across namespaces. |
| C04 Networking, Security and Reliability | IP, TCP/UDP, DNS, HTTP, authentication and authorization | Draw a client/server flow and name the trust and exposure boundaries. |
| C05 Developer Tools and Programming Readiness | Command-line tools, private paths, environment | Create a private workspace and consult installed command help. |
| C06 System Performance Engineering and Integrated Assessment | Measurement methodology, units, evidence | Separate a measurement from an inferred explanation. |

### 2.2 Earlier Linux module reuse

| Prior module | Required skill | Check before proceeding |
|---|---|---|
| `00-Stage-1-Overview/` | Approved environment, documentation register, safety, progress and mastery | Establish authorization, tool versions, resource limits and recovery owner; no unreviewed administrative changes. |
| `01-Linux-Fundamentals-and-Command-Line/` | Quoting, shell variables, streams, exit codes, pipelines, Bash, terminal jobs | Write and explain a bounded quoted command; save its real status before another command changes it. Explain session recovery or mark practical evidence pending. |
| `02-Linux-Filesystem-and-System-Administration/` | Permissions, ownership, privilege, services, logging, backup, key modes, local rsync | Inspect owned file modes and validate a checksum; distinguish active service from enablement; explain backup and restoration. |
| `03-Linux-Text-and-Data-Processing/` | grep, jq, JSON/JSONL, data validation, staging, provenance and redaction | Validate a tiny structured response, reject malformed data, preserve a previously valid output and correlate a synthetic identifier. |

Use the source stage's admission and mastery rules. These checks are not new substitutes for earlier assessments. If a skill is missing, record the precise blocker and return to the associated prerequisite, then repeat a new independent variation. A missing environment is not a learner failure. Conceptual work and permitted local practice may continue separately, but unresolved required practical gates remain pending. Never infer permission from your account's ability to execute a command.

### 2.3 Learning method

For every lesson: read the purpose and prerequisites; inspect the installed manual for the actual utility/version; predict expected output; run the guided example within the admitted environment; independently change one safe fixture condition; run a positive and a negative test; record actual observations, status and limitations; verify cleanup. Explain the result in your own words without AI assistance or notes for the independent attempt. Use targeted remediation instead of blindly repeating a command. Theoretical calculations and simulated output must be labeled. Do not count a model-generated transcript as your own work.

## 3. Exact original module project tree

The numerical prefixes are identifiers, not a global sort order. The authoritative tree order is retained. In particular, lesson 29 is inside SC01, lesson 27 is inside SC04, and lessons 36–37 are inside SC06.

```text
04-Linux-Networking-and-Remote-Server-Management/
├── SC01-Network-Interfaces-Routing-DNS-and-Configuration/
│   ├── 01-network-interfaces-ip-addresses-subnets-and-loopback.md
│   ├── 02-ip-addr-link-route-and-neighbor.md
│   ├── 03-hostname-hosts-resolv-conf-and-nss-resolution.md
│   ├── 04-ping-and-icmp-connectivity-limitations.md
│   ├── 05-ip-route-get-default-gateway-and-routing-diagnosis.md
│   ├── 06-traceroute-tracepath-and-mtr.md
│   ├── 07-getent-hosts-dig-host-and-nslookup.md
│   └── 29-networkmanager-nmcli-and-network-configuration-awareness.md
├── SC02-Sockets-Ports-and-Connectivity-Testing/
│   ├── 08-ss-listening-sockets-connections-and-port-inspection.md
│   ├── 09-lsof-network-sockets-and-process-ownership.md
│   └── 10-netcat-nc-tcp-udp-and-local-port-testing.md
├── SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/
│   ├── 11-curl-http-methods-headers-and-response-codes.md
│   ├── 12-curl-query-parameters-json-body-and-file-downloads.md
│   ├── 13-curl-timeouts-retries-timing-and-safe-credential-handling.md
│   ├── 14-wget-downloads-resume-and-integrity-verification.md
│   ├── 15-http-https-tls-certificates-and-openssl-s-client.md
│   └── 16-proxy-environment-variables-and-no-proxy.md
├── SC04-SSH-Authentication-Configuration-and-Remote-Execution/
│   ├── 17-ssh-client-server-host-keys-and-known-hosts.md
│   ├── 18-ssh-keygen-key-pairs-passphrases-and-ssh-agent.md
│   ├── 19-ssh-config-host-aliases-identities-and-jump-hosts.md
│   ├── 20-ssh-copy-id-authorized-keys-and-access-verification.md
│   ├── 21-remote-command-execution-and-quoting.md
│   └── 27-ssh-connectivity-authentication-and-verbose-debugging.md
├── SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/
│   ├── 22-scp-and-sftp-secure-file-transfer.md
│   ├── 23-rsync-over-ssh-incremental-transfer-and-resume.md
│   ├── 24-ssh-local-port-forwarding-and-remote-jupyter-access.md
│   ├── 25-ssh-remote-and-dynamic-forwarding-awareness.md
│   └── 26-remote-tmux-and-long-running-training-jobs.md
├── SC06-Firewalls-and-Remote-Access-Hardening/
│   ├── 28-firewall-basics-ufw-firewalld-and-nftables-awareness.md
│   ├── 36-secure-server-access-hardening-and-key-rotation-awareness.md
│   └── 37-basic-firewall-rule-configuration-and-verification.md
├── SC07-Network-Capture-Performance-and-Container-Networking/
│   ├── 30-network-capture-with-tcpdump-on-authorized-lab-interfaces.md
│   ├── 31-tcp-retransmissions-latency-throughput-and-packet-loss.md
│   ├── 32-iperf3-bandwidth-testing-on-authorized-lab-hosts.md
│   └── 33-network-namespaces-and-container-networking-awareness.md
├── SC08-API-and-Remote-Service-Health-Diagnostics/
│   ├── 34-api-endpoint-health-checks-with-curl-and-jq.md
│   └── 35-remote-service-health-checks-and-log-collection.md
├── Labs/
│   ├── 01-interface-route-and-dns-diagnosis.md
│   ├── 02-localhost-port-and-http-endpoint-testing.md
│   ├── 03-http-status-headers-timing-and-tls-inspection.md
│   ├── 04-ssh-key-and-host-verification-in-local-vms.md
│   ├── 05-scp-sftp-and-rsync-transfer-with-checksum-verification.md
│   ├── 06-ssh-tunnel-to-private-local-demo-service.md
│   ├── 07-remote-session-reconnection-and-job-recovery.md
│   ├── 08-controlled-network-latency-and-packet-capture-lab.md
│   └── README.md
├── Projects/
│   ├── 01-secure-remote-linux-engineering-workstation.md
│   ├── 02-resumable-dataset-and-model-artifact-transfer-workflow.md
│   ├── 03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md
│   ├── README.md
│   └── project-acceptance-criteria.md
├── README.md
├── command-cheat-sheet.md
├── command-recall-and-troubleshooting-drills.md
├── learning-notes.md
├── mastery-assessment.md
└── practice-questions.md
```

The links below target these exact paths. Some destinations may not yet be available in your checkout. An inventory entry is not evidence that its content exists or was reviewed. Do not replace missing files with invented material; obtain the original file or record the prerequisite as pending.

## 4. Learning sequence and purpose of every file

Follow the subcategories in their listed order. After their corresponding theory, use the labs as practical checkpoints; revisit them in the complete sequence 01–08 before final project implementation. This is the learning order, not the historical file-generation order. For example the safe forwarding lesson precedes the forwarding lab; the firewall and rollback lessons precede privileged project work. Use the more specific prerequisites inside each file.

### SC01 — Network interfaces, routing, DNS and configuration

Understand the path from interface to address to route to name, before testing a service. Checkpoint: Lab 01.

| File | Learning purpose |
|---|---|
| [01-network-interfaces-ip-addresses-subnets-and-loopback.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/01-network-interfaces-ip-addresses-subnets-and-loopback.md) | Identify physical and virtual interfaces; interpret IPv4/IPv6 addresses, prefixes, subnet membership and loopback. |
| [02-ip-addr-link-route-and-neighbor.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/02-ip-addr-link-route-and-neighbor.md) | Inspect Linux link, address, route and neighbor state without changing the network. |
| [03-hostname-hosts-resolv-conf-and-nss-resolution.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/03-hostname-hosts-resolv-conf-and-nss-resolution.md) | Distinguish hostname, hosts file, resolver configuration and NSS lookup order from direct DNS queries. |
| [04-ping-and-icmp-connectivity-limitations.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/04-ping-and-icmp-connectivity-limitations.md) | Use bounded ICMP tests and interpret RTT, missing replies and permission failures without overclaiming. |
| [05-ip-route-get-default-gateway-and-routing-diagnosis.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/05-ip-route-get-default-gateway-and-routing-diagnosis.md) | Explain route selection, next hop, source address and default-route behavior using kernel lookups. |
| [06-traceroute-tracepath-and-mtr.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/06-traceroute-tracepath-and-mtr.md) | Interpret limited TTL/hop-limit path probes, missing hop replies and path MTU awareness. |
| [07-getent-hosts-dig-host-and-nslookup.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/07-getent-hosts-dig-host-and-nslookup.md) | Compare system name resolution with direct authorized DNS record queries and response status. |
| [29-networkmanager-nmcli-and-network-configuration-awareness.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/29-networkmanager-nmcli-and-network-configuration-awareness.md) | Identify active networking manager and distinguish persistent connection profiles from live kernel state. |

### SC02 — Sockets, ports and connectivity testing

Identify the exact owned endpoint and distinguish transport behavior from application health. Checkpoint: Lab 02.

| File | Learning purpose |
|---|---|
| [08-ss-listening-sockets-connections-and-port-inspection.md](SC02-Sockets-Ports-and-Connectivity-Testing/08-ss-listening-sockets-connections-and-port-inspection.md) | Inspect TCP/UDP sockets, listener addresses and connection states; narrow output to the owned service. |
| [09-lsof-network-sockets-and-process-ownership.md](SC02-Sockets-Ports-and-Connectivity-Testing/09-lsof-network-sockets-and-process-ownership.md) | Associate socket file descriptors and processes with authorized listeners, accounting for visibility limits. |
| [10-netcat-nc-tcp-udp-and-local-port-testing.md](SC02-Sockets-Ports-and-Connectivity-Testing/10-netcat-nc-tcp-udp-and-local-port-testing.md) | Use bounded Netcat TCP tests and independently validate a UDP application exchange. |

### SC03 — HTTP, HTTPS, downloads, TLS and proxies

Observe application protocol semantics, certificate trust, bounded execution and integrity. Checkpoint: Lab 03.

| File | Learning purpose |
|---|---|
| [11-curl-http-methods-headers-and-response-codes.md](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/11-curl-http-methods-headers-and-response-codes.md) | Inspect HTTP methods, request/response headers, response codes and transfer status. |
| [12-curl-query-parameters-json-body-and-file-downloads.md](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/12-curl-query-parameters-json-body-and-file-downloads.md) | Encode query values, serialize JSON and download small synthetic files; verify response content. |
| [13-curl-timeouts-retries-timing-and-safe-credential-handling.md](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/13-curl-timeouts-retries-timing-and-safe-credential-handling.md) | Apply connection/transfer deadlines, safe retry decisions, timing decomposition and credential-safe observation. |
| [14-wget-downloads-resume-and-integrity-verification.md](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/14-wget-downloads-resume-and-integrity-verification.md) | Use Wget for bounded downloads; explain supported resumption and verify artifact integrity. |
| [15-http-https-tls-certificates-and-openssl-s-client.md](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/15-http-https-tls-certificates-and-openssl-s-client.md) | Explain HTTP versus HTTPS; inspect certificates and verify trust and hostname identity with OpenSSL. |
| [16-proxy-environment-variables-and-no-proxy.md](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/16-proxy-environment-variables-and-no-proxy.md) | Understand proxy environment and no-proxy scope without bypassing organizational controls. |

### SC04 — SSH authentication, configuration and remote execution

Establish independently verified remote identity and scoped command execution. Checkpoint: Lab 04.

| File | Learning purpose |
|---|---|
| [17-ssh-client-server-host-keys-and-known-hosts.md](SC04-SSH-Authentication-Configuration-and-Remote-Execution/17-ssh-client-server-host-keys-and-known-hosts.md) | Distinguish SSH transport, host keys, known_hosts and independent server trust. |
| [18-ssh-keygen-key-pairs-passphrases-and-ssh-agent.md](SC04-SSH-Authentication-Configuration-and-Remote-Execution/18-ssh-keygen-key-pairs-passphrases-and-ssh-agent.md) | Generate dedicated protected user-key pairs, use passphrases and a scoped SSH agent. |
| [19-ssh-config-host-aliases-identities-and-jump-hosts.md](SC04-SSH-Authentication-Configuration-and-Remote-Execution/19-ssh-config-host-aliases-identities-and-jump-hosts.md) | Build a private SSH client profile with explicit aliases, identity selection and jump-host awareness. |
| [20-ssh-copy-id-authorized-keys-and-access-verification.md](SC04-SSH-Authentication-Configuration-and-Remote-Execution/20-ssh-copy-id-authorized-keys-and-access-verification.md) | Install an approved public authorization and verify fresh access without risking the original credential. |
| [21-remote-command-execution-and-quoting.md](SC04-SSH-Authentication-Configuration-and-Remote-Execution/21-remote-command-execution-and-quoting.md) | Execute fixed remote commands with reviewed quoting and capture remote exit status. |
| [27-ssh-connectivity-authentication-and-verbose-debugging.md](SC04-SSH-Authentication-Configuration-and-Remote-Execution/27-ssh-connectivity-authentication-and-verbose-debugging.md) | Diagnose SSH transport, trust and authentication failures using scoped sanitized verbose evidence. |

### SC05 — Secure transfers, tunneling and remote sessions

Operate on remote artifacts and private services and recover session visibility safely. Checkpoint: Labs 05–07.

| File | Learning purpose |
|---|---|
| [22-scp-and-sftp-secure-file-transfer.md](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/22-scp-and-sftp-secure-file-transfer.md) | Transfer approved synthetic files with SCP/SFTP; independently verify round trips. |
| [23-rsync-over-ssh-incremental-transfer-and-resume.md](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/23-rsync-over-ssh-incremental-transfer-and-resume.md) | Use rsync over verified SSH, inspect dry runs and reason about stable-source partial recovery. |
| [24-ssh-local-port-forwarding-and-remote-jupyter-access.md](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/24-ssh-local-port-forwarding-and-remote-jupyter-access.md) | Forward a private server-loopback service to client loopback; retain Jupyter authentication. |
| [25-ssh-remote-and-dynamic-forwarding-awareness.md](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/25-ssh-remote-and-dynamic-forwarding-awareness.md) | Explain remote and dynamic forwarding direction, purpose and authorization boundaries; conceptual only here. |
| [26-remote-tmux-and-long-running-training-jobs.md](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/26-remote-tmux-and-long-running-training-jobs.md) | Reconnect to an owned remote tmux session and verify the workload outcome independently. |

### SC06 — Firewalls and remote access hardening

Separate network policy from service health and protect management continuity during approved changes. Checkpoint: Project 01.

| File | Learning purpose |
|---|---|
| [28-firewall-basics-ufw-firewalld-and-nftables-awareness.md](SC06-Firewalls-and-Remote-Access-Hardening/28-firewall-basics-ufw-firewalld-and-nftables-awareness.md) | Identify active firewall manager and distinguish policy, listeners and actual access. |
| [36-secure-server-access-hardening-and-key-rotation-awareness.md](SC06-Firewalls-and-Remote-Access-Hardening/36-secure-server-access-hardening-and-key-rotation-awareness.md) | Plan SSH hardening and credential rotation with alternate access, backup and rollback. |
| [37-basic-firewall-rule-configuration-and-verification.md](SC06-Firewalls-and-Remote-Access-Hardening/37-basic-firewall-rule-configuration-and-verification.md) | Apply one approved basic firewall rule in a disposable VM and verify allow/deny/restoration behavior. |

### SC07 — Network capture, performance and container networking

Use bounded observations to reason about network behavior and namespace scope. Checkpoint: Lab 08.

| File | Learning purpose |
|---|---|
| [30-network-capture-with-tcpdump-on-authorized-lab-interfaces.md](SC07-Network-Capture-Performance-and-Container-Networking/30-network-capture-with-tcpdump-on-authorized-lab-interfaces.md) | Collect bounded packet metadata from authorized owned traffic; distinguish capture drops from network loss. |
| [31-tcp-retransmissions-latency-throughput-and-packet-loss.md](SC07-Network-Capture-Performance-and-Container-Networking/31-tcp-retransmissions-latency-throughput-and-packet-loss.md) | Interpret TCP retransmissions, RTT, throughput and loss; calculate metrics and record limitations. |
| [32-iperf3-bandwidth-testing-on-authorized-lab-hosts.md](SC07-Network-Capture-Performance-and-Container-Networking/32-iperf3-bandwidth-testing-on-authorized-lab-hosts.md) | Run capped private iperf3 tests in an admitted environment and interpret endpoint-specific results. |
| [33-network-namespaces-and-container-networking-awareness.md](SC07-Network-Capture-Performance-and-Container-Networking/33-network-namespaces-and-container-networking-awareness.md) | Explain network namespace visibility and basic container networking without claiming isolation certification. |

### SC08 — API and remote service health diagnostics

Combine client-side and server-side evidence into precise failure classification. Checkpoint: Project 03.

| File | Learning purpose |
|---|---|
| [34-api-endpoint-health-checks-with-curl-and-jq.md](SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md) | Validate exactly HTTP 200 and one JSON object with status ok and string request_id; classify failures. |
| [35-remote-service-health-checks-and-log-collection.md](SC08-API-and-Remote-Service-Health-Diagnostics/35-remote-service-health-checks-and-log-collection.md) | Compare client and server observations, correlate scoped logs and produce defensible incident evidence. |

### 4.9 Practical laboratory inventory

The [laboratory navigation guide](Labs/README.md) supplies detailed prerequisite mapping, the environment and fixture index, and the individual lab evidence and acceptance contracts. Execute guided activities and independent variants, not only copy-paste commands.

| File | Learning purpose |
|---|---|
| [01-interface-route-and-dns-diagnosis.md](Labs/01-interface-route-and-dns-diagnosis.md) | Integrate route, interface and resolver diagnosis with sanitized evidence and controlled negative cases. |
| [02-localhost-port-and-http-endpoint-testing.md](Labs/02-localhost-port-and-http-endpoint-testing.md) | Correlate local listener and process identity; verify TCP/UDP and HTTP results, refusal and timeout. |
| [03-http-status-headers-timing-and-tls-inspection.md](Labs/03-http-status-headers-timing-and-tls-inspection.md) | Compare HTTP methods/status/headers/timing, verify artifact bytes and strict TLS positive/negative cases. |
| [04-ssh-key-and-host-verification-in-local-vms.md](Labs/04-ssh-key-and-host-verification-in-local-vms.md) | Establish verified host and user trust in local VMs; test failure and revoke only the temporary authorization. |
| [05-scp-sftp-and-rsync-transfer-with-checksum-verification.md](Labs/05-scp-sftp-and-rsync-transfer-with-checksum-verification.md) | Transfer synthetic artifacts, recover an interrupted stable-source transfer and verify complete checksums. |
| [06-ssh-tunnel-to-private-local-demo-service.md](Labs/06-ssh-tunnel-to-private-local-demo-service.md) | Validate a private local forward, bind scope, destination failure, peer observations and teardown. |
| [07-remote-session-reconnection-and-job-recovery.md](Labs/07-remote-session-reconnection-and-job-recovery.md) | Detach and reconnect to the original tmux session; independently verify progress, failure and cleanup. |
| [08-controlled-network-latency-and-packet-capture-lab.md](Labs/08-controlled-network-latency-and-packet-capture-lab.md) | Compare bounded packet/performance observations; simulated impairment reasoning and configuration preservation. |
| [README.md](Labs/README.md) | Navigate all eight labs, environment paths, prerequisite links, shared fixtures and 88 mandatory gates. |

### 4.10 Practical project inventory

Read [the project guide](Projects/README.md) and [the integrated acceptance document](Projects/project-acceptance-criteria.md) before implementing a project. Reuse the verified earlier methods and evidence formats but independently implement the required configuration, automation, tests and runbook. Do not submit the guided labs as a completed project.

| File | Learning purpose |
|---|---|
| [01-secure-remote-linux-engineering-workstation.md](Projects/01-secure-remote-linux-engineering-workstation.md) | Independently implement a secure remote workstation with verified access, firewall, tunnel, workload and restoration. |
| [02-resumable-dataset-and-model-artifact-transfer-workflow.md](Projects/02-resumable-dataset-and-model-artifact-transfer-workflow.md) | Independently implement versioned artifact transfer, controlled recovery, manifest verification and publication. |
| [03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md](Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md) | Independently implement layered API diagnostics, remote evidence correlation and an operational runbook. |
| [README.md](Projects/README.md) | Navigate project requirements, dependencies, deliverables, test inventories and shared safety policies. |
| [project-acceptance-criteria.md](Projects/project-acceptance-criteria.md) | Apply project-specific gates, required tests, proposed rubric, safety vetoes and independent review records. |

### 4.11 Module-level supporting inventory

| File | Learning purpose |
|---|---|
| [README.md](README.md) | Orient the learner to the complete module, sequence, environment, prerequisites and completion records. |
| [command-cheat-sheet.md](command-cheat-sheet.md) | Use a scoped command reference with purpose, options, status, permissions, version caveats and verification. |
| [command-recall-and-troubleshooting-drills.md](command-recall-and-troubleshooting-drills.md) | Practice command selection and troubleshooting without relying on memorized answers; repeat independent variants. |
| [learning-notes.md](learning-notes.md) | Record personal explanations, observations, calculations, negative cases, limitations and follow-up. |
| [mastery-assessment.md](mastery-assessment.md) | Assess closed-notes knowledge and integrated practical mastery against the proposed module gates. |
| [practice-questions.md](practice-questions.md) | Practice formative questions and independently verify understanding before the final assessment. |

### 4.12 Study budget and planning

The original roadmap proposes the following active-hour budget, including phase practice and excluding provisioning/remediation. Preserve the estimate as a planning baseline, not a deadline.

| Phase | Lesson identifiers in order | Active hours | Checkpoint |
|---|---|---:|---|
| SC01 | 01–07, 29 | 8–12 | Lab 01 |
| SC02 | 08–10 | 4–6 | Lab 02 |
| SC03 | 11–16 | 8–12 | Lab 03 |
| SC04 | 17–21, 27 | 7–11 | Lab 04 |
| SC05 | 22–26 | 7–11 | Labs 05–07 |
| SC06 | 28, 36, 37 | 5–8 | Project 01 |
| SC07 | 30–33 | 6–10 | Lab 08 |
| SC08 | 34–35 | 3–5 | Project 03 |
| Phase subtotal | 37 lessons and corresponding phase exercises | 48–75 | Includes phase practice |
| Projects, independent review and assessment beyond phase exercises | All three projects | 10–17 | Acceptance and module assessment |
| Original roadmap total | All | 58–92 | Proposed estimate |

The detailed lab guide estimates 14.5–22 hours for the eight labs. These durations overlap the phase practice budget: do not add them automatically to the original total. The detailed project guide estimates 6–10, 5–8 and 6–10 hours respectively, totaling 17–28 hours for the three expanded projects alone. The original 10–17-hour allowance includes projects, independent review and assessment, so it is not directly compatible. Use the expanded individual project estimates for planning; additional review, remediation and provisioning are separate. A simple replacement of the original project allocation with the expanded project-only estimate gives 65–103 hours before any extra review/assessment beyond that allocation, assuming the other phase estimates remain unchanged. This is a conditional arithmetic illustration, not an approved revised module estimate. Reconcile the budget with the curriculum owner before treating a revised total as final. Never shorten mandatory practice or enlarge command resource bounds to meet a study estimate.

## 5. Laboratory environments, tools and authorized topology

Read the [Labs guide](Labs/README.md) for its complete tool, compatibility, fixture and environment matrices. Use a supported Ubuntu LTS guest as the reference environment; record actual distribution, kernel, shell, utilities and permissions. A lightweight guest can start with an estimated 1–2 vCPU, 1–2 GiB RAM and 10–20 GiB disk, subject to its real distribution and available host resources. These are estimates, not universal minimums. Use a headless guest or sequential local work if resources are scarce. No external cloud service is required. Do not buy resources just to complete a conceptual exercise.

### 5.1 Three admission tiers

| Tier | Environment | Permitted learning |
|---|---|---|
| A — ordinary-user local | Authorized Linux host or guest, private workspace, owned loopback fixture in the same network namespace | Read-only interface/route/socket inspection, local HTTP/TLS/UDP, synthetic files, parser tests and standalone workload scripts. No administrative network changes. |
| B — isolated private VMs | Authorized client and server with private isolated virtual switch, test accounts, verified host identities and recovery consoles | Approved private network connectivity, SSH authentication, transfer, local forwarding, session recovery, scoped remote diagnostics. Peer tests require separately authorized peer. |
| C — privileged disposable VM | Tier B isolation plus specific configuration backup, snapshot, alternate access, owner-reviewed one-change plan | Only specifically approved firewall/SSH changes or capture requiring privileges; verify access, negative cases and restoration. No host, WSL, shared-container or production mutation. |

```text
Tier A — same namespace and ordinary user
  Terminal B: curl / nc / ss / jq -> 127.0.0.1:<verified-port>
  Terminal A: owned synthetic service on loopback only

Tier B — isolated virtual switch (illustrative addresses)
  Client A 192.168.56.10/24 <--> Server S 192.168.56.20/24
                                      |
                          server loopback mock API
  Optional approved peer B 192.168.56.30/24
  Independent consoles; no public ingress, real-LAN bridge or unapproved egress

Tier C — disposable server only
  Approved baseline + console + backup/snapshot
      -> one reviewed change -> fresh positive/negative tests
      -> restore and independently verify
```

These are not automatically discovered addresses. Verify ownership, actual address, namespace, route, interface and destination port before each probe. Private address syntax is not proof of isolation. A host-only network can expose guests to the host; an internal isolated switch is preferable for privileged exercises. If a guest used NAT to install approved packages, verify and remove unintended ingress/egress and port mappings before tests. WSL2 NAT and mirrored networking have different host/guest connectivity and firewall implications; rootless containers can lack systemd, packet permissions and network namespace capabilities. Do not treat either as equivalent to a disposable server VM. A blocked permission is a reason to choose a sanctioned alternative, not to escalate privileges to complete a gate.

### 5.2 Tool inventory and applicability

| Area | Typical tools | Representative packages / prerequisites | If unavailable |
|---|---|---|---|
| Kernel networking and sockets | `ip`, `ss`, `tc` | iproute2; namespace visibility | Read supported output and mark missing live skill pending. |
| ICMP/path | `ping`, `traceroute`, `tracepath`, `mtr` | iputils-ping, traceroute, iputils-tracepath, mtr-tiny; actual permissions | Bounded provided traces for reasoning; no claim of measured loss. |
| Resolver | `getent`, `dig`, `host`, `nslookup` | libc-bin, dnsutils/bind9-dnsutils; approved private DNS | NSS localhost and supplied DNS cases are distinct. |
| Persistent networking | `nmcli` | network-manager when actually managing the lab | Identify actual manager; no competing service install. |
| Process/socket probes | `lsof`, `nc`, `ps` | lsof, netcat-openbsd, procps | `ss` plus owned PID for applicable ownership check; confirm nc implementation. |
| HTTP and TLS | `curl`, `wget`, `openssl`, `jq` | curl, wget, openssl, jq, ca-certificates; installed TLS backend | Use approved local fixture only; missing live HTTPS remains pending. |
| SSH and transfer | `ssh`, `ssh-keygen`, `ssh-agent`, `ssh-add`, `ssh-copy-id`, `scp`, `sftp`, `rsync` | openssh-client, openssh-server on admitted server, rsync | Offline configuration review and local rsync are partial evidence only. |
| Remote jobs | `tmux`, Bash, `timeout` | tmux, bash, GNU coreutils | Local tmux or standalone bounded worker; remote persistence still pending. |
| Firewall | `ufw`, `firewall-cmd`, `nft` | Select actual supported manager; not interchangeable | Review rule/change plan; no enforcement claim. |
| Capture and benchmark | `tcpdump`, `iperf3` | tcpdump, iperf3; explicit authorization and capabilities | Simulated traces and calculations; actual performance/capture pending where required. |
| Service/logs | `systemctl`, `journalctl`, `date` | Running applicable service manager and approved access | Foreground instrumented synthetic events; not live journal proof. |
| Fixtures and integrity | `python3`, `sha256sum`, `cmp`, `stat`, `mktemp` | python3, coreutils, diffutils; ordinary user | Reuse supplied fixtures, not real datasets or weights. |

Package names are representative Debian/Ubuntu names, not a universal installation procedure. Fedora/RHEL, minimal containers and BusyBox can differ. Consult the actual distribution package documentation and installed manual, including exit status, version-dependent options and local permission model. Only install necessary trusted packages in an authorized environment; no unreviewed package repositories, scripts piped from the network, forced upgrades, new capabilities or host changes. A version check alone is not a functional test. Preserve the stage documentation register and use applicable primary manuals when a command behaves differently.

### 5.3 Safe read-only tool inventory and workspace

Use this checklist in a dedicated ordinary-user Bash session. This only checks presence; it makes no network requests and installs nothing.

```bash
for tool in bash ip ss tc getent ping traceroute tracepath mtr dig host nslookup nmcli lsof nc ps curl wget openssl jq ssh ssh-keygen ssh-agent ssh-add ssh-copy-id scp sftp rsync tmux ufw firewall-cmd nft tcpdump iperf3 systemctl journalctl date python3 sha256sum cmp stat mktemp timeout; do
    if command -v "$tool" >/dev/null 2>&1; then
        printf '%s\tavailable\n' "$tool"
    else
        printf '%s\tunavailable\n' "$tool"
    fi
done
```

Confirm the actual admitted user and working filesystem before creating a fresh directory. Use the individual lab's stricter requirements for path selection and ownership. Do not copy placeholder values or reuse a directory containing valuable data. The guard exits the dedicated shell if it is running as root.

```bash
if [ "$(id -u)" -eq 0 ]; then
    printf '%s\n' 'Use the admitted ordinary account.' >&2
    exit 1
fi
umask 077
LAB_DIR=$(mktemp -d "$HOME/linux-net-lab.XXXXXXXX") &&
    cd "$LAB_DIR" && export LAB_DIR || exit 1
id -u
stat -c 'owner=%u mode=%a type=%F' -- "$LAB_DIR"
```

Verify that the directory belongs to your account and excludes group/other access; stop if ownership, path or permissions are wrong. Use fresh run-specific names and check every `cd`. Repeat workspace creation separately on each authorized VM. Avoid ambiguous paths in SSH/rsync templates; follow the approved wrapper and path constraints in the individual lab. Keep private raw material separate from sanitized outputs. Do not publish full environment variables, actual host identifiers, command history or key material.

## 6. Operational safety, trust and resource discipline

### 6.1 Admission before an active command

For each operation record the exact approved target, interface, namespace, port/protocol, account, owner, allowed traffic, intended observation, installed version, expected status, deadline, mutation scope and stop condition. Confirm the actual target from the independent inventory rather than from an example in a lesson. Determine if the operation is read-only, local fixture creation, bounded active probe, or a privileged state change. Record how to stop and recover. If any of these are unclear, stop active work and use documented or simulated reasoning while obtaining authorization. Do not scan ranges, probe unapproved public endpoints, access unrelated traffic, bypass organizational controls or enable wildcard/public listeners.

### 6.2 Secure remote access contract

- Verify the server host fingerprint through an independent trusted channel before relying on it. `ssh-keyscan` output alone does not establish trust. Keep a dedicated known-hosts file and strict checking; never suppress verification to make a test pass.
- Use the intended ordinary test account, a protected dedicated user key and approved public-key authorization. Keep private keys local, use passphrases where required, and avoid agent forwarding. Record only sanitized identity labels in shared evidence. A fresh connection must actually use the intended credential, not an already authenticated multiplexed connection.
- Preserve the previous working access and independent console for authorized changes. Verify the replacement key on a new connection before revoking the exact old authorization. Removing an agent identity is not remote revocation. Review the expected effect on existing sessions separately.
- Lab 04 revokes its temporary test key. Later labs and projects need a still-authorized identity; do not silently reinstall that revoked authorization. Its baseline profile uses `ClearAllForwardings yes`; use a separately approved forwarding profile for Lab 06 and applicable project paths. Retain strict host verification, scoped destinations, and all other restrictions. Check effective client configuration with the installed OpenSSH implementation when available.
- For local forwarding, bind the client listener to loopback and select the verified server-side loopback service. Do not expose a notebook to the network or disable notebook authentication. Verify the application contract after the forwarding listener appears. A successful listener setup is not proof of the destination's availability. Remote and dynamic forwarding are awareness topics, not unrestricted proxy deployment.

### 6.3 Privileged changes and rollback

Only the admitted Tier C workflow permits a reviewed state-changing exercise. Verify the current effective SSH/firewall policy, approved test service, working management path and independent console. Obtain a snapshot and specific configuration backup; plan a single change and rollback. Use the installed active manager, not commands for another distribution. Validate configuration syntax and effective settings; test a fresh management connection and positive/negative application flows. On failure, stop and restore through the approved console. Never disable SSH/TLS verification, firewall, SELinux or AppArmor as a shortcut, or apply rules blindly to an existing remote host. Verify restoration while the separate firewall test service is still available; a stopped listener cannot prove policy enforcement. Record structural configuration separately from changing counters. Lab 08 does not require learner-executed traffic-control mutation; prefer its simulated impairment comparison and read-only qdisc checks.

### 6.4 Common resource limits

These are module design caps or more specific existing lab contracts. Follow the narrower applicable limit. A command timeout is a wall-time control, not proof that every remote process stopped. A transfer rate is a pacing target, not an instantaneous network ceiling.

| Activity | Teaching limit and rationale |
|---|---|
| Active tests | Sequential, at most 10 attempts per scenario including failures; no repeated sweep or unbounded retries. |
| HTTP mock | Loopback only, actual ephemeral port, lifetime up to 180 s per phase plus grace; terminate owned service. |
| Normal HTTP | Connect 2 s, transfer 4 s, 4 KiB synthetic response limit where specified; verify actual size and version limitations. |
| Retry | At most one additional approved safe GET attempt; explicit total deadline; never automatic unreviewed POST retry. |
| SSH | Connect 3 s, one connection attempt; fixed remote command 15 s, interactive verification 60 s; dedicated agent lifetime 15 min in Lab 04. |
| Transfers | Maximum synthetic binary 4 MiB; 512 KiB/s rsync target, normal deadline 30 s plus grace, controlled interruption 2 s and one reviewed recovery retry. |
| Storage | Project 02 proposes 32 MiB available per relevant filesystem; verify actual capacity and staging/partial copies. |
| Forwarding | One foreground tunnel 120 s plus grace; use bounded fixture and owned listener verification. |
| Workload | Five steps, nominal 20 s; 8 s deliberate failure, 25 s normal deadline and separate 6 s interruption; no GPU or duplicate run. |
| Logs | At most 30 selected entries for scoped journal inspection; Project 03 synthetic processing input 16 KiB. Record only necessary fields; log limits do not guarantee privacy. |
| Packet capture | Own authorized traffic, maximum 12 packets, 96-byte snapshot length, 10 s deadline plus termination grace; no unrestricted payload dump. |
| Performance trials | One stream; 5 Mbit/s TCP or 2 Mbit/s UDP target for 5 s; 2–3 sequential matched trials where approved. |

Examples of theoretical planning: 4 MiB = 4,194,304 bytes; 512 KiB/s = 524,288 bytes/s, so an ideal full transfer needs 8 s before overhead. A 5 Mbit/s × 5 s payload target is 3,125,000 bytes; 2 Mbit/s × 5 s gives 1,250,000 bytes. Classic pcap with 12 records of at most 96 bytes has a bound of 24 + 12 × (16 + 96) = 1,368 bytes excluding filesystem overhead. These are calculated values, not measured network performance or guaranteed rate/storage allocation. A 96-byte snaplen can still include payload. Do not publish capture data just because a capture is short.

## 7. Practical laboratories and fixture reuse

Use [Labs/README.md](Labs/README.md) as the operational entry point. Complete the lab-specific guided and independent activities, including negative tests, actual evidence and cleanup. Each of the eight expanded labs has 11 gates (88 total); the lab guide retains the complete individual contracts. Do not convert this count into a score or substitute it for evidence.

| Lab | Main prerequisite | Primary evidence | Live environment need |
|---|---|---|---|
| 01 | SC01 | `interface-route-dns-evidence.md` | A for local; authorized B for peer/DNS |
| 02 | SC02 and local basics | `listener-evidence.md` | A |
| 03 | SC03, Lab 02 | `http-tls-matrix.md` | A with curl, jq, TLS tools |
| 04 | SC04, Lab 01 | `ssh-verification-evidence.md` | B, C only approved admin preparation |
| 05 | Lessons 22–23, Lab 04 | `transfer-manifest.tsv`, `transfer-log.md`, `recovery-notes.md` | B, local rsync fallback partial |
| 06 | Lessons 24–25, Lab 04 | `tunnel-topology.md` plus listener/request records | B with approved forwarding |
| 07 | Lesson 26, Lab 04 | `session-evidence.md` and finite synthetic progress logs | B, local tmux/standalone fallback partial |
| 08 | SC07, earlier network and security lessons | `network-baseline.md` | A/B with capture/performance permission as applicable |

The supplied mock in Labs 02, 03, 06 and 08 binds only to `127.0.0.1`, prints a dynamically selected port, and makes no upstream calls. `/health` returns HTTP 200 with a JSON object containing `status: ok` and string `request_id: lab-01`; `/unready` returns 200 with degraded status; `/broken` returns non-JSON; `/unauthorized`, `/limited`, `/error` and unknown paths represent 401, 429, 500 and 404. `/echo` demonstrates encoded queries and small JSON POST, `/artifact` returns the exact newline-terminated 13-byte CSV. It supports GET, HEAD and the documented bounded POST; HTTPS uses a disposable explicitly trusted certificate. It does not implement real authentication, quotas, redirects, Range recovery or actual inference. Its request ID is not a unique event-correlation identifier. Use the separately instrumented lesson 35 fixture for request-specific correlation, and Project 03's supplemental fixture for its additional response cases.

Reuse Lab 02's UDP echo and delayed-response helpers where required. Use Lab 03's certificate/hostname verification and remove the temporary key after tests; never modify global trust. Lab 05 uses a 13-byte CSV and optional 4 MiB binary; Project 02 uses its own two-data-row CSV and two-file version contract. Lab 07 supplies the finite workload, exclusive-attempt guard and independent verifier; do not infer completion from a session existing. Lab 08 supplies labeled simulated impairment comparisons and scoped live testing instructions. No live testing claim follows from reading the fixture code.

## 8. Integrated engineering projects

Read [Projects/README.md](Projects/README.md) for the required submission trees, dependencies and implementation milestones. Read [project-acceptance-criteria.md](Projects/project-acceptance-criteria.md) for detailed mandatory gates, tests, safety vetoes, traceability, review and proposed scores. The projects assess independent implementation, not a copied solution. Reuse the earlier methods, not revoked credentials, stale listeners or unreconciled configuration.

| Project | Integrated problem and deliverable | Acceptance coverage |
|---|---|---|
| 01 Secure remote Linux engineering workstation | Verified non-root remote access, least privilege, controlled firewall policy, private tunnel, bounded job, credential rotation and restoration. Submit topology, configuration change plans, test records, runbook and reproducibility evidence. | 12 functional, 9 non-functional, 14 tests, 13 gates |
| 02 Resumable dataset and model artifact transfer workflow | Immutable two-row CSV versions and deterministic 4 MiB binary, SCP/SFTP/rsync, controlled interruption, exact file-set and manifest verification, safe publication and preservation. Submit Bash automation, manifests, recovery/transfer logs and runbook. | 12 functional, 9 non-functional, 14 tests, 12 gates |
| 03 AI API connectivity and remote service diagnostics runbook | Network-to-application layered diagnosis, strict TLS, HTTP/JSON predicate, remote service comparison, scoped event correlation, bounded retry, known-good preservation and escalation. Submit independent controller, test matrix, decision tree, runbook and evidence. | 12 functional, 9 non-functional, 20 tests, 12 gates |
| Total | Three independent implementations | 36 functional, 27 non-functional, 48 tests, 37 gates |

P01 must restore the admitted baseline; later projects re-admit access rather than assume the previous test server remains running. P02 reuses verified transfer methods and provides a reliable publication design for P03 sanitized evidence. P03 uses actual remote and local comparison where required; mock authentication and quota response categories are not real policy enforcement. Use approved synthetic inputs throughout. A pending live capability stays pending even when the learner can explain it well.

### 8.1 Proposed integrated assessment mechanism

The original roadmap proposes 100 points per project and a minimum of 80, plus every mandatory applicable safety-critical/core practical condition. The expanded acceptance document retains all 37 project-specific mandatory gates, 48 test scenarios and 63 requirements. It proposes 20 five-point items with anchors 0, 2, 4, 5 and blank/pending; the detailed mechanism remains subject to review. Use that document rather than invent a second rubric here.

| Domain | Maximum points |
|---|---:|
| Conceptual architecture | 15 |
| Correct and scoped implementation | 25 |
| Safety and security | 20 |
| Independent verification and negative tests | 20 |
| Reproducibility, evidence and cleanup | 20 |
| Total | 100 |

A score is not the percentage of gates passed. At the proposed threshold, 20 baseline-quality items worth 4 points each yield 80. Higher scores reward stronger reasoning/evidence within scope, not unsafe additional tests or costly tools. Missing mandatory evidence or independent review remains pending, not a zero solely for missing environment and not a normalized pass. All mandatory gates and required tests must pass in each project, no unresolved safety veto, and independent reviewer confirmation. Explicitly optional test alternatives are governed by the actual project contract; no new live requirement or waiver is introduced here. Failed mandatory conditions require remediation; actual safety violations veto acceptance regardless of points. Never deliberately induce an actual security breach to demonstrate a veto.

## 9. Using the supporting documents and practicing independently

The five other module-root documents are companion learning tools, not replacement lessons. Use them as they become available. Start with the command reference after learning the purpose of each utility; do not copy an administrative command from a cheat sheet without the prerequisite lab and authorization.

| Supporting file | When to use it | Expected learning output |
|---|---|---|
| [command-cheat-sheet.md](command-cheat-sheet.md) | After each lesson, during bounded practice and revision | Choose the right utility, syntax and flags for the actual version; explain expected status and permissions. |
| [command-recall-and-troubleshooting-drills.md](command-recall-and-troubleshooting-drills.md) | After each SC and again after the suggested 24 hours and one week | Solve a fresh variant without notes: hypothesis, minimal authorized test, interpretation, follow-up and stop condition. |
| [learning-notes.md](learning-notes.md) | During every lesson/lab; review after each SC | Record your explanation, calculation/diagram, expected and actual output, negative test, correction and uncertainty. |
| [practice-questions.md](practice-questions.md) | Formative recall before labs/projects and final revision | Answer first, check the checkpoint later; create new variants, not memorized transcripts. |
| [mastery-assessment.md](mastery-assessment.md) | After completing theoretical and required practical work | Closed-notes assessment, independent demonstration, evidence review and explicit readiness decision. |

Spaced review times are suggestions. Distinguish factual recall from command selection, troubleshooting and practical verification. If you can name `ss` but cannot identify the actual owned listener or explain why a TCP connection does not prove HTTP readiness, your knowledge is not yet operational. If you can reproduce a guided curl example but cannot reject a degraded HTTP 200, repeat the application-contract exercise with a new response. If you can describe SSH identity but cannot verify the host independently, leave the live trust gate pending.

Suggested recurring questions (answer independently before consulting notes): What is my actual target and why am I authorized? Which layer am I observing? Which command makes the smallest useful observation? What would disprove my hypothesis? What would I inspect next if the result differs? What am I not entitled to conclude? How do I prove no unapproved listener, process, credential or configuration remains? Record your reasoning and ask a reviewer to challenge the evidence, not merely the final conclusion.

### 9.1 Evidence and independent review

Record UTC date/time, authorized scope, OS/kernel/tool versions, scenario ID, exact sanitized command, expected behavior, actual output or explicitly labeled simulation, exit status, units, observation, hypothesis, verification, limitation, cleanup and next action. Keep raw data privately only when authorized. Do not publish actual credentials, tokens, production prompts, real datasets, identifiable internal topology, entire journals, raw packet traces, global environment dumps or full verbose credential-bearing requests. Redaction is not a guarantee when raw logs contain arbitrary secrets; export only reviewed necessary fields and keep private material separate. A checksum verifies the bytes against a trusted reference, not provenance, confidentiality or truth of the diagnostic claim.

| Evidence kind | Meaning and boundary |
|---|---|
| Documented | Technical behavior confirmed for an applicable version; not proof of execution. |
| Expected / illustrative | Prediction or teaching example; not an actual observation. |
| Theoretical | Calculation with assumptions and units; not measured performance. |
| Simulated | Explicitly constructed trace or scenario; satisfies only allowed conceptual criteria. |
| Actual local mock | Measured behavior of owned synthetic local fixtures; not a real provider or remote test. |
| Actual authorized remote | Observed within the admitted private lab; requires appropriate client and server corroboration. |
| Independently reproduced | Reviewer verifies an actual allowed variant or required evidence; not self-report alone. |
| Pending / blocked | Required evidence, capability, permission, environment or review missing. Not a pass. |

Treat an actual response from a mock as both actual execution and synthetic service behavior. Do not claim actual authentication, quota, production security, sustained availability or model correctness from mock status categories. A successful transport, command exit, screenshot or valid checksum may support a claim but cannot independently prove all required properties. Inspect the correct layer, independently validate the output, and preserve negative evidence. If the evidence is inconsistent, investigate rather than choose the convenient result.

### 9.2 Cleanup and recovery across the module

After each phase, verify ownership before stopping only the test processes, tunnels, sockets, tmux sessions and agents that you created. Check both endpoints after interrupted transfers or remote workload commands; local timeout does not prove remote process termination. Remove only explicitly owned temporary files after evidence review. Revoke exact test authorizations via the verified replacement/recovery procedure; preserve unrelated access. Remove disposable TLS private material, leave global stores unchanged, verify that temporary listeners disappeared and restore specifically approved firewall/SSH changes via the baseline and independent console. Record fresh authorized access, healthy service while checking policy restoration, and remaining uncertainties. No global kill, reset, broad deletion, firewall flush or removal of unrelated user files. If a check fails, stop, preserve sanitized evidence and escalate to the responsible owner. Re-run affected gates on a new reviewed attempt; do not erase an earlier safety incident.

## 10. Personal module completion register

Complete one row for every original file. This register tracks **your learning**, not curriculum generation or author testing. The initial rows intentionally contain no assessment results. Use actual UTC dates and evidence references in your private learning record. For supporting files, record their completed use and associated review, not an invented practical command if the file has none. An unavailable future document stays pending; never mark it passed simply because its filename is listed.

Use the following statuses consistently: `not started`, `in progress`, `passed with evidence`, `pending environment/evidence`, `needs remediation`. `blocked` may be added as a reason in the pending field. For individual project tests and gates use the detailed acceptance document's status vocabulary, with optional-test exceptions only where expressly permitted. The completion register summarizes rather than overrides those finer-grained records. Guided and independent columns record actual completion or an explicit, justified not-applicable entry for a supporting-document activity; this does not waive any mandatory practical gate. Theory understood means you can explain it yourself. A passed status requires the source file's applicable criteria and independent evidence, not completion of the reading column alone.

| File | Theory understood | Guided practice | Independent practice | Evidence path / review | Status | Pending reason / next action |
|---|---|---|---|---|---|---|
| [SC01-Network-Interfaces-Routing-DNS-and-Configuration/01-network-interfaces-ip-addresses-subnets-and-loopback.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/01-network-interfaces-ip-addresses-subnets-and-loopback.md) | — | — | — | — | Not started | — |
| [SC01-Network-Interfaces-Routing-DNS-and-Configuration/02-ip-addr-link-route-and-neighbor.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/02-ip-addr-link-route-and-neighbor.md) | — | — | — | — | Not started | — |
| [SC01-Network-Interfaces-Routing-DNS-and-Configuration/03-hostname-hosts-resolv-conf-and-nss-resolution.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/03-hostname-hosts-resolv-conf-and-nss-resolution.md) | — | — | — | — | Not started | — |
| [SC01-Network-Interfaces-Routing-DNS-and-Configuration/04-ping-and-icmp-connectivity-limitations.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/04-ping-and-icmp-connectivity-limitations.md) | — | — | — | — | Not started | — |
| [SC01-Network-Interfaces-Routing-DNS-and-Configuration/05-ip-route-get-default-gateway-and-routing-diagnosis.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/05-ip-route-get-default-gateway-and-routing-diagnosis.md) | — | — | — | — | Not started | — |
| [SC01-Network-Interfaces-Routing-DNS-and-Configuration/06-traceroute-tracepath-and-mtr.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/06-traceroute-tracepath-and-mtr.md) | — | — | — | — | Not started | — |
| [SC01-Network-Interfaces-Routing-DNS-and-Configuration/07-getent-hosts-dig-host-and-nslookup.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/07-getent-hosts-dig-host-and-nslookup.md) | — | — | — | — | Not started | — |
| [SC01-Network-Interfaces-Routing-DNS-and-Configuration/29-networkmanager-nmcli-and-network-configuration-awareness.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/29-networkmanager-nmcli-and-network-configuration-awareness.md) | — | — | — | — | Not started | — |
| [SC02-Sockets-Ports-and-Connectivity-Testing/08-ss-listening-sockets-connections-and-port-inspection.md](SC02-Sockets-Ports-and-Connectivity-Testing/08-ss-listening-sockets-connections-and-port-inspection.md) | — | — | — | — | Not started | — |
| [SC02-Sockets-Ports-and-Connectivity-Testing/09-lsof-network-sockets-and-process-ownership.md](SC02-Sockets-Ports-and-Connectivity-Testing/09-lsof-network-sockets-and-process-ownership.md) | — | — | — | — | Not started | — |
| [SC02-Sockets-Ports-and-Connectivity-Testing/10-netcat-nc-tcp-udp-and-local-port-testing.md](SC02-Sockets-Ports-and-Connectivity-Testing/10-netcat-nc-tcp-udp-and-local-port-testing.md) | — | — | — | — | Not started | — |
| [SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/11-curl-http-methods-headers-and-response-codes.md](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/11-curl-http-methods-headers-and-response-codes.md) | — | — | — | — | Not started | — |
| [SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/12-curl-query-parameters-json-body-and-file-downloads.md](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/12-curl-query-parameters-json-body-and-file-downloads.md) | — | — | — | — | Not started | — |
| [SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/13-curl-timeouts-retries-timing-and-safe-credential-handling.md](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/13-curl-timeouts-retries-timing-and-safe-credential-handling.md) | — | — | — | — | Not started | — |
| [SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/14-wget-downloads-resume-and-integrity-verification.md](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/14-wget-downloads-resume-and-integrity-verification.md) | — | — | — | — | Not started | — |
| [SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/15-http-https-tls-certificates-and-openssl-s-client.md](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/15-http-https-tls-certificates-and-openssl-s-client.md) | — | — | — | — | Not started | — |
| [SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/16-proxy-environment-variables-and-no-proxy.md](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/16-proxy-environment-variables-and-no-proxy.md) | — | — | — | — | Not started | — |
| [SC04-SSH-Authentication-Configuration-and-Remote-Execution/17-ssh-client-server-host-keys-and-known-hosts.md](SC04-SSH-Authentication-Configuration-and-Remote-Execution/17-ssh-client-server-host-keys-and-known-hosts.md) | — | — | — | — | Not started | — |
| [SC04-SSH-Authentication-Configuration-and-Remote-Execution/18-ssh-keygen-key-pairs-passphrases-and-ssh-agent.md](SC04-SSH-Authentication-Configuration-and-Remote-Execution/18-ssh-keygen-key-pairs-passphrases-and-ssh-agent.md) | — | — | — | — | Not started | — |
| [SC04-SSH-Authentication-Configuration-and-Remote-Execution/19-ssh-config-host-aliases-identities-and-jump-hosts.md](SC04-SSH-Authentication-Configuration-and-Remote-Execution/19-ssh-config-host-aliases-identities-and-jump-hosts.md) | — | — | — | — | Not started | — |
| [SC04-SSH-Authentication-Configuration-and-Remote-Execution/20-ssh-copy-id-authorized-keys-and-access-verification.md](SC04-SSH-Authentication-Configuration-and-Remote-Execution/20-ssh-copy-id-authorized-keys-and-access-verification.md) | — | — | — | — | Not started | — |
| [SC04-SSH-Authentication-Configuration-and-Remote-Execution/21-remote-command-execution-and-quoting.md](SC04-SSH-Authentication-Configuration-and-Remote-Execution/21-remote-command-execution-and-quoting.md) | — | — | — | — | Not started | — |
| [SC04-SSH-Authentication-Configuration-and-Remote-Execution/27-ssh-connectivity-authentication-and-verbose-debugging.md](SC04-SSH-Authentication-Configuration-and-Remote-Execution/27-ssh-connectivity-authentication-and-verbose-debugging.md) | — | — | — | — | Not started | — |
| [SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/22-scp-and-sftp-secure-file-transfer.md](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/22-scp-and-sftp-secure-file-transfer.md) | — | — | — | — | Not started | — |
| [SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/23-rsync-over-ssh-incremental-transfer-and-resume.md](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/23-rsync-over-ssh-incremental-transfer-and-resume.md) | — | — | — | — | Not started | — |
| [SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/24-ssh-local-port-forwarding-and-remote-jupyter-access.md](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/24-ssh-local-port-forwarding-and-remote-jupyter-access.md) | — | — | — | — | Not started | — |
| [SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/25-ssh-remote-and-dynamic-forwarding-awareness.md](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/25-ssh-remote-and-dynamic-forwarding-awareness.md) | — | — | — | — | Not started | — |
| [SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/26-remote-tmux-and-long-running-training-jobs.md](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/26-remote-tmux-and-long-running-training-jobs.md) | — | — | — | — | Not started | — |
| [SC06-Firewalls-and-Remote-Access-Hardening/28-firewall-basics-ufw-firewalld-and-nftables-awareness.md](SC06-Firewalls-and-Remote-Access-Hardening/28-firewall-basics-ufw-firewalld-and-nftables-awareness.md) | — | — | — | — | Not started | — |
| [SC06-Firewalls-and-Remote-Access-Hardening/36-secure-server-access-hardening-and-key-rotation-awareness.md](SC06-Firewalls-and-Remote-Access-Hardening/36-secure-server-access-hardening-and-key-rotation-awareness.md) | — | — | — | — | Not started | — |
| [SC06-Firewalls-and-Remote-Access-Hardening/37-basic-firewall-rule-configuration-and-verification.md](SC06-Firewalls-and-Remote-Access-Hardening/37-basic-firewall-rule-configuration-and-verification.md) | — | — | — | — | Not started | — |
| [SC07-Network-Capture-Performance-and-Container-Networking/30-network-capture-with-tcpdump-on-authorized-lab-interfaces.md](SC07-Network-Capture-Performance-and-Container-Networking/30-network-capture-with-tcpdump-on-authorized-lab-interfaces.md) | — | — | — | — | Not started | — |
| [SC07-Network-Capture-Performance-and-Container-Networking/31-tcp-retransmissions-latency-throughput-and-packet-loss.md](SC07-Network-Capture-Performance-and-Container-Networking/31-tcp-retransmissions-latency-throughput-and-packet-loss.md) | — | — | — | — | Not started | — |
| [SC07-Network-Capture-Performance-and-Container-Networking/32-iperf3-bandwidth-testing-on-authorized-lab-hosts.md](SC07-Network-Capture-Performance-and-Container-Networking/32-iperf3-bandwidth-testing-on-authorized-lab-hosts.md) | — | — | — | — | Not started | — |
| [SC07-Network-Capture-Performance-and-Container-Networking/33-network-namespaces-and-container-networking-awareness.md](SC07-Network-Capture-Performance-and-Container-Networking/33-network-namespaces-and-container-networking-awareness.md) | — | — | — | — | Not started | — |
| [SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md](SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md) | — | — | — | — | Not started | — |
| [SC08-API-and-Remote-Service-Health-Diagnostics/35-remote-service-health-checks-and-log-collection.md](SC08-API-and-Remote-Service-Health-Diagnostics/35-remote-service-health-checks-and-log-collection.md) | — | — | — | — | Not started | — |
| [Labs/01-interface-route-and-dns-diagnosis.md](Labs/01-interface-route-and-dns-diagnosis.md) | — | — | — | — | Not started | — |
| [Labs/02-localhost-port-and-http-endpoint-testing.md](Labs/02-localhost-port-and-http-endpoint-testing.md) | — | — | — | — | Not started | — |
| [Labs/03-http-status-headers-timing-and-tls-inspection.md](Labs/03-http-status-headers-timing-and-tls-inspection.md) | — | — | — | — | Not started | — |
| [Labs/04-ssh-key-and-host-verification-in-local-vms.md](Labs/04-ssh-key-and-host-verification-in-local-vms.md) | — | — | — | — | Not started | — |
| [Labs/05-scp-sftp-and-rsync-transfer-with-checksum-verification.md](Labs/05-scp-sftp-and-rsync-transfer-with-checksum-verification.md) | — | — | — | — | Not started | — |
| [Labs/06-ssh-tunnel-to-private-local-demo-service.md](Labs/06-ssh-tunnel-to-private-local-demo-service.md) | — | — | — | — | Not started | — |
| [Labs/07-remote-session-reconnection-and-job-recovery.md](Labs/07-remote-session-reconnection-and-job-recovery.md) | — | — | — | — | Not started | — |
| [Labs/08-controlled-network-latency-and-packet-capture-lab.md](Labs/08-controlled-network-latency-and-packet-capture-lab.md) | — | — | — | — | Not started | — |
| [Labs/README.md](Labs/README.md) | — | — | — | — | Not started | — |
| [Projects/01-secure-remote-linux-engineering-workstation.md](Projects/01-secure-remote-linux-engineering-workstation.md) | — | — | — | — | Not started | — |
| [Projects/02-resumable-dataset-and-model-artifact-transfer-workflow.md](Projects/02-resumable-dataset-and-model-artifact-transfer-workflow.md) | — | — | — | — | Not started | — |
| [Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md](Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md) | — | — | — | — | Not started | — |
| [Projects/README.md](Projects/README.md) | — | — | — | — | Not started | — |
| [Projects/project-acceptance-criteria.md](Projects/project-acceptance-criteria.md) | — | — | — | — | Not started | — |
| [README.md](README.md) | — | — | — | — | Not started | — |
| [command-cheat-sheet.md](command-cheat-sheet.md) | — | — | — | — | Not started | — |
| [command-recall-and-troubleshooting-drills.md](command-recall-and-troubleshooting-drills.md) | — | — | — | — | Not started | — |
| [learning-notes.md](learning-notes.md) | — | — | — | — | Not started | — |
| [mastery-assessment.md](mastery-assessment.md) | — | — | — | — | Not started | — |
| [practice-questions.md](practice-questions.md) | — | — | — | — | Not started | — |

### 10.1 Review cadence

At the end of each SC, summarize the layer, relevant prerequisite, command-selection rationale, independent variant and remaining blocker. At the end of each lab, review all its gates and cleanup; refer to the actual lab evidence paths. At the end of each project, record all gate/test states, individual marks under the proposed rubric and reviewer outcome. For the final review keep separate counts of completed content, conceptual practice, pending live skills, independently passed labs/projects and module gates. A completion percentage is not an assessment score. The reviewer should replay representative safe variants and confirm every required gate. Missing tools or source files must be explicitly recorded rather than scored as completed.

## 11. Module mastery and exit criteria

Use [mastery-assessment.md](mastery-assessment.md) for the detailed final assessment when available. The parent roadmap proposes at least 80% on a closed-notes knowledge/diagnostic assessment and at least 80/100 on each of the three projects, with every applicable essential/safety condition independently satisfied. The original module gates below retain their intended scope. The later detailed assessment may refine implementation but must not silently waive the required skills, invent a historical rubric or treat unavailable evidence as passed.

| Gate | Independently demonstrate | Failure / pending disposition |
|---|---|---|
| G0 — admission | Upstream gates, authorized scope, ordinary-user workspace, versions, safe topology and recovery | Stop if unknown; conceptual only until admitted. |
| G1 — SC01 | Calculate subnet, explain routes, compare resolver and path evidence | Remediate wrong calculation or unsupported claim; direct DNS evidence pending if unavailable. |
| G2 — SC02 | Listener/process association, TCP positive/negative, actual UDP application response | Unsafe binding/exposure stops work; unavailable fixture leaves live requirement pending. |
| G3 — SC03 | Request/response, exact artifact digest, timeout/timing reasoning, strict TLS success and two negative cases | Weakened validation or leaked secret is a veto. |
| G4 — SC04 | Verified host and user key, strict fresh login, fixed remote command quoting/status and negative authentication | Missing approved SSH/console remains pending; unauthorized key acceptance requires investigation and remediation. |
| G5 — SC05 | SCP/SFTP/rsync, supported recovery and checksums, scoped tunnel and original-session reconnection | Incomplete integrity or unsafe exposure cannot pass. |
| G6 — SC06 | Approved change/rollback plan, actual authorized basic rule verification, credential rotation continuity | Stop for lockout or missing recovery; unavailable VM means pending. |
| G7 — SC07 | Authorized bounded capture, correct calculations, controlled baseline, namespace model | Missing authorized live capture/iperf environment remains pending for mandatory live evidence; no fabricated data. |
| G8 — SC08 | Exact HTTP/JSON health contract, failure matrix, server-side evidence and safe escalation | Acceptance of a degraded/invalid body needs remediation; missing remote branch remains pending. |
| G9 — integration | Eight labs and three projects with all required evidence, cleanup and independent review/replay | No unconditional mastery with core gates incomplete. |

The original roadmap's final challenge requires a new permitted synthetic failure from each applicable layer, minimal diagnostic plan, actual or explicitly allowed simulated observations, interpretation and unknowns; independently compute a new subnet and transfer estimate, verify a mock response and artifact digest, demonstrate verified SSH and a local-only tunnel in admitted VMs, and replay the approved firewall recovery plan. Explain the limits of Bash for more complex later automation. Do not expose any secret or real network information in the submitted evidence.

A project requires all its mandatory gates, required test scenarios, no unresolved veto and independent review, not just a combined average across three projects. The 37 project gates and 88 lab gates are detailed sub-assessments; the ten module gates summarize integrated competence and are not extra numerical weights. In particular, a local rsync fallback, a simulated packet trace or a standalone workload demonstrates specific local/conceptual skills but cannot certify required remote, capture or tmux skills. Follow explicitly permitted alternatives in the actual assessment source; when the roadmap and detailed requirements disagree, record the conflict for review rather than quietly lowering or expanding the requirement. The detailed project contracts require remote implementation for complete project acceptance even when the roadmap permits local conceptual progression. No assessment deadline justifies an unsafe test.

**Exit decision:** Record passed only after the required upstream, knowledge, lab, project and integrated gates are independently satisfied and the proposed assessment policy is confirmed. If any essential evidence is unavailable, record the precise pending condition, safe next step and reviewer. A safety breach vetoes the affected assessment attempt regardless of score; restore scope and repeat reviewed tests before reconsideration. Conceptual study may continue separately with mentor approval while practical gates remain outstanding. The generation of this README and the earlier instructional examples does not assess your actual mastery or freeze the curriculum.

## 12. Downstream Linux and engineering handoffs

Transfer verified artifacts and understanding, not live sessions or stale test state. Use sanitized evidence and rebuild authorized environments when needed.

| Destination | Reusable skills and artifacts | Deferred depth / boundary |
|---|---|---|
| `05-Linux-Performance-Monitoring-and-Troubleshooting/` | Interface/route baseline, socket ownership, HTTP timing, capture/throughput evidence and diagnostic matrix | CPU, memory, storage, I/O, GPU, systematic benchmarking and incident response. |
| `06-Integrated-Capstone-and-Linux-Readiness/` | Secure remote workstation, artifact manifest, service runbook, recovery and safety evidence | Integrated stage readiness; this module pass is not the stage pass. |
| `02-Python Programming & DSA/` | Synthetic local API fixtures, structured validation, error handling concepts | Python programming, network-programming implementation, algorithmic design. |
| `03-Data Engineering & Architecture/` | Transfer scopes, trusted checksums, versioned publication, metadata and provenance | Distributed ETL, replication, orchestration and streaming architecture. |
| `04-DevOps/` | Verified SSH, change plans, service logs, health checks, bounded baselines | IaC, fleet management, Kubernetes/CNI, service meshes, SRE/SLOs. |
| `05-Machine Learning Foundation/` and `06-Machine Learning Specialization/` | Dataset transfer, session/job-status reasoning and synthetic inference diagnostics | Actual model training/evaluation, distributed checkpointing, inference optimization and serving. |
| `07-Backend & Distributed Systems/` and `08-Full Stack AI Engineering/` | Failure layering, TLS trust, private application access and response contracts | API/backend implementation, distributed protocols, gateways and frontend development. |
| `09-Cloud AI Services for Enterprise/` and later solution, product, portfolio and agentic disciplines | Minimal exposure, trustworthy evidence, resource and cost boundaries | Cloud IAM, zero-trust architecture, production governance, commercial deployment and workflow orchestration. |

This module is foundational applied networking and remote operations, not advanced routing, enterprise subnet allocation, cryptographic protocol design, PKI lifecycle management, network forensics, VPN/overlay implementation, capacity planning, distributed tracing or production fleet administration. Network namespace awareness is not a container security certification. Neither a successful synthetic API response nor a 20-second job establishes real AI model performance. Use later curricula to deepen those capabilities without duplicating foundational work here.

### 12.1 Ready to continue

Before moving to Module 05, review the completion register, upstream admission and [module mastery assessment](mastery-assessment.md); retain the evidence and unresolved limitations. If an environment is blocked, use the [Labs guide](Labs/README.md) and [Projects guide](Projects/README.md) to identify exactly which practice remains to be executed. Reconcile the proposed rubric, schedule and any differing source contracts with the reviewer. Do not report pending skills as mastered. The correct next learning action is the first unmet prerequisite or independent gate, not automatically the next numbered file.
