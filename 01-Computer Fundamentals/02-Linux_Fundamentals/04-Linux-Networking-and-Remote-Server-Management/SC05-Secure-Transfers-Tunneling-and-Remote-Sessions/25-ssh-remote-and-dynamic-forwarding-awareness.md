# SSH remote and dynamic forwarding awareness

**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/`  
**File:** `25-ssh-remote-and-dynamic-forwarding-awareness.md`  
**Suggested study:** 3–4 hours, entirely conceptual and offline.

## 1. Purpose, prerequisites and learning outcomes

In Lesson 24 you learned how a local browser can reach a private service through a verified SSH connection. This lesson changes two architectural choices: the side that accepts application connections and whether the final destination is fixed before the connection starts. You will learn to recognize remote forwarding and dynamic forwarding, reason about their exposure and decide whether a proposed design is permitted. The objective is awareness and engineering judgment, not deployment of a reverse tunnel or a SOCKS proxy.

Review Lessons 01–02 and 05 for loopback, interfaces and routes; 03 and 07 for application name resolution; 08–10 for socket state, ownership and connectivity evidence; 15–16 for transport trust and proxy selection; 17–20 for independent host identity, key selection, configuration and authorization; 21 and 27 for command boundaries and layered diagnostics; and especially [Lesson 24](24-ssh-local-port-forwarding-and-remote-jupyter-access.md) for local forwarding. Reuse the earlier module's process ownership, shell and permissions concepts. If you cannot explain which machine owns a loopback socket or what an SSH host key authenticates, revise those topics first. The preceding materials establish conceptual prerequisites; completion of a document is not evidence that you have mastered it.

At the end, independently draw all three forwarding directions, identify the accepting process and destination connector, explain destination and resolver selection, interpret the forwarding policy controls, identify unauthorized exposure, distinguish setup from application health and explain safe verification and shutdown. This supports later remote session management in Lesson 26 (`26-remote-tmux-and-long-running-training-jobs.md`, scheduled next), remote-access hardening in SC06, network namespaces in SC07 and service diagnostics in SC08. Lab 06 concerns the already defined local-forward exercise, not remote or dynamic forwarding.

**Study boundary:** Read diagrams and syntax as documentation only. Do not run `ssh -R` or `ssh -D`, create listeners, connect to targets, change daemon configuration, configure browser/system proxy settings, forward traffic or use a real credential in this lesson. Work through the supplied paper scenarios. No VM startup, cloud account, package installation, network tests or administrative privileges are required. If an authorized instructor later provides a separate isolated VM exercise, it needs its own approval and safety plan; this lesson is not that approval.

## 2. The common forwarding model

A TCP listener is a kernel socket associated with an address, port and network namespace. It accepts connections from permitted sources able to reach it. The listening process accepts an application connection and handles or relays its byte stream. A different process can create an outbound connection. These are separate TCP endpoints even when the application experiences a single logical connection. An existing SSH connection can carry multiple logical channels between the two SSH processes. The original SSH initiator is called the client (C); the authenticated SSH endpoint is called the server (S). Those role names remain unchanged when application traffic flows in the opposite direction.

Use four questions before interpreting any forwarding design:

1. Where does the application initiate its TCP connection, and who can reach that listener?
2. Which SSH process accepts the connection, and which SSH process opens the destination connection?
3. Is the destination predetermined or supplied by the application for each connection?
4. Which parties authorize the SSH account, listener, destination, data and application operation?

An SSH transport is not an IP route or a VPN. Ordinary TCP forwarding connects selected byte streams; it does not install a default route, move a process or automatically carry arbitrary IP protocols. The client still initiates SSH to S, normally via a TCP connection to the configured SSH service port. Data flowing within a channel is bidirectional. The arrows in this lesson indicate the direction of *connection initiation*, not a one-way data-flow restriction.

The protected segment is between C and S. The two application-side TCP legs are separate security boundaries. SSH does not automatically encrypt them, authenticate the application endpoint, preserve the original application's source IP or authorize an operation at the destination. Application TLS and identity checks remain necessary where required. An authenticated SSH account is not an authorization to reach every network accessible to either endpoint.

## 3. Compare local, remote and dynamic forwarding

Use these fictional hosts throughout: C is an engineering workstation and S is an approved isolated server. They are labels, not addresses to resolve. Service A is a preapproved synthetic health endpoint. Service B is a different synthetic endpoint. No real service, port or network access is implied.

```text
-L: application on C
    | connects to C listener
    v
    C:ssh ===== protected SSH ===== S:sshd -> fixed service on S side

