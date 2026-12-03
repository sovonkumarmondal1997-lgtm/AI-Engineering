# 08 — Software Updates, Trusted Downloads and Package Provenance

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C04-Networking, Security and Reliability/`  
**Module:** `14-Computer-Security-Privacy-and-Reliability/`  
**Lesson:** 08 of 12 — Theoretical foundation with safe lesson-level practice

## 1. Introduction and learning objectives

Imagine that you are developing a small AI application. You use an operating system, a Python interpreter, a library to process documents, a machine learning framework and a code editor. Each of these components was developed by somebody else. Your application depends not only on your own code but also on the correctness and security of that software.

One morning, you receive a notification about a security update. Later, a tutorial recommends a new document-processing package. A search result offers an installer with a name almost identical to the one in the tutorial. The download page claims that the installer is verified and provides a SHA-256 hash.

Should you install it immediately? Does a matching hash establish that the installer is from the publisher you intended to trust? Does a genuine publisher signature establish that its code contains no security defects? What if an important update requires a restart while your experiment is running?

These questions bring together security, trust, maintenance and reliability. Updating software reduces exposure to known weaknesses, while installing software also introduces new code and trust relationships. A responsible engineer needs to manage both sides of that decision.

### 1.1 Prerequisites and readiness

| Earlier learning | Knowledge to recall |
|---|---|
| Module 07 — Motherboard, buses, devices and system boot | Firmware, boot components and operating system initialization are software-dependent. |
| Module 10 — Filesystems | Files contain bytes, and paths, permissions and content are different properties. |
| Module 12 — Software runtimes | Applications may depend on interpreters, libraries and other components. |
| Lessons 01–03 | Threats, vulnerabilities, risk, authorization and least privilege. |
| Lesson 05 | Credentials and secrets can be exposed by software operating with relevant authority. |
| Lesson 06 | Checksums, SHA-256, digital signatures, public keys and trusted reference values. |
| Lesson 07 | Data at rest, backup protection and the limits of encryption on an unlocked system. |

The primary prerequisites specified for this lesson are modules 07, 10 and 12, and lessons 05–06. The other entries are useful connections to prior learning, not new mandatory prerequisites. No programming experience, administrative permission or new software is required.

Before starting, answer these questions:

1. What is the difference between an executable file and the process that runs it?
2. What is a software dependency?
3. Why does a digest downloaded from an untrusted page not automatically establish authenticity?
4. If a process can read a secret, can encryption of the underlying disk necessarily prevent that process from reading it while the volume is unlocked?

If you cannot answer, revisit the relevant earlier lesson. You do not need to recall cryptographic equations or implement a package manager.

### 1.2 Learning objectives

By the end, you should be able to:

- Distinguish defects, vulnerabilities, patches, updates, upgrades and supported releases.
- Describe the basic update lifecycle, including verification after installation and a controlled restart where required.
- Identify trusted distribution channels and explain the purpose of publisher identity checks.
- Separate file integrity, authenticity, origin evidence, compatibility and behavioral safety.
- Explain what packages, dependencies, repositories, package managers and provenance attestations are.
- Recognize similar-name package confusion, unexpected publisher changes and missing verification evidence.
- Design a safe pre-installation checklist and maintenance plan, including recovery and verification considerations.
- Interpret existing update-status evidence without changing a system or claiming that an observed indicator proves security.

**Suggested study time:** 120–180 focused minutes, adjusted to mastery. Detailed laboratory and project activities occur later in this module.

## 2. Software, vulnerabilities and maintenance

### 2.1 Software is not a finished security decision

A program is a set of instructions and associated data that a computer can use to perform a task. A software product may include executable files, libraries, configuration defaults, documentation and other resources. It may also rely on an operating system, runtime, hardware driver or external service.

Software is built from assumptions. A developer may assume that an input has a particular format, that an account has already been authorized or that an operating system function behaves in a particular way. Mistakes in code, design or configuration can violate these assumptions.

A **defect** is a flaw that causes software to fail to meet an intended requirement. A **vulnerability** is a weakness that could be exploited or otherwise lead to a violation of security. Not every defect is a vulnerability. A misspelled button label may be a cosmetic defect; an incorrect access check may permit an unauthorized user to read protected data.

A software vulnerability does not mean the system has already been compromised. Exposure and exploitation depend on factors such as the affected version, configuration, available attack paths, applicable privileges and threat activity. Equally, the absence of a known vulnerability report does not establish that no weakness exists.

| Term | Meaning | Fictional example |
|---|---|---|
| Defect | A flaw relative to expected behavior | An editor displays an incorrect line count. |
| Vulnerability | A weakness relevant to security | A document parser fails to enforce an input boundary. |
| Security advisory | Published information about a security problem or response | A vendor identifies affected and corrected versions. |
| Patch | A correction to software, sometimes delivered as a complete replacement artifact | A library release corrects unsafe input handling. |
| Update | A delivered software change, which may contain many corrections and other improvements | A monthly OS maintenance release. |
| Upgrade | A transition commonly associated with a larger version or release change | Moving to a new supported major runtime version. |
| Mitigation | A measure that reduces risk without necessarily removing the underlying defect | An approved temporary restriction while a patch is prepared. |
| Supported release | A version or release channel receiving specified vendor maintenance under a defined policy | A maintained runtime branch. |

Product vendors use these labels differently. Some updates contain security fixes and feature changes together; a patch can be distributed as a complete new package rather than a small binary difference. An upgrade can contain important security fixes. Read release information rather than assuming what a version label means.

### 2.2 Why patching is a security and reliability activity

A correction can remove a known unsafe behavior or improve stability. Consider a fictional library that fails on a particular malformed document. The maintainer corrects its input validation and releases a new build. After the appropriate corrected build is installed and used, that specific weakness may no longer be present along that affected path.

```text
Before maintenance                  After approved maintenance
------------------                  --------------------------
Application                         Application
    |                                   |
    v                                   v
Library A, affected build           Library A, corrected build
    |                                   |
    v                                   v
Known unsafe behavior possible      Specific defect addressed

