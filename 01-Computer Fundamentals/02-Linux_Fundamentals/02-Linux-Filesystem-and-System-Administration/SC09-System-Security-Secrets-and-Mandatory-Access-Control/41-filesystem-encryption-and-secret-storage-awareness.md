# 41 — Filesystem Encryption and Secret Storage Awareness

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC09-System-Security-Secrets-and-Mandatory-Access-Control/`  
**File:** `41-filesystem-encryption-and-secret-storage-awareness.md`  
**Scheduled position:** 41/70 (original lesson number 41)  
**Suggested active study:** 2–3 hours plus independent practice (proposed, not a mandatory curriculum threshold).

> **Safety boundary:** This is an awareness lesson, not a disk-encryption installation guide. Never format, encrypt, re-encrypt, unlock, close, partition, repair, or modify your primary storage device, boot settings, existing encrypted mappings or real credentials for this lesson. Do not create a real key, dump a volume key, back up a real LUKS header, enroll a token or contact a secret manager. All executable exercises use a new private Linux-native workspace and a few bytes of fabricated data, under an authorized non-root identity. No privileged commands, loop devices, device writes, paid services, network access, extra software purchases or GPU are required. Any optional observation of an existing encrypted scratch mapping is restricted to an explicitly authorized disposable guest and is read-only; it is not necessary for the core demonstration.

## 1. Purpose, prerequisites and learning outcomes

### 1.1 The engineering problem

Imagine a team storing confidential training datasets, experiment checkpoints and service configuration on a workstation. The file modes are restrictive and users need to authenticate. Then the machine is stolen while powered off. An attacker who can read an unencrypted drive directly may not need to boot the original operating system or respect its filesystem access checks. Encryption addresses that particular class of threat. Now imagine the same workstation running, its encrypted filesystem unlocked, and an application with authorized access is compromised. Encrypting the underlying disk does not automatically stop the application from reading the data it was allowed to read.

This contrast is the central idea of the lesson: select a control by the threat it mitigates, the layer at which it operates, and the identities and keys trusted at that layer. Protecting bytes on a disk, controlling access to a running application and managing an API credential are related but distinct tasks. A useful design must also preserve recoverability. Encryption that prevents everyone, including the authorized owner, from recovering required data is a serious availability failure.

### 1.2 Prerequisite checkpoint

| Prerequisite | Reuse here (do not relearn the whole topic) |
|---|---|
| Stage 0 storage, operating systems, security and virtualization | Persistence, block devices, kernel/user-space boundary, trust, offline versus live threats, VM isolation |
| Module 01 command-line and Bash | Quoting, redirection, command resolution, exit codes, pipelines, `pipefail`, private workspaces |
| [Storage inventory](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md) | Device identity, filesystem type, UUID, current mount source |
| [Mounts and fstab](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/15-mount-umount-fstab-and-safe-read-only-mounts.md) | Mounting a filesystem is not unlocking an encrypted device |
| [Partition, LVM and RAID awareness](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/16-partitions-filesystems-lvm-and-raid-awareness.md) | Layered storage stack; logical versus physical devices |
| [Data durability](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md) | Encryption is not a crash-consistency or transaction guarantee |
| [Checksum verification](../SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md) and [file comparison](../SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md) | Verify restored bytes using a trusted reference |
| [Permissions](../SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md) and [umask](../SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md) | Owner access, directory traversal and private creation modes |
| [Least privilege](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | No privilege escalation to bypass security or unsupported environments |
| [Local secrets hygiene](37-ssh-key-file-permissions-and-local-secrets-hygiene.md) | Credentials, leakage, identity, revocation and safe delivery |
| [Backup and restore](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) (focused preview; full lesson later) | Independently recoverable data, backup trust and recovery rehearsal |

Before live work, explain the difference between a partition and a filesystem, a file's permissions and its contents, and a hash and a secret. Explain why a backup stored only on the same disk is vulnerable to disk failure. If you cannot answer, revisit the corresponding lesson. Retrieve your stage overview admission and evidence records; a generated file is not proof of prior mastery.

### 1.3 Learning outcomes

After studying and practising, you should be able to:

- Define encryption, decryption, keys, passphrases, plaintext, ciphertext, confidentiality and integrity; distinguish encryption from encoding, hashing, compression and access control.
- Describe at-rest, in-transit and in-use data states and their corresponding threats.
- Trace a read and a write through filesystem-level, block-device-level and file-level encryption arrangements.
- Explain the roles of Linux device mapper, dm-crypt, cryptsetup, LUKS headers, keyslots and volume keys without configuring a real device.
- Distinguish unlocking, mounting, locking, backup, passphrase rotation and volume-key replacement.
- Interpret a limited, supplied storage inventory and plan safe observations; distinguish documented command syntax from actual evidence.
- Choose a secret-storage and delivery mechanism with appropriate identities, access policies and recovery arrangements.
- Identify metadata leakage, plaintext copies, unlocked-system risks and operational trade-offs.
- Design a protected recovery plan, explain the danger of losing key material, and independently verify a harmless restored payload.

### 1.4 How to study and record evidence

Follow the progression: threat model → mechanisms → Linux storage layers → key lifecycle → secret storage → guided exercises → incident reasoning → independent assessment. Predict outcomes before executing commands. Consult local help and manual pages when tools are installed, for example `man cryptsetup`, `man crypttab`, `man lsblk`, `man base64`, `man sha256sum` and `man cmp`. Do not install a utility merely to complete an awareness exercise.

Use these evidence labels throughout: **D** documented behavior, **I** illustrative model/configuration/calculation, **S** simulated scenario, **E** actual observed execution in an identified environment, **P** pending live verification. All example output and example storage identifiers in this lesson are invented unless you record your own observations. Keep source identifiers and sensitive metadata local; submit only redacted evidence. The guided synthetic exercise is not a demonstration of real disk encryption.

## 2. Encryption and confidentiality fundamentals

### 2.1 Plaintext, ciphertext and keys

Plaintext is information in its original, usable representation; it can be text, an image, compressed bytes or a model checkpoint. Ciphertext is the result of a cryptographic encryption operation. A key is cryptographic material used by an algorithm. A passphrase is a human-entered string which can be used, through an appropriate password-based key derivation mechanism, to obtain unlocking material. The passphrase and the actual encryption key are not necessarily the same object.

A conceptual symmetric encryption model is:

```text
plaintext P + secret key K + required algorithm parameters
                         |
                         v
              encryption algorithm
                         |
                         v
                     ciphertext C
                         |
          matching key K and required parameters
                         |
                         v
              decryption algorithm
                         |
                         v
              recovered plaintext P
