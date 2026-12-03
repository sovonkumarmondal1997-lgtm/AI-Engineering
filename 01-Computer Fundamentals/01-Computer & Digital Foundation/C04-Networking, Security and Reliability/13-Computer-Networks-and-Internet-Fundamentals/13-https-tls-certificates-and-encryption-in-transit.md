# 13 — HTTPS, TLS, Certificates and Encryption in Transit

| Curriculum level | Original location |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `13-Computer-Networks-and-Internet-Fundamentals/` |
| File | `13-https-tls-certificates-and-encryption-in-transit.md` |

**Learning level:** Beginner to integrated foundational understanding.

**Central question:** How can an application exchange HTTP messages with the intended remote service over an untrusted network, and what evidence tells us whether the protected communication succeeded?

**Study method:** Predict → draw → explain → calculate → inspect → correct. Maintain the L13 entry in `learning-notes.md`. All diagrams, certificate descriptions, timings and diagnostic examples in this lesson are synthetic (S), unless you personally obtain and record an observation (O). Inferences (I) must be distinguished from observations; unavailable evidence (U) must remain marked as such. Only the conditional public test in section 12 permits a live network request. Never weaken certificate validation, modify network settings or install trust anchors to complete an exercise.

## 1. Learning objectives and prerequisite readiness

By the end of this lesson, independently:

- Explain the difference between HTTP, HTTPS and TLS, and where each belongs in a communication stack.
- Explain confidentiality, integrity and server authentication, and distinguish authentication from authorization.
- Describe the main stages of a normal certificate-authenticated TLS 1.3 handshake, including key agreement, authentication and key confirmation.
- Explain the roles of a server certificate, public/private key pair, issuing CA, intermediate CA and trust anchor.
- Distinguish certificate-path validation from service identity validation and explain certificate validity periods.
- Explain why a verified TLS connection does not establish business correctness, permission to access a resource or safety of a website.
- Trace TLS termination at a reverse proxy and identify protection on each network segment.
- Distinguish HTTP/1.1 or HTTP/2 over TLS/TCP from HTTP/3 over QUIC.
- Interpret certificate errors, TLS negotiation errors and HTTP responses without bypassing security controls.
- Perform or analyze an authorized, bounded HTTPS request and record evidence without exposing private data.

### 1.1 Recall prerequisites

| Previous lesson or module | Recall before proceeding |
|---|---|
| Lesson 04 — TCP/IP layers | Application data is carried by lower-layer protocols; encapsulation is not encryption. |
| Lesson 06 — Address scope | Loopback stays within a networking context; a private address does not automatically guarantee security. |
| Lesson 07 — Routing and NAT | Packets may cross multiple administrative boundaries; NAT is not encryption. |
| Lesson 09 — DNS | Resolving a hostname does not authenticate the service answering at the resulting address. |
| Lesson 10 — TCP and UDP | TCP provides a reliable ordered byte stream, not confidentiality; QUIC builds transport services over UDP. |
| Lesson 11 — Ports and sockets | A listening port indicates a local service endpoint, not its identity or protocol correctness. |
| Lesson 12 — HTTP | Requests have methods, headers and optional content; response codes describe HTTP outcomes. |
| Module 02 — Digital representation | Data is represented in bytes; bits, bytes and time units can be converted. |

Readiness questions: Can you distinguish a hostname from an IP address? Can you explain why a TCP connection may succeed while HTTP fails? Can you identify a request header containing a secret? If not, revisit the corresponding lesson before the handshake section.

This lesson previews cryptographic concepts as engineering building blocks. Module 14 develops cryptography, credentials, authentication and authorization more systematically. You do not need to derive cryptographic algorithms, write socket code or administer a certificate authority.

## 2. The communication problem: HTTP alone is not a secure channel

Imagine an AI application sending a request to a remote inference service. Its data may contain a prompt, user information, and an API token. A conventional HTTP exchange over an unprotected TCP path is represented conceptually below. The token label is a placeholder, not an actual credential.

```text
Client application           Network path               HTTP server
     |                            |                          |
     |-- HTTP request ----------->|------------------------->|
     |   method, headers, body    |                          |
     |                            |                          |
     |<---------------------------|<-- HTTP response --------|
```

TCP checks and retransmissions are designed to help deliver bytes despite ordinary transmission failures. They do not provide cryptographic proof that an active adversary has not modified those bytes, nor do they establish the server's identity. An observer with appropriate access to an unprotected path may read the messages. An attacker in a position to interfere with delivery may modify or impersonate communication. Other independent protections, such as a secure tunnel, could change these assumptions, but plain HTTP itself supplies no TLS protection.

### 2.1 Three threats, three principal protections

| Threat | Protection needed | Meaning in this lesson |
|---|---|---|
| Someone reads a private prompt in transit | Confidentiality | Make protected application data unintelligible to observers without the appropriate keys. |
| Someone changes the request or response | Integrity | Detect unauthorized modification of protected data; invalid authentication tags cause rejection. |
| Someone impersonates the expected service | Server authentication | Establish that the peer is authorized by the client's trust model to represent the requested service identity and possesses the corresponding authentication key. |

These protections work together. Encrypting messages without authenticating the peer could protect data from a passive observer yet still deliver it to an impersonator. Authenticating a server without protecting subsequent content would leave that content exposed to tampering or disclosure. TLS combines key establishment, peer authentication and authenticated data protection.

**Analogy:** A locked delivery box hides its contents. A tamper-evident seal helps reveal interference. Checking the recipient's verified identity addresses a different problem. Unlike a physical box, TLS performs these functions with cryptographic operations and protocol state. The analogy does not establish how keys or certificates actually work.

### 2.2 Authentication versus authorization

Authentication answers who the peer is under a defined trust mechanism. Authorization answers what actions an identified principal may perform. In ordinary public HTTPS, the client authenticates the server, while application credentials (for example, a token) may authenticate or identify the client to the application. The service still decides whether the client is permitted to access an endpoint or model. A valid server certificate does not grant a user access to anything.

## 3. HTTPS and the position of TLS

HTTP defines the meaning of requests and responses. TLS (Transport Layer Security) establishes a protected communication channel. HTTPS uses secure transport to carry HTTP with server identity verification. HTTP method and status semantics do not disappear when TLS is added.

For a common HTTP/1.1 or HTTP/2 connection over TCP, use this model:

```text
             Client                                      Server
   +-------------------------+                +-------------------------+
   | HTTP request / response |                | HTTP request / response |
   +-------------------------+                +-------------------------+
   | TLS protection          |<==============>| TLS protection          |
   +-------------------------+                +-------------------------+
   | TCP reliable stream     |                | TCP reliable stream     |
   +-------------------------+                +-------------------------+
   | IP packets              |-- IP network --| IP packets              |
   +-------------------------+                +-------------------------+
   | Local link              |                | Local link              |
   +-------------------------+                +-------------------------+
```

