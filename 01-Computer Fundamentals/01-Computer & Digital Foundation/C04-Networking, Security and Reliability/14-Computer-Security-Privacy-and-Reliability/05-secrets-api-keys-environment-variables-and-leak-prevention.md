# 05 — Secrets, API Keys, Environment Variables and Leak Prevention

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C04-Networking, Security and Reliability/`  
**Module:** `14-Computer-Security-Privacy-and-Reliability/`  
**Lesson:** 05 of 12 — Theoretical foundation with safe lesson-level practice

## 1. Introduction and learning objectives

In lesson 04 you learned how people protect passwords, vaults and recovery credentials. Software also needs access to other software. A program may need permission to read a database, retrieve a model, call a language model API or write an output file to a remote storage service. The credentials that enable such access require protection just as human credentials do.

Imagine a developer writing a document summarization application. The application sends a request to a model provider, which charges for the computation. The developer accidentally publishes the provider credential with the application code. An unauthorized person may be able to use that credential to perform requests, consume the project's budget or access resources within its permissions. Deleting the line from the latest version of the code does not necessarily invalidate the credential or erase earlier copies.

This lesson explains what must be protected, how credentials reach a running process, how authority is limited, and how to respond to accidental exposure. It develops the mental model needed for later Python, data engineering, DevSecOps, cloud, MLOps and AI application development. It does not require an actual API account, paid inference, Git repository, cloud secret manager, or knowledge of Python programming.

### 1.1 Prerequisites and readiness

| Earlier learning | Knowledge to recall |
|---|---|
| Module 08 — Operating systems and process management | A program runs as a process with an identity, memory and resources. |
| Module 10 — Filesystems | Files have contents, locations, permissions and persistent copies. |
| Module 11 — Terminal and shell | A shell starts processes; commands and their output may be retained. Useful but not required for the paper activities. |
| Module 12 — Software runtimes | Programs receive configuration and execute within a runtime environment. |
| Module 13 — Computer networking | A client requests a service; requests can travel across a network; HTTPS protects the transport when used correctly. |
| Lessons 01–04 of this module | CIA, threat models, authentication, authorization, least privilege, credential storage and recovery. |

Before beginning, explain why a process may read a file that another process cannot, why a successful login does not allow every action, and what happens when a program sends a request to a remote service. If you cannot explain these concepts, revisit the relevant material. You do not need to know how to implement HTTP requests or cryptography.

**Materials:** paper or an existing private plain-text editor. An already installed Python 3 interpreter is optional for one synthetic demonstration. No installation, account creation, administrator access, internet connection, network request or purchase is required. Suggested study time: 90–150 minutes, adjusted to mastery.

### 1.2 Learning objectives

By completion, you should be able to:

1. Distinguish a secret from ordinary configuration, an identity, a credential identifier and a permission.
2. Explain API keys, access tokens, refresh tokens and private keys at a conceptual level, including bearer-style credentials and their limits.
3. Trace a credential from authorized storage into a process and a hypothetical service request.
4. Explain environment variables, process-local configuration and inheritance, including their security limitations.
5. Identify disclosure paths through source history, logs, command arguments, notebooks, browser applications, diagnostic data and AI tools.
6. Compare hardcoded values, local configuration, password vaults, dedicated secrets managers and short-lived workload credentials.
7. Design least-scope, time-bounded credential use, including ownership, expiry, revocation, rotation and recovery.
8. Explain why removing a committed secret is not the same as revocation; describe an authorized response to suspected exposure.
9. Evaluate hypothetical cost and access risks, and retain only safe learning evidence.

### 1.3 Mandatory safety and privacy contract

All examples use the deliberately invalid placeholder `DEMO_NOT_A_SECRET` or symbolic labels referring to fictional credentials. They are not real authentication values and must never be used to authenticate to a service.

- Do not create, retrieve, view, copy, print, export or test real API keys, passwords, access tokens, SSH private keys, recovery codes or other credentials for this lesson.
- Do not inspect your real environment variables, shell history, browser storage, credential files, cloud accounts, repositories, raw logs, process dumps or other private diagnostic information. Do not run commands that list the complete environment.
- Do not make real API requests, use paid services, install a secret scanner, change account settings or modify existing project files. Do not push anything to a repository or test whether an exposed credential still works.
- Perform paper exercises or work in a newly created private synthetic workspace. Do not overwrite existing `.env` files or alter user-level or machine-level environment settings.
- If you discover a suspected real exposure outside the exercise, stop, avoid copying or redistributing the value, and follow the authorized owner or security team's incident procedure. Do not attempt unauthorized revocation or cleanup.
- Retain only synthetic outputs and sanitized reasoning in learning notes. Record unavailable or unperformed work as such. A hypothetical result is not a real security test.

## 2. Secrets, configuration and credentials

### 2.1 What is a secret?

A secret is information whose disclosure to an unauthorized party creates a security risk. In application engineering, the term often refers to sensitive values that establish access, authorize requests or protect other data. Examples include database passwords, private signing keys and many API credentials.

Not all confidential information is an authentication credential. A customer record is sensitive data but does not normally authorize an API request. Conversely, a short-lived access token may contain no customer information yet allow access to thousands of records. Both require protection, but the reason differs.

An identity is the person, service or workload being recognized. A credential provides evidence or authority used in an access mechanism. A permission describes an allowed action. These are different elements of an access decision, as established in lessons 02 and 03.

| Item | Meaning | Example (fictional) | Treat as secret? |
|---|---|---|---|
| Ordinary configuration | Settings that determine program behavior | `LOG_LEVEL=INFO` | Not normally, but context matters. |
| Identity or identifier | Name or reference to a principal or resource | `document-reader` | Not inherently; it may still be private. |
| Secret credential | Sensitive value used to authenticate or obtain authorized access | `DEMO_NOT_A_SECRET` representing an API key | A genuine value must be protected. |
| Permission | Action allowed by policy | Read a specific document collection | Not itself a credential. |
| Sensitive data | Information requiring restricted disclosure | A fictional confidential report | Protect according to its sensitivity. |
| Public verification key | Public component used in asymmetric verification | A public signing-key label | Not generally secret, but authenticity matters. |
| Private key | Nonpublic key material used in a cryptographic operation | A private-key label | Yes. |

The classification depends on the meaning of the value, not its filename, format or variable name. A harmless-looking configuration setting may reveal internal architecture or personal information. A long random string may be only a public identifier. A field named `TOKEN` might contain a secret, a harmless placeholder or a public reference; determine its documented purpose without exposing its contents.

### 2.2 Configuration versus secret storage

Configuration answers questions such as: Which service should the program contact? What timeout should it use? What level of diagnostic logging is appropriate? Credentials answer a different question: What evidence or authority enables this program to access the service?

Consider this fictional configuration. It is a text illustration, not an actual configuration file to create or load:

```text
APP_MODE=development
REQUEST_TIMEOUT_SECONDS=20
LOG_LEVEL=INFO
MODEL_API_KEY=DEMO_NOT_A_SECRET
```

The first three values influence operation. The last line represents a secret field, even though the demonstration value itself is harmless. Real values may require entirely different storage and access rules from ordinary settings. Moving all four values out of source code improves configurability, but it does not automatically protect the fourth.

A credential reference is yet another concept. `model-api-development` might name a record in an approved secret store. The reference is not necessarily the secret value. A process still needs appropriate authorization to resolve the reference. Some reference names may reveal sensitive internal information, so do not assume every identifier can be published.

### 2.3 Why secrets matter to CIA and reliability

| Security objective | Example of a credential-related failure |
|---|---|
| Confidentiality | An exposed read credential allows access to restricted data. |
| Integrity | An exposed write credential permits unauthorized changes to artifacts. |
| Availability | A revoked credential stops an application if no authorized replacement has been deployed; misuse may also consume capacity or quota. |
| Financial impact | An unauthorized request consumes metered service capacity under a project's account. |

A credential is valuable because of what it enables. The same value may be low impact in a restricted synthetic environment and high impact when associated with production data or paid resources. The security objective is not merely to conceal characters; it is to protect and constrain the authority they represent.

## 3. API keys, tokens and other machine credentials

### 3.1 What is an API?

An application programming interface (API) is a defined interface through which one software component can request an operation from another. In a network API, the client usually sends a request containing an operation, input and any required authentication material. The service processes the request and returns a response. The service may enforce access policy, usage limits and billing rules.

```text
Client program                     Remote service
    |                                   |
    |  request + required credential    |
    |---------------------------------->|  verify access
    |                                   |  evaluate permissions
    |                                   |  execute if allowed
    |<----------------------------------|  response or denial