```

A real cryptographic construction also has format-specific parameters: mode of operation, initialization vector or nonce where applicable, authentication tag where applicable, version and other metadata. The exact algorithm and format determine which parameters must be preserved and how uniqueness requirements work. Do not invent your own cryptography, reuse nonces against algorithm requirements, choose arbitrary parameters, or infer security from the appearance of ciphertext. Use maintained implementations and reviewed configurations.

Symmetric cryptography uses shared secret key material for encryption and decryption. Public-key cryptography uses related public and private keys; it can support encryption or key establishment and signatures, depending on the algorithm. Bulk disk encryption ordinarily uses symmetric cryptography rather than encrypting every sector with a public-key algorithm. A signature can establish integrity and provenance relative to a trusted verification key; it does not hide the signed data. Encryption alone does not establish who created the data.

### 2.2 Compare related mechanisms

| Mechanism | Purpose | Is recovery of original bytes intended? | What it does not establish |
|---|---|---|---|
| Base64 encoding | Represent binary bytes as printable characters | Yes, anyone with the encoding rules can decode | Confidentiality or authenticity |
| Compression | Reduce representation size when possible | Yes for lossless compression | Confidentiality |
| Cryptographic hash | Compute a fixed-size digest | No general decoding operation | Confidentiality or provenance of an untrusted expected digest |
| Encryption | Make plaintext inaccessible without appropriate key material | Yes, authorized decryption | By itself, origin or authenticated integrity |
| Authenticated encryption | Protect confidentiality and detect unauthorized changes within its defined model | Yes, after successful authentication | Authorization policy, deletion prevention or availability |
| File permissions and ACLs | Authorize operations by identities through the OS | No data transformation | Confidentiality of an unencrypted offline disk |
| Backup | Preserve independently recoverable data and associated metadata | Yes, restoration | Confidentiality unless separately protected |

A password used to authenticate a human to an application is usually stored through a purpose-built salted, costed password-verification mechanism, not recoverable plaintext. A secret an application must present to a third-party API often needs to be recoverable or supplied on demand. These are different design requirements; a raw SHA-256 digest is not an appropriate general-purpose password storage design. LUKS unlocking credentials belong to a different key-management problem, discussed below.

### 2.3 Confidentiality, integrity and availability (CIA)

Confidentiality asks who can learn data. Integrity asks whether data has been changed without authorization (and whether that is detectable). Availability asks whether authorized users can access data when required. Encryption often improves confidentiality while creating a dependency for availability: the correct key and metadata must survive. Conventional sector encryption, including common dm-crypt AES-XTS arrangements, does not provide authenticated data integrity by default. Other configurations can add integrity protection, but this is a distinct storage design with its own overhead and compatibility constraints. A successful filesystem read is not proof that malicious modification was detected.

A checksum of known bytes can detect many accidental changes when compared with a trustworthy expected checksum. If an attacker can change both data and its checksum, the checksum is not an authentication mechanism. Even authenticated ciphertext cannot prevent an adversary from destroying the storage. Backup and access control remain necessary.

### 2.4 Data states and threat model

| State | Example | Relevant protection | Residual risk |
|---|---|---|---|
| At rest | Powered-off laptop disk, stored dataset, backup snapshot | Disk/volume, filesystem or file encryption and controlled keys | Weak unlocking secret, unencrypted other volumes, plaintext exports |
| In transit | Data sent to a storage service | Authenticated encrypted transport such as TLS | Compromised endpoint, incorrect certificate validation |
| In use | Training process reading a dataset or API worker holding a token | Least privilege, isolation, access controls, minimal lifetime and logging hygiene | Authorized-process compromise, privileged memory access |

At-rest encryption is especially useful when an adversary gains possession of storage but not its effective decryption material. It does not necessarily protect a sleeping laptop with keys still resident in memory, or a powered-off device that unlocks automatically for the attacker under an inadequate boot/authentication policy. A screen lock is not equivalent to removal of all encryption keys. Do not experiment with sleep, boot or physical attacks on actual equipment.

Define a threat model before selecting a control: identify the data and owner, where plaintext exists, attacker capabilities, required confidentiality duration, key custody, authorized identities, required recovery time and what is explicitly out of scope. The phrase “encrypted” is not sufficient as a complete security requirement.

## 3. Encryption layers and Linux storage architecture

### 3.1 Block-device encryption

Reuse the earlier storage stack: a disk or virtual disk exposes logical blocks; a partition or logical volume provides a block-device region; a filesystem interprets blocks as files, directories and metadata. A mount attaches that filesystem to the visible directory tree. Block-device encryption inserts a mapping into the stack. One possible arrangement (not a prescribed partitioning layout) is:

```text
Application / authorized process       usable file bytes
                 |
         VFS and filesystem             ext4 or XFS, for example
                 |
     decrypted virtual block device     /dev/mapper/<mapping>
                 |
       dm-crypt kernel target           encrypt writes / decrypt reads
                 |
        underlying LUKS container       header + encrypted payload
                 |
         physical or virtual storage    ciphertext in covered data region
```

Write path: the application writes plaintext; filesystem code and caches handle file data and metadata; block I/O reaches the mapped device; dm-crypt encrypts the covered block data before it is stored on the underlying device. Read path: encrypted blocks are read, decrypted by the mapping and presented to the filesystem, which returns authorized data to the application. Cryptographic work is performed through the kernel crypto subsystem for dm-crypt. Page cache and other runtime memory above the encryption layer can hold plaintext. The mapping is transparent to ordinary filesystem programs: they do not normally need to know the disk cipher.

LVM and RAID can be placed at different layers in different supported architectures. For example LUKS may protect a partition containing LVM, or an individual logical volume may be encrypted. Do not assume all device stacks have the same ordering. A device name alone does not identify a safe target. Boot components, partition tables, LUKS metadata and volumes outside the encryption boundary may remain visible. Even within a protected payload, size, device-level activity and discarded regions may reveal information depending on setup and threat model.

### 3.2 Filesystem-level encryption (fscrypt awareness)

Some filesystems support encryption policies within the filesystem itself. Linux fscrypt is kernel infrastructure used by supporting filesystems such as ext4, F2FS and UBIFS. Its userspace setup mechanism is separate from the kernel API. Compatibility depends on filesystem, kernel, policy version, enabled filesystem features and tooling. It is not simply a switch supported by every mounted filesystem.

A supported policy can protect contents and filenames in selected directories using keys; other directories on the same filesystem may be unencrypted. File sizes, modes, timestamps and other non-filename metadata are not generally concealed by fscrypt. Key removal and cache behavior have implementation-specific constraints: absence of a visible key entry is not proof that every plaintext copy or open reference is gone. Its main offline threat model does not imply complete protection against a compromised live kernel.

```text
One supporting filesystem (conceptual)
|-- public-area/             unencrypted policy
|-- protected-team-A/        encryption policy with key A
`-- protected-team-B/        encryption policy with key B
```

Different policies can support independent unlock lifetimes or user-specific separation at rest. This granularity also creates policy and key-management complexity. Copying a decrypted file from a protected directory into an unprotected directory may create a plaintext copy. A rename or cross-policy operation may be restricted by the filesystem. Verify supported behavior rather than guessing from path names.

### 3.3 File-level or application-level encryption

A program can encrypt selected files or records before writing them. A ciphertext file can be stored on an ordinary filesystem or transferred through a storage service without that service needing the plaintext. The file's name and length may remain visible, and application scratch files, logs and exported data may still leak plaintext. Authorized software must handle decryption and key access. For application records, prefer established authenticated encryption and a vetted file or message format, not a homemade algorithm or ad hoc shell pipeline. This lesson does not implement cryptography or select production cipher suites.

### 3.4 Choosing the layer

| Criterion | Block/volume encryption | Filesystem-level encryption | File/application encryption |
|---|---|---|---|
| Typical unit of protection | Covered block device | Selected policy-governed directory tree | Individual file, object or record |
| Access after unlock | Ordinary filesystem access; other controls still apply | Access depends on key/policy and OS controls | Application decrypts authorized object |
| Metadata coverage | Filesystem metadata in covered encrypted region; external metadata remains | Selected contents and names; other filesystem metadata remains visible | Depends on format; outer filenames and lengths may be visible |
| Sharing encrypted data | Usually not directly portable as individual encrypted objects | Depends on policy and backup method | Can be designed for portable ciphertext |
| Key handling | Volume key and unlocking method | Filesystem policy keys | Application-managed or service-managed keys |
| Good fit | Offline disk theft | Selected directories with distinct unlock policies | Data crossing storage trust boundaries |

“Full-disk encryption” is a deployment description, not proof of coverage. Check what is actually encrypted, including swap, crash dumps, backups, detached disks, boot partition, staging directories and remote copies. Encryption layers can be combined, but extra layers add key custody, failure and recovery complexity. For each layer record the attacker and key boundary it protects against.

## 4. dm-crypt, cryptsetup and LUKS

### 4.1 Separate the three terms