The double arrow is a **logical security association between TLS endpoints**, not a dedicated physical wire. The network can carry traffic through many routers without those routers being the TLS endpoints. TLS is placed above TCP in this diagram; it is not a compulsory extra layer in the four-layer teaching model. It can be viewed as a security protocol between application semantics and the underlying transport. HTTP/3 has a different architecture (section 10).

### 3.1 HTTP and HTTPS comparison

| Property | Ordinary HTTP over TCP | HTTPS with validated TLS (TCP-based case) |
|---|---|---|
| Example URL | `http://service.example/health` | `https://service.example/health` |
| Default port | 80 | 443 |
| Application method | GET, POST and others | Same HTTP method semantics |
| Protection supplied by TLS | None | Confidentiality and integrity within the TLS channel |
| Server identity | Not verified by TLS | Verified under the configured TLS trust and identity policy |
| Failure boundaries | DNS, connection, HTTP and others | Adds handshake, trust and identity failure possibilities |

The names ending in `.example` are paper examples only. Port numbers are conventions: a service may use another port, and port 443 alone does not prove that TLS is being used. Similarly, the scheme identifies intended communication; it does not prove that negotiation will succeed. An HTTP-to-HTTPS redirect is itself an HTTP response. If the initial request was unprotected, a subsequent secure connection does not retroactively protect it. Do not send secrets in a cleartext request expecting a redirect to make it safe.

## 4. Cryptographic building blocks: an intuitive model

### 4.1 Plaintext, ciphertext and keys

Plaintext is data in its original readable or interpretable representation. Ciphertext is encrypted data. A cryptographic key is a value used by an algorithm to perform a cryptographic operation. The key is not the same as a password, port or IP address.

```text
 Original bytes          encryption                protected bytes
 [ HTTP message ]   + traffic key + algorithm --> [ ciphertext + tag ]
 [ HTTP message ] <-- verify and decrypt --------- [ ciphertext + tag ]
```

The diagram omits nonces, record metadata and other inputs. A nonce is a per-operation value whose uniqueness requirements depend on the algorithm. A real TLS implementation manages these details. Do not implement a custom cipher or reuse cryptographic keys/nonces manually for this lesson.

### 4.2 Symmetric protection and asymmetric operations

| Building block | Intuition | Role in a normal TLS 1.3 connection |
|---|---|---|
| Symmetric authenticated encryption | Peers use corresponding secret traffic key material to protect and recover data. | Efficiently protects application data; provides confidentiality and integrity together. |
| Public/private key pair | A public key can be distributed; its private counterpart is protected by its owner. | A certificate binds identity information to a public key; signatures can demonstrate possession of the associated private key. |
| Key agreement | Peers exchange public information and independently calculate shared secret material. | Establishes secrets without sending the secret itself across the network. |
| Hash and key derivation | Transform inputs into fixed-size digests or derive purpose-specific key material. | Helps bind handshake messages and derive separate keys for different phases and directions. |
| Digital signature | Verify that a signer possessing a private key authenticated specified data. | CA signatures support certificate validation; handshake signatures authenticate the peer. |

Authenticated encryption with associated data (AEAD) is the normal data-protection mechanism in TLS 1.3. It encrypts content and authenticates that content together with relevant associated data. Some metadata is authenticated but not encrypted. Encryption is not simply hashing: hashing does not provide a reversible ciphertext representation. A signature does not hide the message. The server's certificate public key is not normally the key used to encrypt all HTTP application data in TLS 1.3.

### 4.3 Why separate traffic keys?

TLS derives key material for different phases and traffic directions. A client-to-server application traffic key and a server-to-client key are distinct. This limits accidental mixing of protection contexts. Real derivation uses cryptographic algorithms, negotiated secrets and the handshake transcript. A transcript is the relevant ordered history of handshake messages. Knowing public handshake information is not sufficient to derive the secret in a correctly executed ephemeral key agreement.

**Checkpoint:** A certificate is usually public. Does a copied certificate allow someone to produce the server's handshake signature? No: that requires access to the corresponding private signing key (or an authorized signer). Certificate theft and private-key compromise are different events.

## 5. Digital certificates and the trust chain

### 5.1 What a certificate represents

A typical HTTPS server uses an X.509 certificate: a signed data structure containing identity information and a public key, along with validity and policy information. It is not an executable program, a password or a private key. The issuer's signature binds the certificate's contents to the issuer's signing authority.

A simplified fictional certificate (S):

| Field | Illustrative value | Purpose |
|---|---|---|
| Subject alternative name (SAN) | DNS name `api.example` | Service identifier the client can compare to its expected name. |
| Subject public key | Public key A | Allows verification of relevant signatures. |
| Issuer | Training Intermediate CA | Identifies the claimed issuing authority; its signature must be validated. |
| Serial number | 42 (fictional) | Identifies a certificate within its issuing authority's scope. |
| Not before | 2026-01-01 00:00 UTC | Beginning of certificate validity. |
| Not after | 2026-04-01 00:00 UTC | End of certificate validity. |
| Intended usage | TLS server authentication (illustrative) | Limits acceptable uses under applicable policy. |
| Issuer signature | Not reproduced | Protects the signed fields against undetected changes. |

These fields are a teaching representation, not a valid encoded certificate. SAN may include several supported identifier types; a DNS name and IP address are different types. A certificate does not need to list every URL path served by the application.

### 5.2 Certificate authorities and trust anchors

A certificate authority (CA) issues and signs certificates under a defined policy. An intermediate CA may be authorized by another CA to issue certificates within constraints. A trust anchor is a locally trusted starting point for validation, commonly represented by a root CA certificate. Trust is not established merely because a root signs itself; the client already trusts the anchor through its configured policy.

```text
 Client trust store
 [ Trusted root / trust anchor ]
                |
                | validates issuer relationship / signature
                v
 [ Intermediate CA certificate ]
                |
                | validates issuer relationship / signature
                v
 [ Server (leaf) certificate: api.example + public key A ]
                |
                | public key A verifies handshake proof
                v
 [ TLS peer demonstrating possession of authentication key A ]
```

A server commonly sends its leaf certificate and necessary intermediates. The client builds an acceptable path to a trust anchor it already recognizes. An anchor is usually not required in the transmitted chain. Implementations can use cached intermediates or other permitted path-building mechanisms, and some paths differ between clients.

A typical validator checks signatures, issuer relationships, validity periods, relevant constraints, key usage, certificate purpose and applicable policy. Revocation information can be considered under the client's implementation and policy; revocation checking and error handling vary. The exact validation rules are more detailed than checking whether every name appears on a list.

### 5.3 Two separate checks: trust and service identity

