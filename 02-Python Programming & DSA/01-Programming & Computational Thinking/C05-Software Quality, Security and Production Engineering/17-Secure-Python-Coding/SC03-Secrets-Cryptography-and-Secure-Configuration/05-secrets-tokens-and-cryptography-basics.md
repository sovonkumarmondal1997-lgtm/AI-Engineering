# Secrets, Tokens and Cryptography Basics

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `17-Secure-Python-Coding/`  
**Subcategory:** `SC03-Secrets-Cryptography-and-Secure-Configuration/`  
**Lesson:** 17.05 | Module position 08/18 | Category position 24/69  
**Instructional baseline:** Python 3.13 | Suggested study: 4–6 hours, including independent practice.

## 1. Purpose, prerequisites and learning outcomes

Suppose a document-processing service calls an AI model through a paid API. It must present a credential to the provider, protect customer documents, recognize callers and determine who may request a report. A developer might store an API key in the repository, encrypt user passwords instead of storing password verifiers, or generate predictable access tokens. The program could pass every ordinary functional test and still expose data or incur unauthorized costs. Security is part of the application's contract, not an optional enhancement after implementation.

This lesson establishes how to select established cryptographic mechanisms according to the property required, generate unpredictable credentials, keep them within controlled boundaries, verify them without unnecessary disclosure, and manage their lifecycle. It builds on the earlier trust-boundary, resource, file, process and database lessons. The following lesson, 17.11, owns detailed secure configuration and redaction testing. We introduce the confidentiality of diagnostic output here because credentials cannot be handled safely without it.

### 1.1 Entry readiness

| Prerequisite | Check without AI | Revision if blocked |
|---|---|---|
| Computer Fundamentals, OS, Linux | Explain process memory, file permissions and why another process might read a file. | OS memory, processes, filesystem and terminal modules. |
| M02, M04 | Convert text to UTF-8 bytes; design a function with an explicit return contract. | Core types, strings and functions. |
| M06, M09 | Write a negative test for a custom exception and a state-preservation check. | Exceptions, pytest and systematic debugging. |
| M14.12, M15.01/.03 | Distinguish `bytes`, text, hex and Base64; explain a digest. | Standard library security utilities and binary data. |
| M17.01, .08, .10 | Draw an input-to-sink boundary; describe validation, authorization, and a resource budget. | The first three scheduled M17 lessons. |
| M17.09 | Explain why safe database binding cannot replace access control. | Parameterized SQL and owner scope. |

You need not understand number theory, cryptanalysis or TLS internals yet. If a prerequisite is missing, revise it before the practical exercise. Do not attempt to invent an encryption algorithm to understand cryptography. The goal is to use well-reviewed primitives and libraries correctly, then independently reason about the surrounding application.

### 1.2 What mastery means

After this lesson, you should be able to classify sensitive data, distinguish credentials from identifiers, explain why entropy matters, select `secrets` rather than simulation RNGs, distinguish a hash from a MAC and encryption, demonstrate a password verifier using Argon2id, explain public/private key pairs and signatures, implement a small scoped bearer-token lifecycle, verify integrity and confidentiality using library APIs, plan rotation and revocation, and prove selected rejection and non-disclosure properties with tests. You must also be able to state which security guarantees the exercise cannot establish.

Study in this order: vocabulary → mechanism selection → calculations and tracing → guided code → tests and controlled regression → independent tasks → mastery defence.

## 2. Sensitive information, identities and authority

### 2.1 Terminology

| Term | Meaning and example |
|---|---|
| Sensitive information | Information requiring protection based on business impact, privacy, contract or law; e.g., customer data, model inputs, private source code. |
| Secret | Information whose secrecy is required for a security property, such as an API key or private signing key. |
| Credential | Evidence used to establish an identity or authority; e.g., password, access token, client certificate plus proof of key possession. |
| Password | Usually human-chosen authentication secret; often has far less entropy than its length suggests. |
| API key | Credential issued for an API consumer or project; scope and lifetime depend on the provider. |
| Authentication token | Credential presented during authentication or session access; may be opaque or structured. |
| Bearer token | A token whose possession is sufficient to use it under its applicable policy. Treat it like cash: whoever obtains it can potentially act as its holder. |
| Identifier | A label for finding an object or identity. Knowing a user ID, UUID or credential ID is not proof of authority. |
| Cryptographic key | Input to a cryptographic primitive; must be generated and managed according to the algorithm. Not every key is a password. |
| Authentication | Establishing a claimed identity or credential's validity under a defined trust model. |
| Authorization | Deciding whether that identity may perform a particular action on a resource. |
| Confidentiality | Preventing unauthorized disclosure. |
| Integrity | Detecting or preventing unauthorized modification according to a defined guarantee. |
| Authenticity | Confidence that a message or credential comes from an entity with the required authority or key. |
| Replay | Reuse of a previously valid message or credential. Integrity alone does not establish freshness. |
| Entropy | A measure of uncertainty in a value drawn from a distribution; in security, unpredictability is the essential property. |

A public encryption key may be intentionally distributed, but its authenticity must still be protected. A password verifier is not a plaintext password, yet must be restricted because its disclosure permits offline guessing. Logs can be sensitive even when they do not contain credentials: names, prompt content and filenames can reveal confidential business information. Do not assume data is harmless just because it is not an API key.

### 2.2 Classify before storing

| Item | Need to retrieve original? | Appropriate protection |
|---|---|---|
| User password | No, when authenticating against your own system. | Dedicated salted password verifier, rate limits, MFA where appropriate. |
| Service-issued random bearer token | Normally no on verifier side. | Return only to authorized recipient at issuance; store a digest/verifier and policy metadata. |
| Third-party API key used by your service | Yes, to call that provider (unless a workload identity replaces it). | Protected secret manager with narrowly scoped access; never log it. |
| Customer document | Often yes. | Minimize retention; authorized access, authenticated encryption where needed, TLS in transit. |
| Artifact checksum | No secret required if expected checksum is obtained independently from a trusted channel. | Cryptographic digest plus trusted expected value, or authenticated provenance. |
| Private signing key | Yes for signing, but application need not export key bytes. | Protected signing service or appropriate key store. |

If you store only a hash of an external provider's API key, you generally cannot use that hash to authenticate to the provider. Conversely, retaining plaintext tokens issued by your own service is often unnecessary. First identify which side of the protocol your application occupies.

### 2.3 Trust boundaries

```text
Authorized administrative / identity control plane
    | issues or revokes credentials under trusted policy
    v
[Issuer] -- secure delivery --> [Client's protected credential storage]
    |                                |
    | verifier + scope + expiry      | untrusted request: ID, token, action
    v                                v
[Protected credential state] <-- [Authentication gate]
                                     |
                               verified principal
                                     v
                             [Authorization gate] -- allowed --> [Resource]
                                     |
                                 fixed diagnostic event
                                     v
                               [Restricted log sink]
```

The client controls request values, including any claim about its role or expiry. The issuer and policy store determine authority. The verifier must check the credential, validity period and current status before accepting a principal. The policy gate must check the specific action and resource. A request that supplies `role=admin` must not gain administrative privilege. An authenticated API caller may be authorized to read a report but not delete it.

Encryption or token comparison cannot enforce all of these rules. Protect the control plane separately; if an attacker can call an issuer as an administrator or edit its records, strong randomness does not protect the application.

## 3. Secure randomness and token generation

### 3.1 Random-looking is not the same as unpredictable

Python's ordinary `random` module is designed for reproducible simulation and sampling. A pseudo-random generator evolves a finite internal state and produces values from that state; replaying the seed is useful in tests. It is not designed to resist prediction by someone observing outputs. Do not use `random.random`, `random.randint`, seeded `random.Random`, timestamps, counters, user names or ordinary UUID identifiers as a substitute for a secret generator.

A cryptographically secure pseudo-random number generator (CSPRNG) is designed to make output computationally unpredictable under its security assumptions. The OS collects entropy and supplies randomness through its own facilities. Python's `secrets` exposes that capability; the operating system and runtime must themselves be trustworthy. Do not design a custom generator, reseed it with predictable values, or use an insecure fallback if the OS cannot supply randomness. `random.SystemRandom` uses OS randomness too, but prefer `secrets` for security-specific intent.

```text
OS randomness facility → secrets.token_bytes(32) → random bytes
                                               ↘ hex / URL-safe encoding
                                                  → transportable token
```

| API | Result and purpose |
|---|---|
| `secrets.token_bytes(n)` | `n` random bytes, suitable as inputs where the algorithm requires raw random bytes. |
| `secrets.token_hex(n)` | `2*n` hexadecimal characters representing those bytes. |
| `secrets.token_urlsafe(n)` | URL-safe Base64 text without padding, convenient for an opaque credential. |
| `secrets.randbelow(n)` | Uniform random integer from 0 through n−1; useful when a bounded random choice is needed. |
| `secrets.choice(sequence)` | Select one element from a nonempty sequence using secure randomness. |
| `secrets.compare_digest(a,b)` | Compares compatible text/bytes values while reducing content-dependent comparison timing. |

Use an explicit byte count so the policy does not depend on a library default that may change. Prefer the key-generation function of a cryptographic library when generating keys for that library. URL-safe encoding does not make a token safe to put in a URL: URLs may appear in browser history, access logs and referrer data.

### 3.2 Reason about size and guessing resistance

