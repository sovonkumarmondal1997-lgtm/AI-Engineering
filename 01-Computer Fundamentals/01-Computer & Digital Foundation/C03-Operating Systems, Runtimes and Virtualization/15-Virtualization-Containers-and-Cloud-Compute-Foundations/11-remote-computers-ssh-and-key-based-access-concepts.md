# Lesson 11 — Remote computers, SSH and key-based access concepts

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `15-Virtualization-Containers-and-Cloud-Compute-Foundations/`  
**File:** `11-remote-computers-ssh-and-key-based-access-concepts.md`

## 1. Introduction

In the preceding lessons, you learned how physical hosts, virtual machines, containers and cloud instances provide different environments for executing programs. A cloud compute instance may be located far from your workstation. Its operating system, memory, storage and processors belong to that remote execution environment, not to your laptop. You still need a controlled way to interact with it.

Secure Shell (SSH) is a network protocol commonly used for remote login and command execution. It allows a client and server to establish a protected communication channel across a network that need not itself be trusted. A secure session involves more than encrypting bytes: you need to establish that the remote server is the intended one, demonstrate an identity the server accepts, and stay within the permissions and purpose approved for that account.

Consider an AI engineer who has an approved Linux training worker. The engineer types a request on a laptop; the worker executes a program using its own processors, reads its own files and returns output to the laptop. The engineer may see the output on a local terminal, but that does not mean the computation took place locally. Similarly, closing the terminal does not necessarily terminate the worker or stop its cloud charges.

This lesson establishes that mental model. You will learn why server host keys and user authentication keys serve different purposes, why private keys do not need to be transmitted to a server, and how to reason about failures without bypassing security controls.

**Scope:** conceptual architecture, protocol behavior, key-based access, identity verification, permissions and safe reasoning. Key generation, key installation, real remote connections, file transfer, tunnels, SSH service configuration and remote job management belong to later authorized Linux networking and administration lessons. No live remote operation is required here.

## 2. Prerequisites and learning objectives

### 2.1 Recall before studying

| Prior learning | What to recall | Quick readiness check |
|---|---|---|
| Module 11 — Terminal, Shell and Linux Fundamentals | Terminal versus shell; commands and output | Can you explain the difference between a window displaying text and a process interpreting a command? |
| Module 13 — Computer Networks and Internet Fundamentals | IP addresses, DNS, TCP, ports and routing | Can a hostname resolve correctly while the requested service remains unreachable? |
| Module 14 — Computer Security, Privacy and Reliability | Confidentiality, integrity, authentication, authorization, least privilege and safe credential handling | Can a person prove identity but lack permission to read a file? |
| Lesson 09 — Cloud compute instances and instance types | Remote instance, network interface, guest OS and resource lifecycle | Can a running cloud instance consume resources without an active terminal session? |
| Lessons 01–10 — Execution environments | Physical and virtual resources, kernel boundaries and local/remote placement | Which kernel handles a program running inside a remote VM? |

Expected readiness: yes to the conceptual distinctions above. If any answer is unclear, revisit the relevant lesson. Encryption awareness from the networking/security modules is useful; no cryptographic mathematics or administrative experience is assumed. SSH is its own protocol, not an application of TLS.

Before reading further, write two sentences in `learning-notes.md`: (1) what you think happens when you connect to a remote computer and type a command; (2) how you think the computer knows who you are. Keep your initial explanation for the mastery review.

### 2.2 Learning objectives

By the end, you should be able to:

- Define remote host, SSH client, SSH server, transport connection, session and account.
- Trace a command and its output from a local terminal to an authorized remote execution environment and back.
- Explain the roles of encryption, integrity protection, server identity verification, user authentication and authorization.
- Distinguish the server's host key pair, the user's authentication key pair and negotiated transport secrets.
- Explain a public-key authentication signature without suggesting that a private key is uploaded to the server.
- Explain a host fingerprint and the separate purposes of `known_hosts` and `authorized_keys`.
- Respond safely to unknown or changed server identity and handle credentials appropriately.
- Interpret a placeholder SSH command and classify common failure symptoms using evidence.
- Explain why opening or closing an SSH session does not automatically allocate or release a cloud instance.

## 3. Local computing versus remote computing

### 3.1 Where does a program execute?

A **local computer** is the machine or execution environment from which you interact. A **remote computer** is another computing environment accessed across a communication path. It may be a physical server, a VM, or a service running in a container. Local and remote are relative to the observer: a VM on the same physical host can be a separate network endpoint even though it is nearby.

| Property | Local execution | Remote shell execution (typical) |
|---|---|---|
| Keyboard and display | Local device | Local device |
| Command interpreter | Local shell | Remote shell or permitted command handler |
| Program CPU and memory | Local execution environment | Remote execution environment |
| File path interpretation | Local filesystem view | Remote account's filesystem view |
| Network dependency | Not necessarily required | Required to establish and maintain an ordinary interactive connection |
| Access policy | Local OS policy | Remote account, server and OS policy |

The last four rows describe the program being executed, not every process involved. The SSH client itself still consumes local resources. The remote SSH service also consumes remote resources. A mounted network filesystem can add another storage boundary; do not infer the physical location of storage from a path alone.

### 3.2 Visualize the execution path

```text
LOCAL EXECUTION ENVIRONMENT           REMOTE EXECUTION ENVIRONMENT
+-------------------------+           +----------------------------+
| Keyboard / display      |           | SSH server                 |
| Terminal                |           | Remote account policy      |
| SSH client process      |<=========>| Remote shell or program    |
| Local operating system  |  network  | Remote OS kernel           |
| Local CPU / RAM / NIC   |           | Remote CPU / RAM / disk    |
+-------------------------+           +----------------------------+
```

The double arrow represents bidirectional communication protected by SSH after the transport has been established and the endpoint has been verified. Network devices forward packets; they do not execute the remote shell command. In a remote VM the guest kernel and virtual resources sit above the provider's virtualization layer, as in Lesson 03.

Suppose a paper scenario has a local laptop with 8 GiB RAM and a remote worker with 32 GiB RAM. A hypothetical remote job needs 12 GiB RAM. Its memory requirement is evaluated against the worker's available memory, including other workloads and any limits. It is not rejected merely because the laptop has 8 GiB. Nor can the laptop and worker RAM be added to claim 40 GiB is available to a single ordinary process. Actual fit remains unknown until workload and remote environment evidence are available.

### 3.3 Terminal, shell and SSH client

These are distinct software roles:

| Component | Responsibility |
|---|---|
| Terminal | Presents text and accepts interaction; may host a local or remote shell session. |
| Shell | Interprets command syntax and requests execution of programs in its own environment. |
| SSH client | Establishes the protocol connection, verifies the server, participates in authentication and exchanges session data. |
| SSH server | Receives authorized connections, presents its identity, evaluates authentication and creates permitted session channels. |
| Remote operating system | Enforces process, filesystem, device and account permissions and schedules remote work. |