The client must establish both an acceptable certification path and a match to the service it intended to contact. For ordinary DNS-based HTTPS, the expected hostname is taken from the requested origin, and the relevant DNS identifiers in the certificate are checked. Modern service identity verification uses appropriate SAN identifiers rather than relying on a legacy subject Common Name. For an HTTPS URL containing an IP literal, the corresponding IP identifier is required under the applicable verification rules; a DNS SAN alone is not equivalent.

| Scenario (S) | Trust path | Expected identity | Result |
|---|---|---|---|
| URL host `api.example`; certificate SAN `api.example`; acceptable chain | Pass | Match | These two checks pass; other checks still apply. |
| URL host `billing.example`; certificate SAN `api.example`; acceptable chain | Pass | Mismatch | Reject. A trusted certificate for one name does not establish another name. |
| URL host `api.example`; SAN matches; unknown issuer and no trusted path | Fail | Match | Reject. Matching names alone do not establish trust. |
| URL host `api.example`; valid-looking SAN and chain but expired leaf | Fail validity | Match | Reject under normal validity checking. |

DNS resolution may point several names to the same server. A CNAME or shared IP does not change the HTTPS origin the client must authenticate. For example, a certificate for `example.com` alone does not establish identity for `other.example`, even if both resolve to the same IP. Wildcard identifiers have restricted matching rules; a wildcard such as `*.example.com` is not a general permission for every depth of subdomain and does not match the bare `example.com` name. Detailed issuance policies are deferred.

### 5.4 Time, expiration and rotation

A certificate has a bounded validity period. An expired or not-yet-valid certificate may lead a compliant client to reject the connection. A wrong client clock can cause a misleading validity failure. Read the clock and timezone; do not change system time for this exercise. Convert timestamps to a common time basis before comparing them.

Certificate rotation means replacing a certificate before expiry, with the necessary key and chain management. A successful rotation requires valid service identity, trusted path and correct deployment on the actual endpoint. Merely obtaining a new certificate does not prove all load balancers have loaded it. Protect private keys separately from public certificates. A compromised key requires incident response, not merely waiting for expiration.

## 6. How a typical TLS 1.3 handshake works

Consider a fresh, direct, certificate-authenticated TLS 1.3 connection over TCP, using ephemeral key agreement, no client certificate, no resumption or early data, and no retry. The TCP connection already exists. This is an intentionally simplified logical exchange, not a packet capture or an assertion that one message equals one TCP segment.

```text
Client                                             TLS server
   |                                                   |
   |--- ClientHello ---------------------------------->|
   |    versions, algorithms, key share, extensions    |
   |                                                   |
   |<-- ServerHello -----------------------------------|
   |    selected parameters and key share              |
   |                                                   |
   |  Both derive handshake protection keys            |
   |                                                   |
   |<-- { EncryptedExtensions } -----------------------|
   |<-- { Certificate } -------------------------------|
   |<-- { CertificateVerify } -------------------------|
   |<-- { Finished } ----------------------------------|
   |                                                   |
   |  Validate path, identity, signature and Finished   |
   |                                                   |
   |--- { Finished } --------------------------------->|
   |                                                   |
   |=== [ protected HTTP application messages ] =======|
```

Braces mean handshake protection; square brackets mean application traffic protection. The server sends a certificate chain when the selected authentication mechanism uses certificates. Its private signing key stays with the server or authorized signing system. The server's CertificateVerify signature binds authentication to the handshake; Finished authenticates the handshake transcript using derived key material. In a normal verified exchange, the client rejects the connection if necessary authentication checks fail.

### 6.1 Step-by-step reasoning

1. **Offer:** ClientHello advertises supported choices and normally includes a key share. Extensions may carry service-selection information and application protocol preferences. The client does not send its private key.
2. **Select:** ServerHello chooses compatible parameters and supplies a key share for the modeled key agreement. Incompatible choices may require a retry or cause failure.
3. **Derive:** Both sides calculate the shared secret and derive handshake keys. This enables protection of subsequent handshake messages. At this point, secret agreement alone is not enough to establish the intended peer's identity.
4. **Authenticate:** The client validates the server certificate chain, expected service identity, proof of possession and handshake integrity. Implementations may order these checks differently; all applicable checks must succeed. CertificateVerify and Finished serve related but distinct purposes.
5. **Confirm:** The client sends its Finished message. The normal server-authenticated exchange does not require a client certificate. The server validates the client's Finished. Mutual TLS (mTLS) adds client certificate authentication when configured.
6. **Communicate:** Endpoints derive application traffic keys and protect application messages. A server can send application data after its own Finished under protocol rules; the simplified diagram waits until the modeled exchange finishes. The client still checks the application outcome separately.

Server Name Indication (SNI) helps select a virtual server; it is not proof of identity. Application-Layer Protocol Negotiation (ALPN) allows peers to agree on protocols such as HTTP/2 or HTTP/1.1 where supported. Certificate validation is not replaced by these extensions.

### 6.2 Variations and modern protocol versions

TLS 1.3 is the modern default for new TLS-based protocol designs. TLS 1.2 remains deployed and can be secure with appropriate constraints, but its older mechanisms require careful configuration. Legacy SSL and TLS 1.0/1.1 are obsolete for modern secure deployment. The handshake above is TLS 1.3-specific, not a TLS 1.2 packet trace.

Existing connections can be reused. Session resumption can use previously established secret material rather than repeating every step of full certificate authentication. Some TLS 1.3 resumption flows permit early data (0-RTT), which has replay risks and is not suitable for arbitrary non-idempotent operations. A HelloRetryRequest, client authentication, packet loss, connection reuse and implementation behavior can change timing or the message sequence. Do not assume that all TLS connections transmit a certificate anew or that every handshake takes a fixed number of packets.

**Checkpoint:** Why is the handshake not equivalent to an HTTP response? It establishes the protected communication context; the server application still has to receive, interpret and answer the HTTP request.

## 7. Protected records and the limits of encryption

After the handshake, TLS protects application bytes in records. A record is a TLS protocol unit, not necessarily an HTTP message, TCP segment or IP packet. The sending TLS implementation divides data into suitable units and protects them using negotiated algorithms and key material. The receiving implementation verifies and decrypts the protected data before making authenticated plaintext available to the application. TCP may deliver the record's bytes in several pieces or combine pieces of several records in one read.

```text
HTTP content and headers
          |
          v
TLS record construction and authenticated encryption
          |
          v
TCP stream -> IP packets -> local link -> routed network
          |
          v
TCP reassembly -> TLS record verification and decryption
          |
          v
Receiving HTTP implementation
```

If protected data is modified without the necessary cryptographic key, authentication should fail rather than releasing the corrupted record as trusted plaintext. Integrity protection does not stop an adversary from dropping traffic or causing denial of service. TCP retransmission may handle ordinary loss, but availability is a separate property.

