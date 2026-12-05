# Lesson 26 — Package Repositories, Signatures, Updates and Pinning

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC05-Package-Management-and-OS-Patching/`  
**Scheduled file:** 26/70 · original lesson 26 · technical theory and practical investigation  
**Suggested study time:** 3–4 hours, excluding supervised guest work.

## 1. Purpose and learning outcomes

Suppose an inference service needs a GPU runtime library. Its current version works, but a security update is available. An unofficial repository also offers a higher version. Installing whichever package has the largest version number is not engineering: you must establish where it comes from, which signing authority is authorized, which release and architecture it supports, whether the proposed transaction is compatible, and how to verify its effect. An authenticated but incompatible or vulnerable package is still an operational risk.

By the end of this lesson, you should be able to:

- Describe a repository, mirror, index, signed release, package archive, and local cache; distinguish available, installed and candidate versions.
- Trace an APT trust chain from an independently approved public key through signed metadata and package digests to acquired bytes.
- Distinguish package signatures, repository metadata signatures, checksums, TLS, provenance and software safety.
- Inspect source configuration and key scope without disclosing credentials or making changes; explain expiry, revocation and key rotation.
- Apply APT priority and Debian version rules to simple candidate-selection problems; explain downgrade risk, holds and explicit version requests.
- Map repository verification and version-lock policies to DNF4/DNF5 and other distribution-specific interfaces without mixing their semantics.
- Recognize outdated releases, disabled security sources, stale cache, unsupported architectures, supply-chain attacks and update-blocking pins.
- Write a safe configuration review and remediation proposal, with test evidence, rollback criteria and an expiry for exceptions.

This lesson builds on package operation fundamentals; actual OS patching and service recovery are owned by Lesson 40 and later service/backup work.

## 2. Prerequisites, progression and admission

| Prerequisite | Required reuse |
|---|---|
| Stage 0 computer, OS, networking, security and storage | Processes, network transport, bytes, clocks, executable compatibility, persistence |
| Stage 1 overview and Module 01 | Shell quoting, command discovery, exit-status handling, redirection and safe execution |
| [Lesson 22 — checksum verification](../SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md) | Trusted expected digest, manifest completeness and integrity/authenticity distinctions |
| [Lesson 23 — file comparison](../SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md) | Compare configuration and evidence without applying changes |
| [Lesson 24 — APT and dpkg](24-apt-apt-cache-dpkg-and-debian-package-management.md) | Candidate vs installed version, Debian package format, resolution and scripts |
| [Lesson 25 — DNF and RPM](25-dnf-rpm-and-other-distribution-package-managers.md) | NEVRA, capabilities, transaction policies and distribution identity |
| [Lesson 10 — least privilege](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Authorization and stop conditions |
| [Lesson 13 — capacity](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md) | Space and inode checks |

**Learning progression:** read sections 3–8; predict examples on paper; inspect local manuals (`man 5 sources.list`, `man 8 apt-secure`, `man 5 apt_preferences`, `man 8 apt-cache`, `man 8 apt-mark`, `man gpgv`); perform section 9; plan section 10; complete sections 11–12 without copying worked answers. Remediate prerequisite gaps before proceeding. A beginner need not learn Python or implement OpenPGP to run the supplied helper.

**Evidence contract:** D = documented; I = illustrative template/calculation; S = synthetic input or model; E = actual execution in identified environment; P = pending. An actual tool operating on synthetic data is E for that operation, not evidence of a real repository. Author examples are not your own learner evidence.

**Safety contract:** R = authorized bounded inspection; F = private synthetic fixtures; V = separately authorized disposable guest only; H = excluded high-impact actions. No live package installs, upgrades, removals, refreshes, source changes, key imports into real trust stores, disabling checks, or service restarts in section 9. Do not run downloaded install scripts or add repositories from a search result. A real host, shared server or valuable WSL distro is not a substitute for a disposable guest. Commands are GNU/Linux-oriented; check installed versions, provider policy and distribution identity. Read only approved/redacted source configuration; never print tokens, passwords, private keys, internal mirror details or authentication files. Do not run an unfamiliar executable just because the expected name exists.

**Lab admission:** already provisioned amd64 Debian/Ubuntu normal-user environment, trusted executables, Bash, coreutils, APT, dpkg, system Python 3, GnuPG/gpgv/gpgconf, available space at least 32 MiB and 100 inodes, no effective/permitted capabilities, private home on approved local Linux filesystem. Use a simple home path under `/home`. Stop if identity or status DB changes or a command fails unexpectedly. No packages need to be downloaded to satisfy this exercise. The key demonstration creates a short-lived, unprotected *throwaway* signing key solely in a temporary private home, not a real operational key. Its agent is stopped after use; no keyserver access or system keyring modification is requested. Limits are per-process/per-file, not a sandbox or total resource quota. Missing tool, different architecture or unsupported OS: paper model and record affected practical gates pending; no privilege escalation. For an RPM guest follow section 10. Never deliberately test with real secrets or hostile repository input.

## 3. Repository distribution and metadata architecture

### 3.1 What a repository provides

A repository is a managed publication system for software artifacts plus the metadata required to find, authenticate and select them. It is not merely a folder full of executables. A publisher builds and approves artifacts, creates indexes and publishes signed metadata; mirrors or a content delivery system distribute copies. A client refreshes metadata, selects a candidate against local policy and installed state, obtains and validates the package, and coordinates the package transaction. Package build, publication, distribution and installation have distinct trust boundaries.

```text
 publisher/build system ---> approved artifacts + catalog
             |                          |
             +-- signing authority ---> signed release
                                        |
                         mirror / transport / cache
                                        |
 client: scoped trust --> validate metadata --> select candidate
                                        |             |
                         validate acquired artifact   installed state
                                        |
                         review + authorized transaction
                                        |
                         independent runtime verification
