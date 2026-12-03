# 06 — Hashing, Checksums, Encryption and Digital Signatures

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C04-Networking, Security and Reliability/`  
**Module:** `14-Computer-Security-Privacy-and-Reliability/`  
**Lesson:** 06 of 12 — Theoretical foundation with safe lesson-level practice

## 1. Introduction and learning objectives

Suppose you receive a file containing a trained machine learning model. Before loading it, you may want to answer several different questions:

- Did the file change during transmission or storage?
- Is the file exactly the version that the publisher intended to distribute?
- Can an unauthorized person read the model or its associated private data?
- Can I establish which trusted signing key authorized this particular release?
- If I am protecting user passwords, how can I verify them without keeping a normally recoverable copy?

These questions concern different security objectives. A single mechanism cannot answer all of them. A checksum can help detect accidental errors. A cryptographic hash can help check content integrity against a trusted reference. Encryption can protect confidentiality. A digital signature can associate a message with a signing key and provide integrity verification. A password-specific key derivation function can make offline password guessing more expensive.

In the earlier lessons, you studied confidentiality, integrity and availability (CIA), authentication, authorization, least privilege and secret protection. This lesson explains several mechanisms that support those objectives and clarifies the assumptions that make them useful. It develops cryptographic literacy rather than cryptographic implementation expertise.

### 1.1 Prerequisites and readiness

| Earlier learning | Knowledge to recall |
|---|---|
| Module 02 — Number systems and representation | A byte contains eight bits; a hexadecimal digit represents four bits. |
| Module 06 — Storage devices and data persistence | Files are stored as bytes; copies and storage failures can affect those bytes. |
| Module 10 — Filesystems | File contents are distinct from a filename, path, permissions and other metadata. |
| Module 13 — Computer networking | Clients and servers exchange bytes; TLS provides security for connections under defined trust assumptions. |
| Lessons 01–03 of this module | CIA, trust boundaries, identity, authentication, authorization and permissions. |
| Lessons 04–05 of this module | Password verifiers, protected vaults, secrets, credentials and their lifecycle. |

Module 11 terminal literacy is useful for the optional command examples but is not required. You do not need prior Python programming experience; the optional script uses a small, self-contained standard-library example.

Before starting, answer these questions aloud:

1. How many bits are in four bytes?
2. Can a file contain exactly the same bytes after it is renamed?
3. Is a successfully authenticated account necessarily authorized to delete a file?
4. Why should a private credential not appear in a diagnostic log?
5. Which CIA property is affected when someone secretly modifies a dataset?

Expected answers: 32 bits; yes; no; it could enable unauthorized use or disclose sensitive data; integrity. Revisit the relevant earlier lesson if you cannot explain an answer.

### 1.2 Learning objectives

By the end of this lesson, you should be able to:

- Explain how bytes, checksums and cryptographic digests relate to integrity checking.
- Calculate a simple illustrative checksum and recognize a collision in it.
- Explain fixed-length SHA-256 outputs, determinism, preimage resistance, second-preimage resistance and collision resistance at an intuitive level.
- Compare an artifact's digest with a trustworthy expected digest and interpret both matching and mismatching results correctly.
- Distinguish plaintext, ciphertext, symmetric keys, public keys, private keys and the purposes of encryption and decryption.
- Explain why authenticated encryption is preferable to confidentiality-only encryption for ordinary application data when supported by the relevant design.
- Trace digital signature generation and verification, including the requirement for a trusted verification key.
- Explain why a fast, unsalted SHA-256 digest is not an appropriate password verifier.
- Select mechanisms for realistic engineering requirements without inventing a cryptographic algorithm or overclaiming what was verified.

### 1.3 Scope and safety contract

Use only invented text, newly created disposable files and fictional publisher/key identities. Do not hash or disclose real passwords, tokens, recovery keys, private datasets, customer records or unrelated files. Do not install software, elevate privileges, change security settings, generate operational keys, download untrusted artifacts or contact external services for this lesson. Never load an unknown model to check whether it is authentic. The optional fixture operates inside a new temporary directory and uses only already installed Python libraries. The paper alternative needs no computer. Disk-encryption activation, key management infrastructure, TLS implementation, mathematical cryptanalysis and implementation of cryptographic primitives are outside this lesson.

## 2. Data representation, integrity and security objectives

### 2.1 What a file-integrity check actually examines

A file is a sequence of bytes. A hashing program normally reads that sequence and calculates a digest. It does not automatically incorporate the filename, owner, permissions, modification time or surrounding directory. Those properties are included only if the particular format or procedure explicitly represents them in the data being protected.

```text
Filename and metadata (separate properties)
    sample.txt, owner, modified time, permissions
                        |
                        | file lookup
                        v
                  File contents
                 61 62 63 (hex)
                        |
                        v
              Digest calculation
                        |
                        v
                  Digest value
```

For example, the ASCII text `abc` consists of the three bytes `61 62 63` in hexadecimal. A file containing those bytes followed by a line-feed byte (`0a`) contains four bytes, even if a text editor makes the two files look almost identical. A program that changes line endings, text encoding or whitespace may change the bytes without changing the apparent meaning.

| Change | Does the content digest normally change? |
|---|---|
| Rename a file without changing its contents | No. |
| Copy the same bytes to another folder | No. |
| Modify a byte | Normally yes for a secure cryptographic hash; not a mathematical guarantee. |
| Add a newline | Normally yes. |
| Change only filesystem permissions | No, for a content-only digest. |
| Rewrite text using a different encoding | Normally yes if the byte sequence changes. |

A digest measures bytes, not semantic equivalence, authorization or business correctness. Two valid JSON documents may express the same data with different whitespace and therefore different digests. Conversely, matching bytes do not establish that a model is accurate, safe or appropriate for a particular use.

### 2.2 Separate the questions before choosing a mechanism

| Objective | Engineering question | Typical mechanism |
|---|---|---|
| Accidental-error detection | Did the transmission or storage operation introduce an error? | An appropriate checksum or CRC. |
| Content integrity | Do these bytes match a trusted reference? | Cryptographic digest comparison. |
| Confidentiality | Can someone without the required authority read these bytes? | Appropriate encryption and key protection. |
| Message authenticity and integrity | Does the message verify under the expected cryptographic key? | Digital signature, or a shared-key authentication mechanism where appropriate. |
| Password verification | Does the supplied password correspond to the stored verifier? | Salted password-specific hashing/KDF. |
| Availability | Can the system still access the needed data when required? | Redundancy, backups and tested recovery; cryptography alone does not provide this. |

Integrity means protection against inappropriate modification or destruction, not just equality to a previously observed copy. Comparing a digest can provide evidence of equality to a particular reference, but it cannot decide whether an intended change is legitimate. That requires policy, version information, authority and context.

## 3. Checksums and accidental-error detection

### 3.1 What is a checksum?

A checksum is a value computed from data and used to check for certain errors or changes. The word is broad: a cryptographic hash can also be used as a checksum. In this lesson, *ordinary checksum* refers to a non-cryptographic error-detection mechanism, such as CRC-32, while *cryptographic digest* refers to the output of a cryptographic hash function.

When data is stored or transmitted, a sender or storage system may compute a checksum. The receiving system computes the same type of checksum and compares the two results.

```text
Original data ----> Checksum function ----> Expected checksum
      |
      | copy or transmission
      v