### 7.1 What HTTPS does and does not hide

| Information | What an ordinary network observer may learn |
|---|---|
| HTTP method, path, query, headers and body | Normally protected inside the TLS channel; endpoints can read them. |
| Destination and source IP addresses | Normally visible on the observed IP segment, subject to NAT, VPN or intermediary changes. |
| Packet sizes, directions and timing | Often observable; may reveal patterns without revealing exact content. |
| DNS queries | May be visible if sent through unencrypted DNS; separate encrypted DNS mechanisms may protect them on their own links. |
| Server name selection | Traditional SNI can expose a hostname in ClientHello. Encrypted ClientHello (ECH), when supported and correctly negotiated, protects the inner ClientHello; it does not make all metadata disappear. |
| Plaintext in application logs or memory | Not protected by TLS after decryption. Separate application controls are needed. |

The exact visibility depends on where the observer is positioned, the protocol version, proxies and other protection mechanisms. A service receiving a prompt must generally access its plaintext to process it; HTTPS does not promise that the service never stores that prompt. URLs can appear in browser history or server logs even though their path and query are normally encrypted over the channel. Do not put credentials into URLs, publish full headers or include sensitive data in this lesson's practical request.

### 7.2 Security boundaries beyond the channel

- **Encryption in transit** protects communication between specified endpoints.
- **Encryption at rest** concerns stored data, such as disks, object storage and backups.
- **Access control** decides who may use data or services.
- **Application security** includes safe input processing, authorization, secrets management and appropriate logging.

A secure transport channel helps but cannot compensate for a malicious endpoint, a compromised device, weak application authorization or unsafe storage. A browser security indicator, whether displayed as a padlock or another interface symbol, is not a guarantee that the site is honest, its answers are correct or its business operations are legitimate.

## 8. Worked calculations: validity, timing and overhead

All inputs here are synthetic. These exercises teach measurement interpretation rather than TLS performance targets.

### 8.1 Example 1 — Certificate validity and rotation buffer

Use the fictional certificate from section 5. The observation time is 2026-03-20 12:00 UTC. The not-after timestamp is 2026-04-01 00:00 UTC.

From March 20 at noon to March 21 at midnight is 12 hours. From March 21 at midnight to April 1 at midnight is 11 days.

```text
Remaining validity = 11 days + 12 hours
                   = 11.5 days
                   = 276 hours
```

Suppose a team defines a hypothetical rotation target seven days before expiry. Subtract seven days from April 1 00:00 UTC: March 25 00:00 UTC. At the observation time the team has 4.5 days, or 108 hours, until that internal target. The seven-day buffer is a teaching policy, not a universal standard. Being inside the validity window is necessary in this modeled case, not sufficient to prove identity, trust or actual deployment.

### 8.2 Example 2 — Interpret cumulative client timings

Suppose a fresh, direct TCP-based HTTPS GET has these synthetic cumulative times in seconds:

| Field | Time since command start |
|---|---:|
| `time_namelookup` | 0.020 s |
| `time_connect` | 0.070 s |
| `time_appconnect` | 0.120 s |
| `time_starttransfer` | 0.200 s |
| `time_total` | 0.230 s |

For this simplified successful connection, assume no redirects, proxies, overlap, retry or connection reuse. Subtraction gives approximate phase intervals:

```text
Name lookup                 = 0.020 s               =  20 ms
Connect after lookup        = 0.070 - 0.020         =  50 ms
TLS after connect           = 0.120 - 0.070         =  50 ms
From TLS completion to first byte
                            = 0.200 - 0.120         =  80 ms
From first byte to end      = 0.230 - 0.200         =  30 ms
Total                       = 230 ms
```

The 80 ms interval is not pure model inference or server computation time; it includes request transmission and other waiting. The 50 ms TLS interval is a client-observed estimate, not a count of TLS packets. A zero timing field may indicate a phase did not occur or was not completed. Do not subtract failed-transfer or proxy timings as if they describe a fresh direct connection. Detailed network performance measurement belongs to lesson 14.

### 8.3 Example 3 — Why reuse can reduce setup overhead

Assume four serial requests to the same verified endpoint. For this paper model, a fresh TCP setup costs 40 ms, a fresh TLS setup costs 40 ms, and each request after setup costs 60 ms. Ignore DNS, idle gaps, resumption, parallelism and errors.

```text
New connection each request = 4 × (40 + 40 + 60) = 560 ms
One reused connection       = 40 + 40 + 4 × 60   = 320 ms
Difference                  = 240 ms
Relative reduction          = 240 / 560 × 100    ≈ 42.9%
```

Reuse reduces repeated connection establishment in this model. It does not mean certificate validation should be turned off. Actual reuse depends on protocol, server limits, connection health and client behavior. The modeled reduction is not a benchmark or guaranteed inference speedup.

### 8.4 Example 4 — Illustrative TLS record overhead

For an explicitly chosen hypothetical TLS 1.3 AEAD record with 1,000 bytes of application content, assume a five-byte outer record header, one encrypted inner content-type byte, no padding and a 16-byte authentication tag (as for a suitable AES-GCM configuration). These assumptions concern one application-data record; other algorithms, padding or record boundaries can differ.

```text
Total bytes of modeled TLS record = 5 + 1,000 + 1 + 16 = 1,022 bytes
Added bytes                       = 22 bytes
Overhead relative to content      = 22 / 1,000 × 100 = 2.2%
```

This excludes handshake traffic, HTTP header accounting if not already included in the content, TCP/IP headers, link overhead, ACK traffic and retransmissions. It cannot be multiplied into a real billing or network bandwidth estimate without defining the workload and measurement boundary.

## 9. TLS termination and engineering trust boundaries

A TLS endpoint holds the cryptographic context necessary to decrypt and authenticate data. A reverse proxy is an intermediary that receives client requests on behalf of a service. A load balancer distributes requests or connections across backends. Some of these systems terminate TLS; some forward encrypted connections without terminating them. Do not infer the mode merely from the device name.

### 9.1 Case A — One TLS connection to the application endpoint

```text
Client [TLS endpoint] ===== protected channel ===== Application [TLS endpoint]
```

The application endpoint (or its TLS library) receives decrypted HTTP data. Intermediate forwarding devices do not normally decrypt that channel. A service may run the TLS library in the same process or a separate component; the architecture determines the boundary.

### 9.2 Case B — TLS terminates at a reverse proxy; backend uses HTTP

```text
Client          TLS channel A       Reverse proxy         Plain HTTP        Backend
[TLS endpoint] =================== [TLS endpoint] ----------------------> [app]
                                        |
                                 decrypted request
```

The client validates the identity it expects from the proxy's public-facing TLS endpoint. The proxy can inspect the request, apply policy and forward it to the backend. The public-facing TLS session does not protect the proxy-to-backend segment. Other controls might protect that segment independently, but do not assume they exist. Private subnet membership alone is not encryption.