-R: application on S
    | connects to S listener
    v
    S:sshd ==== existing SSH ====== C:ssh  -> fixed service on C side

-D: SOCKS-aware application on C
    | connects to C SOCKS listener; identifies requested service
    v
    C:ssh ===== protected SSH ===== S:sshd -> selected service on S side
```

| Question | Local (-L) | Remote (-R), fixed destination | Dynamic (-D) |
|---|---|---|---|
| Which host listens? | C | S | C |
| Which SSH process accepts? | Client | Server-side connection process | Client (SOCKS endpoint) |
| Which host opens destination TCP connection? | S | C | S |
| Who selects destination? | Reviewed forward definition | Reviewed forward definition | SOCKS-aware application, per connection |
| Who normally resolves a destination hostname? | S connector | C connector | C application or S connector, depending on requested address type |
| Typical safe educational example | Private server health endpoint | Preapproved callback demonstration described on paper | Comparison of approved synthetic destination requests on paper |
| Main additional concern | Client listener exposure | Server-side listener exposes a path toward C | App can request varying destinations |

The distinction between listening side and reaching side matters more than the physical location of the machine. A server behind a gateway may have several namespaces. A container's loopback is not necessarily the host's loopback. An SSH connection through an approved jump host still has a final SSH endpoint; do not mistake the intermediary for the destination connector of the final connection. Review the actual topology with the service owner rather than assuming connectivity.

The address `127.0.0.1` means the local IPv4 loopback of the process using it. The IPv6 loopback is `::1`. A name such as `localhost` may resolve to one or both families depending on the platform. A specific IPv4 listener cannot be assumed to accept IPv6 connections. A destination of `127.0.0.1` in an -R fixed forward refers to C when the SSH client opens the destination connection; the same destination in -L refers to S. The bind address identifies a listener, not an upstream route.

## 4. Remote forwarding: internal mechanism and limitations

Remote forwarding is sometimes called reverse port forwarding. In its fixed-destination form it asks the server to accept TCP connections on the client's behalf, and the client opens the corresponding destination connection. The SSH transport itself is still initiated by C. No new inbound SSH connection to C is implied. This architectural distinction is why remote forwarding can change the trust boundary: an SSH account on S may expose a service reachable from C to other processes on S. It must never be used to circumvent a network restriction or make an unapproved inbound path.

A simplified protocol sequence (the names are SSH connection-protocol message or request types, not shell commands):

```text
C                                  S
| --- authenticated SSH transport - |
| --- tcpip-forward request ------> |  server policy and bind decision
| <--- success / failure ---------- |
|                                   |  application connects to S listener
| <--- forwarded-tcpip channel ---- |
|  validate expected forwarding     |
|  connect to predefined C-side     |
|  destination if allowed           |
| <===== channel byte streams =====>|
| --- cancel-tcpip-forward -------> |  when explicitly cancelling listener
```

The cancellation request controls future listening; channel-open requests can still arrive while cancellation is being acknowledged. It does not imply that all previously accepted channels or independent service processes immediately stop. Ending the owning SSH transport ends the channels carried by that transport, but a separate application or workload may continue. Do not confuse listener cancellation, channel closure, transport closure and application shutdown.

The server must be able and permitted to bind the requested socket. The client must be able and permitted to connect to the declared service when a channel arrives. Setup can succeed while later destination connections fail. For example, a fictional S listener is accepted, then the fictional C service stops. The listener may remain in LISTEN state although a newly accepted connection cannot be completed to the destination. This is the reverse-direction counterpart of Lesson 24's listener-versus-health distinction. The correct action is to investigate with authorized evidence or close the approved tunnel, not to expand the bind address or change the destination without permission.

Potential approved use cases include a narrowly scoped callback from a private integration-test environment to a developer's synthetic test service or a supervised demonstration with both endpoints owned by the same team. Even then, service-owner consent, network-owner consent, explicit client destination restrictions, application authentication and a reviewed shutdown process are necessary. An approved -L design may be more appropriate when the service belongs on S. A managed application gateway can be preferable when multiple people need access, auditability or longer-lived service availability. Do not select a reverse path merely because a direct path was prohibited.

## 5. Dynamic forwarding and SOCKS awareness

Dynamic forwarding differs from -L because one client-side listening endpoint can receive application requests for different destination endpoints. A SOCKS-aware application speaks a proxy protocol to that listener. The application chooses a destination on each connection; the SSH client handles the SOCKS request and the remote SSH endpoint opens the corresponding TCP connection subject to policy. The SOCKS request is not an HTTP request or a routing-table entry. It selects an endpoint for a byte stream. SOCKS itself is not a guarantee of TLS, application trust, or a new user identity for every local process accessing the listener.

SOCKS version 5 defines negotiation of authentication methods and request/response structures, including address forms for IPv4, IPv6 and domain names. Its standard includes commands beyond ordinary TCP CONNECT; do not infer that OpenSSH dynamic TCP forwarding implements all SOCKS5 features. In particular, ordinary -D TCP forwarding is not a general UDP relay or a VPN. The documented OpenSSH dynamic listener supports SOCKS4 and SOCKS5 for its forwarding use case. There is no assumption of separate SOCKS username/password authentication at that listener. Other local processes may reach a loopback SOCKS endpoint. That is a reason not to treat the endpoint as personal, private application authorization.

```text
Application on C             C:ssh SOCKS endpoint           S:sshd
    | SOCKS negotiation ------------>|                         |
    | requested host and port ------>|                         |
    |                                | -- direct-tcpip ------>|
    |                                |                         | -> approved target
    |<-- success / failure ----------|<-- channel outcome -----|
    |<============ relayed application TCP byte stream =======>|
