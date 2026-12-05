# 24 — apt, apt-cache, dpkg and Debian package management

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC05-Package-Management-and-OS-Patching/`  
**Original lesson:** 24 · **Scheduled file:** 24/70  
**Suggested study time:** 3–4 active hours (proposed), excluding guest setup and remediation.  
**Scope:** foundational Debian-family OS package administration; not building production packages, operating a repository, automating fleet upgrades, or managing an AI framework's Python environment.

## 1. Purpose and learning outcomes

Imagine preparing a Linux worker for a data pipeline. The worker needs an approved command-line utility and its runtime libraries. Manually downloading an executable and copying it to `/usr/bin` might appear to work today, but who tracks its version, dependencies, security maintenance and ownership of files? How will the next operator reproduce that environment or diagnose an interrupted update? A package manager coordinates these concerns; it is not just a downloader.

This lesson answers how Debian-based operating systems represent, discover, select, install, configure and inventory software. Learn to inspect current state, reason about a proposed change and verify results before considering a real transaction. A plan is not an installation; an installed package is not proof of a healthy program; a trusted source is not proof of bug-free code.

By the end you should independently be able to:

- Explain the distinction between a binary `.deb`, a repository, an index, a local package database, a selected candidate and a configured program.
- Trace an APT request through policy, dependency resolution, acquisition, `dpkg` unpacking, configuration, triggers and independent health checks.
- Interpret Debian package names, architecture, version, dependencies, conffiles and package states.
- Use `apt` interactively for discovery, `apt-cache` for cached information, `apt-get` for documented operation interfaces and simulation, `dpkg-query` for installed inventory, and `dpkg-deb` for container inspection.
- Distinguish metadata refresh, package installation, upgrading, removal, purging, autoremove and cache cleanup; identify their different state and risk boundaries.
- Predict and inspect a dependency plan, including an unsatisfiable example; do not silently approve a removal or unexpected upgrade.
- Read exit statuses and diagnostics in context and avoid treating a successful query as a successful install.
- Explain basic repository trust, confirm expected provenance and avoid bypassing security controls.
- Prepare a supervised guest installation plan, verify installed and functional state independently, and identify rollback and escalation requirements.

Completion of theory or simulation does not grant authorization to administer the primary OS or constitute the live installation mastery gate.

## 2. Prerequisites, progression and safe admission

| Prerequisite | Reuse, not re-teach |
|---|---|
| Stage 0 OS, programs/runtime, storage, networking, security and virtualization foundations | Distinguish executable, libraries, disk, process, client/server and host/guest boundaries |
| Stage 1 overview and Module 01 | Bash, quoting, redirection, command lookup, exit status, safe conditional execution and lab admission |
| [Lesson 01 — filesystem hierarchy](../SC01-Filesystem-Architecture-and-File-Search/01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md) | `/etc`, `/usr`, `/var`, package-owned files and mutable state |
| [Lesson 10 — privilege management](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Real administrative authorization and least privilege |
| [Lesson 13 — capacity](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md) | Available blocks, inodes, filesystem scope and temporary capacity |
| [Lesson 18 — durability](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md) | Persistent changes and limits of successful write/exit |
| [Lesson 19 — tar](../SC04-Archives-Compression-and-Integrity-Verification/19-tar-archive-creation-listing-and-safe-extraction.md) | Archive member structure and metadata |
| [Lesson 22 — checksums](../SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md) | Trusted reference, content integrity and signature distinction |
| [Lesson 23 — comparisons](../SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md) | Exact comparison, change evidence and metadata limits |

**Learning sequence:** Read §§3–7, predict the example transaction and versions before consulting local manuals, read §8's stop conditions, perform §9's bounded experiment, explain §10's guest plan without executing it prematurely, then complete §§11–12 independently. Retrieve the original upstream safety and mastery records when available. If a prerequisite is weak, revise it before using an administrator account.

**Evidence legend:** D = documented behavior; I = illustrative model, command template or expected result; S = deliberately synthetic scenario; E = actual observed execution in an identified environment; P = pending live verification. A learner must record their own E evidence rather than copying the author's example. A synthetic package database is never evidence of an actual package installation.

**Safety classes:** R = bounded read-only inspection; F = changes only to new private synthetic fixtures; V = authorized disposable guest changes; H = high-impact/unapproved operations excluded. §9 uses R/F only, including non-root simulations. §10 is V and is conditional on subsequent lessons and actual admission. No production, primary workstation, WSL distribution holding real work, shared server, course container or cloud worker package changes are authorized by this lesson. Never use `sudo` to force an R/F checkpoint to pass. Do not install missing tools just to complete the script on your real system.

Admission for §9: a trusted Debian-family GNU/Linux environment with Bash, APT, dpkg, GNU Coreutils and `ar` (binutils) already available, verified normal user and no effective/permitted capabilities; an independently authorized local learner-owned home with simple pathname, private fixture, no conflicting writers or unusual ACLs; stable package database, approved inspection of `bash` and ordinary APT configuration without untrusted hooks or plugins. No network access or downloads are needed. The workspace is not isolation from other processes under your UID or administrators. The script checks 32 MiB free and 100 free inodes, limits individual output files (2 MiB under ordinary Bash units), process virtual memory (512 MiB), and individual command duration (20 s); these are not aggregate quotas or a hostile-input sandbox. If the cache, local executable or utility options are unavailable, record P, use the supplied synthetic case and ask an instructor for an admitted guest. Do not change existing home permissions, trust settings or APT sources to remediate an unavailable lab.

## 3. Package-management architecture

### 3.1 What is a package?

A software package is a managed distribution unit with identity, version, architecture, data and package-manager metadata. A Debian binary package may contain an executable, libraries, documentation, configuration, service definitions, or only dependency metadata (a metapackage). One upstream project may produce several binary packages: a runtime, development headers and separate documentation, for example. The package name may differ from the executable name. Architecture `all` is intended for architecture-independent contents; `amd64`, `arm64` and other values identify Debian architectures, not interchangeable CPU binaries. A package existing for one release or architecture does not guarantee availability for another.

A source package contains materials used to produce binary packages; its format and lifecycle are distinct. APT's binary package installation does not compile source packages by default. Language packages (Python wheels, pip, Conda) and container images manage other layers and do not automatically satisfy Debian package-manager dependencies. Keep OS libraries under the distribution manager, and application dependencies in appropriately isolated application environments; later Python and deployment roadmaps own those details.

### 3.2 Two different views of software state

```text
  distribution repository                  local machine
  -----------------------                 -----------------------
  signed release metadata --- refresh --> downloaded index files
  package index records                    + installed db records
  binary package files                     + APT selection policy
                                                   |
                                            candidate + resolver
                                                   |
                                         reviewed acquisition plan
                                                   |
                                    APT fetch/verify (when approved)
                                                   |
                                 dpkg unpack / configure / triggers
                                                   |
                               files + installed package database
                                                   |
                                 independent executable/health test