Remaining risk depends on other code, configuration and threats.
```

Installing a corrected file is not always sufficient. A running process may still have the previous library mapped into memory, an old copy may remain in a different environment, or an update may require a system restart. The engineer needs to verify which software is actually being used.

Patching contributes to all three CIA objectives:

- **Confidentiality:** corrections may prevent unauthorized disclosure.
- **Integrity:** corrections may prevent unauthorized alteration or incorrect processing.
- **Availability:** corrections may prevent crashes or disruptions.

An unsuccessful or incompatible update can also affect availability or integrity. Consequently, controlled maintenance is not the same as delaying security fixes indefinitely. It means prioritizing and applying them with appropriate compatibility, authorization and recovery considerations.

### 2.3 Support lifecycle and version awareness

Software maintenance usually follows a lifecycle: release, active maintenance, possibly an extended maintenance period, then end of support. The details vary by product, release branch, edition, service plan and vendor. Long-term support (LTS) generally indicates a branch with a defined longer maintenance period, not perpetual support or immunity from vulnerabilities.

A version string identifies a release according to that project's convention. For projects using a three-part version scheme, `2.4.1` might represent major version 2, minor version 4 and patch version 1. This is a useful example, not a universal interpretation. A higher number does not prove compatibility, security or availability of a fix.

Some distributions backport security corrections to an older upstream version while preserving compatibility. A package may retain its original upstream version number and use a distribution-specific revision to identify the corrected build. Compare the full version and vendor advisory for that environment rather than concluding that any older-looking number is vulnerable.

| Question | Why it matters |
|---|---|
| Which exact product and version is installed? | Different branches may be affected differently. |
| Is the installed release supported? | Unsupported versions may stop receiving important corrections. |
| Is the relevant advisory applicable to this version and configuration? | Not every vulnerability affects every installation. |
| Which fixed release does the vendor identify? | The correct update may differ across channels or platforms. |
| Are there prerequisites or known compatibility issues? | Updating a dependency may affect the programs using it. |
| Has the fixed component become active? | A downloaded or staged update is not necessarily effective yet. |

A vulnerability identifier such as a CVE can help correlate reports about a weakness. It does not itself establish your exposure, priority or the exact remediation. A severity rating describes a particular assessment of a vulnerability; operational priority also considers your environment, exploitation evidence, impact and compensating controls.

## 3. Trusted update channels and the update lifecycle

### 3.1 What an update channel is

An **update channel** is an established distribution mechanism and release stream through which software receives changes. It is not just a website. It may include service endpoints, package metadata, rules for choosing compatible builds and verification mechanisms. Examples include an operating system's built-in update service, a vendor-maintained application updater and an approved operating-system package repository.

A stable channel generally prioritizes production suitability, while preview, beta or development channels may provide earlier changes with different support and compatibility expectations. Names and policies differ. A preview release should not be selected merely because its version is newer.

The source of trust should be established independently: use the existing approved updater, documented vendor distribution path or organization-approved repository. Do not replace a configured channel with an unfamiliar mirror or accept a new signing key merely because an unexpected message requests it.

### 3.2 How an update works internally

The following is a conceptual lifecycle. An actual updater may combine steps, execute them automatically or use a different verification mechanism. This is not a sequence of commands to perform.

```text
Installed software identity + version + platform
                       |
                       v
        Approved update service / repository
                       |
                       v
      Obtain metadata and determine applicability
                       |
                       v
       Acquire selected software artifact(s)
                       |
                       v
          Verify integrity and trust policy
              |                       |
          acceptable               failure/unknown
              |                       |
              v                       v
      Stage and apply change      Stop / investigate
              |
              v
   Activate change (restart if required)
              |
              v
   Verify active version, security and functionality
              |
              v
       Record outcome or escalate failure
```

The metadata may describe versions, platform requirements, package sizes, expected digests and dependencies. A resolver or update service determines which artifacts are applicable. Authentication of metadata and software varies between systems; not all systems use exactly the same signature or trust-chain design.

The update may write replacement files, update an application bundle, migrate configuration or install a new runtime component. If a running process cannot safely switch to the new code, it may need to restart. An operating system update can also require boot-time operations. Verification afterward checks whether the intended change became active and whether essential functions still work.

### 3.3 Interpreting update status

| Possible status (illustrative wording) | What can be concluded | What cannot be concluded |
|---|---|---|
| Update available | The displayed service reports an applicable candidate. | The candidate has been installed. |
| Downloaded | Some update content has been obtained. | The corrected code is active. |
| Installing | A change is in progress according to the displayed service. | Installation will succeed. |
| Restart required | A restart or related action is needed according to the service. | The update has fully taken effect. |
| Installation failed | The attempted installation reported a failure. | The root cause is known or the old state is completely restored. |
| Up to date | No further applicable updates are reported by that service at that check. | Every installed application and dependency is supported and secure. |
| Status unavailable | No usable observation was obtained. | The system is out of date, secure or insecure. |

An update history describes reported past events. A version display identifies what a particular interface reports. Neither is a comprehensive audit of all running processes or software. If a status label is stale, record that limitation rather than extrapolating to the present.

### 3.4 Windows, macOS and Linux distinctions

| Environment | Typical approved OS maintenance path | Important distinction for this lesson |
|---|---|---|
| Windows | Windows Update or organization-managed servicing | Some changes require restart; separately installed applications may have separate update paths. |
| macOS | Software Update or approved organizational management | Opening Software Update can initiate a check; App Store apps and third-party apps may use other paths. |
| Ubuntu/Debian-family Linux | Configured APT repositories and associated package-management services | Signed repository metadata can authenticate the expected hashes of packages; other software distribution mechanisms have separate trust policies. |
| Other Linux distributions | Distribution-supported repositories and package managers | Commands, repository trust design and support schedules differ; do not assume APT behavior applies universally. |

These are examples of mechanisms, not directions to modify settings. Your operating-system version, edition and organizational policy determine what is accessible. Do not open an update interface if doing so could initiate a check, download or installation. In the practical exercise, already available history or supplied fictional evidence is sufficient for conceptual practice.

Automatic security updates can reduce the time that known vulnerabilities remain uncorrected. Managed environments may schedule or stage maintenance to protect business-critical operations. Neither a universal policy of immediately restarting every device nor a policy of permanently disabling automatic updates follows from this lesson. Work within the device owner's approved policy.

### 3.5 Application, runtime and firmware boundaries

An OS updater does not necessarily maintain every component on the device. A browser can have its own updater, a Python virtual environment can contain a different library version from another environment, and firmware updates can follow a hardware-vendor workflow. Some OS services also distribute selected drivers or application components; the exact coverage depends on the ecosystem.

Consider two hypothetical environments:

```text
Same workstation
├── System operating environment
│   ├── OS packages and services
│   └── Hardware drivers
├── Development environment A
│   ├── Python runtime
│   └── Document library v2.4.0
└── Development environment B
    ├── Python runtime
    └── Document library v2.4.1
```

Updating environment B does not establish that environment A was updated. Updating an OS may not correct a defect in an independently managed Python dependency. This is why a software inventory must identify the relevant installation or environment, not simply a product name. Firmware maintenance can have special recovery and power requirements; do not attempt it in this module.

## 4. Trusted downloads and publisher identity

### 4.1 The difference between obtaining bytes and obtaining trusted software

A download copies bytes from a source to your device. An installer, library, archive, notebook or script may subsequently cause code to execute. The trust decision concerns who supplied the bytes, whether they are the expected bytes, what they do and whether they are appropriate for your environment.

The fact that a file arrived successfully is not evidence that it is legitimate. A filename can be copied. A logo can be imitated. An encrypted HTTPS connection ordinarily protects transport to the authenticated endpoint when certificate verification succeeds; it does not establish that the endpoint is the intended software publisher or that its files are safe.

```text
User chooses source ----> Distribution endpoint ----> Downloaded bytes
      |                           |                          |
 Intended publisher?         Endpoint identity?        Expected artifact?
      |                           |                          |
      +---------------------------+--------------------------+
                                  |
                         Separate trust decision
                                  |
                 Compatibility + authorization + safety review