- **Device mapper** is a Linux kernel framework for constructing virtual block devices from underlying devices with transformation targets.
- **dm-crypt** is a device-mapper target that performs block encryption and decryption. It is not a filesystem or a password manager.
- **cryptsetup** is a userspace administration utility that configures encrypted device mappings and manages supported on-disk encryption formats.
- **LUKS (Linux Unified Key Setup)** is an on-disk format with metadata and managed unlocking material, commonly used with dm-crypt. It defines how to access an encrypted volume, rather than being the sector encryption algorithm itself.

Plain dm-crypt mode can be used without a LUKS metadata format; parameters and keys must then be managed externally. LUKS makes a managed container self-describing in important ways and supports multiple unlocking credentials. Both LUKS1 and LUKS2 exist; LUKS2 provides extensible metadata, support for additional key-derivation/token mechanisms and other capabilities. Do not assume LUKS2 options are accepted by older tools, firmware or recovery environments. Exact defaults and supported KDFs depend on the format, release and policy.

### 4.2 Header, keyslots and volume key

A simplified LUKS layout (I):

```text
Underlying device or image
+------------------------------------------------------+
| LUKS metadata: format, cipher parameters, identifiers |
| keyslot areas: protected access to volume key material|
+------------------------------------------------------+
| encrypted payload blocks                              |
| filesystem data / metadata inside the mapped device   |
+------------------------------------------------------+
```

The header/keyslot region is not the data backup. It contains information necessary to interpret and unlock the encrypted area. In a common configuration, cryptsetup generates a random volume key when the container is created. A password-based key derivation function (KDF) processes an unlocking passphrase with stored salt and configured costs. Derived material is used to unlock the protected volume-key material associated with a keyslot. Verification checks whether the resulting volume key is appropriate. A successful unlock establishes a mapping backed by the volume key. Human passphrases are not used as literal sector keys in this model.

```text
Passphrase A -- KDF and protected keyslot A --+
                                             +--> volume key --> dm-crypt payload
Passphrase B -- KDF and protected keyslot B --+
```

This is a conceptual model of ordinary bound unlocking keyslots; LUKS2 can have more complex arrangements, including token metadata and unbound keyslots. Multiple active passphrases in the ordinary arrangement unlock the same data, not separate encrypted user partitions. Losing a single passphrase does not necessarily cause data loss if another authorized usable keyslot or recovery mechanism survives. Losing every effective unlocking mechanism and recoverable volume-key material may make the payload unrecoverable.

A KDF deliberately makes passphrase guessing more expensive, not impossible. PBKDF2 is used in LUKS1, and LUKS2 supports additional KDF choices such as Argon2 variants. Do not copy KDF parameters from another machine: the work factor, memory requirements, boot environment, recovery system and applicable cryptographic policy matter. Use an approved high-entropy unlocking method and maintained distribution defaults under policy. A long KDF time is not a substitute for an unpredictable credential.

### 4.3 Unlock, mount and lock are distinct states

| State (I) | Meaning | What to verify |
|---|---|---|
| Locked container | No usable decrypted mapping through the expected mechanism | No active mapping; do not assume other copies or keys are absent |
| Unlocked mapping, filesystem not mounted | Mapped block device available; filesystem not attached to requested mount point | Mapping status and current mount inventory independently |
| Unlocked and mounted | OS may serve plaintext to authorized processes | Mapping, filesystem type, mount path, access policy, application behavior |
| Unmounted, mapping still open | Filesystem detached but mapping may still expose decrypted block I/O | No mount, holders checked, mapping status separately |
| Closed mapping | Named mapping removed successfully | Independent mapping inventory; other mappings/caches/backups still need separate reasoning |

Unmounting is not closing the encryption mapping. Closing a mapping does not securely erase all plaintext copies, memory, snapshots or backups. Filesystem access permission and the state of the decrypted mapping are separate controls. For a real maintenance procedure, applications must stop or quiesce as appropriate, writes must be made consistent, holders investigated, and dependent services considered before closing. Never force an unmount or mapping removal to learn the topic.

### 4.4 Commands: read and interpret, not configure

The following is a reference, **not a runnable command sequence**. `DEVICE` means a previously identified authorized disposable scratch LUKS device or image, and `MAPPING` means its known mapping name. No placeholders are to be pasted into a shell. Do not run commands against a real system disk or inspect unrelated storage. Consult installed version documentation before any optional guest observation.

| Syntax / operation | Purpose | Safety and interpretation |
|---|---|---|
| `command -v cryptsetup` | Check command availability in the current shell | R; status 0 normally means command resolution, not storage capability |
| `cryptsetup --version` | Inspect installed version | R; only if available |
| `lsblk -o NAME,TYPE,FSTYPE,SIZE,MOUNTPOINTS` | Selected storage topology and mount metadata | R; authorized guest inventory only; use `MOUNTPOINT` if needed; redact identifiers |
| `findmnt --target PATH` | Inspect filesystem mounted over the specified path | R; one known authorized path; does not itself prove encryption |
| `cryptsetup isLuks DEVICE` | Test whether target is recognized as LUKS | R on known scratch device; exit status 0 indicates recognized; nonzero requires diagnosing absence, errors and permissions rather than blindly concluding plaintext |
| `cryptsetup luksDump DEVICE` | Examine LUKS header metadata | R on authorized scratch only; often needs device read privilege; never use key-dump/debug options or publish metadata/token details |
| `cryptsetup status MAPPING` | Inspect named mapping state | R on known scratch; tool permissions and version may affect result |
| `open` / `close` (cryptsetup operations) | Establish/remove a mapping | V/H, state-changing; awareness only, no execution recipe |
| `luksFormat` | Initialize LUKS metadata and new encryption container | H, destructive risk; forbidden for this lesson |
| Keyslot addition/change/removal | Alter which credentials can unlock a volume | H, lockout and recovery risk; paper plan only |
| Header backup/restore and re-encryption | Preserve metadata / replace metadata / migrate cryptographic state | H or sensitive artifact operation; approved recovery owner only; no live execution |

Cryptsetup generally reports 0 on success and nonzero for errors; consult its local manual for specific command and return codes. A read command may require access not available to a non-root learner. Do not add `sudo` to get an answer. Stop, label the evidence pending and use the supplied simulation. Never request raw volume keys or device-mapper tables containing key material. A normal metadata listing may still contain sensitive identifiers and token information; use only approved data and redact.

### 4.5 Interpret a supplied inventory (S)

The following is a simplified fictional topology, not actual command output and not valid target names for execution:

```text
NAME          TYPE   FSTYPE         SIZE   MOUNTPOINTS
labdisk       disk                  10G
`-labpart     part   crypto_LUKS     8G
  `-labmap    crypt  ext4            8G    /lab/data
```

The type `crypto_LUKS` refers to an outer container; the mapped device exposes an inner filesystem. `crypt` and the mount source support the hypothesis that the shown dataset path is backed by a mapping; confirm with a matching authorized `findmnt` observation and mapping state. The sizes are rounded for illustration, not a claim that metadata has zero overhead. The remaining disk region and any other volumes are not proven encrypted. An inner filesystem UUID is different from an outer LUKS UUID and from a partition identifier.

### 4.6 Persistent configuration awareness

On systemd-based distributions, `/etc/crypttab` can describe encrypted block devices to be unlocked through the boot/service integration. Its conceptual fields are mapping name, encrypted-device reference, key source (or prompting indication), and optional settings. `/etc/fstab` describes mounting filesystems; it is not the LUKS key database. Other init systems or distribution-specific initramfs tools may use different integration. A root filesystem has an especially early boot dependency on unlocking.

Paper representation only, not a deployable line:

```text
# Fictional field schema; do not install or apply
MAPPING_NAME  ENCRYPTED_DEVICE_REFERENCE  KEY_SOURCE_OR_PROMPT  OPTIONS
```