### 9.3 Case C — TLS terminates and a separate TLS session is created

```text
Client        protected channel A      Reverse proxy      protected channel B      Backend
[TLS end] =========================== [TLS end/client] ========================== [TLS end]
                                              |
                                        plaintext available
```

The proxy is an endpoint of both channels. It validates the backend under its separate trust and identity policy when correctly configured. The client does not directly validate the backend through the original TLS handshake. Both network segments may be encrypted, but the proxy can read plaintext. That is not equivalent to a single opaque client-to-backend TLS session.

### 9.4 Case D — TLS pass-through

```text
Client [TLS end] === protected bytes === Forwarding device === protected bytes === Backend [TLS end]
```

An intermediary that forwards the connection without terminating TLS does not normally possess its application traffic keys. It may use lower-layer information to route the connection. It cannot perform ordinary plaintext HTTP inspection on that channel without a separate authorized mechanism. The backend is the TLS endpoint the client authenticates in this modeled architecture.

| Engineering choice | Potential advantage | Trade-off or required control |
|---|---|---|
| TLS termination at gateway | Centralizes certificates and permits HTTP-level routing or inspection. | Gateway can access plaintext; backend segment needs its own protection and access policy. |
| TLS on both segments | Protects both modeled links. | Separate trust validation, identity configuration and certificate lifecycle on each connection. |
| TLS pass-through | Keeps TLS contents opaque to the forwarding intermediary. | Less opportunity for HTTP-level gateway inspection; certificate and routing responsibilities differ. |

A real architecture may have more than two segments, service meshes or approved enterprise forward proxies. Do not try to discover or circumvent an organization's TLS interception policy. If an approved intermediary is used, record that context without disclosing internal names and do not claim direct end-to-end identity evidence. Firewall, proxy and VPN concepts are expanded in lesson 15.

## 10. HTTP versions and secure transport variations

| HTTP version | Common secure stack | Essential distinction |
|---|---|---|
| HTTP/1.1 | HTTP/1.1 → TLS → TCP → IP | Text-oriented request/status-line representation and headers; secure HTTP uses TLS over TCP. |
| HTTP/2 | HTTP/2 → TLS → TCP → IP | Binary framing and streams; browsers typically use the secure form, although HTTP/2 has other deployment modes. |
| HTTP/3 | HTTP/3 → QUIC (integrates TLS 1.3) → UDP → IP | QUIC supplies secure transport, streams and reliability using UDP datagrams. |

QUIC uses TLS handshake mechanisms and derives keys for QUIC packet protection. It does not carry ordinary TLS application-data records over a TCP stream. The same HTTP request semantics and service-identity expectations remain relevant. UDP alone provides neither the reliable streams nor cryptographic protection supplied by QUIC. HTTP/3 is not an example of ordinary HTTPS simply replacing TCP with raw UDP.

The earlier diagrams deliberately use the TCP case. Do not assume the exact TCP timing decomposition applies to a QUIC connection. Do not force a transport version in the practical activity; the installed client and permitted service determine negotiation. If a version field is available, record the actual result rather than assuming HTTP/2 or HTTP/3.

## 11. Evidence-based troubleshooting and industry applications

### 11.1 Diagnostic boundaries

Start with the failing operation and the evidence you have. Do not jump to the conclusion that a firewall, certificate authority, DNS resolver or model is broken.

| Observed symptom | Plausible explanations | Safe reasoning or next step |
|---|---|---|
| Name lookup fails | Resolver unavailable, name error, policy or configuration | Record sanitized lookup error and review lesson 09. Do not override DNS. |
| TCP connect fails or times out | Route, listener, policy or service availability | Record connection error and scope. Do not scan remote ports. |
| TLS negotiation fails | Incompatible protocol parameters, proxy behavior, abrupt peer close or other TLS error | Record error text and client version; escalate through authorized channel. |
| Certificate name mismatch | Incorrect URL, wrong virtual service, proxy/certificate misconfiguration | Compare intended name to permitted certificate information; stop. |
| Certificate expired or not yet valid | Certificate lifecycle failure or incorrect client clock | Observe current clock and validity period if available; stop and report. |
| Unknown issuer / untrusted chain | Missing intermediate, unsuitable trust store, unapproved interception or other validation failure | Record the sanitized error and environment; do not import unknown CA material. |
| Verified HTTPS returns 401 or 403 | Application authentication or access policy | Transport may be functioning; review application access separately. Do not submit credentials for this lesson. |
| Verified HTTPS returns 404 or 503 | Missing resource or unavailable service/intermediary | Interpret HTTP status; do not treat it automatically as a TLS failure. |
| Verified HTTPS returns 200 but incorrect output | Application logic, data or evaluation problem | Validate expected content and business semantics separately. |

A hypothesis is a possible explanation, not a verified root cause. Even an HTTP error may originate at an intermediary. A successful client request supports the outcome under the client's observed configuration and trust policy, not a claim about every remote component.

### 11.2 Curl results: transport status versus HTTP status

| Example curl exit code | Typical meaning in this lesson |
|---:|---|
| 0 | Curl completed the requested transfer according to its options; not proof of an HTTP 2xx response. |
| 6 | Could not resolve the requested host. |
| 7 | Could not establish a connection. |
| 28 | A configured timeout was reached. |
| 35 | TLS connection/handshake error; inspect the specific diagnostic. |
| 60 | Peer certificate verification error; do not bypass it. |
| 63 | Maximum file size limit exceeded. |
| 77 | Problem reading CA certificate material; do not change trust configuration yourself. |

These codes are tool-level results, not HTTP response statuses. The exact error depends on curl build, backend and failure context. A displayed `000` in the HTTP status field is not a server-defined status; it indicates no HTTP status was recorded for that transfer. Some failures occur after an HTTP response starts, so do not generalize every nonzero exit as no response. Read the exact observation.

**Stop rule:** If certificate or identity validation fails, do not use insecure flags, click through certificate warnings, substitute the hostname with an address, import a certificate, alter the system clock, change DNS or disable a proxy to force success. Record the failure and ask an authorized owner to investigate. Even a successful retry using weakened verification would not meet this lesson's security objective.

### 11.3 Engineering applications

| Application | Why this lesson matters | Appropriate engineering reasoning |
|---|---|---|
| LLM API client | Prompts and API tokens must be protected in transit. | Verify service identity and protect credentials; distinguish TLS errors from API quota responses. |
| Model-serving endpoint | A certificate may be deployed on a gateway instead of the inference worker. | Trace where TLS ends and which backend channels require protection. |
| Dataset or artifact transfer | Transport confidentiality and integrity help protect data in motion. | Also verify expected artifact integrity and authorization; TLS does not prove the dataset is correct. |
| Cloud load balancer | Public and internal endpoints may use separate certificates. | Manage each trust boundary and certificate lifecycle. |
| MLOps and SRE | Expired certificates can break otherwise healthy services. | Monitor expiry and real endpoint health without exposing secrets or disabling verification. |
| Distributed services | Persistent authenticated channels reduce repeated setup. | Balance connection reuse, lifecycle, policy and performance; measure rather than guess. |