```

### 4.2 Establishing the distribution path

Prefer a documented vendor channel, an established official app store where appropriate, a distribution-maintained repository or a source explicitly approved by your organization. When looking for a package, begin from the project's known documentation rather than an arbitrary search advertisement or forwarded message. A project may have legitimate mirrors or multiple maintainers; the relevant question is whether the particular source is authorized for the intended artifact.

| Signal | What it may contribute | Why it is insufficient alone |
|---|---|---|
| Recognized official distribution path | Evidence about authorized source | A publisher or distribution channel may be compromised. |
| HTTPS with valid certificate | Authenticated encrypted connection to the endpoint | A deceptive endpoint can have valid HTTPS. |
| Matching expected file digest | Byte-level agreement with a reference | The reference may be untrusted or describe malicious bytes. |
| Expected trusted signer | Authenticated relationship to signing identity and signed content | A signer may publish insecure or compromised software. |
| Package provenance | Evidence of source/build/publishing origin | Origin does not establish safe behavior. |
| Release notes and supported versions | Maintenance and compatibility information | Documentation may be incomplete or inaccurate. |
| Reviews or popularity | Supplementary reputation signals | Reviews can be manipulated; popular software can contain defects. |

Do not bypass browser warnings, certificate checks, operating-system warnings or repository-signature verification. A warning is a reason to investigate, not proof that an artifact is malicious and not a reason to override protection to finish an exercise.

### 4.3 Download, install, import and execute are different actions

Downloading an artifact is not the same as installing it. Installation may change executable files, configuration and dependencies. A build or installation process may run code. Importing a library can also execute initialization code. Launching a program gives it access within its process authority. A notebook can contain executable cells, and some serialized model formats can invoke code during loading. These are trust-boundary crossings.

An ordinary text file is appropriate for a synthetic integrity demonstration. A real installer, package or model artifact is not necessary. Even previewing untrusted files can engage complex parsers, so the exercise uses only self-created plain text and supplied mock metadata.

## 5. Integrity, authenticity and software signatures

### 5.1 Review of Lesson 06

A cryptographic hash produces a digest of bytes. If a file changes, its SHA-256 digest will normally change; a match with a securely obtained expected digest is strong evidence of byte agreement, subject to cryptographic assumptions. SHA-256 represents 256 bits, commonly displayed as 64 hexadecimal characters.

A signature is generated using a signing key and checked with the corresponding trusted verification key or an accepted certificate-based mechanism. Successful verification provides evidence about the signed content and signing identity under the relevant trust assumptions. The expected signer matters, and verification must actually take place.

| Security question | Evidence or mechanism | What is still unknown |
|---|---|---|
| Is the file the expected sequence of bytes? | Digest comparison against an authenticated or otherwise trusted reference | Code behavior and the original source of those bytes. |
| Is the signed content associated with an expected signer? | Valid signature with appropriate identity and trust checks | Whether the signer or its build process was compromised. |
| Where and how was the artifact produced? | Verified provenance containing relevant origin claims | Whether those inputs or resulting code are safe. |
| Does it satisfy current functional and security expectations? | Appropriate review, testing and security analysis | Remaining untested behavior or unknown defects. |

A checksum suitable for accidental transmission errors is not necessarily suitable for adversarial integrity checking. Use a modern cryptographic digest such as SHA-256 for the latter; do not use a weak hash simply because it appears on a page. Cryptographic choices and signatures are not to be implemented from scratch in this lesson.

### 5.2 Worked example — a matching digest from the wrong source

Suppose a fictional publisher distributes `report-reader` version 2.4.1. Its trusted release record contains expected digest `H1`. An unrelated page distributes different bytes and lists digest `H2`, which correctly corresponds to its own file.

| Candidate | Locally computed digest | Trusted expected digest | Correct conclusion |
|---|---|---|---|
| Intended file | H1 | H1 | Byte check passes against the trusted reference. |
| Different file | H2 | H1 | Byte check fails; do not use it. |
| Different file with its own untrusted reference | H2 | H2 (untrusted) | Self-consistent, but not authenticated as the intended release. |

`H1` and `H2` are symbolic labels here, not real digest values. The third row demonstrates why a matching hash is only as useful as the reference's trustworthiness. It does not mean hashes are ineffective; it means the reference must be anchored to the intended artifact.

### 5.3 Code signing and verification

```text
Publisher / build system
        |
        v
     Artifact ------> Signing operation using private key
        |                          |
        |                          v
        +---------------------- Signature
                                   |
                                   v
                         Consumer verification
                         /       |          \
                  Artifact   signature   trusted key /
                  or digest              certificate policy
                         \       |          /
                          Verification decision
                                   |
                         Check expected identity
                         and applicable trust rules
```

A certificate can bind a public key to an asserted identity through a certificate authority and associated verification policy. Not all software ecosystems rely on the same public certificate infrastructure. Some use preconfigured distribution keys or other trust roots. Certificate validity, revocation, timestamps and platform-specific verification rules can affect the result. This is why reading the displayed signer name alone is not a complete cryptographic verification.

On Windows, Authenticode is a code-signing mechanism used for relevant file types and policies. On macOS, Gatekeeper and notarization provide platform-specific checks for applicable software; notarization addresses known malicious content under Apple's process, not all possible future malicious behavior. Do not override either platform's warnings. Neither mechanism replaces checking that the artifact is appropriate for your task.

### 5.4 Signed repository metadata: an Ubuntu example

A package need not carry a separately verified publisher signature on each file for a package manager to establish its integrity through a repository trust chain. In the Ubuntu APT archive, repository release metadata is signed by trusted archive keys. It includes hashes of package index metadata, and those indexes include hashes of package files.

```text
Configured trusted archive key
             |
             v
Verify signed release metadata
             |
             v
Check package index hash against authenticated metadata
             |
             v
Check package file hash against authenticated index
             |
             v
Apply repository policy and normal package-management controls
```

This is a simplified Ubuntu-specific trust-chain example, not a universal architecture for every Linux distribution or package ecosystem. The trust anchor is the approved repository key and applicable metadata verification policy. Replacing that key with one from an unverified source or disabling verification undermines the design. Even a package delivered correctly from the archive can contain a vulnerability. Trustworthy delivery and safe runtime behavior remain distinct.

## 6. Packages, dependencies and the software supply chain

### 6.1 Core vocabulary

| Concept | Explanation |
|---|---|
| Package | A distributed unit containing software or data and often metadata. |
| Library | Reusable code used by another program. |
| Dependency | A component required by another component to build, install or run. |
| Direct dependency | A component the project explicitly requires. |
| Transitive dependency | A component required through another dependency. |
| Repository / package index | A distribution service or catalog containing or describing packages. |
| Package manager / installer | A tool that finds, resolves, obtains and/or installs software according to ecosystem rules. |
| Build | The process of turning source and other inputs into a distributable artifact. |
| Artifact | A produced file or collection, such as a package archive, executable or container image. |
| Maintainer | A person or team responsible for some aspect of a project or release. |

For example, a Python project can distribute a wheel (a built distribution format) or a source distribution. A package installer may need build tools and additional dependencies to install from source. A Python distribution name and the import name used in code can differ. Do not assume that an import statement uniquely identifies a repository entry.

### 6.2 How dependencies enlarge the trust boundary

Consider the fictional document application below:

```text
Document application
├── doc-reader (direct)
│   ├── text-decoder (transitive)
│   └── archive-reader (transitive)
└── result-writer (direct)
    └── text-decoder (shared transitive dependency)
