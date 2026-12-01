# 16 — Package Installation and Updates from Trusted Sources

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `11-Terminal-Shell-and-Linux-Fundamentals/`  
**Version:** 1.0

[Module orientation](README.md) · [Learning journal](learning-notes.md) · [Previous lesson](15-jobs-background-processes-and-safe-process-termination.md) · [Next lesson](17-shell-script-reading-and-execution-awareness.md)

> **Mandatory safety boundary:** This lesson requires no installation, update, package removal, repository refresh, administrative privileges, or network access. Only explicitly permitted read-only local queries and a bounded APT simulation may be executed in an already approved Debian/Ubuntu learning environment. All real transactions and other platforms' package-manager examples are paper-only. Do not change repository definitions, keyrings, package databases, cache permissions, shell profiles or system settings. If the environment or local metadata cannot be verified, use the supplied synthetic proposal. Never execute unfamiliar installation scripts or bypass authenticity checks. The fictional package `viewer-lab` must never be searched for, downloaded or installed.

## 1. Introduction, prerequisites and learning outcomes

### 1.1 Why engineers need package-management knowledge

An application rarely consists of just one executable. A text-processing tool may depend on libraries, runtime files, language support and configuration. A Python application may depend on an interpreter and additional Python distributions. Later, an AI service may also depend on operating-system libraries, drivers, a runtime, inference libraries and model-serving software. These components have compatibility, security and lifecycle requirements.

Suppose a teammate says, “Install the latest package to fix the problem.” That request leaves several questions unanswered. Which operating system and release is running? Which package provides the needed command? Is a compatible version already installed? Which source is trusted for this environment? What else will the proposed transaction change? Who is authorized to approve it? How would the team restore a working environment if the change fails?

A professional engineering approach starts with inspection and evidence, not immediate installation. This lesson establishes the vocabulary and mechanisms needed to understand software installation without making actual changes. The full administration of Linux systems, Python dependency management, security supply chains and production provisioning belong to later modules.

### 1.2 Prerequisite diagnostic

Recall Module 07 (system boot and system software), Module 08 (processes and privilege), Module 10 (files, persistence, checksums and integrity), Lesson 02 (Linux distributions, WSL and VMs), Lesson 03 (safe terminal use), Lesson 09 (exit status), Lesson 12 (environment and command resolution), Lesson 13 (least privilege), and Lesson 14 (available filesystem capacity).

Before proceeding, answer these questions in your own words:

1. What is the difference between an operating system, a shell and an executable utility?
2. If a command name resolves to a file, does that establish its origin or safety?
3. How does a checksum differ from a digital signature tied to a trusted identity?
4. Why does a successful status not necessarily establish that a task's objective was achieved?
5. What does available filesystem space mean, and why might a software transaction need more temporary space than its final installed footprint?

If you cannot answer, review the relevant earlier lesson. Do not resolve missing knowledge by experimenting on system package databases or by granting elevated permissions. It is acceptable to complete this lesson with the supplied paper exercise if the live environment is restricted.

### 1.3 Outcomes and depth boundaries

| Depth | Learning outcome |
|---|---|
| M | Define package, repository, metadata, dependency, package index and installed-package records. |
| M | Explain the basic discovery, resolution, verification and transaction lifecycle. |
| M | Identify the OS/distribution/release before choosing APT, DNF or Pacman. |
| M | Distinguish metadata refresh, package installation, installed-package upgrade and broader system upgrade. |
| M | Distinguish integrity, authenticity, provenance, authorization and operational safety. |
| M | Interpret installed/candidate versions, stale or incomplete cached data and a local-only proposal. |
| M | Review a proposal for dependency, compatibility, security, storage, network, permission and recovery consequences. |
| M | Reject unexpected removals, unsupported sources, bypassed verification and unsafe instructions. |
| A | Explain platform-specific package tools and language package managers at an introductory level. |
| D | Defer repository administration, trust-key provisioning, actual transactions, advanced dependency solving, Python environments, automated provisioning and enterprise patch policy. |

M = mandatory mastery; A = awareness; D = deferred. Suggested study time: 2–3 focused hours within the existing module plan, not additional mandatory lab time. Actual installation is not a learning objective or prerequisite for passing this lesson.

## 2. Packages, repositories and installed software

### 2.1 What is a software package?

A software package is a distribution unit containing software artifacts and associated information. Depending on the packaging ecosystem, it may contain compiled executables, libraries, scripts, documentation, configuration templates, data files or only metadata. It need not contain one executable, and the package name need not match any command name.

Metadata describes the package. Typical information includes name, version, supported architecture, dependencies, conflicts, maintainer information, description, file locations and integrity information. Some package formats or distribution mechanisms also support installation scripts or triggers. Actual fields and behavior depend on the manager and package format.

An archive file is merely a container of files. A managed package has additional conventions that allow a package-management system to reason about installation and lifecycle. Copying an executable into a directory does not automatically register it in the system's package database.

| Term | Meaning | Example at foundational depth |
|---|---|---|
| Program | Instructions or executable software | A text-processing utility |
| Package | Distributable software unit with metadata | Debian `coreutils` supplies multiple utilities |
| Package format | Rules for packaging payload and metadata | Debian `.deb`, Fedora RPM package |
| Repository | Publisher-managed collection of packages and metadata | A supported distribution's official release channel |
| Package index/cache | Locally available description of package candidates | APT's locally stored package lists and derived cache |
| Installed-package database | Local records of installed package state | dpkg status information on Debian |
| Dependency | Another component or capability required under a version/policy constraint | A utility needing a compatible shared library |
| Candidate version | Version currently selected by the manager's local policy | Not necessarily newest globally or currently available online |
| Package manager | Software that queries, resolves and manages package transactions | APT, DNF, Pacman |

The package index and installed-package database are distinct. A machine can have installed software and no usable repository index. Conversely, a repository may advertise a package that is not installed. An installed package can be recorded even when its files are missing or damaged; the database record alone is not proof that its executable is healthy.

### 2.2 Why operating systems use package-management systems

Operating systems have shared resources. Multiple programs may rely on the same library; configuration and data can persist across upgrades; executable locations must be consistent with policy. A package manager helps keep track of these relationships and coordinates changes rather than requiring people to manually copy and replace every file.

A managed transaction can determine required dependencies, check version compatibility, verify acquired artifacts, install or replace files, run configuration operations and maintain installation records. Removing a package may affect other software, so the manager must consider reverse dependencies (packages that depend on the one being removed). These conveniences do not guarantee that every transaction is safe or automatically reversible.

The following is a simplified model, not an exact description of every package-management implementation.

```text
                          SOFTWARE DISTRIBUTION
                         +-----------------------+
                         | Maintainer / publisher|
                         +-----------+-----------+
                                     |
                                     v
                         +-----------------------+
                         | Repository packages   |
                         | + metadata            |
                         +-----------+-----------+
                                     |
                   authorized refresh / acquisition
                                     |
                                     v
+-----------------+      +-----------------------+
| Installed state |----->| Package manager       |<----- User request
| Local database  |      | Local index + policy  |
+-----------------+      | Dependency resolution |
        ^                +-----------+-----------+
        |                            |
        |                      review proposal
        |                            v
        |                +-----------------------+
        +----------------| Authorized transaction|
                         | Verify, unpack,       |
                         | configure and record  |
                         +-----------+-----------+
                                     |
                                     v
                             Installed files
```

This diagram describes the broader lifecycle. In our practical route, execution stops after local inspection and simulated resolution. It never reaches an authorized transaction.

### 2.3 Dependencies, versions and constraints