```

The repository index is a catalog, not the installed software itself. `apt-cache` reads the information available locally; it can work when disconnected, but the answer may be stale, incomplete or derived only from the installed database. `dpkg` is the local low-level package manager. It unpacks binary packages, maintains package ownership/state, runs relevant scripts and checks declared dependencies during operations. It does not normally select and retrieve missing dependencies from remote repositories. APT is the higher-level manager that selects versions, resolves dependency constraints, acquires packages and coordinates `dpkg`. `apt`, `apt-get` and `apt-cache` share APT infrastructure but have different interface and operation purposes.

### 3.3 The data stores (common Debian defaults; not universal)

| Location | Typical role | Interpretation / safety |
|---|---|---|
| `/etc/apt/sources.list`, `/etc/apt/sources.list.d/` | Configured repositories, `.list` or deb822 `.sources` entries | Source intent, not necessarily reachable or trusted at this moment; redact private endpoints |
| `/etc/apt/apt.conf.d/` and applicable configuration | APT settings, hooks, behavior | Do not run unknown hooks; config overrides alter interpretation |
| `/etc/apt/preferences`, `/etc/apt/preferences.d/` | Candidate priority rules | Lesson 26 owns details |
| `/var/lib/apt/lists/` | Downloaded repository indexes and associated metadata | Freshness matters; an empty directory can be normal in a slim image |
| `/var/cache/apt/archives/` | Downloaded binary package cache, where retained | Not installed file tree; cache may be cleared |
| `/var/lib/dpkg/status` | Local package status and metadata records | Critical state; never hand edit to make a query pass |
| `/var/lib/dpkg/info/` | Package-specific administrative metadata | Use documented queries, not ad hoc edits |
| `/var/lib/apt/extended_states` | APT additional state such as automatic-install flags | Distinct from dpkg's installed state |
| `/var/log/apt/`, `/var/log/dpkg.log` | Transaction history, where configured/retained | Local evidence, may contain sensitive data and may be absent or rotated |
| `/usr`, `/etc`, `/var` | Typical package data and configuration/runtime state | Not every file under them belongs to a package; application state may outlive package removal |

These paths are defaults and can differ in images, alternate roots and custom environments. Avoid reading or exporting complete configuration, installed inventories or logs when only one approved package is needed. A repository index record can have `Filename`, `Size`, `SHA256`, dependencies and version, while installed status metadata may lack download fields. A cached candidate from `/var/lib/dpkg/status` is not evidence of availability on a repository.

## 4. Debian binary package format and versions

### 4.1 `.deb` as an archive of archives

A modern Debian binary package uses an `ar` container. Its required members normally appear in this order:

```text
example.deb
  |-- debian-binary        format marker, normally "2.0\n"
  |-- control.tar.*        control information, optional scripts and metadata
  `-- data.tar.*           filesystem payload (relative paths, metadata)
```

The suffix of the tar member depends on the compression scheme; a package does not always use gzip. `control` contains package metadata. Optional control files may describe conffiles, checksums, triggers and maintainer scripts. `data.tar.*` carries objects to be unpacked relative to the target filesystem root; do not extract an unknown package into `/` or confuse file extraction with installation. Extra archive records or newer compression formats can require compatible tooling. The archive's internal checksums alone do not prove authenticity. Downloading a package, listing an archive, extracting it to a directory and registering it in the package database are separate operations.

For an already admitted, trusted package file in a private workspace, `dpkg-deb -I ./example.deb` inspects control information; `dpkg-deb -f ./example.deb Package Version Architecture` selects fields; `dpkg-deb -c ./example.deb` lists payload members. `ar t` lists the outer members. These are parse operations, not sandbox guarantees for unknown inputs. §9 creates the exact archives it inspects. `dpkg-deb -x` is extraction, not installation; it writes files to the chosen destination and is not used in this lesson. `dpkg -i` actually installs, invokes package lifecycle actions and must not be substituted for any inspection command.

### 4.2 Important control fields

| Field | Purpose | Example (I) |
|---|---|---|
| `Package` | Binary package identity | `lab-reader` |
| `Version` | Debian version | `2.1-3` |
| `Architecture` | Architecture compatibility | `amd64` or `all` |
| `Description` | Human description | Synthetic reader |
| `Maintainer` | Packaging contact metadata | Not proof of signer identity |
| `Depends` | Required relationships | `lab-lib (>= 1.2)` |
| `Pre-Depends` | Stronger ordering/availability requirements before unpack | Special cases; not interchangeable with ordinary Depends |
| `Recommends`, `Suggests` | Recommended and optional relationships | Extra integration or docs; APT commonly installs Recommends by default |
| `Conflicts`, `Breaks` | Incompatible coexistence or configuration relationships | Can alter resolver decisions |
| `Provides`, `Replaces` | Virtual capability and replacement semantics | A provider is not necessarily equivalent for all constraints |
| `Installed-Size` | Approximate installed footprint in KiB | Not exact live filesystem consumption |

`Depends` entries separated by commas are jointly required; alternatives separated by `|` can satisfy one requirement. Operators `<<`, `<=`, `=`, `>=`, `>>` compare Debian versions. Real package relationships also include architecture qualifiers and rules beyond this introductory model.

### 4.3 Version semantics and candidate selection

Debian versions generally have `[epoch:]upstream_version[-debian_revision]`. Omitted epoch is zero; revision describes packaging, not necessarily a new upstream feature. APT chooses a candidate using available metadata, release/priority policy, architecture and applicable constraints. It need not choose the numerically greatest available string. The installed version is local state, the candidate is the current policy preference, and the actually running process version is a separate observation. For pinned, held or broken packages, a candidate can differ from what a transaction can safely install. Do not infer that an old upstream version lacks security fixes: distribution maintainers may backport fixes while keeping the upstream version stable.

**Worked example 1 (I):** `1.10` sorts after `1.9` under Debian version rules, not ordinary character-string ordering. `2.0~rc1-1` sorts before `2.0-1`; tilde sorts before the end of a component. `1:1.0-1` sorts after `0:9.0-1` because the epoch takes precedence. `1.0-10` sorts after `1.0-2`. Use `dpkg --compare-versions V1 lt|le|eq|ne|ge|gt V2` with one actual operator, not lexical shell tests or floating-point conversion. Its status 0 means true, 1 means false; other errors are not false predicates. Five explicit tests appear in §9.

**Worked example 2 (I):** Assume installed `lab-reader 1.0-1`, a repository index listing `1.1-1`, and candidate `1.1-1` under an unchanged approved policy. An `apt update` refresh may make the candidate visible but leaves the installed version at `1.0-1`. A separate approved install/upgrade may change installed state, then a new process must be verified. The assumption that a candidate can be installed still requires the dependency solver and transaction review. Lesson 26 explains exact policy/pinning mechanics.

## 5. Discovery and installed inventory

### 5.1 Identify the environment first

Read `cat /etc/os-release` locally. Use `command -v apt apt-get apt-cache dpkg dpkg-query dpkg-deb` and the relevant `--version` output to identify implementation and release; `dpkg --print-architecture` reports native Debian architecture, while `uname -m` reports the running machine architecture naming convention. Do not choose an installation command just because a program is present on `PATH`. A Debian container on a non-Debian host is still a separate userland; it does not authorize host mutation. A minimal image may have no indexes, manpages or package archives.

### 5.2 Command selection and semantics

| Form (D; R unless otherwise stated) | Question answered | Caveat |
|---|---|---|
| `apt search PATTERN` | What matching package descriptions/names are known? | Local metadata, regex behavior; user interface |
| `apt show PACKAGE` | What package metadata is available? | May include multiple versions; not installed proof |
| `apt list --installed PACKAGE` | What does APT report installed? | Human-facing output; not stable parse contract |
| `apt-cache search --names-only '^bash$'` | Is a matching package name known? | Search result can derive from installed records |
| `apt-cache show bash` | What records are available for this package? | Can include installed-only and multiple versions |
| `apt-cache policy bash` | Installed, candidate and version-table priorities | Does not refresh indexes |
| `apt-cache depends bash` | What direct relationships are recorded? | Not the complete transaction; candidate and solver matter |
| `apt-cache rdepends bash` | What reverse dependency relationships are known? | Not a removal plan |
| `dpkg-query -W bash` | What version is recorded? | May include residual state; include status field |
| `dpkg-query -s bash` | What installed-database fields/status are recorded? | Not a repository record |
| `dpkg -l bash` | Compact status listing | Human view; pattern may match more than intended |
| `dpkg-query -L bash` | What paths are recorded for package? | Not a content verification or full runtime inventory |
| `dpkg-query -S /usr/bin/bash` | Which package records this path? | Exact recorded path matters; aliases and generated files may not be found |
| `dpkg --audit` | Report potentially incomplete/problem package state | Does not repair; review only authorized scope |
| `dpkg --verify PACKAGE` | Check stored verification metadata where supported | Limited checks; not a signature, full inventory or security scan |