```

The diagram is conceptual. No service is contacted in this lesson. A successful response depends on many factors besides the credential, including valid input, network connectivity, service health and authorization.

### 3.2 API keys

An API key is a value issued or recognized by a provider for use with its API. Depending on provider design, it may identify a project for quota or billing, authenticate a caller, authorize particular operations, or perform a combination of these functions. Some API keys are designed for public client identification with additional restrictions, while others are confidential bearer-style credentials. Never decide from the term alone that a key is safe to publish. Use the provider's documented semantics and the owner-approved policy.

A confidential API key often has a lifecycle controlled by its issuer. It may have an identifier, owner, assigned resource restrictions, creation date, expiry or revocation status. Not every provider supports every property. The secret string and the issuer's record are separate things: deleting a local copy does not necessarily change the issuer's record.

For a paid model API, the key may associate requests with a project that has spending limits and permissions. It does not inherently identify which human typed a request, and it does not necessarily permit access to every resource of the account.

### 3.3 Access tokens and bearer credentials

An access token represents authority to access a protected resource under a particular protocol or service design. Tokens can be opaque values whose meaning the service resolves, or structured values containing claims that must be validated. The ability to read a claim does not establish its authenticity. A signed token is not necessarily encrypted. Detailed token formats and validation algorithms belong to later studies.

A bearer token is usable by a party that possesses it, subject to the issuer's restrictions and the service's checks. It does not require the presenter to prove possession of a separate cryptographic key in the basic bearer model. A leaked, valid bearer token may therefore be usable by someone other than its intended recipient. Some systems use sender-constrained credentials, which require additional proof; do not generalize bearer semantics to all tokens or private keys.

A conceptual HTTP request using a bearer access token can be represented as:

```http
GET /demo-resource HTTP/1.1
Host: example.invalid
Authorization: Bearer DEMO_NOT_A_SECRET
```

This is an illustration, not a command or a valid request to send. `.invalid` is used as a fictional destination. Real services specify which header or mechanism to use; some API keys use a different header. A client should use the documented secure transport, authenticate the service correctly, and avoid embedding credentials in URLs. URLs may be recorded in browsing history, proxies, analytics or logs. HTTPS protects data between the authenticated transport endpoints, but cannot protect a secret from a program that deliberately prints it, a receiving server that logs it or an unauthorized process that already controls an endpoint.

### 3.4 Other credential types and how they differ

| Type | Primary purpose | Typical handling consideration |
|---|---|---|
| Human password | Authenticate a person using a memorized or retrieved secret | Strong unique values; protected retrieval or password verification as appropriate. |
| Confidential API key | Identify or authorize API usage as specified by the provider | Keep server-side when required; limit scope and billing exposure. |
| Access token | Access a particular protected resource | Respect audience, scope, expiry and token type. |
| Refresh token | Obtain new access tokens in supported flows | Often grants longer-lived renewal authority; protect and revoke according to the issuer's policy. |
| SSH private key | Prove control of a private key during authentication | Protect the private key; the public counterpart may be distributed as appropriate. |
| Database password | Authenticate a database principal | Separate identities and minimum permissions for each workload. |
| Cryptographic key | Perform encryption, decryption, signing or verification as applicable | Protect secret/private material and establish trust in public verification keys. |
| Session cookie | Carry a session reference or authentication state in a web context | A live authentication cookie can be sensitive; avoid logging or sharing it. |

A refresh token is not simply a longer API key; it serves a renewal function in a particular authorization flow. An SSH private key normally remains on the client and is used for a cryptographic proof; it is not normally transmitted to the server as a password. A credential type determines how it is used and how it can be invalidated. The exact cryptographic distinctions are developed in lesson 06.

### 3.5 How a service decides whether to allow an operation

A simplified server-side decision might look like this:

```text
Request received
      |
      v
Is the credential acceptable for this service?
      | no --> deny
      v yes
Is it valid under the applicable issuer policy?
      | no --> deny
      v yes
Does its identity/scope permit this operation on this resource?
      | no --> deny
      v yes
Are additional service conditions satisfied?
      | no --> reject or defer
      v yes
Perform operation and record permitted diagnostic metadata
```

This is a teaching model rather than a universal protocol. Validity checks may include expiry, revocation, signature verification, issuer, audience or a server-side lookup, depending on design. The resource server must enforce relevant authorization. A secret with read authority should not automatically permit deletion. An expired token should not be treated as active simply because the string still exists in a file.

## 4. The secret lifecycle and least-scope authority

### 4.1 The lifecycle

A secret is not a static text value to be stored once and forgotten. It has an operational lifetime, an owner and dependencies. A defensible lifecycle accounts for each transition:

```text
Define purpose, owner and minimum authority
                    |
                    v
Issue credential through approved mechanism
                    |
                    v
Protect storage and grant authorized retrieval
                    |
                    v
Deliver only to intended process or component
                    |
                    v
Use within scope; monitor metadata and expiry
                    |
                    v
Rotate / expire / revoke as applicable
                    |
                    v