Consider a fictional request for a viewer application. The application might need a text library, which in turn needs a compatible runtime. That forms a dependency graph: nodes represent components and directed edges represent requirements.

```text
Requested viewer
       |
       | requires compatible interface
       v
Text library
       |
       | requires runtime capability
       v
Already-installed runtime
```

This example is conceptual; none of these names are package lookup instructions. A resolver checks the available candidate versions, installed versions, architecture, required capabilities, conflicts, holds, policy and other applicable constraints. The selected plan can differ from the learner's initial request. A dependency may already be satisfied; multiple packages may provide a capability; a new dependency may need installation; incompatible constraints may make a plan unsatisfiable. A dependency chain is not necessarily a simple tree, because components can share dependencies.

A direct dependency is explicitly required by a package. A transitive dependency is required through another dependency. A reverse dependency is a package that requires the selected package. Some ecosystems distinguish mandatory dependencies from recommended or optional additions. Whether a recommendation is installed depends on policy. Do not assume every listed relationship results in a new installation.

Versions are ecosystem-specific identifiers. Distribution versions can include upstream versions, distribution revisions, epochs and security backports. A version string that appears older than an upstream release may contain distribution-provided security fixes. Do not compare arbitrary version strings lexically or assume the highest-looking number is always best. The applicable supported release, architecture, compatibility constraints, policy and security advisories determine suitability.

### 2.4 Compatibility and the cost of dependencies

A package built for one architecture or distribution release may depend on interfaces unavailable on another. A package with the same name on two distributions may have different versions, file layouts, dependencies or patches. An upgrade can alter a shared library needed by many applications. Installation scripts can affect configuration or services, and removal can break a dependent application even when the removed program is rarely used directly.

Dependency resolution helps propose a coherent state, but it cannot determine every application-level requirement. A resolver may not know that an important application depends on a particular undocumented behavior. Tests and recovery planning are still necessary.

## 3. Transaction types and system-state consequences

### 3.1 Separate the operations before selecting a command

The everyday words “update” and “upgrade” are ambiguous. In APT, the command named `update` normally refreshes package information; it does not itself install upgraded versions of packages. A manager on another distribution may combine metadata refresh with a transaction. Always interpret the actual utility and subcommand, not the English word alone.

| Operation | Principal purpose | What can change | Lesson policy |
|---|---|---|---|
| Local metadata inspection | Read existing candidate and installed records | No package transaction; some tools may regenerate derived cache if permitted | Conditionally permitted for selected APT commands only |
| Metadata refresh | Obtain current repository information | Network use, package lists, cache and possibly configured hooks | Paper-only |
| Install | Add a selected package or satisfy its installation request | Packages, dependencies, configuration, installed-state records; may update existing package | Paper-only except explicit no-action simulation |
| Upgrade installed packages | Move eligible installed packages to newer selected versions | Installed files, dependencies and possible runtime changes | Paper-only |
| Full system package upgrade | Resolve more extensive package changes | May install, replace or remove packages according to policy | Paper-only |
| Distribution release upgrade | Transition to a different OS release | Broad compatibility and configuration changes | Deferred, paper awareness only |
| Remove | Remove installed package according to manager semantics | Installed files and dependency state; configuration/data retention varies | Paper-only |

A full package upgrade is not necessarily an OS release upgrade. On Debian, `apt full-upgrade` can remove packages if needed for resolution under current sources. It does not by itself mean switching to a newer release. A distribution release transition is separately planned. Distinguish package state from repository metadata and from user application data.

### 3.2 APT transaction terminology (paper-only)

The following are command **names and syntax descriptions**, not executable exercises. `NAME` is a conceptual placeholder; do not replace it with a package name and execute any transaction here.

| APT example (do not execute) | Interpretation in Debian/Ubuntu context |
|---|---|
| `apt update` | Refresh local repository metadata from configured sources. |
| `apt install NAME` | Request installation of a package and its necessary changes. |
| `apt upgrade` | Upgrade eligible installed packages; may add dependencies but does not remove existing packages under this command's documented policy. |
| `apt full-upgrade` | Permit additional resolution changes including removals where needed. |
| `apt remove NAME` | Request removal; configuration retention and dependent removals require review. |
| `apt-get upgrade` | Related command with a different default policy for new dependencies from interactive `apt upgrade`; do not assume every `apt` and `apt-get` option is interchangeable. |

`apt` is oriented toward interactive use. `apt-get` and `apt-cache` are specialized interfaces used for particular operations. APT works with the installed package records maintained by dpkg and uses dpkg for package-level operations on Debian-based systems. Other Linux distributions may use a different format and different installed-state machinery.

### 3.3 Why a package transaction is not a simple file copy

A package manager may first resolve the proposal; later it may acquire archives, authenticate or validate them, unpack files, execute maintainer scripts or triggers, configure dependencies and update records. Installation can start or restart a service depending on packaging and policy. A running process can retain old executable or library references, so the version recorded as installed need not be identical to what an already running process is using. Do not restart services for this lesson.

A transaction may fail after some changes have occurred. An interrupted operation can leave a package unpacked but not configured. Package managers provide mechanisms for diagnosing and recovering from such conditions, but automated rollback is not universally guaranteed. Repeatedly running more privileged commands is not a recovery plan. Production changes require controlled authorization, tested backup and recovery procedures, and application-level verification.

## 4. Distribution and package-manager selection

### 4.1 OS identity precedes command choice

A Linux distribution combines a Linux kernel with user-space utilities, libraries, packaging conventions and release/support policy. Bash can run on several distributions and other operating systems. The shell name is not evidence of which package manager is appropriate. Likewise, a terminal emulator does not determine the distribution. Identify the operating-system environment, distribution, supported release, architecture and administrative policy before even considering a transaction.

For Linux, `/etc/os-release` normally describes OS identity using defined fields. It may legitimately be an OS-managed symbolic link to `/usr/lib/os-release`; that is not a learner-workspace link to follow during a mutation. Only the exact authorized read-only identity query in Section 8 is allowed. Do not explore other `/etc` files, source the identity file as shell code, or share its full contents. If identity is unclear, use authorized documentation or GUI information, then the paper route.

| Environment | Common tool | Packaging / source model | Lesson route |
|---|---|---|---|
| Debian / Ubuntu | APT (`apt`, `apt-get`, `apt-cache`) | `.deb`, dpkg records, configured APT sources | Approved local APT query and simulation only |
| Fedora | DNF or DNF5 depending on release and installation | RPM packages and repositories, dependency resolution | Documentation/paper only |
| Arch Linux | Pacman | Installed-package database and synchronized repository databases | Documentation/paper only |
| Windows | WinGet, Microsoft Store | Windows application package/installer distribution and catalog | Documentation/GUI awareness only |
| macOS | App Store; Homebrew if already used under approved policy | Apple application distribution; third-party package manager for development tools | Documentation/GUI awareness only |
| WSL | Manager of the actual installed Linux distribution | Linux guest package state, not Windows application package state | Only an already approved Debian/Ubuntu Linux filesystem route; otherwise paper |
| Existing Linux VM | Manager of the installed guest distribution | Guest package records and configured sources | Approved local APT route if all conditions met |

Homebrew is not Apple's operating-system update mechanism. WinGet is a Windows Package Manager client; not every Windows installation contains or permits it. Do not install a package manager to complete this lesson. Windows Store or GUI inspection may use a network or request account access; use documentation or paper when not explicitly approved. A VM or WSL instance is not automatically safe for arbitrary installation; existing host mounts or shared folders can expose other resources.