The unlocking device reference must identify the intended encrypted layer, while mount configuration identifies the intended inner filesystem or mapped device. A wrong identifier, unavailable key service, incompatible recovery environment or unattended prompt may make the machine unavailable. Never edit `/etc/crypttab`, `/etc/fstab`, initramfs, TPM settings or boot configuration in this lesson. Any future change requires a separate authorized recovery plan, version-specific documentation, console access and an independently recoverable backup. Automated unlock is a security decision: convenience must be balanced against where and under what conditions the key is released.

## 5. Key management, recovery and the encryption lifecycle

### 5.1 Key inventory without storing keys

A cryptographic key has a lifecycle: generation, distribution or enrollment, activation, authorized use, rotation or retirement, recovery and eventual destruction subject to retention policy. A key inventory should track identifiers and responsibilities, not raw cryptographic material. A passphrase used for unlocking is sensitive even when it is not the volume key. A recovery credential has equivalent access implications when it can unlock the same payload.

A fictional inventory (I):

| Item label | Purpose | Custodian | State | Recovery dependency |
|---|---|---|---|---|
| VOLUME-A | Dataset volume key | Protected by container/keyslots | Active | Matched payload and usable unlocking mechanism |
| UNLOCK-A | Normal unlock method | Authorized operations role | Active | Approved passphrase/token workflow |
| RECOVERY-A | Alternative unlock method | Separate recovery custodian | Sealed under policy | Tested independent access process |
| HEADER-A-v2 | Current header backup | Restricted backup custodian | Retained | Correct volume and valid matching unlock material |
| DATA-A-v5 | Dataset backup generation | Backup service | Retained | Independent decryption access and verified restore |

These labels are not credentials or real header backups. A production inventory also needs scope, key version, owner, applicable policy, retention, authorized consumers, lifecycle event timestamps and an escalation contact. Do not record actual key bytes, passphrases, secret values or full recovery tokens in engineering notes. Access logs should identify an authorized principal and action, not the secret it read.

### 5.2 Unlock credential rotation versus data-key rotation

Suppose a conventional LUKS container has two working keyslots, A and B, both unlocking volume key V. The normal unlocking credential for A must be changed. The safe administrative *plan* is to preserve a verified alternative, authorize an additional or replacement method, verify it can unlock the intended volume in a controlled recovery environment, review dependencies, then retire the old method only after approval. Exact operations depend on the installed version and organization policy and are beyond this lesson. Do not perform keyslot changes now.

Changing an unlocking passphrase usually changes the protected keyslot material, not the volume key encrypting existing sectors. If the actual volume key is compromised, merely changing the passphrase will not protect data from someone who already has that key. Authorized replacement of the data-encryption key requires a reviewed re-encryption or migration strategy, with backups, compatibility, interruption recovery, and verification of what copies still use the old key. Previously stolen plaintext cannot be made secret again by re-encrypting the current volume.

The same distinction appears in service key management: rotating an API token at its issuer differs from rotating a key-encryption key or data-encryption key. Old encrypted backups may intentionally require retired decryption keys. Revoking authorization for a credential does not necessarily destroy every historic copy of that credential or ciphertext. Retention and retirement policies must account for actual recovery needs and compromise risk.

### 5.3 Header backup and data backup are different

For LUKS, a protected binary backup of the relevant header and keyslot area may support recovery if live metadata is damaged. It does not contain a complete copy of the encrypted data area. Conversely, an encrypted payload without usable metadata and key material may not be recoverable. A whole-container backup can include both, but it still needs independently accessible unlocking material. A logical backup copied through an unlocked filesystem may contain plaintext unless the backup destination or backup format protects it separately.

There is an important security consequence of retaining header backups: a header/keyslot backup and a credential valid when it was made can potentially unlock the matching encrypted data even if that credential has since been changed or removed from the current header (provided the relevant volume key/data relationship remains valid). Therefore header backups require confidential custody and retention control; treat them as sensitive recovery artifacts. Removing a live keyslot alone is not a complete revocation guarantee against holders of previous matching headers or volume keys.

Do not restore a header merely because a passphrase fails. An incompatible, stale or wrong header may make recovery worse. Initializing a fresh LUKS container on an old encrypted payload does not recreate the original random volume key. Keep original evidence, identify the actual storage and version, and escalate to the authorized recovery owner. No header backup, repair, restore or regeneration will be performed here.

### 5.4 Recovery requirements and failure domains

| Dependency | What can go wrong? | Proposed control and independent verification |
|---|---|---|
| Encrypted payload | Disk damaged, deleted or overwritten | Independently recoverable backup; restore to isolated destination and validate expected content |
| Header / keyslot metadata | Corruption, overwritten header, incompatible version | Controlled matching backup and version record; recovery specialist verifies association and recovery method |
| Unlock method | Forgotten passphrase, lost hardware token or unavailable key file | Approved independent recovery credential; periodic controlled recovery rehearsal |
| Recovery custodian | Unavailable person, revoked identity, lost records | Documented responsibilities, authorized alternative custodian and audited access |
| Key service | Network or identity service outage; circular dependency | Approved break-glass arrangement outside the dependency chain, tested under policy |
| Restored filesystem | Missing files, metadata differences, damaged application state | Trusted manifest, expected file count, ownership/access checks and application-level validation |

A backup stored only on the original disk does not address loss of that disk. A recovery password stored only inside the volume it unlocks creates a circular dependency. A backup stored alongside an unrestricted key may fail the offline-theft threat model. Separation does not mean making recovery impossible: design distinct access responsibilities and approved access paths for the required recovery time. A VM snapshot is useful for a specific rollback purpose but may share the host storage and omit external volumes or key-service state.

A recovery runbook should state the authorized owner, incident trigger, source identity, version, protected artifact locations (references only), access procedure, independent restore target, verification oracle, expected timing, escalation and cleanup. For actual recovery, preserve originals and work on authorized copies where feasible; never experiment on the sole remaining copy. The full backup process belongs to the later backup lesson.

### 5.5 Worked calculations (I)

These examples teach reasoning; they are not measured storage-encryption overhead, security targets or performance benchmarks.

**Example A — capacity.** An illustrative 10 GiB container has 32 MiB unavailable to its data area. Since 1 GiB = 1024 MiB, total capacity is 10,240 MiB. Subtract 32 MiB to obtain 10,208 MiB, or 9.96875 GiB. A filesystem created inside it would have further overhead, so this is not free file storage. Real LUKS layouts and sector alignment vary; obtain actual usable sizes from the authorized inventory rather than hard-coding this value.

**Example B — idealized throughput.** Suppose a sequential path could read 400 MiB/s and perform the required encryption at 250 MiB/s. If pipelining is ideal and those are the only bottlenecks, throughput cannot exceed the smaller rate, 250 MiB/s. Reading or writing a 2 GiB payload (2048 MiB) then has an ideal lower time bound of 2048 / 250 = 8.192 seconds. Without that cryptographic bottleneck, the 400 MiB/s ideal bound is 5.12 seconds. In reality, CPU contention, memory, storage, I/O size, parallelism, filesystem overhead, caching and software/hardware acceleration affect measured rates. Do not benchmark shared hosts or infer a universal slowdown from this arithmetic.

**Example C — recovery planning.** A fictional backup completes at 01:00 and the source becomes unrecoverable at 07:30. The maximum lost interval relative to that backup point is 6 hours 30 minutes, assuming a consistent snapshot exactly at 01:00 and no newer recoverable data. If the target RPO is 4 hours, this scenario misses the target by 2 hours 30 minutes. If the approved credential retrieval takes 12 minutes, restore takes 38 minutes and validation takes 10 minutes sequentially, estimated recovery time is 60 minutes. An RTO of 45 minutes is missed by 15 minutes. Encryption protects confidentiality; it does not fix the backup interval or speed the recovery workflow. The numbers are fictional and must not be asserted as actual service metrics.

## 6. Secret-storage and delivery mechanisms

### 6.1 A volume is not a vault