Verify replacement and retire obsolete copies
```

| Phase | Engineering question | Failure to avoid |
|---|---|---|
| Design | Does the workload need a credential at all? What exact access? | Shared unrestricted keys used for every task. |
| Issue | Who is authorized to create it? What does it represent? | Unowned credentials or uncontrolled issuance. |
| Store | Who can retrieve it and through which boundary? | Plaintext in widely accessible files. |
| Deliver | Which process needs the value, and for how long? | Sending secrets to unrelated components. |
| Use | Which destination and operation are authorized? | Sending credentials to an untrusted destination. |
| Monitor | How do we detect unexpected use or near expiry? | Logging secret values instead of operational metadata. |
| Replace or revoke | How do we stop old authority and maintain legitimate service? | Updating one copy while leaving other dependencies using old values. |
| Retire | How do we limit residual copies and preserve required evidence? | Assuming file deletion proves all copies are gone. |

Some credentials are generated per request or session, others remain active until revoked. Do not invent an expiry policy for a provider that does not support one. Prefer supported short-lived authority where appropriate, and manage long-lived exceptions explicitly.

### 4.2 Scope, audience and resource restrictions

Least privilege in lesson 03 becomes least-scope credential use. Scope describes authorized capabilities in the context of a particular mechanism; audience identifies the intended recipient of a token where applicable; resource constraints narrow which objects may be accessed. These controls may be represented differently by different providers. A scope name is meaningful only if the service actually enforces it.

Consider three fictional workloads:

| Workload | Required actions | Unnecessary authority |
|---|---|---|
| Document reader | Read the approved document collection | Delete documents or modify access policy |
| Model evaluator | Invoke one approved inference service and read evaluation input | Manage billing, issue credentials or delete model artifacts |
| Artifact publisher | Write versioned artifacts to an approved destination | Read unrelated customer datasets or administer all storage |

A separate credential for each workload makes it easier to reason about ownership, detect unexpected use and revoke one credential without automatically disabling every workload. Isolation still depends on enforcement; different keys with identical unrestricted authority do not create least privilege.

### 4.3 Worked calculation: reducing the potential blast radius

Assume a fictional API exposes four independent capabilities: `read`, `write`, `delete` and `manage`. A reporting process needs only `read`. A broad credential grants all four; a restricted credential grants one.

```text
Broad credential:       4 allowed capability categories
Restricted credential:  1 allowed capability category
Removed categories:     4 - 1 = 3
Relative reduction:     3 / 4 × 100 = 75%
```

This calculation measures only the count of capability categories in the invented model. It does not mean security risk falls by exactly 75%. A single read capability may expose highly sensitive data, while an unrelated write capability might be low impact. Use counts to understand the permission boundary, then evaluate asset sensitivity, reach, duration and consequences.

### 4.4 Expiry, revocation and rotation

| Term | Meaning | Important limitation |
|---|---|---|
| Expiry | Authority ends at an applicable time or condition defined by the issuer. | A credential's file can remain after its expiry. |
| Revocation | An authorized mechanism withdraws previously granted authority. | Propagation and coverage depend on the issuer, caching and validation design. |
| Rotation | Replace a credential with a new one and retire the old one through an approved process. | Merely creating a replacement does not necessarily disable the old credential. |
| Deletion of a local copy | Remove a stored representation of a value. | Does not automatically invalidate the underlying authority. |
| Renewal | Obtain a new or extended credential under a supported mechanism. | Renewal authority itself may be sensitive. |

A routine rotation may use a short, controlled overlap when a provider supports two active credentials. An authorized operator prepares the replacement, updates legitimate consumers, confirms expected operation and retires the old value. A suspected compromise is different: containment and prompt invalidation are the priority. The owner may need to balance immediate revocation against service continuity under an approved incident procedure; the overlap must not become an uncontrolled extension of compromised authority. Some systems cannot immediately invalidate already-issued tokens individually; other containment actions may be required. Do not promise instantaneous revocation across all systems.

Password rules from lesson 04 do not imply every machine credential should be handled identically. Human memorized passwords and automated service credentials have different operational needs. Prefer automatic, supported expiry and replacement for appropriate machine credentials rather than arbitrary universal rotation intervals.

### 4.5 Worked calculation: credential exposure duration

A hypothetical token is issued at 09:00 with a 60-minute lifetime. Assume the issuer enforces expiry at 10:00 and there is no independent renewal authority. The value becomes exposed at 09:40. If not revoked earlier:

```text
Expiry time:             09:00 + 60 minutes = 10:00
Remaining validity:      10:00 - 09:40 = 20 minutes
```

If an authorized containment mechanism becomes effective at 09:46, the potential period of use after exposure is six minutes under the stated assumptions. The calculation does not establish that anyone used the token, that an operation could not continue after expiry, or that every credential has a reliable six-minute revocation mechanism. A refresh token or compromised workload could change the risk substantially.

## 5. Environment variables and process boundaries

### 5.1 What is an environment variable?

An environment variable is a named string value available in a process environment. Operating systems and runtimes use environments to communicate configuration to programs. Examples include search paths, language preferences and application mode. An environment variable can also carry a credential when the application's design and local policy permit it.

The name and value are distinct. `REQUEST_TIMEOUT_SECONDS` is a name; `20` is a string value that an application may parse into a number. An environment does not automatically understand that a variable contains a timeout, a password or an API key. The application interprets the value.

```text
Program source code                 Process environment (illustrative)
-------------------                 ----------------------------------
Read configured timeout  <-------- REQUEST_TIMEOUT_SECONDS=20
Read configured key      <-------- MODEL_API_KEY=DEMO_NOT_A_SECRET
```

The source code can refer to variable names without containing the actual deployment-specific values. This allows the same program to run in different authorized environments. It also separates the decision about where a secret is obtained from the logic that uses it. It is not, by itself, encryption or access-policy enforcement.

### 5.2 Shell variables, exported values and process inheritance

When a parent process starts a child, the child commonly receives an environment derived from the parent's environment, unless the launcher supplies a different environment or the platform applies other rules. This is usually a separate initial environment, not a continuously synchronized shared dictionary. A change in one running process does not automatically rewrite the environment of every existing process.

```text
Parent process
  APP_MODE=development
  MODEL_API_KEY=DEMO_NOT_A_SECRET
        |
        +-- starts child A with inherited environment
        |       APP_MODE=development
        |       MODEL_API_KEY=DEMO_NOT_A_SECRET
        |
        +-- starts child B with explicitly restricted configuration
                APP_MODE=development
                (no MODEL_API_KEY supplied)
```

The diagram illustrates an intended design. The launcher must actually implement the restriction. A child that receives a secret may copy it into memory, send it to another process or retain it. Unsetting a value in the parent after the child starts does not recall those copies.

In a POSIX-style shell, ordinary shell variables and exported environment entries are related but not identical. An exported value becomes available to commands started with the corresponding environment. Windows PowerShell has an environment provider distinct from ordinary PowerShell variables. Windows also supports persistent user- and machine-level settings; modifying these is outside this lesson. macOS and Linux commonly offer POSIX-compatible shells, but exact behavior and syntax depend on the shell and launcher.

| Context | Illustrative syntax using a dummy value only | Scope / caution |
|---|---|---|
| Bash or compatible POSIX-style shell | `export LESSON05_DEMO=DEMO_NOT_A_SECRET` | Current shell and future children receiving its environment. |
| PowerShell | `$env:LESSON05_DEMO = 'DEMO_NOT_A_SECRET'` | Current PowerShell process and children receiving its environment. |
| Windows Command Prompt | `set "LESSON05_DEMO=DEMO_NOT_A_SECRET"` | Current command process and children receiving its environment. |
| Python process | `os.environ['LESSON05_DEMO'] = 'DEMO_NOT_A_SECRET'` | The process environment and relevant subsequently launched children. |

These are syntax illustrations, not required commands to run. They do not use real credentials. Do not copy these patterns into a terminal with actual secret values: command history, recording, auditing and other mechanisms may retain the input. Do not use persistent environment editors or `setx` for this lesson. No command to enumerate or dump environment values is needed.

### 5.3 What an environment variable does not protect

Separating a secret from source code removes one direct path into source control. It does not guarantee safe storage, limited retrieval or automatic expiry. Risks include:

- A program with access to its own environment may read a supplied secret. Untrusted code, plugins or dependencies running with the same relevant authority may do so as well.
- Child processes may receive unnecessary credentials through inheritance.
- Process inspection, crash dumps, runtime diagnostics or support bundles may include sensitive information, depending on the operating system, configuration and permissions.
- A developer may inadvertently print configuration, include it in an exception or transmit it to a log service.
- Deployment configuration, scripts, persistent settings and environment injection mechanisms may themselves retain copies.

Not every process can read every other process's environment; OS permissions, isolation and platform features matter. Equally, a secret in a process environment is not magically inaccessible to all other software. Evaluate the actual trust boundary instead of making either universal claim.

### 5.4 A `.env` file is not the environment itself

A `.env` file is commonly a text file with key-value settings. A runtime, launcher or library may parse it and load settings into a process. The file is not a built-in universal security mechanism. Different loaders have different parsing and precedence behavior, and applications do not automatically load `.env` files unless designed to do so.

```text
Persistent file (.env)   -- approved loader -->   Process environment
        |                                               |
        +-- file permissions, copies, backup risks       +-- process risks
```

In many development workflows `.env` contains plaintext values. Even when excluded from Git, it may be included in backups, editor caches, shared folders or other exports. A template containing only variable names and harmless defaults can describe the required configuration without containing a real credential. Do not create any actual secret file for this module. A production deployment should use the approved credential delivery mechanism, not merely rely on a local text file.

## 6. Secure storage, delivery and workload identities

### 6.1 Compare the mechanisms

| Mechanism | Useful for | Limitations and residual risk |
|---|---|---|
| Hardcoded credential in source | No legitimate need in ordinary shared source code | Source copies, history, builds and code review expose it; replacement may require code changes. |
| Local restricted configuration file | Some authorized local development scenarios | Plaintext, permissions, backups and accidental publication remain concerns. |
| Process environment | Runtime configuration delivery when appropriate | Inheritance, diagnostics and process access; not a full lifecycle manager. |
| Human password manager | Authorized human retrieval of credentials and recovery material | Does not automatically provide per-workload retrieval, dynamic issuance or service identity enforcement. |
| Dedicated secrets manager | Centrally controlled application credential storage/retrieval and lifecycle support | Requires trusted bootstrap identity, availability, policy, audit and careful integration. |
| Short-lived workload identity / credentials | Automated access without manually distributing a long-lived shared secret where supported | Trust still required in identity issuance, workload isolation, renewal and policy enforcement. |

A secret manager is not synonymous with a vault application for people. Its exact features differ by product, but it may offer access policies, protected storage, versioning, audit events, automated rotation, dynamic credentials or integration with workload identities. Do not assume all these functions are available or configured by default.

### 6.2 How a secret manager fits into a system

```text
Authorized workload identity
          |
          | request permitted secret reference
          v