With 32 independent uniform random bytes, the number of possible bit patterns is `256**32 = 2**256`, approximately `1.16 × 10**77`. A hex representation is 64 characters. Base64 encodes 3 bytes in 4 characters; 32 bytes normally require 44 characters with padding, or 43 without the final padding character. The extra text does not increase entropy.

For a single uniformly generated token and `q` independent guesses, the probability of at least one correct guess is `1 - (1 - 2**-256)**q`. A simple upper bound is `q / 2**256`. For a hypothetical one million guesses, that bound is about `8.64 × 10**-72`. This is a calculation under ideal randomness, not a prediction of actual breaches. An exposed token requires no guessing. Multiple valid tokens, online rate limits, attacker access, token lifetime and implementation failures all change the threat model.

For collision awareness, if `n` independently generated values are drawn from a uniform space of size `N`, the union bound on any pair collision is `n*(n-1)/(2*N)`. A database uniqueness constraint can still be appropriate; probability is not a substitute for an invariant. This lab stores at most one verifier per known subject and rejects a duplicate digest across all current records rather than silently claiming a successful rotation or assigning one credential to two subjects. Historical digests are not retained.

Do not test the security of an RNG by generating millions of tokens and checking uniqueness. Such a test can neither establish unpredictability nor justify its cost. Test the API selection, byte-count contract and handling of generation failure; rely on established libraries and OS guarantees for randomness quality.

### 3.3 Representation, normalization and comparison

A token is an opaque value. Do not `strip()`, lowercase, Unicode-normalize, truncate, or otherwise transform a supplied token unless its protocol specifically defines such processing. Validate the allowed representation before hashing or passing it to a parser. In this lab a token is exactly 43 ASCII characters drawn from `[A-Za-z0-9_-]`; only the exact issued text is accepted. This is a shape check, not a proof that the value was generated randomly. Do not decode alternative Base64 forms into the same credential.

Ordinary `==` is appropriate for public labels. Secret comparisons should use a suitable constant-time comparison API to reduce content-dependent timing leakage. Compare like types; text arguments to `compare_digest` must be ASCII, and lengths/types may themselves leak information. Comparing two fixed-length byte digests is a useful approach when the issued token is high entropy. It does not make a whole application constant-time: parsing, lookup, authorization, error handling, and network behavior differ. Do not claim a timing guarantee based on a unit test.

## 4. Cryptographic mechanisms: choose the right property

### 4.1 Encoding and hashing

Encoding changes representation rather than protecting content. UTF-8 converts text to bytes; Base64 and hex represent bytes as text. Anyone who knows the encoding can reverse it without a secret. Compression changes representation for storage or transfer efficiency. Neither is encryption.

A cryptographic hash maps a message of variable length to a digest of fixed length for algorithms such as SHA-256. SHA-256 gives 32 digest bytes, usually displayed as 64 hexadecimal characters. The same input bytes produce the same digest. A good cryptographic hash makes it computationally impractical to find a preimage, a second preimage, or a collision within its security assumptions. It is not mathematically collision-free; infinitely many possible messages share a finite digest space. For an ideal 256-bit hash, generic collision search has a birthday-scale cost around 2**128, distinct from preimage search around 2**256.

The application hashes bytes, not a human interpretation of a document. Two visually identical Unicode strings may have different encodings. If an artifact contract says to hash exact bytes, do not normalize newlines or Unicode. In a signed structured-data protocol, both parties need the exact canonical representation mandated by that protocol. Do not invent one casually.

Python `hashlib.sha256(data).digest()` returns bytes; `.hexdigest()` returns text representing those same bytes. For larger files use incremental `update()` with bounded chunks rather than loading an entire file. The digest of the concatenated bytes is the same regardless of chunk boundaries. Hashing a file establishes only a fingerprint: a malicious party able to replace both file and expected digest can defeat an unauthenticated check. Obtain the expected digest from a trusted channel or use verified signatures.

Python's built-in `hash()` is for hash tables and equality-related object semantics. It is not an integrity function, may differ across processes for some types, and must not be used for password storage or tokens. MD5 and SHA-1 have known collision weaknesses; avoid them for new security-sensitive designs. A fast modern hash is also the wrong tool for human passwords, even if its collision resistance is strong.

### 4.2 Message authentication and HMAC

A message authentication code (MAC) uses a secret key and message to produce a tag. A recipient who shares the key recomputes the tag over the exact received bytes and compares it to the supplied tag. A valid tag indicates that the message was generated by someone possessing the key, subject to the algorithm and key protection. Anyone with the shared key can generate tags, so this is not a public-verification signature and cannot distinguish between multiple holders of the key.

HMAC is an established keyed construction using a cryptographic hash. Conceptually it processes a key-derived inner value with the message and then a key-derived outer value with the inner result. This design addresses weaknesses of naïve constructions such as hashing a raw key concatenated with a message. Do not implement its internals yourself. Use `hmac.digest(key, message, 'sha256')` or the incremental `hmac.new(..., digestmod='sha256')` and `update()` API. `compare_digest` is for verifying the tag, not for establishing sender identity outside the key's trust model.

```text
Trusted shared key K     message bytes M
             \             /
              HMAC-SHA256(K, M) → 32-byte tag T

Receiver: received M, T + protected K
      recompute expected T → secure comparison → accept or reject
```

A MAC does not conceal the message. It also does not automatically prevent replay: sending the exact same message and tag again can pass verification. A production webhook or message protocol must follow its defined signing format, timestamp, nonce or request-ID policy, and appropriate replay controls. Verify before taking a side effect. For webhooks follow the provider's official library and verify the original bytes rather than reconstructing JSON. Do not build a custom network protocol in this lesson.

### 4.3 Encryption and authenticated encryption

Encryption transforms plaintext into ciphertext under a key. An authorized decryptor can recover plaintext using the correct key and algorithm. Confidentiality alone does not mean the ciphertext is authentic. Some encryption constructions allow modifications to ciphertext to change decrypted data without a detectable integrity failure. Use an authenticated-encryption mechanism, with nonce/IV rules handled correctly by an established library.

- Symmetric encryption uses shared secret key material to encrypt and decrypt. It is efficient for bulk data, but distributing and protecting the key is a significant engineering problem.
- Authenticated encryption protects confidentiality and detects unauthorized modification of protected content. AEAD (authenticated encryption with associated data), such as AES-GCM or ChaCha20-Poly1305, additionally authenticates supplied context without encrypting that context. Nonce uniqueness rules are algorithm-specific; nonce reuse with GCM under one key is dangerous. Prefer vetted high-level interfaces. Do not implement nonce tracking or cipher modes from scratch in this lesson.
- Fernet is a high-level authenticated symmetric encryption recipe in `cryptography`. It handles encryption and authentication internally and supports rotation with `MultiFernet`. Its formatted token contains a visible timestamp and exposes approximate message size; the holder of the key can both read and create valid encrypted tokens. The recipe is for bounded messages held in memory, not a general large-file streaming protocol. It does not provide associated-data input or authorization.

Data at rest means stored data (files, databases, backups). Data in transit means data moving between systems. Disk encryption can help against stolen media but does not necessarily protect data from a compromised running process. Application encryption can narrow some trust boundaries, but the application or its authorized key service still has the ability to decrypt. Do not store keys beside ciphertext in the same unrestricted file or repository. Minimize data collected and retained before adding cryptographic controls.

### 4.4 Asymmetric cryptography, signatures and TLS

Asymmetric systems use related public and private keys. The exact capability depends on the algorithm: a public key can encrypt for a private-key holder in suitable public-key encryption schemes; a private signing key produces a signature checked with a public verification key. Key-agreement algorithms establish shared secret material; a signature algorithm is not automatically an encryption algorithm. Do not describe signing as universally “encrypting with the private key.”

A digital signature provides verifiable message integrity and authenticity relative to the trusted public key. A verifier cannot produce new valid signatures merely from the public key. But the identity binding of that key, custody of the private key, signature scope and artifact provenance are separate requirements. A valid signature is not proof that a signed model or package is harmless, and cryptographic signatures alone do not establish legal non-repudiation.

Public-key methods are often combined with symmetric encryption in established hybrid protocols. TLS uses cryptographic mechanisms to establish a protected channel and authenticate peers under certificate and protocol rules. A Python client must validate the peer's certificate and hostname, use approved TLS settings, and restrict credential delivery to intended destinations. Never disable certificate checks to get a demo working. TLS does not automatically keep the credential out of server logs, stop replay at the application layer, or authorize access to a particular resource. Detailed HTTP destination policy belongs to 17.06. Use existing HTTPS clients; this exercise makes no network requests.

### 4.5 Mechanism-selection matrix

| Mechanism | Secret key required? | Reversible? | Main purpose | Does not supply |
|---|---|---|---|---|
| Base64 / hex | No | Yes | Representation | Confidentiality |
| SHA-256 | No | No practical inversion | Fingerprint / digest | Authenticity without a trusted expectation |
| HMAC-SHA256 | Shared key | Not decryption | Shared-key message authentication | Confidentiality or replay protection |
| Argon2id | Password; public random salt | No practical inversion | Costly password verification | Online rate limits or MFA |
| Authenticated symmetric encryption | Shared secret key | Yes, with key | Confidentiality and tamper detection | Permission decisions or key distribution |
| Digital signature | Private signing key; public verification key | Not encryption | Publicly verifiable authenticity and integrity | Confidentiality or safe content |
| Authorization policy | Trusted identity and rule set | Not applicable | Allowed action on resource | Cryptographic protection |