Reuse the previous lesson's definition of a secret. Disk encryption protects covered blocks against defined storage threats. It is not an application interface for issuing credentials, authorizing each retrieval or revoking an API token. If a service can read a token file after the disk is unlocked, compromise of that service can still expose the token.

A secret store can combine protected storage, identity-based access policies, audit records, versioning, time-limited credentials and rotation. Some stores use an external key management service (KMS) or hardware security module (HSM) for protected key operations. Different products expose different guarantees: a KMS is not necessarily an arbitrary secret vault; an HSM does not automatically protect plaintext already returned to an application. A hardware-backed unlocking method may bind key release to a device or platform condition, but must be evaluated with authentication and recovery policy. Do not enroll actual hardware tokens or configure a provider in this lesson.

### 6.2 Common choices and trade-offs

| Mechanism | Appropriate use | Limitations and requirements |
|---|---|---|
| Private owner-only file on encrypted storage | Small local development or approved service configuration | Must manage path traversal, ACLs, backups and runtime access; not suitable as a general multi-tenant vault |
| OS credential/keyring mechanism | Local user-session credential handling | Session availability, unlock state and provider implementation vary |
| Service-manager credential delivery | Scoped service input supplied at runtime, e.g. systemd credentials on supported versions | Manager policy and file ownership matter; service can still read its own secret; not identical to encrypted credential storage |
| Centralized secret manager | Shared services requiring scoped retrieval, audit and rotation | Network, identity, provider availability and cost; bootstrap credential must be protected |
| KMS / hardware security module | Manage or perform cryptographic operations with controlled key access | Not every key is non-exportable; integration, permissions, audit, recovery and provider capabilities must be reviewed |
| Workload identity and short-lived credentials | Avoid a long-lived static token where provider supports it | Trust setup, renewal, audience/scope and failure handling still needed |

A local file mode such as 0600 is a conservative starting point under an appropriate owner and private parent; effective access also depends on ACLs, policy and privileged processes. File modes do not provide encryption. An encrypted local file protected by a passphrase stored next to it in plaintext may not mitigate offline theft if both are accessible to the same adversary. Centralized retrieval does not guarantee perfect secrecy: the destination process and any output copies must be protected too.

For supported systemd versions, `LoadCredential=` conceptually supplies service-scoped credential files and `LoadCredentialEncrypted=` accepts appropriately encrypted credential input. The service manager may expose a credential directory to the service. Exact protection, availability, encryption bindings and configuration vary by version and system. This is architecture awareness only: no unit edits, manager commands that change state, or credential generation. Refer to lesson 47 for the general service-unit foundation. Avoid storing real secret values directly in service definitions, command arguments or broad environment dumps; an environment variable can be inherited or exposed by debug tooling. The preceding lesson owns those leakage paths in detail.

### 6.3 Envelope encryption (conceptual)

Envelope encryption is a useful model when many objects need protection and central key policy. A data-encryption key (DEK) protects the data; a key-encryption key (KEK) protects the DEK. Store ciphertext, the wrapped DEK and format-required metadata; control KEK use separately. On an authorized read, the key service or approved component unwraps the DEK or performs the permitted operation; the application decrypts and authenticates the payload according to the selected format. Some integrations keep particular keys inside hardware or a service boundary, while others return short-lived key material to the authorized workload. Do not assume a specific provider design.

```text
Data ----------------- encrypt with DEK -----> ciphertext + format metadata
                         |
                         DEK
                         |
                wrap with managed KEK --------> wrapped DEK

Authorized read: approved identity -> key policy -> unwrap/access DEK
                 -> authenticated decrypt -> application plaintext
```

Rewrapping a DEK under a new KEK is distinct from re-encrypting the payload with a new DEK. The right migration depends on which key is compromised, old ciphertext/key copies and policy. This model is an analogy for separating unlocking material from the volume key; it is not an assertion that LUKS is a cloud KMS or that its metadata format matches application envelope encryption. Application cryptography implementation belongs to later engineering work.

### 6.4 Safe lifecycle and incident response

Define which identity may obtain which secret, for which resource, with which lifetime. Keep independent access records, not secret values. Use the smallest access scope required. Deliver credentials through a reviewed method, minimize plaintext persistence, refresh credentials before expiry and verify service behavior. A replacement file does not prove a running process has reloaded it. Verify actual consumer adoption using safe functional tests, and verify issuer-side expiry or revocation of a leaked token. Never make a compromised credential valid again as a rollback strategy.

For a lost or exposed disk unlocking credential, investigate which metadata backups or ciphertext were also exposed, whether alternative authorized unlock methods survive, and whether the volume key might have been compromised. Preserve evidence and escalate to the responsible owner. Do not run a key-changing operation as the first diagnostic. For a suspected secret-store compromise, contain access, investigate affected credentials and dependencies, rotate/revoke at the correct authorities, restore trusted service state, and verify recovery. Use the established incident response procedure; a generic shell command cannot safely resolve every situation.

## 7. Guided practical — synthetic representation and recovery evidence

### 7.1 What this exercise does and does not demonstrate

The roadmap permits conceptual and synthetic demonstrations. This exercise tests three observable facts using a fabricated payload: Base64 can be reversed without a key; an expected digest can detect a content discrepancy; a restored file can be independently compared. It does **not** encrypt any data, create a LUKS header, verify a live keyslot, test a secret store or prove cryptographic security. The paper diagrams and recovery inventory support the remaining awareness objectives. Do not substitute actual credentials, confidential data or real filesystem metadata.

Requirements: an authorized non-root Linux shell with Bash, GNU-compatible `mktemp`, `stat`, `base64`, `sha256sum`, `cmp`, `wc`, `cp`, `rm`, `rmdir`, `chmod`, `id`, `cat` and `ls`; all usually available in the intended distribution track. Class R means observation, class F means modification of only the new fixture. Verify the tools with `command -v` individually; if unavailable, use the supplied example and mark practical evidence pending. No package installation is required. Use a dedicated shell; close it after the exercise. Proposed payload budget: less than 64 KiB total logical test data and scripts, one foreground checker, no background processes. The fixture is private, not a sandbox against other processes of the same UID. Stop if the workspace is shared, a path is unexpected, a command fails unexpectedly, or privileges are requested.

### 7.2 Admission and private fixture creation

First check your identity and actual working directory, and confirm the directory is a Linux-native lab location with no host share. On WSL use an authorized Linux-home location only, not `/mnt/c`. A restricted container may lack a home directory suitable for the exercise; if so, use a pre-approved private native scratch directory under your own identity, or use a disposable VM. Run the following blocks in order, in the same dedicated Bash shell. Do not run the remainder of a block following an unexpected failure. The `exit` checks terminate only your dedicated lab shell.

```bash
# R — admission; manually confirm the physical path before proceeding.
test "$(id -u)" -ne 0 || exit 1
cd -- "$HOME" || exit 1
pwd -P
for tool in bash mktemp stat base64 sha256sum cmp wc cp rm rmdir chmod id cat ls; do
    command -v "$tool" >/dev/null || exit 1
done
```

```bash
# F — create new, dedicated fixture; no existing paths reused.
umask 077
physical_home=$(pwd -P) || exit 1
LAB=$(mktemp -d -- "$physical_home/encryption-awareness.XXXXXXXX") || exit 1
cd -- "$LAB" || exit 1
printf 'alpha' > payload.txt || exit 1
base64 -- payload.txt > encoded.txt || exit 1
base64 --decode -- encoded.txt > restored.txt || exit 1
sha256sum -- payload.txt > payload-manifest.txt || exit 1
stat -c '%a %n' -- . payload.txt encoded.txt restored.txt payload-manifest.txt
```

Expected modes on a normal Linux-native filesystem with no overriding default ACL: directory 700, regular files 600. Inspect actual modes, ownership and location. If inconsistent, stop and investigate; do not weaken access to make progress. The manifest names the known synthetic file only. No external or user-supplied manifest is used. Keep the reference manifest unchanged after it is produced. It is trusted for this exercise because you created it from the known payload in the private workspace, not because it is a signature or immutable record.