Secrets manager
  - authentication / policy evaluation
  - protected storage or issuance
  - authorized retrieval and audit metadata
          |
          | credential delivered through approved mechanism
          v
Intended runtime process ---- protected request ----> service
          |
          +---- sanitized operational event ----> restricted log store
```

The manager can provide centralized policy and lifecycle handling, reducing uncontrolled copies. The process nevertheless may need the actual credential for its request. After retrieval, the secret may exist in memory or an approved delivery mechanism. Compromise of an authorized runtime, overly broad retrieval policy, insecure logs or a mistaken destination can still expose it. A secret store cannot guarantee that its consumers behave safely.

The manager is also a dependency. If access or issuance fails, a workload may be unable to start or renew a credential. Designers must consider recovery, approved caching rules, availability and failure handling. A permanent plaintext fallback is not a safe default response to manager unavailability.

### 6.3 The bootstrap question

If a workload needs permission to retrieve a secret, how does it prove its own identity in the first place? This is the bootstrap problem. Storing a universal long-lived master key next to the application only moves the risk rather than solving it.

Where supported, an infrastructure platform can provide an identity associated with a particular workload. The workload uses that identity to obtain restricted, time-limited credentials from an authorized issuer or to access a resource directly. The specific implementation is platform-dependent.

```text
Trusted execution platform
       |
       | establishes workload identity
       v
Workload --> authorized issuer --> restricted temporary credential
       |
       +--> permitted service operation
```

This reduces the need to manually distribute a static shared secret, but still relies on the trustworthiness of the execution platform, issuer, identity binding and access policy. A compromised workload may be able to obtain the same credentials it legitimately needs. Short-lived credentials are one defense, not complete protection.

### 6.4 Choosing a mechanism at this learning stage

Start with the question of whether the program needs a credential at all. If it does, identify the intended recipient, operations, resource, owner, required lifetime and authorized delivery mechanism. Separate development from production authority. Prefer a managed or workload-bound mechanism when supported and appropriate. For an existing local learning workflow, use harmless placeholders and approved local configuration only; never create real secrets for a conceptual exercise.

The cloud-specific setup, IAM policy implementation, CI/CD secret integration, container injection configuration and production rotation automation are deferred to later curriculum disciplines. Here you should be able to explain why those mechanisms exist and which trust boundaries they address.

## 7. Secret exposure surfaces and leak prevention

### 7.1 Trace the entire data flow

Exposure can happen at any stage, not just during storage. Consider a program that uses a credential to request a model inference operation. A protected origin is only the first boundary. The program must also preserve the confidentiality of the credential during delivery, use, diagnostics and disposal.

```text
Approved credential source
         |
         | delivery boundary
         v
Runtime / application process -------> intended API endpoint
         |                                  |
         | possible unintended copies       | receiving-system logs
         +--> child process                 +--> authorized use only
         +--> exception report
         +--> application log
         +--> notebook output
         +--> diagnostic export
```

A trust boundary is a point at which the authority, control or trust assumptions change. Moving a value from private runtime memory to a support ticket changes the audience. Sending a credential to a service introduces the receiving system as another party that must handle it properly. These transitions require explicit consideration in a threat model.

| Exposure surface | Why a leak can occur | Preventive habit |
|---|---|---|
| Source files and notebooks | Values become part of durable, shareable project contents and saved cell outputs. | Keep real credentials out of source, examples and notebook output. |
| Repository history | Older revisions, branches, copies and remote history can retain values after editing. | Review proposed changes and use approved secret-detection safeguards. |
| Command arguments | Some process listings, audit records and command histories retain arguments. | Use the authorized credential delivery mechanism; never pass real values in lesson commands. |
| Environment variables | Relevant processes, descendants or diagnostics may obtain the value. | Restrict delivery and inheritance; avoid dumping configuration. |
| Logs and stack traces | Debugging code may serialize request headers, input or configuration. | Construct minimal safe events; exclude sensitive fields before export. |
| Browser-side applications | Delivered JavaScript and network requests may be inspectable by the recipient. | Keep confidential server credentials behind a server-side access boundary. |
| Shared support tickets or screenshots | Recipients and platform retention may exceed the intended audience. | Share only an approved sanitized description. |
| AI assistants and agents | Inputs, tool traces, generated files or model-facing context may carry credentials. | Provide the intended authorized tool with bounded access instead of including raw secrets in prompts. |
| Build outputs and archives | Packaging may include local configuration or saved diagnostics unintentionally. | Verify included files and separate build artifacts from secret delivery. |

These safeguards reduce different risks. For example, keeping credentials out of source does not prevent a runtime from logging them; safe logging does not prevent an unrestricted credential from being misused. Apply defense in depth.

### 7.2 Git history and the limits of `.gitignore`

Git is a version-control system. It records committed versions of project files, allowing a team to review changes and recover earlier states. You will study its operation more deeply in later curriculum work. For now, understand the difference between a working file and a committed version.

```text
Commit A                 Commit B                   Commit C
No key                   Dummy key added            Dummy key removed
    |                          |                          |
    +------------------------->+------------------------->+
                               |
                               +-- older revision still contains value
```

A commit is a durable recorded snapshot of tracked project content, linked to other commits in the history. The newest snapshot may omit a line while an earlier reachable commit still includes it. Remote copies, review systems, forks or local clones may also preserve past content. A private repository can limit the audience but is not an appropriate general-purpose store for active secrets.

A `.gitignore` file describes patterns for intentionally untracked files Git should normally ignore. For example, an illustrative policy might exclude `.env` while allowing a separate non-secret example configuration. Such a policy does not encrypt files, stop other tools from copying them, remove existing tracked entries or erase previously committed history. Files can also be force-added or included through other paths. Do not create or modify a real `.gitignore` during this lesson.

Suppose the fictional key was first committed in version B and removed in version C. Adding `.env` to `.gitignore` after version C does not invalidate the credential from B. Even authorized history rewriting may leave copies beyond the repository owner's control. The credential owner must address the active authority at the issuer, rather than depend on erasure alone.

### 7.3 Secret detection and preventive checks

An approved secret scanner can examine text and other supported artifacts for recognizable credential patterns or other indicators. Some version-control platforms can warn about or block a proposed change containing a recognized secret. Such checks can help prevent accidental exposure and identify existing exposures. They are not proof that no secret is present.

False positives occur when harmless text resembles a credential; false negatives occur when sensitive content is not recognized, the relevant location is outside the scan scope or a control is not enabled. A clean result must be interpreted alongside the scanner's coverage and configuration. Avoid bypassing a safeguard just to submit a change. Report false-positive concerns through the approved review path. No scanner installation or live repository test is required here.

A practical engineering checklist before sharing source or diagnostic artifacts is to review what is included, confirm that credentials are absent, check that sample values are genuinely synthetic, inspect generated outputs, and follow the authorized destination policy. A local exclusion rule is only one part of that review.

### 7.4 Logging without exposing the credential

A log is a record of events. Logs can help an operator investigate failed requests, identify unusual usage, verify lifecycle transitions and diagnose service problems. The secret itself is generally not needed for these goals.

Consider a fictional request diagnostic that records too much. The following values are fabricated and must not be replaced with actual data:

```text
request_id=CASE-DEMO-001
operation=READ
result=DENIED
authorization=Bearer DEMO_NOT_A_SECRET
```

A minimal diagnostic could instead be:

```text
request_id=CASE-DEMO-001
operation=READ
result=DENIED
```

An allowlist defines the specific fields permitted in an output. This example keeps a synthetic request identifier, operation and result, and excludes the credential-bearing field. The allowed values also require review: a free-text `result` field could unexpectedly contain a secret. For a real logging system, trusted event codes and controlled field values may reduce such risk. Lesson 12 develops privacy-aware diagnostic sharing and redaction more fully.

Do not assume showing the first or last characters of a real secret, hashing the value or masking most of it makes publication safe. A partial value may remain sensitive, low-entropy values may be guessable, and stable derived identifiers may permit unwanted linkage. Use the approved non-secret credential identifier if an authorized workflow requires a reference. Never create a derived identifier from a live secret for this exercise.

### 7.5 Application and AI-specific exposure boundaries

A browser frontend is distributed to the user's device. A value embedded in the delivered application is accessible to that execution environment; obfuscation or naming a build variable as a secret does not make it confidential. If a frontend requires a paid confidential model-provider key, a common architectural approach is for an authorized backend to hold the credential and mediate the necessary operation. This backend must still authenticate and authorize users, enforce usage boundaries and avoid leaking the key in responses or logs.

```text
Browser / user
     |
     | authenticated application request (no provider key)
     v
