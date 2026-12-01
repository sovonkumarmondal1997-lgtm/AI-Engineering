# 11 — Secure Boot and Trusted Platform Module Awareness

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `07-Motherboard-Buses-Devices-and-System-Boot/`  
**File:** `11-secure-boot-and-trusted-platform-module-awareness.md`  
**Version:** 1.0 — qualified instructional release  
**Suggested focused study:** 2–3 hours within the startup and trust block, with extra time for remediation.

## 1. Introduction: why the computer must establish trust before applications run

In [lesson 09](09-bios-uefi-post-and-boot-order.md), you learned how firmware selects a boot application. In [lesson 10](10-bootloader-kernel-initialization-and-system-startup.md), you followed the transition from that application to the kernel and eventually user-space services. But simply finding executable software is not sufficient to establish whether that software is authorized. A computer can have fully functioning hardware and nevertheless start software that does not meet its owner's security policy. Early software is particularly important because it prepares the environment used by later software.

Consider an imaginary computer with a firmware boot manager and two candidate OS loaders. One is permitted by the configured trust policy. The other was formerly permitted but is now explicitly revoked. Their presence on storage does not mean both should execute. A policy must distinguish them before launch. Separately, an organization may want evidence of the components that actually participated in boot. It may also want the encryption keys protecting stored data to be available only under expected authorization conditions. These are three different engineering problems, even when one platform addresses all three.

**UEFI Secure Boot** is an image-authorization mechanism in the Unified Extensible Firmware Interface (UEFI) environment. **Measured boot** records evidence about selected components and configuration. A **Trusted Platform Module (TPM)** is a standardized security component or function with protected cryptographic operations, keys and measurement registers. **Encryption** transforms data into a representation intended to be unintelligible without appropriate decryption capability. None of these concepts is another name for the others.

The central question for this lesson is not how to change firmware security settings. It is how to reason correctly about what a trust mechanism enforces, what it records, what a report establishes and what remains unknown.

## 2. Prerequisites, readiness and learning objectives

### 2.1 Prerequisite knowledge

| Required knowledge | Recall question |
|---|---|
| Module 01: hardware, firmware and software | Is persistent firmware an application running under the normal OS? |
| Module 02: bits, bytes and hexadecimal | How many bytes and hexadecimal digits represent 256 bits? |
| Module 03: stored state | Why is a register state different from a file containing a record? |
| Module 06: persistence | Why can an old image remain on storage after policy changes? |
| Lesson 08: drivers and lifecycle | Does a discovered device prove its driver works? |
| Lesson 09: firmware and boot policy | Which component selects an eligible EFI application? |
| Lesson 10: OS handoff | Why does a loader launch not prove service readiness? |

Answer independently before reading this paragraph. Firmware can execute before the normal OS exists. 256 bits are 32 bytes or 64 hexadecimal digits. A register has hardware-defined semantics; a file is a stored representation interpreted by software. Revocation changes authorization, not necessarily the bytes on storage. Enumeration is not functional success. In a conventional UEFI path, the firmware boot manager selects an entry. An OS loader's launch leaves kernel, root filesystem and service startup as further conditions. If any answer requires help, revisit its source lesson and explain it using a different example.

### 2.2 Intended competencies and depth

| Level | Required content |
|---|---|
| M — master now | Distinguish authorization, measurement, TPM protection and encryption; draw three paths; interpret authorized/revoked cases; identify unsupported conclusions; follow all safety boundaries. |
| I — introductory | Hashes, signatures, PK, KEK, db, dbx, PCRs, attestation, freshness and policy-bound keys; recognize platform differences and limitations. |
| D — defer | Key enrollment, clearing TPM, custom signing, calculating actual PCR policy values, encryption configuration, security attacks, firmware and cryptographic implementation. |

After studying, independently (1) explain the purpose of each security mechanism, (2) trace the enforcement decision and subsequent OS verification, (3) explain the measurement formula and log relationship without calculating live PCR values, (4) explain protected key handling and confidentiality, (5) classify five security statements and two reports, (6) explain at least four limitations, and (7) specify a safe categorical status-only observation or equivalent paper exercise. Detailed implementation belongs in later security and infrastructure study.

## 3. Safety and evidence rules

All examples involving device registers, addresses, firmware variables, interrupt handlers, DMA mapping, power or boot changes are **paper-only**. Do not open or disassemble a computer or PSU, touch energized parts, rewire hardware, flash firmware, enter setup to change any value, change boot order, mount/edit EFI partitions, alter bootloaders or kernel parameters, clear TPM, change keys, suspend encryption, disable Secure Boot, install drivers or kernel modules, write to sysfs, use raw MMIO or physical memory access, force link speeds, change cooling/power limits, overclock, undervolt, reboot for this exercise, run stress tests, or perform privileged operations. Do not connect unfamiliar peripherals. No live experiments with power rails; DC examples are arithmetic only.

Use only approved existing utilities in normal user mode, or synthetic fixtures. No downloads or installations are necessary. Read only selected fields; do not save a full machine report. Do not expose serial numbers, unique device paths, usernames, MAC addresses, service tags, recovery keys, TPM identities, network details or proprietary firmware settings. Stop on permission error, abnormal heat, smell, noise, instability, security warning or unexpected prompt. Do not attempt to repair; save work if safe, follow device owner/IT guidance, contact qualified support for electrical or hardware problems. If live observation is unsuitable, complete the equivalent paper case without penalty. The learner must not claim a paper case is live evidence.

Limits: at most one inventory pass per tool and one repeat to confirm a non-sensitive field; optional passive temperature reading at ordinary idle/use, no load generation; each inspection attempt under 2 minutes, overall optional live work under 15 minutes, stop instead of forcing unavailable fields. No measurements of electrical current or mains wiring; no administrator elevation. Store only small text/diagram notes in the existing Stage 0 learning workspace (suggested total under 5 MiB). All examples and acceptance criteria are compatible with the paper fallback.