### 7.3 Predict, observe, verify (R)

The original payload has five ASCII bytes, with no trailing newline. Base64 maps groups of three input bytes to four encoded characters and pads the last group when necessary. For N = 5, 4 × ceil(5/3) = 8 characters; GNU `base64` adds a newline for this short output, producing a nine-byte file. The expected representation is `YWxwaGE=` followed by a newline. Anyone who can read the representation can decode it without a secret; it is **not ciphertext**. SHA-256 outputs a 256-bit digest (32 bytes, normally represented by 64 hexadecimal characters); the checksum manifest additionally contains separators and the filename.

```bash
# R — safe to display only the known fabricated encoding and sizes.
cat -- encoded.txt
wc -c -- payload.txt encoded.txt restored.txt
cmp -s -- payload.txt restored.txt
status=$?
printf 'byte comparison status=%s\n' "$status"
sha256sum --check -- payload-manifest.txt
status=$?
printf 'manifest check status=%s\n' "$status"
```

Illustrative expected output (I), not a record of your execution:

```text
YWxwaGE=
5 payload.txt
9 encoded.txt
5 restored.txt
19 total
byte comparison status=0
payload.txt: OK
manifest check status=0
```

The GNU `wc` display spacing can vary. `cmp -s` reports success by status, not text. In GNU `cmp`, 0 means equal, 1 different and 2 trouble; distinguish a discrepancy from unreadable input. The `sha256sum --check` status is zero when the check succeeds and nonzero on a failure. Check statuses immediately rather than after another command. The examples use the checksum manifest you generated; do not pass arbitrary untrusted manifests to a check command. Successful checks establish byte equivalence and expected digest, not origin authentication, access controls, encryption or durability.

### 7.4 A bounded verification script

Create a small checker in the same fixture. It checks the exact known files without opening other paths or interpreting an arbitrary checksum manifest. It compares the manifest line to a fresh digest of `payload.txt` (not a manifest-driven traversal), decodes only the small fabricated representation into a comparison pipeline, and separately compares the restored bytes. The fixed-size budget avoids unbounded input processing in this controlled fixture. It rejects symlinks and multiply linked inputs; these checks are teaching safeguards, not a race-proof sandbox or protection against a malicious concurrent owner. Do not run the script in an untrusted or shared directory.

```bash
# F — write reference checker in the fresh lab directory.
cat > verify-demo.sh <<'SCRIPT'
#!/usr/bin/env bash
# Scope: fabricated encryption-awareness fixture only.
set -u -o pipefail
fail() { printf 'FAIL: %s\n' "$1" >&2; exit 1; }
(( $# == 0 )) || fail 'unexpected argument'
[[ $(id -u) != 0 ]] || fail 'non-root only'
physical=$(pwd -P) || fail 'cannot resolve workspace'
[[ ${physical##*/} == encryption-awareness.???????? ]] || fail 'wrong workspace'
[[ -O . && $(stat -c %a -- .) == 700 ]] || fail 'private owned workspace required'
for name in payload.txt encoded.txt restored.txt payload-manifest.txt; do
    [[ -f $name && ! -L $name && -O $name ]] || fail "invalid input: $name"
    [[ $(stat -c %h -- "$name") == 1 ]] || fail "linked input: $name"
    [[ $(stat -c %a -- "$name") == 600 ]] || fail "unexpected mode: $name"
    size=$(stat -c %s -- "$name") || fail "cannot inspect: $name"
    [[ $size =~ ^[0-9]+$ ]] || fail 'invalid size'
    (( size <= 4096 )) || fail "input exceeds budget: $name"
done
expected=$(cat -- payload-manifest.txt) || fail 'reference read error'
actual=$(sha256sum -- payload.txt) || fail 'digest error'
[[ $actual == "$expected" ]] || fail 'payload digest differs from reference'
if ! base64 --decode -- encoded.txt | cmp -s -- payload.txt -; then
    fail 'encoded representation differs or cannot be decoded'
fi
cmp -s -- payload.txt restored.txt || fail 'restored bytes differ or cannot be read'
printf 'PASS: reference digest, encoding and restored bytes agree\n'
SCRIPT
bash -n verify-demo.sh || exit 1
bash verify-demo.sh
status=$?
printf 'checker status=%s\n' "$status"
```

`set -u` treats unset variables as errors. `pipefail` means the decoding/comparison pipeline fails if either component fails. The script exits with 1 on its explicitly detected failure conditions; syntax/runtime failures may have other statuses. It reads only the known named files within the admitted workspace. It cannot prove provenance if an attacker can change both the payload and trusted reference, and it cannot prove that the comparison occurred atomically. A private directory is not a security boundary against privileged or same-identity processes. Do not adopt this exercise script as a production integrity-verification tool.

Expected status: 0 and the PASS line. If the script fails, investigate the exact reason and preserve the reference; do not regenerate the manifest just to make a check pass. A backup restore requires an independent reference, not an expectation invented after restoration.

### 7.5 Controlled failure and recovery (F/R)

The following changes only the synthetic restored copy. Never mutate an encrypted source or real backup to demonstrate a failure. The original five-byte payload and reference remain unchanged. Predict the status before running the checker.

```bash
# F — deliberately alter ONLY the fabricated restored copy.
printf 'alphX' > restored.txt || exit 1
if bash verify-demo.sh; then
    negative_status=0
else
    negative_status=$?
fi
printf 'negative test status=%s\n' "$negative_status"
# Restore the synthetic copy from the unchanged encoded representation.
base64 --decode -- encoded.txt > restored.txt || exit 1
bash verify-demo.sh || exit 1
[[ $negative_status == 1 ]] || exit 1
```

Expected outcome: status 1 for the deliberately altered copy; status 0 after restoration. The mutation has the same length as the original, which demonstrates why size equality alone is insufficient. The input/reference checks remain separate. A production recovery must use a vetted backup from an independent failure domain, authenticate data when required, verify metadata and run application checks. This exercise uses the same directory and disk; it is only a simulation of content restoration, not disaster recovery.

### 7.6 Key-recovery paper exercise (S)

Use the fictional inventory in Section 5.1 and the following circumstances. Write a decision table with the columns: incident, affected artifact, likely remaining recovery dependency, next authorized action, evidence required, and action that must not be attempted. Do not use a real encryption key, device or configuration. Guided first case: normal credential unavailable, matching container intact, separately held recovery credential known to the authorized custodian. Possible recovery depends on that credential actually working with the intended container. Request a controlled recovery test through the custodian; do not reinitialize the header or discard the alternative credential. A label that says RECOVERY-A is not evidence of usable unlocking access.

Then consider independently: header unavailable but ciphertext remains; ciphertext lost but the header survives; stolen old header and old passphrase with corresponding encrypted payload; unlocked worker compromised; key service unavailable at reboot. No command execution is required. For each case, separate what is known, what is inferred, what must be verified and whether availability or confidentiality is at risk. Answers to these independent variations are deliberately not provided here.

### 7.7 Optional environment observation (R only)

Check availability with `command -v cryptsetup`. If it succeeds, inspect `cryptsetup --version` or the installed manual. Do not inspect any real devices as a follow-on. If you have an already-provisioned, explicitly authorized disposable VM with a dedicated scratch encrypted mapping, a mentor may supervise the limited observations described in Section 4.4: compare the approved target's outer container, mapping status and inner mount source; record only redacted type/state information. No new mapping or header is required. If any observation needs unavailable privilege or a missing device, stop rather than escalating. Use the fictional topology in Section 4.5 and mark live observation pending. Reading a device header is not an unlock test, and observing a `crypt` layer does not prove the security of its keys or coverage of other paths.

### 7.8 Cleanup, recovery and evidence (F/R)