Read-only here describes the intended operation, not a guarantee that every APT version/configuration writes nothing. APT cache generation can write cache files when permitted; the guided exercise disables persistent package caches and stays non-root. No refresh or package download is performed. Use an exact approved package name rather than an arbitrary regular expression supplied by an external source. Redact paths, versions, sources and inventories as required by organizational policy.

### 5.3 Interactive versus script interfaces

`apt` is designed for interactive use; its output and behavior can evolve. Prefer `apt-get` and `apt-cache` documented interfaces for shell automation, and explicit fields from `dpkg-query` for installed records. This does not mean every human-readable line of `apt-get` or `apt-cache` is a stable machine protocol. Use documented options, versioned tests, locale and a clear schema; do not scrape progress percentages or column alignment. In a script, single quotes preserve `${...}` for `dpkg-query` instead of expanding them in Bash:

```bash
LC_ALL=C dpkg-query -W -f='${binary:Package}\t${Version}\t${Architecture}\t${db:Status-Status}\n' bash
```

The final field is the recorded current package state, not the requested selection state. Status 0 means the query was performed; independently require `installed` when the policy expects a configured package. `binary:Package` can include an architecture suffix when applicable. The `-W` pattern list and `-f` output should be deliberately scoped; an all-package inventory is useful in an approved patch plan, not an invitation to share a real host's inventory publicly.

**Illustrative cache view (I):**

```text
lab-reader:
  Installed: 1.0-1
  Candidate: 1.1-1
  Version table:
     1.1-1 500
        500 APPROVED-REPO example/main amd64 Packages
 *** 1.0-1 100
        100 /var/lib/dpkg/status
```

The repository line and priorities are fictional; do not add a repository from this example. If installed and candidate are equal with only the status file present, the correct conclusion is “current local metadata offers no newer candidate,” not “fully up-to-date.” If candidate is `(none)`, investigate release, index freshness, architecture, name, preferences and connectivity with authorization. Do not substitute an unknown external download.

## 6. Package lifecycle, dependency resolution and configuration

### 6.1 Plan before making a change

A simplified dependency graph for a new application:

```text
       lab-app 1.0
        /       \
 lib-a >= 1.2   lib-b (>= 2) | lib-c
     |                    (choose a feasible provider)
 common-runtime
```

The resolver combines constraints with already installed versions, candidate policy, available packages, alternative providers, conflicts, holds, architecture and requested actions. It can return a plan of new installs, upgrades, removals and configurations, or fail because the constraints cannot be satisfied. This is not a simple recursive downloader and does not imply a particular solver algorithm. Solver implementations and output differ across releases. A plan can change after an index refresh or another transaction. Do not assume the lowest number of changed packages, the latest version or a dependency graph from `apt-cache depends` alone is the actual result.

**Worked example 3 (I):** `lab-app` requires `lib-a >= 1.2` AND (`lib-b >= 2.0` OR `lib-c`). Assume current `lib-a 1.0`, candidate `1.3`, `lib-c 1.0` already configured, and no conflicts. A feasible plan includes one new app and one library upgrade, with no need to install `lib-b`. If no compatible lib-a is known, this graph cannot be satisfied under the assumptions. This is a logical feasibility model, not a prediction that APT always makes that precise choice. §9 tests a simpler real APT resolver with two synthetic local packages and an empty synthetic status database.

### 6.2 Operation table — templates, not commands to execute on your real host

| Operation (D) | Scope | Meaning and risks |
|---|---|---|
| `apt update` | V: index refresh | Fetches current configured repository metadata, verifies applicable trust policy, updates local lists; does not itself install/upgrade packages; may run configured hooks |
| `apt-get -s install PACKAGE` | R: simulation | Plans a requested package action with current inputs; no actual dpkg transaction; locking disabled and non-root view may be incomplete |
| `apt install PACKAGE` | V | Selects package candidate and dependencies, may upgrade/remove others as required; can trigger configuration, service changes and prompts |
| `apt install PACKAGE=VERSION` | V | Requests a specific available version; may require compatible dependencies and approval, can be a downgrade |
| `apt install ./APPROVED.deb` | V | Installs local archive with dependency assistance; repository signature chain does not automatically authenticate this local file |
| `apt upgrade` | V | Upgrades installed packages where possible; can add dependencies but does not remove existing packages for upgrade |
| `apt-get upgrade` | V | Traditional form avoids both installing new packages and removing existing ones unless relevant option/policy changes behavior |
| `apt full-upgrade` / `apt-get dist-upgrade` | H for this lesson | Allows dependency-changing upgrade, potentially removing packages; not synonymous with release upgrade |
| `apt remove PACKAGE` | V | Remove package payload while normally retaining registered configuration (and possibly other state); dependencies may be affected |
| `apt purge PACKAGE` | V | Also remove registered configuration and run applicable purge actions; not universal data erasure |
| `apt autoremove` | V only after explicit review, otherwise H | Remove packages marked automatic no longer required by APT's dependency model; still may be needed operationally |
| `apt-get clean` | V | Clears retrieved package cache according to documented behavior; not uninstall and may affect rollback convenience |
| `dpkg -i ./APPROVED.deb` | V | Local unpack/configure operation; no automatic dependency acquisition; can leave incomplete states |
| `dpkg --unpack ./APPROVED.deb` | V | Unpacks without ordinary package configuration, still has scripts and side effects |
| `dpkg --configure PACKAGE` | V | Configure an unpacked package; may execute scripts and trigger processing |
| `dpkg --remove PACKAGE` / `dpkg --purge PACKAGE` | V | Low-level local removal/purge; does not replace dependency-plan review |

`PACKAGE` and `VERSION` are placeholders. Do not paste commands with invented package names, never use `-y`, `--force-*`, authentication bypass flags, or global upgrade commands to get past an exercise. Do not use `dpkg` directly to evade the APT plan. `apt-get -s` disables locking and is not a sandbox; it does not test maintainer scripts, network acquisition, signatures of artifacts it has not acquired, resource sufficiency or runtime outcomes. A non-root plan may differ from the authorized administrator's view; a new plan must be reviewed immediately before an approved guest transaction. Do not use `-qq` for hiding prompts; some forms imply automatic confirmation. Avoid chaining refresh with an install or upgrade using a blind shell sequence.

### 6.3 What actually happens during installation?

For a straightforward new binary package, the high-level sequence is validate/acquire through the authorized path, unpack control metadata, run applicable pre-installation script, unpack payload, configure (including conffile handling and post-installation script) and process triggers as appropriate. Upgrading may involve old and new versions' scripts and cleanup, with more complex error-unwind rules. Configuration scripts can create accounts, modify files, build caches, start/restart services and perform migrations under administrator authority. A trigger can defer work or request actions by another package. `debconf` may obtain configuration answers; automatic answers are not safe defaults for an unknown transaction. The detailed lifecycle is more complex than a single atomic transaction.

```text
  not-installed --> [unpack path] --> unpacked --> [configure] --> installed
                         |                    |                       |
                      failures            failures / triggers       remove
                         |                    |                       |
                    half-installed      half-configured,       config-files
                                        triggers-awaited/          |
                                        triggers-pending           purge
                                                                   |
                                                              not-installed
```

The arrows are conceptual, not a complete state-transition table. A package can be partially installed or pending triggers after failure. The same package can be marked for a selection operation different from its current actual state.

### 6.4 State, selection and error flags

`dpkg -l` combines desired selection, current status and error flag. For example, `ii ` generally means selected for install, installed and no indicated error; `rc ` means selected for removal and residual configuration. In a structured query use `db:Status-Want`, `db:Status-Status`, `db:Status-Eflag` or `db:Status-Abbrev` where supported. The raw `Status` control field stores three words such as `install ok installed` in selection / flag / state order. The display abbreviations are in a different order: want / state / error. A flag `ok` does not itself establish that the package is fully configured.