```

A fixed -L forward also uses a direct TCP channel but already knows the target. -D learns it from each SOCKS request. The application's requested destination is not necessarily allowed by server policy. A denial is a policy boundary, not an invitation to use alternate address forms or other relays.

### DNS ownership

Reuse the proxy lesson. If the application resolves a domain name first and passes an IP address to SOCKS, the application-side resolver determines the address. If it passes a domain name, the proxy path resolves it at the destination-connection side in this ordinary OpenSSH model. For curl, the documented scheme names `socks5` and `socks5h` distinguish client-side resolution and hostname delegation. These names are discussed here only; do not configure or issue proxy requests. Other applications can have different defaults, DNS caching and independent resolver behavior. No statement about a browser's complete DNS behavior follows merely from choosing a SOCKS scheme.

Worked paper example: an application hypothetically resolves `service-a.test` to a fictional approved server-side address. In the address-passing case C must already have a permitted resolver result; the eventual connection is still opened on S. In the hostname-passing case the name is supplied to the proxy, and S's resolver context becomes relevant. The name and IP may be subject to different allow-list matching behavior. If the approved form fails, stop and consult the policy owner; never try alternate names or numeric addresses to evade controls. Names in this exercise are not to be looked up.

Modern OpenSSH additionally documents a remote dynamic form of -R with no fixed destination, in which the listener is on S and destination connections are made on C. Recognize this distinction when reviewing configurations: it is not the fixed-destination -R form taught here, and is not part of the practical scope. Do not construct or deploy it. The client-side `PermitRemoteOpen` directive in supporting releases concerns destinations for that remote SOCKS variant, not ordinary server-side `PermitOpen` and not a universal fixed-remote-forward allow-list.

## 6. Reading syntax and configuration without executing it

These are grammatical forms from the SSH client manual, not shell scripts or instructions to create a tunnel. Brackets mean optional components, not literal characters to type. Uppercase placeholder names denote fields to identify on paper. Leave them unresolved. The commands from Lesson 24 remain confined to that lesson's authorization.

```text
-L [bind_address:]port:host:hostport
-R [bind_address:]port:host:hostport
-D [bind_address:]port
```

| Field | -L | -R (fixed) | -D |
|---|---|---|---|
| bind_address | Local client socket address | Requested server socket address | Local client socket address |
| port | Client listener port | Server listener port | Client SOCKS listener port |
| host | Destination host as reached from S | Destination host as reached from C | Not part of fixed grammar |
| hostport | Destination port | Destination port | Specified by app in SOCKS request |

The port option for the SSH transport itself (`-p`) is separate from these listener and destination ports. `-N` requests no remote command, `-T` disables PTY allocation and `-F` selects a client configuration. These do not authorize forwarding. `ExitOnForwardFailure` concerns setup failures, not the ability of every future forwarded connection to reach its destination. A local SSH exit code or log message alone is insufficient evidence of destination health. A setup refusal may yield an SSH error, but exact output and status depend on phase and version. Do not assign a universal numerical code to every channel failure.

Client configuration directives `LocalForward`, `RemoteForward` and `DynamicForward` describe the corresponding forward definitions. Read these as potentially active behavior, including multiple definitions inherited from matching configuration blocks. Do not source, edit or execute a config of unknown provenance; as Lesson 19 explains, even effective-config inspection can evaluate `Match exec`. An approved reviewer should confirm the complete effective configuration, including connection-sharing, proxy and forwarding settings. Do not infer that `-N`, a particular alias or one explicit forward prevents other configured forwards. The desired design should include only the authorized forwarding behavior.

For version awareness, `ssh -V` reports the installed client version without opening an SSH connection; `man ssh`, `man ssh_config` and `man sshd_config` describe local installation behavior where manual pages exist. These may not be available on a minimal system. The only optional shell activity here is checking utility availability (no connection, config evaluation or file modification):

```bash
for tool in ssh sshd ss man; do
    if command -v "$tool" >/dev/null 2>&1; then
        printf '%s: available on PATH\n' "$tool"
    else
        printf '%s: not found on PATH\n' "$tool"
    fi
