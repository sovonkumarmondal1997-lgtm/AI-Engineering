# 07 — Disk Encryption and Data at Rest

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C04-Networking, Security and Reliability/`  
**Module:** `14-Computer-Security-Privacy-and-Reliability/`  
**Lesson:** 07 of 12 — Theoretical foundation with safe lesson-level practice

## 1. Introduction and learning objectives

Imagine that you are developing a machine learning application on a laptop. The laptop contains source code, a small training dataset, a model artifact and notes about an experiment. You have a strong operating-system login password. One day the laptop is lost while it is powered off.

Does the login password alone establish that an unauthorized person cannot read the stored files? No. A login mechanism controls access through the operating system. If the underlying storage contains unencrypted data, someone with physical access might be able to read that data through a different environment without using the ordinary login interface. Encryption addresses a different part of the security problem: protecting the stored representation of the data itself, provided the necessary decryption capability remains protected.

Now imagine that the same laptop is running, the encrypted volume is unlocked, and a program that you are authorized to run reads the dataset. The operating system can deliver usable data to that program. If the program becomes compromised, disk encryption alone may not prevent disclosure. The protection depends on the threat, the device state, the key protections, the data location and the software's authority.

This lesson builds on the cryptographic concepts from lesson 06. You will learn how operating systems use encryption in storage systems, why recovery credentials matter and what conclusions you can safely draw from an encryption status indicator. The goal is defensive literacy, not performing a disk-encryption deployment.

### 1.1 Prerequisites and readiness

| Earlier learning | Knowledge to recall |
|---|---|
| Module 06 — Storage devices and data persistence | HDDs and SSDs retain stored data without continuous power; storage failure can destroy availability. |
| Module 07 — Motherboard, buses, devices and system boot | Firmware initializes hardware and participates in loading the operating system. |
| Module 10 — Filesystems | Files and directories map to underlying storage; permissions and content are distinct. |
| Module 05 — Memory | RAM contains working data; some operating systems may also write memory-related data to storage. |
| Module 13 — Networking | Data can move between devices over a network. |
| Lessons 01–03 | CIA, threat modeling, authentication, authorization and least privilege. |
| Lessons 04–06 | Credential handling, secrets, encryption, decryption, hashing and authenticity. |

The primary roadmap prerequisites are modules 06, 07, 10 and lesson 06. The remaining entries are useful conceptual connections, not additional mandatory prerequisites. No Python, administrator access, additional hardware or software installation is necessary.

Before beginning, answer these questions:

1. What is the difference between RAM and persistent storage?
2. Does a file's permission setting transform its content into ciphertext?
3. What is the difference between encryption and hashing?
4. Why does an operating system need access to usable file content when an application opens a document?
5. Why does a backup need protection of its own?

Expected reasoning: RAM normally holds working data and loses ordinary volatile contents when power is removed, whereas persistent storage retains data; permissions govern access and do not necessarily encrypt bytes; encryption supports authorized decryption while a hash produces a digest; an application must receive readable data to process it in an ordinary computing environment; a backup is another copy with its own location, access rules and failure risks. Revisit the appropriate prerequisite if you cannot explain these distinctions.

### 1.2 Learning objectives

By the end of this lesson, you should independently be able to:

- Identify data at rest, data in transit and data in use in a computing workflow.
- Explain why a login password and disk encryption provide different protections.
- Distinguish physical disks, partitions, logical volumes and file-level encryption.
- Trace how plaintext is written to an encrypted storage layer and returned to authorized software.
- Distinguish a volume encryption key, an unlock credential and a recovery mechanism.
- Explain the purpose of hardware-backed key protection without assuming all devices implement it identically.
- Compare the risks of a powered-off protected device, a sleeping device and an unlocked system.
- Recognize that backup media, temporary data and external copies need separately verified protection.
- Interpret a permitted read-only encryption status observation without claiming a complete security assessment.
- Design a fictional recovery custody plan that protects confidentiality while preserving authorized recoverability.

### 1.3 Mandatory scope and safety contract

Use only synthetic examples and an authorized device if optional observation is permitted. This lesson does not require encryption to be available, enabled or configured on your computer.

- Do not turn encryption on or off, suspend protection, decrypt a drive, change passwords or PINs, modify firmware, clear a TPM, repartition storage, create encrypted volumes or alter recovery settings.
- Do not reboot, sleep, hibernate, remove disks or change device state for an experiment. Device-state comparisons in this lesson are paper scenarios.
- Do not request administrator/root elevation, enter `sudo`, open recovery-key displays, retrieve or export keys, access real vaults or inspect actual confidential files.
- Do not photograph or share recovery information, device identifiers, account names, disk serial numbers, screenshots or raw diagnostic output.
- Do not install utilities or use external services merely to complete the activity. A paper alternative is provided.
- Stop if an operation requests elevation, a password, a recovery key, a setting change, an installation or other action outside your authorization. Record `Restricted / not observed` instead of bypassing the restriction.
- If a genuine recovery prompt or suspected compromise occurs, stop the learning exercise and use the authorized owner's support or incident process. Do not improvise repairs.

All examples, diagrams and status records below are illustrative unless you explicitly perform and document a permitted observation. No live encryption or recovery procedure is necessary.

## 2. The three states of data

### 2.1 Data at rest

Data at rest is data stored rather than currently being transferred or actively processed in the operation under consideration. Common examples include a saved text file on an SSD, a model checkpoint on a hard disk, a database file, an external backup drive, a downloaded archive and a stored cloud object.

The word *rest* describes the data's role or state; it does not mean that the device must be powered off. A file stored on a running laptop is still a stored copy. Reading that file can produce an additional copy in RAM, and uploading it can produce bytes moving across a network. The same information can therefore exist in more than one state simultaneously.

### 2.2 Data in transit

Data in transit is data moving between endpoints, for example between a browser and a server, or from a laptop to a network backup destination. Encryption of a disk does not automatically encrypt network communication. A secure transport protocol such as TLS protects an appropriate connection under its own authentication and cryptographic assumptions.

When a document is uploaded from an encrypted laptop, the storage layer may first decrypt the bytes for the uploading application. The network protocol then determines how those bytes are protected on the connection. The receiving service determines how its stored copy is protected.

### 2.3 Data in use

Data in use is data being processed by a CPU, GPU or other computing component. A training process, for example, may read a dataset into memory, transform it and calculate gradients. In ordinary systems, this typically requires the relevant data to be available in a usable form to the authorized program. Disk encryption does not automatically protect that plaintext from every process that has access to it.

| Data state | AI engineering example | Relevant protective mechanisms (illustrative) |
|---|---|---|
| At rest | Model file saved on a laptop SSD | Storage encryption, key protection, access control, backup protection |
| In transit | Model artifact transferred to a server | Authenticated secure transport and endpoint authorization |
| In use | Training batches held in memory | Process isolation, least privilege, controlled execution and appropriate memory protections |

These are complementary protections, not mutually exclusive choices. Specialized techniques for protecting computation are outside this foundational lesson.

### 2.4 Trace the same information through three states

```text
                     Laptop                            Server
              +------------------+              +------------------+
At rest       | encrypted volume |              | stored artifact  |
              +---------+--------+              +---------^--------+
                        | authorized read                 | write
                        v                                 |
In use        | application/RAM  |                | receiver/RAM   |
              +---------+--------+                +-------^--------+
                        |                                 |