## 5. Password storage and credential lifecycle

### 5.1 Why human passwords require a different approach

A password may look complex while being predictable to a human or an attacker. An attacker who obtains a database of password verifiers can try candidate passwords offline, without your HTTP rate limiter. Fast SHA-256 lets the attacker evaluate many candidates inexpensively. Adding a salt to SHA-256 helps prevent reuse of precomputed results but does not make fast hashing slow enough. Do not store plaintext passwords, reversible encrypted passwords for your own login verifier, or a plain SHA-256 digest as the password record.

Use a dedicated password hashing algorithm. Argon2id consumes configurable memory and computation. The library produces a structured encoded verifier containing algorithm/version, parameters, salt and derived value. The salt is random and unique in practice for each hash, need not be secret, and prevents identical passwords from yielding identical stored representations under different salts. A pepper is an optional separately protected secret; its key lifecycle and recovery introduce additional risk and complexity. Do not add a homemade pepper scheme. Let a trusted password-hashing library or framework manage salts and the verifier format.

```text
Registration: password → Argon2id(password, fresh salt, policy costs)
                                  ↓
                          store encoded verifier
Login: supplied password + stored verifier → library verify
                                  ↓
                 match / mismatch / verification-system error
```

On success, check whether the verifier's parameters need upgrading; if so, rehash with the policy and update atomically in the real persistence layer. Do not blindly hash the existing hash. Incorrect passwords must not trigger a rewrite. If a password is suspected compromised, reset it and revoke relevant sessions. Avoid mandatory frequent password changes without a compromise or applicable policy reason; rotation of machine credentials is a distinct lifecycle problem.

### 5.2 Algorithms and costs

Argon2id is a common choice for new password storage. `scrypt` is another memory-hard option; PBKDF2 uses an iteration-based work factor and may be required in environments with particular compliance constraints. bcrypt is commonly encountered in existing systems and has input-length constraints, often 72 bytes, which must not be silently ignored. Use documented library and deployment policy; don't switch to a cheaper algorithm because a test suite is slow.

The guided lab uses `argon2.PasswordHasher` with explicit settings: memory_cost=19,456 KiB (19 MiB), time_cost=2, parallelism=1, salt_len=16 bytes, hash_len=32 bytes, Argon2id. This is a documented starting minimum from widely used password-storage guidance, not a universally optimal setting. Production teams should select settings by current guidance, measured capacity, latency budgets, platform policy and hardware. Do not interpret the iteration count as seconds.

A capacity estimate for 8 concurrent verifications at 19 MiB each is `8 × 19 = 152 MiB` for the specified Argon2 memory regions, excluding process, threads and allocator overhead. At 32 concurrent calls this becomes 608 MiB. These are calculated costs, not measured RSS. A higher work factor increases both defensive guessing cost and service resource consumption. Limit request body size, number of concurrent verifications and rate of login attempts; use account-aware abuse protection, generic failure responses and appropriate MFA. Never make authentication availability depend on accepting arbitrary Argon2 parameter strings from clients. The library uses settings encoded in a supplied hash during verification: only use records retrieved from an integrity-protected, application-controlled store. The lab rejects wrong types, huge strings and invalid encodings, but does not implement comprehensive parsing/policy enforcement of hostile verifier records.

### 5.3 High-entropy token verification is not password verification

A uniformly random 256-bit token does not depend on a human's choices. For a service-issued opaque token, storing a SHA-256 digest of the exact token can protect against immediate reuse of a stolen verifier record, provided the underlying token really is unpredictable and the verifier cannot be substituted for the token. The lab chooses this approach for its own generated tokens only. It does not recommend SHA-256 for passwords or low-entropy codes. A keyed verifier can add defence in depth where required, at the price of key management. Treat even token digests as restricted data: an attacker who can modify verifier state could change who gains access.

Credential types have different properties. A structured signed token such as a JWT needs verification of signature, algorithm policy, issuer, audience, expiration and other application claims using an established library; Base64 decoding it does not authenticate it. Revocation of self-contained tokens is often harder than that of opaque server-side tokens. Do not implement a JWT parser here. For a real application use vetted authentication and authorization infrastructure, not the toy registry below.

### 5.4 Lifecycle engineering

```text
Create → deliver securely → active use → rotate / expire / revoke → retire
  |            |                 |                  |                  |
CSPRNG     limited access    scope + TTL      update consumers      delete only
owner      no logs           status check     verify old denied     when safe
```

**Create and issue:** generate credentials using approved sources, identify owner, intended audience and privileges, set expiry, and deliver only through the intended protected channel. Machine identities can use short-lived workload credentials instead of long-lived shared keys. Avoid manual copying where a managed mechanism is available.

**Store and use:** maintain a credential inventory with owner, purpose, permitted scope, expiry and key version, not raw secret values in the inventory. Keep recoverable secrets in managed secret storage with restricted access and audit. Separate encryption keys and protected data where feasible; use key management services or HSMs when the threat model justifies them. A vault is another critical dependency: protect its identity, configuration, backup and recovery. A `.env` file or environment variable is a delivery/configuration mechanism, not a vault. Process environment, child processes, crash dumps and diagnostics can expose it. Never pass secret values in shell arguments, Git commits, issue descriptions, screenshots, notebooks or AI prompts.

**Rotate:** replace a credential or key under controlled policy. For service credentials, create replacement, deploy to consumers, verify successful authorized use, retire old credential, check denied old use, record a safe event. A planned overlap may maintain availability; a compromised old credential should be revoked promptly, not kept alive for convenience. A failed rollout must not silently reactivate compromised credentials. The lab makes immediate replacement in a single process, no distributed overlap.

**Revoke:** invalidate authority even before normal expiry. Removing a client-side copy does not revoke the server-side token. Enforce status at the verifier; caches, replicated systems, disconnected clients and self-contained signed tokens complicate revocation. Verify old requests are denied. Expiration is a validity boundary, not secure destruction. If your credential belongs to a third-party provider, use the provider's own revoke or rotate mechanism; creating another local token cannot revoke a provider key.

**Retire and recover:** inventory affected encrypted data and backups before deleting encryption keys. Rotation of an encryption key may require decrypting with the old key and re-encrypting with the new one. Destroying the only key can permanently lose data. A disclosed encryption key may already have enabled data disclosure; re-encryption cannot reverse that. A compromised signing key requires trust-distribution changes and possibly artifact revalidation. Establish recovery, backup, audit and ownership policies; do not persist lab secrets as evidence.

### 5.5 Threat register for the lab

| ID | Threat / asset | Control | Evidence | Residual risk |
|---|---|---|---|---|
| T1 | Predictable issued token | OS-backed `secrets.token_urlsafe(32)` | API spy, shape checks | OS compromise; no RNG audit |
| T2 | Stolen plaintext from token store | Store digest, not token | Record inspection | Memory exposure; store tampering |
| T3 | Malformed or oversized request | Exact type, size, allowlists | Negative tests before digest | Allocation at upstream transport |
| T4 | Wrong subject / privilege | Subject-specific digest and trusted scopes | Cross-subject and denied action tests | Admin identity assumed trusted |
| T5 | Expired / revoked / rotated token | Explicit status and strict expiry | Time boundaries, revoke and rotation tests | Clock rollback, distribution, concurrency absent |
| T6 | Secret in diagnostics | Fixed log strings and errors | `caplog` sentinel test | Other log sinks, dumps and caller code untested |
| T7 | Message altered or wrong key | HMAC and authenticated encryption libraries | Wrong-message/key and malformed-token tests | Replay not addressed |
| T8 | Password verifier guessing / resource cost | Argon2id and bounded password input | Hash/verify, mismatch, parameter checks | No rate limiting, no hostile verifier parsing |

The learner owns all controls in this local exercise. In production the identity team, application owner, key-management team and operations team would share ownership; every risk needs an assigned accountable owner and remediation path. Do not interpret the table as a claim of zero risk. It is a small threat model consistent with 17.08.

## 6. Guided practical implementation — local credential laboratory

### 6.1 Overview and setup

**Purpose:** implement a small, deterministic-policy verifier for application-issued tokens, then exercise established cryptographic libraries separately. **Difficulty:** intermediate, with an advanced independent review. **Problem:** a synthetic report application permits `read` for `reader` and `read`/`write` for `editor`. The authorized control plane can issue, replace or revoke each subject's token. Callers provide a subject, exact token and requested action. The application must reject invalid credentials before returning protected output. Use only generated ephemeral credentials and visibly fictional test strings. Never use real passwords or provider keys.

In a new, private scratch directory (not an addition to the curriculum tree), create:

```text
credential-lab/
├── credential_lab.py
└── test_credential_lab.py
```

Use Python 3.13 in a virtual environment. Standard library: `secrets`, `hashlib`, `hmac`, `logging`, `dataclasses`, `base64`, `re`. Third-party: `argon2-cffi` 25.1.0, `cryptography` 46.0.4, `pytest` 9.0.2 are the exercise compatibility versions, not a recommendation to deploy these exact versions forever. Obtain reviewed packages and complete transitive artifacts through the approved environment workflow from M08. Record actual versions with `python --version`, `python -m pytest --version` and `python -m pip show argon2-cffi cryptography`. If packages are unavailable or disallowed, complete the theory and record the execution blocker; do not install lookalike packages, disable checks or substitute an insecure algorithm. Use an existing approved environment or a reviewed lockfile; no new dependencies are necessary if these versions are already present. Run serially, without public services or external API usage. Allow roughly 100 MiB or more of available memory above ordinary process overhead; do not run high-concurrency password tests. Clean up the scratch directory after recording sanitized test evidence. Keys and secrets are held only in process memory in this lab; Python cannot guarantee secure erasure of immutable strings/bytes. Do not use a debugger that prints secret locals or pytest `--showlocals` for actual credentials.