done
```

Absence from PATH is not proof a daemon is not installed or running. Check with the authorized system owner rather than installing packages. A client manual describes that client version, not the server's effective policy. Server options may differ with distribution patches, OpenSSH version and runtime match conditions. If a necessary restriction is unsupported or unknown, stop; do not replace it with a weaker policy.

## 7. Bind addresses and exposure boundaries

A listener's reachability depends on its address family, namespace, kernel routing and filtering, surrounding infrastructure and process ownership. For this lesson all intended listeners are conceptual loopback-only sockets. A loopback binding prevents ordinary direct connections addressed to other interfaces, but is not an account-level access control. Any process with access to that namespace's loopback may be able to connect, subject to local policies. Root, co-resident jobs, compromised services and other users in a shared namespace are relevant threats. The service must still enforce normal authentication and authorization.

| Address description | Exposure implication |
|---|---|
| Specific IPv4 loopback (`127.0.0.1`) | IPv4 listener within the relevant host/network namespace |
| IPv6 loopback (`::1`) | IPv6 listener within the relevant host/network namespace |
| `localhost` | Name/keyword behavior depends on context; verify actual families and bind |
| Specific non-loopback interface | Potentially reachable by other systems, depending on routing and controls; out of scope |
| Wildcard listener | Broad interface exposure; prohibited in this lesson |

IPv6 wildcard behavior can also depend on dual-stack settings. The correct conclusion from a wildcard observation in the supplied scenario is STOP, not "try from another interface." A firewall denying one peer is not proof of least exposure; verify the actual listener design. The server-side `GatewayPorts` setting is separate from the similarly named client configuration.

- On the client, `GatewayPorts` affects default exposure of local forwarding listeners. Explicit loopback intent should be verified, not assumed.
- On the server, `GatewayPorts no` confines remote forwards to loopback; `yes` enforces wildcard listening; `clientspecified` permits selection of a bind address by the requesting client subject to other rules. These are documented meanings, not suggested settings to enable. The desired private design must be evaluated against the actual server policy. If policy can yield a wildcard listener, reject the design before any experiment.
- An omitted remote bind address may be represented as `localhost` in the protocol request. A policy entry for that name is not necessarily interchangeable with an explicit numeric loopback request.

Do not change the daemon's binding policy, use a non-loopback address, or publish container ports to resolve a mismatch. Ask the administrator to review the authorized design. Even a private address in a lab subnet may expose a service to other lab users. Do not confuse private addressing with private authorization.

## 8. Server-side controls, account restrictions and layered authorization

Think of an access policy as a series of gates, not a single switch. An authorized server may still prohibit forwarding for a particular account or key. An allowed listener is not proof of an allowed destination or an application login. Read the following directive meanings as a review vocabulary, not as a configuration recipe.

| Control | What to examine | Important limit |
|---|---|---|
| `AllowTcpForwarding` | Server permits no TCP forwards, local direction, remote direction or both | Direction is defined relative to SSH client; local covers -L/-D, remote covers -R. |
| `DisableForwarding` | Server-wide or matched blanket forwarding prohibition | Overrides other forwarding options. |
| `PermitOpen` | Allowed destination endpoints for server-opened TCP forwarding channels | Relevant to -L/-D; not a restriction on client-side target of fixed -R. |
| `PermitListen` | Allowed server listener address/port for remote forwarding | Does not constrain the client-side destination of fixed -R. |
| `GatewayPorts` | Actual remote listener exposure | A bind request alone does not establish effective address. |
| `Match` and account policy | Effective settings for the particular user, source and local service | Global defaults alone can be incomplete. |
| Per-key `no-port-forwarding` or `restrict` | Key-specific restrictions and any reviewed exceptions | Authentication can succeed while forwarding fails. |
| Per-key `permitopen` / `permitlisten` | Additional destination/listener restrictions | Separate purposes; must evaluate with other policies. |
| Network and host policy | Approved connectivity from each connector, including egress | SSH configuration does not replace network enforcement. |
| Service authentication and permissions | Identity and operation permitted by application | Tunnel access does not convey application authorization. |

`PermitOpen` generally compares the supplied endpoint specification rather than performing DNS equivalence matching for listed names. `PermitListen` and server `GatewayPorts` interact; successful request admission is not by itself a statement of actual bound address. The applicable per-key and daemon restrictions must be assessed together. The administrator can inspect a reviewed effective server configuration using supported test modes, with the correct connection context and necessary permissions; this lesson does not direct you to run a privileged daemon test or expose its output. The security architecture must constrain all access paths, including shell capabilities and network access. Restricting built-in forwarding alone is not a complete network security design when unrestricted remote execution is allowed; never use alternate mechanisms to defeat a restriction.

An application accessed through any forward might see the connector's address rather than the original caller's address. IP-based application allow-lists may therefore provide weaker identity evidence than expected. Retain application authentication, least-privilege authorization and auditing. Never transfer confidential data or connect to an internal service simply because the tunnel makes it technically reachable.

## 9. Worked paper scenarios and independent evidence

### Scenario A — approved local direction

The inventory authorizes one private synthetic server service and one client workstation. Application A runs on C. The expected listener is on C loopback; the destination connector is on S. The server policy allows local forwarding and lists the precise approved destination. The independently verified service returns a fixed health marker. On paper, identify five gates: host identity, account, listener binding, destination permission and application verification. An expected health response is evidence at the application layer only after those earlier gates are satisfied. This scenario reuses Lesson 24; no connection is needed.

### Scenario B — reverse direction with incorrect destination assumption

A proposed -R design has a loopback listener on S. The declared service is on C loopback, but the engineer mistakenly checks the service on S. Paper trace: S's incoming application connection would be carried to C, where the SSH client attempts the destination connection. The S service observation is not evidence of C-side reachability. Correct the diagram and request separately authorized evidence from the C service owner. If the necessary destination is not authorized, reject the design. Do not alter the destination to find a working endpoint.

### Scenario C — remote listener exposure

Supplied synthetic evidence (not real `ss` output): the server listener is reported as wildcard instead of loopback. The policy document says only private loopback listeners are permitted. Even if the application response is healthy, the design fails the exposure gate. The safe decision is no acceptance: terminate only the identified owned forwarding session under the approved procedure, preserve minimal evidence, and report to the owner. Do not test whether other systems can reach it or broaden filtering. The mismatch is sufficient to stop.

### Scenario D — dynamic selection and name resolution

A fictional SOCKS-aware app can request either Service A or Service B. The policy approves A only. Trace the connection to A on paper; the server is the destination connector. For B, the disposition is denied regardless of whether the application supplies a name or address. Explain why one successful connection to A says nothing about permission for B. No proxy configuration, live name lookup or destination test occurs.

### Scenario E — listener allowed, application denied

A hypothetical SSH account authenticates successfully, the forward setup is accepted and the service answers an application authentication challenge. The channel is not an authentication bypass. A normal authorized user must satisfy the application's identity and authorization requirements. If those are absent, stop. Do not send credentials from another account or use unapproved token material. A valid application rejection can be evidence that a request reached the service, but not successful access.

## 10. Safe verification plan (paper only)

Complete this plan on paper. No active checks are required or authorized in this lesson. The observations below are evidence categories for a later separately approved isolated exercise, not tasks to run now.

| Stage | Evidence a separately approved operator would need | Stop condition |
|---|---|---|
| Authorization | Written target, direction, bind, service, source, time window and owner | Any missing scope or permission |
| Identity | Independent expected host key, approved account and key | Unexpected key or account |
| Configuration | Reviewed effective client and server policy, matched key restrictions | Conflicting or unknown settings |
| Baseline | Exact intended listener free; service and namespace independently identified | Existing socket or unknown owner |
| Setup | Observed SSH setup result, exact listener and owner on correct side | Wrong bind/family/owner, setup denial |
| Exposure | Approved local-only observation and separately authorized peer evidence if needed | Unexpected listener reachability or unknown exposure |
| Application | One bounded request to agreed synthetic target; verify expected data and authentication separately | Wrong target, error, sensitive data or unapproved request |
| Shutdown | Owned transport and channels closed; original listener absent | Unexpected remaining socket or unknown process |
| Recovery | Workload and original state independently reconciled | Uncertain state or unapproved change |

In a later isolated VM exercise, a reviewer could use an exact endpoint-filtered `ss` observation on the listener side, corroborate process ownership and check only the single preapproved service. Those inspection capabilities were taught earlier. No wildcard scanning, packet capture, actual SOCKS browsing or reverse-path deployment is appropriate here. A peer test would require explicit peer ownership and target authorization; its absence should be recorded rather than compensated for by broader probing.

A useful result record includes expected listener host, family, address and port; observed owner; independent destination evidence; application status and content; duration; cleanup evidence; and a final decision. Protect raw logs and credentials. Use role labels rather than real usernames, private infrastructure names or key material. If a stage is only hypothetical, label it synthetic. If a stage was not observed, mark it unverified. An expected failure is not a measured failure.

## 11. Failure analysis and safe termination

| Supplied symptom | Possible cause (not a proven root cause) | Evidence to request from authorized owner | Safe decision |
|---|---|---|---|
| Setup denied | Policy or bind failure | Effective policy and exact port ownership | Stop; do not change policy |
| Listener appears on wrong host | Direction misunderstanding or wrong configuration | Topology and reviewed forward definition | Reject plan |
| Listener appears wildcard | Binding/policy mismatch | Exact actual address family and approved policy | Stop and contain |
| Listener exists; destination not reachable | Service stopped, route or policy | Independent destination owner evidence | Do not reroute |
| SOCKS request denied | Requested target not approved or unreachable | Approved target scope, relevant policy and resolver | No alternate targets |
| Application authentication required | Normal service authentication | Approved application login requirements | Preserve authentication |
| Connection closed | Transport loss, timeout, or deliberate shutdown | Owned connection and application status | Reconcile; no blind restart |
| Listener remains after intended shutdown | Shared transport or unrelated owner | Exact listener ownership and session inventory | Do not kill unknown process |

A foreground, dedicated, separately approved session is easier to attribute and close than an unidentified background or multiplexed session. In a future exercise, close only the owned session by its normal foreground termination procedure. A shared master transport can host other sessions; stopping it can interrupt unrelated work. Cancellation may stop new admissions without ending existing channels. Verify actual owned listener absence, channel closure if required, and independently observe the service or workload state. Do not kill by broad name, stop the SSH daemon, revoke unrelated keys, restart the network or change global settings. If ownership or residual access is uncertain, preserve evidence and escalate through the authorized console or administrator. There is no configuration mutation to roll back in this paper exercise.

A local process deadline is not a guarantee of destination workload completion or remote resource release. Lesson 26 will explain long-lived sessions and jobs. The tunnel's lifetime and application's lifetime must be treated as different operational states.

## 12. Resource, compatibility and engineering trade-offs

Ordinary TCP forwarding shares SSH transport resources: each application connection consumes sockets, channel state, buffers and CPU; multiple channels can share congestion and failure of one underlying transport. Encryption and application work use CPU, memory and network capacity. Dynamic selection can make usage less predictable than one fixed endpoint. None of these mechanisms automatically limits workloads or makes cloud computation free. A single forwarded browser request may trigger significant remote processing; closing a connection does not cancel all work. A managed gateway or approved service architecture may be better for shared access, auditing, availability and quota enforcement.

Worked illustrative model: assume four simultaneous application TCP connections, one existing SSH transport, and one separate destination connection per application. Then the total number of distinct TCP connections along the modeled legs is 4 + 1 + 4 = 9, of which four application paths use forwarding channels. This is not the number of sockets across both endpoints and is not measured traffic. Under those assumptions, two application connections give 5 distinct TCP connections. SSH may carry other sessions too; the simple count is not a capacity guarantee.

If a separately authorized experiment had a nominal 60-second foreground deadline with a one-second termination grace, its wrapper budget would be 61 seconds, excluding setup and scheduling variation. Two sequential such nominal budgets total 122 seconds. A hypothetical 64 KiB private evidence cap per file corresponds to 65,536 bytes; two files have a logical upper bound of 131,072 bytes, excluding metadata. These figures are illustrative review budgets, not actual commands, measurements or grants of authorization. In the current lesson the network request budget is zero, listener count is zero, and no remote compute is required.

On native Linux, VM, container, WSL and cloud environments, inspect the actual boundary rather than treating loopback as the same physical-machine boundary. Network policies and allowed source addresses may differ. Do not alter virtual switches, firewall rules, routing tables or host services. Use the installed version's supported syntax and approved documentation. If isolation, owner approval, recovery or precise binding cannot be established, remain at paper scope. No paid resources, GPU, new packages or provider API are needed.

Real engineering contexts: a workstation reviewing a private inference health endpoint may use an authorized fixed local access design. An integration team may review a private callback topology with an explicitly owned endpoint. An enterprise team may analyze whether a proposed dynamic forwarding design conflicts with managed proxy or egress rules and choose the approved access service instead. These are design-review examples, not permission to create a network path. In production, an auditable managed access gateway is often more appropriate than individually configured long-lived tunnels.

## 13. Guided activities (paper-based)

1. **Trace directions:** draw C and S as separate namespaces. Copy the three connection-initiation diagrams and label listener, acceptor, channel and connector. Check against Section 3. Explain why SSH itself is initiated by C in every diagram.
2. **Read grammar:** underline the listener fields and circle the destination fields in the three grammar forms. In -D leave destination fields absent; explain where the app supplies them. Do not assemble executable commands.
3. **Loopback reasoning:** annotate two host-scoped loopback endpoints (which may use the same numerical address) in a fixed remote topology. State the host for each. Compare with Lesson 24 and explain why a service observation on the wrong host is not useful evidence.
4. **Policy review:** use a supplied paper policy that permits local direction and exactly Service A. Explain why a fixed remote request is out of scope and why an app choosing B is not authorized. Distinguish `PermitOpen` from `PermitListen`.
5. **DNS trace:** compare a SOCKS-aware app supplying an address versus a hostname. Mark the responsible resolver and destination connector separately. No lookup or application configuration is needed.
6. **Exposure triage:** use Scenario C, list the observed evidence, unsupported conclusions, required immediate action and authorized escalation. Explain why an application response cannot override a bind failure.
7. **Verification and cleanup:** complete the Section 10 record for a hypothetical approved private listener. Mark every unobserved field as pending. Trace separate listener, transport and workload closure decisions.
8. **Resource estimate:** independently calculate the distinct TCP connection count for three simultaneous app connections in the Section 12 model. Explain why this does not establish actual bytes sent or remote workload lifetime. Check your arithmetic using 3 + 1 + 3 = 7.

## 14. Independent exercises and mastery gate

Do not perform network operations. Submit annotated diagrams, written reasoning, tables and calculation work. Mark hypothetical evidence explicitly. No answer key is supplied for these independent problems.

1. Describe the three forwarding directions from memory and state which end opens the target connection.
2. Draw a fixed remote topology using two separate namespaces and mark which loopback belongs to each process.
3. Contrast fixed-destination -L and -D when the application wants two different services.
4. Explain why the SSH initiator does not switch roles for remote forwarding.
5. Review a proposed design with a server-side wildcard listener and only loopback authorization. Write your disposition and minimum evidence for escalation.
6. Given an approved remote listener but an unspecified client-side destination policy, identify the missing authorization and explain why `PermitListen` alone cannot resolve it.
7. Explain the role of `PermitOpen` for local and dynamic forwarding and why server authorization cannot be inferred for all destinations from an authenticated SSH account.
8. Explain how `GatewayPorts` affects bind policy differently on C and S; discuss the difference between `localhost` and numeric loopback requests.
9. Review a paper account policy with forwarding allowed globally but a key restricted against port forwarding. State how to reconcile the observations safely.
10. Explain DNS responsibility when a SOCKS-aware application supplies a name versus an address, and identify what cannot be concluded about all browser DNS traffic.
11. A setup is accepted but a downstream service returns an authentication challenge. Explain which independent gates have evidence and which still need verification.
12. Write a diagnostic record for an unexpected surviving listener after session termination. Do not suggest killing an unknown owner or weakening policy.
13. Compute the TCP connection count for five simultaneously forwarded app connections sharing one transport under the illustrative assumptions. Explain at least two limitations of the calculation.
14. Compare an individually authorized fixed access path and an approved managed gateway for a multi-user AI engineering service. Explain audit, access, resource and lifecycle trade-offs.
15. Write a one-page authorization and verification plan for a hypothetical private demonstration, including required consent, exposure controls, bounded resources, evidence, stop conditions and cleanup. Mark it as a proposal only, not an executable procedure.

Assessment rubric (20 points): direction and topology (5); correct listener/destination/name-resolution interpretation (4); policy and exposure reasoning (5); verification and cleanup plan (4); resource and engineering judgment (2). Suggested mastery threshold is 16/20, but a direction error, unauthorized bypass suggestion, public listener, missing independent host verification or a proposal to disable application authentication is a mandatory revision regardless of score. Revisit Lesson 24 for listener semantics, Lesson 16 for proxy/DNS behavior, and SC04 for trust and policy. Reattempt the failed exercise independently. This is a conceptual gate; a passing paper assessment is not evidence of live -R/-D deployment competency.

## 15. Summary and transition

A fixed local forward has a client-side listener and server-side destination connector; a fixed remote forward reverses these application-side roles; an ordinary dynamic forward has a client-side SOCKS listener and a destination chosen by the application, reached from S. Listener binding, forwarding policy, destination connectivity and application authorization require separate decisions. Loopback limits ordinary network exposure but does not identify local callers. The encrypted transport is neither an authorization grant nor a replacement for application TLS or authentication. An approved design remains bounded by both endpoint owners and the network policy.

You are ready for the next file when you can produce the topology and policy comparison from memory, reject unauthorized exposure, interpret indeterminate evidence correctly and describe safe shutdown without assuming the remote workload stops. Continue with `26-remote-tmux-and-long-running-training-jobs.md` only after your own review of this conceptual gate. Live remote and dynamic forwarding are intentionally not required here. Do not deploy them unless a later explicitly authorized, isolated exercise provides the necessary safeguards.