```

| Concept | APT example | What it is not |
|---|---|---|
| Repository URI | Approved Debian archive base URI | Package name or key fingerprint |
| Suite/codename | `stable` alias or release-specific codename | Always a fixed release: aliases may move |
| Component | `main`, and other release-defined components | A security classification guaranteeing safe code |
| Architecture | `amd64`, `arm64`, plus `all` packages | Interchangeable binary ABI |
| Security pocket | Release-specific security repository/suite | Guaranteed support for every package forever |
| `Packages` | Binary package names, versions, dependencies, paths, sizes, digests | Installed state |
| `Sources` | Source-package metadata where enabled | Binary package index |
| `InRelease` | Clear-signed Release metadata | Signature on each individual `.deb` |
| `Release` + `Release.gpg` | Release metadata with detached OpenPGP signature | Two unrelated files that can be trusted separately |
| Local indexes | Cached copies, normally under `/var/lib/apt/lists` | Proof of freshness or installation |
| Installed database | dpkg recorded state | Current repository contents |

A Debian-style layout commonly includes `dists/CODENAME/COMPONENT/binary-ARCH/Packages.*`, release metadata under the suite and package files under `pool/`. Indexes may be compressed or acquired through content-addressed paths. Flat repositories and source-only repositories differ. Do not construct paths from guesses: use verified repository documentation and the package manager. A mirror need not itself hold the signing secret, but it can be unavailable or stale; valid signed data is not necessarily the newest authorized data. APT refresh can contact networks, update local files, run configured hooks and prompt for changed release information; it does not itself install all updates.

### 3.2 Inspect sources safely

APT supports traditional one-line `.list` entries and deb822 `.sources` stanzas under configured source paths, often `/etc/apt/sources.list` and `/etc/apt/sources.list.d/`. The configuration may override defaults. Read only the specific approved redacted entry with a trusted viewer; ask the environment owner to prepare a copy when secrets may be embedded in URLs or fields. Do not read `/etc/apt/auth.conf*` or dump all config. Determine release from `/etc/os-release` (fallback `/usr/lib/os-release` if absent); verify the exact distro/vendor instructions and support status. A distribution may manage its own archive keys through a package. A third-party entry should have a narrowly scoped, independently verified key and a documented purpose.

Illustrative nonfunctional configuration (I; do not place into `/etc` or refresh):

```text
Types: deb
URIs: https://repo.example.invalid/debian
Suites: demo-codename
Components: main
Architectures: amd64
Signed-By: /etc/apt/keyrings/example-reviewed.gpg
```

Equivalent one-line shape (I; not a real repository):

```text
deb [arch=amd64 signed-by=/etc/apt/keyrings/example-reviewed.gpg] https://repo.example.invalid/debian demo-codename main
```

`Signed-By` limits the acceptable signing keys for the specified source; it can refer to supported keyring files and fingerprints, and newer APT versions support embedded keys in deb822. Use distribution-owned keyrings under `/usr/share/keyrings` for managed keys and appropriately managed local files (commonly `/etc/apt/keyrings`) for operator-added keys. The public keyring must be readable by APT's acquisition identity where required (often `_apt`), but not writable by untrusted users. It is not a private signing key. The file extension must suit the format (`.asc` for armored keys, `.gpg` for binary OpenPGP keyrings). Do not confuse GnuPG's internal keybox with the exported keyring format. Avoid legacy global trust via `apt-key`; do not make an arbitrary key trusted for all repositories. Scope is not package-level isolation: a trusted repo may offer packages sharing names with base distribution packages. Limit enabled repos, review candidate policy and enforce admission outside the resolver.

| Inspection question | Evidence to record (redacted) |
|---|---|
| Which source is enabled? | Source identifier, suite, component, architecture, enabled flag |
| Is it intended for this OS? | Verified provider release compatibility and support status |
| Who is authorized to publish? | Approved fingerprint, keyring scope, independent verification channel |
| Is its metadata valid and timely? | Signature result, release identity and freshness checks, time correctness |
| What will the resolver choose? | Candidate and installed versions, pin priority, relevant origin |
| Can it replace other software? | Name overlap, declared dependencies, transaction diff, risk owner |

## 4. Integrity, signatures and repository trust

### 4.1 Trust chain and verification gates

Lesson 22 established that a checksum is useful only with a trusted expected value. A digital signature binds a message to possession of a private signing key through a public-key verification algorithm. The public key can be distributed; the private signing key must be protected. A fingerprint identifies a public key using a digest of its key representation; compare the full fingerprint via an independently trusted provider channel, not the same unverified download. A fingerprint match to an untrusted claim proves nothing about authority. Signatures do not encrypt the artifact. They cannot prove there are no vulnerabilities, hidden malicious behavior or packaging mistakes.

```text
 independently approved archive public key
                    |
           verify Release signature
                    v
        authenticated Release metadata
        [hash and length of Packages]
                    |
           verify index hash/length
                    v
        authenticated Packages record
        [name/version/path/hash/length]
                    |
           verify package hash/length
                    v
            matching package bytes
                    |
        additional policy + compatibility
                    v
         reviewed installation decision