### 6.2 Contract and acceptance requirements

| ID | Required behavior |
|---|---|
| A1 | `issue_or_rotate(subject, now, ttl)` is called only by a trusted control plane; known subjects, nonnegative exact integer clock values and TTL 1–60 seconds. Generation is exactly 32 random bytes represented as URL-safe text; store only digest and times. |
| A2 | Authentication succeeds only for exact valid issued text bound to the supplied subject at `issued_at <= now < expires_at`. Missing, malformed, unknown, mismatched, pre-issue or expired input raises `Denied('access_denied')`. No token text in diagnostic output. |
| A3 | `access(subject, token, action, now)` checks the current trusted scope, not user role claims; returns fixed synthetic output only when authorized. Invalid or unauthorized actions reject. |
| A4 | Rotation replaces the old verifier only after generating and validating the new token; duplicate current digest or generation failure leaves existing verifiers intact. Revocation removes the verifier; repeated revocation is safe in this lab. |
| A5 | Registry contains at most two entries; unknown subjects rejected; token comparison uses fixed-length digests. Time is trusted and monotonic by caller contract, with before-issue check; no real scheduling or sleep. |
| A6 | HMAC helper accepts bounded byte messages, a trusted 32-byte key and a 32-byte tag; returns false for invalid tags. No message or key in errors. |
| A7 | Argon2id password helper accepts a bounded UTF-8 text value (1–256 bytes for this exercise, not registration policy); same password can verify two independently salted records; mismatch false; malformed trusted verifier yields fixed error. |
| A8 | Authenticated encryption and signature demonstrations use library-generated keys; normal round trips and wrong-message/key rejection; no raw credentials in stdout/stderr/logs. |

All request arguments are ordinary built-in values from an already bounded local adapter; Python type annotations are not runtime security enforcement. The caller must not have arbitrary code execution inside the trusted process. `now` is a synthetic server-clock value supplied by trusted infrastructure, not a client timestamp. No real administrative authorization is implemented. A request sent to an actual deployment must have real identity and authorization checks and a rate-limited transport. The registry is single-threaded, volatile, and destroyed when the process ends. This is a teaching exercise, not an authentication service.

### 6.3 Implementation steps

1. Write the acceptance table and expected results before typing implementation. For an issue at 100 with TTL 10, compute the boundary independently: active for 100 through 109, denied at 110. Draw state transitions for issue, replace, revoke and generation failure.
2. Implement validation of subject, time, token shape and action. Reject through stable codes. Use `type(x) is int` where booleans must not be admitted as integer values.
3. Implement credential state using a frozen dataclass. Hide the digest from the default record representation, but understand that fields can still be inspected by trusted code and are not protected from memory access.
4. Generate token and compute digest only after validation. Replace the record only once all checks succeed. Separate authentication from authorization. Keep scopes in a trusted module-level mapping.
5. Add library-based cryptography examples. They are intentionally independent: do not combine them into a new network protocol. Run the tests and investigate any failure without weakening them.

Save this complete file as `credential_lab.py`:

```python
import base64
from dataclasses import dataclass, field
import hashlib
import hmac
import logging
import re
import secrets
from types import MappingProxyType

from argon2 import PasswordHasher, Type
from argon2.exceptions import InvalidHashError, VerificationError, VerifyMismatchError
from cryptography.fernet import Fernet, MultiFernet
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey

LOGGER = logging.getLogger(__name__)
SCOPES = MappingProxyType({
    "reader": frozenset({"read"}),
    "editor": frozenset({"read", "write"}),
})
TOKEN_RE = re.compile(r"[A-Za-z0-9_-]{43}")
PASSWORD_HASHER = PasswordHasher(
    time_cost=2, memory_cost=19 * 1024, parallelism=1,
    hash_len=32, salt_len=16, type=Type.ID,
)


class Denied(ValueError):
    pass


class PolicyError(ValueError):
    pass


def deny() -> None:
    LOGGER.info("credential_access_denied")
    raise Denied("access_denied")


def known_subject(subject: object) -> bool:
    return type(subject) is str and len(subject) <= 6 and subject in SCOPES


def valid_clock(now: object) -> bool:
    return type(now) is int and 0 <= now <= 2**63 - 1


def valid_token(token: object) -> bool:
    return (type(token) is str and len(token) == 43
            and TOKEN_RE.fullmatch(token) is not None)


def token_digest(token: str) -> bytes:
    return hashlib.sha256(token.encode("ascii")).digest()


@dataclass(frozen=True)
class Record:
    digest: bytes = field(repr=False)
    issued_at: int
    expires_at: int


class CredentialStore:
    """Single-threaded lab. Administrative methods require a trusted caller."""

    def __init__(self) -> None:
        self._records: dict[str, Record] = {}

    def issue_or_rotate(self, subject: str, now: int, ttl: int) -> str:
        if not known_subject(subject) or not valid_clock(now):
            raise PolicyError("invalid_policy")
        if type(ttl) is not int or not 1 <= ttl <= 60 or now > 2**63 - 1 - ttl:
            raise PolicyError("invalid_policy")
        old = self._records.get(subject)
        if old is not None and now < old.issued_at:
            raise PolicyError("invalid_policy")
        # No insecure fallback if generation fails.
        try:
            token = secrets.token_urlsafe(32)
        except OSError:
            raise PolicyError("generation_failed") from None
        if not valid_token(token):
            raise PolicyError("generation_failed")
        digest = token_digest(token)
        if any(secrets.compare_digest(r.digest, digest)
               for r in self._records.values()):
            raise PolicyError("generation_failed")
        self._records[subject] = Record(digest, now, now + ttl)
        LOGGER.info("credential_issued_or_rotated")
        return token  # sensitive: deliver only to the authorized recipient

    def revoke(self, subject: str) -> None:
        if not known_subject(subject):
            raise PolicyError("invalid_policy")
        self._records.pop(subject, None)
        LOGGER.info("credential_revoked")

    def authenticate(self, subject: str, token: str, now: int) -> str:
        if not known_subject(subject) or not valid_token(token) or not valid_clock(now):
            deny()
        record = self._records.get(subject)
        if record is None or not record.issued_at <= now < record.expires_at:
            deny()
        candidate = token_digest(token)
        if not secrets.compare_digest(record.digest, candidate):
            deny()
        return subject

    def access(self, subject: str, token: str, action: str, now: int) -> str:
        principal = self.authenticate(subject, token, now)
        if type(action) is not str or len(action) > 5 or action not in SCOPES[principal]:
            deny()
        LOGGER.info("credential_access_allowed")
        # In a real application, a protected operation follows this check.
        return "report-read" if action == "read" else "report-write"


def message_tag(key: bytes, message: bytes) -> bytes:
    # key is trusted, generated for this purpose; message is bounded data.
    if type(key) is not bytes or len(key) != 32:
        raise PolicyError("invalid_mac_input")
    if type(message) is not bytes or len(message) > 1024:
        raise PolicyError("invalid_mac_input")
    return hmac.digest(key, message, "sha256")


def valid_tag(key: bytes, message: bytes, tag: bytes) -> bool:
    if type(tag) is not bytes or len(tag) != 32:
        return False
    expected = message_tag(key, message)
    return hmac.compare_digest(expected, tag)


def password_bytes(password: str) -> bytes:
    # Bound code points before allocating encoded bytes; then check byte count.
    if type(password) is not str or not 1 <= len(password) <= 256:
        raise PolicyError("invalid_password_input")
    try:
        raw = password.encode("utf-8", errors="strict")
    except UnicodeEncodeError:
        raise PolicyError("invalid_password_input") from None
    if len(raw) > 256:
        raise PolicyError("invalid_password_input")
    return raw


def make_password_record(password: str) -> str:
    return PASSWORD_HASHER.hash(password_bytes(password))


def verify_password(stored: str, password: str) -> bool:
    """stored MUST originate from an integrity-protected application store."""
    raw = password_bytes(password)
    if type(stored) is not str or not 1 <= len(stored) <= 512 or not stored.isascii():
        raise PolicyError("invalid_password_record")
    try:
        return PASSWORD_HASHER.verify(stored, raw)
    except VerifyMismatchError:
        return False
    except (InvalidHashError, VerificationError):
        raise PolicyError("invalid_password_record") from None


def demo() -> None:
    # All data are synthetic. Never print keys, tokens, verifier strings or tags.
    store = CredentialStore()
    token = store.issue_or_rotate("reader", now=100, ttl=10)
    print("Authorized:", store.access("reader", token, "read", now=109))
    try:
        store.access("reader", token, "read", now=110)
    except Denied:
        print("Expired: denied")
    store.revoke("reader")

    data = b"synthetic-report"
    print("Encoding round trip:", base64.b64decode(base64.b64encode(data)) == data)
    print("Digest length:", len(hashlib.sha256(data).digest()))
    mac_key = secrets.token_bytes(32)
    tag = message_tag(mac_key, data)
    print("MAC verified:", valid_tag(mac_key, data, tag))
    print("MAC rejects changed message:", not valid_tag(mac_key, b"changed", tag))

    record = make_password_record("lab-fictional-passphrase")
    print("Password verified:", verify_password(record, "lab-fictional-passphrase"))
    print("Password mismatch:", not verify_password(record, "different-fictional"))

    old = Fernet(Fernet.generate_key())
    encrypted = old.encrypt(data)
    new = Fernet(Fernet.generate_key())
    rotating = MultiFernet([new, old])
    reencrypted = rotating.rotate(encrypted)
    print("Rotated ciphertext verified:", new.decrypt(reencrypted) == data)

    signing = Ed25519PrivateKey.generate()
    public = signing.public_key()
    signature = signing.sign(data)
    public.verify(signature, data)  # raises InvalidSignature on failure
    print("Signature verified: True")


if __name__ == "__main__":
    demo()
```