| Current status | Meaning |
|---|---|
| `not-installed` | No installed package state; database entry may be absent |
| `config-files` | Residual configuration or removal-script related state, not a configured installation |
| `half-installed` | Installation started but incomplete |
| `unpacked` | Payload unpacked; configuration not completed |
| `half-configured` | Configuration started but not completed |
| `triggers-awaited` / `triggers-pending` | Trigger work remains |
| `installed` | Recorded as unpacked and configured |

Selection states include install, hold, deinstall, purge and unknown. APT's automatic/manual flags concern dependency cleanup; they are not the same as dpkg's hold or actual package state. `apt-mark showmanual`, `showauto`, `showhold` can inspect applicable flags, but holding or marking packages changes policy and is deferred. Error flag `reinstreq` means a broken package requires reinstallation attention; never force removal as a routine fix. `dpkg-query -W` can report a recorded version even for `config-files`; test the state.

Conffiles are package-managed configuration files subject to special handling of administrator changes. During upgrades dpkg may preserve local edits or prompt for a choice; other configuration mechanisms exist. Do not indiscriminately replace local config, and record the exact decision. Removal normally preserves conffiles; purge may delete them. Files in user homes, application databases, external volumes and service side effects are not necessarily reversed by either operation. A reinstall is not a reset and a downgrade is not a verified rollback.

## 7. Engineering calculations and trustworthy installation

### 7.1 Size and capacity model

APT can report download volume and estimated additional disk use; these are different. A `.deb` is compressed, so its file size is not its installed footprint. Space is needed for indexes, package downloads, unpacking/old-new overlap, scripts, logs, service data and snapshots. The relevant locations may be on different filesystems. Use Lesson 13 to inspect actual availability and inode capacity; do not infer the amount from a single root `df` reading if `/var` and `/usr` differ.

**Worked example 4 (I):** App 8 MiB download / 22 MiB installed, library A 4 / 14, library B 2 / 9. Assuming none installed and no cached packages: total 14 MiB download, approximate installed 45 MiB. A teaching upper-budget model that keeps all archives, allows 12 MiB unpack overhead and 20 MiB safety margin on one filesystem gives `14+45+12+20 = 91 MiB`. This is not a guaranteed upper bound for real maintainer scripts or snapshots. If available space is only 80 MiB under that approved model, stop. Recalculate for real mount boundaries and inode counts.

**Worked example 5 (I):** At a sustained 4 MiB/s, transfer of 14 MiB takes `14/4 = 3.5 s` ideally, excluding DNS, TLS, index fetch, latency, verification, unpacking and configuration. Do not use it as a completion estimate. A fleet of 30 workers each separately pulling 14 MiB transfers 420 MiB of archive payload, before metadata and retransmissions. Approved caches or immutable images may reduce repeated acquisition; they also introduce maintenance and supply-chain requirements.

**Worked example 6 (I):** Baseline inventory has 120 installed packages. A simulated plan has 3 new installs, 2 upgrades and 1 removal. If all operations apply and no other changes occur, final count is `120+3-1=122`; upgrades replace versions rather than add one package each. The plan still needs authorization for the removal, no matter how small the net count. Multiarch identities, splits and state transitions require explicit counting rules. Do not use total count as a completeness or equivalence test.

### 7.2 Basic repository trust chain

```text
  independently trusted repository key / distribution policy
                         |
              signed Release / InRelease metadata
                         |
                verified hashes of index files
                         |
              expected hashes of package archives
                         |
                  verified downloaded bytes
                         |
             reviewed package identity and transaction
                         |
                  actual installation + smoke test
```

APT repository authentication normally anchors hashes in signed release metadata rather than requiring an individual signature on each `.deb`. Trust in the repository key, intended distribution/release, freshness and integrity of the chain matters. A locally supplied `.deb` needs separately established provenance and integrity. A matching SHA-256 from an untrusted website does not independently authenticate it. Signature success does not prove absence of vulnerabilities, malicious authorized uploads, dangerous lifecycle scripts or incorrect dependencies. HTTPS protects transport subject to its trust assumptions; it is not a replacement for repository authentication. Never disable verification or add an unapproved repository/key to satisfy a dependency. Lesson 26 owns scoped signing keys, signature checks and pinning; do not edit sources or keyrings here.

**Worked example 7 (I):** An approved manifest expects 4 named package artifacts and their trusted digests. 3 match; the fourth is unavailable. Coverage is `3/4 × 100 = 75%`, not 100% because the checked subset matched. A package-cache query may still report all four names because metadata can exist without downloadable archives. Stop the acquisition/installation gate until the required inventory and provenance are satisfied. This reuses Lesson 22's independent completeness requirement.

## 8. Exit statuses, diagnosis, and operational safety

### 8.1 Exit codes and evidence contract

| Utility/action | Normal status interpretation (D) | Additional gate |
|---|---|---|
| `apt-get` | 0 normal operation; 100 error | Read complete plan, warnings and operation type; a simulation does not mutate packages |
| `apt-cache` | 0 normal operation; 100 error (documented APT interface) | Some queries can succeed with no meaningful matches; verify required records and candidate |
| `dpkg-query` | 0 query completed; 1 no match/partial query failure for ordinary query; 2 fatal error | Check status field and expected architecture/version |
| `dpkg` ordinary operations | 0 success; 1 assertion/check false; 2 fatal/unrecoverable error | Read action-specific documentation; verify package state and diagnostics |
| `dpkg-deb` | 0 requested action performed; 2 fatal error | A field request can return empty without error; validate required fields and archive scope |
| `dpkg --compare-versions` | 0 true, 1 false | Other statuses are errors; compare exact strings under Debian semantics |
| `timeout` wrapper | 124 on ordinary timeout; other wrapper errors possible | A timeout is not the wrapped tool's documented result |

Signals, shell launch failures and wrappers can produce other statuses; never collapse every nonzero status into “package does not exist.” Capture status immediately or use a conditional, especially with `set -e`. Expected failure is a separate evidence outcome. Do not hide stderr or use `|| true` on a real administrative action. If you use a pipe, `pipefail` matters, but a consumer exiting early can also alter the producer's status. Prefer captured bounded outputs to guessing from the last printed line.

Illustrative status capture for the read-only query (I; §9 uses tested equivalent handling):

```bash
if dpkg-query -W -f='${binary:Package}\t${db:Status-Status}\n' bash; then
  printf '%s\n' 'Query completed; inspect the recorded state.'
else
  rc=$?
  printf 'Query failed with status %s; stop and investigate.\n' "$rc" >&2
fi
```

### 8.2 Diagnose without escalating risk

| Observation | Possible explanations, not a diagnosis by themselves | Safe next action |
|---|---|---|
| `Unable to locate package` | Wrong name, no indexes, wrong release/architecture, absent component | Confirm name/distribution/metadata scope; authorize guest refresh if needed |
| Candidate `(none)` or no newer version | Local metadata absent or policy rejects available versions | Inspect policy and approved configuration; don't add unknown repositories |
| Unsatisfied dependency / “held broken packages” | Incompatible versions, absent packages, conflicts, actual holds or solver constraints | Read specific relationships and plan; generic error is not proof of an actual hold |
| Lock unavailable | Another transaction, permission issue, stale process observation | Identify authorized owner/operation; coordinate, never remove lock files or kill package manager blindly |
| Signature or Release validity problem | Wrong key, expired or stale metadata, wrong clock, unsupported release, interception | Stop; verify release, trusted key and time using approved procedures; never bypass |
| Fetch failure | Network, mirror, proxy, authentication, missing artifact or stale index | Inspect bounded redacted diagnostic; no secret logging; obtain approval before retry/refresh |
| No space / inode failure | Target/cache/temporary filesystem insufficient | Use `df`/`df -i` on applicable paths; stop and plan capacity |
| `dpkg` interrupted / half-configured | Interrupted unpack/configuration, script failure, triggers pending | Read state and logs, preserve evidence, plan reviewed guest recovery; do not automatically run `dpkg --configure -a` or `apt --fix-broken install` |
| Installed but command missing | Wrong package/executable name, PATH, package state, changed file | Query recorded paths, actual command path, version and approved functional behavior |
| New package installed, service still unhealthy | Restart pending, config/ABI/data mismatch, runtime issue | Verify actual process/service/logs separately; Lessons 27–30 and 40 own remediation |