```

There are two direct dependencies and two distinct transitive dependencies. The repeated `text-decoder` label represents a shared dependency in this teaching graph; an actual environment may have complex version constraints and different resolution behavior.

**Worked calculation:** count unique dependency names excluding the application itself: `doc-reader`, `result-writer`, `text-decoder`, `archive-reader`. The total is 4, not 5. An inventory that lists only direct dependencies covers 2 of the 4 unique names in this toy example: `2 / 4 × 100 = 50%`. This is an inventory-coverage calculation, not a probability of compromise, vulnerability score or industry risk metric. Real inventories need versions, environments, optional dependencies and build-time dependencies where relevant.

Every dependency can introduce code, defects and additional trust relationships. More packages do not automatically imply a quantified increase in risk; a single highly privileged component can be more consequential than many isolated components. Evaluate the role, authority, origin, maintenance and necessity of software.

### 6.3 Dependency resolution and compatibility

A package can express requirements such as a minimum supported runtime version or acceptable dependency versions. An installer may resolve a set of versions that satisfies declared constraints. Successful resolution means those expressed constraints were satisfied according to the tool's rules; it does not establish that every combination works correctly or is secure.

Suppose the application requires a library in the 2.x branch while the newest library release is 3.x and changes its interface. A patch to 2.x may be available, or the application may require an upgrade and testing to move to 3.x. The appropriate response depends on the vendor's support and fix information. Do not install an incompatible version merely because it is newest, and do not retain an affected version indefinitely merely because the current application works.

Later curriculum modules will teach repeatable environments, lockfiles, software bills of materials (SBOMs), automated dependency policies and CI/CD controls. Here, recognize their purposes only: constrain and record dependencies, inventory components, and enforce decisions consistently. No implementation of those mechanisms is required.

### 6.4 Supply-chain trust boundaries

```text
Developer and source repository
              |
              v
      Build inputs and tools
              |
              v
         Build platform
              |
              v
        Release artifact
              |
              v
       Publishing account / channel
              |
              v
       Repository or download service
              |
              v
       Consumer installation and execution
```

A weakness or compromise can occur at different points in this chain. A genuine developer account may be taken over, a build input may be unsafe, or a user may obtain the wrong file. A correct digest of the final file does not establish that every preceding step was trustworthy. The defensive objective is to establish appropriate evidence at multiple boundaries.

| Risk scenario | Defensive question | Appropriate beginner response |
|---|---|---|
| Similar package name | Is this the exact project documented by the intended publisher? | Compare names and identity; stop if uncertain. |
| Unexpected maintainer or publisher change | Is the change documented and authorized? | Investigate through a known official channel. |
| Unexpected source repository or build workflow | Does the origin match the expected project? | Defer until the discrepancy is explained. |
| Missing integrity information | Is there another approved verification mechanism? | Do not invent a digest or treat absence as a pass. |
| Unsupported version | Is there a maintained corrected version or migration path? | Consult official support and responsible owner. |
| Compromised distribution account | What independent evidence and incident guidance exist? | Do not rely on popularity or channel alone. |

The similar-name technique is often called typosquatting. Dependency confusion is a related but different risk involving ambiguity over which repository supplies an intended dependency. At this stage, learn to verify exact identity and approved source. Do not create packages, test public indexes or reproduce attacks.

## 7. Package provenance and attestations

### 7.1 Provenance is origin evidence

**Provenance** describes the origin or production history of something. For software artifacts, it may describe a source repository and revision, a build or publishing process, a builder identity, the produced artifact digest and relevant inputs. The exact fields depend on the format, ecosystem and assurance level.

An **attestation** is a statement about an artifact or related process. A cryptographically protected attestation can support verification of who made the statement and whether its protected content was altered. The statement may assert a publishing event or describe a build. These are different claims. Do not assume that a publishing attestation describes every build dependency or proves that the entire build was isolated.

A **trust anchor** is an accepted starting point for evaluating trust, such as an approved key, certificate root or recognized builder identity under a verification policy. An attestation that validates cryptographically against an unexpected identity is not necessarily acceptable for the intended artifact.

### 7.2 Conceptual provenance record

The following is fictional and intentionally incomplete. It is an illustration, not a real standardized attestation or verified signature.

```text
Artifact name: report-reader-2.4.1.whl (illustrative label)
Artifact digest: H1 (symbolic)
Source repository: Example Learning Team / Report Reader
Source revision: REV-DEMO-241
Build identity: APPROVED-BUILDER-DEMO
Build workflow: RELEASE-DEMO
Attestation verification: NOT PERFORMED (paper example)
```

Notice that an artifact's digest binds the claim to the particular artifact. A correct statement about version 2.4.0 does not automatically apply to version 2.4.1. Even for the same release version, artifacts for different architectures or formats can have different bytes and digests.

### 7.3 How provenance verification works conceptually

```text
Artifact bytes --------------------> Compute digest
                                         |
                                         v
Attestation claims ----------------> Check subject matches artifact
        |
        v
Validate cryptographic protection --> Check trusted identity / policy
                                         |
                                         v
Compare source, revision and workflow with expectations
                                         |
                                         v
Accept origin claim within its scope OR defer/reject
                                         |
                                         v