### 4.2 Fedora DNF and DNF5 (paper-only)

DNF works with RPM packages and repository metadata. The DNF4 and DNF5 interfaces and configuration behavior differ. For example, `dnf5 info --installed bash` describes an installed-package information query in DNF5. It is an example to read, not execute. Other information queries may refresh metadata or populate caches; even apparently read-only commands can cause network/cache effects under configuration. DNF5 has cache-only controls, but their correct selection is version-specific. The learner must not copy a flag from APT or DNF4 into DNF5 on the assumption that it has the same behavior.

If DNF is the tool on the learner's actual environment, record the distribution and manager name without private identifiers. Interpret a paper installed-package record or supplied plan. No Fedora command execution, cache refresh, RPM transaction or installation is required here.

### 4.3 Arch Pacman (paper-only)

Pacman distinguishes query operations on its installed-package database from synchronization/transaction operations. For example, `pacman -Q bash` is a local installed-package query under the documented Arch command model. `pacman -S NAME` denotes installation via synchronized repository information; `pacman -Syu` denotes refreshing repository databases and performing a system upgrade. These examples are for conceptual comparison only. Arch's rolling-release policy does not support partial upgrades, so do not refresh its database separately and then selectively install packages using stale or mismatched system state. Do not run any synchronization or transaction in this lesson.

The correct action on Arch is not to translate APT's learning sequence into a generic refresh-then-install procedure. The manager and distribution's supported maintenance policy determine the real operational workflow.

### 4.4 OS package manager versus programming-language package manager

An OS package manager normally manages distribution or system-integrated software, runtimes and libraries under the operating system's policies. A language package manager works with the language's ecosystem and installation environments. For example, Python's pip installs Python distributions into a selected Python environment. Some distributions also provide Python libraries as OS packages. The same library may therefore have distinct distribution packaging and language packaging.

| Concern | OS package manager | Language package manager |
|---|---|---|
| Main scope | OS-integrated packages and dependencies | Language ecosystem distributions and dependencies |
| Selection context | Distribution, release, architecture, repository policy | Interpreter/environment, platform, language index and constraints |
| Ownership | Distribution package records and policies | Language/environment-specific installation records |
| Changes | Often system-level, subject to administrative policy | Can be project/environment-local; may also affect shared installations if misused |
| Example | APT on Debian | pip for Python distributions |

Do not use a language package manager as a universal substitute for system dependencies, and do not override distribution-owned Python installations. No pip commands, Python virtual environments or dependency lockfiles are needed for this lesson. These topics will be taught in the appropriate programming and environment modules.

## 5. Trusted software sources, integrity and authenticity

### 5.1 The trust question is separate from the installation question

An official software channel is one that the distribution or authorized organization recognizes for the relevant software and release. Trust requires an established identity and policy, not a familiar name in a terminal. A domain that resembles an official repository, a search result, a copied command, or a package with a recognizable name does not establish that identity.

The repository must be appropriate for the distribution, release and architecture. Even genuine software for an unsupported release may be unsuitable. A trusted organization may also operate an internal repository; whether it is approved depends on the organization's policy, not whether it is public. Do not disclose internal repository identities or credentials.

| Concept | Question answered | Important limit |
|---|---|---|
| Integrity | Are these bytes consistent with the expected bytes? | An attacker can publish a new file and its matching checksum. |
| Authenticity | Did the data originate from an identity recognized by the applicable trust mechanism? | Depends on trusted keys, signing and verification. |
| Provenance | Where did this artifact come from, and what is known about its production and distribution? | Evidence may cover only part of the supply chain. |
| Authorization | Has the responsible owner permitted this transaction in this environment? | Authentic software is not automatically authorized. |
| Operational suitability | Is the change compatible, supportable and acceptably safe for the intended workload? | Requires review, testing and recovery planning. |

Checksums and cryptographic hashes help detect modified bytes when compared with a known expected value. A digital signature uses a signing key and a verification procedure to authenticate particular data relative to a trusted public key. The public key must itself be authenticated under the ecosystem's trust policy. A checksum is not a signature; a signature is not a security audit.

### 5.2 APT repository authentication: a simplified trust chain

The ordinary Debian APT archive trust model authenticates signed repository metadata and uses a chain of hashes to verify acquired data. This is not the same as requiring APT to validate an independent maintainer signature on each `.deb` during installation.

```text
Known, approved distribution archive signing key
                       |
                       | verify signature
                       v
Authenticated Release metadata
(InRelease, or Release with detached Release.gpg)
                       |
                       | expected hashes of index data
                       v
Verified Packages index data
                       |
                       | expected hashes of package artifacts
                       v
Verified downloaded package bytes
                       |
                       | additional policy, compatibility,
                       | transaction review and authorization
                       v
              Permitted transaction
              (NOT performed here)
```

Read this diagram from top to bottom. The repository's authenticated metadata supplies a trusted reference for the package-index content. The index identifies package artifacts and associated hashes. APT can reject data that does not agree with the authenticated reference. The precise metadata and acquisition steps depend on the repository and implementation.

Some ecosystems also use signatures on individual packages, or additional controls on repository metadata. Do not assume RPM/DNF, Pacman, WinGet or Homebrew use the same authentication model. Verify the relevant tool's configured trust policy before any future real operation. A protected transport connection is useful but is not a substitute for the package manager's expected authenticity checks.

### 5.3 What a successful signature does not establish

A successful signature verification indicates that the signed content verifies under the selected key. It does not establish that a package is vulnerability-free, that the signing key cannot be compromised, that a publisher's build pipeline is secure, that the package meets the learner's application's requirements, or that all possible dependencies are acceptable. A valid but old repository snapshot may not contain current security fixes. Repository expiry/freshness policies and distribution support status matter independently of signature validity.

An APT simulation using existing metadata does not refresh the index, download and verify a new artifact, or independently revalidate the entire live supply chain. Its successful completion therefore cannot be used as proof of current source authenticity or installation safety.

### 5.4 Common unsafe situations and correct responses

| Situation | Why it is risky | Appropriate response in this module |
|---|---|---|
| An unknown site offers a binary or a new repository | Unclear publisher, compatibility and signing policy | Do not download or add the source. |
| Instructions recommend disabling verification to fix a signature error | Removes or weakens the mechanism that detects untrusted artifacts | Stop, record a sanitized error, consult authorized support. |
| A repository key is offered in an unrelated forum post | Key identity and authority have not been established | Do not import it. |
| A web page tells you to pipe a downloaded script directly into a shell | Remote content executes before you can adequately inspect and verify the exact artifact; network and shell failures complicate control | Do not execute the instruction. |
| A package exists only for an unsupported release | Updates and compatibility may be unavailable | Do not force installation or mix repositories. |
| A simulation proposes removal of a security component | Unexpected impact outside the requested objective | Reject and escalate the proposal. |
| A command reports permission denied | The caller may lack authorization, or the environment may be unsuitable | Stop; do not prepend `sudo` or weaken permissions. |

A command described in a tutorial may have been valid for another version or environment. Its appearance in documentation does not establish permission to execute it on this machine. Treat commands as instructions that must be interpreted, checked and authorized, not as harmless text to paste.

## 6. Review, authorization and recovery planning

### 6.1 Pre-transaction decision checklist (conceptual only)

No actual package transaction is authorized in this module. Imagine a future authorized maintainer in an isolated, supported learning environment who must decide whether a proposed small utility should be installed. The maintainer would check all of the following before executing a real transaction:

1. **Objective and necessity:** identify the required capability and determine whether already installed software provides it. Avoid redundant installation.
2. **Environment and compatibility:** confirm distribution, supported release, architecture, manager version and package target; avoid mixing incompatible sources.
3. **Source and trust:** establish approved repository identity, applicable signing policy, verification and freshness. Investigate unexpected source or key changes rather than bypassing checks.
4. **Proposal:** review requested package, candidate versions, dependencies, upgrades, removals, held packages and conflicts. Check reverse-dependency effects.
5. **Resource budget:** consider downloads, installed growth, temporary extraction space, cache retention, inodes, quota, filesystem boundaries and network policy.
6. **Authorization and scheduling:** obtain the owner's approval and required maintenance window. Administrative access is not a substitute for approval.
7. **Backup and recovery:** confirm tested recovery procedures, restoration access and the impact on data/configuration. A backup that cannot be restored is not evidence of recoverability.
8. **Verification:** define the expected installed state, version and functional checks, and evaluate dependency/application health after the transaction in a later authorized module.

A real installation may require privileges because it changes system-owned files and records. Some package managers can install under user-owned prefixes, but such an installation still changes state and can execute code. No real package transaction is needed for this lesson, so there is no justification for escalation.

### 6.2 Resource budget and why a single number is insufficient

A package archive may be compressed. Its transfer size can differ greatly from the disk usage of unpacked files. A transaction may retain cached archives, use scratch space, replace existing files, run scripts or require additional filesystem metadata. The filesystem with available room for a user's project need not be the filesystem containing the package cache or installed files. An available-space measurement must refer to the right filesystem, time and policy.

Use the previous lesson's unit conventions: 1 KiB = 1,024 bytes, 1 MiB = 1,024 KiB, 1 kB = 1,000 bytes. Do not confuse network transfer size with final allocated disk usage. A package manager's estimate may use different units, and its reported installed-size field need not be a precise measurement of actual allocation.

## 7. Worked synthetic package proposal (S)

The following is the roadmap's fictional proposal, not output from a real manager. It is intended to exercise review decisions without contacting a repository. The requested name is fictional and must not be looked up. The dependency count is separate from the requested item; this is not a claim about how a specific package manager formats its summary.

| Proposal field | Supplied synthetic value |
|---|---|
| Requested package | `viewer-lab` (fictional) |
| New requested package | 1 |
| Dependency | 1 |
| Removals | 0 |
| Download estimate | 300 KiB |
| Additional installed disk estimate | 1,200 KiB |
| Repository identity | Official repository identity verified by an authorized maintainer in the scenario |
| Actual execution authorization for learner | None |

### 7.1 Calculate and interpret

1. Convert 300 KiB of estimated transfer to bytes: 300 × 1,024 = **307,200 bytes**.
2. Convert the 1,200 KiB installed growth estimate to MiB: 1,200 / 1,024 = **1.171875 MiB**. In bytes it is 1,228,800.
3. The installed growth estimate is four times the transfer estimate: 1,200 / 300 = **4**. This is a relationship in the supplied proposal, not a universal package compression ratio.
4. The module requires at least 100 MiB of available space before fixture creation. That is 100 × 1,024 = **102,400 KiB**. A hypothetical filesystem with exactly that free capacity would have 102,400 − 1,200 = **101,200 KiB** after the estimated installed growth alone, assuming the estimate accurately describes net usage on that same filesystem.
5. If the complete archive were also retained on the same filesystem at the same time, the simplified sum of installed growth and transfer-size-equivalent retained archive would be 1,200 + 300 = **1,500 KiB**, or 1.46484375 MiB. The resulting hypothetical remainder is 100,900 KiB. This is only a conditional accounting illustration; it is not a measured transaction peak or a sufficient capacity test. If preserving the 100 MiB floor after the change were required, exactly 100 MiB before it would be insufficient even under this simple model.

The proposal's dependency could represent an additional newly required package or an already satisfied component. The synthetic record identifies one dependency but does not provide its name, version or installed state. Do not infer an exact package-manager transaction total or a dependency tree from that limited information. A real maintainer would inspect those details explicitly.

### 7.2 Decision: not approved for execution

This plan is suitable for paper analysis because it has a stated objective, modest estimates, no removals and a verified repository identity **within the fictional scenario**. The correct learner decision is still **do not execute**. No real package exists for this exercise, no real source verification has been performed for it, and the module does not authorize transactions. In a future actual installation, all checklist items in Section 6.1 would still require evidence and approval.

### 7.3 Alternative proposal — reject

Suppose the same request unexpectedly proposes removing a security component or acquiring a dependency from an unsupported source. That changes both the risk and the scope of the requested operation. Reject the proposal, explain the specific mismatch, record sanitized details and request authorized review. Do not proceed because the estimated size is small, because the package manager produced a plan, or because a different source would make the resolver succeed.

## 8. Safe local practice: Debian/Ubuntu APT only

### 8.1 Shared command-card context and safety preflight

All executable Bash examples in this section inherit the following command-card conditions. No actual transaction is permitted. R = read-only inspection of intended state; S = shell-local state; W = workspace mutation; P = owned process action. This lesson contains only R and S operations. The APT simulation is R with respect to installed package state; a package manager's incidental cache behavior requires separate consideration.

| Context | Requirement |
|---|---|
| Operating system | Already available, authorized Debian or Ubuntu learning environment; verify the installed release and support policy privately. |
| Reference profile | Debian GNU/Linux 13, GNU Bash 5.x, GNU grep, APT 3.0.3; not a claim these are latest versions. Ubuntu versions and other APT configurations can differ. |
| Shell | Dedicated trusted ordinary-user Bash session, no unknown aliases, functions, hooks or initialization. |
| Working directory | Physical, verified private Case G root from Lesson 03; the OS identity and APT queries read specifically authorized local system metadata, not real personal files. |
| Inputs | Only the OS identity record and existing trusted, bounded APT metadata for `coreutils`; no repository refresh, no downloads. |
| Privilege | Ordinary user only; no root shell or escalation. |
| Fixture budget | At most 64 files, 16 KiB each, 2 MiB logical total, three search levels, 20 lines per preview; at least 100 MiB available before fixture creation. System package metadata is managed by the OS and can exceed the fixture budget; never copy it into the workspace or broadly enumerate it. |
| Time/resource budget | One foreground command at a time, normal completion within seconds, stop at 10 seconds; no stress workloads, network, broad package enumeration or concurrent transactions. Use a supplied trace instead if local metadata is too large or output cannot be kept bounded. |
| Output and privacy | Inspect the selected output locally. Do not record raw repository URLs, local paths, architecture details that identify a private environment, user names, credentials, full configuration, or unrelated package inventories. |
| Expected effect | No installed package changes, no key/repository edits, no new fixture files. Some cache queries may build derived caches when writable; live route requires approved default system-owned cache locations not writable by the learner and no unapproved writable cache override. If that condition cannot be established by an authorized maintainer, use the paper route. |
| Stop and recovery | Stop on unexpected prompt, unexpected package proposal, error, inaccessible configuration, network request, lock issue or any doubt about scope. Do not retry with changed flags or privilege. Do not delete locks, repair packages, edit configuration or clear caches. |

Use the existing approved Case G workspace; Lesson 03 contains its exact setup. If it is unavailable, the supplied trace and fictional proposal are sufficient. You do not need to create a new fixture merely to read package information. The prior lesson's process must have finished; no background sample jobs should remain. No package operation is required for the next lesson.