Application backend
     | validate permissions and limits
     | obtain restricted provider credential
     v
Model API
     |
     +--> response returned through backend
```

Some providers intentionally issue restricted public client identifiers or temporary client credentials. Their permitted usage is different from a confidential server-side credential. This diagram applies to the latter, not every API key.

In an agentic AI system, a tool may need authority to access a database, but the model does not necessarily need the database password in its prompt. A controlled tool can apply identity and operation restrictions at the integration boundary. Giving a model-facing workflow unrestricted credentials would undermine the separation of authority learned in lesson 03. The architecture of secure agentic tool execution belongs to later modules; the foundational principle is to provide only the authority and information required at the point of use.

## 8. Suspected exposure, revocation and recovery

### 8.1 Distinguish an incident from an investigation hypothesis

Seeing a field named `API_KEY` in a file is not sufficient proof that a real active secret is present. It may contain a placeholder. Conversely, a value appearing only briefly in an unauthorized location can still be exposed. If credible evidence suggests a real secret has left its intended boundary, treat the report seriously and follow the approved incident process rather than trying to prove compromise by using the credential.

| Evidence | Appropriate conclusion |
|---|---|
| Fictional placeholder appears in a classroom example | Synthetic teaching data; no real compromise established. |
| Authorized alert reports possible credential exposure | Potential exposure requiring owner review; validity and impact may be unknown. |
| Issuer records show unexpected requests | Evidence of activity that requires interpretation; not automatically proof of who made the requests. |
| Issuer confirms credential was revoked | Revocation action recorded; enforcement, dependencies and remaining copies may need verification. |
| Current project file no longer contains the value | One location changed; no conclusion about issuer validity or other copies. |

Do not copy the secret into an issue, chat, screenshot or email to report it. Use safe references such as an authorized incident identifier, affected component and approximate exposure time. The authorized team can inspect the necessary restricted evidence using its own procedures.

### 8.2 Response workflow (conceptual, not an instruction to change real accounts)

```text
Possible exposure identified
          |
          v
Stop further disclosure; report through approved channel
          |
          v
Authorized owner identifies credential and scope
          |
          v
Contain authority promptly / revoke through supported mechanism
          |
          v
Replace required legitimate access and verify dependencies
          |
          v
Review authorized usage evidence, impact and remaining copies
          |
          v