The same local terminal can display several different environments over time: a local Windows shell, an existing WSL shell, or a remote Linux shell. A familiar prompt, Linux command or hostname-looking string is not reliable proof of physical location or ownership. Before any real action, confirm the intended execution context using approved environment information.

## 4. SSH communication architecture

### 4.1 What SSH provides

SSH version 2 is a protocol suite designed to support secure interaction with remote systems. OpenSSH is an implementation of that protocol. The `ssh` client and `sshd` server are familiar OpenSSH programs, but an organization may use other compatible clients, managed gateways or server implementations.

| Security property | Meaning in this lesson | What it does not establish |
|---|---|---|
| Confidentiality | Protected session contents are not readable by ordinary network observers under the negotiated cryptographic assumptions. | That the destination is trusted or that endpoint files are protected at rest. |
| Integrity | Cryptographic protection detects unauthorized alteration of protected messages. | That the requested operation is harmless or approved. |
| Server authentication | The client establishes the server's identity using a trusted host-key or certificate relationship and cryptographic proof. | That the server will authorize the user or that its operating system is uncompromised. |
| User authentication | The server verifies accepted evidence of the identity seeking an account. | Unrestricted access to every resource on the server. |
| Authorization | Policy decides which account, session and operations are permitted. | That an authorized command will succeed or produce the intended result. |

The protocol cannot make a compromised endpoint trustworthy. IP addresses, timing and traffic volume may remain observable even when the session contents are protected. SSH does not automatically make all other network traffic private.

### 4.2 Network prerequisites

A common SSH deployment uses TCP port 22, but the server or an approved gateway may listen on a different port. TCP offers reliable, ordered delivery of bytes; SSH adds its own cryptographic and session mechanisms. DNS can translate a hostname into an address; DNS resolution alone does not prove server identity.

```text
Client application
    |
    +-- destination name / approved address
    +-- destination TCP port
    |
Local TCP/IP stack -> approved network path -> remote TCP/IP stack
                                                   |
                                              SSH service
```

An accessible network path, a responding TCP endpoint and a compatible SSH service are prerequisites for ordinary direct SSH access. Firewalls, cloud network policies, routes and gateways can affect reachability. A service that answers on port 22 is not necessarily the intended server. Conversely, a valid SSH key cannot make an unreachable service reachable. Never scan a network, guess alternate ports or change access rules to solve a hypothetical failure in this module.

### 4.3 Protocol layers and lifecycle

Think of SSH as three related layers over a transport such as TCP:

```text
+---------------------------------------------------------+
| Connection protocol: logical channels, shells, commands |
+---------------------------------------------------------+
| User authentication: prove an accepted account identity |
+---------------------------------------------------------+
| SSH transport: negotiate keys, verify host, protect data|
+---------------------------------------------------------+
| TCP/IP: transport bytes between network endpoints        |
+---------------------------------------------------------+
```

A typical direct SSH connection proceeds conceptually as follows. Details vary by implementation, negotiated algorithms and policy; this is not a packet capture or exact packet sequence.

| Phase | Client responsibility | Server responsibility |
|---|---|---|
| 1. Reach destination | Use an approved host and port; establish transport | Accept traffic if service and policy permit |
| 2. Negotiate SSH | Agree supported protocol parameters and key exchange | Participate in negotiation |
| 3. Establish server identity | Validate cryptographic proof and trust binding | Demonstrate control of server identity key through the negotiated mechanism |
| 4. Protect transport | Derive and use negotiated traffic protection | Derive and use corresponding traffic protection |
| 5. Authenticate user | Supply permitted proof for the selected account | Check proof, account and applicable authentication requirements |
| 6. Open session | Request shell or permitted remote command | Apply policy and create the permitted channel/process |
| 7. Exchange data | Send input and receive output | Execute authorized work and return output or status |
| 8. Close | End the session and connection as applicable | Release session resources according to service and OS behavior |

Key exchange and host authentication are intertwined during transport establishment, not independent sequential programs. Transport keys may be renewed during an established connection. Only use approved trust and authentication mechanisms; never respond to an unexpected identity by submitting a password or other secret.

### 4.4 How protected communication works at a high level

The client and server agree on compatible cryptographic mechanisms. Through a key-exchange protocol, they derive shared secret material without simply sending the final traffic keys across the network. In common signed host-key exchanges, the server proves its identity by signing exchange-related data with its host private key. The client checks the proof and checks that the public identity is actually trusted for the target. Both checks matter.

Negotiated symmetric traffic keys then protect session communication. Integrity may be provided by authenticated encryption or by a separate message authentication mechanism, depending on the negotiated suite. Symmetric cryptography is appropriate for efficient bulk data protection; asymmetric signatures and key exchange support identity and establishment of the channel. The user authentication key is not the symmetric encryption key for the whole session.

```text
Public negotiation information + private ephemeral inputs
              |                             |
       Client key exchange           Server key exchange
              |                             |
              +-- corresponding shared ----+
                     secret material
                           |
                 derived traffic keys
                           |
                  protected communication

Server identity proof is checked as part of establishing trust
in this exchange; the user proves an account identity later.
```

A beginner does not need to implement cryptography. Algorithm choice is version- and policy-dependent; use approved maintained software and security guidance rather than forcing legacy algorithms. A connection negotiation failure is a reason to investigate compatibility, not to weaken cryptographic settings.

## 5. Server identity: host keys and fingerprints

### 5.1 What is a server host key?

An SSH server commonly has one or more host identity key pairs. A pair comprises a public key and a corresponding private signing key. The server retains control of its private signing capability; the public identity can be distributed to clients or represented in a trusted certificate. A valid host-key signature shows that the peer has access to the signing capability corresponding to that public key. It does not by itself show that the key belongs to the specific machine you meant to reach.

The client therefore needs a trust binding between the intended host and the public key (or an approved host certificate trust relationship). A hostile endpoint could present its own perfectly valid key. Encryption to that endpoint would protect traffic from other observers while delivering it to the wrong endpoint.

```text
Intended server                         SSH client
Host private key (protected)            Independently trusted host identity
       |                                         |
       +-- creates identity proof -----------> verify proof
Host public key / certificate ---------------> verify trust binding
                                                 |
                                        both checks required
```

One host can have multiple keys for different algorithms. A key can be rotated or replaced by an authorized administrator; legitimate changes still require verification. A fingerprint is not a universal serial number for hardware or a guarantee that a server has not been compromised.

### 5.2 Fingerprints

A **fingerprint** is a compact representation derived from the public key using a hash function. It is intended to make comparison easier than comparing a long key representation character by character. A typical SSH fingerprint uses a hash such as SHA-256 and a human-readable encoding. The exact displayed representation depends on the tool and settings.

```text
Public key bytes -> cryptographic hash -> printable fingerprint
```