## 12. Guided practical activity — reason about and inspect a verified HTTPS request

**Purpose:** Connect the handshake and certificate concepts to an actual client result without compromising safety. This lesson-level activity is not the module's later guided lab or final project. Paper reasoning is mandatory; live public egress is conditional on authorization.

**Tools:** Paper or an existing private text editor, an already installed curl executable, and an authorized workstation. No new application, paid API, cloud service, administrator privileges or account is required. Use a normal terminal only if you passed the shell readiness check. A trusted browser may be used for the limited alternative described below.

### 12.1 Part A — draw and predict before execution

1. Draw a client, a network, and an HTTPS server. Label the TLS endpoints and the expected service identity `example.com`.
2. Mark where DNS resolution, TCP connection establishment (for the TCP case), TLS negotiation and HTTP occur. Note HTTP/3 as an alternative, not the primary timing model.
3. Write what would happen if a trusted certificate matched `example.com` versus a different hostname. Explain why DNS success alone is insufficient.
4. Draw a second version with a reverse proxy terminating TLS. Label the backend path as unknown unless independently specified. Do not draw your real network topology in shared notes.
5. Predict that normal verification may succeed or fail and that no fixed HTTP status, certificate issuer, IP address or timing is guaranteed.

### 12.2 Part B — admission and preflight

Only proceed if public egress to `example.com` is explicitly permitted under your network and device policy. The example-domain web service is best effort and not a production test dependency. A GET here is solely for educational observation, not repeated testing.

- Use the configured resolver, proxy and trust policy. Do not bypass a required proxy or edit any configuration. Ensure the installed curl configuration does not disable verification, send credentials, follow redirects, issue extra requests or conflict with the exercise. If you cannot establish this safely, skip the live test.
- Check the executable version: `curl --version` in Linux/macOS terminals, or `curl.exe --version` in Windows PowerShell (avoid the PowerShell alias). Use the existing installed executable; if unavailable, use the paper or browser alternative. Do not install tools.
- Confirm a private notes directory outside any served folder. Choose a new output filename that does not already exist. Do not overwrite unrelated files.
- Confirm the installed version supports the options shown. Do not weaken the limits to make an unsupported command work. The transfer size limit is helpful but does not ensure an exact cap on all versions or total network traffic.
- No API tokens, custom headers, cookies, login, proxy override, redirect following, POST, packet capture, certificate import or repeated request attempts. If a required policy adds credentials or otherwise conflicts with this activity, mark the live step blocked and use the synthetic data.
- If the module's public GET has already been performed and may be reused under the roadmap, label reused evidence; do not generate additional requests merely to reproduce a preferred result. Record permission before any new public attempt.

### 12.3 Part C — one bounded request

If admitted, run the following single-line command in a private notes directory. In Windows PowerShell replace `curl` with `curl.exe`. The single-quoted write-out format is for POSIX shells and PowerShell, not Windows batch files.

```bash
curl --connect-timeout 5 --max-time 15 --max-filesize 65536 --silent --show-error --output tls-example-body.txt --write-out 'status=%{http_code} dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} first_byte=%{time_starttransfer} total=%{time_total}\n' https://example.com/
```

Do not add an insecure option. Normal curl configuration and approved trust policy remain in effect. Record the native exit status immediately (`echo $?` in a POSIX shell or `$LASTEXITCODE` in PowerShell). A successful transfer may report an HTTP response such as 200; this is an expected possibility, not a required result. Stop after this single request, including after a 3xx, error or timeout. Do not follow redirects. If the tool lacks the limit option or you cannot ensure safe operation, do not run a substitute that changes the scope.

Record the status, exit code, and relevant sanitized error if any. If the connection succeeds under normal verification, that is evidence of client acceptance of the protected connection under the configured policy. It does not provide a full observed handshake trace, certificate chain or proof of the origin's internal topology. The command reports cumulative seconds; apply section 8's phase differences only if the assumptions hold. Proxy timing may refer to different endpoints or include tunnel establishment. Do not infer the certificate issuer or negotiated TLS version solely from these fields.

### 12.4 Part D — certificate interpretation without extra probing

If your environment already supplies an authorized browser observation for this exact HTTPS origin, its security information may expose a certificate's DNS identifiers, issuer and validity period. Browser user interfaces vary; use the existing security-information viewer if present. Do not open a second connection just to obtain this evidence when only one request was authorized.

If curl is unavailable and a browser visit is explicitly allowed, use the browser as an alternative, not in addition to curl. A browser may load multiple resources, follow redirects automatically or send cookies; only use this alternative if policy permits that behavior, you can use a clean authorized context without credentials, and no redirect or extra traffic restriction is violated. Otherwise use the paper alternative. If a security warning appears, stop; do not continue. Browser evidence cannot substitute for curl timing or exit-code evidence. Mark those fields unavailable.

For any certificate display, record only the necessary sanitized fields or a conceptual classification. Do not export certificates, private keys, browser screenshots, full headers, or real internal service names. Check that the expected DNS identity matches an appropriate identifier and that validity dates encompass the observation time. This manual check illustrates concepts and is not a replacement for the TLS client's validation process.

### 12.5 Part E — synthetic fallback and evidence interpretation

Use the following independent fictional cases if access is blocked, or to practice interpreting other outcomes without generating real failures. The values are not targets and do not describe actual `example.com` behavior.

| Case (S) | DNS | Connect | TLS | HTTP field | Exit | Interpretation |
|---|---|---|---|---|---:|---|
| A: direct success | 0.020 s | 0.070 s | 0.120 s | 200 | 0 | Transfer succeeded under the modeled normal verification policy. |
| B: mismatched certificate | Completed | Completed | Not completed | 000 | 60 | Verification failed; stop. |
| C: HTTP missing resource | Completed | Completed | Completed | 404 | 0 | Protected HTTP response received; resource outcome differs from transport. |
| D: connection timeout | Completed | Not completed | Not completed | 000 | 28 | No HTTP status in this model; investigate boundedly, not by scanning. |
| E: local trust material error | Completed | May vary | Not completed | 000 | 77 | Client CA material problem; do not change trust configuration. |

For case A use section 8's timing worksheet. For B, distinguish identity from trust and write a safe escalation note. For C, explain why curl's zero exit is consistent with HTTP 404 without `--fail`. For D and E, name at least two plausible causes where applicable and avoid declaring a verified cause from one symptom. Record all as synthetic.