### 8.3 Transaction safety checklist

Before any actual change: explicit scope and owner, approved supported guest, verified backup/snapshot and recovery console, network/size authorization, signed source and exact package identity, known baseline (version/state/health), current candidate, dependency/upgrade/removal review, available space/inodes, expected side effects, maintenance window, post-test and rollback trigger. Stop if proposed transaction changes anything unexpected. Review even if the package is small; maintainer scripts are executable logic and may have effects larger than the archive. Do not treat `--simulate`, `--assume-no`, an interactive prompt or an administrator password as sole protection. A command that needs permission must be performed only after authorization, not because the tutorial shows it.

## 9. Guided controlled practical investigation (R/F)

### 9.1 Objective and prediction

Inspect one approved installed package (`bash`), compare locally known candidate/version, simulate its install request without downloading, verify Debian version ordering, create two tiny documentation-only `.deb` fixtures with one dependency, inspect their container format, and exercise the actual APT resolver against a separate empty synthetic status file. A further handcrafted status file demonstrates why `config-files` does not equal installed. Nothing is installed or removed. The package names are synthetic and must never be passed to a live install. No repository is added and no trust bypass is configured. The synthetic `.deb` files do not contain executable payloads or maintainer scripts. `--root-owner-group` sets archive metadata; it is not privilege escalation. Do not extract them or install them.

Predict: (1) installed version and candidate may agree from local status only; (2) a non-root cached plan may propose changes, so read its content; (3) five version predicates have the stated truth values; (4) app alone has an unmet dependency in the empty synthetic universe; (5) both files produce exactly two `Inst` and two `Conf` plan records and no `Remv` in the tested APT version; (6) the empty status file remains empty; (7) `installed` and `config-files` are different records. Solver diagnostics and plan formatting may differ by version, so if assertions fail, stop and inspect with local manuals. Do not weaken safety conditions to force a pass.

Before running, inspect `man apt`, `man apt-get`, `man apt-cache`, `man dpkg`, `man dpkg-query`, `man dpkg-deb`, `man deb` and `man deb-version` if available, otherwise local `--help` or approved versioned documentation. Confirm the safety admission in §2, including no concurrent package administration. The first four checkpoints use local trusted configuration and cached status; the later synthetic plan uses a private `APT_CONFIG` and no sources, no downloaded lists, no installed records. The alternate configuration is scoped to the two simulation processes only; it is not a production configuration or a safe method to install on an alternate root. No `sudo`, `apt update`, download, or `dpkg -i` appears in this block. The private enclosing directory remains 0700 even though the package staging control directory needs 0755. `ulimit` caps individual output files and virtual memory, and timeout caps individual calls; not an aggregate quota or a security sandbox. Run the entire block in Bash in an admitted workspace rather than assembling privileged fragments. Save only sanitized evidence outside the disposable fixture if authorized.

### 9.2 Exact guided laboratory block