Compare the correct target, key type, fingerprint algorithm and complete fingerprint. Do not compare merely the beginning or a visually similar fragment. A match must come from trustworthy information that is independent of the unverified connection. A public key or fingerprint copied solely from a prompt displayed by that same connection is not independent evidence.

In this course, all fingerprints beginning `SHA256:DEMO-` are intentionally invalid placeholders. They are labels for a reasoning exercise, not actual SHA-256 fingerprints, key material, credentials or values you can configure.

### 5.3 Worked roadmap example: a mismatch

| Item | Synthetic evidence |
|---|---|
| Intended target | `lab-host` (paper-only placeholder) |
| Expected identity from a trusted owner record | `SHA256:DEMO-A` |
| Identity displayed by the attempted connection | `SHA256:DEMO-B` |
| Comparison | Different |
| Decision | Stop; do not accept the offered identity or continue authentication |

Possible explanations include a legitimate rebuild, a key rotation, an incorrect address, a changed route or an adversarial endpoint. None is proven by the mismatch. Contact the authorized owner through an existing trusted channel to verify the target and correct key. Do not remove stored trust information, weaken host-key checking, accept the warning blindly or supply secrets as a workaround.

Now change the offered value to `SHA256:DEMO-A`. The paper comparison matches. This satisfies only the illustrative identity comparison, assuming that the expected record is trustworthy and appropriate for the selected host/key type. The real protocol must still verify the proof of key possession. Network, user authentication, authorization and safety checks remain separate.

### 5.4 First contact and known hosts

In many OpenSSH configurations, the client stores trusted public host identities in a known-hosts database. A common per-user file on Unix-like systems is `~/.ssh/known_hosts`; system-wide or centrally managed trust sources may also be used. Entries may contain hashed hostnames, different algorithms or certificate trust records. Do not assume a particular file exists or is the sole source of trust on every platform.

A first connection to an unknown host is not equivalent to a verified connection. Some environments employ trust on first use (TOFU): a client remembers a key encountered at the initial connection. This can help recognize subsequent changes, but unauthenticated first contact can establish trust in an impostor. For the learner's safety rule, obtain the expected identity independently before accepting a new host. An already managed trust store may provide the necessary binding.

OpenSSH's `StrictHostKeyChecking` is a client policy controlling how unknown or changed host keys are handled. For example, strict pre-established trust can refuse unknown and changed keys; a prompting mode can ask about an unknown key, and automatic enrollment policies may accept unseen keys without asking. A prompt or automatic addition is not proof of identity. Do not change the option, bypass an existing policy or edit a trust file in this lesson.

For self-study, review the **StrictHostKeyChecking** description in the OpenSSH client configuration manual (`ssh_config(5)`) and explain in your own words how an unknown key differs from a changed key. Use an already available offline manual or the instructor-provided documentation reference. If it is unavailable, mark that reading deferred; use the policy explanation here to complete the paper comparison. No SSH command or configuration change is required.

### 5.5 A safe decision rule

```text
Is the intended target and access authorized?
  No / unknown -> STOP
  Yes -> Is the expected identity established by trusted evidence?
           No / unknown -> STOP and obtain independent verification
           Yes -> Is the offered identity consistent with that evidence?
                    No -> STOP and escalate mismatch to authorized owner
                    Yes -> Does protocol identity verification succeed?
                             No / unknown -> STOP
                             Yes -> Identity gate satisfied;
                                    authentication and permission gates remain
```

Use this rule for paper reasoning, not as permission to attempt any connection. If a server is rebuilt, the owner must validate the new identity through an approved process. An expired trust record or missing proof is not a reason to turn security off.

## 6. User identity: public-key authentication

### 6.1 Public and private keys

A user authentication key pair is a credential used to prove an accepted identity to the server. It is distinct in role from the server host key pair. Public and private keys are mathematically related; with suitable algorithms and key sizes it should not be computationally feasible to recover the private signing key from the public one alone.

The public key may be provided to an authorized administrator who associates it with a permitted account. The private key or signing capability remains protected by the credential holder. It must not be copied to a remote host merely to enable ordinary client authentication.

| Item | Usually controlled by | Used to | May be shared? |
|---|---|---|---|
| Server host private key | Server/operator | Prove server identity | No unauthorized disclosure |
| Server host public key | Server/operator; trusted client records | Verify the server's proof | Through approved trust distribution |
| User private key | User or approved signing device/agent | Produce user authentication signature | No unauthorized disclosure |
| User public key | User and authorized server/operator | Verify user proof and associate it with access policy | With authorized recipients as needed |
| Traffic keys | Endpoints for a particular connection | Protect session messages | No; managed within protocol implementation |

The table describes roles, not a requirement that every key be stored as a regular file. Hardware-backed credentials and approved agents can perform signatures without the private key being exported to the SSH client process.

### 6.2 How key-based authentication works internally

After the server identity and transport are established, the client requests authentication for a specific remote account using a permitted public-key method. Conceptually:

```text
CLIENT / APPROVED SIGNER                 REMOTE SERVER
Protected user private key               Authorized public identity for account
       |                                               |
       +-- sign session-bound authentication data      |
       |                                               |
       +-- public key identity + signature -----------> verify signature
                                                       check account/policy
       <------------------- success, failure or further authentication
```

A simplified representation is:

```text
signature = Sign(user_private_key, authentication_data)
valid     = Verify(user_public_key, authentication_data, signature)
```

This is conceptual notation, not executable code and not a cryptographic implementation recipe. The authentication data includes the SSH session identifier and relevant request fields, binding the proof to the current context. The server checks the signature and whether that identity is permitted for the requested account. The client may first ask whether a key is acceptable, or provide signed proof directly. Other authentication requirements may still apply. A valid signature alone is not an access grant.

The private key does not travel to the server as part of this normal protocol. The server receives public identity material and proof, not the private secret. Signing differs from encrypting an entire session with the user's private key. A captured signature from a previous session is not a substitute for a valid new session-bound proof.

### 6.3 Authorized keys and account mapping

A common OpenSSH server arrangement associates permitted public keys with an account using a file such as `~/.ssh/authorized_keys` in that account's remote home directory. Other installations use certificates, centrally managed key lookup, hardware-backed identities, additional authentication or different paths and restrictions. Some Windows server accounts use a different key-file location under server policy. Do not assume that every SSH server has a Unix-like file layout.

| Comparison | `known_hosts` | `authorized_keys` (common OpenSSH arrangement) |
|---|---|---|
| Usually read on | Client side | Server side |
| Contains or associates | Trusted public host identities | Public user identities permitted for an account, possibly with restrictions |
| Question | Is this the intended server? | May this identity authenticate for this account? |
| Does not contain | User's private authentication key | User's private authentication key |