In transit              +----- protected connection ------+
```

Each arrow crosses a distinct security boundary. The receiving server's storage encryption is not inherited from the laptop. The application may also create logs, cached files or temporary copies, which need their own analysis. A disk-encryption label on one device is not a statement about every copy of the data.

**Quick check:** If a file is encrypted at rest but an application sends it as ordinary readable data over an unprotected connection, which state needs additional protection? The in-transit state, as well as any receiving stored copy whose protection is unknown.

## 3. Why storage encryption is necessary

### 3.1 Login protection versus offline storage protection

Recall that authentication establishes confidence in an identity and authorization determines permitted actions. An ordinary OS login and filesystem access control operate through software and hardware enforcement mechanisms within the running system. They are essential, but they do not necessarily transform stored file bytes.

Storage encryption changes the stored representation using a cryptographic key. Without the required decryption capability, protected ciphertext should be computationally impractical to recover into plaintext under the relevant cryptographic and threat-model assumptions. This is not an absolute guarantee: weak credentials, exposed keys, implementation vulnerabilities, an unprotected copy or a system already unlocked can change the outcome.

```text
Unencrypted storage (conceptual)         Encrypted storage (conceptual)

Normal login --> OS --> file bytes       Normal unlock --> key protection
                           ^                                  |
                           |                                  v
Offline access may ------> data          Authorized OS --> usable bytes
read stored bytes                              ^
                                               |
                                      Protected ciphertext on disk
```

The left diagram illustrates why an ordinary login alone is insufficient for some offline threats. The right diagram assumes properly configured encryption and protected decryption capability. It does not suggest that a protected device is invulnerable.

### 3.2 The threat model

An offline-access threat is a situation in which someone tries to read or manipulate stored data outside the expected authorized running system. Physical loss or theft of a powered-off device or detached storage medium is a common motivating scenario. The appropriate response is to design protection before a loss, not to experiment with unauthorized access afterward.

| Asset | Threat or failure | Potential CIA impact | Suitable complementary control |
|---|---|---|---|
| Confidential dataset on a laptop | Loss of protected powered-off device | Confidentiality | Storage encryption and protected unlock mechanisms |
| Same dataset while a program is running | Compromised program reads permitted files | Confidentiality, integrity | Least privilege, trusted software and process isolation |
| Model weights | Accidental file alteration | Integrity | Trusted expected digest, versioning and verified restore |
| Entire laptop storage | Hardware failure | Availability | Independent backup and recovery verification |
| Recovery credential | Accidental disclosure or loss | Confidentiality or availability | Secure custody, approved access and recovery planning |

Encryption is primarily a confidentiality control for this lesson. It may be part of broader security mechanisms, but ordinary storage encryption does not by itself prove the integrity or authenticity of the data or preserve its availability.

### 3.3 Defense in depth

For a workstation, layered protection means that no single control is expected to address all threats. For instance, encryption can reduce disclosure risk when the device is lost; authentication and least privilege restrict ordinary access; software maintenance reduces known vulnerabilities; backups support recovery; and privacy-aware evidence handling prevents diagnostic disclosure.

A learner who identifies an encrypted volume should still ask:

1. Which data is covered?
2. Which threat is being considered?
3. Is the volume currently unlocked?
4. How is the decryption capability protected?
5. Are there external or backup copies?
6. What evidence actually establishes the answer?

These questions will guide the later workstation audit.

## 4. Storage-encryption boundaries and types

### 4.1 Disk, partition, volume and filesystem

A physical disk or storage device contains addressable storage blocks. A partition is a defined region of a storage device. A volume is a logical storage unit presented to the operating system; depending on the storage architecture, it may correspond to a partition, a virtual disk, an aggregate of devices or another arrangement. A filesystem organizes files and directories within a storage unit.

These terms are related but not interchangeable. The scope of encryption must be established at the correct layer.

```text
Application:      dataset.csv / model.bin / logs
                         |
Filesystem:       files, directories, metadata
                         |
Logical volume:   addressable storage blocks
                         |
Encryption layer: protected block representation (when configured)
                         |
Physical storage: SSD / HDD / virtual storage backing
```

This is one common conceptual arrangement for block-level encryption. Actual layering varies by operating system, filesystem, storage controller and hardware implementation. File-level encryption instead applies a protection boundary at a higher layer. Hardware storage encryption can operate below the host's normal block interface.

### 4.2 Full-disk or volume encryption

The term full-disk encryption (FDE) commonly describes protection of broad disk or volume storage contents, rather than encrypting selected individual files. In real implementations, a product may protect an OS volume or selected partitions, not literally every byte on every connected device. Boot components, EFI system partitions, recovery areas or other volumes may have different protection. Some platforms use separate integrity and verified-boot mechanisms for system components.

The important question is not merely whether a product is called FDE, but which storage areas are encrypted, whether protection is active and how access to those areas is controlled.

Volume encryption is useful because applications can ordinarily use familiar file APIs without independently encrypting every document. The storage layer handles the conversion to and from protected blocks. The benefit is broad coverage of the selected volume, including many intermediate files written to it. The limitation is that, when the volume is unlocked, normal access is governed by the OS and application permissions rather than by a separate per-file volume unlock.

### 4.3 File and folder encryption

File-level encryption protects selected files or file contents. Folder-level products may apply encryption policies to files within a directory. Depending on implementation, filename and other metadata protection may differ, and temporary copies may be created outside the encrypted boundary.

An encrypted archive or application-managed encrypted document is another useful conceptual example. It can preserve encryption when the encrypted artifact is copied to another device, provided it is copied in its protected form. An ordinary file copied from an unlocked encrypted volume is usually delivered as plaintext to the copying application; the destination's controls determine how it is stored there.

### 4.4 Virtual disks and removable storage

A virtual disk is a logical disk backed by a file or storage service. Encrypting the host drive can protect the virtual disk file while that host storage is locked. It does not establish that the guest virtual machine's data is protected if the virtual disk is exported in readable form. Encryption inside a guest can protect its own virtual storage under different assumptions. Detailed virtualization is reserved for the later module.

USB drives, memory cards and external SSDs are separate storage locations. A laptop's internal disk encryption does not automatically cover them. A removable encrypted volume also needs an unlock method, compatible authorized recovery tools and its own key-custody plan.

| Mechanism | Typical protection boundary | Advantage | Limitation to consider |
|---|---|---|---|
| Full-disk/volume encryption | Selected volume or broad disk areas | Transparent, broad coverage of stored data | Unlocked access; actual covered regions vary |
| File/folder encryption | Selected objects or directory policies | More targeted protection | Metadata, temporary files and other copies may escape scope |
| Encrypted virtual disk | Virtual storage container | Protects a portable or guest storage boundary | Host and guest trust boundaries differ |
| Removable-drive encryption | Selected external storage | Helps protect a lost external drive | Compatibility and separate recovery credentials |
| Application-level encryption | Specific records or artifacts | Protection can follow data across storage systems | Application must handle key access and safe processing |

These are choices that can be combined. This lesson teaches the distinctions; it does not prescribe a deployment for your device.

## 5. How encrypted storage works internally

### 5.1 Plaintext, ciphertext and blocks

Recall from lesson 06 that encryption is a reversible cryptographic transformation under an appropriate key. Plaintext is the data before encryption (or after authorized decryption); ciphertext is the encrypted representation. A symmetric storage encryption mechanism uses secret key material for encryption and decryption.

A storage system commonly works with blocks or sectors rather than treating every large file as a single cryptographic operation. When an application changes part of a file, the filesystem and lower storage layers manage the affected blocks. Storage encryption designs support efficient reading and writing of protected data at these locations.

For a conceptual block cipher mode that uses storage-position information, we can represent the relationship as:

```text
C = Encrypt(K, position, P)
P = Decrypt(K, position, C)
```

`P` is the plaintext block, `C` is the ciphertext block, `K` denotes the required secret key material, and `position` represents the mode-specific storage-position context. This notation is a simplified explanation, not an algorithm, implementation recipe or universal encryption interface.

For storage confidentiality, XTS-AES is an established example of a mode designed for block-oriented storage. Its use alone does not authenticate stored data or identify its source. The actual mode and implementation are platform-specific. Do not infer that every encrypted volume uses XTS-AES, or that every encryption mechanism lacks integrity protection. Some systems add separate integrity mechanisms.

### 5.2 Writing data to an unlocked encrypted volume

Imagine an authorized program writes the invented text `MODEL_DEMO_V1` into a synthetic file. The following is an idealized software block-encryption pathway:

```text
Application generates plaintext
              |
              v