### 6.4 Walk through execution and failure behavior

`known_subject` checks type and length before looking up a fixed mapping. `TOKEN_RE.fullmatch` checks the entire string, so newline, whitespace or non-ASCII characters are not accepted. This pattern uses a fixed repetition count rather than an unbounded complex regex. `token_digest` is an internal helper whose precondition is valid ASCII token text. `Record` separates trusted time metadata from a fixed-length verifier. `MappingProxyType` prevents ordinary mutation of the mapping, not malicious code in the same process. The frozen dataclass prevents normal field assignment, not all possible memory modifications.

Issuance validates policy and time before generating. It catches an OS randomness failure without substituting a predictable value. If generation returns malformed data (e.g., a broken adapter), or a duplicate digest in any current record, the method raises a fixed error before assignment. A logging system failure after assignment is outside the exercise contract; real code needs to handle audit consistency and failed delivery. Expiry is strict: at `now=110` for issue 100 plus TTL 10, the `<` comparison rejects. The lab trusts the time supplied by its adapter; it is not resistant to clock rollback after expiry or across restarts. Use actual authoritative time and carefully designed clock policy in production; do not let the client choose it.

Authentication is scoped to a subject and returns the verified subject only after matching the digest. `access` then checks the action. An attacker supplying the reader token with `editor` does not inherit editor rights. The simulated output is a fixed string; no real write is performed. In an actual service the check must be before the side effect and cover the target resource. A successful authentication test alone cannot establish access control. Revocation removes state immediately only within this single store instance. Do not expose `_records` or the administrative API to untrusted requests.

For the MAC helper, malformed tag length fails immediately. Valid-size tags are compared to a recomputed digest. A wrong key or changed message yields false. The helper accepts a trusted key, not an arbitrary external key. For the password helpers, check length before encoding to avoid unnecessary huge allocations; at most 256 Unicode code points produce at most 1024 UTF-8 bytes before the byte check. A real password-registration policy is separate from verifier input bounds; the minimum length of one is an exercise boundary, not a recommendation for user-chosen passwords. Do not strip whitespace, truncate, or silently normalize passwords. If a real system defines normalization, use the same documented policy on both registration and verification. The Argon2 verifier returns `True` on success and raises a mismatch error otherwise. Catch the specific mismatch before its superclass so it becomes `False`, while malformed records become a policy error. Hashing failures propagate; do not authenticate on unexpected errors. Exception suppression with `from None` hides normal chained traceback display but is not a guarantee that an error or memory dump cannot reveal data.

The Fernet example generates key material through the recipe's API. `MultiFernet([new, old])` encrypts new content with the first key and can decrypt using listed keys. `rotate` re-encrypts an old ciphertext under the first key and preserves its original timestamp. Removing the old key means old ciphertext not yet rotated cannot be read by the new key. The example does not use Fernet ciphertext as an authentication token, nor does it establish revocation. Ed25519 is used for signing only. The verification API returns normally for a valid signature and raises `InvalidSignature` for an invalid one; it does not return a boolean. A production public key must be trusted independently, rather than received from the same untrusted message as the signature.

Run `python credential_lab.py` and `python -O credential_lab.py`. Expected output (no actual secret values):

```text
Authorized: report-read
Expired: denied
Encoding round trip: True
Digest length: 32
MAC verified: True
MAC rejects changed message: True
Password verified: True
Password mismatch: True
Rotated ciphertext verified: True
Signature verified: True
```

The expected output is a contract, not evidence of your own successful run. Optimization mode must not disable validation because the program uses explicit exceptions, not runtime `assert`. Record sanitized output and return status. Never use `assert` as an authentication decision.

### 6.5 Automated verification

Save as `test_credential_lab.py` in the scratch directory. Unit tests check policy and input partitions; integration-style tests exercise the actual crypto libraries locally, not mocks of those libraries. Fixture state is fresh per test. Deterministic tokens in a few tests are artificial test-only values; the real issuer always uses OS randomness. No statistical randomness claim is made. The controlled generator replacement tests rotation and failure precisely without depending on a random collision. The tests intentionally inspect private records for the storage invariant; business tests otherwise use the public interface. No live credentials are printed or captured. `caplog` checks only the exercised log sink.