```bash
(
set -euo pipefail
export LC_ALL=C
unset APT_CONFIG DPKG_ROOT DPKG_ADMINDIR DPKG_COLORS
umask 077
fail() { printf 'STOP: %s\n' "$*" >&2; exit 1; }
[[ $(id -u) != 0 && $(id -u) == "$(id -ru)" ]] || fail 'ordinary user required'
[[ $(awk '/^CapEff:/{print $2}' /proc/self/status) == 0000000000000000 &&
   $(awk '/^CapPrm:/{print $2}' /proc/self/status) == 0000000000000000 ]] || fail 'unexpected capabilities'
for tool in apt apt-cache apt-get dpkg dpkg-query dpkg-deb ar sha256sum cmp stat df mktemp timeout grep awk chmod mkdir rmdir rm find id cat sed wc env; do
  command -v "$tool" >/dev/null || fail "missing $tool"
done
home=$(cd -P -- "$HOME" && pwd -P)
[[ $home =~ ^/[a-zA-Z0-9_./-]+$ && $home != / && $(stat -c %u -- "$home") == "$(id -u)" ]] || fail 'unadmitted home path'
[[ $(stat -c %a -- "$home") =~ ^[0-7]{3,4}$ ]] || fail 'unknown home mode'
read -r free < <(df -Pk -- "$home" | awk 'NR==2{print $4}')
read -r inodes < <(df -Pi -- "$home" | awk 'NR==2{print $4}')
[[ $free =~ ^[0-9]+$ && $inodes =~ ^[0-9]+$ ]] || fail 'unknown capacity'
(( free >= 32768 && inodes >= 100 )) || fail 'insufficient admission capacity'
lab=$(mktemp -d -- "$home/lesson24.XXXXXXXX")
chmod 00700 -- "$lab"
identity=$(stat -c '%d:%i:%u:%a' -- "$lab")
[[ $(stat -c %a -- "$lab") == 700 && ! -L $lab ]] || fail 'workspace isolation'
trap 's=$?; if ((s!=0)); then printf "Interrupted: inspect only your fixture %s (identity %s); do not rerun in it.\n" "$lab" "$identity" >&2; fi' EXIT
cd -- "$lab"
# Per-child limits, not aggregate quotas. No package mutation or download.
ulimit -f 2048
ulimit -v 524288
run() { timeout 20s "$@"; }
expect() {
  local wanted=$1 rc=0; shift
  run "$@" || rc=$?
  [[ $rc == "$wanted" ]] || fail "expected $wanted, observed $rc: $1"
}
cacheopts=(-o 'Dir::Cache::pkgcache=' -o 'Dir::Cache::srcpkgcache=')
printf 'CP1 PASS: admission; apt/dpkg versions\n'
run apt --version
run dpkg --version | sed -n '1p'
# Read only the package database for the approved example bash.
[[ -r /var/lib/dpkg/status ]] || fail 'dpkg status inaccessible'
before=$(sha256sum /var/lib/dpkg/status)
run dpkg-query -W -f='${binary:Package}\t${Version}\t${Architecture}\t${db:Status-Status}\n' bash > installed.txt
cat installed.txt
grep -Eq $'\tinstalled$' installed.txt || fail 'bash not installed'
run dpkg-query -s bash > installed-detail.txt
run dpkg-query -L bash > installed-paths.txt
# Use recorded path rather than guessing /bin versus /usr/bin.
path=$(awk '$0=="/usr/bin/bash" || $0=="/bin/bash" {print; exit}' installed-paths.txt)
[[ -n $path ]] || fail 'bash executable not in recorded file list'
run dpkg-query -S "$path"
run bash --version | sed -n '1p'
printf 'CP2 PASS: installed inventory and recorded ownership\n'
run apt-cache "${cacheopts[@]}" policy bash > policy.txt
cat policy.txt
run apt-cache "${cacheopts[@]}" show bash > show.txt
grep -m 1 '^Version:' show.txt
run apt-cache "${cacheopts[@]}" search --names-only '^bash$' > search.txt
cat search.txt
run apt-cache "${cacheopts[@]}" depends bash > depends.txt
printf 'CP3 PASS: cached package discovery (not a refresh)\n'
# Non-root simulation of explicitly approved, already installed bash only.
expect 0 apt-get -s --no-download "${cacheopts[@]}" install bash > plan.txt 2> plan.err
cat plan.txt
[[ $(sha256sum /var/lib/dpkg/status) == "$before" ]] || fail 'package status changed; concurrent activity possible'
printf 'CP4 PASS: live cached simulation, status database unchanged\n'
# Debian version comparison: status 1 means predicate false, not operational failure.
expect 0 dpkg --compare-versions 1.10 gt 1.9
expect 0 dpkg --compare-versions '2.0~rc1-1' lt '2.0-1'
expect 0 dpkg --compare-versions '1:1.0-1' gt '0:9.0-1'
expect 1 dpkg --compare-versions '1.0-2' gt '1.0-10'
expect 0 dpkg --compare-versions '1.0-2' lt '1.0-10'
printf 'CP5 PASS: five version predicates\n'
# Self-created package containers. No scripts, executable files or installation.
mkdir -- empty lists cache archives
: > status
: > empty.list
: > empty.conf
cat > apt.conf <<CONF
Dir::Etc::parts "$lab/empty";
Dir::Etc::main "$lab/empty.conf";
Dir::Etc::sourcelist "$lab/empty.list";
Dir::Etc::sourceparts "$lab/empty";
Dir::Etc::preferences "$lab/empty.conf";
Dir::Etc::preferencesparts "$lab/empty";
Dir::State::status "$lab/status";
Dir::State::lists "$lab/lists";
Dir::State::extended_states "$lab/extended_states";
Dir::Cache "$lab/cache";
Dir::Cache::archives "$lab/archives";
Dir::Cache::pkgcache "";
Dir::Cache::srcpkgcache "";
CONF
for p in lib app; do
  mkdir -p -- "$p/DEBIAN" "$p/usr/share/doc/lesson24-demo-$p"
  # dpkg-deb validates the control directory; private enclosing lab remains 0700.
  chmod 00755 -- "$p" "$p/DEBIAN" "$p/usr" "$p/usr/share" "$p/usr/share/doc" "$p/usr/share/doc/lesson24-demo-$p"
  printf 'Package: lesson24-demo-%s\nVersion: 1.0-1\nArchitecture: all\nMaintainer: Lab <lab@example.invalid>\nDescription: Synthetic lesson 24 package\n' "$p" > "$p/DEBIAN/control"
  if [[ $p == app ]]; then printf 'Depends: lesson24-demo-lib (>= 1.0)\n' >> "$p/DEBIAN/control"; fi
  printf 'fixture\n' > "$p/usr/share/doc/lesson24-demo-$p/README"
  chmod 0644 -- "$p/DEBIAN/control" "$p/usr/share/doc/lesson24-demo-$p/README"
  run dpkg-deb --root-owner-group -Zgzip --build "$p" "$p.deb"
  chmod 0600 -- "$p.deb"
  [[ $(ar t "$p.deb") == $'debian-binary\ncontrol.tar.gz\ndata.tar.gz' ]] || fail 'unexpected archive members'
  [[ $(ar p "$p.deb" debian-binary) == 2.0 ]] || fail 'unexpected format'
  [[ $(run dpkg-deb -f "$p.deb" Package) == "lesson24-demo-$p" ]] || fail 'package name mismatch'
  [[ $(run dpkg-deb -f "$p.deb" Version) == 1.0-1 ]] || fail 'package version mismatch'
  [[ $(run dpkg-deb -f "$p.deb" Architecture) == all ]] || fail 'package architecture mismatch'
  run dpkg-deb --contents "$p.deb" > "$p.contents"
  grep -Fq "./usr/share/doc/lesson24-demo-$p/README" "$p.contents" || fail 'payload listing mismatch'
done
[[ $(run dpkg-deb -f app.deb Depends) == 'lesson24-demo-lib (>= 1.0)' ]] || fail 'dependency mismatch'
ar t app.deb
stat -c '%n %s bytes %a' -- app.deb lib.deb
sha256sum app.deb lib.deb apt.conf status > synthetic.sha256
printf 'CP6 PASS: inspected both self-created package containers\n'
# All synthetic configuration and package names stay private. No trust bypass.
# APT_CONFIG is scoped to each subprocess; these exact operations are simulations only.
expect 100 env APT_CONFIG="$lab/apt.conf" apt-get -s --no-download install ./app.deb > missing.txt 2> missing.err
grep -Fq 'Depends: lesson24-demo-lib (>= 1.0)' missing.txt missing.err || fail 'dependency not identified'
expect 0 env APT_CONFIG="$lab/apt.conf" apt-get -s --no-download install ./app.deb ./lib.deb > complete.txt 2> complete.err
cat complete.txt
grep -Eq '^Inst lesson24-demo-lib([ :]|$)' complete.txt || fail 'missing library plan'
grep -Eq '^Inst lesson24-demo-app([ :]|$)' complete.txt || fail 'missing app plan'
grep -Eq '^Conf lesson24-demo-lib([ :]|$)' complete.txt || fail 'missing library configuration plan'
grep -Eq '^Conf lesson24-demo-app([ :]|$)' complete.txt || fail 'missing app configuration plan'
[[ $(grep -c '^Inst ' complete.txt) == 2 && $(grep -c '^Conf ' complete.txt) == 2 ]] || fail 'unexpected transaction size'
if grep -q '^Remv ' complete.txt; then fail 'unexpected removal'; fi
[[ ! -s status ]] || fail 'synthetic package database changed'
sha256sum -c synthetic.sha256
printf 'CP7 PASS: missing dependency rejected, two-package plan verified\n'
# Independent read-only query against a separate handcrafted state database.
mkdir -- state-demo
cat > state-demo/status <<'STATE'
Package: lesson24-state-present
Status: install ok installed
Architecture: all
Version: 1.0-1
Maintainer: Lab <lab@example.invalid>
Description: Synthetic installed state

Package: lesson24-state-residual
Status: deinstall ok config-files
Architecture: all
Version: 1.0-1
Maintainer: Lab <lab@example.invalid>
Description: Synthetic residual configuration state
STATE
run dpkg-query --admindir="$lab/state-demo" -W -f='${Package}\t${db:Status-Status}\n' 'lesson24-state-*' > states.txt
cat states.txt
grep -Fxq $'lesson24-state-present\tinstalled' states.txt || fail 'state mismatch'
grep -Fxq $'lesson24-state-residual\tconfig-files' states.txt || fail 'residual state mismatch'
[[ $(wc -l < states.txt) == 2 ]] || fail 'unexpected state rows'
expect 1 dpkg-query --admindir="$lab/state-demo" -W lesson24-state-absent > absent.txt 2> absent.err
[[ ! -s absent.txt ]] || fail 'unexpected absent package record'
[[ $(sha256sum /var/lib/dpkg/status) == "$before" ]] || fail 'live package status changed'
printf 'CP8 PASS: synthetic state queries; live database digest unchanged\n'
# Exact cleanup: do not recursively delete an unknown tree. Unexpected entries stop rmdir.
[[ ! -L $lab && $(stat -c '%d:%i:%u:%a' -- "$lab") == "$identity" ]] || fail 'workspace identity changed'
for p in lib app; do
  rm -- "$p/DEBIAN/control" "$p/usr/share/doc/lesson24-demo-$p/README" "$p.deb" "$p.contents"
  rmdir -- "$p/DEBIAN" "$p/usr/share/doc/lesson24-demo-$p" "$p/usr/share/doc" "$p/usr/share" "$p/usr" "$p"
done
rm -- installed.txt installed-detail.txt installed-paths.txt policy.txt show.txt search.txt depends.txt plan.txt plan.err apt.conf status empty.list empty.conf missing.txt missing.err complete.txt complete.err synthetic.sha256 states.txt absent.txt absent.err state-demo/status
rmdir -- empty lists cache archives state-demo
cd -- "$home"
rmdir -- "$lab"
[[ ! -e $lab && ! -L $lab ]] || fail 'workspace remains'
printf 'CP9 PASS: exact cleanup\n'
)
```

### 9.3 Interpret and record evidence