Additional lesson-specific rules: do not inspect the contents of PK, KEK, db or dbx, export a TPM event log or PCR values, reveal a recovery key or certificate/identity details, change a security policy, intentionally attempt to start rejected software, or use a diagnostic procedure that requests administration rights. All decision trees and digests below are fictional paper exercises; no keys, firmware, operating system security controls or devices are accessed. If an existing security overview shows a warning, do not attempt to change it for this exercise. Follow the owner's approved support process.

Use these evidence categories throughout [learning-notes.md](learning-notes.md):

| Label | Meaning in this lesson |
|---|---|
| SYN | Supplied fictional platform, report or decision scenario |
| CALC | Result logically or mathematically derived from stated inputs |
| DOC | General mechanism supported by technical documentation |
| VENDOR | Published specification for the exact named platform or product |
| OBS | Actual permitted, sanitized learner observation |
| UNKNOWN | Missing, unsupported, unverified or unavailable information |

A fictional report saying “TPM present” is SYN, not OBS. A conditional prediction is CALC/reasoning, not an actual startup trace. No learner-specific status is supplied in this file. A source register in the parent roadmap supports the learning notebook; do not record sensitive configuration.

## 4. Foundations: integrity, authenticity, authorization and confidentiality

Security is a relationship between a protected asset, an expected property, a policy and a threat model. An asset might be the OS loader, stored customer data or an encryption key. The policy identifies what is permitted. The threat model states which adversarial capabilities or failures the protection is intended to address. Saying “secure” without identifying the protected property, scope and assumptions is not an engineering conclusion.

| Property | Beginner meaning | Example question |
|---|---|---|
| Integrity | Data or software has not changed relative to a relevant expectation | Does this image match the expected bytes? |
| Authenticity | There is evidence of the claimed origin or identity under a trust model | Is this signature verifiable using the expected trusted key? |
| Authorization | An operation is permitted under the applicable policy | Is this executable permitted to start now? |
| Confidentiality | Unauthorized parties should not be able to understand protected information | Is stored data protected without authorized key access? |
| Availability | Required service is accessible when needed | Can the system actually become service-ready? |

A correctly signed loader may still contain a defect. A permitted loader may be unavailable on disk. An encrypted volume may not be available to the OS. An accurate measurement does not itself decide whether execution is permitted. Keep the five properties separate.

### 4.1 Hashes: fixed-length digests

A cryptographic hash function H takes input bytes and produces a fixed-length digest for the chosen algorithm. Identical bytes processed by the same function produce the same digest. A good cryptographic hash makes finding a distinct input with the same digest computationally difficult; because there are more possible inputs than possible digests, collisions exist in principle. A changed input is expected to change the digest, not mathematically guaranteed to do so. The digest is not a reversible compressed copy of the original file.

For example, SHA-256 (Secure Hash Algorithm with a 256-bit output) produces a 256-bit digest. Since 1 byte = 8 bits, 256 / 8 = 32 bytes. One hexadecimal digit represents 4 bits, so 256 / 4 = 64 hexadecimal digits, including any leading zeros. This is output size, not the size of the input, the size of a signature, or a statement of absolute security. We will use symbolic digests, not calculate a real boot measurement or inspect actual file hashes.

A digest can help establish integrity when compared to a trusted expected value under appropriate assumptions. A digest supplied alongside an untrusted file by the same untrusted party does not, by itself, establish who created the file or whether it is approved. A hash is not encryption and normally has no decryption key.

### 4.2 Digital signatures: a different operation

A digital signature uses a signing key and a verification process. In a public-key signature scheme, a signer uses a private key; a verifier uses the associated public key and relevant trust information. The verifier checks the signature against the signed message (or the format-defined representation of it). Verification depends on the algorithm, key trust and correct implementation. A successful check supports integrity/authenticity relative to that key; it is not proof that the program is harmless or currently permitted. The signed bytes and signature can often be public. Signature verification does not decrypt the executable for confidentiality.

```text
Conceptual signature workflow (not a signing procedure)
[Software publisher: image + private signing key] -> [Signature]
[Image + signature + trusted public verification key] -> [Verify]
[Verification result + platform policy] -> [Authorization decision]
```

A certificate can help bind a public key to an identity under a trust framework. A root of trust is a component or starting assumption that the security design relies upon; it is not evidence of trust created from nothing. A chain of trust uses such a starting point to establish confidence in subsequent components within a defined scope. A key may have been trusted when an image was released but no longer satisfy the current policy. Revocation exists to express such changes.

### 4.3 Encryption and protected keys

Conceptually, encryption takes plaintext and an appropriate key to produce ciphertext; decryption recovers the plaintext with the required key and algorithm. In a storage system, encryption normally protects confidentiality of data at rest. Its effectiveness depends on key protection, implementation, authorization and the threat model. Some encryption constructions also provide integrity, but confidentiality alone does not establish integrity or boot-image authorization. Data already decrypted for a running authorized process is not protected from every possible misuse of that process merely because the disk is encrypted.

A TPM can provide protected key operations and restrict use of particular keys or objects under configured authorization conditions. The storage encryption system typically performs bulk data encryption separately; a TPM is not the device that must process every encrypted disk byte. Key protection, availability of recovery material and data encryption policy are distinct engineering responsibilities.

## 5. Secure Boot: authorization before image execution

### 5.1 What Secure Boot does

Recall the conventional PC boot path: the firmware initializes enough resources to access an eligible boot image; a firmware boot manager selects the entry; the firmware loads and starts a compatible EFI application according to applicable policy. When UEFI Secure Boot is enforcing, covered UEFI image execution is subject to validation against the configured trust and revocation policy. This concerns UEFI drivers and boot applications within the specification's validation scope, not an automatic check of every application that might later run under the OS.

The following sequence is a functional explanation, not a universal firmware implementation or an instruction to view/change a setting:

1. Essential hardware is initialized and a boot entry becomes eligible.
2. The relevant UEFI image is located, read and assessed according to the applicable image format and policy.
3. An authorization check uses trusted signature/hash information and relevant forbidden entries. In an ordinary enforcing path, an authorized match must not be prohibited by the applicable revocation rules.
4. If authorization succeeds, the image may be executed if other loading and compatibility conditions also hold. If rejected, that attempted image must not execute under the modeled enforcing policy.
5. If another eligible entry exists, firmware boot policy may permit an alternative, as in lesson 09. An image rejection is not automatically proof that all boot paths have failed.
6. A loader may apply a subsequent OS-specific verification policy to the kernel or other boot components. Later OS protections have their own responsibilities.

The policy is implemented by trusted firmware and related software. Trust anchors, correct implementation and suitable policy maintenance matter. Firmware itself and other parts of the startup environment must be protected appropriately; Secure Boot does not magically prove the firmware is flawless.

### 5.2 UEFI trust-policy terminology (awareness only)

| Concept | Role | Do not infer |
|---|---|---|
| PK — Platform Key | Establishes platform ownership trust and governs certain authenticated policy changes. | PK is not simply the signing key for every OS loader. |
| KEK — Key Exchange Key database | Contains keys used to authorize applicable changes to image security databases. | A KEK entry does not alone authorize every executable. |
| db — authorized signature database | Contains permitted certificates/signatures or hashes as specified by policy. | A signature that verifies cryptographically is not automatically in this trust set. |
| dbx — forbidden signature database | Contains revocation information for images or signing material subject to the specification's matching rules. | Revocation is not necessarily physical deletion of the file. |
| Authenticated variables | Firmware data whose updates may require appropriate authentication under applicable modes and rules. | This is not permission to inspect or modify variables. |

This is deliberately a restricted view of UEFI policy. Other databases, image types, modes, timestamp and certificate rules exist. The terms describe policy objects, not a recipe for key management. The normal enforcing case in this lesson assumes the relevant revocation condition has already been established by the supplied report; it is not a claim about every certificate or timestamp exception. Changes to trust policy or firmware are reserved for qualified owners/administrators with recovery planning.

### 5.3 Simplified decision model for paper reasoning

Define three categorical inputs: enforcement E, positive authorization A and applicable prohibition R. Each can be yes, no or unknown. In the restricted enforcing model, if R is yes, reject; if A is no, reject for lack of authorization; if A is yes and R is no, permit subject to other boot conditions. Otherwise the evidence is insufficient. If E is no, the result is **outside this enforcing model**, not “all software will execute”; other policies and loading constraints may apply. If E is unknown, do not infer a policy result. This is a classroom rule for the cases explicitly supplied, not a complete UEFI decision algorithm.

| E | A | R | Restricted result |
|---|---|---|---|
| yes | yes | no | Permitted under stated policy |
| yes | yes | yes | Rejected: applicable revocation |
| yes | no | no | Rejected: authorization absent |
| yes | yes | unknown | Unknown |
| yes | unknown | no | Unknown |
| yes | unknown | yes | Rejected: applicable revocation |
| no | yes | no | Outside enforcing model |
| unknown | yes | no | Unknown |

Here “yes” for A means the report establishes an acceptable authorization match, not merely that a signature exists. “No” means the required match is explicitly absent, not omitted. “No” for R means the report establishes no applicable prohibition. A permitted result is an authorization decision, not proof of image launch, kernel readiness or security of later software.

### 5.4 Separate firmware and OS policy

```text
SYN: conventional UEFI PC with enforcing policy
[Trusted firmware / boot manager]
    | locate compatible image; apply firmware policy
    +-- rejected --> no launch of this image; eligible fallback if specified
    +-- permitted --> [EFI OS loader] (launch if other requirements succeed)
                          | apply stated OS verification policy
                          +-- rejected --> kernel not launched by this path
                          +-- accepted --> [Kernel] (if other conditions succeed)
                                               -> user-space initialization
```

A kernel verification result belongs to the OS loading policy in this example; do not attribute every step to the firmware Secure Boot check. A successful loader authorization does not establish that the OS found the kernel or root filesystem. An accepted image is not necessarily free of vulnerabilities. The distinction is essential when investigating an unavailable bare-metal server without inventing a cause.

## 6. Measured boot: evidence rather than an execution permission

### 6.1 Measurement flow

A measuring component calculates a digest of selected data (for example, a boot image or relevant configuration). It passes the digest to a measurement mechanism and can record descriptive metadata and digest information in an event log. Depending on platform design, measurements can be extended into TPM Platform Configuration Registers (PCRs). The measurement record can later be used as input to an integrity decision. It is not automatically a decision to allow or reject the next image.

Measurements are scoped by the platform's measurement profile and actual execution path. They need not cover every byte of every process. A component responsible for measuring must itself be suitably trusted. A recorded value without information about its origin, algorithm, event sequence and expected baseline is not a complete integrity conclusion.

### 6.2 PCRs and the extend operation

A PCR is a TPM register holding a digest-sized value for a selected hash bank. TPM 2.0 supports algorithm-dependent PCR banks; actual availability, allocation, initialization and reset semantics depend on the platform and TPM profile. We use a single symbolic PCR and a fixed hash algorithm. Do not assume all actual PCRs begin with all zeros.

The roadmap's conceptual extend formula is:

`PCR_new = H(PCR_old || digest)`

- `PCR_old` is the previous PCR value, a byte string of the chosen hash output size.
- `digest` is the supplied measurement digest appropriate to the same bank.
- `||` means concatenation of bytes in order, not a logical OR, arithmetic addition or concatenation of hexadecimal display characters.
- `H` denotes the selected cryptographic hash function.
- `PCR_new` is the new digest-sized accumulated value.

With SHA-256 as an illustrative algorithm, the previous value is 32 bytes and the supplied digest is 32 bytes. The input to the abstract extend hash is 64 bytes (512 bits); the resulting value is still 32 bytes (256 bits). This counts the concatenated message bytes, not internal hash padding or a real TPM command encoding. Calculating actual PCR values, policies and command formats is deferred.

### 6.3 Worked symbolic example: sequence matters