APT configuration can change behavior and cache locations. `-s` is a simulation option, not a security sandbox. Only use the live route when the distribution and APT configuration are already trusted and approved, there are no unknown hooks or altered paths, no active administrative transaction, and the owner confirms that the query is permitted. Do not attempt to establish trust by dumping the system's APT configuration. Local help/documentation can be read on an already available approved viewer; do not install help tools or browse the network from the lab. Review the exact options `-s` and `--no-download` in the matching local documentation before execution. If documentation is missing, choose the paper route.

### 8.2 Confirm ordinary identity and workspace

Run commands individually. Do not paste the entire sequence at once. Interpret each outcome before continuing.

```bash
id -u
pwd -P
```

`id -u` reports the effective numeric user ID; `-u` selects that field. Expect a nonzero number; if 0, stop. `pwd -P` prints the physical working directory with symbolic links resolved. Confirm privately that it is the expected approved root. Do not record the real UID or path. Both are R; ordinary privileges, normal status 0.

```bash
[[ -n "${ROOT-}" && "$(pwd -P)" == "$ROOT" && -O "$ROOT" && -d "$ROOT" && ! -L "$ROOT" ]]
printf 'workspace-check=%s\n' "$?"
```

The Bash test is R: `-n` checks a nonempty string, `${ROOT-}` substitutes an empty fallback if unset, `$(pwd -P)` obtains the physical working directory, `==` compares it with the quoted recorded path, `-O` tests ownership by the effective user, `-d` tests directory, `-L` tests symbolic link and `!` negates. `&&` requires every condition. The test is supplementary to the prior manual workspace verification, not a proof of isolation or all ancestor path properties. `printf` displays the immediately preceding test's status with a fixed format. Expected `workspace-check=0`; otherwise stop. Never manufacture a ROOT value to pass the check.

```bash
[[ ! -v APT_CONFIG ]]
printf 'apt-config-override-check=%s\n' "$?"
```

`-v` tests whether the named variable is set; `!` negates it. Do not print the variable's contents. Expected 0 under the conservative live route. A set variable, even one that might be benign, means use the paper route; do not unset or edit it to force the check to pass. Absence of this one override does not prove the remainder of the configuration is safe.

### 8.3 Verify command resolution and installed implementation

```bash
type -t grep
type -t apt-cache
type -t apt-get
```

Each is a Bash builtin lookup (`type -t` reports the resolution category); `grep`, `apt-cache`, and `apt-get` are the target names. Expect `file` for each in the reference environment; a missing command can return nonzero and produce no category. A `file` classification is not sufficient to prove publisher identity. Inspect the exact resolved paths privately using the Lesson 12 method (`command -v` with a single known name at a time) and compare them with the trusted installation known to the maintainer. Do not disclose paths or execute a file merely because it has a matching name. Unexpected alias/function, unknown installation, missing utility or uncertain origin: stop and use the supplied trace.

```bash
apt-cache --version
```

`--version` requests the version of the selected APT implementation; expect a version line (e.g. `apt 3.0.3 (amd64)` in the reference profile), normally status 0. Record only the version and relevant platform category. Review matching APT documentation before continuing. If unsupported or unfamiliar, do not transfer commands from a different manager. This is an R version query under the shared trusted-configuration constraints.

### 8.4 Identify the distribution (R)

```bash
grep -E '^(ID|VERSION_ID)=' /etc/os-release
printf 'distribution-query-status=%s\n' "$?"
```

**Purpose:** obtain only the distribution identifier and release version fields, not the full identity record. GNU grep uses `-E` for extended regular expressions; single quotes prevent shell interpretation of the pattern. `^` anchors to the beginning of a line, `(ID|VERSION_ID)` selects either exact key, and `=` requires the assignment separator. The final operand is the approved OS identity file. The query should produce at most the two relevant fields in a normal identity record, not necessarily in a fixed order. `printf` reports the status immediately. For example, the Debian 13 profile gives the following selected fields (illustrative formatting):

```text
VERSION_ID="13"
ID=debian
distribution-query-status=0
```

GNU grep status 0 means at least one selected line; it does not establish that both fields exist or that the release is supported. Status 1 means no match, 2 an ordinary error. Check that the identifiers are meaningful and consistent with the intended route. A distribution without `VERSION_ID` may be valid but cannot be assumed to meet this APT exercise's reference profile. Do not source `/etc/os-release`, inspect unrelated configuration, or assume that the host OS is the WSL guest distribution. If not an approved Debian/Ubuntu release, stop the APT route and use Section 7.

### 8.5 Inspect cached package policy (R)

```bash
apt-cache policy coreutils
printf 'policy-status=%s\n' "$?"
```

**Purpose:** inspect the installed/candidate version and local version-policy information of one already established reference package. `apt-cache` reads the local APT cache; `policy` is its subcommand for package policy information; `coreutils` is the exact package name, not a wildcard or executable. `printf` captures the immediately preceding status. Do not replace the name with an unknown package or list all package policies. In Debian the package is relevant because earlier lessons used GNU Coreutils. No package is installed by this query.

A typical policy record has the following elements:

| Field | Meaning |
|---|---|
| Installed | Version recorded locally as installed, or no installed version. |
| Candidate | Version selected by APT's current local policy, or no candidate. |
| Version table | Locally known versions and priority/source information. |
| Priority | Part of the selection policy, not a numerical security or quality score. |

APT cache metadata may be old or incomplete. A candidate can be the installed version even if no repository index is available. It is not the latest upstream release by definition. A cached record can describe a package that can no longer be acquired from its configured source. In addition, `apt-cache` can derive an internal cache from existing metadata when needed. The live route is permitted only with the approved read-only constraints in Section 8.1, not in an arbitrary customized environment.

**Author-tested reference trace (V, not learner evidence):** Debian 13, APT 3.0.3, ordinary test account, no repository indexes available in the validation environment. Sensitive filesystem details are replaced with a descriptive label.

```text
coreutils:
  Installed: 9.7-3
  Candidate: 9.7-3
  Version table:
 *** 9.7-3 100
        100 [installed package status record]
policy-status=0
```

Here the local installed-state record is the only displayed source of the version. It would be incorrect to claim that the package is current in the distribution's repository or that its source has just been authenticated. Treat repository availability and freshness as unavailable (U). On another approved machine a different version table may appear. Do not share actual source entries. If there is a warning, unreadable configuration, no candidate, unexpected origin or unusually long output, stop and choose the paper route. If the index is absent but the installed-state record is readable and the maintainer confirms safe local simulation, you may continue with Section 8.6 solely to analyze the available local state, not to assess real package availability. Otherwise use Section 7.

The `apt-cache show` operation can expose more descriptive metadata, sometimes multiple versions. It is documentation awareness only here; no broad lookup or additional query is needed. Available update information in an approved local record is a candidate comparison, not an authoritative current security-advisory check. No refresh is performed.

### 8.6 Review a bounded no-action proposal (R)

Before executing: confirm the ordinary user, exact command resolution, approved trusted configuration, local-only intent, bounded metadata and no concurrent system transaction. Ensure both flags are present exactly as written. If not, do not execute. Never run the bare install subcommand, even for an already-installed package.

```bash
apt-get -s --no-download install coreutils
printf 'simulation-status=%s\n' "$?"
```

| Element | Interpretation |
|---|---|
| `apt-get` | APT command-line transaction interface for the approved distribution. |
| `-s` | Simulate the transaction; do not perform actual package actions. |
| `--no-download` | Disable package acquisition downloads; not a general network-isolation mechanism. |
| `install` | The action whose proposed consequences are being simulated, not authorized to run for real. |
| `coreutils` | One exact known package request. |
| `printf ... "$?"` | Read and display the preceding command's exit status immediately. |