Received data ----> Checksum function ----> Observed checksum
                                                 |
                         Expected checksum ------+
                                                 v
                                        Compare results
```

A mismatch signals that the supplied values do not agree. Possible causes include corrupted data, different input bytes, different algorithms, incorrect expected values or an implementation mistake. A match means only that the selected check did not detect a discrepancy. It is not a proof that no possible error occurred.

### 3.2 Worked arithmetic example — a teaching checksum

Consider a simplified, deliberately weak checksum that sums byte values and keeps the remainder after division by 256:

`checksum = (byte1 + byte2 + ... + byteN) mod 256`

`mod 256` means take the remainder after dividing by 256, producing a value from 0 through 255. This is a mathematical teaching example, not a recommended production mechanism.

Original bytes in decimal: `100, 150, 20`.

1. Sum: `100 + 150 + 20 = 270`.
2. Divide by 256: `270 = 1 × 256 + 14`.
3. Checksum: `14` (hexadecimal `0e`).

If the final byte changes from 20 to 21:

`100 + 150 + 21 = 271`, and `271 mod 256 = 15`.

The mismatch (14 versus 15) detects this particular change.

Now suppose the first byte changes from 100 to 101 and the second from 150 to 149:

`101 + 149 + 20 = 270`, and `270 mod 256 = 14`.

The data is different, but the checksum remains identical. Two different inputs yielding the same output form a **collision**. This example also fails to detect a simple reordering of the same byte values because addition is commutative.

| Input bytes | Sum | Checksum | Interpretation relative to original |
|---|---:|---:|---|
| 100, 150, 20 | 270 | 14 | Original |
| 100, 150, 21 | 271 | 15 | Change detected |
| 101, 149, 20 | 270 | 14 | Change not detected |
| 150, 100, 20 | 270 | 14 | Reordering not detected |

### 3.3 CRC and engineering applications

A cyclic redundancy check (CRC) uses binary polynomial arithmetic to produce a short error-detection value. The details of polynomial division and protocol-specific CRC variants are not needed here. CRCs are designed to detect particular patterns of accidental errors efficiently; their guarantees depend on the variant, input length and error pattern.

CRC-32 has a 32-bit output, commonly displayed as eight hexadecimal digits. It can be useful in file formats, storage and communication systems. Different CRC-32 variants and parameters can produce different values, so a verifier needs to know exactly which variant is used.

CRCs are not designed to resist an adversary who deliberately changes the data and can compute a new checksum. Do not use CRC-32 as a digital signature, authentication credential, password verifier or cryptographic protection against tampering.

## 4. Cryptographic hashing and SHA-256

### 4.1 What is a cryptographic hash function?

A cryptographic hash function transforms a message into a digest. For a fixed-output algorithm, messages of many lengths map to a digest with a fixed number of bits. An ordinary SHA-256 calculation uses the message bytes without a secret key.

```text
Input A: 3 bytes --------> SHA-256 ----> 256-bit digest A
Input B: 4 bytes --------> SHA-256 ----> 256-bit digest B
Input C: 1 MiB ----------> SHA-256 ----> 256-bit digest C
```

A digest is not a compressed copy from which the full message can generally be reconstructed. It is a compact result of a many-to-one mapping. The same algorithm applied to exactly the same bytes produces the same digest: this property is called determinism.

SHA-256 belongs to the SHA-2 family. Its output length is 256 bits, regardless of the input length within the algorithm's defined limits.

### 4.2 Worked calculation — digest size

- `256 bits ÷ 8 bits per byte = 32 bytes`.
- One hexadecimal character represents four bits.
- `256 bits ÷ 4 bits per hexadecimal digit = 64 hexadecimal digits`.
- Each digit has 16 possibilities; the theoretical number of distinct 256-bit output values is `16^64 = 2^256`, approximately `1.16 × 10^77`.

The 64-character hexadecimal representation is not 64 bytes of raw digest; it is a textual representation of the 32-byte digest. When stored as ASCII text, it occupies 64 bytes before any surrounding metadata or newline.

### 4.3 How SHA-256 works internally — conceptual view

SHA-256 processes data in fixed-size 512-bit blocks. It uses an initial internal state, a defined padding procedure that includes the original message length, and a compression function that updates the internal state using each block. Its rounds combine fixed-width arithmetic, bit operations and constants defined by the algorithm. The final state becomes the digest.

```text
Input bytes
    |
    v
Specified padding and encoded message length
    |
    v
512-bit block 1    512-bit block 2   ...   final block
    |                    |                     |
    v                    v                     v
Initial state --> Compression --> Compression --> ... --> Final state
                                                             |
                                                             v
                                                       256-bit digest