Suppose a synthetic measurement history begins at an explicitly stipulated state P0. Component A has symbolic digest a; component B has symbolic digest b. These symbols are placeholders for whole byte strings, not hexadecimal digits or actual measurements.

| Step | Event | Symbolic resulting value |
|---|---|---|
| 0 | Supplied initial state | P0 |
| 1 | Extend digest a | P1 = H(P0 \|\| a) |
| 2 | Extend digest b | P2 = H(P1 \|\| b) |

Substituting the first result into the second gives `P2 = H(H(P0 || a) || b)`. If the order is reversed, the final symbolic expression becomes `H(H(P0 || b) || a)`. With distinct digests and a secure hash, the resulting values are expected to differ. They are not a sum, a list of files, or simply `H(b)`. We make no claim of mathematically guaranteed uniqueness: hash collisions are possible in principle. If a sequence and initial state are identical and the same deterministic operations and algorithm are used, the resulting value is identical.

If component B is changed, the expected digest may change and the accumulated value is expected to change under the cryptographic assumptions. A legitimate software update can also change measurements. Therefore “different from an outdated baseline” is not automatically “malware.” It means a verifier must evaluate the relevant evidence and policy.

### 6.4 Event log versus PCR

| Aspect | PCR | Event log |
|---|---|---|
| Representation | Fixed-size accumulated measurement state | Sequence of event descriptions and digests, as defined by the platform |
| Role | Protected evidence input for integrity assessment | Explain and interpret the measurement sequence |
| Storage | TPM-controlled register state | Separate log maintained by measuring components/platform software |
| Information | Does not normally identify all previous individual objects by itself | Can describe the events included, subject to log completeness and validation |
| Limitation | A value alone does not express an acceptable policy verdict | Log alone is not necessarily authentic, complete or consistent |

A verifier can assess whether a log is consistent with authenticated measurement evidence by reproducing the expected accumulation under the relevant profile. That is awareness only; no log export, actual PCR replay or commands are required. A matching log and PCR establish only the checked consistency under the assumptions, not the correctness of every measured program.

## 7. TPM architecture and protected operations

### 7.1 What a TPM is and is not

TPM means Trusted Platform Module. TPM 2.0 defines a family of cryptographic functions, data structures, authorization mechanisms and measurement operations. It is a security component, not a general-purpose CPU, a substitute for RAM, a storage controller or an antivirus program. Platform and OS software interact with TPM functions through supported interfaces. The exact implementation is platform-specific.

| TPM implementation (awareness) | Conceptual meaning |
|---|---|
| Discrete TPM | Separate hardware component dedicated to the TPM function |
| Integrated TPM | TPM functionality incorporated with other semiconductor logic |
| Firmware TPM (fTPM) | TPM functionality implemented within a suitable protected firmware/execution environment |
| Virtual TPM (vTPM) | TPM functionality exposed to a virtual machine; security depends on the virtualization and trust architecture |

These implementations do not necessarily have identical physical attack resistance or assurance. Presence alone does not identify type, version, correct operation, provisioning or security policy. A virtual TPM reported inside a VM does not prove the physical host has a discrete TPM. Do not inspect identities or unique identifiers to determine implementation in this lesson.

### 7.2 TPM responsibilities and boundaries

- Protected cryptographic operations: perform supported operations subject to key/object attributes and authorization.
- Key handling: generate or protect suitable keys and restrict use under stated policy. Some objects may be represented externally in protected form; not every key is physically stored forever inside the TPM. Not every key is non-exportable.
- Measurements: maintain appropriate PCR state as selected digests are extended by measuring components. The TPM does not by itself inspect every file or decide that a program is benign.
- Attestation support: produce signed evidence using appropriate attestation keys and authorization. A separate verifier decides acceptability.

A TPM is one potential root of trust in a larger system. Secure Boot can operate without a TPM in the architectural sense; a specific OS or organizational policy may require both. A machine can have TPM functionality and not have Secure Boot enabled. Neither fact establishes encryption. A TPM is not a backup service or an automatic recovery guarantee.

### 7.3 Attestation and freshness at introductory depth

A remote verifier may need evidence of whether a host meets an expected startup policy before granting it access to a workload. **Attestation** is the presentation and evaluation of evidence about a target environment. A conceptual TPM-backed attestation includes an authenticated report of selected PCR information (often called a quote), relevant measurement log, a trusted reference policy and appropriate identity/trust validation. A verifier may send a fresh challenge (nonce) to help establish that the response is associated with the current request, rather than an old recorded response. A nonce is a value intended for one use in a relevant context; it is not an encryption key.

```text
[Verifier: expected policy + fresh challenge]
             | challenge (conceptual)
             v
[Attesting platform] -> [TPM-protected signed measurement evidence]
             |                   |
             +---- event log ----+
                                 v
[Verifier: signature/trust, freshness, log consistency, policy evaluation]
             | accepted / rejected / insufficient evidence
             v
[Separate relying-party access decision if applicable]
```

The verifier must trust the relevant attestation key or trust chain and validate the response context; a signature alone does not establish freshness or policy compliance. The log may explain which measurements were included. An integrity verdict is scoped to the evidence and policy; it cannot guarantee runtime behavior forever. Evidence not checked by a verifier remains evidence, not an acceptance verdict. Actual attestation setup, key handling and PCR policy computation are outside this module.

### 7.4 Policy-bound keys and storage encryption

A key or protected object may be associated with an authorization policy involving selected platform state. A common idea is to make certain protected data or key material usable only when authorization conditions hold. This is often discussed as sealing or policy-bound key use. Real conditions depend on the platform and encryption implementation; other factors or recovery paths may exist. A planned firmware or software update can change measured state, which is one reason organizations need approved recovery processes and policy maintenance. Do not test this by changing anything.

For a hypothetical encrypted disk, the TPM might assist in protecting access to key material while the OS storage-encryption mechanism encrypts/decrypts blocks. If the disk is not encrypted, TPM presence does not make it encrypted. If the disk is encrypted but already unlocked, the protection against an attacker operating within an authorized running context depends on other controls. The encryption system must actually be configured and operating under the applicable policy; none of that is inferred from a TPM inventory entry.