Operating system / filesystem accepts write
              |
              v
Storage encryption layer transforms protected blocks
              |  (usable key capability available)
              v
Lower storage layers / device persist ciphertext
```

The application typically does not need to know the ciphertext format. The filesystem may buffer data before persistence, and real implementations may use hardware acceleration or other arrangements. This diagram describes the logical protection boundary, not a guarantee about exact timing, cache placement or physical hardware behavior.

### 5.3 Reading data after unlock

```text
Application requests file
              |
              v
OS checks relevant access authority
              |
              v
Stored ciphertext retrieved from protected volume
              |
              v
Authorized encryption layer decrypts protected blocks
              |
              v
Usable data returned to authorized application
```

The ordering is conceptual; a real OS may read metadata, cache blocks and make multiple permission checks. The important point is that an unlocked volume makes its decryption service available to the normal storage stack, while OS and application access controls determine which program receives particular plaintext data. The storage encryption layer usually does not individually authenticate every application or enforce its business-level permissions.

If a program has legitimate read permission to the file, then becomes compromised, it may still be able to obtain usable content. This is why encryption at rest and least privilege must work together.

### 5.4 What happens while the volume is locked?

A locked volume is one whose required decryption capability is not available to the ordinary access path. Assuming correctly implemented cryptography and protected keys, reading the protected raw blocks alone should not reveal their plaintext content. An authorized unlock process makes the necessary decryption capability available again.

A locked screen and a locked volume are not synonymous. A screen lock restricts interactive access to a session. It does not necessarily remove the storage decryption capability from an already-running OS. This distinction is essential in the next sections.

### 5.5 Mathematical intuition — bytes and workload

Encryption does not mean that a file must double in size. A storage mode can preserve the length of protected data units; actual storage systems may need additional metadata, alignment or reserved capacity. Do not infer the overhead of a product without knowing its design.

**Worked example A — block count:** Assume an illustrative 16 KiB file is represented by exactly four complete 4 KiB data units, ignoring filesystem metadata and allocation effects.

```text
16 KiB = 16 × 1,024 = 16,384 bytes
4 KiB  =  4 × 1,024 =  4,096 bytes
Data units = 16,384 ÷ 4,096 = 4
```

This counts teaching-model storage data units, not necessarily physical sectors or AES cipher blocks. AES itself has a fixed 128-bit (16-byte) block size, which is distinct from a 4 KiB storage data unit. A storage implementation can process many cipher blocks within one storage unit.

**Worked example B — idealized throughput:** A fictional operation reads 600 MB of stored data at an effective sustained rate of 200 MB/s. If that rate remains constant, the estimated transfer duration is `600 ÷ 200 = 3 seconds`. If a different hypothetical path sustains 150 MB/s, its duration is `600 ÷ 150 = 4 seconds`.

The second path takes one second longer, or `(4 - 3) / 3 × 100 ≈ 33.33%` more time. These numbers are invented for arithmetic practice. They do not measure encryption overhead; differences could come from device performance, caching, CPU load, hardware acceleration or other bottlenecks. This is not an instruction to benchmark the device or alter its encryption state.

## 6. Encryption keys, unlock credentials and hardware-backed protection

### 6.1 The roles of different secrets

An encryption key is cryptographic material used by an algorithm. An unlock credential is information or an authenticator that allows a system to access the necessary key capability. A recovery credential is an alternate mechanism for restoring authorized access when the ordinary unlock route fails.

They are not automatically the same value. A storage system can generate a strong random volume encryption key and protect that key with other mechanisms. A user password can participate in obtaining or unlocking a key without directly being the key that encrypts all disk blocks.

| Concept | Purpose | What the learner should remember |
|---|---|---|
| Volume/data encryption key | Protects storage content using a cryptographic algorithm | Highly sensitive; never inspect or record real material |
| Key-encryption key or protector | Helps protect or release another key | Implementation-specific; may depend on credentials or hardware |
| Login password | Authenticates a user to an account | May or may not be integrated with volume unlock |
| Startup PIN/passphrase | Authorizes a startup or volume-unlock mechanism in some configurations | Not automatically the volume key |
| Recovery password/key | Provides an alternate approved access route | Must be protected and available to authorized recovery personnel |
| Hardware-backed protection | Helps restrict use or release of key material | Not a blanket guarantee against all threats |

### 6.2 A conceptual key hierarchy

```text
Normal unlock credential or hardware policy
                    |
                    v
              Key protector
                    |
                    v
        Usable volume-key capability <--- Approved recovery protector
                    |
                    v
           Encrypted storage blocks