```

The compression function here means a mathematical transformation of a block and internal state, not a reversible ZIP-like compressor. A maintained library handles padding, blocks, rounds and finalization. You only provide the bytes and select the appropriate established algorithm. The implementation details are deferred to advanced computer security and cryptography study.

Large files can be hashed incrementally: repeatedly feed chunks into the same initialized hash object in their original order, then finalize. This produces the same digest as hashing the entire byte sequence in one call. Hashing each chunk independently and concatenating the digest strings is not the same operation.

### 4.4 Security properties

| Property | Beginner-friendly meaning |
|---|---|
| Determinism | Identical input bytes and algorithm produce identical output. |
| Preimage resistance | Given a digest, it should be computationally difficult to find an input that produces it. |
| Second-preimage resistance | Given a particular input, it should be difficult to find a different input with the same digest. |
| Collision resistance | It should be difficult to find any pair of distinct inputs that produce the same digest. |
| Avalanche-like behavior | A small input change typically causes widespread, seemingly unpredictable output changes. |

Preimage resistance is not the same as the impossibility of guessing. If an input is selected from a small predictable set, someone can try likely inputs and compare their digests. This is especially relevant to passwords and explains why fast general-purpose hashes are inadequate for password storage.

Collisions necessarily exist because there are more possible messages than output values. Security depends on how difficult it is to find useful collisions, not on mathematical uniqueness. A secure hash should not be described as a unique fingerprint without this qualification.

For an ideal 256-bit hash, a generic targeted preimage search has an order of work near `2^256`, while finding any collision generically has an order of work near `2^128` because of the birthday effect. These are theoretical orders of magnitude under idealized assumptions, not measured attack runtimes or guarantees about every construction. You do not need to derive the birthday bound at this stage.

### 4.5 Worked example — one byte changes

The following values are for exact ASCII byte sequences, with no trailing newline except the explicitly marked third example.

| Input | Number of bytes | SHA-256 hexadecimal digest |
|---|---:|---|
| `abc` | 3 | `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad` |
| `abd` | 3 | `a52d159f262b2c6ddb724a61840befc36eb30c88877a4030b65cbe86298449c9` |
| `abc` followed by LF | 4 | `edeaaff3f1774ad2888673770c6d64097e391bc362d7d6fb34982ddf0efd18cb` |

For `abc` versus `abd`, 122 of the 256 output bits differ. That is `122 ÷ 256 × 100 = 47.65625%`, or approximately 47.66%. This is one observed example of widespread change, not a rule that every change must alter exactly half the digest bits. A large difference in digest values does not indicate how many bytes changed in the original file.

### 4.6 Integrity comparison and trusted reference values

A sound comparison needs both the expected digest and the observed digest to refer to the same algorithm, artifact and version. The expected value must be obtained through a suitably trustworthy process, such as an authenticated release manifest with an independently trusted key, or a baseline recorded and protected before a controlled local experiment.

```text
Trusted baseline                  Candidate file
     |                                |
     v                                v
Expected SHA-256                  Compute SHA-256
     |                                |
     +-----------> Compare <----------+
                       |
            +----------+-----------+
            |                      |
          Match                 Mismatch
            |                      |
     Content agrees          Stop and investigate
     with reference*         before using candidate

* Subject to correct inputs, algorithm, reference trust and hash assumptions.
```

A matching digest provides strong evidence of content equality when the expected digest is trusted and SHA-256 remains suitable for the context. It does not prove that the reference is the correct release, that the publisher is genuine, that the file is free of malicious behavior, or that the artifact has not been revoked.

If a party can replace both a file and its unsigned reference digest in the same untrusted channel, it can publish a fresh digest of the replacement. The comparison will pass. The mechanism checked consistency, but the trust boundary was wrong.

A mismatch should not immediately be labeled an attack. A wrong version, trailing newline, partial transfer or incorrect expected hash can also explain it. Do not use the artifact until the discrepancy is resolved through authorized procedures.

### 4.7 Algorithm selection

Use a suitable maintained cryptographic hash such as SHA-256 for ordinary file-integrity demonstrations. MD5 and SHA-1 have known collision-resistance weaknesses and should not be chosen for new security-sensitive integrity or signature designs. Legacy checks may still exist for non-security compatibility; their presence does not make them appropriate for new security decisions. For actual systems, use the approved algorithm and protocol choices required by the environment.

## 5. Encryption and decryption

### 5.1 Confidentiality: the question of readability

Encryption transforms plaintext into ciphertext using a cryptographic algorithm and key material. Decryption reverses that transformation when the required key and other inputs are available and the operation succeeds.

Plaintext is the original data, not necessarily human-readable text. A photograph, model checkpoint, binary executable or compressed dataset can all be plaintext inputs to encryption. Ciphertext is the encrypted representation. It may be stored or transmitted as binary or encoded text.

```text
Plaintext + key + required parameters
                    |
                    v
                Encryption
                    |
                    v
                Ciphertext
                    |
                    v
         Decryption with required key
            and relevant parameters
                    |
                    v
                 Plaintext
```

Encryption is designed to protect confidentiality within its threat model. The algorithm need not be secret; modern cryptographic designs rely primarily on protection of keys and correct operation of publicly specified algorithms. Encryption does not itself stop deletion, enforce application permissions, prevent phishing or guarantee recovery. If all necessary keys are lost, ciphertext may be unusable.

### 5.2 Symmetric encryption

Symmetric cryptography uses shared secret key material for encryption and decryption. An authorized application encrypts data using a secret key; the authorized recipient or process needs the corresponding shared key material to decrypt it.

```text
Producer                             Authorized recipient
Plaintext                            Ciphertext
   |                                      |
   v                                      v
Encrypt with key K  ---> ciphertext ---> Decrypt with key K
                                          |
                                          v
                                       Plaintext
```

AES is a widely used standardized symmetric block cipher. Its block size is 128 bits (16 bytes), and its defined key sizes are 128, 192 and 256 bits (16, 24 and 32 bytes). Block size and key size describe different properties; AES-256 still operates on 128-bit blocks.

An encryption scheme for larger data uses the block cipher within an appropriate mode or construction. Merely saying “we use AES” is insufficient to establish a secure system. The mode, key generation and custody, required nonces or initialization vectors (IVs), authentication, implementation and threat model all matter.

Symmetric encryption is typically efficient for large data such as datasets, disks and model artifacts. Its challenge is arranging authorized access to the shared secret and handling rotation, recovery and compromise. Anyone with the necessary decryption key and access to ciphertext may be able to read it; keys must be governed accordingly.

### 5.3 Asymmetric cryptography and public/private key pairs

Asymmetric cryptography uses mathematically related public and private key material. The public key is normally distributable; the private key must be protected. Different algorithms support different operations: encryption, key establishment or signatures. Do not assume every key pair can safely be used for all three purposes.

A simplified public-key encryption example:

```text
Recipient creates a suitable key pair
       |                         |
       v                         v
Public encryption key        Private decryption key
(distribute with trust)      (keep protected)
       |                         |
       v                         |
Sender encrypts suitable         |
message or protects a key        |
       |                         |
       +------ encrypted data --> Recipient decrypts