Correct the original leak pathway; review and close under policy
```

Containment may require disabling the exposed credential, restricting affected access, or other provider-supported actions. The authorized owner determines the appropriate action and sequencing based on the threat, supported mechanisms and operational constraints. For high-risk active exposure, immediate invalidation is often essential; continuity planning must not become a reason to leave a known compromised credential active indefinitely.

Replacement means creating an authorized alternative with only the required permissions, delivering it safely to legitimate consumers, confirming expected operation, and ensuring the obsolete credential no longer grants access as applicable. In an actual incident, the responsible team also evaluates whether the workload or its other credentials were compromised. If the original exposure mechanism remains present, a replacement can leak again.

After addressing authority, authorized owners may clean source history, caches, logs or other residual copies where feasible and permitted. They should preserve necessary restricted incident evidence according to policy; indiscriminate deletion can impair investigation or violate retention obligations. History cleanup may affect collaborators and builds, and is not a beginner exercise. No history rewriting or real revocation is performed in this module.

### 8.3 What does successful remediation mean?

Successful response is not defined by one green status icon. The authorized owner must determine which properties have been demonstrated: whether the old authority is invalidated, whether the intended replacement works, whether unnecessary permissions were removed, whether unexpected activity is understood, and whether the original leak path is corrected.

| Desired property | Appropriate evidence in a real authorized workflow |
|---|---|
| Old authority no longer valid | Issuer-side status and applicable authorized verification. |
| Required service functionality restored | Approved functional health checks using the replacement. |
| Unnecessary access removed | Reviewed permissions and permitted authorization tests. |
| Impact assessed | Authorized audit and usage records with acknowledged coverage limitations. |
| Leak pathway addressed | Review of corrected configuration, code or evidence handling. |

The table identifies desired evidence, not a mandate for the learner to test a real service. Never attempt to use an exposed key to prove it has been disabled. In the exercises, use a fictional provider ledger and reason about its state. Mark all outcomes as simulated or expected unless the stated synthetic test was actually performed.

### 8.4 Security and reliability trade-offs

Frequent credential replacement can reduce time available for certain unauthorized uses, but can also cause outages when consumers fail to refresh. Long lifetimes reduce renewal overhead but extend the potential authority of a leaked value. Centralized retrieval can improve policy consistency while introducing a dependency on the secret-management service. Strict scope reduces potential damage while requiring more precise role design and maintenance.

A mature engineering approach chooses supported mechanisms that balance least authority, confidentiality, renewal reliability, recoverability and auditability. The correct answer is not to use one permanently valid administrator credential to avoid operational problems. The aim is to meet the service's required capabilities while controlling failure and exposure.

## 9. Worked example — a fictional AI inference and evaluation workspace

### 9.1 Scenario and requirements

A fictional engineering team is experimenting with an AI document review application. It has three components: a local development interface, a backend process that calls an approved model service, and an evaluation process that reads approved synthetic documents and records results. The service meters requests. No real provider account or network connection is involved.

The team initially proposes storing one unrestricted account credential in a shared source file. That credential would allow inference, access to unrelated project resources and administration. Debug output includes all request headers. The evaluation process and the user interface would also receive a copy.

Identify the risks before designing controls:

| Risk | CIA / operational consequence | Control proposal |
|---|---|---|
| Key committed to project history | Confidentiality and unauthorized usage | Keep real credentials out of source; controlled retrieval and review. |
| UI receives confidential provider key | Disclosure to client-side execution environment | Mediate paid inference through an authorized backend. |
| Evaluation process receives admin authority | Potential data or configuration modification | Separate identity with minimum evaluation permissions. |
| Request headers recorded in logs | Secondary credential disclosure | Use allowlisted event metadata and exclude authentication material. |
| Credential expires without refresh | Availability failure | Plan supported renewal and bounded error handling. |
| Exposed key stays active after file edit | Continued access or financial abuse | Prompt authorized containment and revocation. |

### 9.2 Proposed least-scope policy

Assume the fictional provider can enforce these capability categories. A real provider might use different resources, scopes or roles.

| Workload | Invoke approved inference | Read synthetic evaluation input | Write evaluation result | Manage credentials |
|---|---|---|---|---|
| Interface | Through authorized backend only | Deny | Deny | Deny |
| Backend inference process | Allow | Deny unless specifically needed | Deny | Deny |
| Evaluation process | Through approved inference path | Allow | Allow to specified result destination | Deny |
| Authorized credential owner | Only if separately required | Deny unless separately authorized | Deny unless separately authorized | Allow within assigned management scope |

The owner is not automatically a general administrator. The policy describes a separate management task. Each component is restricted to the required operations. The interface never receives the backend's confidential credential. The evaluation process receives only the access it needs for its own approved tasks.

### 9.3 Trace one hypothetical request

```text
1. User requests document review through interface.
2. Backend validates application identity and allowed operation.
3. Backend obtains its approved credential through a controlled mechanism.
4. Backend prepares request to the intended model service.
5. Model service validates authority and operation under fictional policy.
6. Backend returns permitted result.
7. Backend records event code and outcome without recording the credential.
```

At each transition, identify who receives data, which authority applies and which artifacts could retain it. The model service should receive only the required input and credential through its intended mechanism. The diagnostic path should not receive either raw credential or unrelated private content. The simplified trace does not implement or test a real application.

### 9.4 Worked financial exposure calculation

A hypothetical provider charges ₹0.40 per request in this simplified model. Assume an exposed credential allows 250 unauthorized billable requests before effective containment. Ignore taxes, quotas, varying input sizes and other pricing dimensions for this exercise.

```text
Potential charge for the stated requests
= 250 × ₹0.40
= ₹100.00
```

If the service allowed only 50 such requests under a genuinely enforced limit during the relevant period, the cost of those requests would be `50 × ₹0.40 = ₹20.00` under the same assumptions. The difference is ₹80.00, or 80% of the original hypothetical amount. A budget alert alone does not guarantee a hard stop. A real provider may charge per token, compute time, storage, model type or other usage metrics. No current provider price or actual billing loss is claimed here. The point is that permission, duration and enforced limits affect financial exposure as well as data security.

### 9.5 Simulated exposure and response

The fictional project discovers that an older snapshot contained the dummy credential. The owner records an exposure report without the value, checks which service dependencies exist, and plans prompt invalidation through the fictional issuer. The replacement credential is restricted to the intended inference operation; the corrected runtime receives it through an approved mechanism. Diagnostic output excludes the credential. The team reviews remaining copies and usage records under its fictional incident policy.

Record the state of each action independently:

| Action | State in this worked example |
|---|---|
| Exposure discovered | Simulated event |
| Old credential invalidated | Expected after fictional issuer confirms enforcement |
| Legitimate replacement issued | Expected after authorized issuance |
| Backend functioning with replacement | Requires applicable verification; not observed here |
| Historical copies addressed | Planned; not established |
| Real billing loss prevented | Unknown; no live billing occurred |

The correct conclusion is that the proposed architecture and response reduce identifiable exposure pathways in the fictional system. They do not demonstrate that a real provider, application or workstation is secure.

## 10. Guided practical activity — trace a dummy secret and prevent leakage

**Purpose:** apply the concepts at lesson level, before the later guided lab and assessed module project. The task is not a workstation credential audit, API integration project or real incident response exercise.

**Tools:** paper or private editor; optional already installed Python 3 for the isolated simulation in section 10.6. No network, real credentials, repository, elevated permissions or new software is required.

### 10.1 Build a fictional configuration inventory

Use this supplied synthetic inventory. Write each item's classification, the component that needs it, and its intended handling boundary.

| Name | Supplied fictional value | Classification to determine |
|---|---|---|
| `APP_MODE` | `development` | Ordinary configuration |
| `LOG_LEVEL` | `INFO` | Ordinary configuration |
| `MODEL_API_KEY` | `DEMO_NOT_A_SECRET` | Placeholder representing a secret credential |
| `SECRET_REFERENCE` | `model-development-demo` | Fictional reference; not the secret value |
| `TIMEOUT_SECONDS` | `20` | Ordinary configuration |

Explain why all five settings can be configuration values while only one represents the actual confidential credential field. Configuration is a role in the application; confidentiality is a property of the information. The two classifications are not mutually exclusive.

### 10.2 Draw the delivery and exposure model

Draw an approved source, a parent runtime, a required API client, an unrelated child process, the intended endpoint and a diagnostic store. Use the literal placeholder `DEMO_NOT_A_SECRET` if a value is needed. Do not inspect your actual environment or draw actual internal hostnames.

Mark the intended recipients and the following trust-boundary decisions:

- The approved source releases the credential only to an authorized workload.
- The API client receives only what it needs for the intended request.
- The unrelated child receives no credential-bearing configuration.
- The diagnostic path receives only approved metadata.
- The credential is never added to shared source, a notebook output or a support message.

Expected result: a diagram that contains a protected secret-delivery path and at least three separately identified possible leakage paths. This is a paper design. No process environment has been measured.

### 10.3 Review unsafe fictional snippets

Classify the following supplied examples without executing them:

| Snippet or scenario | Problem | Safer conceptual alternative |
|---|---|---|
| Source line `API_KEY = "DEMO_NOT_A_SECRET"` | Represents hardcoding a secret field in shareable code. | Read through approved runtime delivery; use placeholders only in examples. |
| Hypothetical argument `--api-key DEMO_NOT_A_SECRET` | Command argument and history retention risk. | Use approved secure delivery rather than putting real values in arguments. |
| Debug log containing `Authorization: Bearer DEMO_NOT_A_SECRET` | Credential-bearing header enters logs. | Log controlled event metadata without authentication fields. |
| Dummy key passed to an unrelated child process | Unnecessary inheritance / expanded trust boundary. | Give the child only its required configuration. |
| A fictional `.env` file is already tracked in a repository | Later ignore rule cannot erase existing tracking or history. | Avoid tracking secret-bearing files; owner handles any exposure and authorized cleanup. |
| Dummy confidential provider key embedded in a browser bundle | Client receives a value intended only for server-side use. | Mediate through an authorized backend. |

The literal strings above are harmless. You are learning to recognize unsafe patterns when a real secret occupies that field. Do not introduce real values for realism.

### 10.4 Design a simulated revocation and replacement sequence

Use a paper ledger with two fictional credential records, `OLD-DEMO` and `NEW-DEMO`, as identifiers only. Assume the fictional issuer can immediately enforce revocation, and that legitimate consumers can be updated under authorized control.

| Stage | OLD-DEMO state | NEW-DEMO state | Expected legitimate behavior |
|---|---|---|---|
| Before exposure | Active | Not issued | Approved operation allowed under old scope. |
| Suspected exposure reported | Active, containment required | Not issued | Do not use the value to investigate. |
| Fictional issuer revokes | Revoked | Not issued | Old authority should be rejected in the model. |
| Authorized replacement | Revoked | Active, restricted | Legitimate consumer can be reconfigured. |
| Verification | Revoked | Active, restricted | Expected allowed operation and denied excess authority are checked in the paper model. |

The chosen order prioritizes containment and may imply a service interruption before replacement. A real authorized team might use a different controlled sequence where justified by risk and available mechanisms. Label the state assumptions explicitly. Do not contact an issuer, create a token, change a provider setting or send a real request.

### 10.5 Produce a sanitized evidence record

Use this template to retain only fictional learning evidence:

| Check | Expected result | Actual paper or synthetic result | Evidence type | Limitation |
|---|---|---|---|---|
| E01 — classify configuration | Secret field distinguished from ordinary settings | Fill after activity | Synthetic / paper | No real configuration inspected |
| E02 — trace delivery | Intended client receives only required authority | Fill | Simulated design | No real process tested |
| E03 — identify exposure | Six patterns classified | Fill | Paper reasoning | Not a live scan |
| E04 — model revocation | Old authority rejected under stated issuer model | Fill | Simulated | No real credential revoked |
| E05 — diagnostic allowlist | Credential-bearing field absent | Fill | Paper or executed synthetic result | Known demonstration schema only |

An actual completed paper exercise is evidence of your reasoning, not evidence of a production system's behavior. If you did not complete a step, write `Pending` rather than an observed pass.

### 10.6 Optional self-contained synthetic demonstration

This original educational Python fixture demonstrates a restricted configuration mapping, copied configuration, a minimal diagnostic event and a mock issuer's authorization decision. It uses only in-memory fictional dictionaries. It does **not** inspect the operating system's actual environment, start a child process, read any file, create a real credential, call a network service or change permissions. The dictionary represents selected process configuration only; its copying behavior is an analogy for initial environment inheritance, not an OS implementation test.

Python programming is not a prerequisite. Read the code line by line and predict the outputs first. If an already installed interpreter is available and approved, save the code as a new disposable script in a private synthetic workspace and run it normally (not with `-O`, which disables assertions). Otherwise, complete the paper walkthrough using the same tables. Never replace the placeholder with a genuine value. No installation is required.

```python
# Synthetic lesson 05 simulation; no external dependencies.
# This does not read os.environ or contact a real service.
DUMMY = "DEMO_NOT_A_SECRET"
parent = {"APP_MODE": "development", "MODEL_API_KEY": DUMMY}