```

This is an abstraction shared by many designs, not the exact key hierarchy of BitLocker, FileVault or LUKS. Some designs protect keys in hardware; others use key-wrapping or software mechanisms; a key capability may be usable without raw key bytes being exposed to an ordinary CPU process.

Separating data encryption from key protection helps make credential changes more practical. For example, if a platform supports changing a protector while retaining the underlying volume key, the stored data may not need to be re-encrypted solely because the user changed an unlock credential. However, replacing a compromised volume encryption key is a different problem and may require a different procedure. Actual behavior depends on the product and policy. No credential or key change is part of this lesson.

### 6.3 Password-derived protection and guessing resistance

A passphrase-based unlock mechanism may use a password-based key derivation function to transform the supplied secret into key-protection material. Such functions are designed to make guessing more expensive, often through computational cost and sometimes memory cost. They do not make weak or disclosed passwords safe. Additional hardware protections may limit use or enforce policies, depending on the implementation.

Do not reuse your account-password mental model as a complete disk-encryption threat model. A server-side login may apply online throttling; a storage artifact may have different exposure to offline guessing. The presence and strength of hardware-backed restrictions, the protection of metadata and the quality of the credential matter. Never test guesses or examine real key metadata for this lesson.

### 6.4 Trusted Platform Module (TPM) awareness

A TPM is a hardware security component (sometimes implemented in firmware or through other supported platform designs) that can support protected cryptographic operations and key-related policies. On systems using TPM-backed disk encryption, protected key access may depend on expected platform or startup conditions. Some configurations add a user-supplied startup PIN or another authenticator.

A TPM is not a magic encryption switch. The storage system still needs a correctly configured encryption mechanism and a defined unlock/recovery policy. A TPM may help protect access to the key without itself encrypting every file. It does not establish that backups, external drives or an already unlocked application are protected.

### 6.5 Secure boot and storage encryption are complementary

Secure Boot and related verified-startup mechanisms concern trust in startup components. Storage encryption concerns access to stored data. A platform can combine startup integrity checking with protected release of storage keys. They answer different security questions:

- Are the startup components acceptable under the platform's trust policy?
- Is the decryption capability available only under authorized conditions?
- Can the running application access this file under current permissions?

Hardware measurement registers, attestation internals, firmware configuration and key-management implementation belong to subsequent studies. You do not need to change firmware or security settings to understand these relationships.

## 7. Platform-specific storage encryption awareness

The goal of this section is recognizing common mechanisms, not choosing configurations or activating encryption. Availability and status depend on device model, OS release, edition, installation choices and organizational policy. A product name in settings does not establish that every volume is protected.

### 7.1 Windows — BitLocker and Device Encryption

BitLocker is Windows storage-encryption technology intended to reduce exposure of protected drive data, particularly when a device is lost or its storage is accessed offline. Windows also offers Device Encryption on eligible devices, including some editions and devices where the full management interface differs. BitLocker management, device eligibility and default activation depend on the environment.

Conceptually, a BitLocker deployment may protect the volume key through a TPM-backed protector, optionally combined with a startup authenticator. An authorized recovery mechanism can permit access when ordinary startup or unlock conditions no longer hold. Microsoft commonly presents a numerical recovery password to users as a recovery key; other recovery protector types exist. The learner does not need to retrieve or memorize any actual credential.

A reported encrypted state and a report that protection is currently active are different concepts. For example, a product may retain encrypted data while protection is suspended through an authorized administrative process. Thus, a percentage encrypted or a label such as `Fully encrypted` is not by itself sufficient evidence of active key protection. Never suspend protection to demonstrate this distinction.

BitLocker To Go is associated with supported removable storage protection. The OS drive's status does not establish the state of an external drive.

### 7.2 macOS — FileVault and hardware-backed storage protection

FileVault protects access to Mac startup-volume data. On Macs with Apple silicon or the Apple T2 Security Chip, internal storage encryption is integrated with hardware capabilities. Such Macs may have encrypted internal storage even when FileVault is not enabled; enabling FileVault adds credential-based protection to the relevant volume-key hierarchy. Therefore, `FileVault off` on these systems is not synonymous with `all stored bytes are plaintext`.

On older supported Intel-based Mac configurations without the T2 chip, the relationship between FileVault and data encryption differs. The implementation also distinguishes internal storage, system/data volumes and removable storage. FileVault status must be interpreted in the context of the actual hardware and OS; it does not automatically describe all external copies.

The Secure Enclave on applicable devices supports protection of sensitive key operations. Its role is conceptually related to hardware-backed key protection, but it should not be treated as identical to a TPM or as evidence that every Mac uses one universal mechanism.

Recovery may depend on an approved recovery key, account-based recovery or institutional arrangements, depending on the system. Do not open a recovery-key interface or change these choices during the lesson.

### 7.3 Linux — LUKS and block-device encryption

Linux distributions can support different storage-encryption mechanisms. A common approach is LUKS (Linux Unified Key Setup) used with a block-device encryption layer such as `dm-crypt`. The mechanism can protect a partition or volume and make decrypted blocks available to the filesystem after authorized unlock. LUKS is a format and key-management framework for Linux encrypted storage, not itself a universal cipher or a synonym for every Linux encryption technology.

A LUKS configuration can use different supported unlock methods and may use hardware-backed protection where appropriate. A system can also contain a mixture of encrypted and unencrypted storage regions. Linux desktop environments differ substantially in which status information is exposed through their ordinary UI. There is no universal graphical status path for all distributions.

Do not run disk-formatting, cryptographic configuration, device-mapping or privileged inspection commands. If approved read-only status information is not already available through the existing UI, use the fictional scenario. LUKS configuration, keyslots and recovery operations are outside the practical scope.

### 7.4 Cross-platform comparison

| Dimension | Windows | macOS | Linux (common LUKS deployment) |
|---|---|---|---|
| Common mechanism | BitLocker / eligible Device Encryption | FileVault plus platform-specific storage encryption | LUKS with a block encryption layer |
| Typical protected boundary | Configured OS/data/removable volumes | Relevant startup and data volumes; hardware dependent | Configured block devices/partitions/volumes |
| Hardware protection example | TPM-backed protector | Secure Enclave on applicable Macs | TPM integration where supported/configured |
| Normal unlock | Platform policy and optional startup authenticator; configuration dependent | Authorized user credentials and platform key protection | Passphrase or another configured unlock method |
| Recovery | Approved alternate recovery protector or organizational custody | Approved recovery route under current configuration | Configured alternate unlock/recovery method |
| Interpretation caution | Encryption and active protection may differ | FileVault status alone does not determine hardware encryption | No universal UI or installation default |

This table is conceptual. It is not a compatibility matrix or claim that any given device has these features enabled. In this module, leave all configurations untouched.

## 8. Device states, residual risks and complementary controls

### 8.1 Compare four common device states

A device being encrypted is only part of the situation. A powered-off device and a running unlocked device have different opportunities for authorized decryption. Sleep and hibernation are also different from an ordinary screen lock.

| Device state (fictional) | Likely security consideration | What cannot be concluded from the state alone |
|---|---|---|
| Powered off, protected volume, keys not available to unauthorized parties | Encryption can mitigate offline reading of protected storage | That all volumes and external copies are encrypted, or that every physical attack is prevented |
| Sleeping with previously unlocked volume | Key capability and usable session state may remain available under some designs | That sleep is equivalent to power-off or that the storage is necessarily locked |
| Hibernating | Memory state is stored and may contain sensitive material; protection depends on the system and configuration | That all hibernation data is encrypted or that resume conditions are identical across platforms |
| Running with screen locked | Interactive session access is restricted; the storage stack may remain unlocked | That background processes cannot access plaintext |
| Running with screen unlocked | Authorized applications can ordinarily access data according to permissions | That encryption has failed, or that every process has unrestricted access |

Power-off here is a scenario condition, not an instruction to change your device's power state. Hardware-backed auto-unlock, resume policies, physical security and key custody affect actual outcomes. When transporting or handling sensitive devices, follow the authorized owner's security policy rather than inventing a universal shutdown or sleep rule.

### 8.2 Malware and unauthorized software behavior

Suppose a program legitimately has permission to read a project folder. If that program becomes compromised, it might read data through the ordinary OS file interface while the volume is unlocked. The storage layer has no general way to infer the program's business intent from a normal read request.

This is why the following distinction matters:

```text
Disk encryption: can the storage layer provide plaintext?
OS authorization: may this process read this file?
Application authorization: may this identity perform this business action?
Software trust: is the program behaving as intended?
```

A yes at one layer does not establish a yes at another. Mitigations include appropriate software sourcing, updates, minimum permissions, controlled execution, network restrictions and incident response. Lessons 08–10 introduce relevant foundations without performing active tests here.

### 8.3 Encryption is not a backup or a general integrity test

An encrypted volume can be damaged, deleted or become inaccessible. The encryption system does not automatically recreate lost data. Ransomware or other destructive software operating with sufficient write authority may alter or remove files on an unlocked encrypted volume.

Similarly, a confidentiality-only storage mode does not authenticate the data. A trusted digest or signature may help verify an artifact's content or provenance under its own assumptions, but it is not a substitute for recoverable copies. Keep confidentiality, integrity and availability objectives distinct.

### 8.4 Stored copies outside the encryption boundary

Consider a fictional ML experiment that writes:

- Raw synthetic input data on the protected internal volume.
- A model checkpoint on another external drive.
- A cached sample in a temporary directory.
- A generated report in a synchronized folder.
- A backup at a separate destination.

Only copies actually within a particular protected boundary receive that boundary's protection. A synchronized service may provide its own storage encryption, but the local volume's protection does not automatically transfer. Embeddings, cached outputs, model weights and logs may reveal sensitive information depending on their contents and use. Do not assume that an artifact is safe to disclose just because it is derived from another dataset.

| Residual risk | Why storage encryption is insufficient | Complementary response |
|---|---|---|
| Authorized software reads private data | It receives usable content after unlock | Limit access and use trusted software |
| Network disclosure | A disk layer is not a network protocol | Use appropriate secure transport and endpoint access controls |
| Disk failure | Ciphertext can be destroyed | Independent recoverable backups |
| Key exposure | Recovery or unlock capability may be misused | Protect credentials and follow incident process |
| Unencrypted exported copy | The new location is outside the source boundary | Review destination protection and minimize copying |
| Incorrect file version or corruption | Confidentiality does not establish correctness | Trusted integrity check, versioning and recovery tests |

## 9. Recovery-key custody and encrypted backups

### 9.1 Why a recovery mechanism exists

A storage unlock process can fail for legitimate reasons: a user forgets a credential, a supported hardware component fails, an expected startup condition changes, or a configured protection mechanism becomes unavailable. Some recovery prompts can also indicate a possible security issue. The recovery route is intended to preserve authorized access under defined circumstances. A recovery prompt is a symptom, not proof of one specific cause.

A valid alternate protector may unlock access to the existing encrypted data. It does not reconstruct data lost to physical failure. If the necessary decryption capability is lost and no approved alternate route exists, the data may become permanently inaccessible even when the ciphertext is intact.

### 9.2 Two competing requirements

Recovery custody must satisfy two objectives:

- **Confidentiality:** unauthorized people should not acquire the recovery capability.
- **Availability:** the authorized owner should be able to obtain it when needed, including when the protected device is inaccessible.

Keeping the only recovery record inside the volume it is meant to unlock creates a circular dependency. Keeping a freely readable copy attached to a stolen laptop undermines separation from the loss event. An approved custody plan seeks to avoid both failures.

| Fictional custody arrangement | Confidentiality concern | Availability concern |
|---|---|---|
| Only inside the protected device | Not necessarily exposed in a theft | May be inaccessible when needed |
| Unprotected note in the same laptop bag | Could be lost or stolen with device | Shares a physical loss domain |
| Public document or ordinary chat | Unauthorized disclosure | Availability does not justify disclosure |
| Approved independently accessible protected custody | Requires authorized access and suitable controls | Recovery route must remain accessible if the device fails |

No row is a universal recommendation for a particular storage service. For managed equipment, the organization may prescribe protected escrow (authorized custody for recovery), access logging and recovery procedures. A personal device may have a supported owner-controlled recovery route. Do not move or copy real recovery credentials during this lesson.

### 9.3 What belongs in a recovery plan, not in an evidence file

A fictional plan can document the responsible owner, the kind of approved recovery route, how an authorized person requests assistance, which failure domains the route avoids and whether its readiness has been independently verified. It should never contain a real recovery key, an account recovery code, a password, a specific secret location or a screenshot of any of these.

If an actual recovery prompt occurs, stop the lesson. Contact the authorized owner or support channel using a known legitimate route. Do not paste a recovery key into a message, ask an unknown person to unlock the system, guess keys or modify protections to avoid the prompt. A genuine remediation or recovery operation requires separate authorization and the supported procedure for that environment.

### 9.4 Backup encryption and recovery are separate concerns

A backup is a recoverable copy intended to help restore data after loss or damage. Encryption of a backup helps protect stored backup contents against unauthorized access, but requires a recoverable key or authorized unlock mechanism as well.

```text
Protected source volume -- authorized backup process --> Backup destination
          |                                                      |
    Source key protection                               Backup protection
                                                                 |
                                                        Recovery capability