Verify you are still in the private directory and that it contains only the expected five files. Preserve a redacted note of actual statuses, size counts and predicted versus observed outcomes outside the fixture if required by the course. Do not store any credential values. Remove only the exact named files and empty directory after visually confirming the inventory; no recursive deletion. If unexpected entries exist, stop and investigate rather than using a broader removal command.

```bash
# F — after visually confirming this is the exact admitted fixture.
[[ $(pwd -P) == "$LAB" && ${LAB##*/} == encryption-awareness.???????? && -O . ]] || exit 1
ls -la -- .
# Continue with these commands only if the listing is exactly the expected fixture.
rm -- payload.txt encoded.txt restored.txt payload-manifest.txt verify-demo.sh || exit 1
cd -- "$HOME" || exit 1
rmdir -- "$LAB" || exit 1
[[ ! -e $LAB && ! -L $LAB ]] || exit 1
printf 'synthetic fixture removed\n'
unset LAB
```

Removing synthetic files is ordinary cleanup, not secure erasure. Do not infer that unlinking a real secret destroys all copies, SSD remappings, snapshots, caches or backups. Real media sanitization and credential revocation require approved policies and are not this exercise. No persistent encryption configuration or key material was changed, so no system rollback is required. An unexpected fixture failure can be handled by preserving evidence and discarding the authorized fixture or guest after inspection.

## 8. Troubleshooting and safe change planning

### 8.1 Diagnose by layer rather than guessing

A failure at an application path can originate in several layers. Build a hypothesis tree. Start with the expected path, owner, application behavior, and approved non-secret observations. Then distinguish an unavailable storage device, unavailable decrypted mapping, missing inner filesystem or mount, access-policy denial, and unavailable external credential service. A service may fail because a dependency is not ready even when the encryption configuration is correct. Do not treat a generic permission error as proof that the disk is locked.

| Symptom | Possible explanation | Safe next step | Avoid |
|---|---|---|---|
| Storage path absent after boot | Mapping absent, mount missing, boot integration dependency failed | Authorized scratch topology and relevant redacted logs; confirm the expected mapping and mount independently | Reformatting or trying arbitrary UUIDs |
| Unlock method fails | Wrong device, keyboard/input issue, unsupported format, retired credential, damaged metadata | Confirm identity and approved credential procedure, check version, escalate to custodian | Repeated guesses, deleting keyslots, regenerating header |
| Mapping present but data path inaccessible | Filesystem not mounted, path traversal/DAC/ACL/MAC denial, service identity | Read-only status and permissions of approved paths; review expected service identity | World-writable modes, disabling MAC |
| Disk decrypted but application data corrupt | Independent filesystem, write consistency, backup or integrity issue | Preserve evidence; use verified backup and storage recovery process | Assuming encryption authenticates every sector or running generic repair on live data |
| Backup cannot be restored | Missing header, wrong key version, retired KMS access, data damage or backup gaps | Check approved artifact and recovery inventory; controlled test on isolated copy | Editing sole remaining backup |
| Service gets access denied from secret store | Wrong workload identity/scope, expired token, network or policy issue | Scoped status and safe audit metadata, authority-side verification | Printing credentials, disabling TLS or broadening permissions blindly |
| Encrypted volume unlocked but theft concern persists | Keys remain active, plaintext copies or backups outside boundary | Threat-model review, identify authorized data paths and incident owner | Claiming encryption solved all runtime or physical threats |

A read-only inspection may be impossible in a restricted environment. Record the actual nonzero status, tool version and scope; avoid interpreting lack of access as proof of a missing key or unencrypted device. Follow the subsequent mandatory access-control lessons for policy diagnosis. Avoid copying real error logs into public notes; even metadata may be confidential.

### 8.2 Safe change proposal (paper only)

Suppose a team wants to encrypt a new dataset volume before onboarding confidential data. The proposal is not “run cryptsetup”. Write a plan with a data classification, threat model, supported distribution and filesystem, storage identity, intended encryption layer, key custody, independent recovery artifact locations, downtime, approval owner and test plan. The primary disk and any existing production data are explicitly out of scope. Before any future real change, require a correctly identified dedicated disposable disk or approved migration target, independent backup, version-matched recovery tools, known console access, verified rollback trigger, permission and resource budget. Verify the plaintext is not unintentionally left in staging, temporary paths or backups.

For a new isolated volume the conceptual stages are: identify approved target → select supported architecture → create protected container through approved procedure → establish mapping → provision filesystem → mount → validate confidentiality boundary and functional read/write → validate recovery. These are responsibilities, not runnable commands. Any formatting step can destroy data on the selected target. No experimental encryption or formatting is authorized by this lesson. In a real migration, retaining the old authorized source until the verified cutover may be important, but that source itself remains sensitive and subject to the organization's approved retention and sanitization policy. Rollback must not restore compromised credentials or overwrite the only good copy.

### 8.3 Three simulated incidents (S)

**Incident A — stolen powered-off workstation.** The dataset volume was protected with a strong unlock policy, but a plaintext data export was copied to an external drive. Determine which copy remains exposed and which controls must be reviewed. Disk encryption applies to the encrypted region only. Investigate the external copy independently; do not infer its protection from the workstation's configuration.

**Incident B — unlocked inference host.** A service legitimately reads model weights and a bearer token. An attacker compromises that service. At-rest encryption can still protect powered-off storage from another attacker, but does not block the compromised authorized process from reading its authorized plaintext. Prioritize containment, service identity and access review, issuer-side token revocation, and trusted restoration. Do not turn off disk encryption or dump process secrets to diagnose the incident.

**Incident C — unavailable recovery.** An encrypted backup is intact but its only usable unlocking credential was stored in the destroyed system. A successful checksum does not make it recoverable. Investigate whether an approved independent recovery method exists; if not, the data may be unrecoverable. Escalate to the custodian. Never promise that a new header, new passphrase or backup checksum can recover missing key material.

## 9. Environment compatibility and operational trade-offs

| Environment | What can be learned here | Boundary / compatibility |
|---|---|---|
| Native Linux | Private synthetic files and basic tool availability | No device/admin configuration; real root encryption outside lesson |
| Disposable Linux VM | Same exercise; optionally observe an already provisioned authorized scratch mapping | Hypervisor identity, console, snapshots and independent recovery; no host disk passthrough or shared folders |
| WSL | Synthetic exercise on approved Linux-native home | Underlying Windows disk protection, virtual-disk storage and Linux layers are distinct; do not change Windows/WSL storage or assume DrvFS permissions equal native Linux |
| Container | Synthetic files and command availability | Container may lack device access, mapper, capabilities or kernel visibility; do not run privileged or mount host devices |
| Cloud VM | Conceptual provider-managed volume versus guest-level encryption | Different key ownership and snapshot trust boundaries; no paid cloud resource required |
| No suitable environment | Diagrams, worked calculations, fictional topology and recovery inventory | Actual file/command and live observations remain pending; paper work is not execution |

Performance depends on cipher/mode, acceleration, CPU and memory availability, data size, I/O pattern, storage and software. Encryption is not compression; already encrypted data commonly compresses poorly. Encrypted payload and metadata can require extra space; do not assume fixed percentage overhead. Filesystem encryption granularity may improve usability for multiple users but also complicate access and backups. Block encryption simplifies ordinary application integration but expands the plaintext trust boundary when unlocked. Application encryption can protect objects across storage services at the cost of additional software complexity, schema/format compatibility and key access. Key-service availability, audit requirements, rotation and disaster recovery may dominate operational costs. Compare against a defined threat model and measured, authorized workload, not universal performance or security claims.

Availability and confidentiality can conflict: unattended unlocking may simplify boot but increase trust in platform and key-release controls; a manually entered recovery credential may protect against certain threats but delay service restoration. Balance with documented access policy, emergency access and tested recovery. Do not buy hardware, a paid secret manager or a cloud VM to complete this lesson.