# Model a copied initial configuration and a restricted one.
inherited = dict(parent)
restricted = {"APP_MODE": parent["APP_MODE"]}
del parent["MODEL_API_KEY"]
assert "MODEL_API_KEY" in inherited
assert "MODEL_API_KEY" not in restricted
assert "MODEL_API_KEY" not in parent
print("PASS: copied configuration and restricted delivery model")

# Build only the intended diagnostic fields from a fictional event.
raw = {"event": "REQUEST_DENIED", "case_id": "CASE-DEMO-001",
       "status": 403, "authorization": DUMMY}
allowed_fields = ("event", "case_id", "status")
safe_event = {field: raw[field] for field in allowed_fields}
assert set(safe_event) == set(allowed_fields)
assert DUMMY not in repr(safe_event)
assert raw["authorization"] == DUMMY
print("PASS: synthetic diagnostic field and marker checks")

# Fictional issuer ledger. IDs are labels, not real secrets.
ledger = {
    "OLD-DEMO": {"active": True, "permissions": {"read"}},
    "NEW-DEMO": {"active": False, "permissions": {"read"}},
}

def allowed(credential_id, operation):
    record = ledger.get(credential_id)
    return bool(record and record["active"]
                and operation in record["permissions"])

assert allowed("OLD-DEMO", "read")
assert not allowed("OLD-DEMO", "delete")
ledger["OLD-DEMO"]["active"] = False
assert not allowed("OLD-DEMO", "read")
ledger["NEW-DEMO"]["active"] = True
assert allowed("NEW-DEMO", "read")
assert not allowed("NEW-DEMO", "delete")
assert not allowed("UNKNOWN-DEMO", "read")
print("PASS: mock revocation, replacement and scope decisions")
```

Expected output if the fixture executes normally:

```text
PASS: copied configuration and restricted delivery model
PASS: synthetic diagnostic field and marker checks
PASS: mock revocation, replacement and scope decisions
```

**Walkthrough:** the first part creates independent dictionaries and removes a key from the parent model; the original copied dictionary still contains the dummy field. The restricted dictionary was never given that field. The second part constructs a new event from known fields and checks that the synthetic secret marker is absent; the raw synthetic record remains unchanged. The third part uses a mock ledger to represent whether a fictional credential is active and has a required permission. It tests positive and negative decisions, including an unknown identifier. A genuine authentication system requires secure credential validation and issuer policy enforcement; this toy ledger is not an authentication implementation and the identifiers are not secure credentials.

The printed statements describe successful assertions in the simulated model. They are not evidence of operating system inheritance, real redaction effectiveness, actual token revocation or a provider's access-control behavior. Record the execution outcome only if you ran the fixture. A paper walkthrough should be recorded as paper reasoning. If the interpreter is unavailable or a test fails, retain the limitation, do not elevate privileges or install software solely for this exercise, and use the paper alternative.

## 11. Independent practice

Complete these activities without copying the guided solutions. Use only invented labels, data and provider policies. Write your predictions before comparing with the checkpoints.

### Exercise 1 — configuration and credential classification

A fictional application uses `RUN_MODE`, `SERVICE_LABEL`, `DB_PASSWORD`, `KEY_REFERENCE`, a public verification-key label, a private-key label and a synthetic customer report. Classify each according to whether it controls behavior, identifies a resource, represents a secret credential or represents other sensitive data. Identify which component needs each item, and explain why not all sensitive values are credentials.

**Checkpoint:** you should identify both the database password and private-key material as secret credential-related data, distinguish the public verification key from private key material, and recognize that customer information may require protection even though it is not used for authentication. A reference may also be sensitive in context.

### Exercise 2 — inherited configuration and log exposure

A fictional parent process receives an inference credential and a logging-level setting. It starts a worker that needs inference access and a formatter that needs only the logging level. Draw an unrestricted initial configuration and a deliberately limited one. Explain what happens to the already delivered copy if the parent's dummy value is removed. Design a three-field diagnostic record that does not include the credential or raw request payload.

**Checkpoint:** the worker receives only required settings, the formatter does not receive the credential, and removal from the parent does not retroactively erase an already copied value. You should distinguish process isolation from the simple copy model. The diagnostic output should contain controlled synthetic values.

### Exercise 3 — permission and expiry reasoning

A fictional service has five capability categories: read, write, delete, invoke and manage. An evaluator needs only read and invoke. A broad key grants all five; a narrower one grants two. Calculate the number and percentage of capability categories removed. A hypothetical token is issued at 14:00, expires at 14:45 and becomes exposed at 14:30. Calculate its remaining lifetime. Assume no renewal authority and effective enforcement.

**Checkpoint:** three of five categories are removed, or 60%; remaining validity is 15 minutes. Explain why neither number measures a real probability of compromise or actual damage.

### Exercise 4 — suspected leak response

A fictional team notices an old committed version contains a secret-bearing field with the dummy marker. The latest file is clean and an ignore rule was added afterward. Propose a response for the hypothetical case where the original value was genuine and active. Include who owns the action, how old authority is invalidated, replacement scope, continuity, diagnostic handling and what remains unknown. Do not manipulate any actual repository or credentials.

**Checkpoint:** the response prioritizes authorized containment and revocation, not merely file deletion. It considers legitimate consumers, verification, potential historical copies and prevention of repeated exposure, without disclosing or using the secret itself. It distinguishes reported suspicion, planned actions and verified outcomes.

## 12. Engineering applications, misconceptions and mastery verification

### 12.1 Industry applications and trade-offs

| Discipline | Why the lesson matters | Later implementation boundary |
|---|---|---|
| Software engineering | Separate environment-specific values from source and protect application credentials. | Framework-specific configuration and secure coding. |
| Data engineering | Restrict pipeline credentials to required databases and datasets. | Connector identity, data access policies and orchestrated secret delivery. |
| DevOps / SRE | Avoid exposing deployment secrets; coordinate safe replacement and service recovery. | CI/CD secret injection, identity federation, automation and monitoring. |
| Cloud engineering | Prefer appropriately scoped workload credentials and controlled secret stores. | Platform-specific IAM roles, policy and manager configuration. |
| ML / MLOps | Protect access to model registries, training data and serving endpoints. | Model lifecycle access, workload identity and production release pipelines. |
| Generative AI and agent engineering | Protect LLM provider credentials, customer connectors and tool authority. | Governed tool execution, secure gateways, per-tenant access and cost controls. |

The lesson's scope is foundational. You should now reason about why these systems need controlled authority, not configure an enterprise secret-management platform. Implementation decisions depend on the operating environment, threat model, supported tooling and owner policy.

### 12.2 Common misconceptions

| Misconception | Correction |
|---|---|
| Every API key is an administrator password. | Key meaning and permissions depend on the issuer and policy. |
| A credential identifier is always the credential. | An identifier can reference a record without granting its authority. |
| A signed token is automatically confidential. | Authenticity/integrity and confidentiality are different; signing alone need not hide content. |
| Environment variables encrypt secrets. | They are a configuration-delivery mechanism, not encryption. |
| `.env` files are automatically loaded and protected. | Loader behavior and storage protections are separate and implementation-specific. |
| Removing a value from the parent process removes every child copy. | Previously delivered copies may remain. |
| `.gitignore` erases old commits. | It normally affects intentionally untracked files, not existing tracked content or history. |
| Deleting a leaked key from the newest code revokes it. | Revocation is an issuer-side or equivalent supported authority change. |
| A scanner found nothing, so no credential can be present. | Detection depends on patterns, supported formats, coverage and configuration. |
| HTTPS makes every destination safe to receive a secret. | It protects transport to the authenticated endpoint, not the endpoint's subsequent handling or authorization. |
| A secret manager eliminates all credential risk. | Runtime compromise, broad policy, logs and manager availability remain relevant. |
| Short-lived credentials never need protection. | They may still be misused while valid; renewal or workload compromise can extend exposure. |
| A budget alert guarantees spending stops. | An alert and an enforced limit are different controls. |
| Printing a masked value is always safe. | Partial or derived values may still reveal or link sensitive information. |

### 12.3 Knowledge assessment

Answer these questions without referring to the preceding sections. Use your own words and state assumptions where necessary.

1. What is the difference between a credential, an identity, a permission and ordinary configuration?
2. Why can a value that contains no customer records still cause a major confidentiality incident?
3. What distinguishes a bearer access token from a private key used to prove possession? Are all API keys identical in authority?
4. Why is a confidential server-side key inappropriate for embedding in a browser frontend?
5. How does a service decide whether a credential permits a requested operation?
6. A fictional key grants six capability categories; a restricted key grants two. Calculate the categories removed and percentage reduction. Explain the limitation of the metric.
7. A fictional token is issued at 08:15, expires at 09:00 and is exposed at 08:50. Assuming effective expiry and no renewal, what is its remaining validity?
8. Why does putting a key in an environment variable not amount to encryption or complete secrets management?
9. How do an ordinary shell variable, an exported environment entry and a `.env` file differ conceptually?
10. Why does removing a value from a parent process not necessarily remove an existing child process's copy?
11. Explain the difference between secret storage, credential delivery and runtime use. What residual risk remains after retrieval from a manager?
12. What is a short-lived workload credential and why can it be preferable to manually distributing a static shared key? What trust assumptions remain?
13. Identify the leakage risks of request URLs, authorization headers in logs, command arguments and committed source history. Why is `.gitignore` insufficient for an already committed secret?
14. A genuine credential may have been exposed. What should a beginner do, and what must the authorized owner evaluate? Distinguish revocation, rotation and deletion.
15. A fictional API charges ₹0.25 per request and 120 billable requests are assumed. Compute the hypothetical cost. What can and cannot be concluded from the simulated fixture in section 10.6?

### 12.4 Answer explanations

1. An identity is the recognized principal, a credential is evidence or authority used in an access mechanism, a permission defines an allowed operation, and configuration influences program behavior. A secret field can also be part of configuration; the classifications answer different questions.
2. It may authorize a party to retrieve protected data. The capability granted by the secret can be more sensitive than its literal contents.
3. A bearer token may be used by a party possessing it under applicable restrictions. A private key normally enables a cryptographic proof and is not sent as the credential string in that mechanism. API keys differ in purpose, scope and issuer policy.
4. The delivered browser code runs in a client-controlled environment. The key would leave its intended confidential boundary. An authorized backend can mediate the required service operation without distributing the confidential provider key.
5. The service checks applicable credential validity, resource and operation authorization, and other required conditions. The details depend on the protocol and provider. Successful credential verification alone does not grant every operation.
6. Four categories are removed: `6 - 2 = 4`; `4 / 6 × 100 = 66.67%` approximately. Categories are not equally risky, so this is not a measured reduction in overall security risk.
7. Ten minutes, assuming the token becomes invalid at 09:00 and has no usable renewal authority. No actual unauthorized use is established.
8. An environment is a process configuration mechanism. A relevant process or child may read its values, and diagnostics or configuration delivery can leak them. Encryption, retrieval policy, rotation, audit and expiry are separate concerns.
9. A shell variable exists within the shell's variable mechanism; an exported entry is made available in the environment of relevant commands it starts. A `.env` file is persistent text that a suitable loader may read into configuration. The exact behavior depends on shell and loader.
10. Children commonly start with a separate environment derived from the parent. Once delivered, a value may exist independently in the child or its outputs. Parent changes do not automatically recall it.
11. Storage protects retained values; delivery transfers them to an authorized consumer; use applies them to an intended operation. Once a workload has obtained a credential, compromised code, logs, excessive scope or an unintended destination can still expose it.
12. It is limited-duration authority obtained by an authenticated workload using supported issuance or identity mechanisms. It reduces manually distributed long-lived secrets, but relies on trusted identity, platform isolation, renewal and policy enforcement.
13. URLs and arguments may be retained by diagnostics or history; headers can be captured by logging; old commits and copies can preserve prior content. Ignore rules do not invalidate keys or erase tracked history. Exclude unnecessary sensitive fields and use approved delivery and source practices.
14. Stop further disclosure and report through the approved channel without transmitting the secret. The owner evaluates its scope, active state, affected consumers and potential impact; uses supported containment/revocation and replacement; verifies the necessary outcomes; and addresses residual copies and the original leak path. Deleting a local value is not withdrawing authority.
15. `120 × ₹0.25 = ₹30.00`, given the fictional assumptions. A successfully executed fixture demonstrates its selected synthetic assertions; it does not test a real service, OS environment isolation, actual billing or the security of a production secret manager.

### 12.5 Mastery checkpoints

- [ ] I can classify configuration, credential references, secret values, identities and permissions without confusing their purposes.
- [ ] I can explain bearer-style access, API-key variability, renewal authority and public/private key distinctions.
- [ ] I can draw the lifecycle of a credential and justify minimum scope and supported expiry.
- [ ] I can explain process environment delivery, child inheritance and `.env` limitations without inspecting real credentials.
- [ ] I can identify leaks through command arguments, logs, source history, client code and AI-facing inputs.
- [ ] I can compare a local configuration mechanism with a dedicated secrets manager and short-lived workload identity, including residual risks.
- [ ] I can distinguish revocation, replacement, rotation and file deletion, and design a safe fictional response to exposure.
- [ ] I can calculate the scope and lifetime examples, produce sanitized evidence and explain which conclusions are merely simulated.

Suggested lesson-level mastery target: answer at least 13 of 15 questions accurately and explain questions 3, 4, 8, 10, 11, 12, 13, 14 and 15 correctly. Complete the guided activity and the four independent exercises. If a safety-critical distinction remains unclear, revisit its section and repeat with a different fictional scenario. This target is a proposed self-study checkpoint, not the final module rubric. Optional code execution is not necessary to demonstrate paper-based conceptual understanding; if not performed, mark execution as pending rather than passed.

### 12.6 Learning notes

Use `learning-notes.md` to retain the fictional secret lifecycle, your exposure-path diagram, credential-scope calculation, mock revocation plan and sanitized evidence table. Add one corrected misconception, one engineering trade-off and one residual risk. Label each outcome according to whether it was predicted, completed on paper or executed in the synthetic fixture. Do not record raw real environment output, actual credential material, private identifiers, repository contents or diagnostic screenshots.

## 13. Summary and next lesson

A secret is information whose unauthorized disclosure creates a security risk. API keys, tokens and private keys enable access or cryptographic operations under specific mechanisms; they are not all interchangeable. An application's configuration can contain sensitive and nonsensitive values. Separating code from deployment-specific configuration can reduce source exposure, but a process environment does not inherently encrypt or manage secrets.

Credential security is a lifecycle problem. Define ownership and purpose, minimize scope and duration, protect storage and delivery, constrain use, collect only safe diagnostic metadata, and plan expiry, revocation, replacement and retirement. Dedicated secrets managers and short-lived workload identities can reduce uncontrolled distribution of long-lived credentials when appropriate, but authorized runtimes and associated trust boundaries must still be protected.

Deleting a committed value or adding an ignore rule does not revoke the credential or necessarily remove earlier copies. A suspected real leak requires prompt authorized containment and investigation, not the publication or testing of the secret by a learner. The fictional exercises demonstrate reasoning about those boundaries; they do not certify actual security controls.

**Next lesson:** `06-hashing-checksums-encryption-and-digital-signatures.md` — understand the distinct purposes and working principles of integrity checks, confidentiality mechanisms and signatures, including the relationship between cryptographic keys and trust. Proceed only when ready and explicitly authorized to begin the next file.