```

The backup process may read plaintext through the unlocked source and write it elsewhere. It might create an encrypted backup artifact, rely on the destination's storage encryption, or use another design. Determine which mechanism protects the resulting stored copy. Do not assume the source's encryption key automatically protects the backup.

A recovery plan needs the backup data, a usable recovery route, compatible software or environment, required metadata and permission to restore. If the only backup is on the failed drive, or the only recovery credential is inaccessible, the recovery plan may fail. Lesson 11 will develop independent failure domains, versioning and restore verification in greater depth.

### 9.5 Worked conceptual calculation — copy coverage

A fictional workspace contains three independent stored copies of one artifact, each 200 MB. The source and one backup are known to be protected; the third copy's encryption status is unknown.

- Total stored artifact bytes represented in this teaching scenario: `3 × 200 MB = 600 MB`.
- Copies with reported protection: `2/3 × 100 ≈ 66.67%`.
- Bytes in those two copies: `2 × 200 MB = 400 MB`.

This is only a coverage count. It does not mean that confidentiality risk has decreased by 66.67%, nor that the unknown copy is unencrypted. A single exposed copy could disclose the entire artifact. Count all copies and classify unknowns explicitly.

## 10. Worked example — a fictional AI engineer's laptop

### 10.1 Scenario and asset inventory

An engineer in a fictional team uses a laptop to prepare a small classification model. All values and evidence in this example are invented. The team has reported that the laptop's internal project volume is encrypted and protection is active. No actual workstation has been examined.

| Asset or copy | Location | Sensitivity in scenario | Reported protection |
|---|---|---|---|
| Training dataset | Internal project volume | Confidential | Volume encrypted; protection active (supplied scenario) |
| Source code and experiment configuration | Same project volume | Internal | Same reported volume boundary |
| Model checkpoint | Internal volume and removable drive | Confidential | Internal protected; external unknown |
| Synthetic experiment report | Internal volume and remote workspace | Internal | Remote copy status unknown |
| Backup | Independent approved destination | Confidential | Backup encrypted; restore evidence pending |
| Recovery capability | Approved separate custody | Restricted | Custodian identified; availability unverified |

A report that identifies a configured control is supplied scenario evidence, not an actual measurement. Do not turn these fictional fields into claims about your own device.

### 10.2 Draw the security boundaries

```text
                 FICTIONAL ENGINEER WORKSPACE
+------------------------------------------------------+
| Authorized user --> Login / account permissions       |
|                         |                            |
|                         v                            |
|           Training application (data in use)         |
|                 |               |                    |
|                 | read/write    | export             |
|                 v               |                    |
|          Internal volume        |                    |
|      [encrypted storage blocks] |                    |
+-----------------|---------------|--------------------+
                  | backup        | export
                  v               v
         Independent backup    Removable drive
         [reported encrypted]  [protection unknown]
                  |
                  v
         Authorized recovery route
         [readiness unverified]