A public key is not itself a password. Copying someone's public key does not give you their signing capability. However, adding a public key to an account's authorized key set is a security-sensitive policy change: it may grant access to whoever controls the corresponding private key. Only an authorized owner may make such changes through the approved process. Do not inspect or edit real key files in this lesson.

### 6.4 Passwords, passphrases and additional factors

A remote account password is a credential evaluated by the server under its authentication policy. A private-key passphrase typically protects the private key at rest, locally unlocking its use. These are different secrets. A passphrase is not sent to the remote server as part of ordinary public-key authentication. A passphrase-protected key may still be vulnerable if the endpoint or an unlocked signing agent is compromised.

A server may require a public key, a password, another interactive method, multiple methods or a managed identity arrangement. Key-based authentication does not universally mean no prompts, no passwords or multifactor authentication. Whether an implementation satisfies a particular multifactor requirement depends on the authenticators and policy involved. Do not enter any real passwords, passphrases or one-time codes in course notes or example prompts.

### 6.5 Credential lifecycle awareness

A credential has an owner, intended purpose, scope and lifecycle. Access should be granted through an approved process, limited to the required account and task, reviewed as responsibilities change and revoked when it is no longer needed. A compromised private key requires immediate reporting and an approved revocation/replacement response; deleting a local copy does not revoke a key already authorized on a server or invalidate a stolen copy.

Keep credentials in approved protected storage. Do not upload private keys to cloud notebooks, chat systems, repositories, container images, issue trackers or shared drives. Do not share signing-agent access, enable agent forwarding or alter permission settings merely for convenience. An agent can facilitate signing, but its use does not eliminate the need to protect the endpoint, signing capability and access policy.

## 7. Authentication is not authorization

Authentication answers who or what has demonstrated an accepted identity. Authorization answers what that identity may do. In a typical remote system, multiple policy layers can constrain a successfully authenticated user.

```text
Accepted network path
    -> trusted server identity
        -> accepted user authentication
            -> account/session authorization
                -> OS and application permissions
                    -> task-specific approval and resource budget
```

This is a conceptual admission checklist, not a mandatory implementation ordering for every policy check. Some restrictions are evaluated earlier. All applicable checks must be satisfied.

Suppose a fictional engineering account may read a synthetic job report but may not change a firewall, read another user's data or launch a GPU instance. Successful SSH authentication is consistent with every one of those restrictions. The shell runs with the account's effective privileges, and the OS and other services enforce the relevant permissions. Cloud IAM or control-plane credentials are separate from ordinary guest OS permissions, even if a service account links them in a particular design.

| Synthetic operation | Approved purpose? | Decision |
|---|---|---|
| Read a supplied, non-sensitive status report in the assigned workspace | Yes, if actual authorization and OS policy permit | Candidate action in a future approved lab |
| Read unrelated customer records | No | Do not attempt |
| Modify the host's SSH service or firewall | No | Do not attempt |
| Start a new billable accelerator instance | No spending authority | Do not provision |

Least privilege means granting only the access required for an approved task. The fact that a command is technically possible does not make it authorized. An administrator account is not needed for the conceptual learning objectives in this file.

## 8. Session lifecycle and remote command execution

### 8.1 Read the command without running it

**Paper-only placeholder — do not execute or resolve this name:**

```text
ssh learner@lab-host
```

| Part | Meaning |
|---|---|
| `ssh` | The local SSH client program name in a typical command-line environment. |
| `learner` | The requested remote account name, not necessarily the local username. |
| `@` | Separates the remote account name from the destination in this syntax. |
| `lab-host` | Fictional destination name for this lesson; it is not an authorized address. |

If used against an actual approved target in a later lab, a compatible client would use its configured destination, port, trust policy and permitted authentication methods. Without an explicit remote command, the usual request is an interactive remote shell, subject to server restrictions. Some accounts are limited to a forced command or other permitted session type. This command contains neither a password nor a private key; the normal credential negotiation is handled by the client and server.

Do not assume a successful connection because the command has valid syntax. There is no guarantee of client installation, network availability, server identity, credentials, authorization or spending approval.

### 8.2 Interactive shell versus a remote command

In an interactive session, a local terminal typically displays remote shell output and sends input through the SSH client. A server may allocate a pseudo-terminal (PTY), a software terminal endpoint used by interactive programs. The server can alternatively execute a specific permitted command without a full interactive shell session. Output and error streams may be relayed separately in a non-PTY session; interactive terminal handling can combine them.

```text
Local keyboard -> terminal -> SSH client
                        protected session channel
                                      |
                      SSH server -> remote shell/program
                                      |
                        remote OS -> remote resources
                                      |
                      output/status -> SSH client -> display
```

One protected connection can carry multiple logical channels; a session is not necessarily synonymous with the underlying connection. A shell, a requested command or another approved subsystem may occupy a channel. File transfer and forwarding are other SSH capabilities, but their operation and security policy are deferred. Do not open extra channels or configure forwarding here.

### 8.3 Ending the session versus stopping work

When a shell or remote command finishes, its session channel can close. The underlying SSH connection can end when its activity is complete. A network failure may instead cause unexpected disconnection. The fate of a remote job depends on the process/session arrangement, supervisor, scheduler and remote OS behavior. Some jobs stop when their session disappears; others continue independently. Never assume either outcome without authorized evidence.

```text
Remote VM lifecycle:   provisioned ---- running ---------------- stopped/deleted
SSH session lifecycle:                  open ---- closed
Remote job lifecycle:                   start -------- may continue or stop
```

The lines are independent conceptual lifecycles. Closing an SSH terminal is not a request to stop or delete the cloud VM. Persistent disks, addresses and other resources may still be billable. Lesson 12 will examine cost and cleanup more carefully.

### 8.4 Worked timing example

A fictional job to be executed on a remote worker needs 90 seconds of processing. Assume that a paper fixture assigns 4 seconds to connection establishment/authentication and 6 seconds to receiving the final output, sequentially, with no overlap. The illustrative total time from starting the connection to receiving the result is:

```text
4 s + 90 s + 6 s = 100 s
```

The remote computation accounts for `90 / 100 = 0.90`, or 90% of the illustrative end-to-end duration. The other 10 seconds are communication/connection overhead in this simplified scenario. Real transfer, setup and computation may overlap; queuing, retries, network latency and process start-up can add time. SSH itself has no fixed four-second setup time. This arithmetic is a synthetic illustration, not an actual benchmark. An SSH session's elapsed time is also not a cloud invoice or the total lifetime of the worker.

## 9. Engineering applications and trade-offs

### 9.1 Why engineers use remote access