Separate review: support, compatibility, safety and authority
```

Do not confuse the presence of an attestation, successful cryptographic verification and policy acceptance. A visible provenance badge can indicate that evidence exists. It is not proof you independently verified it. A valid attestation may still describe a build or publisher you did not intend to trust.

### 7.4 Package ecosystem example: PyPI

Python Package Index (PyPI) provides package metadata, per-file integrity information and, for participating releases, attestations that can provide origin evidence. Some files in a release may have different evidence from other files. The relevant file and its specific digest matter.

Trusted Publishing is a publishing mechanism that can reduce reliance on long-lived upload secrets by using approved publisher identity mechanisms. It is not a guarantee of software quality. Attestation verification support differs across installer versions and tools; do not assume that ordinary installation automatically verifies every provenance statement. Check the applicable tool documentation and policy when implementing these mechanisms in a later module.

An absent attestation may reflect a legitimate project that does not publish one. It is not proof of compromise. It does mean that particular evidence is absent. If your policy requires an attestation, the artifact cannot pass that requirement without it. If it does not, other approved evidence may be considered by the responsible owner. Unexpected changes or incomplete attestations warrant careful investigation, not automatic accusations.

### 7.5 What provenance cannot prove

Provenance verification can provide meaningful evidence that an artifact was produced or published as claimed under a particular policy. It does not prove that:

- The source code has no vulnerabilities.
- Every dependency is safe or every input is recorded.
- The project is supported indefinitely.
- The build or signing identity can never be compromised.
- The software is compatible with your particular runtime.
- Executing it is authorized on your device.

Origin, integrity and code safety are separate, complementary checks. More complete supply-chain verification mechanisms and build assurance frameworks are reserved for subsequent engineering studies.

## 8. Planning safe software maintenance

### 8.1 A risk-based decision

Software maintenance has two common competing risks: exposure while a known weakness remains uncorrected, and disruption caused by an incompatible or unsuccessful change. The correct objective is to reduce combined risk through timely, approved maintenance, not to use one risk as a permanent excuse to ignore the other.

A serious issue affecting a reachable service, especially where exploitation is reported, may need urgent owner attention. A low-impact cosmetic correction may fit a routine maintenance window. The owner decides within applicable policies; beginners do not independently change a managed device.

| Factor | Why it changes the decision |
|---|---|
| Affected versions and exposure | Establish whether the issue applies to the environment. |
| Security impact and known exploitation | Help prioritize reducing exposure. |
| Application and dependency compatibility | Identify possible operational disruption. |
| Backup and recovery readiness | Reduce the consequences of a failed change. |
| Restart or interruption needs | Help arrange a maintenance window. |
| User and device authorization | Ensure the change is approved by the responsible owner. |
| Verification plan | Establish whether the change worked and the application still functions. |

### 8.2 Maintenance workflow on paper

1. Identify the software, precise version, environment and responsible owner.
2. Read relevant official support and advisory information. Determine the affected and corrected releases.
3. Assess whether the problem applies and how urgent it is. Record unknowns.
4. Establish the intended distribution path and verification requirements.
5. Review compatibility, release notes and prerequisites. Identify the recovery plan and whether downtime is required.
6. Obtain authorization and use the approved maintenance process. In this module, this step is planned only, not executed.
7. After an actual authorized change in another context, verify the active version, relevant correction and essential functionality. Record failures and limitations.

Testing can identify selected regressions but not prove absence of all faults. A version check is necessary in many situations but alone does not establish that a particular defect is absent, especially across multiple environments or backported builds.

### 8.3 Recovery and rollback

A **rollback** aims to return affected components or functionality to an earlier acceptable state after an unsuccessful change. It might involve an approved vendor uninstall mechanism, restoring an appropriate backup, redeploying a known-good version or another documented process. Not every update can be rolled back. Configuration or data migrations may be incompatible with the old software; some firmware changes cannot safely be reversed.

A restore point, snapshot and backup have different scope and failure properties. An OS restore feature may not contain personal files. A same-device copy cannot survive every storage failure. Recovery readiness must be established through appropriate evidence, not assumed from a label. Lesson 11 will explore these distinctions and verification in detail.

Rolling back to a known vulnerable version can reintroduce exposure. If a correction fails, the owner must evaluate whether a safer corrected version, temporary approved restriction, alternate deployment or other remediation is needed. Do not roll back or disable a control in this module.

### 8.4 Worked calculations — exposure interval and maintenance window

**Example A: potential time awaiting a correction.** A fictional advisory is issued Monday at 09:00. The approved correction becomes active Wednesday at 15:00. From Monday 09:00 to Wednesday 09:00 is 48 hours; another 6 hours gives 54 hours. This is the elapsed time from the chosen advisory timestamp to active correction in the example. It does not measure how long the vulnerability existed, how long it was exploitable, or whether any compromise occurred.

If an update was downloaded Tuesday at 15:00 but only activated Wednesday at 15:00, the interval between download and activation is 24 hours. Do not count the download as remediation.

**Example B: planned service interruption.** A fictional task estimates 12 minutes for application shutdown, 18 minutes for maintenance, 10 minutes for restart, and 15 minutes for verification. Assuming these tasks are sequential and all occur within the interruption window:

```text
12 + 18 + 10 + 15 = 55 minutes
```

A 75-minute reserved window leaves `75 - 55 = 20 minutes` for contingency. The estimate is not a guarantee. Actual update and recovery times depend on workload, hardware and update behavior. If a security issue is urgent, escalate to the responsible owner rather than waiting merely to satisfy an illustrative schedule.

### 8.5 Pre-installation decision checklist

Use this as a reasoning checklist, not an authorization to install software in this module.

| Check | Question | Evidence to record (sanitized) |
|---|---|---|
| Necessity | Is this software actually required? | Intended task and alternatives. |
| Identity | Is this the exact intended package or product? | Expected name and approved publisher. |
| Source | Is the distribution path approved? | Channel type and source identity, without private URLs. |
| Support | Is the selected release maintained for this environment? | Applicable support and version information. |
| Integrity | Is the artifact the expected file? | Reference origin and verification status. |
| Authenticity / provenance | Does required identity and origin evidence match? | Verified, missing, failed or not checked; reason. |
| Compatibility | Do runtime, OS, architecture and dependencies fit? | Relevant known constraints and unknowns. |
| Authority | Is installation approved and appropriately scoped? | Owner and permission boundary, without personal identifiers. |
| Recovery | Can the system recover if the change fails? | Approved plan and evidence limitations. |
| Verification | How will successful activation and essential behavior be checked? | Proposed acceptance tests. |

If required evidence is absent or inconsistent, defer the action and seek clarification through an independently known channel. A decision to consider an artifact for an authorized change is not a declaration that it is safe. In this lesson all real installations remain outside the exercise scope.

## 9. Worked example — a fictional AI development workstation

### 9.1 Scenario and scope

A hypothetical learner maintains an offline document-classification experiment. The application requires the fictional `report-reader` library. The learner has no approval to change OS settings or install packages during class. They receive supplied mock evidence about an affected library version and two candidates. All names, versions, timestamps and claims below are invented for teaching; do not search for or install the fictional packages.

```text
Fictional environment: DEMO-AI-01
Runtime: Example runtime 3.12
Installed report-reader version: 2.4.0
Owner: DEMO-OWNER
Required function: parse synthetic reports
Advisory DEMO-008: 2.4.0 contains an input-validation defect;
                     maintained branch 2.4.1 corrects that defect.