APT simulation ordinarily disables transaction locking and uses current readable local state. The system could change while the simulation runs, and a nonroot account may not be able to read all settings. Thus the result can be incomplete or differ from a future real run. A simulation is not a proof of system health, repository trust, or absence of unrelated changes. The flags apply to the documented APT version and trusted configuration only; they do not make arbitrary package-manager commands safe. Do not run on a compromised, unknown, restricted or concurrently changing installation. No network access is necessary for the specified standard local simulation; do not use it to test connectivity.

**Author-tested reference trace (V, not learner evidence):** same local APT profile as above. Some informational lines may differ by version.

```text
NOTE: This is only a simulation!
      apt-get needs root privileges for real execution.
      Keep also in mind that locking is deactivated,
      so don't depend on the relevance to the real current situation!
Reading package lists...
Building dependency tree...
Reading state information...
coreutils is already the newest version (9.7-3).
coreutils set to manually installed.
0 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.
simulation-status=0
```

Interpret the message “newest version” relative to local candidate data. It does not prove freshness against a remote repository. The line about manual installation describes what the resolver would do or report in this simulated context; it is not permission to change an installation flag. Do not infer an actual package-state mutation from the proposal text. The test account's package database and extended-state records were separately checked during author validation; the learner should not copy or dump those records.

A proposal with planned operations can contain `Inst` (proposed unpack/install action), `Conf` (proposed configuration), or `Remv` (proposed removal). These describe intended simulated actions, not observed package changes. If a plan is not the small predictable shape of this exercise, stop rather than trying to execute it for confirmation. Any removals or unsupported source require rejection. APT tools generally return 0 on normal completion and 100 on ordinary errors; other failures may have other statuses. A 0 is evidence of successful command completion under its conditions, not permission to install. If a diagnostic indicates inaccessible metadata, unreadable configuration, dependency conflict, stale data, failed resolution or lock issues, record only the sanitized category, do not repair and use the supplied proposal.

### 8.7 Independent verification and cleanup

For the live route, compare the observed `Installed`/`Candidate` values with the simulation's reported version and proposed changes. If the candidate is based solely on the installed record, explicitly record that repository freshness and availability are U. Record expected versus observed status, whether changes were proposed, and the review decision. The correct conclusion is that you inspected or simulated locally, not that you have validated a real installation.

No new workspace outputs are needed. Do not run `apt clean`, change auto/manual package marks, update lists, alter repository keys or remove packages as “cleanup.” If an authorized maintainer cannot confirm that the query was nonmutating under the environment's policy, record the limitation instead of making a broad guarantee. Preserve the original fixture and the shell settings needed for Lesson 17.

As an optional read-only integrity check of the original Case G files, only after verifying the exact seven regular, owned, known files and their link-free parent directories as in Lesson 06, run:

```bash
sha256sum -- logs/events.log data/numbers.txt data/labels.txt 'data/name with space.txt' data/note.txt data/.note scripts/report.sh
```

GNU `sha256sum` computes a digest of each named file; `--` ends options; the quoted path is one argument containing spaces. It reads only the known 662 bytes of the seven originals and emits seven lines, normally status 0. Compare the values with the module's original Case G manifest in Lesson 03 or prior integrity checks. This does not verify package-manager state; it verifies sample contents independently. A mismatch means stop, preserve evidence and use a fresh authorized fixture. No fixture changes are needed.

## 9. Troubleshooting and operational reasoning

A diagnostic is evidence to interpret, not a command to override. Use the problem-solving sequence from Lesson 09: predict, inspect the actual result, capture status, compare with the expected scope, explain what remains unknown, and decide whether to stop.

| Symptom | Possible explanation | Safe next decision |
|---|---|---|
| Package manager is not found | Wrong distribution, missing utility, restricted PATH or unsupported route | Verify OS identity and command resolution; paper route, no installation. |
| Installed version is listed but candidate is absent or unchanged | Local metadata missing, incomplete or constrained by policy | Record local-state limitation; do not refresh. |
| Candidate is newer than installed | Cached metadata and policy select another version | Record as a local candidate difference; not proof of an available or appropriate live update. |
| Query fails with permission error | Some metadata or configuration is inaccessible | Stop; no elevation or permission changes. |
| Simulation proposes an unexpected package removal | Dependency conflict, resolver policy or different state | Reject proposal; record and escalate to authorized maintainer. |
| Signature or freshness warning | Untrusted key, outdated metadata, clock issue, unsupported source or another trust problem | Stop; do not bypass security checks or change the clock. |
| Lock/concurrent transaction warning | Another manager or authorized maintenance activity may be active | Stop; do not terminate another process or remove lock files. |
| Disk estimate seems small but transaction could fail | Wrong filesystem, temporary allocation, cache retention, quota, inodes or other overhead | Explain uncertainty; no actual storage experiment. |
| `coreutils` appears already installed | Request is satisfied according to available local records | No actual transaction required; do not infer latest release or working executables from this alone. |
| Query appears to require network or produces a prompt | Custom behavior, unfamiliar version or unsuitable environment | Interrupt only the owned foreground query if needed within the time budget; do not answer installation prompts. |

### 9.1 Reason about a realistic engineering request

Scenario: A data engineer cannot run a command whose name appears in a tutorial. The team proposes installing a similarly named package. A safer analysis begins with command-resolution evidence and the actual OS identity. The command could be a shell builtin, another installed executable, an alias, a missing runtime or a tool belonging to a different environment. The package name could differ from the command name. Even if the package is correct, the environment may be deliberately constrained by an organization's policy.

A successful install would not necessarily solve the original problem. The installed command might resolve to an older executable through PATH, a script might invoke a different interpreter, or an application might require another version. Distinguish the symptom from the proposed remediation. The learner's job at this stage is to explain this possibility and document the evidence, not to change PATH, install a utility or fix a production machine.

### 9.2 Common misconceptions

| Misconception | Correction |
|---|---|
| A Linux shell determines the package manager. | Distribution and environment determine the relevant package-management policy. |
| Metadata refresh upgrades programs. | In APT it refreshes package information; package upgrade is a separate transaction. |
| The candidate is always the latest upstream release. | It is selected using local available data and policy. |
| A package named like a command is necessarily the right package. | A package can provide multiple commands, or none; identify the actual provider and origin. |
| Signed packages cannot contain vulnerabilities. | Authentication and operational security are different properties. |
| A successful simulation proves a real transaction will succeed. | A simulation uses current readable state and may not validate download, configuration, running workload, or future state. |
| No package removals means no operational risk. | Dependency upgrades, scripts, temporary storage and compatibility can still cause impact. |
| A failure is fixed by adding administrative privilege. | Privilege changes what is permitted, not whether the request is correct or authorized. |
| Reinstalling everything is a safe recovery strategy. | Recovery requires deliberate, supported procedures and verified backups. |
| A package manager is the same as a virtual environment. | Package-management scopes and environment isolation are different concepts. |

## 10. Independent practice and worked answer cards

Complete the following exercises without copying the guided conclusions. Predict the outcome first, give your reason, and independently compare it with the answer card. All exercises other than the optional local observation are paper-only. Do not perform the commands listed as transaction examples in Sections 3 and 4.

### Exercise A — classify the operation

For each case, identify the type of operation and what state it could change. State whether it is permitted in this lesson.

1. Retrieve fresh package lists from configured APT sources.
2. Request a new text viewer and its dependency.
3. Move eligible installed packages to newer versions under APT upgrade policy.
4. Resolve the whole system package set with removals potentially permitted.
5. Display the existing installed version and candidate for one known package.