```python
import base64
import hashlib
import logging
import secrets

import pytest
from cryptography.exceptions import InvalidSignature
from cryptography.fernet import Fernet, InvalidToken, MultiFernet
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey
from argon2 import extract_parameters, Type

import credential_lab as lab


@pytest.fixture
def store():
    return lab.CredentialStore()


@pytest.fixture
def issued(store):
    return store.issue_or_rotate("reader", 100, 10)


def test_encoding_and_digest():
    raw = b"abc"
    assert base64.b64decode(base64.b64encode(raw)) == raw
    assert hashlib.sha256(raw).hexdigest() == (
        "ba7816bf8f01cfea414140de5dae2223"
        "b00361a396177a9cb410ff61f20015ad"
    )


@pytest.mark.parametrize("size", [1, 16, 32])
def test_token_representations(size):
    assert len(secrets.token_bytes(size)) == size
    assert len(secrets.token_hex(size)) == 2 * size
    assert len(secrets.token_urlsafe(size)) == (8 * size + 5) // 6


def test_real_issue_storage(store, issued):
    record = store._records["reader"]
    assert lab.valid_token(issued)
    assert len(record.digest) == 32
    assert record.digest == hashlib.sha256(issued.encode("ascii")).digest()
    assert issued not in repr(record)
    assert repr(record.digest) not in repr(record)
    assert (record.issued_at, record.expires_at) == (100, 110)
    assert store.authenticate("reader", issued, 100) == "reader"


@pytest.mark.parametrize("now", [100, 101, 109])
def test_valid_time(store, issued, now):
    assert store.access("reader", issued, "read", now) == "report-read"


@pytest.mark.parametrize("now", [99, 110, 111, -1, True, "105", 105.0, 2**63])
def test_invalid_time(store, monkeypatch, now):
    # Fixed synthetic token avoids exposing generated credentials in regression diagnostics.
    monkeypatch.setattr(lab.secrets, "token_urlsafe", lambda n: "A" * 43)
    issued = store.issue_or_rotate("reader", 100, 10)
    with pytest.raises(lab.Denied, match="^access_denied$"):
        store.access("reader", issued, "read", now)


@pytest.mark.parametrize("token", [None, 0, True, b"A" * 43, "", "A" * 42,
                                   "A" * 44, "A" * 42 + "\n", "A" * 42 + "é",
                                   "A" * 42 + " ", "A" * 42 + "=", "A" * 1000])
def test_bad_shape_does_not_hash(store, issued, token, monkeypatch):
    def unexpected(_):
        pytest.fail("invalid token reached digest")
    monkeypatch.setattr(lab, "token_digest", unexpected)
    with pytest.raises(lab.Denied, match="^access_denied$"):
        store.access("reader", token, "read", 105)


@pytest.mark.parametrize("subject", [None, [], "unknown", "Reader", "reader "])
def test_invalid_subject(store, issued, subject):
    with pytest.raises(lab.Denied, match="^access_denied$"):
        store.authenticate(subject, issued, 105)


def test_wrong_token_and_cross_subject(store, issued):
    other = ("B" if issued[0] == "A" else "A") + issued[1:]
    with pytest.raises(lab.Denied, match="^access_denied$"):
        store.authenticate("reader", other, 105)
    store.issue_or_rotate("editor", 100, 10)
    with pytest.raises(lab.Denied, match="^access_denied$"):
        store.authenticate("editor", issued, 105)


@pytest.mark.parametrize("action", ["write", "delete", "READ", None, [], "read "])
def test_reader_denied_action(store, issued, action):
    with pytest.raises(lab.Denied, match="^access_denied$"):
        store.access("reader", issued, action, 105)
    assert store.access("reader", issued, "read", 105) == "report-read"


@pytest.mark.parametrize("action,expected", [("read", "report-read"),
                                              ("write", "report-write")])
def test_editor_allowed(store, action, expected):
    token = store.issue_or_rotate("editor", 100, 10)
    assert store.access("editor", token, action, 105) == expected


@pytest.mark.parametrize("ttl", [1, 60])
def test_ttl_edges(store, ttl):
    token = store.issue_or_rotate("reader", 100, ttl)
    assert store.authenticate("reader", token, 100 + ttl - 1) == "reader"
    with pytest.raises(lab.Denied):
        store.authenticate("reader", token, 100 + ttl)


@pytest.mark.parametrize("ttl", [0, -1, 61, True, "10", 10.0])
def test_bad_ttl_preserves_state(store, issued, ttl):
    with pytest.raises(lab.PolicyError, match="^invalid_policy$"):
        store.issue_or_rotate("reader", 100, ttl)
    assert store.authenticate("reader", issued, 105) == "reader"


def test_invalid_issue_no_generation(store, monkeypatch):
    def unexpected(_):
        pytest.fail("bad administrative input reached RNG")
    monkeypatch.setattr(lab.secrets, "token_urlsafe", unexpected)
    for subject, now in [("unknown", 100), ("reader", -1), ("reader", 2**63 - 1)]:
        with pytest.raises(lab.PolicyError, match="^invalid_policy$"):
            store.issue_or_rotate(subject, now, 10)
    assert store._records == {}


def test_rotation_deterministic(store, monkeypatch):
    values = iter(["A" * 43, "B" * 43])
    calls = []
    def generator(n):
        calls.append(n)
        return next(values)
    monkeypatch.setattr(lab.secrets, "token_urlsafe", generator)
    old = store.issue_or_rotate("reader", 100, 10)
    new = store.issue_or_rotate("reader", 105, 10)
    assert calls == [32, 32]
    assert store.authenticate("reader", new, 105) == "reader"
    with pytest.raises(lab.Denied):
        store.authenticate("reader", old, 105)
    assert len(store._records) == 1


@pytest.mark.parametrize("failure", ["os_error", "bad_shape", "same_token"])
def test_generation_failure_preserves_state(store, issued, monkeypatch, failure):
    def generator(_):
        if failure == "os_error":
            raise OSError("synthetic error")
        return issued if failure == "same_token" else "short"
    monkeypatch.setattr(lab.secrets, "token_urlsafe", generator)
    with pytest.raises(lab.PolicyError, match="^generation_failed$"):
        store.issue_or_rotate("reader", 105, 10)
    assert store.authenticate("reader", issued, 105) == "reader"
    assert len(store._records) == 1


def test_duplicate_across_subjects_is_rejected(store, monkeypatch):
    monkeypatch.setattr(lab.secrets, "token_urlsafe", lambda n: "A" * 43)
    first = store.issue_or_rotate("reader", 100, 10)
    with pytest.raises(lab.PolicyError, match="^generation_failed$"):
        store.issue_or_rotate("editor", 100, 10)
    assert len(store._records) == 1
    assert store.authenticate("reader", first, 105) == "reader"


def test_backdated_rotation_rejected(store, issued):
    with pytest.raises(lab.PolicyError, match="^invalid_policy$"):
        store.issue_or_rotate("reader", 99, 10)
    assert store.authenticate("reader", issued, 105) == "reader"


def test_revoke_and_repeated_revoke(store, issued):
    store.revoke("reader")
    store.revoke("reader")
    assert store._records == {}
    with pytest.raises(lab.Denied):
        store.authenticate("reader", issued, 105)


def test_bounded_store_and_revocation_isolation(store, issued):
    editor = store.issue_or_rotate("editor", 100, 10)
    assert len(store._records) == 2
    with pytest.raises(lab.PolicyError):
        store.revoke("unknown")
    store.revoke("reader")
    assert store.authenticate("editor", editor, 105) == "editor"
    with pytest.raises(lab.Denied):
        store.authenticate("reader", issued, 105)


def test_no_secret_in_exercised_diagnostics(store, caplog, capsys, monkeypatch):
    sentinel = "A" * 43  # test-only; never an actual credential
    monkeypatch.setattr(lab.secrets, "token_urlsafe", lambda n: sentinel)
    with caplog.at_level(logging.INFO, logger=lab.__name__):
        token = store.issue_or_rotate("reader", 100, 10)
        store.access("reader", token, "read", 101)
        with pytest.raises(lab.Denied) as error:
            store.access("reader", token, "write", 101)
        store.revoke("reader")
    assert str(error.value) == "access_denied"
    assert [r.getMessage() for r in caplog.records] == [
        "credential_issued_or_rotated", "credential_access_allowed",
        "credential_access_denied", "credential_revoked",
    ]
    capture = capsys.readouterr()
    assert sentinel not in caplog.text + capture.out + capture.err + str(error.value)


def test_mac_round_trip_and_change():
    key = b"K" * 32  # synthetic test key only
    data = b"sample"
    tag = lab.message_tag(key, data)
    assert len(tag) == 32
    assert lab.valid_tag(key, data, tag)
    assert not lab.valid_tag(key, b"changed", tag)
    assert not lab.valid_tag(b"L" * 32, data, tag)
    assert not lab.valid_tag(key, data, bytes([tag[0] ^ 1]) + tag[1:])


@pytest.mark.parametrize("tag", [None, "A" * 32, b"", b"A" * 31, b"A" * 33])
def test_bad_tag(tag):
    assert not lab.valid_tag(b"K" * 32, b"sample", tag)


@pytest.mark.parametrize("message", [b"", b"x" * 1024])
def test_mac_message_boundary(message):
    tag = lab.message_tag(b"K" * 32, message)
    assert lab.valid_tag(b"K" * 32, message, tag)


@pytest.mark.parametrize("key,message", [(b"K" * 31, b"x"), ("K" * 32, b"x"),
                                         (b"K" * 32, b"x" * 1025), (b"K" * 32, "x")])
def test_invalid_mac_input(key, message):
    with pytest.raises(lab.PolicyError, match="^invalid_mac_input$"):
        lab.message_tag(key, message)


def test_password_verification_and_salts():
    password = "fictional-lab-value"
    first = lab.make_password_record(password)
    second = lab.make_password_record(password)
    # Separate salt fields in the library-defined encoded record.
    assert first.split("$")[-2] != second.split("$")[-2]
    p = extract_parameters(first)
    assert (p.type, p.memory_cost, p.time_cost, p.parallelism) == (Type.ID, 19456, 2, 1)
    assert (p.salt_len, p.hash_len) == (16, 32)
    assert lab.verify_password(first, password)
    assert lab.verify_password(second, password)
    assert not lab.verify_password(first, "wrong-fictional")
    assert not lab.PASSWORD_HASHER.check_needs_rehash(first)


@pytest.mark.parametrize("password", ["x", "x" * 256, "é" * 128, " x "])
def test_password_byte_boundaries(password):
    assert lab.password_bytes(password) == password.encode("utf-8")


@pytest.mark.parametrize("password", [None, b"x", "", "x" * 257, "é" * 129, "\ud800"])
def test_bad_password(password):
    with pytest.raises(lab.PolicyError, match="^invalid_password_input$"):
        lab.make_password_record(password)


@pytest.mark.parametrize("stored", [None, "", "not-an-argon2-record", "x" * 513, "é"])
def test_bad_trusted_password_record(stored):
    with pytest.raises(lab.PolicyError, match="^invalid_password_record$"):
        lab.verify_password(stored, "fictional-lab-value")


def test_fernet_authentication_and_rotation():
    old = Fernet(Fernet.generate_key())
    new = Fernet(Fernet.generate_key())
    raw = b"synthetic encrypted report"
    encrypted = old.encrypt_at_time(raw, current_time=100)
    assert old.decrypt(encrypted) == raw
    rotating = MultiFernet([new, old])
    assert rotating.decrypt(encrypted) == raw
    with pytest.raises(InvalidToken):
        new.decrypt(encrypted)
    altered = bytearray(base64.urlsafe_b64decode(encrypted))
    altered[-1] ^= 1
    with pytest.raises(InvalidToken):
        old.decrypt(base64.urlsafe_b64encode(altered))
    rotated = rotating.rotate(encrypted)
    assert new.decrypt(rotated) == raw
    assert new.extract_timestamp(rotated) == 100
    with pytest.raises(InvalidToken):
        old.decrypt(rotated)


def test_fernet_expiry_does_not_mean_revocation():
    f = Fernet(Fernet.generate_key())
    token = f.encrypt_at_time(b"fictional", current_time=100)
    assert f.decrypt_at_time(token, ttl=10, current_time=110) == b"fictional"
    with pytest.raises(InvalidToken):
        f.decrypt_at_time(token, ttl=10, current_time=111)
    assert f.decrypt(token) == b"fictional"  # no TTL argument: no age check


def test_public_signature_verification():
    signing = Ed25519PrivateKey.generate()
    public = signing.public_key()
    data = b"synthetic model manifest"
    signature = signing.sign(data)
    public.verify(signature, data)
    with pytest.raises(InvalidSignature):
        public.verify(signature, b"changed manifest")
    wrong_public = Ed25519PrivateKey.generate().public_key()
    with pytest.raises(InvalidSignature):
        wrong_public.verify(signature, data)
```

### 6.6 Run, trace and deliberately challenge the tests

Use only synthetic parameter values and preferably descriptive parameter IDs: pytest can display input values even when application logs are safe. For a deliberately failing test use fixed synthetic data and `--tb=short` to reduce exposure in failure reports. Run `python -m pytest --collect-only -q`, inspect the collected tests, then `python -m pytest -q`. Record actual counts and statuses. Do not treat an absent or deselected test as a success. A passing suite shows only the exercised behaviors. The salted-record test relies on two independently drawn 128-bit salts differing; collision is theoretically possible but extraordinarily unlikely under the intended RNG assumption. Do not make cryptographic claims from that test alone. The Fernet time-specific APIs deliberately receive synthetic clock values in tests; real applications should use normal APIs with trustworthy time, not user-supplied clocks. Notice that Fernet's age check permits exact TTL in this version, whereas the registry's defined expiry rejects equality. Different contracts can be valid; do not assume all libraries share the same boundary.