```

The sender must be confident that the public key belongs to the intended recipient. Otherwise, the sender could protect the data using the wrong key. Public distribution is not the same as trusted distribution.

Modern protocols commonly use hybrid cryptography: an established public-key mechanism helps establish or protect a shared secret, and a symmetric authenticated-encryption scheme protects bulk data. This combines useful properties of both approaches. Not every key-establishment protocol directly encrypts a data-encryption key; the exact workflow depends on the protocol. Use the established protocol rather than assembling one from these diagrams.

| Dimension | Symmetric encryption | Asymmetric cryptography |
|---|---|---|
| Key model | Shared secret | Public/private key relationship |
| Common use | Bulk data protection | Key establishment, suitable public-key encryption or signatures |
| Main key-distribution question | How can the authorized parties obtain shared secret material securely? | How can a party establish that the public key is trustworthy and appropriate? |
| Practical performance | Generally suitable for bulk data | Generally more expensive for equivalent tasks; not usually used directly for bulk data |
| Compromise consequence | Possession of the relevant shared key can compromise data protected under it | Depends on key purpose, protocol and affected private key |

### 5.4 Encoding is not encryption

Encoding changes the representation of information so systems can store, exchange or interpret it. Hexadecimal and Base64 encodings are reversible by anyone who knows the format. Neither requires a secret key. They do not provide confidentiality. Compression reduces representation size where possible but is likewise not encryption.

A Base64-encoded credential is still a credential. Treat it with the same security restrictions as its decoded representation. Similarly, a hexadecimal SHA-256 string is an encoding of a digest, not a ciphertext.

## 6. Authenticated encryption and message authentication

Confidentiality-only encryption can hide the contents of a message without reliably detecting every unauthorized modification. Therefore, modern applications frequently need a construction that also checks message integrity and authenticity.

Authenticated encryption with associated data (AEAD) combines confidentiality for the plaintext with integrity and authenticity protection for the encrypted message and any explicitly associated data. AES-GCM is one example of an established AEAD construction.

```text
Secret key + nonce + plaintext + associated data
                        |
                        v
               AEAD encryption
                        |
                        v
              Ciphertext + tag
                        |
               nonce, ciphertext, tag,
                 same associated data
                        |
                        v
          AEAD verification and decryption
                with the correct key
                   /             \
             Valid tag       Invalid tag
                 |               |
           Accept plaintext     Reject; do not use
```

The authentication tag is checked by the construction. If authentication fails, the application must reject the result, not treat unauthenticated plaintext as trustworthy. A nonce is a value used according to the construction's rules; in AES-GCM, reusing a nonce with the same key can severely undermine security. Nonces are generally not secrets, but their generation, uniqueness and handling requirements matter. Use maintained libraries or protocols with correct nonce management. Do not invent a nonce scheme.

Associated data (AAD) can contain context that does not need encryption but must be authenticated together with the ciphertext, for example an appropriate message version or header. AAD remains visible. Changing it without a valid corresponding tag should cause the protected verification operation to fail under the scheme's assumptions.

A message authentication code (MAC) is a keyed mechanism for verifying the integrity and authenticity of data among holders of the required secret key. HMAC is an established hash-based MAC construction. Unlike a plain digest, a MAC depends on secret key material. Unlike a public-key signature, a shared-key MAC does not let an independent public verifier distinguish which of the authorized secret-key holders generated it.

AEAD and MAC authentication do not identify a unique human, guarantee freshness, authorize a business action or eliminate replay risks by themselves. Those requirements depend on additional protocol design and policy. The detailed design and implementation of these constructions are outside this foundational lesson.

## 7. Digital signatures and trusted verification keys

### 7.1 What a digital signature does

A digital signature is a cryptographic value generated for a message using a private signing key. A corresponding public verification key can be used to check whether the signature is valid for the message. Under the assumptions of the selected signature scheme and key trust, successful verification provides evidence that the message is associated with the signing key and that the protected message has not been altered in an unauthorized manner.

Signing is not encryption. The signed message can remain readable. A digital signature is also not a scanned handwritten signature, an image pasted into a document or an unsigned SHA-256 digest.

### 7.2 Signing and verifying — internal working model

```text
Publisher                                 Verifier
Message + private signing key             Received message
             |                            Received signature
             v                            Trusted public key
      Signature algorithm                         |
             |                                    v
             v                             Verify algorithm
          Signature                          /          \
             |                            Valid        Invalid
             +-- message + signature -->    |             |
                                      Evidence of     Reject or
                                      key association investigate