| Engineering context | Example of an approved task | Important boundary |
|---|---|---|
| Software engineering | Inspect a build result on an assigned remote development machine | Local editor and remote compiler may use different resources and paths. |
| CI/CD | Investigate a failed job on an authorized build worker | Automated identities and interactive engineer accounts have distinct scopes. |
| Data engineering | Review a permitted summary of a batch-processing job | Access to a server is not permission to read all datasets. |
| Backend engineering and SRE | Investigate service status using approved diagnostics | Production changes and emergency access require separate procedures and authorization. |
| Machine learning | Submit or inspect an approved training job on a remote worker | GPU availability, memory, dependencies and job scheduling are remote properties. |
| MLOps and AI infrastructure | Review a model-serving worker's approved status | Deployment credentials, resource limits and cost ownership are independent of SSH access. |

An engineer may use SSH to interact with an existing machine, but modern systems can also provide approved management consoles, managed job APIs, remote development services or workload identity mechanisms. SSH is not a universal requirement for all remote workloads. Choose an access method that meets the task, organizational policy and threat model. This lesson does not ask you to configure any such method.

### 9.2 Compare common access patterns conceptually

| Pattern | Potential benefit | Constraint or trade-off |
|---|---|---|
| Direct SSH to an approved server | Familiar command-line interface and encrypted session | Requires a permitted network path, validated host identity and account permissions. |
| SSH through a managed gateway | Centralized access policy and potential audit controls | Adds a trust and availability dependency; all applicable endpoint identities still need verification. |
| Managed job submission interface | May avoid giving users an interactive shell | Supports only the actions exposed by its API and access policy. |
| Local VM or container | Can avoid remote network dependency and new cloud spend | Subject to local hardware, kernel, compatibility and resource limitations. |

The patterns are not mutually exclusive. A remote development service may use SSH internally; a managed job service may execute in a VM or container. Evaluate the real architecture rather than relying on product labels.

### 9.3 Security, reliability, resource and cost trade-offs

| Dimension | Engineering question | Reason it matters |
|---|---|---|
| Identity | How is the target authenticated? | The wrong endpoint can receive confidential requests. |
| User credentials | Who controls the credential and when is access revoked? | Long-lived unused access can remain available after a role changes. |
| Authorization | Which account and operations are permitted? | A valid identity is not blanket administrative authority. |
| Compatibility | Do the client, server and permitted algorithms interoperate? | An incompatible version or policy can block access without a networking fault. |
| Reliability | What happens when the connection drops? | Interactive work and supervised batch jobs have different lifecycle behavior. |
| Performance | Which machine runs the workload and where is data stored? | Network latency, transfer and remote capacity can influence time to result. |
| Resource management | Are sufficient CPU, RAM, disk, GPU and network capacity available? | SSH success does not prove workload feasibility. |
| Cost | Who owns the remote resource and approves its usage and cleanup? | Idle compute, retained storage and other services can incur charges. |
| Maintainability | Is access centrally managed or ad hoc? | Ownership, key rotation, revocation and auditability affect long-term operation. |

A cloud instance may be technically capable of a task but unavailable for security, cost or policy reasons. For this module, new cloud expenditure is not authorized. If a later lab permits a connection to an existing resource, that still requires a known target, approved purpose, credential and host verification, compatibility and resource checks, and cleanup responsibilities. Permission to use a local device is not permission to access a remote system.

## 10. Platform differences and safe access awareness

### 10.1 Client and server are independent roles

| Platform | Conceptual client context | Important limitation |
|---|---|---|
| Windows | An installed, approved OpenSSH client can be invoked from a supported command-line environment. | Client availability and configuration vary; PowerShell, Command Prompt and WSL are not the same shell environment. |
| Linux | An installed SSH client may be available through a terminal and shell. | Package, configuration, version and permissions vary by distribution and policy. |
| macOS | An installed SSH client may be available in a terminal shell. | Local account and key storage differ from remote Linux accounts and paths. |
| WSL | A Linux-side client, if present, runs in the WSL environment. | Windows-side and WSL-side clients may use different home directories, configuration and credentials. |

An SSH client does not automatically imply that the same machine is running an SSH server. Installing or enabling a server changes the services available to the system and may create network exposure. Neither operation is part of this lesson.

An approved Windows client can communicate with a Linux server and vice versa when protocol, network and policy are compatible. The commands available after authentication depend on the remote shell, operating system and restrictions, not on the local terminal alone. Do not assume a Linux command will work on a remote Windows server or that a local Windows path denotes a remote Linux file.

### 10.2 Safety contract for every activity in this file

- Work on paper or in the existing private learning workspace. All supplied account names, host labels and fingerprints are fictional. Do not resolve, ping, scan or connect to them.
- No new installation, key generation, server configuration, privilege escalation, firewall change, tunnel, file transfer, agent configuration, trust-store modification or remote command execution is required or authorized by this lesson.
- Do not inspect real private keys, credential directories, agent sockets, unrelated logs, account records or employer systems. Never paste secrets, actual hostnames, IP addresses, usernames, account IDs, fingerprints tied to real infrastructure or unredacted diagnostic output into course notes.
- Use no new billable cloud resources. Do not sign up for cloud accounts, activate billing, reserve capacity or start stopped instances to complete this file.
- Stop if a requested action needs real credentials, approval, an external connection, altered security settings or an unknown resource owner. Record it as blocked or deferred; do not bypass it.
- If an approved offline manual is available, its read-only text can support the conceptual exercise. Otherwise use the supplied explanation and mark the documentation reading deferred.

### 10.3 Evidence classes

| Class | Meaning | Example for this lesson |
|---|---|---|
| Observed | Directly obtained in a permitted environment | An approved local manual already available to the learner was read; record only non-sensitive details. |
| Calculated | Derived from stated inputs | `4 + 90 + 6 = 100` seconds from the paper timing fixture. |
| Simulated | Fictional scenario or illustrative record | `SHA256:DEMO-A` versus `SHA256:DEMO-B`. |
| Documented | Described behavior of a specified protocol or tool | OpenSSH distinguishes stored host trust from authorized user keys. |
| Unknown/blocked | Evidence or permission is missing | Actual target reachability, account policy, remote key validity and workload state. |

A simulated matching fingerprint is not a verified real host. A correct explanation of public-key authentication is not evidence that you generated a key or logged in. Do not mark live SSH competence as demonstrated on the basis of this lesson.

## 11. Common misconceptions and evidence-based troubleshooting

### 11.1 Correct common misconceptions