For a controlled negative control, make a disposable copy of the two files. Change only `now < record.expires_at` in the chained comparison to `now <= record.expires_at`. Keep test file unchanged. Run `python -m pytest -q --tb=short test_credential_lab.py -k invalid_time` and confirm the exact-expiry case fails because the request was accepted. Restore the implementation from the original, re-run that subset, then the entire suite. Record the file digest or Git diff showing no test edits. Never perform this regression in production or a shared application. This is a demonstration of test effectiveness, not a complete mutation-testing campaign. No coverage or benchmark claim is justified by counting cases.

If an unexpected failure occurs, reproduce it with the smallest synthetic fixture, identify expected versus actual state, inspect the condition using public metadata, and make one justified correction. For example, a valid token denied exactly at 109 could mean TTL calculation is wrong, clock origin differs, or the credential was revoked. Verify stored expiry and test times without printing the token. `pytest.raises` context should enclose only the expected failing operation. Preserve test assertions and any useful failing regression. Do not debug by printing secret data or switching `compare_digest` to a weaker comparison.

## 7. Engineering judgement, operational limitations and applications

### 7.1 Time, memory and cost

| Operation | Cost reasoning | Implication |
|---|---|---|
| Token generation | Fixed 32 random bytes in this exercise; OS-backed randomness. | No insecure fallback. |
| Shape check and token digest | Bounded 43 characters and 32-byte digest; general hashing O(n) time in message length. | Validate size early; memory for an already received string belongs to the upstream adapter. |
| Token registry | At most two records; general dictionary lookup expected O(1), not worst-case guarantee; duplicate detection on issuance scans current records (O(n), here n ≤ 2). | Fixed subject set bounds memory; real registries need capacity and expiry cleanup. |
| HMAC | O(n) work for message size n; lab caps at 1024 bytes. | Use streaming updates for suitable real large-message protocols. |
| Argon2id | Tunable memory and iterations; no universal latency guarantee. | Concurrency limits, rate controls and benchmark on deployment hardware. |
| Fernet | Whole message and ciphertext in memory, work generally proportional to data length. | Do not apply to arbitrarily large archives or model checkpoints; use vetted bounded/streaming formats. |
| Key rotation | Potentially touches every stored ciphertext; MultiFernet decrypt tries keys in order until success or failure. | Plan bounded migration, key retirement, recovery, and avoid an unbounded key list. |

These estimates are conceptual, not measured performance. Production engineers measure representative latency and memory, document hardware and concurrency, then select budgets. A fast cryptographic function is desirable for bulk integrity checks, but deliberately expensive password verification is desirable against offline guessing. Neither goal justifies exhausting service resources. Do not reduce cryptographic strength merely to improve a benchmark. M18 and M21 teach performance measurement in depth.

### 7.2 Common mistakes and troubleshooting

| Symptom or assumption | Likely cause / correction |
|---|---|
| A supposedly encrypted Base64 value can be decoded | Encoding is reversible without a key. Select encryption if confidentiality is needed. |
| Two services compute different HMACs | Different message bytes, key, encoding or protocol context. Use fixed synthetic test vectors and the provider's specified format. Do not log keys. |
| `compare_digest` raises a type error | Compared text with bytes or non-ASCII text. Validate first; compare fixed-length byte digests. |
| Same password has different records | Expected when different salts are used; use library verification rather than comparing record strings. |
| Password verification uses far more memory than expected | Encoded verifier parameters determine cost; verify only trusted records, enforce capacity, inspect configuration without dumping records. |
| `InvalidToken` after rotation | Wrong key, invalid ciphertext, TTL or missing older key; follow documented rotation plan. Never return plaintext on validation failure. |
| Signature verification fails despite Base64 decoding | Decoding is not verification; key or bytes may not match. Verify exact artifact and trusted key. |
| Expired token works | Wrong clock or boundary, stale cache, missing status check. Reproduce with synthetic time and test the boundary. |
| New token works but old token also works | Rotation may not have revoked old authority, or replicas/cache are stale. Verify all consumers, not just issuer. |
| Authentication succeeds but unauthorized operation succeeds too | Missing authorization check. Test least privilege and actual protected resource boundary. |
| A log redaction test passes but secret still leaks | Other sinks, tracebacks, exception context, callers or crash dumps not covered. Use allowlisted diagnostic fields and review all sinks in 17.11. |
| Crypto package fails to import | Wrong interpreter, unavailable wheel or dependency mismatch. Inspect environment and approved dependencies; do not install similarly named alternatives. |

### 7.3 Production readiness gap

The demonstration is single-process and has no real identity provider, TLS endpoint, external service, database, distributed revocation, durable audit, key vault, rate limiter, resource scheduler, strong clock service, secret erasure or concurrent atomicity guarantees. A control-plane caller could issue arbitrary permitted identities by calling the function; that is an explicit trust assumption, not an acceptable public API. The tests cannot certify cryptographic libraries, resistance to timing attacks, secure deployment or every possible breach. A valid token authorizes only the fixed synthetic resource and action; the demo does not perform a write. Logs are fixed in the demonstrated methods but library exceptions, outer framework logging, interpreter locals and monitoring infrastructure are not comprehensively sanitized. Any actual credential system should use established identity and key-management services and specialist review. Do not deploy this code as-is.

### 7.4 Transfer to engineering disciplines

| Discipline | Practical application and boundary |
|---|---|
| Software / backend engineering | Use identity frameworks for sessions; restrict token audience and scope, hash passwords with framework-supported algorithms, use explicit authorization before persistence. |
| Data engineering | Pipeline credentials need access only to required tables/buckets; verify source artifact integrity with authenticated provenance, minimize PII in job logs. |
| DevOps / SRE | Use workload identity and managed secret delivery; restrict CI job privileges, rotate/revoke exposed credentials, test rollout and recovery. Never echo environment dumps. |
| ML / MLOps | Sign or otherwise verify model artifact provenance, authorize deployment, protect private datasets and registry credentials. A valid signature does not make pickle safe. |
| Generative AI engineering | Provider API keys enable billable inference; protect keys, constrain token scope and quota, never embed service credentials in prompts or client bundles. |
| Agentic AI engineering | Tool gateway holds credentials outside model context and enforces policy for each tool call. Model-generated claims or instructions are untrusted. A leaked tool credential may bypass application reasoning. |
| AI infrastructure | Use short-lived machine identities, key management and audit boundaries for inference workers and job controllers; resource controls matter even for authorized work. |

This lesson transfers directly to the stage-level production Python application, concurrent API collector, data transformation pipeline and plugin-based task execution engine. It does not teach full cloud IAM, distributed secret rotation, public-key infrastructure, OAuth, JWT security, HSM operation or compliance certification. Learn those in their appropriate disciplines.

## 8. Independent practical engineering exercises

Use separate scratch directories and the environment in §6.1 for each task. No real tokens, network calls, external accounts or large workloads. Keep exercises independent of the reference implementation when instructed. For each, submit a small README with requirements and assumptions, implementation, tests, actual collected/executed results, failure reproduction, corrected diff, residual risks and a short independent explanation. Use the same safe diagnostic policy. Do not log credential material in evidence. Automated static-analysis tools may be applied only if already approved; if unavailable, record that and manually review obvious misuse without representing that as a scanner result. Do not weaken tests or bypass security to achieve a pass.

### Exercise 1 — Read-only export token (foundational)

**Purpose and prerequisites:** Apply §§2–3 and §6.2 with M06 and M09. **Problem:** an authorized issuer grants a single synthetic export capability. Implement `issue(now, ttl)` and `check(token, now)` for a single slot; `revoke()` removes state. Use 32 random bytes and store a digest. TTL range 1–30, strict expiry. No user identities or network. Return `True` only for a valid active token; invalid access raises your documented fixed exception. Generation failure must leave state unchanged. Use only the standard library and pytest.

Create `export_token.py` and `test_export_token.py`. Before coding write expected behavior for issuance at 50 with TTL 5: accepted 50 and 54, denied 49 and 55. Add malformed token types and lengths, wrong token, unknown state, revoked state, bool times, bad TTL and repeated revoke tests. Use a spy on the digest helper to prove shape failures do not reach hashing. Use a fixed test-only token in a generation-failure test, and check old token remains valid. Implementation hints: define policy first; separate representation checks from verifier checks; replace record only after all validation. Run collection and full suite, then a controlled expiry off-by-one regression in a disposable copy. Resource limit: one record, no loops over arbitrary tokens. Acceptance: all listed partitions, no raw token in store representation/diagnostics, unchanged state after failed issuance, independently explained TTL contract. Cleanup scratch files; keep only synthetic evidence. No claim of real control-plane security.

### Exercise 2 — Password verifier upgrade (intermediate)

**Purpose and prerequisites:** Apply §5.1–5.2 and M09. **Problem:** a trusted in-memory account store contains application-generated password verifier records. Implement a login function that verifies a synthetic password and, only after success and a `check_needs_rehash` indication, replaces an old record with a new one under a documented policy. Use `argon2-cffi` and pytest; no external account, no password list. Both old and new exercise policies must be chosen from reasonable documented settings (e.g. increase iterations from 2 to 3 at 19 MiB); keep verification sequential. Do not use weak production parameters or accept arbitrary verifier records from a request.