Compatibility claim: 2.4.1 supports example runtime 3.12.
Expected source: Example Learning Team / Report Reader
Expected publishing identity: APPROVED-PUBLISHER-DEMO
Expected digest: H1
```

These are supplied assertions for a paper exercise, not actual advisory or installation evidence. The fictional advisory says the installed release is affected; it does not establish that the workstation has been compromised.

### 9.2 Compare two mock package pages

| Field | Candidate A | Candidate B |
|---|---|---|
| Display name | `report-reader` | `report-reeder` |
| Version | 2.4.1 | 2.4.1 |
| Source | Expected project | Unrelated project page |
| Claimed publisher | APPROVED-PUBLISHER-DEMO | NEW-PUBLISHER-DEMO |
| Claimed reference digest | H1 | H2 |
| Locally computed digest (supplied mock result) | H1 | H2 |
| Attestation | Shown as present; verification not performed | Not shown |
| Compatibility | Claimed compatible with example runtime | Not specified |
| Installation authorization | Not granted for lesson | Not granted for lesson |

Candidate A has stronger preliminary identity and version alignment. However, actual signature or attestation verification has not occurred; the supplied digest comparison is a fictional result. It cannot be declared verified in a real environment. Candidate B has a name and publisher discrepancy. Its internal hash agreement does not establish the intended identity. Both candidates remain uninstalled.

### 9.3 Threat reasoning and response

| Risk | CIA impact | Proposed control | Evidence limitation |
|---|---|---|---|
| Affected installed version remains active | Confidentiality, integrity or availability depending on defect | Prioritize an approved corrected release | Advisory is fictional; real exposure unknown. |
| Wrong package introduced | Possible disclosure, alteration or disruption | Check exact name and authorized source | No real package inspected. |
| Genuine but compromised build | Possible violation of all three CIA objectives | Verify provenance and apply appropriate review | No attestation verified. |
| Incompatible correction interrupts experiment | Availability and possibly result integrity | Compatibility checks and recovery planning | No real tests performed. |
| Diagnostic log reveals secrets | Confidentiality | Minimal sanitized reporting | No real logs collected. |

An authorized maintenance plan would identify an approved exact artifact, verify required evidence, review runtime compatibility, preserve recovery capability, agree on timing and verify functionality and active version. Because this scenario is a learning exercise, the current outcome is **deferred — authorization and real verification not available**, not remediation complete.

## 10. Guided practical activity — reason about software trust without installing anything

**Purpose:** distinguish trusted sources, integrity and provenance; practice evidence-based maintenance decisions. This is a lesson-level activity, not the later guided lab or project.

**Required resources:** paper or an existing text editor, the fictional evidence in Section 9, and optionally an existing Python 3 interpreter for a local synthetic file exercise. No administrator/root access, network request, new installation, account or paid service is needed.

### 10.1 Safety and authorization contract

Use only an authorized private workspace. Do not download or open untrusted software, run installers, perform package installation, initiate an update check, restart the device, change a repository or signing key, disable verification, or modify existing configuration. Do not use real secrets or collect raw logs, screenshots, private paths, hostnames or usernames. Do not open a settings page if it might trigger scanning, downloading, automatic installation or another unintended action. If any action requires elevation or its effect is uncertain, stop and mark it restricted. If a genuine security issue is suspected, follow the owner's incident reporting process outside this exercise.

### 10.2 Step 1 — interpret existing status or supplied evidence

If an already visible, permitted status record is available without triggering any new check, transcribe only the status label and its displayed time, if present and safe to retain. If not, use the supplied fictional record:

```text
OS update status: Restart required
Record timestamp: Day 1, 10:00 (fictional)
Application update status: Not observed
Runtime package version: Not observed
```

Answer: Does the record prove all software is up to date? No. The OS update reports a pending action; the application and runtime state are unknown. Do not restart. For a real record, the responsible owner should determine the approved maintenance action.

| Evidence class | Use |
|---|---|
| Supplied fictional record | Demonstrates interpretation of a scenario. |
| Direct observation | A status you actually saw in an approved environment. |
| Expected result | A prediction that has not yet been executed or observed. |
| Actual execution | A recorded result from a particular experiment. |
| Independently reproduced | A result confirmed through a separate rerun under described conditions. |
| Restricted / not observed | No authorized usable evidence obtained. |

Synthetic versus real describes the system or data involved; execution versus expectation describes whether an action took place. A synthetic test can be executed successfully without establishing real-world control effectiveness.

### 10.3 Step 2 — compare candidates

Without copying Section 9's conclusion, write one sentence for each of the following: exact name, expected publisher, digest comparison, reference origin, provenance status, compatibility and authorization. Identify which questions cannot be answered from the supplied pages. Then state why Candidate B cannot be accepted simply because H2 matches its listed reference.

### 10.4 Step 3 — optional local digest and decision demonstration

This original example uses the Python standard library and creates only its own temporary plain-text files. Read the code first. If you are unfamiliar with Python, trace the comments or use the paper alternative. Do not install Python for this activity. If an existing interpreter is available and the workspace is authorized, save the code as a new disposable script and execute it normally (not with the optimization flag `-O`, which removes assertions). It performs no network calls and never installs, imports or runs a downloaded artifact.

The fixture deliberately stores a reference digest derived from self-created bytes. For teaching, treat it as an approved reference in the fictional scenario. This does not demonstrate how a real publisher's reference would be authenticated. The identity and policy labels are simulated metadata, not cryptographic signatures or provenance attestations.

```python
from pathlib import Path
from tempfile import TemporaryDirectory
from hashlib import sha256

# Purely synthetic plain-text data, never executable packages.
expected_bytes = b"DEMO release version 2.4.1\n"
other_bytes = b"DEMO different content\n"
expected_name = "report-reader"
expected_publisher = "APPROVED-PUBLISHER-DEMO"

def digest(path):
    return sha256(path.read_bytes()).hexdigest()

with TemporaryDirectory(prefix="module14-lesson08-") as tmp:
    root = Path(tmp)
    good = root / "candidate-a.txt"
    other = root / "candidate-b.txt"
    good.write_bytes(expected_bytes)
    other.write_bytes(other_bytes)

    # Fictional trusted-reference fixture, created from known data.
    expected = sha256(expected_bytes).hexdigest()
    assert digest(good) == expected
    assert digest(other) != expected
    print("PASS: expected bytes match the fixture reference")
    print("PASS: different bytes fail the fixture reference")

    # A self-consistent but untrusted reference for different bytes.
    own_reference = sha256(other_bytes).hexdigest()
    assert digest(other) == own_reference
    assert own_reference != expected
    print("PASS: self-consistent reference is not expected reference")

    candidates = [
        (expected_name, expected_publisher, good),
        ("report-reeder", "NEW-PUBLISHER-DEMO", other),
        (expected_name, expected_publisher, other),
    ]
    # These are model rules on invented labels, not signature verification.
    eligible_for_review = []
    for name, publisher, path in candidates:
        eligible_for_review.append(
            name == expected_name
            and publisher == expected_publisher
            and digest(path) == expected
        )
    assert eligible_for_review == [True, False, False]
    print("PASS: fictional identity and byte policy decisions")

    # Even the first candidate lacks real verification and authorization.
    provenance_verified = False
    installation_authorized = False
    can_install = (eligible_for_review[0]
                   and provenance_verified
                   and installation_authorized)
    assert can_install is False
    print("PASS: installation remains deferred")