## 10. Applications in engineering disciplines

| Discipline | Application | What to verify |
|---|---|---|
| Software/backend engineering | Store application records and service credentials with separate access controls | Service identity and protected key access; no secret in logs; verified backup |
| Data engineering | Protect staging datasets and long-term backups | Coverage of temp files, exports, replicas, and restored data |
| DevOps/SRE/platform engineering | Encrypted disks, service credential delivery and recovery runbooks | Boot dependency, actual functional service behavior and authorized key recovery |
| ML and MLOps | Protect sensitive datasets, checkpoints and model registries | Artifact integrity, scoped access, storage/backup coverage and recovery workflow |
| Generative AI and agent engineering | Protect provider tokens, retrieval corpora and trace artifacts | Minimal access, secret lifecycle, no credentials in traces/prompts and controlled exports |
| AI infrastructure/cloud engineering | Distinguish host storage encryption, tenant encryption and managed key service | Who controls keys, trust boundary, capacity/performance and recoverability |
| Solution engineering | Translate customer security requirements into deployable controls | Explicit threat model, supported architecture, evidence and ownership of recovery |

At this stage you are learning how to reason about local operating-system and storage mechanisms. Do not attempt to build a secret vault, enterprise KMS, production cryptographic service, multi-tenant security platform or distributed key-management system. Those require additional engineering and security knowledge.

## 11. Independent exercises (solutions intentionally withheld)

Attempt these without copying the guided answers. Use synthetic or paper evidence only. Do not execute encryption or device-changing commands. Record your reasoning and confidence; if unsure, consult the local documentation and revise. Use a new fixture for any repeated shell experiment.

### Beginner

1. Define plaintext, ciphertext, key, passphrase, hash, encoding and confidentiality in your own words. Give a separate use case for each.
2. Classify eight artifacts (a Base64 string, compressed archive, SHA-256 digest, encrypted file, password verifier, owner-only file, wrapped key and signed manifest) by the security property they do and do not provide.
3. Draw the read and write paths from an application to an encrypted block device. Identify where plaintext may exist.
4. Compare a powered-off stolen disk, a locked screen on an unlocked host and a compromised authorized service. State the relevant control for each.
5. Explain why `cryptsetup`, LUKS and dm-crypt are not synonyms and why a LUKS container is not a filesystem.
6. Explain the difference between unlocking, mounting, unmounting and closing; name the separate evidence for each state.

### Intermediate

7. Calculate the Base64 character count before line wrapping for 1, 3, 7 and 12 input bytes. Confirm one example with a fresh synthetic fixture, then clean up.
8. A fictional 24 GiB encrypted volume reserves 48 MiB for metadata/alignment. Calculate the available region in MiB and GiB before filesystem overhead. State assumptions.
9. Draw two possible storage stacks involving LVM, LUKS and ext4. Describe what an outer and inner UUID identify; do not use a real UUID.
10. Use the supplied topology to produce a minimal authorized observation plan. Explain why an unavailable command or denied header read cannot establish plaintext storage.
11. Construct a key-label inventory for two datasets, independent recovery credentials and two retained backup generations. Identify owners and a circular dependency to avoid.
12. In a fresh synthetic workspace, create a different fabricated payload, encode/decode it and compare it with a reference digest. Design one failure test that does not alter the original reference. Submit predicted and actual statuses and cleanup evidence.

### Advanced within foundational scope

13. An old unlocking passphrase was removed from the current header but a prior matching header backup survives. Explain the remaining confidentiality risk and what the incident owner needs to investigate.
14. A backup retains ciphertext and a header but no effective unlocking material. Explain the limitations of checksum success and how to improve future recovery design.
15. Select block, filesystem or application-level encryption for three fictional use cases: stolen laptop, per-user encrypted directories and portable confidential datasets. Explain metadata exposure and residual runtime threats.
16. Draft a secret-delivery design for a local ML job and a shared inference service, considering identity, rotation, logging and dependency outage. Do not choose a paid product or actual credential.
17. For a fictional workload requiring 3 GiB of I/O, with storage capacity of 300 MiB/s and crypto processing capacity of 180 MiB/s, calculate the ideal bottleneck throughput and time bound. Explain why this is not a benchmark.
18. Write a one-page paper recovery plan for an encrypted dataset volume, including recovery dependencies, a target RPO/RTO chosen for the fictional requirements, a restore verification method, explicit stop conditions and escalation. Identify the consequences of losing the only key or header.

## 12. Practical evidence, acceptance and mastery

### 12.1 Evidence template

| Field | Learner record (complete yourself) |
|---|---|
| Lesson and path | 41 — exact curriculum path |
| Environment | Distribution, kernel, Bash/coreutils version; private native lab confirmation; no identifying hostnames |
| Evidence class | D / I / S / E / P |
| Authorization and scope | Non-root identity, fixture or approved scratch mapping; no real secret or device writes |
| Hypothesis / prediction | Expected sizes, digest/byte equivalence, negative-case status, recovery status |
| Actual result | Redacted output and immediate statuses, or explicit pending reason |
| Independent oracle | Original known synthetic bytes; unchanged locally trusted reference; independent comparison |
| Discrepancy and resolution | Explain cause and safe correction, or stop/escalate |
| Cleanup / recovery | Exact fixture removal and absence verification; paper recovery dependencies |
| Remaining gaps | Live LUKS, platform or provider behavior not observed; no invented results |

Never submit real secrets, key fingerprints, raw header dumps, host identifiers, account details, actual provider audit logs or real storage inventories. The optional scratch observation should be summarized in a minimal redacted table, not a raw diagnostic export. Use evidence from your own execution rather than an illustrative output copied from the lesson.

### 12.2 Proposed lesson-level competency gates

These are proposed checks within the module's broader mastery framework, not source-mandated scores. Pass the knowledge gate when you can independently explain the threat model, layer distinctions, keyslot/volume-key relationship, header backup risk, metadata leakage, secret-store distinction and recovery dependencies. Pass the core synthetic practical gate when you safely create a fresh fixture, predict sizes, verify the known payload, detect the deliberate discrepancy, restore and recheck the copy, record statuses and clean up. Pass the reasoning gate when your independent incident and recovery plans preserve the original data, avoid unauthorized key/configuration changes and distinguish confidentiality, integrity and availability.

A conceptual learner can complete the diagram and simulation portion without cryptsetup. If live scratch inspection is unavailable, explicitly record P for that optional competency. Do not claim actual LUKS administration, successful real unlock/lock, live cryptographic integrity enforcement or tested secret-manager integration on the basis of a paper plan or synthetic encoding demonstration. If the exercise is blocked by the environment, revisit the relevant upstream skills and retry in an admitted environment. Any incorrect threat assumption or unsafe operation is a remediation requirement before advancing.

## 13. Consolidation and curriculum handoff

The central model is: encryption controls who can interpret protected bytes under a defined threat model; access controls determine who may operate on resources while the system is running; secrets management controls how sensitive authenticators and keys are obtained and used; backups and recovery preserve availability. Do not confuse these independent controls. LUKS metadata and unlocking credentials provide access to the encrypted payload, not a copy of the payload. A locked device, an unlocked mapping and a mounted filesystem are different states. A rotated passphrase is not necessarily a rotated data key. Always know what data, key and metadata survive a failure and how an authorized owner can independently verify restoration.

Continue to [SELinux, AppArmor and mandatory access control awareness](42-selinux-apparmor-and-mandatory-access-control-awareness.md), which introduces runtime policy beyond ordinary DAC. [Denial diagnosis](49-selinux-and-apparmor-denial-diagnosis.md) will develop evidence-based investigation. The [backup and restore lesson](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) and [backup project](../Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md) extend recovery and validation without requiring real credentials. Later practical storage, boot recovery and remote-server modules own their corresponding administrative procedures. Wait for the next scheduled lesson rather than applying encryption changes on your own system.