### 12.6 Evidence, reflection and cleanup

Use L13 in `learning-notes.md` and record: permission/scope, date and timezone, sanitized OS/tool version, expected identity, command if run, predicted and actual result, tool exit code, HTTP status, timing interpretation (if applicable), evidence classification, one plausible alternative and limitations. Never record a private IP, MAC, credentials, cookies, unrelated paths, internal DNS names or full diagnostic logs in a shareable record. If blocked, specify what remains unobserved; paper success is not a live request result.

Stop after the permitted attempt. Keep only minimal redacted evidence. Remove only your own temporary response file if desired; do not remove system trust data or unrelated files. No service or configuration needs to be created. Write a short cleanup note and teach back the following: why must certificate errors not be bypassed? Where does protection end? What does HTTP status establish, and what does it not establish?

## 13. Independent practice

Attempt all eight tasks without consulting the answer guide. All addresses, names, certificates, timings and cases below are synthetic. Use only paper or a private editor; no new network request is needed. Give a reason, not merely an answer.

### 13.1 Exercises

1. **Layer diagram.** Draw an HTTP/2 request sent over HTTPS from a client to a server. Label HTTP, TLS, TCP, IP and the TLS endpoints. Redraw the secure transport for HTTP/3. Identify the protocols that provide reliability and protection.
2. **Certificate decision table.** The intended service is `models.example`. Candidate A has a trusted valid path but SAN `training.example`. Candidate B has SAN `models.example` but an untrusted issuer. Candidate C has SAN `models.example` and a trusted, currently valid path. Which can proceed to the remaining handshake checks? Explain why neither A nor B is adequate.
3. **Handshake reconstruction.** Arrange these events: server Finished, ClientHello, encrypted server Certificate, client Finished, ServerHello, server CertificateVerify, encrypted extensions. Mark when handshake keys are derived and explain the difference between the CA signature and the server handshake signature.
4. **Expiration arithmetic.** A fictional certificate expires on 2026-08-10 at 00:00 UTC. The observation is 2026-08-07 at 18:00 UTC. Compute remaining hours. A team's internal rotation target is 72 hours before expiration. Has the target passed? By how much?
5. **Timing arithmetic.** A fresh direct TCP HTTPS attempt has cumulative times 0.015 s (name lookup), 0.045 s (connect), 0.075 s (TLS), 0.175 s (first byte), 0.195 s (total). Calculate the five approximate intervals in milliseconds. State one condition under which subtraction would be misleading.
6. **Proxy boundary.** A customer sends confidential inference data over HTTPS to a public gateway. The gateway terminates TLS and forwards plain HTTP to a worker in a private subnet. Which link is protected by that TLS session? Can the gateway read the prompt? If the worker link is upgraded to separately verified TLS, does the gateway lose access to the plaintext? Draw both cases.
7. **Diagnose three failure reports.** Report A: curl exit 60, HTTP field 000, certificate name mismatch. Report B: curl exit 0, HTTP 503 from a verified HTTPS exchange. Report C: curl exit 0, HTTP 200, model output violates the expected schema. State the evidence boundary, a plausible cause and a safe next step for each.
8. **Connection reuse and record overhead.** In a paper model, three serial calls each require 25 ms TCP setup, 35 ms TLS setup and 90 ms application exchange. Compute total duration with separate connections and with one reused connection, then the difference. Separately compute the modeled record size for 2,000 bytes of content, a five-byte record header, one inner content-type byte, 16-byte tag and no padding. What is the TLS-record overhead percentage relative to content?

### 13.2 Answer guide — consult after attempting

**1.** HTTP/2 → TLS → TCP → IP → local link. The client and server are TLS endpoints; TCP supplies the ordered reliable stream, and TLS supplies authenticated protection. HTTP/3 → QUIC (integrated TLS 1.3) → UDP → IP → link. QUIC supplies stream reliability and packet protection, not UDP itself. Do not draw ordinary TLS-over-TCP under HTTP/3.

**2.** A fails service identity; B fails trust-path validation. C passes the stated trust, time and identity checks and can proceed, subject to all remaining handshake and policy checks. Neither a recognized CA alone nor a matching name alone is enough.

**3.** ClientHello → ServerHello → encrypted extensions → Certificate → CertificateVerify → server Finished → client Finished, for the modeled full exchange. Handshake keys are derived after ServerHello using the shared secret and transcript. A CA signature authenticates signed certificate data under the trust path; CertificateVerify authenticates the current handshake using the server's private signing key. Finished checks the handshake with derived key material. No HTTP request is required to establish this security context.

**4.** August 7 at 18:00 to August 8 at 00:00 = 6 hours; then two full days = 48 hours. Total 54 hours. The internal target was August 7 at 00:00 UTC, so it passed 18 hours ago. This does not mean the certificate is already expired.

**5.** Name lookup 15 ms; connect interval 30 ms; TLS interval 30 ms; TLS completion to first byte 100 ms; first byte to completion 20 ms. Total 195 ms. Reused connections, redirects, proxy tunnels, failed phases or overlapping setup can make this decomposition misleading. The 100 ms interval is not pure server compute time.

**6.** Only the client-to-gateway link is protected by the public TLS session. The gateway decrypts and can read the prompt. Separate verified TLS from gateway to worker protects that second link but the gateway remains an endpoint of both sessions and still has plaintext. A single pass-through channel differs from this architecture.

**7.** A: certificate verification failure, not HTTP error; wrong endpoint or certificate could be responsible. Stop and report the sanitized error; do not weaken trust checks. B: HTTP-level service error, possibly an unavailable backend or proxy; record 503 and any applicable retry guidance, without repeated live requests. C: an application correctness failure despite successful HTTP transport; compare the output to the schema using supplied data. Do not conclude TLS failed. All plausible causes remain hypotheses until verified.

**8.** Separate connections: 3 × (25 + 35 + 90) = 450 ms. Reuse: 25 + 35 + 3 × 90 = 330 ms. Difference 120 ms. Modeled record = 5 + 2,000 + 1 + 16 = 2,022 bytes; overhead 22 / 2,000 × 100 = 1.1%. Neither example measures a real system or includes all protocol costs.

## 14. Common misconceptions and corrections