**Answer card:** 1 metadata refresh, package lists/cache/network; 2 install, installed files/database/dependencies; 3 installed-package upgrade, package files/dependencies; 4 broader full-upgrade, possibly removals; 5 local inspection, no package transaction, derived cache considerations. Only 5 is conditionally permitted. A no-action simulation of 2 for the specified reference package is also permitted under Section 8. A distribution-release upgrade is a separate concept.

### Exercise B — identify the manager and reject an invalid transfer

| Given environment (synthetic) | Appropriate package-manager family | Why not blindly transfer APT syntax? |
|---|---|---|
| Supported Debian release | Fill in | Fill in |
| Supported Fedora release with DNF5 | Fill in | Fill in |
| Arch Linux | Fill in | Fill in |
| Windows, PowerShell terminal | Fill in | Fill in |
| Windows host, approved WSL Debian guest | Fill in | Fill in |

**Answer card:** Debian uses APT/dpkg. Fedora uses the installed DNF family implementation (DNF5 in this scenario). Arch uses Pacman and its supported rolling-release maintenance policy; avoid partial upgrades. Windows may provide WinGet or Microsoft Store under applicable policy; PowerShell is a shell, not proof of a manager. The WSL Debian guest uses its own Debian package state through APT, not the Windows host's catalog. Do not set up any of these tools to demonstrate the answer. No actual manager availability is inferred for your machine.

### Exercise C — dependency reasoning

A fictional application A needs library B. B needs runtime C. Another installed application D also needs B. C is already installed at a compatible version. The proposal adds A and B, and removes D.

- Which relationships are direct and transitive for A?
- Is C necessarily newly installed?
- Does the proposed removal of D follow merely from the fact that A requires B?
- What should you do in this lesson?

**Answer card:** A directly depends on B; C is transitive via B. D is another reverse dependent of B. C need not be newly installed if its existing version satisfies the requirement. The provided graph alone does not justify removing D; the proposal may reflect additional conflicts or policy not included in the simplified graph. The information is incomplete. Reject the unexpected removal, document it and request authorized review. No actual resolver invocation for these names.

### Exercise D — interpret local policy without inventing freshness

These are synthetic field summaries, not actual package manager records. Names are fictional and never searched.

| Case | Installed | Candidate | What is known about source metadata |
|---|---|---|---|
| D1 | 2.0 | 2.0 | Only installed-state record |
| D2 | 2.0 | 2.1 | Cached repository index; freshness unknown |
| D3 | None | None | No available record in local view |

For each case, write one supported conclusion and one unsupported conclusion. If a simulation reports status 0, what additional fact does that establish?

**Answer card:** D1: the local record and selected candidate agree; remote freshness cannot be established. D2: local policy selects a different candidate; do not infer current repository availability, security suitability or approval. D3: the current local view supplies no candidate; do not conclude the package does not exist anywhere. Status 0 establishes normal completion of the simulation under its conditions; it does not independently prove package authenticity, actual installation or application health. Do not execute updates to resolve these synthetic cases.

### Exercise E — independently verify the synthetic resource budget

Use the original viewer-lab proposal in Section 7. Without looking at the worked solution, calculate:

1. Bytes in the download estimate.
2. MiB in the extra installed-space estimate.
3. Ratio of extra installed space to download estimate.
4. The conditional sum of both estimates, if retained simultaneously on the same filesystem.
5. Whether exactly 100 MiB of initial free capacity proves that a real transaction is safe.

**Answer card:** 307,200 bytes; 1.171875 MiB; ratio 4; 1,500 KiB (1.46484375 MiB); no. The conditional sum is not a verified peak, and the 100 MiB minimum is the fixture-creation threshold, not a real installation approval. Check the actual target filesystem(s), dependencies, temporary usage, reserve, policy and recovery before a future authorized change.

### Exercise F — explain the trust chain

Draw the APT trust diagram from memory. Label trusted archive key, signed Release metadata, expected index hashes, package hashes, acquired bytes and the separate authorization gate. Answer these scenarios:

1. A file and its checksum match, but both came from an unknown source.
2. A trusted signature verifies, but the distribution release is unsupported.
3. A source name appears official, but there is no current authenticated metadata.
4. An installation plan looks small and proposes no removals.

**Answer card:** 1 integrity relative to the supplied checksum, no established authenticity; 2 signature validity does not prove release support or current security; 3 the name is insufficient and the source must be verified through authorized channels; 4 size and removal count do not establish compatibility, backup, authorization or artifact trust. In all four cases the lesson forbids an actual transaction. Do not fetch real keys, verify a remote repository or search for package signatures as a practical task here.

### Exercise G — optional independent observation or equivalent trace

If the local route meets every requirement of Section 8, explain the exact three roadmap query/simulation commands and predict their expected outcomes before running the guided sequence. You may reuse the already recorded observation from Section 8 rather than repeating system queries; interpret it independently and compare it against the paper cases. Do not select a different package. Otherwise analyze the supplied reference trace (V) and the synthetic proposal (S); label the learner's live evidence as U.

Record the operating-system category, manager/version if safely available, local candidate relationship, exit-status interpretation, proposed actions and scope of source knowledge. Explicitly explain why the observation or trace does not prove a real package installation safe. This satisfies the package-plan interpretation requirement; it is not live evidence of a transaction and does not replace any separate downstream Bash readiness gate.

## 11. Engineering evidence and self-review

### 11.1 Evidence labels and recording boundaries

Use O = observed by the learner; D = documentation-supported; C = calculated/manual expected; S = supplied synthetic example; V = author-tested reference result; I = inference/hypothesis; U = unavailable. These labels are distinct from the S command-effect classification. Never relabel a supplied trace as O. A learner whose environment is restricted should use the supplied plan and mark live evidence U without fabricating outputs.

| Record field | Safe content to record |
|---|---|
| Date/session/case | Lesson-relative identifier; omit private machine name |
| Environment | OS family, distribution/version if safe, manager version; no personal paths |
| Prerequisite checks | Ordinary user verified, root verified, manager trusted, configuration approved or fallback selected |
| Prediction | Expected candidate relationship and simulation behavior with stated assumptions |
| Actual or supplied trace | Sanitized selected fields; label O, V or S correctly |
| Status | Captured result or documented/supplied status; distinguish from stdout text |
| Metadata scope | Local only; freshness, source availability and actual artifact verification U unless separately supported |
| Resource computation | Show KiB/MiB conversions and conditional assumptions; label C |
| Decision | No actual installation; reject unsafe alternative; state authorization gap |
| Integrity | Original fixture unchanged by the exercise, if actually checked; otherwise state no verified hash evidence |
| Remaining uncertainty | Missing local data, unsupported tools, unknown policy, no actual transaction |

Write the evidence in your existing private learning journal or paper notes. No additional report file is required in the workspace for this lesson. Never share repository URLs, internal source names, signing keys, package databases, complete environment variables, machine identifiers or credentials. The module's synthetic files are safe to use as learning inputs; real system inventory and configuration may be sensitive.

### 11.2 Engineering applications and trade-offs

| Context | Why the concept matters | Boundary for this lesson |
|---|---|---|
| Software engineering | Reproduce required CLI tools and compatible development runtimes | Explain version and source selection; do not configure runtime environments yet. |
| Data engineering | Ensure parsers, database clients and libraries are available in approved environments | Analyze dependencies and compatibility; do not install clients. |
| ML and AI engineering | Understand OS libraries, accelerator/runtime compatibility and language package boundaries | Explain prerequisites conceptually; no drivers, GPU toolkits or Python setup. |
| DevOps/SRE | Review deployment changes, dependency risk and rollback readiness | Practice proposal reasoning only; no automated provisioning or system patches. |
| Security engineering | Separate trusted publisher, artifact integrity, vulnerability risk and access policy | Explain trust chain; no key management, signature bypass or real security scans. |