| Incorrect claim | Correct reasoning |
|---|---|
| "SSH is just a remote terminal." | It is a protocol suite that supports protected remote services, including shell sessions. The terminal is an interface. |
| "Port 22 is open, so the server is authentic." | A responding network service is not proof of server identity. |
| "An encrypted connection means I have reached the right machine." | Encryption protects messages to the negotiated endpoint. A trusted identity binding is necessary. |
| "The server host key is my login key." | The host key authenticates the server to the client; the user key supports authentication of the client identity to the server. |
| "A fingerprint is a password." | A fingerprint is a representation of public key identity, not a secret used to log in. |
| "I must upload my private key to the remote machine." | Ordinary public-key authentication proves possession through a signature. The private key is not uploaded. |
| "The public key is harmless, so adding it to any server is harmless." | Adding it to an authorized key set can grant access to the holder of the corresponding private key. |
| "A new or changed host key can always be accepted if the hostname looks familiar." | Both cases require an approved trust basis; a mismatch must be investigated. |
| "I know the account password, so host verification is unnecessary." | A password does not authenticate the remote server. |
| "A passphrase is the remote account password." | A private-key passphrase protects the local credential; the account password serves remote authentication. |
| "A valid key grants root or administrator privileges." | Effective permissions and task approval remain separate. |
| "A remote Linux shell proves the server is a physical Linux machine." | It may be a VM, container or another managed execution environment. |
| "Closing SSH shuts down the VM and stops all charges." | Connection, job and infrastructure lifecycles are distinct. |
| "Deleting my local key revokes access everywhere." | Authorization must be revoked on the systems or trust infrastructure that accept the key. |

### 11.2 Classify symptoms by the first known failing boundary

The following are fictional message categories, not exact output promises. Actual strings and the point at which a failure is reported vary by tool, configuration, platform and network topology.

| Synthetic symptom | First area to investigate | What it does not prove | Safe response in this lesson |
|---|---|---|---|
| Name cannot be resolved | Destination naming or resolver behavior | That the server is down | Check the supplied fictional target record; mark real resolution unknown. |
| Connection times out | Network reachability, filtering, service or gateway | That a specific firewall is at fault | Record possible causes; ask the authorized owner for approved evidence. |
| Connection refused | TCP endpoint or intermediary rejection, service/listener availability | That the host key or password is wrong | Verify the intended service information through the owner; do not probe. |
| SSH algorithm negotiation fails | Client/server compatibility or policy | That a legacy algorithm must be enabled | Record version/policy questions; no downgrade. |
| Unknown host identity | Initial trust establishment | That a host is safe because it is new | Stop until an independent trusted identity is obtained. |
| Host key changed or mismatched | Server identity binding | That an attack or rebuild definitely occurred | Stop; verify target and identity with authorized owner. |
| User authentication denied | Account, accepted identity or authentication policy | That the private key is corrupt or must be shared | Record the account and policy hypotheses using synthetic labels only. |
| Login succeeds but command/file access is denied | Account/session or OS/application authorization | That administrative escalation is necessary | Respect the restriction; obtain an approved task decision. |
| Connection unexpectedly closes | Session lifecycle, network or server state | That the remote job stopped | Mark job state unknown; request permitted status evidence in a later lab. |
| Output reports an application failure | Workload behavior in the remote environment | That SSH transport is broken | Investigate the approved workload evidence, not unrelated systems. |

A failure report identifies a symptom. A diagnostic hypothesis is a possible explanation. A verified cause requires evidence that distinguishes it from competing explanations. For example, a timeout could be caused by a blocked route, an unavailable endpoint or another condition; a timeout alone does not identify which.

### 11.3 Safe reasoning sequence

1. Identify the intended approved target, purpose and account from the supplied scenario.
2. Identify which stage has supporting evidence and which stage first reports failure.
3. List plausible causes without claiming that any has been proven.
4. Specify the minimum additional authorized evidence that could distinguish the causes, such as a trusted owner record or sanitized status supplied by an administrator.
5. Stop when authorization or host identity is unknown, or the next step would require a real connection, secrets, elevated rights or changes.
6. Record the decision and the evidence class in `learning-notes.md`.

Do not retry a series of usernames, keys or addresses. Do not collect private diagnostic artifacts, run verbose network commands against real targets or weaken authentication policy. Troubleshooting is evidence-driven, not permission to experiment on someone else's machine.

## 12. Guided practical activity — model SSH identity and remote execution on paper

**Purpose:** Practise separating the remote execution environment, network path, server trust, user proof, account authorization and session lifecycle. This is a lesson-level activity, not the later module laboratory or assessed project.

**Materials:** Paper or the existing private Markdown notebook; optional calculator; optionally an already available offline OpenSSH configuration manual. No shell execution, new software, connection, credentials, administrative rights or cloud services are required. Allow approximately 35–50 minutes as a suggested study pace, not a completion requirement.

### 12.1 Draw the two execution environments

Use the synthetic configuration below, irrespective of your real hardware.

| Attribute | Local learner device | Remote worker (fictional) |
|---|---|---|
| Role | Terminal and SSH client | SSH service and approved job |
| CPU | 4 logical processors | 8 vCPUs |
| System memory | 8 GiB | 32 GiB |
| OS | An approved desktop environment | Linux guest OS |
| Identity | Fictional learner | Fictional `lab-host` |
| Real connectivity and authorization | No connection authorized | No real target supplied |
| New cloud spending | Zero | Zero |

Draw the local terminal, local SSH client, network, remote SSH server, remote account and program, guest kernel, virtual resources and underlying provider infrastructure. Label the point at which the program runs. State which processor and memory inventory would be used to assess a hypothetical 12 GiB job and why.

**Expected reasoning:** the program would use the remote worker's allocated resources, not the laptop's RAM or a sum of both memory capacities. Actual available memory and permissions are unknown. The exercise does not authorize connection or execution.

### 12.2 Interpret the placeholder command

Read, do not run: `ssh learner@lab-host`.

Write the client program, account, destination, likely default service port if no configuration overrides it, and the type of session usually requested without a remote command. List the prerequisites still unknown. If an offline `ssh_config(5)` manual is already available, read the host-key checking description; otherwise record the reading as deferred. In either case explain why an unknown key must be independently verified and a changed key must not be blindly accepted.

**Expected reasoning:** the client is `ssh`; `learner` denotes a remote account; `lab-host` is a paper label; common SSH port is TCP 22 but configuration can differ; an interactive shell is normally requested, subject to policy. Network, software, target identity, account authorization and purpose remain independent checks.

### 12.3 Perform a paper fingerprint comparison

| Case | Trusted expected value | Offered value | Required paper decision |
|---|---|---|---|
| A | `SHA256:DEMO-A` | `SHA256:DEMO-B` | Stop and verify with owner. |
| B | No independently trusted value available | `SHA256:DEMO-C` | Stop; do not establish trust solely from the offered value. |
| C | `SHA256:DEMO-D` | `SHA256:DEMO-D` | Comparison matches only; protocol proof and all other checks remain required. |
| D | Stored `SHA256:DEMO-E`; owner says rebuild occurred but supplies no verified replacement | `SHA256:DEMO-F` | Stop; a rebuild explanation is not verification of the new key. |

All values are deliberately invalid placeholders. Before reading the decision column, cover it and predict the outcome. Explain the evidence that would be needed to proceed in a separately authorized real scenario. Do not generate or calculate a real key fingerprint.

### 12.4 Model the two key pairs without creating keys