| Incorrect assumption | Correct engineering interpretation |
|---|---|
| HTTPS is a completely different HTTP application protocol. | HTTPS protects HTTP communication; HTTP method and status semantics still apply. |
| TCP is reliable, so HTTP over TCP is automatically secure. | TCP delivery reliability does not provide TLS confidentiality or peer authentication. |
| A certificate is the private encryption key. | It contains a public key and signed identity/policy data; the private key is separate. |
| The certificate itself encrypts all HTTP messages. | Negotiated traffic keys protect application data; certificates commonly support authentication. |
| If the CA is trusted, any hostname is acceptable. | Service identity must be validated separately. |
| If the name matches, the certificate is trusted. | A valid name alone does not establish an acceptable trust path. |
| The root is trusted because it signs itself. | Trust comes from the client's configured trust anchor policy. |
| A certificate that has not expired must be valid. | Time is only one part of path, usage, identity and other checks. |
| A DNS alias changes which HTTPS identity must be checked. | The expected identity derives from the requested service origin, not merely the resolution result. |
| A successful TCP handshake proves TLS works. | TLS negotiation and authentication are separate operations. |
| Every TLS 1.3 handshake sends a certificate and follows the same trace. | Resumption, PSK, retries and client authentication can change the exchange. |
| HTTPS hides every piece of network information. | Traffic metadata and sometimes DNS or service-selection information remain observable. |
| A padlock proves the website and its AI output are trustworthy. | It is a connection-security indicator, not a business correctness guarantee. |
| HTTPS automatically encrypts stored data. | Encryption at rest and access controls are separate. |
| A private backend does not need its own security boundary. | Private addressing does not imply confidentiality, authentication or authorization. |
| TLS at a reverse proxy protects every backend hop. | Protection ends at its TLS endpoints; backend transport must be assessed separately. |
| HTTP/3 uses ordinary TLS records over UDP. | QUIC integrates TLS handshake/key establishment and protects QUIC packets. |
| A certificate warning can be bypassed if the request is urgent. | Stop and diagnose; disabling verification defeats peer authentication. |
| HTTP 404 proves TLS failed. | A protected HTTP response may contain a valid application-level error. |
| A TLS timing field proves the cause of slow inference. | Client timings describe measured intervals; they do not establish internal root causes. |

## 15. Knowledge assessment and mastery verification

### 15.1 Closed-notes assessment

Answer these 12 questions in your own words before reading the cues. For each, award one point for a correct concept and one for a correct mechanism, example or limitation. Suggested checkpoint: at least 20/24 and no critical security misconception. This is a lesson-level proposed formative threshold, not a replacement for the module project rubric or an official prerequisite contract.

| # | Question | Answer cue — read only after answering |
|---:|---|---|
| 1 | Why is plain HTTP inadequate for sending an API secret across an untrusted network? | No TLS confidentiality, integrity or server identity verification from HTTP alone. |
| 2 | Distinguish confidentiality, integrity and server authentication. | Hide content, detect unauthorized modification, establish intended peer identity. |
| 3 | Why does a certificate contain a public key rather than the private key? | Public verification material can be shared; private key is protected and proves possession. |
| 4 | What role does a trust anchor play? | Locally trusted validation starting point; not trusted merely because self-signed. |
| 5 | Can a trusted certificate for `example.com` alone authenticate `other.example`? | No, service identifiers must match the expected identity. |
| 6 | What happens after ClientHello and ServerHello in the simplified full TLS 1.3 handshake? | Derive handshake keys, exchange protected authentication messages, verify and confirm. |
| 7 | Why is a TLS record not necessarily one IP packet? | Record boundaries and TCP segmentation/IP packet boundaries differ. |
| 8 | What information can remain observable despite HTTPS? | IP endpoints on a segment, timing, lengths, possibly DNS and traditional SNI. |
| 9 | Why can HTTPS terminate at a gateway without protecting the backend link? | The gateway is a TLS endpoint; backend transport is a separate connection/boundary. |
| 10 | Distinguish HTTPS over TCP and HTTP/3 over QUIC. | TCP-based TLS channel versus integrated TLS in QUIC over UDP. |
| 11 | What should you do after a certificate validation error? | Stop, record sanitized evidence, review intended identity/time/context and escalate; never bypass. |
| 12 | What does an HTTP 200 over verified HTTPS prove, and what remains unproven? | A successful HTTP response under the observed client policy; business correctness, trustworthiness, backend security and storage practices are not established. |

### 15.2 Mastery checklist

Check an item only when you can reproduce the explanation or demonstration independently. Do not mark live work done if it was blocked.

- [ ] I can explain HTTP, HTTPS and TLS without conflating application and transport responsibilities.
- [ ] I can explain all three principal protections and distinguish authentication from authorization.
- [ ] I can trace a certificate chain, identify the trust anchor and distinguish public and private keys.
- [ ] I can check fictional service identities and validity periods and explain why a matching SAN alone is insufficient.
- [ ] I can reconstruct the simplified TLS 1.3 handshake, including key establishment, CertificateVerify and Finished, and identify its assumptions.
- [ ] I can explain record protection, its limits and the metadata that may remain visible.
- [ ] I can draw the TLS termination, re-encryption and pass-through cases and identify each protected segment.
- [ ] I can compare HTTP/1.1 or HTTP/2 over TLS/TCP with HTTP/3 over QUIC and explain why UDP alone is insufficient.
- [ ] I can calculate the fictional expiry, timing and overhead examples and classify certificate, connection and HTTP failures without unsupported root-cause claims.
- [ ] I can complete the safe paper activity and, if authorized, the bounded live observation with normal certificate validation; I have explicitly marked any unperformed live requirement and preserved privacy.

**Remediation:** For certificate and hostname mistakes, revisit sections 5–6 and repeat exercise 2 with new synthetic names. For termination errors, redraw section 9 with two distinct TLS contexts. For timing errors, review section 8 and module 02 unit conversions. For HTTP versus TLS confusion, revisit lesson 12 and section 11. For any unsafe action or attempted bypass, stop before further execution and revisit the module safety rules. A paper checkpoint is not proof of live skill. The later laboratory and project have their own mandatory evidence requirements.

Update L13 in `learning-notes.md` with an original explanation, two diagrams, one calculation, a misconception and correction, a mastery result and a remaining gap. In particular, answer the journal prompt: what does TLS protect in transit, and why must certificate errors not be bypassed?

## 16. Summary and next learning boundary

HTTPS combines HTTP application semantics with a protected transport context. A normal verified TLS connection uses negotiated key material for confidentiality and integrity and authenticates the server under configured trust and service-identity rules. The certificate is a public signed identity/key binding, not a private key or a business guarantee. The handshake establishes security context; protected records or QUIC packets carry application data. TLS protection ends at its endpoints, so each gateway/backend link must be considered separately. DNS, TCP, TLS and HTTP failures represent different evidence boundaries. Stop at certificate failures rather than sacrificing authentication to obtain a response.

You now have the conceptual foundation to interpret HTTPS measurements without confusing connection establishment with application performance. The next scheduled file is `14-latency-bandwidth-throughput-packet-loss-and-timeouts.md`, which develops network metrics and timing reasoning. Detailed cryptographic mathematics, PKI administration, certificate issuance and deployment, trust-store modification, packet capture and production TLS configuration are outside this lesson. No additional module files are required for this lesson-level activity beyond the existing learning journal and authorized private notes.