```

Signature algorithms commonly hash or otherwise process the message internally, then apply the scheme's signing operations. Verification performs the corresponding mathematical checks over the message, signature and verification key. The exact operations differ by algorithm. Do not implement signing by taking a hash and “encrypting it with the private key”; that oversimplification is not an accurate general description and can lead to unsafe custom designs. Established schemes include RSA-PSS, ECDSA and EdDSA, with different assumptions and requirements. A signing key should be used only for its authorized purpose within an approved design.

A verifier generally needs:

1. The exact signed bytes or a specified canonical representation.
2. The signature and relevant algorithm/format information.
3. A trusted and appropriate public verification key.
4. A policy that identifies which key is authorized for which purpose and version.
5. Any applicable expiry, revocation, freshness or release policy checks.

A failed verification could result from changed data, a different key, malformed signature, incorrect algorithm, incorrect representation or an implementation issue. It means the attempted verification did not succeed; it does not by itself establish the cause. Stop and investigate through an authorized source.

### 7.3 Why trust in the public key is essential

Suppose a malicious or mistaken distributor replaces all three elements: the file, its signature and the public key. Verification might succeed against that substituted key. But the result says nothing about whether the intended publisher authorized the artifact. A verifier needs a trust anchor independent of the untrusted package, such as an approved configured verification key, a properly validated certificate chain or another authenticated trust mechanism.

A certificate can bind a public key to an identity or attributes within an issuer's trust framework. The relying system must validate the appropriate certificate chain, purpose and policy, including validity and applicable revocation checks. A certificate being present does not establish trust automatically. Details of certificate issuance, PKI and TLS are deferred.

A signature alone also does not prove that a particular person performed an action, intended to sign, or has legal responsibility. The private key may have been used by an authorized automation service or compromised. Stronger attribution requires appropriate custody, identity binding, audit evidence and context. Likewise, a signed old release may still verify mathematically but be outdated or forbidden by release policy.

### 7.4 Comparison: plain hash, MAC and signature

| Mechanism | Verification inputs | Who can normally generate a matching authentication value? | What is not established by itself? |
|---|---|---|---|
| Plain cryptographic digest | Candidate bytes and reference digest | Anyone with the bytes and algorithm | Publisher identity or key possession |
| MAC | Message, tag and appropriate shared secret | Holders of the relevant secret | Which specific key holder generated the message |
| Digital signature | Message, signature and corresponding trusted public key | Holder of the private signing capability, under scheme assumptions | Human intent, artifact safety, authorization policy or freshness |

A signature may protect a release manifest that includes artifact hashes. The manifest signature authenticates the protected manifest under the trusted signing key; the hashes then connect specific artifacts to the authenticated manifest. Both operations must be performed correctly. Verifying a manifest but never checking the downloaded artifact is incomplete.

## 8. Password hashing and key derivation

Lesson 04 explained the difference between a password manager's encrypted vault and an application's password verifier. We now connect that distinction to the cryptographic mechanisms.

A password verifier typically does not need to recover the original password. It needs to check whether a submitted password corresponds to the stored verifier. Storing plaintext or normally decryptable passwords creates unnecessary exposure in most password-verification systems.

A fast general-purpose hash such as SHA-256 is intentionally efficient. If a password is predictable, someone who obtains its hash can try likely passwords and calculate their hashes for comparison. The hash's 256-bit output does not give a weak password 256 bits of unpredictability. A password consisting of a simple guessable word remains guessable.

Password hashing schemes use a salt and configurable computational cost; some also impose significant memory costs. Argon2id, scrypt and PBKDF2 are examples of established password-specific hashing or derivation approaches. Selection and parameters depend on applicable policy, implementation support and performance/security requirements. Do not design your own scheme or select arbitrary production parameters from this lesson.

```text
Registration (conceptual)
  Password + generated salt + cost parameters
                   |
                   v
           Password-specific KDF
                   |
                   v
    Store verifier + salt + algorithm/parameters

Verification (conceptual)
  Submitted password + stored salt + stored parameters
                   |
                   v
            Same password-specific KDF
                   |
                   v
     Compare computed and stored verifier safely
```

A salt is a per-verifier value that need not be secret. It helps prevent identical passwords from automatically producing identical stored verifiers across accounts and prevents straightforward reuse of precomputed guesses across many different salts. Salt does not make an easily guessed password strong, and it does not prevent an adversary from attempting guesses against a specific verifier.

Cost parameters make each verification more expensive. Memory-hard schemes also require memory resources during computation, making large-scale parallel guessing more costly. Excessively expensive settings can harm legitimate service capacity and availability, so production parameters must be chosen and maintained by authorized engineers using tested libraries and relevant guidance. A pepper, if used by an established design, is secret material managed separately from ordinary verifier records; it introduces additional lifecycle and recovery responsibilities.

A KDF is a key derivation function: it derives output key material from suitable input and parameters. Password-specific KDFs deliberately handle the low and variable unpredictability of human-selected passwords through salt and cost mechanisms. A password manager may use a password-based KDF as part of unlocking its encrypted vault. That does not turn the vault into a password verifier database; the vault still supports authorized retrieval of its stored credentials, whereas the application's verifier normally does not need to retrieve the user's original password.

## 9. Worked example — an AI engineer's fictional release artifact

### 9.1 Scenario and trust boundaries

A fictional model team releases a small manifest file that identifies a version of a model. For this lesson, the entire model artifact is represented by a harmless text file. No actual model weights, package downloads or executable code are used. The intended version-1 bytes are `model-version=1` followed by LF. The team has a protected release-signing process. Its public verification key is distributed to consumers through an approved channel separate from the candidate file. A backup process also retains previous approved versions.

```text
Publisher's authorized release process
    |
    +--> artifact bytes --> SHA-256 digest
    |                         |
    |                         v
    |                  manifest (version + digest)
    |                         |
    |                  signature with release key
    |                         |
    +-------------------------+--> Distribution channel
                                      |
                                      v
                                 Candidate artifact,
                                 manifest, signature
                                      |
Trusted verification key ------------+
(from approved trust configuration)   |
                                      v
                            Verify manifest signature
                                      |
                           Check approved version/policy
                                      |
                             Hash candidate artifact
                                      |
                              Compare expected digest
                                      |
                              Allow use only after
                              remaining safety checks
```

### 9.2 Artifact values

The two exact inputs differ in a single ASCII byte, `1` versus `2` (both files contain 16 bytes including their LF).

| Version | SHA-256 digest |
|---|---|
| `model-version=1` + LF | `ff581eb325936c1559102ecfe081bf2f4755b928f90af379f637e458bd54bab1` |
| `model-version=2` + LF | `2ea63a96742682ddbe0253a19156d87940b5f39d646683b356a89ca8c8decf47` |

Imagine the authenticated release manifest requires version 1 and its digest. A candidate containing version 2 does not match the approved artifact, even though version 2 might be a valid file in another context. The correct action is to stop use until the version discrepancy is resolved, not to change the reference hash to make the test pass.

### 9.3 Reasoning about alternative failures

| Scenario | Relevant mechanism/evidence | Decision |
|---|---|---|
| Bytes damaged during transfer | Checksum or digest mismatch | Reject the candidate and investigate. |
| Candidate and unsigned digest replaced together | Plain digest can match the replacement | Require authentic reference and correct version, not just consistency. |
| Manifest signature invalid | Signature verification failed | Do not trust the manifest. |
| Signature valid only under an unknown key | Key association is not an authorized publisher identity | Treat the key as untrusted until independently established. |
| Manifest valid and artifact matches, but release is revoked | Current release authorization policy | Reject the release even if cryptographic checks succeed. |
| Artifact genuinely signed but unsafe to load | Provenance is not behavioral assurance | Apply the separate software/model safety and authorization checks. |
| Private training data is readable to unauthorized parties | Confidentiality and access controls | Use approved encryption and authorization; a hash does not hide the file. |
| Required data or decryption key is unavailable | Availability and recovery | Recover only through approved backups and key-custody procedures. |

This example demonstrates defense in depth. Each control answers a particular question. A strong cryptographic check does not eliminate the need for authorization, trustworthy distribution, safe artifact handling or recoverability.

## 10. Guided practical activity — compare synthetic file digests

**Purpose:** Observe content equality and mismatch using SHA-256, contrast an ordinary checksum with a cryptographic digest, and explain trust in the reference. This is a lesson-level activity, not the later module laboratory or assessed workstation audit.

**Admission:** Use your own authorized computer and a fresh private workspace. No administrator privileges, real secrets, private files, network access, purchases or package installations are needed. If execution is unavailable or not authorized, use the supplied paper evidence and mark hands-on execution pending. Do not use the exercise to hash other files or test production artifacts.

### 10.1 Predict before calculating

On paper, write the following sequence:

- File A: exactly the bytes `abc`.
- File B: exactly the same bytes as file A.
- File C: exactly the bytes `abd`.
- Baseline: SHA-256 of file A recorded before creating or modifying a candidate.

Predict whether A and B will match and whether A and C will match. Explain why a changed filename is not necessarily a changed file digest. Describe what could happen if someone could replace the baseline itself.

### 10.2 Optional self-contained Python demonstration

Use an existing Python 3 interpreter and a standard user account. Read the script first. If you have not learned Python, focus on the meaning of each line and ask a mentor to assist if available. Save it as a new disposable script in a private workspace only if authorized. Run it normally (not in optimized mode); assertions are checks of the synthetic expectations. It creates a new temporary directory, writes only the three explicitly invented byte strings, reads only those files and automatically removes that temporary directory at the end. No network connections, cryptographic key creation or system settings are involved. Do not change the paths to existing files.

```python
from pathlib import Path
from tempfile import TemporaryDirectory
from hashlib import sha256
from shutil import copyfile
from zlib import crc32