```

Normal APT repository authentication is not the same as independently verifying a signature inside every `.deb`. It uses the authenticated archive metadata and cryptographic hashes. Debian's publication workflow verifies uploads before inclusion; the end-user archive verification step is a different authority and boundary. A standalone `.deb` obtained through an arbitrary channel is not authenticated simply by inspecting it with `dpkg-deb` or invoking APT on its path. An RPM package can carry its own signature, while repository metadata verification is separately configured. Preserve both the provider's intended checks and your organizational policy. TLS provides authenticated transport to a server when certificates and hostname verification succeed; it is complementary to artifact authenticity, not a substitute.

| Gate | Can support | Cannot alone prove |
|---|---|---|
| TLS | Transport confidentiality/integrity and endpoint authentication | Package approval, code safety, intended release |
| Hash match | Exact bytes match expected digest with cryptographic assurance | Authority of expected digest |
| Signature verification | Message signed by a key, subject to algorithm and verification policy | Key owner authorization, freshness, code quality |
| Key scope/fingerprint | Expected authorized key for this trust decision | Key uncompromised or provider build uncompromised |
| Release freshness/identity | Expected release and temporal validity under policy | Every advertised package fixed |
| Compatibility and functional tests | Observed supported workload behavior | All future behavior or absence of security defects |

**Worked example 1 (I):** a signed Release lists a 1,200-byte index and SHA-256 `H1`. A downloaded index is 1,201 bytes and hashes to `H2`. Reject it even if its internal package hash matches a package. A valid Release signature authenticates the *expected* index, not every file carrying the index's name. If the index matches but the package changes, reject at the next gate. If a malicious authorized signer creates consistent new hashes and signature, this chain can pass; build provenance and organizational approval remain necessary.

### 4.2 Freshness, key rotation and failures

`Date`, `Valid-Until` where present, and release metadata identify and constrain acceptance; time-based policies depend on a correct system clock. Inspect time with approved read-only tools, then refer to [Lesson 33 — time synchronization](../SC07-Scheduled-Jobs-Time-and-Host-Configuration/33-system-time-timedatectl-and-chrony-awareness.md). Never disable date/expiry checks to hide a clock or stale-mirror problem. A repository can publish stale but correctly signed material. A metadata refresh failure may leave older lists in use; inspect diagnostics, actual metadata timestamps and error policy instead of assuming success. Some environments support stricter APT update error modes; consult installed `apt-get(8)` before adopting them.

Trust lifecycle: identify responsible maintainer, independently verify full fingerprint and intended usage, obtain authorized public material, scope trust to source, document activation and expiry, monitor provider rotation/revocation notices, plan overlapping authorized keys only when provider procedure requires it, remove retired trust under controlled change. If a signing key is suspected compromised, stop affected acquisition/deployment, contain and escalate, identify artifacts already acquired, review incident guidance, restore verified trust and reacquire/revalidate approved artifacts. Do not blindly import a replacement named in an error message. `gpgv` verifies using the supplied trusted keyring. Its documentation explicitly states that it assumes the keys in that keyring are trustworthy and does not check expired or revoked keys. A successful signature verification is therefore not a complete identity, revocation, freshness or trust lifecycle decision.

Key and repository configurations are sensitive operational controls even though public keys are not secrets. Never keep a production private signing key on a client just to install packages. The lab uses an ephemeral key with no operational authority. A successful signature test inside that lab does not certify any software publisher.

### 4.3 Threats and defenses

| Failure mode | Impact | Appropriate response |
|---|---|---|
| Modified mirror/artifact in transit | Digest/signature failure, corrupted acquisition | Stop, inspect signed expected metadata, verify source and freshness |
| Unverified new signing key | Wrong trust root | Verify fingerprint independently and obtain approval |
| Compromised authorized publisher/build pipeline | Signed malicious artifact | Contain, vendor/security escalation, provenance review, clean rebuild/restore |
| Stale cache/replay | Older vulnerable package selected | Check release date, validity and supported security pocket |
| Package-name collision across repositories | Wrong package replaces intended one | Restrict repositories; review origin, versions and transaction |
| Fake package name suggested by tooling/AI | Unintended dependency or malicious artifact | Check official catalog and maintainer, not just a generated install command |
| Download-and-execute script | Executes with caller privileges outside normal package trust workflow | Do not execute; obtain approved packaged alternative or reviewed controlled build |
| Unintended downgrade | Reintroduces bug/security issue, incompatibility | Stop, review pinning, support and rollback plan |
| Unsupported distro/pocket | No reliable security fix | Plan supported migration or approved extended support |

## 5. Version selection, APT policy and pinning

### 5.1 Candidate versus installed versus selected transaction

Reuse Debian version ordering from Lesson 24 (epoch, upstream version, revision, tilde). `apt-cache policy PACKAGE` reports installed version, candidate version and available version priorities from accessible local metadata. A candidate is a policy-selected version, not a promise that dependencies can be resolved or that the version is secure. A full transaction can choose alternatives or fail; holds and command options affect action. `apt-cache madison PACKAGE` lists available versions from retrieved metadata for the relevant architecture; it is not an authenticity check. `apt-mark showhold` reports recorded holds; do not assume an empty list means no other restrictions. `apt-get -s --no-download ...` plans a specific operation from available state; it is not a fresh security assessment, and simulation disables locking. Non-root simulation may lack admin-only config visibility. Use a controlled guest for repository refresh and transaction plans under actual authorized policy.

Default priorities often include installed versions at 100, available versions from ordinary sources at 500, and target-release versions at 990 when a target release is specified. Exceptions include release metadata such as `NotAutomatic` and `ButAutomaticUpgrades`, phased updates, explicit preferences and target release interactions. The same version can have multiple sources. A version's effective priority may not equal a displayed source's priority. APT uses the highest eligible priority and then version order for ties, subject to downgrade restrictions and other rules; do not reduce real resolution to numeric sorting.

| Priority (P) | Simplified meaning for ordinary candidates |
|---|---|
| P >= 1000 | Can allow choosing an older available version than installed; hazardous |
| 990 <= P < 1000 | Strong preference, still ordinarily avoids downgrade |
| 500 <= P < 990 | Ordinary available-version preference; depends on other candidates |
| 100 <= P < 500 | Lower preference than ordinary 500 sources |
| 0 < P < 100 | Very low preference; generally for when no version is installed |
| P < 0 | Prevents that version from being installed through normal policy selection |
| P = 0 | Undefined; do not use |

**Boundary caution:** installed APT 3.0.3 selects a lower version with priority 1000 in the lab, but not at 999. Some manual prose describes the threshold as exceeding 1000 while the priority table describes 1000 or greater. The table and observed result support the latter for this implementation; check local version behavior and never use the boundary as a routine downgrade technique. No actual downgrade has been performed. In real change execution, downgrade protection, noninteractive confirmations and dependency restrictions may add further gates.

### 5.2 Preferences records and examples

APT preferences are ordinarily read from `/etc/apt/preferences` and appropriate files in `/etc/apt/preferences.d/`. Filenames, order, matching specificity, target release and first matching specific/general matching rules matter; consult installed `apt_preferences(5)`. A specific version pin can affect the effective priority independent of the origin line. `Pin: origin` refers to a repository hostname; `Pin: release o=...` refers to metadata Origin; `n=` means codename, `a=` suite/archive. They are not interchangeable. A release label is metadata, not a cryptographic identity. A hostname match alone does not establish a trusted publisher.

Illustrative record used only in the private lab (I):

```text
Package: lesson26-demo
Pin: version 2.0
Pin-Priority: 100
```

This record influences selection of version 2.0 of the synthetic package. It does not remove it, block all dependency changes or revoke trust. Broad wildcard pins can unintentionally affect core system libraries; use narrow scope, track owners and expiry, review candidate policy after every change and ensure fixed versions remain eligible.

**Worked example 2 (I/S):** no version installed; 1.0 priority 500, 2.0 priority 100. The candidate is 1.0. If both have priority 500, 2.0 wins by version ordering. This does not say which is secure.

**Worked example 3 (I/S):** installed 2.0; older 1.0 has priority 999. Ordinary policy retains 2.0. In the tested implementation, 1000 and 1001 select 1.0 as a downgrade candidate. Never promote these examples into a production preferences file.

**Worked example 4 (I):** installed `1.2-1`; an illustrative security advisory specifies `1.2-1+deb13u1`, which sorts after `1.2-1`. Prefer the exact provider-fixed distribution revision, not an upstream version comparison. This synthetic example is not a real advisory. A pin matching only the old version can exclude the fix. Verify with `dpkg --compare-versions` and review transaction; do not blindly remove a hold. A hold controls package action, whereas a pin changes candidate selection; a hold can leave a newer candidate visible. Neither is a security boundary or a substitute for reproducible images and tested dependencies.

### 5.3 Controlled updates and support

Security patches, bug fixes, compatibility updates and major upgrades have different risk. Distributions often backport security fixes to an older upstream version and use their own package revisions. Check the exact installed distribution package version and official security advisory/tracker; a generic scanner may need distro-aware interpretation. Security coverage depends on release, support terms, component/package and architecture. An old unsupported release may still be downloadable and signed but no longer receives fixes. A third-party repository has its own support policy, not necessarily the base OS lifetime. Pinning to an older release or version for reproducibility needs a documented time limit and vulnerability-remediation plan. A signed artifact may be unsafe; a newer artifact may be incompatible. Prefer staged, tested promotion, not indiscriminate upgrades.

`apt update` refreshes metadata; `apt upgrade` and `apt-get upgrade` plan/apply upgrades with implementation-specific dependency behavior; full-upgrade/dist-upgrade may remove packages. These are not interchangeable with refreshing metadata or applying only security fixes. An actual update requires approved guest context and the later patching gate. See [Lesson 40 — patching and rollback](40-os-patching-service-restart-and-rollback-planning.md). Do not assume all security fixes are installed just because an update command succeeded or because a security pocket is configured.

## 6. RPM ecosystem and other distribution policies

DNF uses repository metadata (commonly `repodata/repomd.xml` referencing other metadata such as primary package records) and RPM package metadata. It supports separate package and repository signature settings; verify effective configuration, vendor defaults and RPM security policy. For DNF4 `gpgcheck` is package-signature policy, `repo_gpgcheck` is repository-metadata signature policy, and `localpkg_gpgcheck` concerns local package-file checks. DNF5 documents `pkg_gpgcheck` as its package setting, plus `repo_gpgcheck` and `localpkg_gpgcheck`. In versions supporting `gpgcheck_policy`, the compatibility setting `gpgcheck` can expand to package checks alone, package and metadata checks, or all three checks; explicit settings can override that expansion. Check installed version and effective policy, rather than assuming identical semantics to DNF4. Do not assume all are enabled merely because a repository has a `gpgkey` URL. Metadata signature keys and RPM package keys may have separate stores and scope. A repository may be distributed using a vendor-specific authenticated trust design; follow supported documentation, never weaken checks to make a command work. `rpmkeys --checksig` (or `rpm -K` on supporting implementations) inspects a package signature/digest against local policy; check the result and signer expectations, not just a line saying a digest is OK.

| Concept | APT | RPM-family DNF |
|---|---|---|
| Source configuration | `.list` / `.sources` | `.repo` definitions, often `/etc/yum.repos.d` |
| Metadata authentication | APT signed Release and index hash chain | Repository-metadata verification policy, vendor mechanisms |
| Package authentication | Hash from authenticated index; per-package signature separate | RPM package signature and digest policy |
| Key scope | `Signed-By` | RPM trust DB and per-repo metadata verification keyring; scope differs |
| Candidate preference | Larger effective pin priority generally stronger | DNF repo priority smaller numeric value generally stronger |
| Locking | `apt-mark hold`, version pin | Versionlock support/plugin, excludes and release constraints |
| Query | `apt-cache policy bash` | Installed `rpm -q bash`; DNF available/cached repository query |

DNF4 `dnf -C repolist` and DNF5 `dnf5 -C repo list` are cache-only forms to consider in the appropriate admitted guest. They may still consult configuration/plugins, acquire locks or write cache data. Inspect approved redacted repo records for `baseurl`/`metalink`, enabled status, signing settings, intended key identity, release and architecture variables. Do not print credentials or accept key-import prompts. `dnf versionlock list` or `dnf5 versionlock list` where provided can inspect locks; versionlock commonly filters transactions rather than all nontransactional queries (DNF5 explicitly documents this). A visible package may be excluded from a transaction. No live RPM/DNF operations are tested in section 9.

SUSE uses RPM packages with Zypper repository and lock policies; Arch uses Pacman repository/keyring policies and does not support arbitrary partial upgrades; Alpine uses APK repositories, keys and world constraints. Use distribution-specific supported guidance rather than carrying APT pin priorities or DNF flags across systems. Revisit Lesson 25 rather than re-learning all package-manager commands here.

## 7. Engineering calculations and policy trade-offs

**Worked example 5 — index and payload budgeting (I).** A refresh retrieves 12 MiB of indexes and a later package transaction downloads 48 MiB. Total ideal transfer = 60 MiB. At 10 MiB/s serial transfer, ideal time = 6 s (12/10 + 48/10). If 20 workers independently acquire 60 MiB, upstream transfer is 1,200 MiB. A shared authorized immutable cache fetching each exact object once reduces ideal upstream transfer to 60 MiB, saving 1,140 MiB (95%). Internal transfers, concurrent misses, expiry, authentication, retries, cache storage and network topology are omitted. Cached bytes still require trust/freshness and validation.

**Worked example 6 — coverage (I).** A fleet contains 48 supported inference workers, 42 verified with the provider's fixed version, 4 confirmed old and 2 unknown. Verified coverage = 42/48 = 87.5%. Not verified = 6/48 = 12.5%; distinguish 4 known old from 2 unobserved. Do not report the unknown workers as either patched or definitely vulnerable without evidence. A signed package download alone is not verification of installed/running state.

**Worked example 7 — exception window (I).** A compatibility lock is approved for 14 days after the fix becomes available. The fix is tested on day 3 and deployment completes on day 5. Under the stated model, workers confirmed at day 5 were exposed to the old version for 5 days following fix availability (not necessarily the entire vulnerability lifetime); 9 days remain in the exception period. If deployment slips beyond the limit, escalate before expiry, not by silently renewing the exception. Real exposure depends on vulnerability applicability, exploitability and fleet timing.

Engineering trade-offs: broad rollout reduces exposure window but may cause downtime; staged rollout increases time before coverage is complete but can catch regression. Stable release channels reduce ABI drift but may have older upstream versions with fixes. Frozen snapshots improve reproducibility but require periodic rebuilding and revalidation. A mirror can reduce bandwidth cost but adds operational trust, freshness and capacity work. Package provenance, dependency constraints, service behavior and backup recoverability are separate acceptance dimensions.

## 8. Safe configuration review and troubleshooting

### 8.1 Read-only commands and semantics

| Command (D unless executed below) | Purpose and boundary |
|---|---|
| `dpkg-query -W -f='${Package}\t${Version}\n' bash` | Recorded installed version; not repository availability |
| `apt-cache policy bash` | Existing cached candidate, version table and priorities; may generate local cache unless configured otherwise |
| `apt-cache madison bash` | Versions visible through cached metadata |
| `apt-mark showhold` | Recorded holds; read-only query, output may reveal internal package names |
| `dpkg --compare-versions A lt B` | Debian comparison predicate; replace placeholders with valid literal versions; false is status 1 |
| `gpgv --keyring APPROVED_KEYRING SIGNATURE DATA` | Detached signature verification template; correct approved keyring, message and expected signer required; no default trust assumption |
| `rpmkeys --checksig APPROVED_RPM` | Inspect approved RPM file; interpret key and verification policy; only matching guest |
| `dnf -C repolist` | DNF4 cache-only repository awareness; not proof of no writes |

Do not pipe untrusted text into a shell, use broad recursive configuration dumps, or treat a human-readable result as a stable automation API. Use C locale for the supplied experiment; installed versions may change labels and behavior. Capture stdout/stderr and status separately. `apt-get` documents status 100 for errors; comparison predicates and `gpgv` use their own contracts. Do not generalize numeric statuses across tools. A successful query might return no matching package, stale metadata or an incomplete view. Check the semantic result, not status alone.

### 8.2 Troubleshooting map

| Symptom | Evidence and possible cause | Safe decision |
|---|---|---|
| `NO_PUBKEY` / signer unavailable | Scope missing/incorrect, rotation, wrong repository | Stop acquisition; verify full fingerprint independently, consult provider and owner |
| Bad signature / hash mismatch | Changed artifact, stale inconsistent mirror, corruption, wrong input | Reject; preserve redacted diagnostic; verify trusted source and metadata |
| Expired release / future date | Stale snapshot, clock mismatch, expired validity | Check clock and provider metadata; do not disable time checks |
| Release information changed | Suite alias moved, provider release change | Review and authorize intended release migration, not automatic acceptance |
| Candidate `(none)` | No metadata, missing architecture/component, excluded by pin | Inspect approved source/priority/architecture; no arbitrary repositories |
| Unexpected older candidate | High priority old version, hold or unsupported release | Review effective priorities and actual installed state; avoid downgrade |
| Update visible but not selected | Hold, pin, phased rollout, dependency constraint, repo policy | Check candidate vs proposed transaction, advisory and expiry of exception |
| TLS failure | Clock, certificate, DNS/proxy, wrong host | Verify authorized endpoint/cert/time; never bypass TLS |
| Version seems old but scanner flags it | Backported fix or real exposure | Compare exact distro version with official advisory, not upstream string alone |

### 8.3 Change proposal (not a live recipe)

1. Establish owner, approved environment, purpose, supported release, architecture, existing configuration and current package inventory. Capture only redacted records. Preview [Lesson 38 — backup and restore](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md): independently recoverable configuration and data, tested restore, appropriate snapshot, console access and rollback trigger. Full lesson remains downstream.
2. Obtain independently verified provider instructions and fingerprint; inspect proposed repository and key scope, permissions, lifetime and dependency/name overlap. Retain existing working trust controls. Plan narrow preference/lock and review expiry if necessary.
3. In the authorized disposable guest only, apply owner-approved repository configuration and public key through supported mechanisms; review exact diff and preserve previous configuration. Refresh metadata after network/cache approval; stop on signature, identity or freshness errors. Do not mix unrelated distro releases. Review actual candidate and proposed transaction without executing it.
4. Verify expected repo identity and fixed version, scope, signature policy and package dependency plan. If any mismatch occurs, stop, restore approved prior configuration and validate it. Repository config restore does not automatically undo package installation. Actual patching belongs to Lesson 40 with service/backup prerequisites.
5. Record final decision, actor, versions, evidence, change owner, expiry and unresolved risks. Never approve on signature alone.

## 9. Guided bounded practical investigation (R/F)

### 9.1 Objectives and predictions

Predict the six candidate outcomes before execution: equal priorities; version 2.0 pinned to 100; version 2.0 pinned negative; installed 2.0 and version 1.0 pinned to 999, 1000 and 1001. Predict what happens if a signed synthetic Release changes one line and if an index/payload differs from its expected digest. Record your own predicted and observed evidence. The APT test creates deliberately handcrafted **cache-only metadata**, not a real package repository, no actual `.deb` exists. It never calls `apt update`, `apt-get install`, or downloads anything; the reserved `.invalid` name is not an approved source. Cache parsing does not authenticate metadata; do not copy these fixture files into real cache. The separate GnuPG model genuinely signs and verifies small synthetic bytes but does not generate APT-compliant signed repository metadata or exercise APT's authentication pipeline. The examples are deliberately decoupled to demonstrate the separate selection and trust gates.

Before running, review the complete code. It creates a unique private workspace, uses existing authorized local `bash` policy and counts holds, scopes all synthetic paths with `APT_CONFIG`, runs only `apt-cache policy` against the handcrafted index, and generates a disposable signing key in an owned private temporary directory. No real key import or repository configuration edit occurs. Run the entire Bash block as one unit, from a normal user's trusted Linux environment. Do not run individual lines after an interruption. If an unexpected error occurs, record the printed path/identity, stop the associated private agent only if you can identify its exact private home, verify ownership/identity and inspect exact names before cleaning up. Never recursively delete a user-supplied path; the helper's temporary directory cleanup is restricted to its own newly created subtree. Cleanup removes files, not a guarantee of secure erasure; never place real key material there. If `gpg` is unavailable, skip execution, work from the paper cases and mark signature demonstration pending; do not install it on the host. Different APT versions may yield a different candidate boundary: record the result, consult installed docs, stop instead of modifying the system to match.

### 9.2 Exact guided laboratory

```bash
(
set -euo pipefail
export LC_ALL=C
umask 077
fail(){ printf 'STOP: %s\n' "$*" >&2; exit 1; }
[[ $(id -u) != 0 ]] || fail 'ordinary user required'
awk '/^Cap(Eff|Prm):/ {n++; if ($2 !~ /^0+$/) bad=1} END {exit !(n==2 && !bad)}' /proc/self/status || fail 'capabilities present or unknown'
for tool in apt-cache dpkg dpkg-query apt-mark sha256sum stat mktemp timeout awk df gpg gpgv gpgconf; do
  command -v "$tool" >/dev/null || fail "missing $tool; use manual model, record pending"
done
[[ -x /usr/bin/python3 && $(dpkg --print-architecture) == amd64 ]] || fail 'this fixture needs system Python and amd64 Debian/Ubuntu'
[[ -r /var/lib/dpkg/status && ! -L /var/lib/dpkg/status ]] || fail 'status database not admitted'
home=$(cd -- "$HOME" && pwd -P)
[[ $home == /home/* && $home =~ ^[a-zA-Z0-9/_-]+$ && $(stat -c %u "$home") == $(id -u) ]] || fail 'choose a normal, private Linux home with a simple path'
cd -- "$home"
space=$(df -Pk . | awk 'END{print $4}')
inodes=$(df -Pi . | awk 'END{print $4}')
[[ $space =~ ^[0-9]+$ && $inodes =~ ^[0-9]+$ ]] || fail 'unknown capacity'
(( space >= 32768 && inodes >= 100 )) || fail 'insufficient capacity'
# Bound individual file writes and process address space; not an aggregate sandbox.
ulimit -f 4096
ulimit -v 524288
before=$(sha256sum /var/lib/dpkg/status)
lab=$(mktemp -d -- "$home/lesson26.XXXXXXXX")
chmod 00700 -- "$lab"
identity=$(stat -c '%d:%i:%u:%a' -- "$lab")
[[ ! -L $lab && $(stat -c %a "$lab") == 700 ]] || fail 'workspace admission'
printf 'Recovery workspace: %s identity %s\n' "$lab" "$identity"
cd -- "$lab"
run(){ timeout 20s "$@"; }
run apt-cache --version | sed -n '1p'
run gpg --version | sed -n '1p'
printf 'CP1 PASS: admission\n'
# Live query of existing authorized local metadata only; no refresh.
run apt-cache -o Dir::Cache::pkgcache= -o Dir::Cache::srcpkgcache= policy bash
run dpkg-query -W -f='${Package}\t${Version}\t${db:Status-Status}\n' bash
# Count holds without disclosing unrelated package names; query only.
run apt-mark showhold | awk 'END {print "Recorded holds:", NR}'
printf 'CP2 PASS: existing cached metadata and hold count\n'
mkdir -- empty lists cache
: > empty.conf
: > status
: > preferences
# Reserved non-resolving name; ONLY apt-cache policy reads handcrafted cached records.
cat > sources.list <<'SRC'
deb https://repo.example.invalid/debian stable main
SRC
cat > apt.conf <<CONF
Dir::Etc::parts "$lab/empty";
Dir::Etc::main "$lab/empty.conf";
Dir::Etc::sourcelist "$lab/sources.list";
Dir::Etc::sourceparts "$lab/empty";
Dir::Etc::preferences "$lab/preferences";
Dir::Etc::preferencesparts "$lab/empty";
Dir::State::status "$lab/status";
Dir::State::lists "$lab/lists";
Dir::State::extended_states "$lab/extended_states";
Dir::Cache "$lab/cache";
Dir::Cache::pkgcache "";
Dir::Cache::srcpkgcache "";
CONF
index=lists/repo.example.invalid_debian_dists_stable_main_binary-amd64_Packages
cat > "$index" <<'PKG'
Package: lesson26-demo
Version: 1.0
Architecture: amd64
Maintainer: Lab <lab@example.invalid>
Description: Synthetic metadata only
Filename: pool/demo1.deb
Size: 100
SHA256: aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa

Package: lesson26-demo
Version: 2.0
Architecture: amd64
Maintainer: Lab <lab@example.invalid>
Description: Synthetic metadata only
Filename: pool/demo2.deb
Size: 100
SHA256: bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
PKG
baseline=$(sha256sum "$index" apt.conf sources.list)
policy(){ run env APT_CONFIG="$lab/apt.conf" apt-cache policy lesson26-demo; }
check_candidate(){
  local result got
  result=$(policy)
  got=$(awk '$1=="Candidate:"{print $2}' <<<"$result")
  printf '%s\n%s\n' "$1" "$result"
  [[ $got == "$2" ]] || fail "candidate $got differs from prediction $2"
}
pin(){ printf 'Package: lesson26-demo\nPin: version %s\nPin-Priority: %s\n' "$1" "$2" > preferences; }
check_candidate 'equal default priorities' 2.0
printf 'CP3 PASS: synthetic metadata parsed; equal priority selects newer\n'
pin 2.0 100
check_candidate 'newer version pinned at 100, older at 500' 1.0
pin 2.0 -1
check_candidate 'newer version excluded by negative pin' 1.0
printf 'CP4 PASS: two candidate policy cases\n'
cat > status <<'STATE'
Package: lesson26-demo
Status: install ok installed
Architecture: amd64
Version: 2.0
Maintainer: Lab <lab@example.invalid>
Description: Synthetic installed state
STATE
state_hash=$(sha256sum status)
for priority in 999 1000 1001; do
  pin 1.0 "$priority"
  if [[ $priority == 999 ]]; then predicted=2.0; else predicted=1.0; fi
  check_candidate "installed 2.0, older priority $priority" "$predicted"
done
[[ $(sha256sum status) == "$state_hash" ]] || fail 'synthetic installed state changed'
[[ $(sha256sum "$index" apt.conf sources.list) == "$baseline" ]] || fail 'baseline changed'
printf 'CP5 PASS: downgrade candidate boundary, no package transaction\n'
# This separate model uses a newly generated short-lived key, not the APT trust store.
# The temporary GnuPG homes and signing secret must never be reused outside this lab.
timeout 90s /usr/bin/python3 -I - "$lab" <<'PY'
import hashlib, os, pathlib, subprocess, sys, tempfile

def require(ok, message):
    if not ok:
        raise RuntimeError(message)

def run(args, success=True):
    result = subprocess.run(args, stdin=subprocess.DEVNULL, capture_output=True, timeout=20)
    require((result.returncode == 0) == success,
            f'{args[0]} unexpected status {result.returncode}: {result.stderr.decode(errors="replace")}')
    return result

root = pathlib.Path(sys.argv[1])
require(os.geteuid() != 0 and root.is_dir() and not root.is_symlink(), 'unsafe root')
sha = lambda data: hashlib.sha256(data).hexdigest()
# TemporaryDirectory owns the new private subtree and cleans generated files.
with tempfile.TemporaryDirectory(prefix='signature-', dir=root) as work:
    p = pathlib.Path(work)
    sign = p / 'sign'; verify = p / 'verify'
    for directory in (sign, verify):
        directory.mkdir(mode=0o700); directory.chmod(0o700)
    g = ['gpg', '--no-options', '--homedir', str(sign), '--batch', '--no-tty']
    try:
        run(g + ['--pinentry-mode', 'loopback', '--passphrase', '', '--quick-gen-key',
                 'Lesson 26 disposable key <lesson26@example.invalid>', 'ed25519', 'sign', '1d'])
        lines = run(g + ['--with-colons', '--list-keys']).stdout.decode().splitlines()
        fingerprints = [x.split(':')[9] for x in lines if x.startswith('fpr:')]
        require(len(fingerprints) == 1, 'unexpected key inventory')
        fpr = fingerprints[0]
        public = p / 'public.gpg'; public.write_bytes(run(g + ['--export', fpr]).stdout)
        payload = b'lesson26 payload\n'
        index = f'SHA256: {sha(payload)}\nSize: {len(payload)}\n'.encode()
        release = f'SHA256:\n {sha(index)} {len(index)} Packages\n'.encode()
        (p / 'payload').write_bytes(payload); (p / 'Packages').write_bytes(index)
        (p / 'Release').write_bytes(release)
        sig = p / 'Release.sig'
        run(g + ['--local-user', fpr, '--pinentry-mode', 'loopback', '--passphrase', '',
                 '--output', str(sig), '--detach-sign', str(p / 'Release')])
        v = ['gpgv', '--homedir', str(verify), '--keyring', str(public), '--status-fd', '1', str(sig)]
        result = run(v + [str(p / 'Release')])
        require(f'[GNUPG:] VALIDSIG {fpr} ' in result.stdout.decode(), 'unexpected signer')
        (p / 'modified').write_bytes(release + b'Changed\n')
        bad = run(v + [str(p / 'modified')], success=False)
        require('[GNUPG:] BADSIG ' in bad.stdout.decode(), 'expected signature mismatch not shown')
        print(f'Original Release signature: {result.returncode}; changed Release: {bad.returncode}')
        print('CP6 PASS: real detached signature and changed-message rejection')
        fields = release.decode().splitlines()[1].split()
        expected_idx, idx_size, idx_name = fields
        require(idx_name == 'Packages' and int(idx_size) == len(index), 'index scope/size')
        require(sha((p / 'Packages').read_bytes()) == expected_idx, 'index hash mismatch')
        expected_payload = index.decode().splitlines()[0].split()[1]
        expected_size = int(index.decode().splitlines()[1].split()[1])
        require(len(payload) == expected_size and sha((p / 'payload').read_bytes()) == expected_payload, 'payload mismatch')
        require(sha(index + b' ') != expected_idx and sha(payload + b' ') != expected_payload, 'changed digest not detected')
        print(f'Payload {len(payload)} B; index {len(index)} B; changed index and payload rejected')
        print('CP7 PASS: independent hash-chain verification model')
    finally:
        # Stop only the agent belonging to the private synthetic key home.
        run(['gpgconf', '--homedir', str(sign), '--kill', 'gpg-agent'])
PY
[[ $(sha256sum /var/lib/dpkg/status) == "$before" ]] || fail 'live status changed; possible concurrent activity'
[[ ! -L $lab && $(stat -c '%d:%i:%u:%a' -- "$lab") == "$identity" ]] || fail 'workspace identity changed'
rm -- sources.list apt.conf empty.conf preferences status "$index"
rmdir -- empty lists cache
cd -- "$home"
rmdir -- "$lab"
[[ ! -e $lab && ! -L $lab ]] || fail 'workspace remains'
printf 'CP8 PASS: live status digest unchanged; cleanup verified\n'
)
```

### 9.3 Evidence and interpretation

| Checkpoint | Required observation | Author E example (non-root, Debian 13.3, APT 3.0.3, GnuPG 2.4.7) |
|---|---|---|
| CP1 | Safe identity, capability and space admission | Passed; private mode 0700 |
| CP2 | Actual cached installed/candidate version, hold count | bash `5.2.37-2+b7` both, local status priority 100, recorded holds 0; no refresh |
| CP3 | Equal priority candidate | 2.0, both 500 |
| CP4 | Lower priority and negative pin | 1.0 at 500 beats 2.0 at 100; negative excludes 2.0 |
| CP5 | Installed 2.0 and older priority 999 / 1000 / 1001 | Candidates 2.0 / 1.0 / 1.0; status unchanged |
| CP6 | Detached signature original vs changed Release | 0 vs 1; expected full fingerprint and bad-signature status verified |
| CP7 | Authenticated hash chain model | 17-byte payload; 82-byte index; original hashes matched; changes rejected |
| CP8 | Baseline and cleanup | Live status digest unchanged, fixture absent |

The temporary key is randomly generated; its fingerprint is different on every run. APT reads the handwritten index without verifying a signature because this is a local policy query, not a repository refresh. This is not a signature-verification bypass: do not install from the fixture. The private signature model actually verifies signed bytes, not a full package format; the exact GnuPG output may differ between versions. Verification under the disposable public key represents trust inside this lab only. `gpgv` is given its private verification home and exact exported keyring. No claims about real vendor keys, expiry or revocation verification follow from this example.

**After the lab:** distinguish observed behavior from theoretical policy. Why did 1000 select 1.0? Did it execute a downgrade? Which step established identity of the synthetic signing key and why would a real publisher need independent identity evidence? Why is a matching package digest unhelpful if the index itself fails authentication? Did unchanged dpkg status prove that every system file remained unchanged? It did not: the lab measures specific state and uses bounded operations, not syscall-level auditing.

## 10. Supervised guest investigation and engineering applications (V/P)

### 10.1 Guest procedure and acceptance gates

No guest is assumed available. The procedures below are review gates, not authorization to edit the host. Use a supported disposable Ubuntu/Debian or Fedora/RHEL-family image (no physical disks/host shares, no live credentials), with console access, approved network and test repos, independently restorable backup, snapshot and separate permission for state-changing actions. Refer to [Lab 05 — package installation and repository inspection](../Labs/05-package-installation-and-repository-inspection.md) and [Lesson 40](40-os-patching-service-restart-and-rollback-planning.md). No actual patch is required in this lesson. If unable to meet a gate, mark P.

| Gate | Activity and evidence | Stop condition |
|---|---|---|
| V1 | Identify OS/release, architecture, manager version, owner and restore point; document relevant local policy | Unsupported guest, ambiguous identity or no recovery path |
| V2 | Inspect one approved redacted source record and key scope; compare full fingerprint to independent official channel | Unknown key or source, credentials visible |
| V3 | Document current installed/candidate package and hold/lock; inspect effective priority and provenance | Unexpected source, duplicate package or unclear implementation |
| V4 | If configuration change required, prepare exact approved diff in guest and preserve previous record; check syntax with applicable tools/manual | Trust weakening, broad unreviewed change or no rollback |
| V5 | Separately authorize refresh of approved repository in guest; review signature/freshness and diagnostic output; reject unexpected key import | Any signature, release identity or metadata validity failure |
| V6 | Compare a fixed version from official advisory and resulting candidate; plan transaction only, no acceptance yet | Downgrade, blocked fix, unexpected removals or dependency changes |
| V7 | Restore original configuration if changed as planned and revalidate approved metadata/candidates; document evidence | Restoration mismatch or residual trust expansion |
| V8 | Review evidence with owner; verify unchanged installed packages for this inspection-only scope; identify next patch gate | Missing evidence or change outside scope |

RPM comparison: use release-specific cached repo list, inspect approved policy (`gpgcheck`/`pkg_gpgcheck`, `repo_gpgcheck`, `localpkg_gpgcheck`, priority, enabled, key identity), compare installed RPM with candidate and versionlock where supported; verify an approved pre-existing RPM only with authorized keys, stop on missing keys. Do not use key-import or signature bypass options. DNF queries may touch caches/plugins; approval applies. If no matching guest/tool, complete concept mapping instead and keep E checks pending.

### 10.2 Industry cases

| Case | Engineering approach | Acceptance evidence |
|---|---|---|
| GPU inference fleet and ABI-sensitive dependencies | Limit sources, pin narrowly only with owner/expiry, validate security fixes against driver/runtime compatibility and representative workload | Exact distro version, allowed provenance, reviewed transaction, staged test and rollback |
| CI runner/base image | Rebuild from approved supported snapshot, validate signed indexes, record artifact digests and build identity; refresh controlled snapshots | Reproducible input inventory, signed source validation, vulnerability and functional checks |
| Data-processing worker cluster | Use approved mirror/cache to reduce repeated download bandwidth without weakening verification; monitor stale metadata | Signed release validity, digest match, cache-hit evidence, worker coverage |
| Enterprise AI service dependency incident | Freeze affected acquisition, trace source/key, compare actual package inventory and provider advisory, plan compatible fixed version | Incident record, containment, trusted replacement, staged service recovery |

Scope boundary: language package registries, SBOM/attestation formats, image signing, infrastructure-as-code and advanced supply-chain controls belong to later software/DevOps/MLOps stages. Here recognize their role and do not attempt to replace the OS package manager with Python or container tools.

## 11. Independent exercises (no complete solutions)

Complete without copying the guided answers. Use paper or approved private synthetic data only unless the matching V gate is separately authorized. For each exercise submit a prediction, evidence class, result, interpretation, stop condition and any limitation.

| ID | Task | Acceptance evidence |
|---|---|---|
| E1 | Draw a repository client/publisher diagram and locate all trust boundaries. | Correct roles, distinction of cache/installed state, no assumed trust |
| E2 | Describe what authenticates an index versus a package in Debian, and contrast RPM signature verification. | Ordered verification gates and exact authority |
| E3 | Design an illustrative `.sources` stanza for a hypothetical approved repo with a scoped key; do not activate it. | Correct fields, key format/permissions, release and architecture |
| E4 | Explain independent verification of a full signing fingerprint and key rotation. | Distinguish key identity, authorization, expiry and compromised key response |
| E5 | Calculate candidates for 3 versions with priorities 500, 700, 700 and no installed version; state assumptions. | Priority and version comparison with reasoning |
| E6 | Predict policy for a different installed version and older versions at 999, 1000 and 1001; if admitted, adapt only private synthetic cache. | Evidence/observations separate from actual package actions |
| E7 | Produce a remediation plan when a hold and narrow pin block a security-fixed package. | Identify both restrictions, advisory and safe review sequence |
| E8 | Diagnose a stale but validly signed metadata snapshot. | Distinguish authenticity, freshness and compatibility; no disabled checks |
| E9 | Map APT source and package checks to DNF4/DNF5 and a second distro. | Accurate setting/priority distinctions, relevant limitations |
| E10 | Assess a third-party installer script suggested by an AI assistant. | Confirm source, support, package naming and alternatives; no execution |
| E11 | Compute transfer, cache savings and verified fleet coverage for new instructor-provided numbers. | Units, assumptions, correct denominator, unknown status separate |
| E12 | Draft an incident plan for a compromised signing key and potentially acquired packages. | Containment, independent replacement trust, provenance review, no blind import |
| E13 | Write a go/no-go repository admission memo for an inference server with a pending GPU runtime security fix. | Source, scope, security advisory, compatibility, expiry, recovery, owner and evidence |

## 12. Evidence, mastery verification and handoff

### 12.1 Evidence record template

```text
Lesson 26 | learner | date/time | authorized environment identifier
OS/release/architecture | manager + GnuPG versions | ordinary UID/capabilities
Scope and consent | snapshot/restore evidence for V activities
Redacted source/suite/component/arch | trusted fingerprint verification channel
Expected candidate/priority/installed version | observed candidate | command/status
Signature test (private key only): expected signer match, original and modified status
Hash-chain checks: expected vs observed length and digest | mismatch decision
Live vs synthetic vs illustrative vs pending evidence labels
Before/after selected state hashes | cleanup/absence | errors and corrections
Policy exception owner, expiry, advisory and support compatibility
Independent exercises | explanation without notes | remaining practical gaps
```

Do not record secret key material, credential-bearing URIs or full internal configuration. Report unknown observations explicitly. A successful synthetic test is not proof of real repository validation, actual patch deployment or secure key lifecycle. Never mark live competency achieved without evidence from the admitted matching environment.

### 12.2 Proposed rubric (20 points)

| Criterion | Points | Demonstration |
|---|---:|---|
| Repository architecture and metadata | 3 | Diagram, installed/cache/candidate distinction |
| Signature and trust-chain reasoning | 4 | Verify authority, signature, index and package; limits |
| Candidate policy and locks | 4 | Independently solve cases and downgrade threshold, review actual policy |
| Safety, support and security judgement | 4 | Appropriate stop/remediation, no bypass, expiry and backup |
| Practical evidence and cleanup | 3 | Actual bounded execution, independent verification, valid status evidence |
| Independent engineering memo | 2 | Measurable compatibility and approval criteria |

Proposed concept/bounded-practice threshold: 16/20 with no critical safety or evidence-integrity failure. This is a lesson design choice, not the final module mastery policy. Critical failure includes weakening signature checks, unauthorized changes, exposing credentials, using real keys in fixture, reporting simulation as live package execution or ignoring authentication failure. If guest checks are pending, record that separately even if the concept rubric passes. Reattempt missed independent tasks after remediation; do not read full solutions first.

### 12.3 Recall without notes

Explain in your own words: signed repository versus signed package; public key versus private signing key; fingerprint and trust bootstrap; metadata expiry and time; installed/candidate/transaction distinction; difference between pin, hold and versionlock; why a signed old version may be unsafe; why fixing a pin is not patching. Recreate the trust-chain diagram and explain each failure boundary. Defend a decision to reject an apparently successful transaction if provenance or required coverage is uncertain.

### 12.4 Next dependencies

- [Lesson 40 — OS patching, service restart and rollback planning](40-os-patching-service-restart-and-rollback-planning.md): apply this trust and version policy to patch planning. Read service lessons 27–30 and backup Lesson 38 before live patch execution, as the roadmap requires.
- [Lesson 27 — systemd service units](../SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md): service state versus functional health.
- [Lab 05 — package installation and repository inspection](../Labs/05-package-installation-and-repository-inspection.md): authorized guest evidence.
- [Module mastery assessment](../mastery-assessment.md): cumulative independent assessment; [command reference](../command-cheat-sheet.md) for revision.

Later files are curriculum navigation targets, not a claim that they already exist. Stop after the lesson and assessment; do not proceed to live patching without the separate prerequisites and authorization.