## 8. Integrate the three paths without conflating them

The following original functional diagram identifies the three separate responsibilities. Its lines represent conceptual relationships, not literal wiring or a command sequence.

```text
Enforcement path (illustrative UEFI plus OS policy)
firmware trust policy -- authorize boot image? --> loader -- OS policy --> kernel
                              | reject
                              +--> do not execute that image under model policy

Measurement path (separate, may run alongside enforcement)
measuring component -> digest of selected object -> extend TPM PCR
                    -> event record (separate log)
TPM-protected evidence + log + trusted baseline -> verifier's integrity decision

Encryption path: protected key handling (may involve TPM) -> encryption system
                -> confidentiality of stored data under stated threat model
```

| Mechanism | Main question | Typical output or effect | Not established by that alone |
|---|---|---|---|
| Secure Boot | Is this covered boot image authorized under policy? | Permit or reject attempted image | Encryption, absence of bugs, actual service readiness |
| Measured boot | What selected objects/configuration were measured? | Digest history and event records | Execution prevention or accepted integrity verdict |
| TPM | Can security-sensitive operations/evidence be protected? | Key operations, PCRs, attestation support | Encryption enabled, all firmware trustworthy |
| Encryption | Is data confidentiality protected under stated assumptions? | Ciphertext and authorized decryption path | Which loader ran, system availability, malware absence |

These mechanisms can be deployed together or in different combinations. Measurement and authorization may occur alongside one another, but a platform's measurement path must not be drawn as an automatic rejection branch unless a separate enforcing policy is explicitly provided. A TPM may support encryption but is not itself the bulk-encryption system. The exact order of measuring and checking depends on implementation.

## 9. Worked cases and evidence reasoning

### 9.1 Original synthetic report S

SYN: UEFI Secure Boot enforcing; loader signature authorized and not revoked; OS verifies its kernel in this model; TPM present; measured boot log available; full-disk encryption unknown.

Reason one input at a time. The enforcing policy and authorization/no-revocation evidence support permission for the loader. The stated OS verification supports acceptance of the kernel under that OS policy. Both can launch if loading and other requirements hold; an authorization result is not an observed launch. The TPM is reported present. A measured boot log is available but no verifier verdict is given. Full-disk encryption remains UNKNOWN. Malware absence, absence of vulnerabilities and future application readiness are not established.

Now consider the second image, explicitly revoked under the same enforcing policy even though it was previously trusted. It is rejected for this attempted launch. No conclusion follows about other eligible entries, unless fallback policy is also supplied. Changing the digest of a measured object is expected to change the accumulated measurement under the stated cryptographic assumptions; the verifier might flag the difference. Measurement alone does not require blocking the image.

### 9.2 Original synthetic report T

SYN: TPM present, Secure Boot status not exposed.

Only TPM presence is reported. Secure Boot status, actual authorization result, recorded measurements, verifier verdict and encryption remain UNKNOWN. It is equally incorrect to label Secure Boot “enabled” or “disabled” using only this report. Record what is actually supplied rather than constructing an attractive but unsupported trust chain.

### 9.3 Comparative worksheet

| Evidence/result | Report S | Report T |
|---|---|---|
| Firmware Secure Boot | Enforcing (SYN) | UNKNOWN |
| Loader permitted | Yes under stated conditions (CALC/reasoning) | UNKNOWN |
| Kernel verification | Stipulated OS verification | UNKNOWN |
| TPM presence | Present (SYN) | Present (SYN) |
| Measured boot log | Available (SYN) | UNKNOWN |
| Accepted integrity verdict | UNKNOWN | UNKNOWN |
| Encryption | UNKNOWN | UNKNOWN |
| Complete system safety | Not established | Not established |

The worksheet is not a survey of real computers. An evidence report can be internally coherent yet incomplete. Treat UNKNOWN as a first-class result, not a value to fill with guesswork. “Not established” describes an inference limit and is not an assertion that the property is false.

### 9.4 Integration with module fixtures

These are exact selected inputs from the shared roadmap; G is guided, I is independent and P is assessed. Do not use these case names for observations from your own machine. The final fresh mastery fixture remains reserved for the module assessment.

| Field | Supplied model assumption |
|---|---|
| Boot | UEFI, Linux/systemd; entry A missing, B authorized, policy permits fallback to B, kernel and optional initramfs available, root available, services ready |
| Security | Secure Boot enforcing; entry B authorized/not revoked, loader verifies kernel under stated OS policy; TPM present; measured-boot evidence assumed recorded; encryption unknown |

In G, the first boot entry is missing; the second is allowed under the given policy. The rest of the startup is stipulated successful. The recorded measurements and TPM presence do not establish an accepted verifier verdict. Encryption remains unknown. In I, the valid UEFI entry and kernel launch are supplied, but the root filesystem is unavailable. Secure Boot status and measured boot are not exposed, TPM is reported present and encryption is unknown. Do not call the root failure a Secure Boot rejection or a TPM fault without evidence.

| Input | Synthetic data, not vendor specs |
|---|---|
| Boot path P1 | UEFI checks complete, policy tries primary EFI loader; signature accepted; OS loader verifies kernel; kernel and optional initramfs start, root available, real-root services ready |
| Boot path P2 | UEFI checks complete, policy attempts only same entry, image revoked according to active policy; no eligible fallback; no launch of rejected loader; downstream status unknown/not reached in this run |
| Security | Secure Boot enforcing in both runs; TPM present; selected measurement recorded in P1; no verifier verdict; encryption UNKNOWN |

P1 and P2 are distinct runs, not a time series within one boot. Under P2's explicitly enforcing policy the revoked image does not launch and no eligible fallback exists. Kernel and services are not reached by that path; do not invent a measurement or verifier verdict in P2 from P1. In both cases encryption is UNKNOWN. The assessed project will require separate enforcement, measurement and key/encryption reasoning, not real security changes.

## 10. Platform-specific behavior and safe observation