def digest(path):
    return sha256(path.read_bytes()).hexdigest()


with TemporaryDirectory(prefix="module14-lesson06-") as tmp:
    root = Path(tmp)
    original = root / "original.txt"
    copied = root / "copy.txt"
    candidate = root / "candidate.txt"

    original.write_bytes(b"abc")
    expected = digest(original)
    copyfile(original, copied)
    candidate.write_bytes(b"abd")

    original_hash = digest(original)
    copy_hash = digest(copied)
    changed_hash = digest(candidate)

    print("Original SHA-256:", original_hash)
    print("Copy SHA-256:    ", copy_hash)
    print("Changed SHA-256: ", changed_hash)
    print("Original CRC-32: ", format(crc32(original.read_bytes()), "08x"))
    print("Changed CRC-32:  ", format(crc32(candidate.read_bytes()), "08x"))

    assert original_hash == expected
    assert copy_hash == expected
    assert copied.read_bytes() == original.read_bytes()
    assert changed_hash != expected
    assert candidate.read_bytes() != original.read_bytes()
    print("PASS: exact copy matches the trusted synthetic baseline")
    print("PASS: changed candidate does not match that baseline")

    # Demonstrate the limitation of a replaceable reference.
    replacement_reference = digest(candidate)
    assert digest(candidate) == replacement_reference
    assert replacement_reference != expected
    print("PASS: a recomputed reference matches the changed file")
    print("LIMITATION: matching a replacement reference does not establish trust")