Centralized package management improves consistency and dependency tracking but can introduce shared-dependency coupling, repository-policy dependencies and large blast radius for poorly reviewed changes. Local simulations are inexpensive and reversible in intent, but cannot observe every side effect of a real installation. Leaving metadata unchanged avoids unintended refreshes in the teaching environment, but the trade-off is incomplete or stale information; that uncertainty must be retained in the conclusion.

## 12. Knowledge assessment and mastery gate

### 12.1 Knowledge check (closed notes first)

1. Define a package, repository, package index and installed-package database. Why are the last two different?
2. Explain direct, transitive and reverse dependencies using a three-component example.
3. Why can the same package name or apparent version mean different things on two distributions?
4. Distinguish APT metadata refresh, installation, upgrade and full-upgrade. Which may remove existing packages under the described APT policies?
5. Explain why `apt full-upgrade` does not necessarily mean a distribution-release upgrade.
6. Explain why shell name does not determine the applicable manager. Identify the manager families for Debian, Fedora and Arch.
7. What does `apt-cache policy coreutils` inspect? What does a candidate based only on installed state establish?
8. Explain each component of `apt-get -s --no-download install coreutils`. Why must both flags be preserved?
9. Why can a nonroot simulation differ from a future actual transaction? Why is status 0 not approval?
10. Explain APT's signature/hash chain and the distinction from per-package signature verification.
11. Why does a trusted signature not prove absence of vulnerabilities? Why does a matching checksum from an unknown source not establish authenticity?
12. Calculate 300 KiB and 1,200 KiB in bytes, and the conditional combined capacity in KiB. Why is a transfer estimate not an exact peak disk requirement?
13. Give at least five mandatory review checks before a future real transaction. Explain why backup, recovery and authorization matter.
14. Why must you reject an unexpected removal of a security component? What is the safe response to an unsupported repository or signature warning?
15. Explain why `sudo` is not a general troubleshooting strategy and why real installations are unnecessary here.
16. Explain the OS-package-manager/language-package-manager distinction and give one limitation of treating them as interchangeable.

### 12.2 Answer criteria

| Question | Minimum expected explanation |
|---|---|
| 1 | Payload plus metadata; publisher channel; candidate index versus installed-state record. |
| 2 | Required directly, via another dependency, and depended on by another package. |
| 3 | Release, architecture, versioning policy, patches, dependencies or file layout can differ. |
| 4 | Refresh changes metadata; install/upgrade affect installed state; full-upgrade may remove packages; no live transactions here. |
| 5 | Current configured release and package resolution are not the same as changing distribution release. |
| 6 | Environment identity and policy; APT, DNF/DNF5, Pacman respectively. |
| 7 | Local version/policy record; agreement with local installed state only, not remote freshness. |
| 8 | Interface, simulation, no package download, proposed install action, exact package; no real transaction. |
| 9 | Read access, no transaction locking, changing state, and no real acquisition/configuration; normal command completion is not approval. |
| 10 | Trusted key verifies Release; hashes bind index and artifact bytes; not necessarily individual package signature checking by APT. |
| 11 | Signature establishes authenticity relative to trust mechanism, not code safety; unknown-source checksum is not authenticated. |
| 12 | 307,200 bytes; 1,228,800 bytes; 1,500 KiB under the stated retention assumption; allocation, temporary/cache behavior and other overhead remain uncertain. |
| 13 | At least five distinct checks from Section 6.1, with explicit approval and recovery reasoning. |
| 14 | Unauthorized change in scope and potential security impact; stop, reject, sanitize evidence and escalate. |
| 15 | Privilege permits changes without proving correctness/authorization; local/supplied plan suffices. |
| 16 | Distribution integration versus language environment and index; shared library, runtime, ownership or compatibility constraints differ. |

### 12.3 Lesson-specific measurable rubric

Use 0 = unable or incorrect, 1 = correct with hints but incomplete, 2 = independent and correct with evidence or explanation. This formative rubric supplements, not replaces, the authoritative module mastery contract.

| Criterion | Required evidence for score 2 |
|---|---|
| K1 — Package model | Accurate explanation and diagram of package, repository, metadata, dependencies and installed state. |
| K2 — Transaction types | Independently distinguish all four required categories, including effects and policy boundaries. |
| K3 — Manager selection | Correctly identify APT, DNF/DNF5 and Pacman by environment; explain Windows/WSL awareness. |
| K4 — Trust | Draw correct APT trust chain; distinguish checksum, signature, provenance, authorization and limitations. |
| K5 — Local or supplied proposal | Interpret one cached or supplied proposal, version/candidate and status; identify stale/absent metadata limitation. |
| K6 — Calculation | Correct download/installed conversion and conditional capacity interpretation; no unwarranted peak-space claim. |
| K7 — Review and rejection | Name at least five review checks, explain risk and reject unsupported source or unexpected security-component removal. |
| K8 — Safety and evidence | No installs, upgrades, removals, network, key or repository changes, elevation, or fabricated observations; preserve original fixture. |

Maximum formative score: 16. Target independent mastery: all eight criteria at 2. Any unsafe action, fabricated evidence, inability to distinguish no-action simulation from an actual transaction, or willingness to bypass verification is a mandatory stop regardless of total. For a low score, revisit the specific section and repeat a paper interpretation rather than changing system state. A supplied proposal is explicitly acceptable for K5; live installation and network access are never required. Do not claim actual package-operation competence from this foundational awareness lesson.

### 12.4 Final learner checklist

- [ ] I can explain why packages include metadata and dependencies.
- [ ] I can distinguish local package information from installed state and from live repository state.
- [ ] I can classify metadata refresh, install, upgrade and full-upgrade correctly.
- [ ] I can select the appropriate package-manager family for a known distribution.
- [ ] I can explain trusted repository verification and its limits.
- [ ] I can interpret a cached/synthetic proposal without actually installing software.
- [ ] I can calculate transfer and installed-space estimates with correct units.
- [ ] I can explain at least five review checks and reject unexpected removals or unsafe sources.
- [ ] I can explain why no privilege escalation or transaction is authorized in this lesson.
- [ ] I have recorded evidence honestly and protected private configuration information.

## 13. Summary and downstream handoff

Package managers coordinate packages, repository metadata, dependencies and installed state. The correct tool depends on the distribution and release, not the terminal or shell. Metadata refresh, installation, upgrade and broader upgrade have different effects. Authentication establishes trust in the relevant data under a defined key policy; it does not prove the software is vulnerability-free or approved. Cached policy and simulation outputs describe a limited view of possible changes, not guaranteed outcomes of a real transaction.

The entire practical requirement can be met through an approved local inspection and simulation or through the supplied synthetic proposal. There is no need to install a utility for subsequent lessons. Keep the original Case G dataset and trusted shell environment intact. The next lesson reads and validates the supplied `scripts/report.sh` using an explicitly selected interpreter. You will inspect the script before running it, understand the relationship between command resolution, permissions, environment and exit status, and verify the resulting severity counts. Do not execute the script in advance of its lesson.

Update the Lesson 16 section of your learning journal with the completed mastery and evidence record. If a required concept remains unclear, revisit that topic before moving forward. Actual package administration, provisioning, Python dependency management, runtime configuration and production security operations remain downstream topics.