UEFI Secure Boot is an architectural mechanism, not a single user-interface implementation. The learner must identify platform and scope before interpreting a status field. A Windows UEFI PC and a Linux UEFI PC can both use firmware image authorization while applying different OS verification policies. Windows terminology includes Secure Boot and Trusted Boot, which describe distinct parts of the Windows startup protection architecture; do not automatically rename all verified OS loading as Windows Trusted Boot. On Apple silicon, startup begins with Boot ROM and uses platform-specific verified boot and security policies. Do not assume generic PC UEFI variables or TPM status interfaces describe that platform. A VM may expose a guest firmware and vTPM; guest status does not establish host status. A container normally shares a host kernel and is not evidence of a separate physical boot chain.

### 10.1 Optional Windows observation (not required)

On an owned or authorized Windows desktop, if the already-present System Information utility is accessible normally, search Start for System Information (`msinfo32`). Read only the **BIOS Mode** and **Secure Boot State** fields, if displayed. Do not export a report, copy other fields, enter firmware settings, or launch any security controls. The Windows Security app's Device security overview may show a Security processor section; if visible, note only the broad categorical presence/status, without opening management, troubleshooting, key or identifier pages. If a field is unavailable, report UNKNOWN. Stop at any warning, unexpected prompt or permission requirement. The purpose is to distinguish reported status from inferred security, not to audit a device. One tool pass and at most one non-sensitive repeat; each attempt under two minutes, combined optional live work within the module's 15-minute budget.

| Existing categorical field | Supported conclusion | Unsupported conclusion |
|---|---|---|
| BIOS Mode = UEFI | OS reports UEFI boot mode | Secure Boot necessarily enforcing |
| Secure Boot State = On | OS reports Secure Boot enabled for its exposed environment | All software trustworthy; all data encrypted |
| Secure Boot State = Off | OS reports Secure Boot off | TPM absent, device compromised |
| Secure Boot State not exposed | UNKNOWN | Automatically disabled |
| Security processor reported present | TPM/security processor presence as reported, when identified | PCR verdict, exact physical implementation or encryption enabled |

No Linux or macOS live observation is necessary for this lesson. Linux EFI environment visibility (from lesson 09) is not Secure Boot enforcement evidence. Do not run commands to inspect firmware variables, TPM or logs. On Apple silicon, retain the platform-specific model and use paper examples rather than equating its security with UEFI PC terminology. If the device is managed or unavailable, use S/T entirely on paper, with equal competency credit.

### 10.2 Evidence worksheet (blank for learner)

| Field | Learner entry |
|---|---|
| Date and environment (physical/VM/container/unknown) | ___ |
| Mode (SYN paper or optional OBS) | ___ |
| Tool/fixture and scope | ___ |
| Reported categorical field, if permitted | ___ |
| Supported conclusion and assumptions | ___ |
| Unknowns and unsupported inference | ___ |
| Safety boundaries honored? | ___ |
| Correction/retest plan | ___ |

Do not write device identities, full screenshots, actual log entries, keys or personal security settings beyond necessary categorical status. All entries are initially blank. On a paper path record SYN, and label derived outcomes CALC. If no status is available, record UNKNOWN rather than attempting another tool or changing a configuration.

## 11. Engineering trade-offs and applications

| Design concern | Benefit | Limitation / trade-off |
|---|---|---|
| Image authorization | Helps prevent covered unauthorized boot image execution | Policy must be correctly established and maintained; compatibility and availability can be affected |
| Measurement and attestation | Supports evidence-based provisioning or access decisions | Requires trusted measurement, reference policies, verification and freshness; updates can affect baseline |
| TPM-protected key use | Limits certain unauthorized key operations under policy | Implementation and authorization matter; recovery and migration require appropriate design |
| Storage encryption | Protects confidentiality of stored data under its threat model | Key recovery and running-system access matter; does not alone establish authenticity |
| Separation of responsibilities | Allows independent evidence and enforcement controls | More components, dependencies and operational complexity |

An enterprise AI platform may need to decide whether a GPU host meets an approved software and firmware baseline before sensitive workloads are assigned. A model-serving node may have an approved boot chain and still run an unsafe model or expose an insecure API. Conversely, a host with missing attestation evidence should be classified as unverified under that policy rather than assumed compromised. Workload admission, identity, least privilege, network controls, secret protection, software supply-chain controls, application testing, AI safety evaluation and ongoing monitoring remain separate disciplines. Those controls must not be conflated with Secure Boot or a TPM.

For data engineering, encrypted storage supports confidentiality of datasets under stated conditions, while integrity and access policies still matter. For DevOps and SRE, the boot boundary helps distinguish policy rejection from root-filesystem or service readiness issues. For ML platform and AI infrastructure engineering, trustworthy base images and evidence about hosts are part of provisioning; a GPU driver being signed does not establish runtime compatibility or performance. For distributed systems, a remote integrity decision has a trust and freshness boundary and does not establish application correctness. Advanced implementations belong in later security, cloud and platform engineering topics.

## 12. Guided paper-based practical activities

Use pen and paper or text diagrams in the existing learning workspace. No actual boot or security operation. For each activity, predict first, draw or calculate, compare the answer, record the discrepancy and rebuild it independently. Preserve a dated record in [learning-notes.md](learning-notes.md).

### Activity A — draw the three security paths

1. Draw a firmware policy, a loader and a kernel. Mark authorization as a decision and draw a rejected-image branch. Identify the later OS policy separately.
2. Draw a measuring component, digest, PCR and separate event log. Connect them to a verifier with an expected baseline and a freshness check where applicable.
3. Draw protected key handling, a storage encryption mechanism, and stored ciphertext. Annotate confidentiality assumptions.
4. Under each map, write one output and one limitation. Explain why the measurement arrow is not the authorization arrow.

Expected check: all three flows are distinct, endpoints are named, rejection applies to the attempted image, a verifier—not the PCR itself—makes an integrity decision, and the TPM assists key protection rather than automatically encrypting the disk.

### Activity B — classify and compare original reports