# The temporary directory is removed automatically.
```

Expected output (this is a reproducible prediction for the specified synthetic inputs, not a claim about your execution):

```text
Original SHA-256: ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
Copy SHA-256:     ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
Changed SHA-256:  a52d159f262b2c6ddb724a61840befc36eb30c88877a4030b65cbe86298449c9
Original CRC-32:  352441c2
Changed CRC-32:   ab40d461
PASS: exact copy matches the trusted synthetic baseline
PASS: changed candidate does not match that baseline
PASS: a recomputed reference matches the changed file
LIMITATION: matching a replacement reference does not establish trust
```

`read_bytes()` reads binary bytes without text-mode newline conversion. `sha256()` calculates a digest using an existing cryptographic library; `hexdigest()` returns the printable hexadecimal representation. `crc32()` computes an ordinary CRC checksum using an existing implementation. `copyfile()` copies file contents, not necessarily every item of filesystem metadata. Each `assert` checks one proposition; a failed assertion stops the script in normal execution. The final check deliberately demonstrates a weakness in reference trust, not an attack on a live system.

The baseline in this demonstration is treated as trustworthy because it is created from known synthetic bytes before the candidate comparison and kept in memory in this isolated exercise. This is not durable reference protection in a real adversarial setting. The script does not test encryption, signatures, real package authenticity, password hashing security or a live workstation security control.

### 10.3 Alternatives and platform awareness

If Python is unavailable, use the values in section 4.5 as supplied evidence. Compare the exact input descriptions and digest strings on paper. Label this a supplied-evidence analysis, not actual execution. If you already have an approved hash utility and know how to use the shell from Module 11, you may optionally calculate the digest of a new invented file with the tool available on your operating system. Do not install anything for this lesson.

| Environment | Example read-only hash command (only for a newly created synthetic file in your current private folder) |
|---|---|
| Windows PowerShell, with `Get-FileHash` available | `Get-FileHash -LiteralPath ./sample.txt -Algorithm SHA256` |
| Linux, with GNU `sha256sum` available | `sha256sum ./sample.txt` |
| macOS or another environment without an approved utility | Use the already installed Python fixture if available, or the supplied-evidence alternative. |

The filename `sample.txt` is a placeholder for a file you created specifically for this optional route. Do not run the commands against an unrelated file or if you are unsure of the current directory. Commands differ by shell and installed tools. Hexadecimal letters may be uppercase or lowercase; these are equivalent representations of the same bytes. The content created by a text editor may include a newline or different encoding, so do not expect the published digest of `abc` unless the bytes are exactly those specified. The commands read the designated file and do not change its contents.

### 10.4 Evidence recording and interpretation

Use a private learning note; do not include your real username, device identifiers, paths or unrelated data.

| Test | Expected | Actual (fill after the activity) | Evidence class / status |
|---|---|---|---|
| E1 — identical file content | Matching digest and byte comparison | Pending | Pending |
| E2 — changed byte | Different digest for the selected example | Pending | Pending |
| E3 — ordinary CRC comparison | Different CRC for these selected inputs | Pending | Pending |
| E4 — recomputed replacement reference | Changed file matches its new reference but not the original | Pending | Pending |
| E5 — explain trusted-key requirement | Correct conceptual explanation | Pending | Pending |

If executed, label the observed result an actual execution of a synthetic experiment. If you rerun it independently, record the reproduction separately. If you read the printed example only, label the evidence supplied/illustrative. A paper signature or encryption diagram is conceptual evidence, not a cryptographic execution result.

If a digest differs unexpectedly, first check exact bytes, algorithm, file selection, line endings, encoding and expected reference. Do not infer malicious modification without evidence. If a tool fails, do not bypass permissions or modify your machine. Record the error category in a sanitized form and use the alternative. Remove only your own disposable script or files, if any, using familiar authorized procedures.

## 11. Independent practice

Complete these exercises without copying the guided answers. All data and identities are invented. Keep conceptual results separate from executed tests.

### Exercise A — ordinary checksum and collision

Use the simple teaching checksum from section 3 with bytes `220, 40, 10`. Calculate its checksum, then change the second byte to 41 and calculate again. Construct a distinct set of three bytes whose sum yields the original checksum. Explain why this is a poor defense against intentional tampering. Do not implement a production checksum.

### Exercise B — a different synthetic artifact

Choose a new short invented text different from `abc` and `abd`. With the optional fixture's approach, create a fresh synthetic baseline, exact copy and modified candidate. Predict digest equality relationships before execution. If execution is unavailable, reason about the expected relationships without inventing literal digest strings. Explain how you would respond to an unexpected match or mismatch. Record the evidence class and limitations. Do not inspect unrelated files.

### Exercise C — compare encryption and signing

Draw separate flows for (a) symmetric encryption/decryption of a fictional confidential report, (b) protecting a shared secret through an established public-key mechanism, and (c) signing and verifying a fictional release manifest. For each, identify the purpose, key custody, which data remains visible, who can verify or decrypt, what should happen on failure, and what the mechanism does not establish. Include the AEAD verification gate where appropriate. Do not create actual keys or implement the algorithms.

### Exercise D — select mechanisms for engineering requirements

For each case, identify the primary requirement and a suitable mechanism; name at least one additional control or trust assumption.

| Case | Your selected mechanism | Remaining requirement or limitation |
|---|---|---|
| Detect some accidental packet corruption | Fill | Fill |
| Verify an approved model release's exact bytes | Fill | Fill |
| Keep a stored dataset confidential | Fill | Fill |
| Verify a release manifest using a trusted publisher key | Fill | Fill |
| Store application password verifiers | Fill | Fill |
| Check protected encrypted data and reject tampered messages | Fill | Fill |
| Restore a lost encrypted dataset | Fill | Fill |

Self-check after attempting: A yields `270 mod 256 = 14`, then 15; `221, 39, 10` is one example collision. B should give the same digest for identical bytes, and a changed digest is expected for the selected distinct data; confirm only if actually executed. C should show a shared secret for symmetric encryption, a trusted appropriate recipient public key for public-key operations, a private signing key and trusted public verification key for signatures, and no false claim of confidentiality for a signed readable message. D may use CRC, SHA-256 with a trusted reference, appropriate encryption and access control, digital signature, salted password-specific KDF, AEAD, and tested backup/recovery with protected recoverable keys respectively. Exact choices depend on the threat model.

## 12. Engineering trade-offs, misconceptions and mastery verification

### 12.1 Common misconceptions

| Misconception | Correct reasoning |
|---|---|
| A checksum is always cryptographic. | Checksums can be non-cryptographic; select based on the threat model. |
| A hash uniquely identifies every possible input. | Fixed-length outputs admit collisions; security is computational resistance. |
| Hashing is reversible encryption. | A digest is not a decryptable ciphertext. Guessing possible inputs is a different operation. |
| SHA-256 protects the confidentiality of a file. | A digest comparison does not encrypt the file. |
| The same hash proves publisher identity. | A plain hash lacks a trusted publisher authentication mechanism. |
| A larger key alone proves stronger system security. | Scheme, implementation, custody, usage and threat model also matter. |
| Encryption always authenticates data. | Confidentiality-only encryption is distinct from authenticated encryption. |
| A nonce is another secret key. | It is a construction-specific value with usage requirements; it is generally not secret. |
| A public key is always trusted because it is public. | Trust in its identity, authority and purpose must be established. |
| A signature is simply private-key encryption. | Signature schemes have specific signing and verification operations. |
| A valid signature guarantees a safe program. | It supports integrity and key association, not behavioral correctness. |
| A salt must be hidden to work. | Password salts need not be secret; their role differs from keys and optional peppers. |
| Plain SHA-256 is enough for password storage. | Fast hashes permit rapid guesses; use suitable salted password-specific hashing. |
| Encryption prevents data loss. | Recovery still requires available authorized keys and verified backups. |

### 12.2 Real-world engineering applications

| Domain | Application | Important trade-off or dependency |
|---|---|---|
| Software engineering | Verify build and release artifacts; protect application data and password verifiers. | Secure library choice and release trust are more important than a homemade algorithm. |
| Data engineering | Validate the integrity of file deliveries and snapshots; protect sensitive stored data. | Byte integrity is not data quality, schema validity or semantic equivalence. |
| DevSecOps and SRE | Verify signed releases and protected manifests; recover encrypted backups. | Controls add key lifecycle and verification responsibilities; availability must be considered. |
| Machine learning and MLOps | Record digests for model weights, dataset versions and evaluation artifacts. | A digest identifies a byte representation, not the quality or safety of a model. |
| AI application engineering | Protect confidential prompts and verify approved dependencies. | Encryption does not replace access control or privacy-aware logging. |
| AI infrastructure | Authenticate approved model artifacts before deployment. | Signing trust, approval policy and safe loading remain separate from cryptographic validation. |

Performance matters: hashing a large file requires reading its bytes, so time can be limited by storage throughput or computation. For example, if a 600 MB artifact can be read and hashed at an assumed effective end-to-end rate of 150 MB/s, the simplified time estimate is `600 ÷ 150 = 4 seconds`. This is an illustrative calculation, not a benchmark; actual throughput depends on hardware, cache, file size, library and load. Stronger or more costly password-verifier parameters may improve resistance to guessing but also increase legitimate computation and memory consumption. Key rotation, availability and recovery must be planned together. Do not reduce required security to improve performance without an authorized evaluation.

### 12.3 Knowledge assessment — answer without notes

1. What is the difference between a file's content digest and its filename or filesystem metadata?
2. Why can an ordinary checksum be useful for accidental errors but unsuitable against deliberate tampering?
3. How many bytes and hexadecimal digits represent a SHA-256 digest?
4. Explain preimage resistance, second-preimage resistance and collision resistance using three distinct questions.
5. Does changing one byte mathematically guarantee that a SHA-256 digest changes? Explain the expected behavior.
6. A candidate and its unsigned digest come from the same untrusted distributor and match. What does that establish, and what does it not establish?
7. Explain the key relationship in symmetric encryption and why AES's block size is distinct from its key size.
8. Why must a public encryption key be trusted even if it does not have to be secret?
9. What is AEAD? What should an application do if verification fails?
10. What is the difference between a plain hash, a MAC and a digital signature?
11. Does a valid signature establish that the intended publisher is genuine if the verifying key is untrusted?
12. Does a valid signature prove that a model artifact is safe to load? Why or why not?
13. Why are plaintext, encrypted vault contents and password verifier records different data types with different security needs?
14. Why are salts and cost parameters used with password-specific KDFs instead of plain SHA-256 password hashes?
15. A 750 MB file is read and hashed at an assumed effective rate of 250 MB/s. Calculate the simplified elapsed time and state one limitation of the estimate.

### 12.4 Answer explanations

1. The digest normally represents the exact content bytes. A rename or metadata-only change need not affect it; a protected manifest may explicitly cover additional metadata.
2. Ordinary checksums can detect selected error patterns but are not designed to prevent an adversary from deliberately constructing or recomputing matching values.
3. 32 raw bytes and 64 hexadecimal digits: 256 divided by 8 and 256 divided by 4 respectively.
4. Preimage: find any input for a given digest. Second preimage: given one input, find a different input with the same digest. Collision: find any two distinct inputs with the same digest. A secure hash makes these tasks computationally difficult under its design assumptions.
5. No; collisions exist. For a secure hash the typical behavior for a small change is a different, widely changed digest. The particular example can be tested.
6. It supports consistency between the candidate and provided reference. It does not authenticate the reference, publisher or intended release; independently establish reference trust.
7. Shared secret key material is used for encryption and decryption. AES processes 128-bit blocks and supports 128-, 192- or 256-bit keys. These lengths describe different aspects of the algorithm.
8. A wrong public key can cause the sender to protect data for the wrong recipient. The sender needs an authenticated binding to the intended recipient and appropriate key purpose.
9. AEAD protects plaintext confidentiality and authenticates the protected message plus associated data. Reject on authentication failure and do not use unauthenticated output.
10. A plain hash is unkeyed; a MAC requires a shared secret; a digital signature uses a private signing capability and a public verification key. They have different trust and verification properties.
11. No. It only verifies under the supplied key, which may be substituted or unauthorized. Trust must be established independently.
12. No. Authentic code or data can contain bugs, unsafe behavior or unauthorized content; additional safety and policy checks are required.
13. Plaintext is directly usable original data. Vault ciphertext is intended for controlled authorized recovery. Password verifiers normally support checking a password without recovering it; their protection requirements differ.
14. Per-verifier salts reduce reuse of precomputed work and equality leakage between accounts. Cost parameters make guesses more expensive. Fast unsalted SHA-256 is not suitable for ordinary password storage.
15. `750 ÷ 250 = 3 seconds`. This is an idealized rate-based estimate and omits actual I/O variability, setup, cache, system load and implementation effects.

### 12.5 Mastery checkpoints

Mark each checkpoint independently as demonstrated, needs review, or practical evidence pending. Explain in your own words rather than memorize the answer key.

- [ ] I can distinguish content bytes, metadata, checksums and cryptographic digests.
- [ ] I can calculate the teaching checksum and explain a collision.
- [ ] I can explain SHA-256 output length and its three resistance properties accurately.
- [ ] I can compare a candidate digest with a trusted baseline and recognize the replacement-reference limitation.
- [ ] I can sketch symmetric encryption, a public-key mechanism and AEAD verification without confusing keys, nonces and tags.
- [ ] I can sketch signing and verification, explain key trust and reject the claim that signatures guarantee artifact safety.
- [ ] I can distinguish password-specific hashing from fast general-purpose hashing and recoverable vault encryption.
- [ ] I can safely execute or correctly analyze the synthetic positive/negative digest tests and honestly label the evidence.

Suggested lesson self-assessment target: at least 13 of 15 questions correct, with accurate explanations of questions 5, 6, 9, 11, 12 and 14. This is a learning checkpoint, not an official industry requirement or the later module project rubric. If a critical distinction is incorrect, reread the affected section, use a new fictional example, and retry. If you cannot execute the fixture, you may demonstrate conceptual mastery using supplied evidence, while marking hands-on execution pending. Neither a quiz score nor a synthetic demonstration certifies your workstation or production system.

## 13. Summary and next lesson

An ordinary checksum detects selected accidental errors. A cryptographic hash produces a fixed-length digest and supports integrity comparison when the expected reference is trustworthy. Encryption protects readability under appropriate key, algorithm and mode assumptions. AEAD additionally protects the integrity and authenticity of protected data under its shared-key trust model. A digital signature connects a message to a signing capability through verification under a trusted public key. Password-specific hashing uses salt and computational cost to support password verification without normally recoverable plaintext. Each mechanism answers a different security question, and none guarantees complete system protection.

Keep the following mental model:

```text
Need to detect accidental corruption? --> Appropriate checksum
Need to compare exact bytes? ---------> Hash + trusted expected digest
Need confidentiality? ----------------> Approved encryption + key protection
Need confidentiality and integrity? --> Approved authenticated encryption
Need shared-key message authenticity? -> Established MAC (when appropriate)
Need public-key verification? --------> Signature + trusted verification key
Need password verification? ----------> Salted password-specific hashing/KDF
Need recoverability? -----------------> Backups + verified restore + key custody
```

**Learning notes:** Record one mechanism comparison, the arithmetic checksum exercise, your digest evidence and limitations, and the explanation of why a trusted signing key is necessary in `learning-notes.md`. Retain synthetic material only. The later guided lab and project will reuse your integrity-checking knowledge for recovery verification; they require their own independent evidence.

**Previous lesson:** [05-secrets-api-keys-environment-variables-and-leak-prevention.md](05-secrets-api-keys-environment-variables-and-leak-prevention.md)

**Next lesson:** [07-disk-encryption-and-data-at-rest.md](07-disk-encryption-and-data-at-rest.md) — apply confidentiality, key protection and recovery principles to stored data, while distinguishing a locked device from an unlocked system. Proceed only after reviewing your understanding of the current lesson and receiving the next authorized learning file.