# All temporary files are automatically cleaned up.
```

**Expected output (compare with your actual output only after execution):**

```text
PASS: expected bytes match the fixture reference
PASS: different bytes fail the fixture reference
PASS: self-consistent reference is not expected reference
PASS: fictional identity and byte policy decisions
PASS: installation remains deferred
```

**Explanation:** `TemporaryDirectory` allocates a fresh temporary location and removes its contents when the context exits normally. `write_bytes` writes exactly the provided synthetic bytes. `read_bytes` retrieves those bytes; `sha256(...).hexdigest()` computes and formats their digest. The comparison with a reference derived from the known expected bytes is a real digest comparison. The other file differs; it can agree with a digest derived from its own bytes without agreeing with the approved fixture reference. The name and publisher comparisons are ordinary string comparisons on fictional records; they do not authenticate a publisher. The Boolean expression requires all three fictional conditions before allowing an artifact to be considered for installation, and the final required conditions are deliberately false.

**Paper alternative:** use H1 and H2 from Section 5.2. Predict equality or inequality for all three candidates and write the final decision. Record digest execution as not performed. Do not invent numeric hashes or claim that a paper comparison verified bytes.

**Failure handling:** if the interpreter is absent, use the paper alternative. If the script reports an error, stop and record the error category without private paths or raw diagnostic data. Do not elevate privileges, change file permissions or disable protective software. Do not broaden cleanup to any pre-existing files.

### 10.5 Step 4 — prepare an evidence record

| Test | Expected | Actual | Evidence type | Status / limitation |
|---|---|---|---|---|
| Existing update status | Interpret label without modification | Fill after observation or use supplied record | Observed or supplied | Pending / restricted if unavailable |
| Exact package name | Candidate B differs | Fill | Synthetic paper comparison | Pending |
| Expected digest | Matching synthetic file passes | Fill | Executed synthetic or paper | Not executed if paper only |
| Negative integrity case | Different file fails expected reference | Fill | Executed synthetic or paper | No real package verification |
| Provenance | Not verified | Fill | Supplied/model | No signatures checked |
| Installation | Deferred | Fill | Paper decision | No system change |

Write a short pre-installation checklist and a maintenance plan using Section 8, including what to verify after an approved change. Record unresolved questions, distinguish expected from observed results, and retain only sanitized notes. Clean up only your own disposable script if you created one; no other system changes are allowed.

## 11. Independent practice

Complete these exercises without looking at the worked answers first. Use only paper, supplied fictional evidence or new synthetic files inside an authorized private workspace.

### Exercise 1 — patch and activation timeline

A fictional correction is announced Day 1 at 08:00, downloaded Day 2 at 08:00, installed Day 2 at 10:00, and activated by an approved restart at Day 2 at 14:00. Calculate elapsed time from announcement to activation and download to activation. Explain why installation and activation timestamps may differ. State what additional evidence is required to claim successful correction. Do not perform a real restart.

### Exercise 2 — dependency graph and identity

An invented image application directly depends on `image-reader` and `result-exporter`. Both use `byte-tools`, and `image-reader` also uses `format-tools`. Count unique direct and transitive dependencies. Explain why checking the application and direct dependencies alone leaves an inventory gap. A mock package named `image-reeder` appears with a matching hash from its own page. Identify at least four questions you must resolve before considering installation.

### Exercise 3 — origin and integrity decisions

You are supplied three fictional records:

| Record | Expected digest matches? | Expected publisher? | Attestation evidence | Compatibility |
|---|---|---|---|---|
| X | Yes | Claimed yes | Present, not verified | Unknown |
| Y | No | Claimed yes | Present | Claimed compatible |
| Z | Yes | No | Valid for a different identity (supplied scenario) | Claimed compatible |

Write an acceptance or deferral decision for each under a policy requiring verified expected provenance, compatible version and authorization. Explain why a valid attestation for Z is insufficient. If you use the optional Python fixture, repeat it with new plain-text contents and a new temporary directory, predict the results, then compare the actual digest behavior. Never try a real artifact.

### Exercise 4 — maintenance and recovery plan

A fictional laptop processes synthetic training data every weekday. An applicable security advisory identifies a corrected version, but release notes mention a restart and a changed library interface. Draft a maintenance plan including owner approval, patch urgency, source and identity verification, compatibility checks, recovery readiness, maintenance window, post-change checks and escalation if the update fails. Explain the risk of reverting to the affected version. No change is executed.

### Self-check hints (read after attempting)

1. Exercise 1: 30 hours announcement to activation, 6 hours download to activation. Status and active-version evidence are different; confirm the applicable corrected build and functionality after authorization.
2. Exercise 2: two direct and two distinct transitive dependencies, four unique dependencies total. Check exact identity, approved source, expected signer, trusted digest/provenance, compatibility and permission. Do not accept a name lookalike.
3. Exercise 3: all defer under the stated policy. X lacks verified origin and compatibility, Y fails integrity, Z has an unexpected identity. No real provenance verification occurred in the paper task.
4. Exercise 4: a sound plan balances timely patching against disruption, includes a verified recovery approach appropriate to scope, and treats rollback as conditional and potentially risk-increasing.

## 12. Engineering applications, common mistakes and mastery verification

### 12.1 Real-world applications

| Discipline | Application of this lesson |
|---|---|
| Software engineering | Review libraries, select supported runtime releases, manage safe upgrades. |
| Data engineering | Verify connector and parser origins; avoid incompatible changes to data-processing dependencies. |
| DevOps and SRE | Plan controlled changes, verify releases and monitor recovery and service health. |
| DevSecOps | Enforce dependency and artifact verification policies at approved trust boundaries. |
| MLOps | Maintain framework and inference environments; preserve model reproducibility and evaluate changes. |
| AI infrastructure | Maintain supported OS, drivers and runtime components with compatibility and recovery planning. |
| Generative AI and agent engineering | Review third-party tools, model-loading formats, notebook code and connectors before granting execution authority. |

A model-serving framework may depend on GPU drivers and specialized libraries. Updating one layer may change compatibility or behavior. A data ingestion package may parse documents supplied by external parties. A dependency that runs in a process holding API credentials may gain access according to that process's authority. These are examples of why software trust, least privilege and secret management must work together.

### 12.2 Common misconceptions

| Misconception | Correct reasoning |
|---|---|
| A new version is always safer. | It may correct known defects but can introduce changes or regressions; check applicable support and evidence. |
| An older version number proves vulnerability. | Some vendors backport fixes; compare the exact build and advisory. |
| An update download means the system is patched. | The correction must be installed and active as required. |
| OS status proves every application is updated. | Separate software environments may have separate update mechanisms. |
| HTTPS means the website is the intended vendor. | HTTPS authenticates the connected endpoint according to its certificate checks, not your intended business relationship. |
| Matching SHA-256 proves publisher identity. | Integrity requires a trusted reference; publisher identity requires appropriate authentication evidence. |
| Signed software cannot contain malicious code. | Signatures establish scoped integrity and identity claims, not behavioral safety. |
| A provenance badge means I verified the build. | Presence, cryptographic verification and policy acceptance differ. |
| Missing provenance proves an attack. | Evidence is missing; investigate in accordance with policy. |
| Dependency resolution proves application compatibility. | Declared constraints do not exhaust actual behavior. |
| A rollback always restores everything. | Recovery scope and availability depend on the product and state. |
| Disabling verification is an acceptable troubleshooting shortcut. | It removes a trust control and is prohibited in this lesson. |

### 12.3 Engineering trade-offs

Maintenance entails time and testing, but indefinitely postponing supported security corrections can prolong exposure. Stronger provenance requirements improve origin assurance but may exclude otherwise legitimate packages without sufficient evidence. A strictly limited dependency set can reduce unnecessary trust relationships, but rewriting established libraries unnecessarily can increase engineering defects. Automated updates can shorten maintenance delays, but operational policies may need planned restarts and compatibility tests. The appropriate balance is context-dependent and must be authorized.

### 12.4 Evidence-based troubleshooting

If software reports an update failure or a package verification mismatch, distinguish the symptom from its cause. A mismatch might arise from the wrong artifact, wrong reference, corrupted bytes or tampering; the mismatch alone does not establish which occurred. A compatibility failure might arise from an unsupported runtime, version constraint or another dependency. Use applicable vendor guidance, compare expected and actual information and document uncertainty. Do not repeatedly retry unknown installers, override trust checks, elevate or expose diagnostics. The module's later audit will use observations and findings rather than unapproved remediation.

### 12.5 Knowledge assessment — answer without notes

1. Distinguish a defect from a vulnerability and a patch from a mitigation.
2. What does a supported release mean, and why is a higher version number insufficient to select an update?
3. Why can an installed update still require a restart before becoming active?
4. An OS updater reports up to date. What software remains outside that conclusion?
5. What does HTTPS establish in a download, and what does it not establish?
6. A file and its digest come from the same unfamiliar page and match. Can you establish the intended publisher? Explain.
7. What does a valid code signature under an accepted verification policy establish? Does it prove safety?
8. Describe the conceptual Ubuntu archive verification chain from trusted key to package bytes.
9. Distinguish direct and transitive dependencies, using a three-component example.
10. What is provenance? How does a publishing attestation differ from a claim about a complete build process?
11. Why must provenance claims be checked against the exact artifact and expected identity?
12. A package has no attestation. Is it necessarily malicious, or automatically acceptable?
13. A hypothetical security fix becomes active 36 hours after disclosure. If it was downloaded after 12 hours, how long elapsed from download to activation? What does the result not prove?
14. Why might rolling back an update restore functionality but increase security risk?
15. An update-status page may automatically initiate a scan, and you have no authorization for changes or network checks. What should you do?

### 12.6 Answer explanations

1. A defect is a failure to meet expected behavior; a vulnerability is a weakness relevant to security. A patch corrects software; a mitigation reduces risk and need not remove the defect.
2. Support means the relevant vendor provides defined maintenance under its policy. Compatibility, exact release branch, backports, support and applicable fix information matter; newer is not proof of any of these.
3. Running code may still be the old version, or update operations may need restart or boot-time completion. Verify the relevant active corrected component.
4. The report is limited to the updater's coverage, applicable metadata and check time. Independently installed apps, development environments and other components may remain unassessed.
5. With appropriate verification, HTTPS protects transport to the authenticated endpoint. It does not establish that endpoint is the intended publisher or that delivered software is safe.
6. No. The digest establishes agreement with a reference only under its trust assumptions. An untrusted source can provide a matching reference for unintended bytes.
7. It supports integrity of the signed content and association with the accepted signing identity under applicable trust assumptions. It does not establish safe code or appropriate authorization.
8. Trusted archive keys authenticate release metadata; authenticated metadata contains index hashes; the authenticated index contains package hashes that are compared with acquired package bytes. The example is ecosystem-specific.
9. If app A needs library B and B needs library C, B is direct for A and C is transitive for A. Both can affect A's security and operation.
10. Provenance records origin or production history. A publishing attestation may identify an authorized publishing event, while build provenance can describe particular inputs, builder and process. The actual claim and assurance level matter.
11. Otherwise evidence for another artifact or an unrelated producer can be incorrectly accepted for the intended package. Verify the digest/subject and the expected trusted identity and policy.
12. Neither. The evidence is absent; assess alternatives under policy. If verified provenance is mandatory, the requirement remains unmet.
13. `36 - 12 = 24 hours`. This is the chosen timeline interval, not proof of exploitation, total vulnerability lifetime or remaining risk.
14. A previous release may still contain the defect corrected by the update. Recovery and security remediation both need owner approval and verification.
15. Do not open the page or trigger a check. Use already available authorized evidence or the fictional record, and mark real observation restricted or not performed. Do not change settings.

### 12.7 Mastery verification

Use the following checklist after independent practice. These are lesson-level readiness checks, not official module project scoring thresholds or an assertion of your mastery.

- [ ] Explain defect, vulnerability, supported release, patch, update and upgrade with examples.
- [ ] Draw the update lifecycle and correctly distinguish download, installation and activation.
- [ ] Distinguish integrity, authenticity, provenance and behavioral safety, including trust in the expected reference.
- [ ] Explain package dependencies, unique dependency counts and the implications of an unexpected identity.
- [ ] Compare two fictional package pages and state exactly why required evidence is missing or insufficient.
- [ ] Design a timely, authorized maintenance plan with compatibility, recovery and post-change verification.
- [ ] Perform or reason through the synthetic integrity activity, record actual versus expected evidence accurately, and detect the negative case.
- [ ] Explain safe status observation and stop conditions without attempting an unauthorized change.

If any checkpoint fails, revisit the corresponding section and use a new synthetic example. Conceptual mastery can be demonstrated with paper evidence; if a practical digest execution is unavailable, label that evidence pending. The later lab and project have separate practical requirements. Do not declare real workstation security or module mastery from this lesson alone.

## 13. Summary and next lesson

Software maintenance reduces exposure to known defects, but every acquired component is also a trust decision. Use approved distribution channels and supported releases. Distinguish a downloaded update from an active correction. Check exact software identity, verify integrity against a trusted expected reference, evaluate signatures and provenance according to their scope and policy, and separately assess compatibility, authorization and behavior. A successful install, a matching hash or a trusted signature is not a guarantee of security.

```text
Identify need, exact software and owner
                   |
                   v
Check support, applicability and urgency
                   |
                   v
Establish approved source and required trust evidence
                   |
                   v
Assess compatibility, authorization and recovery
                   |
                   v
Plan approved maintenance and verify activation
                   |
                   v
Record bounded evidence and escalate uncertainty
```

Record the dependency diagram, mock candidate decisions, maintenance plan and evidence table in `learning-notes.md`. Keep only synthetic or sanitized observations. Detailed handling of malicious content and suspicious messages is the next theoretical lesson; actual package management, automated supply-chain policies and production release engineering belong to later curriculum activities.

**Previous lesson:** [07-disk-encryption-and-data-at-rest.md](07-disk-encryption-and-data-at-rest.md)

**Next lesson:** [09-malware-phishing-and-untrusted-files-or-commands.md](09-malware-phishing-and-untrusted-files-or-commands.md) — recognize untrusted content and social engineering, verify suspicious requests and respond safely. Proceed only after reviewing the current lesson and receiving the next authorized learning file.