Draw two boxes labelled **server identity** and **user identity**. For each box draw a public key, a protected private signing capability and a signature-verification arrow. Draw the public identity trust location on the other side. Use only abstract labels, no key strings.

Then answer:

- Which signing capability proves the server's identity during a typical signed host-key exchange?
- Which signing capability proves the user identity in public-key authentication?
- Why is the public user key not enough to create the user's proof?
- Where do trusted host identities and account-authorized user identities normally belong?
- Why should the private key not be uploaded to the server?

**Expected reasoning:** server host private key signs server identity proof; user private key signs session-bound authentication data; the respective public keys verify signatures; host trust is checked by the client, and user authorization is checked by the server. The private signing capability remains protected at its owning endpoint or approved signer.

### 12.5 Apply account permissions and lifecycle reasoning

Assume a fictional account has completed the server and user authentication checks and may read a supplied synthetic status report. It has no approval for configuration changes, unrelated data access or new cloud spend.

| Requested action | Paper decision |
|---|---|
| Read the assigned synthetic report | Eligible in principle, if actual permission and a later authorized lab exist. |
| Change the remote SSH configuration | Deny. |
| Access another user's private data | Deny. |
| Start a new GPU instance | Deny. |
| Assume a disconnected training job has stopped | Reject the inference; job state is unknown. |

Use the synthetic 4-second connection, 90-second processing and 6-second output fixture from Section 8.4. Recalculate the total and the fraction attributable to processing. Explain why the total does not determine an actual cloud bill.

### 12.6 Record your practical evidence

Copy this template into the private learning notebook and fill it without using real identifiers:

```text
Lesson: 11 — Remote computers, SSH and key-based access concepts
Mode: simulated / paper-only
Local and remote execution paths:
Server identity proof and trust binding:
User authentication proof and account authorization:
Fingerprint cases A–D and stop decisions:
Placeholder command interpretation:
Resource and timing calculation:
Failure classification and additional evidence required:
Credential and spending restrictions:
Offline manual reading: completed / deferred
Live connection, execution, billing and workload state: not tested
Mistake found and corrected explanation:
```

Exit condition: explain the architecture and both identity checks independently, refuse every unverified identity and unapproved action, and distinguish simulated evidence from a real connection. No resources or credentials should have been created. No cleanup action against a real system is required; record that this is a paper exercise, not an account or billing audit.

## 13. Independent practice

Attempt these five exercises without copying the guided answers. Afterward, check the answer guide, correct mistakes and repeat any failed scenario with altered inputs.

### Exercise 1 — Trace remote execution

A fictional desktop has 4 GiB RAM and an assigned remote VM has 24 GiB configured RAM. A hypothetical CPU-only data utility would require 10 GiB of available memory. Draw the command and output paths, identify the kernel that executes the program, and explain whether the local RAM alone rules out the task. Identify at least two unknowns that prevent admission to real execution.

### Exercise 2 — Resolve identity and trust cases

For each case, write a stop or conditional paper-pass decision and reason:

- Expected identity `SHA256:DEMO-G`, offered `SHA256:DEMO-H`.
- Expected value missing, offered `SHA256:DEMO-I`.
- Expected `SHA256:DEMO-J`, offered `SHA256:DEMO-J`, but the account owner has not approved your access.
- A trusted owner record states that the host key rotated and gives the appropriate new identity `SHA256:DEMO-K`. The offered identity matches. Explain what else must be verified before action.

### Exercise 3 — Explain proof without exposing secrets

A fictional teammate says, "Copy your private key to my server so the server can compare it with your public key." Write a technically correct refusal and replacement explanation using the abstract Sign/Verify notation. Explain what belongs in an authorized key record, what belongs in the client trust record, and what must remain protected. No real credentials or commands are needed.

### Exercise 4 — Classify failure evidence

Five unrelated paper records state: destination name resolution failed; TCP connection refused; host key mismatch; authentication rejected; authenticated account lacks permission to read a requested file. For each identify the first known failure area, one possible cause, one fact you cannot infer, and a safe next question for the authorized owner. Explain why repeated attempts or weakened checks are not appropriate.

### Exercise 5 — Resource and lifecycle calculation

A fictional connection requires 3 seconds to establish, a hypothetical approved task requires 54 seconds to compute, and output receipt requires 3 seconds. Assume sequential phases with no overlap. Calculate total time and processing fraction. The client disconnects unexpectedly during another run. Identify the remote job state, cloud instance state and actual cost that you can infer from that disconnect alone. State your response under the module's zero-new-spend rule.

### Independent practice answer guide

| Exercise | Expected reasoning |
|---|---|
| 1 | The data utility runs in the remote VM through its guest kernel; the laptop's 4 GiB does not rule out remote execution. The 24 GiB configured capacity is not necessarily available. Unknowns include actual utilization, authorization, software/ISA compatibility and resource limits. No real execution is approved. |
| 2 | Mismatch: stop. Missing trust: stop. Match without approval: stop. Independently verified rotation match: only the paper comparison passes; actual protocol proof, account authentication, authorization, compatibility and safe resource scope are still necessary. |
| 3 | Sign with the protected user private key or approved signer; verify with the corresponding authorized public key. Never upload the private key for ordinary user authentication. Client trust records contain or bind server public identities; server account policy associates permitted user public identities. |
| 4 | Respectively: naming, TCP/service reachability, host identity, user authentication, operation authorization. Each is a symptom rather than proof of one cause. Ask the owner for the approved destination/service, trusted key record, account policy or relevant permission evidence as applicable. Never bypass a mismatch or policy. |
| 5 | `3 + 54 + 3 = 60 s`; `54 / 60 = 0.90 = 90%`. Job state, cloud instance state and cost remain unknown from disconnect alone. Do not launch, stop or delete actual resources; record unknowns and seek authorized evidence in a later lab. |

For Exercise 4, a good response also identifies a concrete competing explanation: e.g., refusal could involve a service not listening or an intermediary rejecting the connection; authentication rejection could involve an unapproved identity or additional authentication requirements; a denied file operation could involve OS permissions or application policy. Do not claim that any one cause was observed.

## 14. Knowledge assessment

Answer closed-book first. Use your own diagrams where requested. The answer guide is for correction, not memorization.

### 14.1 Questions