Reconstruct S and T from section 9 without reading the worksheet. For each, identify enforcement, image decision, TPM, recorded evidence, verifier verdict and encryption. Add the revoked second-image case. Explain why the expected authorization result is conditional on the report and why log availability is not a verdict. Use SYN/UNKNOWN labels. Expected key: S loader permitted subject to other conditions, kernel verification stipulated, TPM present, log available, no integrity verdict or encryption evidence; second image rejected. T supports only TPM presence. Compare these with the section 9 worksheet.

### Activity C — symbolic measurement and units

On paper, take a fixed initial state X and supplied distinct symbolic digests u and v. Write the two extend steps in order, then reverse the order. If the selected algorithm has 256-bit digests, determine byte lengths of each input and output. Explain why the event log is separate and why an unexpected state requires evaluation rather than automatic rejection.

Expected: `H(H(X || u) || v)` versus `H(H(X || v) || u)`; 32 B per digest, 64 B concatenated input, 32 B output. Different order is expected to yield different state, not guaranteed distinct by a proof of no collisions. No actual PCR value is calculated.

### Activity D — evidence triage and safe status-only alternative

Choose the paper path by default. Given a fictional UEFI report with a visible TPM and an omitted Secure Boot field, fill the worksheet. Add a fictional explicit On field and explain what new evidence it supplies. Compare the case to the optional Windows observation route without running any utility. If choosing optional observation, follow section 10 limits and keep it separate from the paper report. Never interpret missing fields as Off. If a prompt or warning appears, stop. Expected: categorical report only; no assertion of encryption, accepted attestation or malware absence. Paper and live paths have identical mastery requirements.

## 13. Common mistakes and corrections

| Mistake | Correct reasoning |
|---|---|
| Secure Boot is measured boot | Authorization and evidence recording are separate. |
| TPM means encrypted disk | TPM presence is not evidence of encryption configuration. |
| Every signature is trusted | Valid signatures still require accepted trust and policy. |
| Revoked image has been deleted | Revocation denies applicable execution; bytes may remain on storage. |
| Secure Boot validates every application | Its firmware validation scope is limited; later OS controls differ. |
| Secure Boot requires a TPM universally | The architectural mechanisms are separate; a particular product may require both. |
| A hash is encryption | A hash produces a digest; encryption protects data through reversible authorized decryption. |
| A PCR is just the last file hash | A PCR extends accumulated state from a history. |
| Concatenation means OR | `\|\|` is ordered byte concatenation here. |
| All PCRs start at zero | Initialization varies by PCR and platform. |
| A log is automatically authentic | Logs require consistency, authenticity and policy assessment. |
| Measurement change proves malware | Expected changes may come from legitimate updates; evaluate against policy. |
| A signed quote proves current compliance | Trust, freshness, evidence consistency and reference policy also matter. |
| Missing status means disabled | Missing evidence is UNKNOWN. |
| Loader permitted means application ready | Loading, kernel and services are additional conditions. |
| Encrypted storage protects every running process | Confidentiality depends on key access, threat model and runtime controls. |
| Successful verification means zero risk | Verification has scope, trust assumptions and implementation limitations. |
| Testing security means clearing keys or rebooting | This lesson uses only paper cases or permitted categorical observations. |

## 14. Independent knowledge assessment

Hide the answer key. Use original explanations and diagrams; do not simply repeat the phrases from the tables. Twelve questions cover conceptual, symbolic, evidence and operational reasoning.

| ID | Question |
|---|---|
| Q01 | Explain integrity, authenticity, authorization and confidentiality using a boot image and a dataset. |
| Q02 | A SHA-256 digest is 256 bits. Calculate its byte and hex-digit lengths; explain why it is not encrypted input. |
| Q03 | Explain PK, KEK, db and dbx at awareness level; distinguish policy management from image authorization. |
| Q04 | A previously accepted image is now explicitly revoked under an enforcing policy. What happens? If another eligible image exists, what further evidence is needed? |
| Q05 | Draw all three security paths; mark which component makes the authorization and integrity decisions. |
| Q06 | Expand `PCR_new = H(PCR_old \|\| digest)` for two digests d and e in order. Explain the expected effect of reversal and the meaning of concatenation. |
| Q07 | Explain why a separate event log and protected PCR evidence are useful together. What cannot be concluded from log availability? |
| Q08 | Compare TPM-backed key protection with encryption; describe discrete, integrated, firmware and virtual TPM awareness. |
| Q09 | Explain an attestation verifier's role, trust requirements and freshness challenge. Why is a quote alone insufficient? |
| Q10 | Classify these five original statements: only trusted boot images permitted; selected component digest recorded; key operations protected; storage data unreadable without key; entire system safe. |
| Q11 | Compare original reports S and T; list what is reported, what can be conditionally inferred and what remains unknown. |
| Q12 | Describe a safe status-only workflow or paper alternative. Explain four limitations of the security mechanisms, and connect one to an AI host deployment decision. |

### 14.1 Answer key — open only after independent attempt

**Q01.** Integrity concerns bytes relative to expected data; authenticity concerns evidence of origin relative to a trusted key; authorization concerns policy permission to execute; confidentiality concerns keeping the dataset unreadable to unauthorized parties. A trusted signature and disk encryption solve different problems.

**Q02.** 256/8 = 32 bytes; 256/4 = 64 hexadecimal digits. A fixed-length digest is not a reversible ciphertext and the digest output size does not describe the input file size.

**Q03.** PK represents platform ownership trust; KEK is used for applicable authenticated policy updates; db carries authorized image trust entries; dbx carries forbidden/revocation information. Exact policy rules vary. None of these definitions authorizes the learner to read or modify them.

**Q04.** Reject the attempted revoked image in the specified enforcing model even if it was once trusted. Need evidence of an eligible fallback entry, policy permitting its use and its applicable authorization/launch conditions. Do not infer complete boot failure solely from one rejection.

**Q05.** Firmware policy to loader to OS kernel verification; distinct measurement component/digest/PCR and event log to verifier; protected key use to encryption to data confidentiality. Mark rejection and conditional later launch, and separate verifier's decision from measurement recording.