| Checkpoint | Expected evidence | Author-observed example (E, Debian 13.3, APT 3.0.3 / dpkg 1.22.22, non-root, OverlayFS) |
|---|---|---|
| CP1 | Approved identity, capabilities, versions, workspace | Passed; private directory 0700 |
| CP2 | Structured installed record and recorded executable path | `bash`, `5.2.37-2+b7`, `amd64`, `installed`; recorded `/usr/bin/bash`; runtime reports GNU Bash 5.2.37(1) |
| CP3 | Policy, record and search | Installed and candidate `5.2.37-2+b7`; only status-file priority 100 in policy; search found bash |
| CP4 | Cached simulation and unchanged status digest | Status 0; no package operations proposed in this environment |
| CP5 | Five expected predicates | All passed, including deliberate false comparison |
| CP6 | `.deb` members, fields, payload listing | Both contain `debian-binary`, `control.tar.gz`, `data.tar.gz`; version marker 2.0; architecture all |
| CP7 | Negative and positive solver results, unchanged fixtures | App alone 100; both 0; plan includes library then app unpack and configure; no removals; empty synthetic status unchanged |
| CP8 | Two distinct synthetic database states | One installed, one config-files; absent package query 1; live status digest unchanged |
| CP9 | Exact cleanup | Fixture removed |

Supplementary observation (E): `apt list --installed bash`, `apt search '^bash$'` and `apt show bash` also succeeded under the same ordinary identity with persistent cache output disabled. The first two reported the installed/local package; `apt` emitted its warning about scripting-interface stability when output was redirected. The live status digest remained unchanged. This corroborates the interactive-versus-script distinction.

Your versions and cached plan can differ. A plan with proposed changes is still a simulation; stop before considering a real change. An empty candidate or a missing `ar` utility makes its associated checkpoint P. No “latest version on the Internet” conclusion is supported by CP3. An archive size can differ due to metadata and compression; the script prints actual sizes without forcing a platform-independent byte count. CP7 is actual solver execution in a synthetic model, not live package acquisition, signature validation, unpacking or configuration. No status-file change proves only that the observed digest agreed across observations; it is not a syscall trace or universal proof of no host reads/writes.

**If interrupted:** capture the failure status and the printed private fixture path/identity. Do not repeat inside an existing fixture. Confirm the original directory is still the same owned, non-symlink object; inspect only known files and directories, compare to the script's expected inventory, confirm no mounts, links or unexpected objects, then remove exact known files and empty directories with `rm -- file` and `rmdir -- dir` as in CP9. Stop and ask the instructor if anything differs. Never run recursive cleanup on a guessed path. A failure is evidence, not a reason to edit package state or grant extra privilege. The helper assumes a trusted, exclusively controlled workspace; identity checks are not race-proof. If a host package database changes during the run, do not attempt to restore it: record concurrent activity and repeat the observation only when an authorized stable window exists.

**Fallback (I/P):** If Debian tooling is absent, compare the command responsibilities on paper, evaluate the dependency graph, version examples and state table, and plan the guest exercise. If only `ar`/`dpkg-deb` is absent, use a read-only installed-package query in an admitted Debian environment and inspect the archive diagram; record CP6–7 pending. Do not install tooling on the primary system to resolve the gap. Use Lesson 25 for other distributions. The fallback is not a substitute for actual execution evidence.

## 10. Supervised guest installation plan and industry application (V/P)

### 10.1 Admission and runbook — no execution on the current environment

Live package administration is a separate gate. The full practical execution belongs to [Lab 05](../Labs/05-package-installation-and-repository-inspection.md) after Lessons [25](25-dnf-rpm-and-other-distribution-package-managers.md), [26](26-package-repositories-signatures-updates-and-pinning.md) and [40](40-os-patching-service-restart-and-rollback-planning.md), with the service and backup concepts referenced there. For now, complete this plan on paper. Do not attempt a real transaction until an instructor verifies the guest, upstream safety policy, rollback and network approvals. A container sharing the host package database or a primary WSL distro is not a disposable VM merely because it runs Linux.

| Gate | Supervised action and evidence |
|---|---|
| V1 — environment | Verify an explicitly authorized, supported Debian/Ubuntu disposable VM with snapshot and a tested restoration route; no real data, secrets or service dependencies. Confirm separate administrator/recovery access. Record guest identity, approved release, tool versions, space/inodes and network/size budget. |
| V2 — choose one package | Instructor selects a small already approved package that is not installed (e.g. a simple CLI utility *only if available and approved*). Verify exact package name, architecture, intended executable, expected output and source. Record initial query result and baseline health. No arbitrary package recommendation is an approval. |
| V3 — refresh | Only in that authorized guest, review redacted sources and trust requirements. Run `sudo apt update` interactively as a separate approved step. Inspect status and all warnings, freshness and policy. If a source fails or metadata is stale, stop rather than rely on older lists. Never bypass authentication. |
| V4 — plan | Read `apt-cache policy PACKAGE`, `apt-cache show PACKAGE` and `apt-get -s install PACKAGE` with the exact approved name, no literal placeholder. Inspect candidate, dependency set, archive and installed sizes, changes/removals and source. Non-root plans are preliminary; confirm actual authorization and re-review current plan under approved administrative context immediately before execution. Reject unexpected changes. |
| V5 — install | Only after separate instructor authorization, run `sudo apt install PACKAGE` interactively in guest. Review the actual confirmation summary. If it differs, answer no and stop; if conffile/debconf or service prompts differ from plan, stop or follow administrator's approved procedure. Never auto-confirm. Some changes may occur before a later prompt, so the snapshot and recovery plan must already exist. |
| V6 — independent verification | Record actual status/diagnostics, `dpkg-query -W -f='${binary:Package}\t${Version}\t${db:Status-Status}\n' PACKAGE`, installed state, `dpkg-query -L PACKAGE`, expected executable path and its approved version/smoke-test invocation. Check relevant service health/logs if any (otherwise N/A). Query success alone is insufficient. |
| V7 — removal/purge awareness | On paper, predict `remove` versus `purge` and inspect a simulation only if approved. Do not perform an extra real removal to demonstrate concepts unless the instructor separately authorizes and reviews it. No `autoremove` or global upgrade. |
| V8 — restore and verify | Preserve redacted evidence outside guest as allowed, revert through the approved snapshot/backup process, verify baseline package state and functional checks; external data may not be part of a VM snapshot. If recovery fails, escalate to guest owner. A purge, downgrade or reinstall is not a substitute. |

Do not install self-created `lesson24-demo-*` packages from §9. Their sole purpose is structural inspection and planning. They are not signed release artifacts. Live execution of V1–V8 is P until performed with the required admission and separate authorization. If the intended guest package is unavailable, do not use random Internet packages, add an unknown source, or select a similarly named package. Remediate prerequisites or have the instructor select another approved case.

### 10.2 Industry case studies

**Case A — Data ingestion worker.** A team needs a CLI utility for archive inspection on 20 workers. Inventory the base image, choose a supported distribution and approved repository, compare installed/candidate state, review a transaction against a staging image and test exact behavior on a tiny known file. Record release, architecture, package name/version, image digest and relevant sources so a colleague can rebuild the same environment; a list of package names alone does not ensure reproducibility. Versions may disappear from mirrors, so controlled approved artifacts and a maintained image pipeline matter. Do not pin indefinitely at the expense of security maintenance; defer policy to Lesson 26.

**Case B — ML inference server.** A dependency update may change a shared runtime library used by many programs. Package metadata can be correct while a running process still maps an older library or a model-serving worker fails to load a framework. Separate package-state verification, actual process version, workload health and rollback. An automatic fix could remove dependencies used by a manual deployment that the manager cannot see. Do not equate APT's dependency graph with a complete application's runtime graph. Service restart and patch planning belong to Lesson 40; GPU driver compatibility and specialized environment management are downstream.

**Case C — CI/container build.** A base image can intentionally omit indexes to reduce size. Querying installed `bash` may succeed but a new package may not be locatable. In an approved disposable build environment, metadata refresh and package acquisition have distinct costs and cache lifetimes; stale layers can change candidate selection. Reproducible, reviewed builds and verified outputs are preferable to manually mutating running workers. Do not run `apt update` against a shared runtime just to make an image query succeed. The container build/deployment implementation belongs to later DevOps/MLOps roadmaps.