1. What makes a compute environment remote from the perspective of an SSH client?
2. Distinguish the terminal, shell, SSH client and SSH server.
3. Draw a local laptop and a remote Linux VM, showing where a remote command executes and where its output is displayed.
4. What role does TCP play in an ordinary SSH connection? Does a successful TCP connection establish trusted server identity?
5. Explain confidentiality, integrity, server authentication, user authentication and authorization in your own words.
6. Why is encryption alone insufficient to establish that the destination is the intended computer?
7. Describe the transport, user authentication and connection layers of SSH.
8. What is a server host key pair, and which key or signing capability must be protected?
9. What is a host fingerprint, and why must the expected identity come from a trusted basis independent of the unverified connection?
10. Expected `SHA256:DEMO-A`, offered `SHA256:DEMO-B`: what is the decision, and what further evidence would be required?
11. An unknown host presents a new key. Can you treat the initial prompt as independent proof of identity?
12. Explain user public-key authentication using a signature. Is the private key transmitted to the server as part of ordinary authentication?
13. Distinguish `known_hosts` from `authorized_keys` in a typical OpenSSH arrangement.
14. Distinguish a private-key passphrase, a remote account password and a public-key fingerprint.
15. Does successful authentication grant the user administrator privileges? Explain.
16. Interpret `ssh learner@lab-host` as a paper-only example; identify the account, target and client.
17. What is the difference between a remote shell session and execution of a specific remote command? Why is a local terminal not proof of local execution?
18. Classify a connection timeout, host-key mismatch, authentication denial and file access denial by their first known failure boundaries.
19. Does disconnecting SSH necessarily stop a remote job, terminate a cloud instance or end billing? Explain.
20. A synthetic task has 2 seconds of connection setup, 36 seconds of remote processing and 2 seconds of output receipt. Calculate total and processing fraction under sequential assumptions. Can the result authorize spending or prove actual performance?

### 14.2 Answer guide

| No. | Expected answer |
|---:|---|
| 1 | It is a separate execution environment reached through a communication path. It may be physical or virtual, near or far. |
| 2 | Terminal presents input/output; shell interprets commands; client initiates the protected connection; server evaluates authentication and provides permitted remote sessions. |
| 3 | The diagram should show local input and display, local SSH client, network, remote SSH service, remote shell/program, guest kernel and resources. Program execution is remote; output is relayed to the local display. |
| 4 | TCP commonly transports the bytes reliably and in order. Reachability does not prove endpoint identity; SSH's trust and cryptographic proof are separate. |
| 5 | Confidentiality protects contents; integrity detects tampering; server authentication verifies the destination; user authentication verifies accepted identity evidence; authorization determines what is allowed. |
| 6 | A client can establish encrypted communication with the wrong endpoint unless it validates the server's cryptographic identity against trusted information. |
| 7 | Transport establishes protected communication and server authentication; user authentication evaluates the requested identity; connection protocol provides logical channels for permitted activities. |
| 8 | The pair represents the server's signing identity. Its private signing capability remains protected; trusted public identity helps the client verify proof. |
| 9 | It is a compact representation derived from public key data. Independent trust prevents relying entirely on the claims of a potentially incorrect endpoint. Compare complete values and the relevant identity context. |
| 10 | Stop. Do not accept or authenticate. Obtain verified target and key information from the authorized owner through a trusted channel. The mismatch alone does not prove an attack or rebuild. |
| 11 | No. A first-contact prompt is information from the unverified endpoint. Obtain a trusted expected identity or use an approved managed trust relationship. |
| 12 | The user or approved signer signs session-bound authentication data, and the server verifies the signature and accepted public identity. The private key is not sent as part of normal public-key authentication. |
| 13 | Client known-hosts data establishes trust in public server identities; server authorized-key data associates permitted public user identities with an account. Both may be managed differently in specific deployments. |
| 14 | Passphrase protects a private key locally; account password is a remote authentication credential; a fingerprint represents public key identity and is not a login secret. |
| 15 | No. Account authorization, effective OS privileges, application policy and task approval determine allowed operations. |
| 16 | `ssh` is the client, `learner` the fictional remote account, `lab-host` the fictional destination. Do not execute the placeholder. |
| 17 | An interactive shell supports ongoing command entry; a specific remote command can be requested without a full interactive shell. Both can execute remotely while local software displays their output. |
| 18 | Network/reachability, server identity, user authentication, and operation authorization respectively. Exact causes require evidence. |
| 19 | No. Session, process and infrastructure lifecycles differ. Jobs may continue or stop depending on their supervision and session behavior; cloud resources and residual charges may persist. |
| 20 | `2 + 36 + 2 = 40 s`; `36 / 40 = 0.90 = 90%`. These are synthetic calculations, not measured performance, billing evidence or permission to provision. |

## 15. Mastery verification and transition

### 15.1 Closed-book mastery checklist

- [ ] I can draw the local terminal, client, network, remote server, program and kernel boundaries without notes.
- [ ] I can explain protected transport without confusing SSH with TLS, TCP or an operating system.
- [ ] I can separately trace server host-key proof and user public-key proof, identifying what is trusted, what is public and what remains private.
- [ ] I can explain how client known-hosts information differs from server account-authorized keys.
- [ ] I can make a correct stop decision on an unknown, changed or mismatched host identity and describe the trusted verification required.
- [ ] I can explain authentication versus authorization, including why successful login is not unrestricted administrative access.
- [ ] I can classify naming, network/service, host identity, user authentication and operation-permission symptoms without overstating their causes.
- [ ] I can distinguish an SSH connection, a remote job and a cloud resource lifecycle.
- [ ] I can calculate the synthetic timing examples and distinguish configuration from available and measured resources.
- [ ] I can refuse an unapproved action, protect credentials and label evidence honestly.

### 15.2 Suggested practice gate

Use 40 available points: one point for the correct conclusion and one for a correct explanation or calculation for each of the 20 questions. A suggested practice pass is at least 34/40. Questions 6, 9, 10, 11, 12, 13, 15 and 19 must receive both points because they test identity, credential protection, authorization and resource lifecycle. Every practical stop decision must be correct. The guided activity and all independent exercises should be completed before claiming conceptual mastery. A safety-critical error overrides the numerical score.

These are suggested lesson-level self-study criteria. They do not replace any authoritative module assessment requirements. If an applicable criterion is not met, record the original error in the private learning notebook, explain the correction and repeat a changed scenario independently. Do not advance merely because you have read the answer key.

If the optional manual reading could not be completed, record it as deferred. Live access setup, key generation, connection execution, command handling, remote diagnostics, job management and actual cloud cost verification are not demonstrated by this lesson. A paper-first route can demonstrate conceptual reasoning only. Do not report live operational proficiency without separate, authorized evidence.

### 15.3 Revisit your initial explanation

A strong final explanation should say that the SSH client uses a protected network connection to a verified server, demonstrates an accepted user identity without sending its private key during ordinary public-key authentication, and requests only authorized operations. The remote operating system executes those operations using remote resources; ending the session does not necessarily end the job or release the infrastructure.

Compare this with your first two sentences from Section 2. Explain what you changed and why. Add one example of a remote AI engineering workload and its access, compatibility, resource and cost gates. Keep it fictional and within the module's no-spend rules.

**Next lesson:** `12-resource-quotas-billing-and-safe-cloud-usage.md`. You will study quota and capacity distinctions, billing meters, estimates, alerts, spending controls, resource lifecycle and cleanup. Do not provision any cloud resources or assume an SSH connection has ended their billing.