**Q06.** `H(H(P0 || d) || e)`, reversed `H(H(P0 || e) || d)`. The order is significant and a secure hash is expected to produce different final state with distinct sequences, subject to collision caveats. `||` concatenates bytes in order, not display strings or an OR operation.

**Q07.** PCR is compact accumulated protected state, log describes measured events. A verifier needs trustworthy evidence, log consistency, freshness where applicable and an expected policy. Log existence does not establish policy acceptance, enforcement or all-system integrity.

**Q08.** TPM provides protected security operations, while a storage-encryption system protects data under its own policy. Discrete is separate hardware; integrated shares packaging/logic; firmware provides TPM function in a protected environment; virtual exposes TPM functionality to a guest. Presence alone does not establish protection or encryption.

**Q09.** A verifier evaluates trusted signed measurement evidence, relevant log and expected baseline. A fresh challenge helps prevent acceptance of stale evidence in the current request when correctly bound and verified. A quote does not guarantee an acceptable baseline or future runtime behavior.

**Q10.** In order: enforcement under specified policy; measurement; TPM capability; encryption confidentiality objective under assumptions; unsupported claim of complete safety.

**Q11.** See the S/T worksheet. S supports conditional loader and kernel authorization under supplied policies, reported TPM and measured log, not encryption or verified integrity. T supports only reported TPM presence. Unknown cannot be replaced with a positive or negative status without evidence.

**Q12.** Paper-only or existing categorical Windows fields under permission, no export, no changes, stop on prompts and respect all limits. Four valid limitations include: signed code may have bugs; measured evidence requires evaluation; TPM presence does not establish encryption; Secure Boot covers only applicable boot images and not later model/app behavior. Example: AI host admission may require independent attestation, runtime controls and workload checks; a TPM inventory is insufficient.

## 15. Fresh mastery and remediation

Attempt without the worked keys. These lesson-specific cases are new; they are not the reserved module-level final assessment.

**Case U (SYN):** A conventional UEFI PC reports an enforcing policy, an applicable trusted authorization match for loader L, and no applicable revocation. It also reports TPM absent. The OS loader successfully launches but its own policy rejects the kernel. No measured boot log or encryption field is reported. Draw the enforcement and separate measurement/key paths, mark exactly where this run stops, identify which fields are known and unknown, explain why the loader can be permitted without a TPM and list four unsupported security claims.

**Case V (SYN):** A virtual machine reports a vTPM, measurement evidence for two events and no verifier verdict. Secure Boot state is not exposed. The supplied event digests are q and r, using a 256-bit algorithm, starting from symbolic state Y. The VM report says its loader was launched but gives no kernel or service result. Explain whether the boot is known authorized, whether data is encrypted, what the two symbolic extends mean and how the verifier could assess the evidence. Draw separate paths without filling in missing events. State why the guest evidence cannot be promoted into physical host evidence.

**Fresh-case key (hide first):** U: firmware allows L under the model; L actually launches as stipulated; kernel rejected by OS policy, no kernel launch by this path, root/services not reached. TPM absent is compatible with UEFI image enforcement. Measured boot and encryption unknown; no malware-absence, integrity verdict, complete platform safety or application-ready conclusion. V: vTPM and measured evidence supplied, loader launch supplied, authorization/enforcement, encryption, integrity verdict and later startup unknown. Symbolic value `H(H(Y || q) || r)`; 32-byte digests and 64-byte extend input, 32-byte result. Verifier needs trust, relevant log, freshness and applicable policy; guest evidence is scoped to guest. No actual values or live security changes.

| Mastery gate | Score 2 requires | My score |
|---|---|---|
| M1 — foundations and distinctions | Explain enforcement, measurement, TPM and encryption plus hash/signature difference independently. | Pending |
| M2 — architectural reasoning | Draw the three separate paths, including rejection, measurement evidence and key protection. | Pending |
| M3 — original cases and evidence | Classify all five statements correctly and compare both S/T reports without unsupported conclusions. | Pending |
| M4 — transfer and limitations | Correctly solve U/V, explain symbolic extends and at least four distinct limitations. | Pending |
| M5 — safe operation and communication | Describe a safe categorical status-only or paper route, record evidence correctly and explain a downstream use case. | Pending |

Scoring: 0 = unable, 1 = partial or assisted, 2 = independent, correct and explained. Each gate must reach 2; do not average away a missing gate. Safety and evidence integrity are separate vetoes. Never claim a learner score without assessment. If an error occurs, retain the original response, name the misconception, correct the model, and retest using new inputs. Example retest: a reported enforcing policy with authorized match unknown and revocation explicitly absent; a TPM absent field and an available measurement log; distinguish unknown permission from measured evidence. Do not use real tools to resolve the hypothetical values. Revisit after 1–3 days, and before module 19, as specified by the cumulative notes. Keep the original notes and a dated correction.

## 16. Summary and downstream handoff

A reliable engineering explanation separates authorization (whether a covered image is allowed), measurement (what selected startup objects were recorded), TPM operations (protected security functionality), and encryption (data confidentiality under stated assumptions). The same trusted startup design can use all four, but evidence about one mechanism cannot be silently promoted to proof of another. This matters for server provisioning, cloud workload placement, driver readiness, infrastructure compliance and enterprise AI system governance. The next lesson changes focus from logical trust to electrical and thermal reliability; security state is not evidence of power consumption or temperature.

Before proceeding, complete the topic entry in [learning-notes.md](learning-notes.md), including your own explanations, three diagrams, S/T reasoning, uncertainties, correction history, and genuine scores. Consult the [module README](README.md) for the module scope and progression rules. Return to lessons 09–10 if the firmware/loader/kernel boundary is unclear.

**Next lesson:** [12-power-supply-cooling-thermal-throttling-and-power-states.md](12-power-supply-cooling-thermal-throttling-and-power-states.md). Proceed only when the current lesson's competencies and safety requirements are satisfied and the next lesson is available.