```

The remote workspace is an additional receiving boundary, not shown for simplicity. Every export destination needs a separate protection decision. The diagram distinguishes the running application from its storage layer: the application can process usable data, whereas the protected volume stores ciphertext within its configured scope.

### 10.3 Analyze four situations

| Situation | Mitigated risk | Residual or unknown risk | Appropriate decision |
|---|---|---|---|
| A. Laptop stolen while powered off, encryption active and key capability protected | Offline reading of protected volume is made substantially harder | External copies, stolen recovery credential, unverified coverage, implementation risks | Report loss to authorized owner; evaluate exposure and approved incident actions; do not infer zero risk |
| B. Laptop left running and unlocked | Stored blocks remain encrypted within the storage boundary | Unattended interactive access and software with read permission may disclose data | Use ordinary access controls and approved device-handling policy; do not rely on encryption alone |
| C. Internal drive fails physically | Encryption may continue to protect recoverable ciphertext | Data availability may be lost; backup and recovery readiness are unverified | Refer to the authorized recovery plan; verify backup restoration separately in lesson 11 |
| D. Model checkpoint copied to external drive | Source volume retains its own protection | External copy's at-rest protection is unknown; the copied file may be readable at destination | Identify destination scope and record unknown; do not export real data or change settings for the exercise |

### 10.4 Evaluate the evidence

The appropriate conclusion is limited:

> The supplied fictional inventory reports active encryption of the internal volume. This addresses an important offline-disclosure threat for that volume, but the external and remote copies, recovery readiness, and actual control effectiveness are not established. Availability still requires a verified restore.

An inappropriate conclusion would be: “The laptop and all its data are completely secure.” It fails to distinguish protection boundaries, threat types and evidence limitations.

### 10.5 Findings and proposed owner actions

| Finding ID | Evidence class | Interpretation | Proposed action for the authorized owner (not a lab task) |
|---|---|---|---|
| F01 | Supplied fictional status | Internal volume protection reported active | Retain minimal status evidence and confirm scope under the owner's policy |
| F02 | Unknown | External model copy not assessed | Determine whether the destination is approved and appropriately protected |
| F03 | Supplied fictional backup status | Backup encryption reported, restore not tested | Arrange an authorized restore test under the recovery plan |
| F04 | Unknown | Custody owner identified, recovery readiness not verified | Confirm independently accessible recovery arrangements under policy without disclosing secrets |

These are investigation findings, not permission to remediate a real device. An unknown control is not automatically a failed control. The learner's task is to identify what additional evidence an authorized owner would need.

## 11. Guided practical activity — observe or model encryption safely

**Purpose:** Develop the ability to interpret limited encryption evidence, identify protection boundaries, explain the effect of unlocking a volume and document recovery responsibilities without exposing secrets. This is a lesson-level exercise, not the later guided laboratory or assessed module project.

**Tools:** Paper or an existing plain-text editor, the fictional tables below and, optionally, a personally owned or explicitly authorized device with an existing safe status interface. No commands, administrator access, software installation, external storage purchase, cloud account or network requests are required. Do not make real configuration changes. Read the safety contract in section 1.3 before beginning.

### 11.1 Step 1 — Establish the authorized scope

Write down only the following non-identifying facts:

```text
Activity: Lesson 07 / read-only encryption awareness
Environment: Paper scenario OR authorized device
Operating system family: Windows / macOS / Linux / not applicable
Permission: Confirmed / restricted / not required for paper scenario
Allowed activity: Observe an existing status label only, if permitted
Prohibited activity: Changes, elevation, key retrieval, raw outputs, real file inspection
```

Do not record the device name, username, account address, volume labels containing personal details or organization identifiers. If permission is uncertain, select the paper scenario. On managed equipment, use only explicitly allowed observation routes.

### 11.2 Step 2 — Trace the data and key boundary on paper

Draw an application, filesystem, storage-encryption layer and storage device. Add an authorized unlock mechanism that makes the key capability available. Draw a second copy in an external backup location. Mark the points where usable content is present and the point where protected ciphertext is stored.

**Expected result (conceptual):** Your diagram should show that the normal storage read path returns usable data after authorized unlock, the encrypted boundary is limited to covered storage, and the external copy requires its own protection. Draw one additional access-control boundary between the user or program and the data.

### 11.3 Step 3 — Optional read-only observation

Only use a status screen that is already available, permitted, and safe to open without a password, elevation, device-state change or revealing key material. If you cannot determine whether a view meets those conditions, skip it. The locations below are indicative navigation landmarks, not setup procedures; availability varies by release, edition, device and policy.

| OS family | Possible existing status location | Safe interpretation boundary |
|---|---|---|
| Windows | Existing Device Encryption status in Settings, commonly under Privacy & security on eligible Windows 11 devices; or an existing BitLocker status view if already accessible without elevation | Read only the reported encryption/protection state for the selected authorized volume. Do not click any setup, suspend, recovery or key-management action. |
| macOS | Existing FileVault status in System Settings → Privacy & Security → FileVault, if safe to view | Record FileVault status only. Do not open recovery-key information, toggle FileVault or infer all internal data is unencrypted from FileVault being off. |
| Linux | Existing approved desktop storage-encryption status view, if present | There is no universal location. If unavailable or requiring elevated access, record restricted/not observed and use paper. |

If a screen exposes sensitive information or asks for authorization, close it without continuing. Do not capture screenshots or run any terminal command. Use a short normalized status label instead of copying raw output. Do not inspect real files or mounted volumes merely to complete this activity.

Possible normalized observations include `Reported active`, `Reported off`, `Encryption state reported; active protection unknown`, `Restricted / not observed`, and `Unknown`. If FileVault status alone is observed, label it specifically as FileVault status. If you cannot tell which volume or control a label refers to, mark scope unknown. No menu path guarantees a status view will be available on your device.

### 11.4 Step 4 — Paper fallback and negative cases

Use the following fabricated evidence whether or not you can observe a real status screen. These are illustrative records, not screenshots, command outputs or reports from a real OS.

| Case | Supplied fictional record | Your interpretation |
|---|---|---|
| P1 | Volume A: fully encrypted; protection active; powered off; recovery credential protected | Fill in the threat mitigated and residual risk |
| P2 | Volume A: fully encrypted; protection suspended | Explain why encryption progress does not establish active protection |
| P3 | Volume B: protected; running and unlocked; program authorized to read | Explain why the program can receive usable data |
| P4 | External backup: status not available | Explain why unknown is not equivalent to off or on |
| P5 | Mac with Apple silicon: FileVault reported off; other storage details unavailable | Explain why you cannot conclude that internal bytes are plaintext |
| P6 | Backup encrypted; recovery capability inaccessible; source drive failed | Identify the availability failure and the limits of encryption |

Expected interpretations: P1 reduces offline-disclosure risk under the stated assumptions, not every risk. P2 has an active-protection gap in the scenario; do not create this state on a real device. P3 demonstrates the difference between stored ciphertext and authorized runtime access. P4 requires additional approved evidence. P5 requires platform-specific interpretation; hardware storage encryption may still be present. P6 has a recovery dependency failure; encryption does not rebuild the source data or make an inaccessible backup usable.

### 11.5 Step 5 — Design a fictional recovery-custody plan

Use invented labels only, such as `Custodian A`, `Protected Recovery Route B` and `Backup C`. Do not use realistic key strings. Write answers to these questions:

1. Who is authorized to request recovery?
2. Who is responsible for maintaining the approved recovery route?
3. What happens if the laptop itself is unavailable?
4. Could one physical loss or one inaccessible account eliminate both the data and recovery route?
5. How would the owner verify recovery readiness under a separate authorized procedure?
6. What must not be included in a shared evidence file?

Expected result: a plan that separates the protected device from the recovery dependency, limits access to authorized people, identifies unknowns and does not expose credentials. This exercise does not establish that a real key is recoverable.

### 11.6 Step 6 — Record evidence and classify the result

Use this template in your private learning notes. Do not fill real secret values or exact identifiers.

| Test | Expected result | Actual result / observation | Evidence class | Status / limitation |
|---|---|---|---|---|
| T01 — Data-flow sketch | Protected stored blocks and usable data distinguished | Fill after exercise | Learner-created conceptual model | Pending until reviewed |
| T02 — Optional status view | Status label only, if allowed | Fill or restricted | Direct observation or not observed | Scope and effectiveness limits |
| T03 — P2 and P3 interpretation | Active protection and unlock state distinguished | Fill after exercise | Supplied fictional evidence analyzed | Not a live test |
| T04 — Backup boundary | Separate protection and recovery identified | Fill after exercise | Conceptual scenario | Restore not performed |
| T05 — Custody design | No secret values, no circular recovery dependency | Fill after exercise | Fictional plan | No actual key check |

Evidence classes must remain distinct. An expected result is a prediction. A supplied fictional record is an input to reasoning. A directly observed status label is limited evidence that an interface reported that status; it is not proof of cryptographic effectiveness. A completed conceptual exercise is actual learner work but not a real-system security test. Mark a restricted or unavailable observation accordingly.

### 11.7 Step 7 — Stop and review

Close any status view without changing anything. Keep only sanitized private learning notes. Explain why you must not enable encryption, suspend protection, retrieve a recovery key or trigger recovery solely to complete the exercise. A correct answer includes authorization, risk of data loss or disclosure, preservation of current security controls and the fact that the required concept can be demonstrated without those actions.

No actual encryption, decryption, device-loss test, recovery-key retrieval or backup restoration is performed in this activity. Those capabilities must not be reported as demonstrated. No cleanup of real files or configuration is required.

## 12. Independent practice, engineering trade-offs and mastery verification

### 12.1 Independent practice exercises

Complete these exercises without copying the guided answers. Use only invented data. Suggested answers follow the exercises so you can first attempt them independently.

**Exercise 1 — Data-state mapping.** A fictional engineer downloads a synthetic model, saves it, loads it into RAM, and copies it to another drive. Draw the data states and identify at least three independent protection boundaries. Explain why TLS and disk encryption are complementary.

**Exercise 2 — Threat and residual-risk analysis.** Compare (a) a protected powered-off laptop, (b) a running laptop with a locked screen, (c) an unlocked laptop with an authorized-but-compromised application, and (d) an encrypted backup whose recovery capability is unavailable. For each, identify one mitigated risk, one residual or unknown risk, and the evidence necessary to improve the conclusion. Do not physically reproduce these states.

**Exercise 3 — Cross-platform evidence interpretation.** A supplied fictional Windows report says `Fully encrypted` but does not show protection status. A fictional Mac with Apple silicon reports FileVault off. A fictional Linux workstation has no available status view. Write three precise conclusions and identify what cannot be established. Do not run further commands or change settings.

**Exercise 4 — Recovery and coverage planning.** Four fictional copies of a dataset each contain 150 MB. Two are reported protected, one is reported unprotected and one is unknown. Calculate the total represented storage and the fraction of copies reported protected. Draw a recovery-custody plan that avoids keeping the only recovery mechanism with the device. Explain why the protected-copy fraction is not the percentage reduction in disclosure risk.

### 12.2 Independent exercise checkpoints

| Exercise | Reasoning to look for |
|---|---|
| 1 | The network connection is in transit, storage copies are at rest, and the loaded model is in use. Source storage, transport, running process and external destination are separate boundaries. |
| 2 | Offline protection depends on key custody; screen lock does not prove volume lock; an authorized process can obtain readable data after unlock; inaccessible recovery capability can defeat availability despite encryption. |
| 3 | Windows active protection unknown; FileVault off does not establish plaintext storage on applicable modern Macs; Linux status is not observed/unknown, not necessarily disabled. |
| 4 | `4 × 150 = 600 MB`; `2/4 × 100 = 50%` reported protected; one copy is reported unprotected and one unknown. One exposed copy can disclose all content. Custody must remain independently accessible to authorized personnel. |

If your conclusion differs, identify which assumption differs and whether the available evidence supports it. Do not alter a real system to obtain a preferred answer.

### 12.3 Common misconceptions and corrections

| Misconception | Correct engineering reasoning |
|---|---|
| A strong OS password encrypts all my files. | Authentication and storage encryption are distinct. Some platforms integrate them, but one does not establish the other. |
| Full-disk encryption always covers every byte on every drive. | Check the actual protected volume boundary and any differently protected boot or external regions. |
| The login password is always the disk encryption key. | Many designs separate a volume key from credentials and key protectors. |
| TPM means every file is secure. | Hardware-backed key protection is one component; configuration, data scope and runtime risks still matter. |
| If the screen is locked, the volume must be locked. | The running system may still have decryption capability. |
| Malware cannot read files on an encrypted disk. | An authorized or compromised process may receive plaintext on an unlocked system. |
| Copying a file from an encrypted disk guarantees an encrypted destination. | Ordinary copy operations can read plaintext and store it elsewhere under the destination's own protection. |
| FileVault off always means plaintext storage. | Applicable Apple silicon/T2 devices have hardware-based internal encryption; FileVault adds credential protection. |
| Fully encrypted means active protection is verified. | Encryption state and current protection are separate evidence dimensions in relevant systems. |
| Disk encryption verifies file origin. | Confidentiality-only storage encryption does not authenticate data or establish publisher identity. |
| Encryption eliminates the need for backups. | It does not restore destroyed data or guarantee availability. |
| A lost recovery key can always be recreated by support. | Recovery depends on remaining supported unlock paths and protected key capability; if all necessary capability is lost, data may be inaccessible. |
| A status indicator proves my workstation is secure. | It is bounded evidence about a particular interface and control; other threats and controls require separate assessment. |

### 12.4 Engineering considerations and industry relevance

Engineers choose protection according to the sensitivity of the information, the threat model, the environment and the need for reliable access. Broad volume encryption often simplifies protection of many local files, while more granular encryption can offer a different access boundary for selected sensitive objects. More granular protection can increase complexity in application design, compatibility, recovery and key management. Hardware support can improve performance or key protection, but actual behavior depends on the system; never assume a fixed performance penalty or a universal advantage.

For availability, recovery planning must address both the stored copy and its decryption dependencies. Additional recovery arrangements can improve resilience, but each extra recovery copy or authorized custodian introduces a confidentiality and governance consideration. The correct balance depends on policy, the asset's value and the recovery requirements. Avoid ad hoc storage of recovery secrets just to make a procedure convenient.

| Engineering discipline | Application of this lesson |
|---|---|
| Software engineering | Protect local source, build artifacts, dependency caches and developer configuration within appropriate boundaries. |
| Data engineering | Inventory stored datasets, temporary processing files, exported copies and backup destinations. |
| DevOps and SRE | Understand storage encryption, recovery dependencies and the need for approved change/recovery procedures. |
| Cloud engineering | Distinguish provider-managed storage encryption from application authorization, key custody and secure transport; defer cloud configuration to later stages. |
| MLOps and ML engineering | Protect checkpoints, training datasets, evaluation artifacts and logs; verify provenance and recoverability independently. |
| Generative AI and agentic systems | Recognize that local embeddings, prompt caches, retrieved documents and agent state can create sensitive stored copies. |
| AI infrastructure engineering | Reason about protected storage, authorized compute access and independent failure domains before designing large-scale systems. |

At this stage, focus on identifying boundaries and evidence rather than implementing enterprise key management, configuring encrypted volumes, measuring production performance or designing specialized cryptographic systems.

### 12.5 Knowledge assessment — attempt before checking

1. Define data at rest, in transit and in use, and give an example of the same information in all three states.
2. Why is an OS login alone not necessarily sufficient against offline storage disclosure?
3. Distinguish a physical storage device, a partition, a volume and a filesystem.
4. Explain one benefit and one limitation of volume encryption compared with file-level encryption.
5. Sketch the logical write and read paths of an encrypted volume. When does usable data become available to an authorized application?
6. How many 4 KiB data units are in a hypothetical 24 KiB file, assuming exact alignment and no extra metadata? Is this necessarily the number of AES cipher blocks?
7. Distinguish a volume key, a key protector, an unlock credential and a recovery credential.
8. Explain the role of hardware-backed protection and why it does not guarantee complete system security.
9. Why does a screen-locked device not necessarily have a locked storage volume?
10. A program with read permission becomes compromised while its source volume is unlocked. Does disk encryption alone prevent disclosure? Explain.
11. A Windows volume reports `Fully encrypted` with no active-protection status. What can and cannot be concluded?
12. Why is FileVault off not conclusive evidence of plaintext internal storage on a Mac with Apple silicon or T2 hardware?
13. A backup is encrypted, but the only approved recovery capability is inaccessible. What CIA property is threatened, and why does a successful backup copy not settle the question?
14. A fictional 300 MB file is copied from a protected volume to an external drive whose protection is unknown. What do you need to verify, and why is a trusted digest alone not enough?
15. A permitted status check asks for elevation or displays a recovery key. What should you do, and how should you classify the evidence?

### 12.6 Answer key and explanations

1. At rest: stored file; in transit: bytes transferred over a connection; in use: data being processed in memory. Copies in multiple states can coexist and require complementary protection.
2. Login controls the normal operating-system access path. Without appropriate encryption, offline stored bytes may be readable outside that path. Encryption protects the stored representation under its assumptions.
3. A device provides physical storage; a partition is a defined region; a volume is a logical storage unit; a filesystem organizes files and directories within storage. The relationship is not universally one-to-one.
4. Volume encryption can transparently cover many files within a selected storage boundary. Once unlocked, it ordinarily relies on OS permissions for per-file access; other volumes may remain outside scope. File-level protection can provide a more targeted boundary but may not cover temporary copies or metadata.
5. Write: application plaintext → filesystem/storage stack → protected block transformation → stored ciphertext. Read: authorized request → protected blocks → authorized decryption → usable application data. Actual systems can vary in caching and hardware handling.
6. `24 × 1,024 = 24,576 bytes`; `4 × 1,024 = 4,096 bytes`; `24,576 ÷ 4,096 = 6` illustrative data units. AES uses 16-byte cipher blocks, which are a different unit. This is not a count of actual physical sectors or encryption operations.
7. Volume key protects data; protector restricts or enables authorized use of key capability; unlock credential satisfies the ordinary unlock mechanism; recovery credential provides an approved alternate route. They need not be identical secrets.
8. Hardware-backed mechanisms may restrict key use or release according to platform conditions. They do not automatically enable encryption, cover other copies or prevent authorized software from reading data after unlock.
9. Screen lock restricts interactive access; the storage stack may retain an available decryption capability and background processes can remain active.
10. No. The program can potentially receive readable file content through the normal authorized OS path. Complementary software trust, minimum privileges, isolation and appropriate network controls are required.
11. It is a reported encryption-state observation for the indicated scope. Active protection, key custody, runtime exposure, coverage of other volumes and effectiveness remain unverified. Do not suspend or change anything to investigate.
12. Applicable hardware provides internal storage encryption even without FileVault; FileVault adds user-credential protection to the volume-key hierarchy. Hardware and OS details matter.
13. Availability. The stored backup may be intact but inaccessible without required decryption capability. A usable recovery route and verified restore are separate evidence requirements.
14. The external destination's encryption and access controls need their own approved assessment. A trusted digest can support byte-integrity comparison, not confidentiality. The source volume's encryption is not automatically carried with an ordinary file copy.
15. Stop without elevation, key retrieval or configuration changes. Record restricted/not observed or the minimal safely obtained status. Never share recovery material or raw output; the absence of evidence is not a passed test.

### 12.7 Mastery checkpoints

Mark each item `Demonstrated`, `Needs review`, or `Practical evidence pending`, as appropriate. Demonstrate conceptual understanding independently.

- [ ] I can classify data at rest, in transit and in use and draw the corresponding boundaries.
- [ ] I can distinguish login/authorization from offline storage protection and explain the covered-volume scope.
- [ ] I can trace write/read transformations and explain why storage data units differ from cipher blocks.
- [ ] I can explain keys, unlock protectors, hardware-backed protection and recovery mechanisms without exposing secrets.
- [ ] I can explain Windows, macOS and Linux differences without treating one platform's behavior as universal.
- [ ] I can distinguish protected offline storage, a locked screen, a sleeping device and an unlocked volume, including residual risks.
- [ ] I can design an independent fictional custody and backup-protection plan without claiming that encryption guarantees recovery.
- [ ] I can interpret status and supplied fictional evidence safely, record unknowns, and explain when to stop.

Suggested self-assessment target: at least 13 of 15 questions correct, with correct explanations for questions 2, 7, 9–15. This is a proposed lesson-level learning checkpoint, not an industry certification threshold or replacement for the module's later assessment. If a critical concept is incorrect, revisit that section and analyze a new fictional scenario. When direct status observation is restricted, the paper exercises can demonstrate conceptual mastery, but actual observation remains pending or restricted. Neither quiz performance nor a configuration label certifies the security of a device.

## 13. Summary and next lesson

Storage encryption protects covered stored data against defined threats, particularly unauthorized offline access to lost devices or storage media. It complements authentication, authorization, software trust, secure transport and recovery controls. The storage layer converts protected plaintext blocks to ciphertext and, after authorized unlock, provides usable data through the normal access path. A locked screen is not necessarily a locked volume. Recovery credentials and hardware-backed key protection support the unlock mechanism, and separate protected backup copies support availability. Neither encryption status nor a successful backup copy alone establishes effective protection or recoverability.

```text
Identify data and all copies
           |
           v
Identify protected storage boundary and device state
           |
           v
Assess key protection and authorized recovery dependencies
           |
           v
Identify threats addressed and residual/unknown risks
           |
           v
Combine access control, software trust and independent recovery
           |
           v
Record only safe, bounded evidence; do not overclaim
```

**Learning notes:** Record your data-state diagram, the four-scenario risk comparison, the safe status interpretation or its restricted status, and the fictional recovery plan in `learning-notes.md`. Use synthetic evidence only and do not store real recovery secrets or raw system information. The later guided lab and project will revisit read-only control observations and independently verify recovery of synthetic content; they require their own evidence.

**Previous lesson:** [06-hashing-checksums-encryption-and-digital-signatures.md](06-hashing-checksums-encryption-and-digital-signatures.md)

**Next lesson:** [08-software-updates-trusted-downloads-and-package-provenance.md](08-software-updates-trusted-downloads-and-package-provenance.md) — extend defensive security from storage protection to trusted software sources, update channels, integrity and provenance. Proceed only after reviewing your understanding of this lesson and receiving the next authorized learning file.