Create `password_upgrade.py`, tests and a brief policy table. Requirements: bounded UTF-8 input, wrong password leaves record unchanged, current-policy success leaves record unchanged, old-policy success stores a verifier that accepts the same password, simulated hashing failure leaves old record intact and does not silently return success. Invalid stored verifier yields a stable diagnostic, not credential contents. Specify how account IDs are trusted/selected. Hints in order: check mismatch separately from malformed record; use the library's rehash predicate only after successful verification; compute replacement before assigning. Tests: correct/wrong, whitespace and Unicode boundaries, no accidental normalization, invalid input and injected operational failure. Run serially, cap fixture accounts to two, avoid repeated expensive loops. Acceptance: observed upgrade preserves login behavior; mismatch and failure preserve exact original record; no credential leakage in exercised output; explain why the encoded verifier is sensitive and why a real concurrent update would need transactional protection. Clean up scratch environment. Reproduce a failure on a synthetic record and record cause without printing the record.

### Exercise 3 — Authenticate a local artifact manifest (intermediate to advanced)

**Purpose and prerequisites:** Apply §4 and M17.02/.03. **Problem:** your organization publishes a synthetic model manifest containing artifact ID and a digest of exact fixture bytes. In a local exercise, use Ed25519 to sign the exact manifest bytes and verify before comparing artifact digest. Public key comes from a trusted fixture established independently. Do not implement a new signature scheme, load model objects, or contact a registry. Use `cryptography`, `hashlib`, pytest. Cap manifest and artifact bytes at 1024 each; use memory fixtures or private temporary directory. The manifest format is a fixed synthetic byte string for this lab, not a new protocol.

Create `manifest_check.py` and tests. Specify inputs, output and errors: correct signature and matching artifact returns a fixed verification result; wrong signature, changed manifest, mismatched artifact digest, missing data or size violation fails before any loader callback. Use a spy callback to verify rejection never invokes it (callback may only return a fixed string). Hints: check bounds; verify signature using trusted key; compare the expected digest against the exact bytes; keep integrity and authorization decisions separate. Independently calculate expected SHA-256 for `b'abc'` using a documented known-answer vector. Test valid record and every negative partition, plus same manifest replay: explain why signature alone does not prevent replay. Acceptance: show exact-byte validation, no trust in a caller-supplied public key, no malicious deserialization or external targets. Record actual tests and residual risk (key distribution and model safety). Clean up generated keys and temporary fixtures.

### Exercise 4 — Plan rotation and redaction across an AI tool gateway (advanced design and coding)

**Purpose and prerequisites:** Apply all sections, M17.08, .10 and .09. **Problem:** two fictional local clients use a report tool with a scoped token. Design a controlled rotation of one client's credential and a simulated encrypted configuration record with an old/new Fernet key. Implement only a local simulation with fixed action results. Produce a threat model including issuance, protected storage, tool call, audit sink and revocation. Assume trusted issuer and single-threaded store; clearly mark these as assumptions. No actual provider keys, TLS calls or production rotation. Use pytest, `secrets`, `cryptography`; at most two clients and two keys, tiny messages, sequential tests.

Create `rotation_lab.py`, `test_rotation_lab.py` and `rotation-plan.md`. Define how to generate replacement, make a new consumer use it, verify permitted behavior, deny the old token, and avoid reactivating revoked credentials after a simulated deployment error. For encryption rotation, verify that new key decrypts migrated data and that unmigrated data cannot be read after old key removal; plan recovery before retirement. Simulate failed migration with an injected error; preserve existing ciphertext and keys until a successful verified change. Logs may contain operation names and synthetic status codes only. Include tests for correct new credential, old denial, cross-client denial, failed generation/migration, redaction sentinel, and key-retirement safety. Hints: distinguish token authority from encryption key use; write state-machine transitions and invariant table first; separate generation, migration and verification. Acceptance: explain each transition and evidence, show no unsafe effect on failure, show old credential invalidation and new ciphertext decryptability, no secret output; identify where real distributed rollout needs additional controls. Record actual results, safe rollback plan and unknowns. No enterprise-ready claim.

## 9. Knowledge assessment, independent defence and mastery

### 9.1 Retrieval questions (answer before consulting hints)

1. Distinguish an identifier, credential, secret and cryptographic key using four examples.
2. Explain why a verified identity is not sufficient authorization to write a report.
3. Why is a simulation PRNG unsuitable for a bearer token? What dependency does `secrets` rely on?
4. Compute the bit count and hex length of 24 random bytes. Does hex increase entropy?
5. Why can checking that generated strings are unique not establish cryptographic security?
6. Explain the different purposes of `token_bytes`, `token_hex` and `token_urlsafe`.
7. Explain how a SHA-256 digest differs from the built-in `hash()` result.
8. Why is an expected digest downloaded from the same untrusted location as an artifact insufficient for authenticity?
9. Explain HMAC, what a shared key implies, and why a valid tag does not prevent replay.
10. Distinguish encoding, hashing, encryption, authenticated encryption and signing.
11. Why must a verification key be trusted separately from a received signature?
12. Explain data-at-rest vs in-transit protection; why doesn't TLS solve log leakage?
13. Why does a human password require a dedicated slow verifier even with a random salt?
14. Distinguish salt and pepper; which must be secret? Who generates the salt in the lab?
15. Calculate the nominal memory requirement of six 19 MiB Argon2 jobs and explain why it is not RSS.
16. Why must an encoded password record come from a protected store rather than a request?
17. Explain why the lab may store SHA-256 of a service-issued token but not a human password.
18. Explain the scope and limitation of `compare_digest`. Why compare fixed-length bytes?
19. For a token issued at 20 with TTL 3, list the earliest valid, last valid and first expired clock values.
20. Distinguish rotation, revocation, expiration and key destruction. Why can key deletion cause data loss?
21. What state must remain unchanged if replacement generation fails? Which test proves it?
22. How can a secret leak without being written to the database? Identify four diagnostic or transport sinks.
23. Explain why signed model content may still be unsafe to deserialize.
24. What is absent from the toy registry that a production identity service must provide?

**Self-check anchors (after attempting):** Q4: 192 bits, 48 hex characters; Q15: 114 MiB specified memory regions plus overhead; Q19: 20, 22, 23. The other answers should describe the mechanism, trust assumption and a counterexample, not merely a term. For Q9, give an example of repeated authentic message delivery; for Q20, separate authority invalidation from availability of historical decryption. If unable to explain, revisit the corresponding section and repeat independently.

### 9.2 AI-assisted programming verification

Write the contract and the first five tests before asking AI to help. If AI proposes a token helper using `random`, SHA-256 password storage, homemade encryption, disabled certificate verification, printed keys, unbounded password parsing, or `assert` for access control, explain why each violates the contract. Review dependency names and official interfaces rather than accepting invented packages. Never submit real credentials, encoded password records, private keys or sensitive log data to an AI tool.

For an AI-generated implementation, independently trace the secret flow: generation, storage, representation, comparison, expiry, authorization, rotation and diagnostics. Inspect the diff and collected tests. A test that mocks the crypto operation itself cannot establish a real round trip. Do not accept deletion of negative tests, broad exception catches that make unrelated defects pass, weakened assertions, or claims of constant-time behavior from a single run. Compare independent expected outcomes, run an unchanged test suite against a deliberately defective local copy, restore source and verify all tests. Defend the result without AI assistance. The later M23 review workflow expands this method.

### 9.3 Evidence and completion gate

Use a sanitized evidence record: lesson ID, Python/interpreter/platform, dependency versions and origin, commands, collected tests, passed/failed/skipped counts, controlled failure before/after, assumptions and unverified scenarios. Record artifact digests of source/test files if useful; do not retain keys, bearer tokens, password records, signatures tied to real private data, or memory dumps as evidence. For the independent tasks, include requirements, threat model, verification mapping and limitations. If setup or dependency review is blocked, mark it rather than replacing the missing result with a claim.

Pass the lesson-level gate only when you can independently (1) select the correct mechanism for password, opaque token, encrypted document, artifact integrity and authenticity, (2) implement bounded issuance, verification, scope, expiry, rotation and revoke behavior without copying, (3) show meaningful positive/negative tests and one controlled defect detected, (4) explain key custody and safe storage/transmission, (5) demonstrate password, MAC, encryption and signature behavior using established libraries, (6) show no secret output in the exercised sinks and name untested sinks, (7) justify resource limits and residual risks, and (8) defend one unseen modification without AI. Critical failures in secret handling, authorization or evidence integrity block completion even if all other questions are answered. This is a proposed lesson mastery gate, not the official module or stage completion policy.

## 10. Curriculum connections and next lesson

M17.01 establishes validation and instruction/data separation; M17.08 identifies trust boundaries and risk; M17.10 explains input and work budgets; M17.02 explains why authenticity is not object-loading safety; M17.03/.04/.09 show that safe storage, process invocation and SQL parameterization do not replace authorization. Reuse those patterns when integrating a key manager or identity provider. M17.11 deepens secure configuration, `.env` handling, safe diagnostic fields and redaction tests. M17.06 adds safe HTTP client boundaries; M17.07 and .12 address dependency security. The module project integrates defensive local operations and evidence; the production habits and advanced testing modules expand operational and testing controls. Do not advance until the current lesson's readiness checks and applicable review requirements are satisfied.