**Case D — Customer incident.** A client reports that a command is missing after an interrupted upgrade. Collect minimal redacted distro, package state, path and error evidence; distinguish “query found version” from “configured package” and “program works.” Identify the authorized owner and avoid advising a blanket repair without transaction review and recovery. A generic “held broken packages” message is not proof that removing holds or forcing install is safe.

### 10.3 Trade-offs and compatibility

APT and dpkg are designed for Debian-family systems. Distribution releases, apt versions, resolver choices, repository configurations, systemd presence, multiarch, vendor patches and container root layouts differ. Debian 13 uses a different APT version from many Ubuntu LTS releases. Options like `--root-owner-group`, query virtual fields and compression support require local version confirmation. Some environments have neither `ar` nor installed manual pages. `dpkg-deb` parsing untrusted packages is not established safe by this lesson. Do not use synthetic alternate config to test an arbitrary install; the plan does not sandbox a real package operation. For an RPM or other distribution, map roles, not commands or package names; Lesson 25 owns that ecosystem. Avoid custom repositories, keyrings, pinning, fleet updates, systemd remediation and backup implementation until their lessons.

## 11. Independent exercises (no complete solutions supplied)

Complete the following without rerunning the guided block verbatim. For exercises requiring live tools, use only R/F scope unless explicitly in admitted Lab 05. Predict before executing, record exact command/status and compare with observation. If a requirement is unavailable, record P and explain what evidence would resolve it.

| # | Task | Required evidence |
|---|---|---|
| 1 | Draw a repository → index → APT → dpkg → installed state architecture for a new worker. | Explain where each operation reads/writes and where trust and health checks belong. |
| 2 | Interpret a fictional `.deb` containing three required outer members, a `postinst`, conffiles and two payload files. | Separate control metadata, payload and execution risks. |
| 3 | Choose an approved already installed non-essential CLI package in a disposable or admitted read-only Debian environment. Compare `dpkg-query`, `apt-cache policy`, `apt-cache show` and actual executable version. | Redacted package name, architecture, installed state, candidate, local metadata source, functional evidence or P. |
| 4 | Given versions `2.0~beta1-1`, `2.0-1`, `2.0-3`, `2.0-12`, `1:1.0-1`, predict the order and verify selected adjacent pairs with `dpkg --compare-versions`. | Ordered rationale, captured statuses including one false predicate. |
| 5 | For an app depending on `lib-a (>= 3)`, `lib-b | lib-c`, construct a small fictional version/provider table with one impossible constraint. | Explain a feasible and an infeasible plan, distinguish graph from real solver. |
| 6 | Design a synthetic alternate package state file with one `unpacked` and one `config-files` entry. Read it using `dpkg-query --admindir` only, in a fresh private fixture. | Actual fields/statuses, no live database modification, guarded cleanup. |
| 7 | Independently modify the synthetic package plan on paper to require a newer lib than available. If instructor permits, create a new private documentation-only fixture and simulate using the same isolated config contract. | Predict error; record actual plan/status or P, unchanged fixture hashes, no installation. |
| 8 | Interpret a mock plan with one new package, three upgrades and one unexpected removal. | Go/no-go decision and evidence required for escalation. |
| 9 | Model capacity for downloads 6+9+15 MiB, installed footprints 20+35+50 MiB, 18 MiB temporary allowance, 25 MiB margin; compare against fictional available capacity. | Calculation, filesystem assumptions, inode and script uncertainty. |
| 10 | Compare `apt update`, `apt upgrade`, `apt-get upgrade`, `full-upgrade`, remove and purge in a table. | State changed, risk, authorization class, what remains unknown. |
| 11 | Explain why a signed release metadata chain is distinct from a local `.deb` from an unknown web link. | Draw trust chain; specify stop conditions and no bypass. |
| 12 | Diagnose three fictional incidents: stale index, lock held, and half-configured package. | Minimal safe evidence collection, responsible owner and recovery admission; no destructive command. |
| 13 | Write a supervised guest package installation and rollback runbook for a small approved CLI utility; defend it without notes. | Baseline, reviewed simulated transaction, trust/capacity, interactive approval, state and smoke tests, recovery triggers and conditional live status. |

## 12. Evidence, mastery verification and curriculum handoff

### 12.1 Evidence template

```text
Lesson / learner / date / environment (redacted):
Distribution / release / architecture / tool versions:
Authorization and class (R/F/V):
Package identity / exact intended scope / expected state:
Prediction and source of expected behavior:
Command and immediate exit status:
Observed installed version / status / candidate / metadata origin:
Plan actions: new / upgrade / remove / configure / unknown:
Integrity and scope checks (before / after):
Warnings / discrepancies / interpretation:
Actual result class (E/S/I/P):
Functional version / smoke test and limitations:
Cleanup or rollback evidence:
Next action / reviewer / unresolved requirement:
```

Keep evidence minimal; never publish private repository names, URLs, access credentials, detailed logs or complete installed inventory. Distinguish live observed data from synthetic records. Do not store real host digests or metadata in public assignments. Keep the baseline independent of the candidate; do not edit expected values just to pass. Evidence must show whether the actual operation was a query, simulation, or approved installation. In the absence of a guest write “live install not performed (P)” rather than claim mastery.

### 12.2 Proposed lesson-level rubric (20 points)

| Criterion | Points | Acceptance |
|---|---:|---|
| Architecture and format | 4 | Explain APT/dpkg roles, `.deb` structure, index vs state without notes. |
| Discovery and version reasoning | 4 | Select exact query/interface; distinguish installed/candidate and actual runtime; correct version predicates. |
| Dependency and lifecycle reasoning | 4 | Interpret feasible/infeasible graph and status codes; explain unpack/configure/remove/purge and failure modes. |
| Practical evidence | 4 | Nine guided checkpoint outcomes documented; independent variant and positive/negative evidence, or explicit P with remediation. |
| Safety, trust and runbook | 4 | No unauthorized actions, correct trust boundaries, review/rollback and functional checks; defend independent plan. |

Suggested threshold 16/20 plus all mandatory safety and evidence gates; a correct theory score cannot compensate for unauthorized mutation, fabricated evidence, authentication bypass or missing required live guest transaction. A simulation-only learner can establish conceptual readiness and mark live mastery P; Lab 05 must establish actual admitted installation and verification before the module-level practical gate. Do not conflate author verification with your mastery. If blocked, revise the relevant upstream lesson or request instructor help in the approved environment.

### 12.3 Recall without notes

What is the difference between a `.deb`, cached index entry and installed state? Why can a repository candidate differ from the installed version or be unavailable? Why can a successful simulation have zero actual changes? What does `rc` mean in `dpkg -l`? Why does a signature chain not guarantee that running a package is safe? Why can a package removal fail to undo all its effects? Explain the difference between a false version predicate, missing query and an APT error. Explain exactly how your evidence proves (or does not prove) a real installation.

### 12.4 Next learning dependencies

- [Lesson 25 — DNF, RPM and other distribution package managers](25-dnf-rpm-and-other-distribution-package-managers.md) transfers these layer distinctions to other distributions without assuming command equivalence.
- [Lesson 26 — repositories, signatures, updates and pinning](26-package-repositories-signatures-updates-and-pinning.md) owns detailed trust configuration, policy and candidate rules.
- [Lesson 40 — OS patching, service restart and rollback planning](40-os-patching-service-restart-and-rollback-planning.md) owns change windows, health checks and recovery decisions; reuse [Lesson 27](../SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md) and [Lesson 38](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) for service and backup prerequisites when available.
- [Lab 05](../Labs/05-package-installation-and-repository-inspection.md) requires admitted guest, actual reviewed package change, independent verification and recovery. [Module mastery assessment](../mastery-assessment.md) uses this evidence; [service operations project](../Projects/02-local-service-operations-and-log-retention-runbook.md) reuses the transaction plan.

Do not advance to a real package transaction solely because the synthetic resolver worked. Finish the independent exercises and obtain authorization and prerequisite evidence before changing any guest.
