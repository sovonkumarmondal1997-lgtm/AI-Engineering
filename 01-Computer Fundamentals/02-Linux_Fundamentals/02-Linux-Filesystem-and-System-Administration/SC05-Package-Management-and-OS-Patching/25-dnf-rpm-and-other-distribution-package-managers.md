# Lesson 25 — DNF, RPM and Other Distribution Package Managers

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC05-Package-Management-and-OS-Patching/`  
**Lesson:** 25 · scheduled file 25/70 · technical theory and guided practical awareness  
**Suggested study time:** 3–4 hours, with the guest investigation separately scheduled.

## 1. Purpose and learning outcomes

An AI infrastructure engineer may maintain a Debian-based development workstation, a RHEL-based enterprise inference server, a Fedora development VM and an Alpine container image. All distribute software, but they do not share a package database, binary package format, version-ordering algorithm or support policy. This lesson transfers the package-management mental model from Lesson 24 into RPM-based distributions without repeating the entire APT lesson. The goal is to identify the correct distribution, inspect installed and available packages, reason about a transaction and safely verify its result.

By the end you should be able to:

- Identify the OS inside the relevant execution environment and determine its supported management interface.
- Describe binary and source RPMs, the metadata header, payload and signature region, and the NEVRA identity.
- Distinguish installed RPM database queries, package-file inspection and DNF repository queries.
- Explain capability dependencies, version constraints, weak dependencies, conflicts and transaction planning; predict how removing a provider can affect consumers.
- Describe DNF4/DNF5 and legacy YUM differences, including cache behavior and update-check statuses.
- Map comparable operations to APT/dpkg, Zypper/RPM, Pacman and Alpine APK without assuming exact equivalence.
- Discover a distribution-specific package name from an approved repository and verify architecture and provenance.
- Review a bounded installation plan, obtain authorization, independently verify package and functional state, and plan recovery.
- Produce a portable operations runbook with explicit evidence, limitations and stop conditions.

Learning about a command is not authorization to execute it with privileges. A simulation is not evidence of installation proficiency.

## 2. Prerequisites, progression and safe admission

| Prerequisite | Reuse in this lesson |
|---|---|
| Stage 0 computer, OS, storage, networking, security and virtualization foundations | Executables, libraries, ABI, guest/host boundaries and remote repositories |
| Stage 1 overview and Module 01 | Shell quoting, command discovery, exit status, pipelines, error handling and safe-command policy |
| [Lesson 24 — APT and dpkg](24-apt-apt-cache-dpkg-and-debian-package-management.md) | Package lifecycle, dependency resolution, metadata versus installed state |
| [Lesson 10 — privilege management](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Authorized administrative identity |
| [Lesson 13 — capacity](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md) | Space and inode admission |
| [Lesson 19 — archive structure](../SC04-Archives-Compression-and-Integrity-Verification/19-tar-archive-creation-listing-and-safe-extraction.md) | Serialized files and metadata, safe inspection |
| [Lesson 22 — checksum verification](../SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md) | Integrity versus authenticity |
| [Lesson 23 — comparison](../SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md) | Exact before/after comparison |

**Learning order:** Read sections 3–8; predict the examples before reading local manuals; perform the bounded investigation in section 9; plan the guest investigation in section 10; complete sections 11–12 independently. Review upstream lessons if a prerequisite is weak. No Python knowledge is required to run the supplied self-contained model; interpret its input, output and limits, not its implementation syntax. If Python is absent, calculate the same finite cases by hand and record the execution checkpoint as pending.

**Evidence labels:** D = documented behavior; I = illustrative example or command template; S = synthetic data/model; E = personally observed execution in an identified environment; P = pending. S output must never be presented as real RPM/DNF output. Record your own results rather than copying an expected example.

**Safety classes:** R = bounded read-only inspection; F = new private synthetic fixtures only; V = admitted disposable guest operations; H = high-impact/unapproved operations excluded. Section 9 uses R plus in-memory S; section 10 is conditional V. DNF queries may refresh repositories, write caches, load plugins or consult subscription services; a query is not automatically a no-network/no-write operation. No host package installation, removal, upgrade, repository/key changes or service restart is authorized. Do not install missing utilities to make the fallback pass. Never use privilege to force a read-only exercise to work.

**Admission:** use a trusted Linux learner environment, normal user, no effective/permitted capabilities, stable local package state and an already installed Bash, GNU coreutils and system Python 3. Section 9 reads only `/etc/os-release` (or standard fallback), process capability fields, executable locations, and the locally recorded Debian `bash` package if appropriate. It uses no network, no package transaction, no external input and no persistent fixtures. The synthetic model runs with a 10-second timeout and 256 MiB virtual-memory limit (GNU/Linux Bash units). Those are not a security sandbox. Do not source arbitrary os-release files or invoke an unfamiliar executable merely because its name matches. The matching guest procedure requires a separate backup/recovery admission and Lesson 26 trust briefing; do not substitute a real server or a WSL installation containing work.

## 3. Distribution identity and package-management architecture

### 3.1 What is RPM and where does it fit?

RPM Package Manager is the local package-management technology used on distributions including Fedora, RHEL, Rocky Linux, AlmaLinux and openSUSE/SUSE Linux Enterprise. RPM is also the name of a binary/source package format. DNF is a higher-level manager used on conventional Fedora and RHEL-family systems; SUSE commonly uses Zypper over its own dependency-management stack while still using RPM packages. A shared file extension does not make these ecosystems interchangeable: supported release, architecture, C library, dependency versions, policy and signing keys differ. Installing a Fedora RPM on an arbitrary RHEL release is not a supported general strategy.

DNF selects packages, resolves constraints using repository and installed metadata, retrieves approved artifacts and coordinates the RPM transaction. RPM owns lower-level package operations and the installed package database. RPM checks declared dependencies during an ordinary transaction but does not generally search repositories and obtain missing providers automatically. RPM and DNF are complementary tools, not rival file formats.

```text
     enabled repository catalog       current RPM database
     + version/arch/capabilities      + installed NEVRA/file records
     + package metadata               + existing state and constraints
                     \                 /
                      -> DNF resolver <- policy, locks, exclusions
                              |
                      proposed transaction
                     review + authorization
                              |
               acquire packages and verify trust
                              |
                   RPM transaction execution
                 files, scriptlets, triggers, db
                              |
                verify identity + functional health
```

DNF4 uses its own stack including libdnf and Python interfaces; DNF5 uses libdnf5 and a different CLI/application architecture. Both operate in the RPM ecosystem. The dependency solver works with package capabilities, version constraints and a graph of possible selections; a solver needs a consistent selection rather than simply the highest version of every package. Modern solver implementations use sophisticated constraint solving; our small enumeration in section 9 is only a teaching model, not a reproduction of libsolv or DNF policy.

### 3.2 Identify the actual target, not the workstation

`/etc/os-release` describes the current OS user-space environment. Inspect `ID`, `ID_LIKE`, `VERSION_ID` and `PRETTY_NAME`; `ID_LIKE` is a family hint, not authorization to select an installer. If `/etc/os-release` is absent, `/usr/lib/os-release` is the standard fallback. `uname -r` describes the running kernel, which can be shared by containers. `uname -m` describes machine architecture, not necessarily the native package architecture. A container or SSH session may be different from your local host. Run the approved inspection in the intended execution context, not on the hypervisor or terminal client. Use provider guidance for the image type. Some image-based/immutable variants require image updates, layering or a different host-management interface instead of ordinary mutable package transactions. An RPM or DNF executable installed for development on another OS does not change that OS's package ownership.

R command examples (read-only; no package managers invoked):

```bash
cat /etc/os-release
uname -m
command -v rpm
command -v dnf
command -v dnf5
```

If an executable is absent, `command -v` reports failure; do not chain all these probes with `&&` expecting all systems to contain all managers. Verify the installed version and manual on the admitted matching guest. Avoid blindly executing text from OS identification fields.

| Environment (typical mutable installations) | High-level manager | Local package technology | Important boundary |
|---|---|---|---|
| Debian/Ubuntu | APT | dpkg, `.deb` | Reuse Lesson 24 |
| Fedora/RHEL family | DNF (sometimes `yum` compatibility) | RPM, `.rpm` | Match exact release/implementation |
| openSUSE/SLES | Zypper | RPM | Distribution-specific repositories, patches and vendor rules |
| Arch Linux | Pacman | libalpm, `.pkg.tar.*` | Rolling release; no unsupported partial upgrade |
| Alpine Linux | APK | apk-tools, `.apk` | musl-based default user space; ABI differences |

### 3.3 Local and remote state

| Artifact | Typical location or interface | Meaning |
|---|---|---|
| RPM database | `rpm --eval '%{_dbpath}'` on admitted guest | Actual path is build/distribution-dependent; historical `/var/lib/rpm`, often `/usr/lib/sysimage/rpm` on newer Fedora-family systems |
| DNF settings | `/etc/dnf/dnf.conf` and supported configuration directories | Transaction behavior, exclusions and policy |
| Repository settings | commonly `/etc/yum.repos.d/*.repo` plus version/vendor-specific directories | Configured repository definitions, not verified live availability |
| Cached metadata | implementation-specific DNF cache directories | Versioned repository view; may be incomplete or expired |
| History | `dnf history` / `dnf5 history list` | Recorded transactions, not a backup |
| Package files | managed paths such as `/usr/bin`, `/usr/lib64`, `/etc` | Local materialized files; database record may not match their current state |

Use commands rather than hardcoding database backends/locations. RPM releases have used different database backends; never hand-edit, delete or rebuild a live database as a routine fix. DNF4 and DNF5 may use different state/history/cache arrangements; do not assume migration copies all data. Don't export repo URLs, credentials, private package names or whole histories if only a small redacted result is needed. Lesson 26 owns repository authentication configuration.

## 4. RPM package format, metadata and version identity

### 4.1 Binary vs source packages

A binary RPM packages installable payload and metadata. It can contain executables, shared libraries, service files, documentation, or solely requirements. Source RPMs (`.src.rpm`) contain source materials, patches, spec/build recipe and related inputs; they are not the application binaries to install. Building packages belongs to later software and DevOps stages. A `noarch` package is architecture-independent as packaged (e.g. documentation or scripts), not guaranteed compatible with every distribution. Native x86-64 RPM packages often use `x86_64` (Debian uses `amd64`), while ARM64 RPMs commonly use `aarch64` (Debian `arm64`). Multilib systems may intentionally install multiple architectures; do not assume one package name means one record.

### 4.2 Logical container (RPM v4 teaching model)

```text
  .rpm bytes
  +----------------------+  lead: historical fixed 96-byte structure, magic
  | Lead                 |
  +----------------------+  digest/signature records, alignment padding
  | Signature region     |
  +----------------------+  tagged metadata (name, EVR, arch, file list,
  | Main header          |  requires/provides, scripts, file attributes)
  +----------------------+  typically compressed cpio-derived file payload
  | Payload              |  codec and format chosen by builder/implementation
  +----------------------+
```

The v4 format is a useful concrete model. RPM 6 introduces a v6 format with changes to signature/digest representation and other constraints; the upstream v6 format description is marked draft. Never assume the RPM program major version and artifact format are identical or that all releases can install a newer format. Consult local documentation and provider support. The lead's magic is only an identification hint, not proof of validity or origin. A signature region can contain integrity data without a trusted valid signature. Do not write your own RPM parser or unpack untrusted packages on the host; official RPM library interfaces handle these structures. Compression may be gzip, xz, zstd or another supported method; it is not a plain tar archive. `rpm2cpio` is an awareness tool for compatible package payloads; it is not package installation or signature verification, and cpio size limits/format variants matter. This lesson does not extract packages.

### 4.3 Package identity: NEVRA

NEVRA is Name, Epoch, Version, Release, Architecture. EVR is Epoch:Version-Release. The epoch overrides version ordering; absent epoch is zero for comparison. Version describes upstream/software identity while release distinguishes packaging revisions. Architecture and release suffixes may encode distribution build conventions. A filename may omit epoch; query metadata rather than inferring full identity from a path. Example S:

| Field | Value |
|---|---|
| Name | `lesson25-worker` |
| Epoch | `0` |
| Version | `2.4` |
| Release | `3.demo` |
| Architecture | `x86_64` |
| Explicit NEVRA representation | `lesson25-worker-0:2.4-3.demo.x86_64` |
| Possible filename | `lesson25-worker-2.4-3.demo.x86_64.rpm` |

These are fictional values, not repository names. RPM orders version segments using RPM-specific comparison; numbers are not floating-point values. A tilde sorts before the associated base version; caret denotes a post-release snapshot in supporting RPM implementations. Epoch is compared first, then version, then release. Compare full EVR using a documented RPM library/interface on the matching guest, not Python string ordering, `sort -V`, Debian `dpkg --compare-versions` or a custom reimplementation. The following examples are D/I, not actual RPM execution:

| A | B | RPM ordering in supported versions | Why |
|---|---|---|---|
| `0:1.10-1` | `0:1.9-1` | A newer | Numeric segment 10 > 9 |
| `0:2.0~rc1-1` | `0:2.0-1` | A older | Pre-release tilde |
| `1:1.0-1` | `0:9.0-1` | A newer | Epoch dominates |
| `0:1.0-10` | `0:1.0-2` | A newer | Release segment |
| `0:1.0^git1-1` | `0:1.0-1` | A newer | Post-release caret; modern RPM |

Version is not vulnerability status: enterprise distributions may backport fixes without updating the upstream version string. Use distribution security advisory and supported release metadata; do not declare vulnerability based on an upstream version alone.

### 4.4 Dependency metadata and transaction effects

`Requires` expresses necessary capabilities. `Provides` advertises capabilities (package names, shared-library SONAMEs, commands or virtual interfaces). `Conflicts` rules out simultaneous selections under a constraint; `Obsoletes` can drive replacement. Weak dependencies, e.g. Recommends/Suggests and related reverse relationships, affect policy but are not identical to hard requirements. A requirement can be satisfied by a different named package. Rich boolean dependencies are possible on supporting releases. A package may require an ABI such as `libfoo.so.2()(64bit)` rather than the literal name `libfoo`. The solver may reject a newer package whose dependency is unsatisfied or whose architecture is incompatible.

Example S: a worker requires `demo-abi >= 2` and `demo-log`. Installed core-old provides ABI 1 and is retained by an existing app. Repository core-new provides ABI 2 but conflicts with core-old. A second provider core-compat supplies ABI 2 without this conflict. The log package supplies `demo-log`. If removal of core-old is forbidden, the only feasible plan in this deliberately finite model uses core-compat and log alongside the worker. Without core-compat, reject the transaction rather than removing the existing app's required dependency or bypassing checks.

```text
  existing app -> core-old (must retain)
  worker -> demo-abi >= 2 -> core-new   (conflict with core-old)
                           -> core-compat (compatible)
         -> demo-log     -> log
```

Actual DNF can have multiple architectures, more alternatives, version locks, module filtering (on relevant releases), excludes, repositories, weak dependencies, install reasons and vendor rules. The selected plan is the complete transaction, not just the requested package. Removing a library can also remove dependent packages or unused dependencies according to policy. Kernels may use install-only semantics and coexist. Never assume `upgrade` replaces every old version or that remove reverses all install effects.

## 5. RPM inspection: installed state, package files and verification

All commands here are R templates for an admitted RPM-family guest with reviewed local configuration and an already installed RPM implementation. They are not the fallback script. Read local `man rpm`, `man rpm-queryformat`, and `man rpmkeys` (where available). Choose `bash` only if installed; in minimal images use an instructor-approved existing regular executable/package. Do not query arbitrary URLs with `rpm -p`, or use unknown package files; RPM package-file operands can have extended semantics.

| Command (guest examples) | What it examines | Expected interpretation |
|---|---|---|
| `rpm --version` | Installed tool version | Select matching manual |
| `rpm -q bash` | Installed database | Matching package identities, or not installed/error |
| `rpm -qi bash` | Installed metadata | Summary, version, release, architecture, vendor and other fields where recorded |
| `rpm -ql bash` | Recorded payload paths | Does not prove files still exist |
| `rpm -qf /usr/bin/bash` | Recorded owner of a path | Use actual approved executable path, not a guessed path |
| `rpm -qR bash` | Recorded requirements | Capabilities, not only package names |
| `rpm -q --provides bash` | Recorded capabilities | May include virtual/file capabilities |
| `rpm -q --whatprovides 'bash'` | Installed provider query | Local DB scope, not repository availability |
| `rpm -qa` | Installed inventory | Potentially large/private; narrow and redact evidence |
| `rpm --eval '%{_dbpath}'` | Macro-expanded path | Not an invitation to edit database |
| `rpm -q --qf '%{NAME}\t%{EPOCH}\t%{VERSION}\t%{RELEASE}\t%{ARCH}\n' bash` | Explicit fields | Missing epoch may display `(none)`; normalize only for comparison |

A package query and command lookup answer different questions. A manually installed binary can exist without a package owner; a recorded path can be missing; an executable might be shadowed by `$PATH`. Use known path, query, stat and a harmless approved functional check. `rpm -qa` may list multiple versions or architectures; do not collapse by name in inventory reporting. Interpret errors with diagnostics rather than assuming every nonzero is simply absent.

### 5.1 Inspect a trusted local package file without installing

R templates — only after file identity, regular-file status, trust and path admission. `PACKAGE.rpm` is a placeholder, not an existing file. Use a trusted local fixture provided in the guest, not a network URL or a downloaded unknown package.

| Template | Evidence |
|---|---|
| `rpm -qpi ./PACKAGE.rpm` | Package header information |
| `rpm -qpl ./PACKAGE.rpm` | Recorded payload inventory |
| `rpm -qpR ./PACKAGE.rpm` | Requirements of the uninstalled artifact |
| `rpm -qp --scripts ./PACKAGE.rpm` | Scriptlet text inspection, not execution |
| `rpmkeys --checksig ./PACKAGE.rpm` | Digest/signature results under local policy and keyring |

The last command needs separate trust reasoning: confirm expected authorized signer/key fingerprint from an approved channel, signature presence, required algorithms and applicable local policy. A digest OK without acceptable signature is not authenticity. No key import is part of this lesson. Do not install unsigned or untrusted packages, or suppress verification. A signed package can still be vulnerable, inappropriate or malicious; signature verifies provenance under assumptions, not safety of all code. Lesson 26 covers trust configuration and repository metadata. Do not invoke commands on untrusted malformed package files just to inspect them; native parsers have risk.

### 5.2 Verify installed files separately

On the admitted guest, `rpm -V --noscripts bash` requests installed-package verification without invoking package verification scriptlets. Confirm local option support and trusted plugins/configuration first; do not escalate simply to gain access to protected files. Verification compares attributes recorded in the RPM database with the current filesystem. It can report size, digest, permission/type, device-number, symlink target, user, group, modification time and capabilities differences, depending on file flags and tool version. An ordinary `rpm -V` may run a package-defined verification script: treat that as code execution. Neither is a guaranteed no-side-effect operation with arbitrary plugins or system configuration.

Common nine-position report interpretation for modern RPM (D/I; actual lines vary):

| Marker | Meaning |
|---|---|
| `.` | Attribute comparison has no reported discrepancy in that position (a check can also be excluded by package policy) |
| `?` | Check could not be performed |
| `S` | Size mismatch |
| `M` | Mode or file type mismatch |
| `5` | File digest mismatch (historical marker, not necessarily MD5) |
| `D` | Device-number mismatch |
| `L` | Symbolic-link target mismatch |
| `U` / `G` | Recorded owner/group mismatch |
| `T` | Modification-time mismatch |
| `P` | File capabilities mismatch |

A following `c` can mark a configuration file. A line like `S.5....T.  c /etc/demo.conf` is illustrative, reporting changed size, digest and mtime; it may be an authorized configuration edit rather than corruption. Missing files can be reported separately. Do not auto-reinstall or reset permissions because a report differs. Compare approved config baseline, ownership, integrity reference and application behavior. No output and successful status mean no reported discrepancy under those checks, not proof all files, runtime state, dependencies or trusted origin are correct. RPM verification uses its installed database as reference; a compromised database undermines that trust.

## 6. DNF discovery, resolution, operations and version differences

### 6.1 DNF4 versus DNF5

Fedora Linux 41 switched its conventional default package-manager CLI to DNF5. RHEL-family systems may use DNF4 or other supported implementations depending on release, image and vendor policy. Older RHEL/CentOS releases used YUM; `yum` is often a compatibility entry point on newer systems but is not always the same program. Minimal images may use microdnf or no manager. Do not infer implementation from the command name. Check `dnf --version` (or `dnf5 --version` when approved) and subcommand help, the OS release, vendor and local policy. Follow release-specific support docs; do not install a second manager to gain a familiar command.

| Task | DNF4 canonical form | DNF5 canonical form |
|---|---|---|
| List repositories | `dnf repolist` | `dnf5 repo list` (`repolist` alias where supported) |
| Inspect history | `dnf history` / `dnf history info ID` | `dnf5 history list` / `dnf5 history info ID` |
| Check updates | `dnf check-update` | `dnf5 check-upgrade` |
| Query installed | `dnf repoquery --installed bash` | `dnf5 repoquery --installed bash` |
| Package metadata | `dnf info bash` | `dnf5 info bash` |
| Candidate query | `dnf repoquery --available bash` | `dnf5 repoquery --available bash` |
| Cache-only flag | `-C` / `--cacheonly` | `-C` / `--cacheonly` |
| Reject confirmation prompts | `--assumeno` | `--assumeno` |

Aliases and output formats differ. In some deployments `repoquery` or other operations require already provisioned plugins/packages. Do not install plugins to make an exercise pass. DNF5 changed history filtering (transaction IDs rather than package-name positional filters; use documented `--contains-pkgs` where supported), available-list semantics and several option names. It uses `repo list` and `repo info` while maintaining some older aliases. Metadata filelists may not be loaded by default; a file-provider lookup can require additional metadata. Neither generation's human-readable output is a stable parsing API. Check local manuals. Do not assume a cache or history location from a version number.

### 6.2 Discovery vs local database

The following R/query-intent templates may contact repositories or update caches; admit only in a matching guest with separately approved cache/network activity. For a cache-only attempt use the documented `-C` prefix (`dnf -C info bash`, `dnf5 -C info bash`). A missing or stale cache can cause a failed/empty query; cache-only is not a general sandbox or proof that plugins never access other services. If no cache exists, stop; ask for an approved refresh. Never bypass TLS, GPG or repository policy.

| Command family (use installed DNF executable) | Purpose |
|---|---|
| `search TERM` | Discover matching metadata |
| `info PACKAGE` | Installed and/or available descriptions |
| `list --installed PACKAGE` | Installed inventory via DNF |
| `repoquery --available PACKAGE` | Available candidates subject to enabled repos/filters |
| `repoquery --requires PACKAGE` | Candidate requirements; possibly multiple matches |
| `repoquery --whatprovides 'CAPABILITY'` | Discover repository/available provider under query scope |
| `provides '*/PROGRAM'` | File/provider search (metadata and matching semantics vary) |
| `repolist` (4) or `repo list` (5) | Enabled repositories, not proof of current reachability/trust |

Distinguish `rpm -q bash` (recorded installed package) from DNF `info`/`repoquery` (metadata view). Several candidate builds can be visible, and an available version may be equal to an installed version. A listed newer version need not be installable given dependencies, policy or architecture. A non-root cache may differ from administrator cache. Record which repo, timestamp/freshness and filters were used. Never treat no results from stale cache as proof no patch exists.

### 6.3 Exit status is command-specific

For documented DNF4 `check-update` and DNF5 `check-upgrade`, status 100 indicates updates listed, 0 indicates no updates listed; other results require error handling. The code 100 is not general success for other commands. DNF4 documents additional operational codes such as 200 for locking issues. A status 0 for a successful query does not prove repository completeness, package installation or system security. Never run a blanket upgrade automatically on status 100. Capture stdout/stderr/status and freshness. A guarded shell pattern for DNF4 is shown below (I, matching guest only; DNF5 substitute verified `dnf5 -C check-upgrade bash`):

```bash
# Guest query template only; not part of the fallback lab.
# Cache reads and any cache-side effects must be authorized first.
if dnf -C check-update bash; then
    rc=0
else
    rc=$?
fi
case "$rc" in
    0)   printf '%s\n' 'No update reported in this cache/view.' ;;
    100) printf '%s\n' 'Updates reported; review separately.' ;;
    *)   printf 'Query failed or was inconclusive (status %s).\n' "$rc" >&2 ;;
esac
```

The case statements report a classification; a production wrapper must propagate failure or record explicit typed outcome rather than letting the final `printf` mask errors. The synthetic fallback checks a stricter pure classification function without executing DNF. `--assumeno` means answer no to prompts; not an APT-style universally side-effect-free simulation. A transaction plan can trigger metadata loading, cache writes, plugin activity and confirmation handling. Abort may return nonzero. No prompt can also mean no changes; read diagnostics and plan rather than relying on status alone.

### 6.4 Package operation reference (V/H, not run on host)

The table describes documented syntax for authorized mutable guests. `PACKAGE`, `./PACKAGE.rpm` and `ID` are placeholders; do not paste the table as a script. Install only a single verified small approved package; actual operations require the safety briefing in sections 8 and 10. Confirm the implementation's help and vendor policy first.

| Operation | Representative DNF form | Effect / risk |
|---|---|---|
| Metadata refresh | `dnf makecache` | Loads/updates repository cache; network and disk activity |
| Install | `dnf install PACKAGE` | Selects required dependencies; executes transaction including scriptlets |
| Install approved local artifact | `dnf install ./PACKAGE.rpm` | Resolves dependencies; local-artifact signature policy may differ from repo packages; explicit provenance gate required |
| Targeted upgrade | `dnf upgrade PACKAGE` | Updates package and may change dependencies; review complete plan |
| Remove | `dnf remove PACKAGE` | May remove dependents and/or unneeded packages; review all removals |
| Reinstall | `dnf reinstall PACKAGE` | May rewrite package-owned files, run scripts; not a generic fix |
| All-system upgrade | `dnf upgrade` | H in this lesson; belongs to patch planning (40) |
| Undo/rollback | `dnf history undo ID` / `dnf history rollback ID` | H here; not a backup; exact implementation/support matters |

Low-level RPM awareness (H unless specifically approved): `rpm -i ./PACKAGE.rpm` installs, `rpm -U ./PACKAGE.rpm` upgrades or installs, `rpm -e PACKAGE` erases. These operations can fail due to missing requirements and execute scripts/triggers; ordinarily prefer high-level manager for repository transactions. RPM `--test` is a transaction test, not DNF dependency selection, and isn't a general security sandbox. Do not use `--nodeps`, `--force`, signature bypass or database-only operations to force success. No blanket yes, unreviewed `--allowerasing`, unsupported downgrade, cache deletion or RPM database rebuilding. Do not interrupt an active transaction by killing the process or deleting locks. A local package's `%pre`/`%post`, uninstall scripts and transaction triggers may modify system configuration, accounts or services; removal need not reverse those effects. RPM config handling can produce `.rpmnew` or `.rpmsave`; inspect actual content/metadata and approved policy, never overwrite automatically. Upgrade application state may be irreversible even if older package versions remain available.

## 7. Other distribution managers: transfer the model, not commands

The following is a conceptual cross-distribution map, not a universal command script. Queries can have cache/network effects. All installs/removals/updates are V/H and only described here. `P` means approved package name; `TERM` is a search string. Consult the installed manager and supported OS docs before use.

| Intent | Debian / Ubuntu | Fedora / RHEL-family | openSUSE / SLES | Arch | Alpine |
|---|---|---|---|---|---|
| Local inventory query | `dpkg-query -W P` | `rpm -q P` | `rpm -q P` | `pacman -Q P` | `apk info -e P` (installed test) |
| Search available metadata | `apt-cache search TERM` | `dnf search TERM` | `zypper search TERM` | `pacman -Ss TERM` | `apk search TERM` |
| Package info | `apt-cache show P` | `dnf info P` | `zypper info P` | `pacman -Si P` | `apk info P` (scope varies) |
| Install | `apt install P` | `dnf install P` | `zypper install P` | `pacman -S P` (coherent fully updated system) | `apk add P` |
| Remove | `apt remove P` | `dnf remove P` | `zypper remove P` | `pacman -R P` | `apk del P` |
| Refresh / upgrade awareness | `apt update` then approved upgrade | approved makecache/upgrade | refresh / update or patch per policy | `pacman -Syu` full sync+upgrade | `apk update` / `apk upgrade` |

**SUSE:** Zypper is a different higher-level solver/manager over RPM. It has repository/vendor policies and patch workflows; a security patch operation and a package update are not identical. openSUSE Tumbleweed generally uses a distribution upgrade workflow (`zypper dup`) rather than treating a normal update as a release transition. SLES lifecycle and registration may matter. Do not mix Fedora repositories into SUSE just because both use RPM.

**Arch:** `-Q` queries installed state, `-S` operates on sync databases. Never follow a fresh sync-only database update with isolated package installs on a stale system (unsupported partial upgrade). The conventional full update `pacman -Syu` is high impact and not authorized here. Consult rolling-release news and recoverability planning. AUR build recipes are not equivalent to official prebuilt packages; code review and trust are separate requirements.

**Alpine:** APK is the Alpine Package Keeper, not Android application packages. Its world file expresses top-level requested constraints; adding or deleting can adjust dependencies. Minimal musl-based images may not run binaries built for glibc without a supported compatibility solution. `apk` versions and file formats evolve; do not assume internals or config paths across releases. `apk info -e` tests installed packages, while search/info query scope and exit semantics depend on options. Cache retention and installed state are distinct. Never bypass trust with untrusted-package options.

**Package names:** The same engineering intent can require different packages. For Python development headers, Debian's `python3-dev` and Fedora's `python3-devel` are examples, not universal guarantees. Exact Python ABI and version matters; an OS package providing headers is not a pip package. Use approved repository metadata, exact name/arch, file/provider queries and version-specific documentation. For example a missing `Python.h` should be diagnosed against the intended interpreter ABI, not solved by installing a random package with Python in its name. Package name, executable name, project name and shared-library capability are different namespaces.

## 8. Engineering reasoning, safety and troubleshooting

### 8.1 Worked examples (predict before looking at the answer)

**Example 1 — package version interpretation (D/I):** `0:1.10-1` is newer than `0:1.9-1` under RPM numeric segment semantics, not because `1.10` is a larger floating-point number. `1:1.0-1` outranks `0:9.0-1` due to epoch. See section 4.3; actual RPM library comparison remains a guest task.

**Example 2 — feasible provider set (S):** For the worker model, let N = core-new selected, C = core-compat selected, L = log selected. Old core must remain, so N is forbidden. Requirements imply `(N or C) and L`; policy adds `not N`. Of eight binary combinations of N/C/L only `(0,1,1)` meets all conditions. If C is unavailable no feasible selection exists. This does not model DNF's optimal solution or actual RPM version comparison.

**Example 3 — transfer capacity (I):** three packages of 8, 3 and 1 MiB are 12 MiB total. At a constant 4 MiB/s, serial transfer alone takes 3 s; no DNS, TLS, repository metadata, retries, unpack or latency overhead included. For 40 workers with no cache sharing, 480 MiB transfer. A shared approved cache that fetches each byte once could save up to 468 MiB of upstream package transfer in this idealized scenario; local delivery traffic remains. Do not assume cache trust or correctness automatically.

**Example 4 — temporary capacity (I):** download 12 MiB + estimated additional installed allocation 38 MiB + unpack/staging allowance 14 MiB + explicit safety margin 16 MiB = 80 MiB. If 72 MiB available on the same filesystem, shortfall 8 MiB. A package installed-size field is an estimate, not a peak bound; check distinct cache/install filesystems, inodes, snapshot overhead, logging and script-generated files. Do not fill a disk to test this.

**Example 5 — removal closure (S):** existing app depends on old core and log, worker also depends on log. Removing log without a replacement can invalidate both consumers. The model's removal closure is `{log, app, worker}`; actual DNF policy could select replacements or reject a removal instead. Review plan, no real removal.

**Example 6 — coverage (I):** four required artifacts, three verified exact identity/content and one missing: 3/4 = 75% coverage, not acceptable for a 100% mandatory gate. A successful package query is not equivalent to complete rollout.

**Example 7 — verification status (D/I):** cached update-check code 100 means an update is reported, while 100 from a non-update-check command is not automatically that meaning. In synthetic `S.5....T.` the indices are size, digest and modification time. This alone cannot decide whether an authorized config edit or damage occurred. Preserve evidence and compare reference.

### 8.2 Safe lifecycle and transaction review

1. Confirm target OS, support lifecycle, image type, architecture, environment, authorized role and scope. Confirm target package is absent or an approved update target.
2. Record current package identities, relevant configuration reference, affected dependents and service state. Verify recovery point and independent backup where needed. No snapshot-only claim of disaster recovery.
3. Confirm repository trust, expected signer and artifact provenance under Lesson 26. Cache/network access separately authorized; no credential exposure.
4. Check storage and resource budgets. Inspect exact transaction plan (all installs, upgrades, removals, architecture changes, download sizes, repos and weak dependencies). If unexpected changes, decline. Do not assume `--assumeno` guarantees zero writes or a reproducible later plan.
5. Approve a bounded transaction only in admitted disposable guest; re-review plan at confirmation because metadata/state may change. Run without automatic yes. Record exit status and diagnostics; avoid concurrent transactions.
6. Independently inspect installed NEVRA, package ownership and files, verify metadata/content under appropriate policy, run a harmless functional check with normal identity, verify expected service state when appropriate. A package being installed does not establish service readiness or application correctness.
7. Record changes, decide accept/reject, stop on failure. Use tested recovery workflow and verified snapshot/backup. A history reversal attempts package changes subject to available versions and solver constraints; it cannot rewind arbitrary script, database, configuration or external state. RHEL documentation specifically does not support downgrading RHEL system packages using history undo/rollback. Do not rely on this as a general rollback plan; Lesson 40 owns patch/restart/recovery planning.

### 8.3 Failure diagnosis (do not prescribe automatic fixes)

| Symptom | Possible cause | Evidence-first next step |
|---|---|---|
| `dnf` not found | Other distribution, minimal/image-based system or absent manager | Read os-release and image policy; use matching guest/fallback |
| Package not found | Stale/no cache, disabled repo, architecture mismatch, wrong name | Record installed vs available query; validate approved repository scope and name |
| `nothing provides ...` | Unsatisfied capability, version/ABI, exclusions or wrong release | Inspect requires/providers, compare architecture and full EVR; don't force dependencies |
| New version listed but upgrade unavailable | Solver constraints, policy, exclusions or held package | Inspect complete reviewed plan; do not bypass exclusions |
| GPG/key error | Missing authorized key, policy or corrupt/unauthenticated data | Stop and verify expected key/provenance through approved channel |
| Lock error | Another operation active or underlying failure | Inspect owner/state through supported tools; do not kill/delete lock blindly |
| Disk/inode shortage | Cache or install filesystem exhausted | Inspect correct mount with Lesson 13; avoid indiscriminate cache deletion |
| RPM verify difference | Config edit, file change, unreadable path or wrong baseline | Check recorded attribute, authorization and expected content |
| Package installed, executable fails | Wrong PATH, ABI/runtime/service mismatch or permissions | Verify owner/path/arch, actual error, logs and runtime dependencies |
| Rollback plan unavailable | Old build not retained or external state changed | Stop, use supported recovery and backup policy, escalate |

## 9. Guided bounded practical investigation (R + S)

This is the executable fallback for any admitted trusted Linux learner machine that lacks RPM/DNF. If the matching manager is installed, the script only records executable discovery; it does **not** invoke that manager. It also demonstrates a real local Debian package query when on Debian or Ubuntu with `dpkg-query` present. The synthetic model is in memory and requires no downloads, repositories, package artifacts or fixture creation. The expected output below is I/S unless you actually execute it. Do not treat it as a DNF resolver output. Section 10 provides the live matching-guest tasks.

Read the entire script first, then run in a new ordinary Bash session or save it as a learner-owned script in your approved workspace. The script runs in a subshell, uses a fixed standard PATH and system Python, checks ordinary identity/capabilities, and exits at the first unexpected result. Do not run it as root. `os-release` is read as text, not executed. The parser only extracts a simple `ID` field; complex or unrecognized fields cause a stop rather than guesses. The fixed paths and GNU options are Linux-specific. If a tool is missing, record P and perform a written prediction instead; don't install it on the primary OS.

```bash
(
    set -euo pipefail
    export LC_ALL=C PATH=/usr/bin:/bin:/usr/sbin:/sbin
    if (( EUID == 0 || UID != EUID )); then
        printf '%s\n' 'STOP: ordinary non-root identity required' >&2; exit 1
    fi
    for tool in awk grep timeout uname; do command -v "$tool" >/dev/null; done
    test -x /usr/bin/python3
    awk '
        /^CapEff:/ {e=($2 ~ /^0+$/)}
        /^CapPrm:/ {p=($2 ~ /^0+$/)}
        END {exit !(e && p)}' /proc/self/status
    osfile=/etc/os-release
    if [[ ! -e $osfile && ! -L $osfile ]]; then osfile=/usr/lib/os-release; fi
    [[ -f $osfile && -r $osfile ]] || { echo 'STOP: OS identification unavailable' >&2; exit 1; }
    osid=$(awk -F= '$1=="ID" {gsub(/^"|"$/, "", $2); print $2}' "$osfile")
    [[ $osid =~ ^[a-z0-9._-]+$ ]] || { echo 'STOP: ambiguous OS ID' >&2; exit 1; }
    printf 'C1 OS=%s machine=%s uid=%s\n' "$osid" "$(uname -m)" "$EUID"
    for tool in rpm rpmkeys dnf dnf5 yum zypper pacman apk apt dpkg-query; do
        if location=$(command -v "$tool"); then
            printf '  %s: %s\n' "$tool" "$location"
        else
            printf '  %s: unavailable\n' "$tool"
        fi
    done
    echo 'C1 PASS: identification only; no RPM-family manager invoked'

    if [[ $osid == debian || $osid == ubuntu ]] && command -v dpkg-query >/dev/null; then
        if record=$(timeout 10s dpkg-query -W -f='${Package}\t${Version}\t${Architecture}\t${Status}\n' bash); then
            [[ $record == *$'\tinstall ok installed' ]] || { echo 'STOP: bash state differs' >&2; exit 1; }
            printf 'C2 E: %s\n' "$record"
            echo 'C2 PASS: Debian installed-record contrast, not RPM evidence'
        else
            echo 'C2 P: approved bash record unavailable; no package operation attempted'
        fi
    else
        echo 'C2 P: Debian installed-record contrast not applicable here'
    fi

    # Only the new Python process inherits these limits; no output files created.
    (
        ulimit -v 262144
        timeout 10s /usr/bin/python3 -I - <<'PY'
from itertools import product
from fractions import Fraction

def require(condition, label):
    if not condition:
        raise SystemExit('FAIL: ' + label)

# C3: structured, fictional identity; not a general RPM filename parser.
record = dict(name='lesson25-worker', epoch=0, version='2.4',
              release='3.demo', arch='x86_64')
nevra = '{name}-{epoch}:{version}-{release}.{arch}'.format(**record)
require(nevra == 'lesson25-worker-0:2.4-3.demo.x86_64', 'NEVRA')
require(record['epoch'] == 0, 'explicit epoch')
print('C3 PASS S:', nevra)

# C4: finite provider model; the old core is retained by policy.
# The integers 1 and 2 are synthetic ABI levels, NOT RPM EVRs.
cases = list(product((False, True), repeat=3))
feasible = []
for new, compat, log in cases:
    provides_abi2 = new or compat
    if provides_abi2 and log and not new:
        feasible.append((new, compat, log))
require(len(cases) == 8, 'case count')
require(feasible == [(False, True, True)], 'provider set')
require(not any(not compat for new, compat, log in feasible), 'no compat case')
print('C4 PASS S: 8 cases; 1 feasible (new=0 compat=1 log=1); none without compat')

# C5: fixed dependency graph, no substitutes; not actual removal behavior.
requires = {'app': {'core-old', 'log'}, 'worker': {'log'},
            'core-old': set(), 'log': set()}
removed = {'log'}
while True:
    updated = removed | {p for p, deps in requires.items() if deps & removed}
    if updated == removed:
        break
    removed = updated
require(removed == {'log', 'app', 'worker'}, 'removal closure')
print('C5 PASS S:', ','.join(sorted(removed)))

# C6: documented check-update/check-upgrade status meanings, not actual DNF.
def classify(code):
    return {0: 'none reported', 100: 'updates reported'}.get(code, 'inconclusive')
expected = {0: 'none reported', 100: 'updates reported', 1: 'inconclusive',
            3: 'inconclusive', 200: 'inconclusive', 124: 'inconclusive'}
require(all(classify(k) == v for k, v in expected.items()), 'status classification')
markers = 'S.5....T.'
attributes = ['size', 'mode', 'digest', 'device', 'link', 'user', 'group', 'mtime', 'capability']
require(len(markers) == len(attributes) == 9, 'marker length')
require([a for a,m in zip(attributes, markers) if m != '.'] == ['size','digest','mtime'], 'marker meaning')
print('C6 PASS S: 6 status cases; size/digest/mtime markers')

# C7: exact arithmetic; no hardware measurement.
download = sum((8,3,1)); budget = download + 38 + 14 + 16
require(download == 12, 'download')
require(Fraction(download,4) == 3, 'transfer seconds')
require(download*40 == 480, 'fleet transfer')
require(download*39 == 468, 'ideal upstream savings')
require(budget == 80 and budget-72 == 8, 'capacity')
require(Fraction(3,4)*100 == 75, 'coverage')
print('C7 PASS S: 12 MiB; 3 s; 480 MiB; 468 MiB; 80 MiB; shortfall 8 MiB; 75%')
PY
    )
    echo 'END: no package changes; live RPM/DNF checkpoints require matching guest'
)
```

### 9.1 Expected results and evidence worksheet

| Checkpoint | Expected evidence | What it does NOT prove |
|---|---|---|
| C1 | OS ID, machine, normal identity, capability gate, executable paths or unavailable | Installed manager is provider-supported; repository access |
| C2 | Actual Debian installed record, or explicit P | RPM inventory or latest repository version |
| C3 | Fictional exact NEVRA | Real RPM parsed or installed |
| C4 | 8 cases, 1 feasible, none without compatible provider | DNF solver ran or chose optimum |
| C5 | Fixed graph removal closure of three names | DNF would remove those exact packages |
| C6 | 6 synthetic statuses and 3 attribute names | Actual DNF or rpm verify result |
| C7 | Capacity/transfer/coverage results | Actual performance or peak storage guarantee |

Record date/time, environment ID (redacted), script version, exact command status and unexpected diagnostics. If C2 is P, do not count it as passed. C1 and C2 are actual observation; C3–C7 are executed synthetic calculations. The script has no files to clean; close the subshell and remove only a learner-created script if no longer needed, after verifying its exact path. No global system changes to undo. A Python helper failure stops execution; never remove validation checks, resource limits or privilege admission to force a pass. If unable to execute Python, reproduce all eight provider cases on paper and record S/P. A matching provider exercise remains required for actual administrative mastery.

## 10. Matching guest investigation and industry applications

### 10.1 Conditional guest workflow (V; not an automatic script)

This is the required live counterpart to the fallback and leads into Lab 05. Admission is mandatory: instructor/owner authorizes a disposable conventional Fedora or RHEL-family VM; no production credentials or shared storage; known trusted repositories; supported release; actual RPM/DNF versions recorded; verified backup/snapshot and recovery process; sufficient free space/inodes; stable system; allowed network/cache operations; trusted config/plugins; Lesson 26 trust review complete. If a different distro is used, translate via its own docs, not this command sequence. No changes on an immutable host. If no matching guest, leave V1–V8 pending. Do not provision cloud infrastructure or spend money solely for this lesson without approval.

| Gate | Guided action and evidence | Stop condition |
|---|---|---|
| V1 — identify | Read os-release; `rpm --version`; `dnf --version` or `dnf5 --version`; local help | Unsupported OS/version/image, wrong target or tool absent |
| V2 — installed record | `rpm -q bash`, `rpm -qi bash`, `rpm -ql bash` bounded review, `rpm -qR bash`, approved actual path `rpm -qf`, structured NEVRA | Unexpected package state, absent expected binary or unreadable record |
| V3 — repository scope | Inspect approved redacted `dnf repolist` / `dnf5 repo list`; then `dnf -C info bash` / `dnf5 -C info bash`; compare installed/available, record cache freshness | Cache absent/stale; trust or repo scope unresolved; no automatic refresh |
| V4 — artifact/provider | Query selected approved candidate requirements and providers; if trusted local RPM provided, use `rpm -qpi`, `rpm -qpR`, `rpmkeys --checksig` with policy review | Missing trusted signature, unsupported format, wrong ABI/release, unresolved requirement |
| V5 — plan only | Instructor selects one small nonessential absent package, verifies exact name, archive size and repo; `dnf -C --assumeno install PACKAGE` (or DNF5 equivalent if supported); record full plan and cancellation/status. If cache insufficient, request separately approved refresh and repeat | Any unexpected dependency/removal/upgrade, approval absent, no plan or trust uncertain |
| V6 — actual installation | **Only after explicit transaction approval** use supported guest `sudo dnf install PACKAGE` (or verified DNF5 executable), review plan again and confirm interactively; no `-y`. Record complete outcome and diagnostics | Plan changed, provenance unresolved, unexpected script/service effects; decline or escalate |
| V7 — verify | `rpm -q PACKAGE`, NEVRA, actual file ownership, `rpm -V --noscripts PACKAGE` if locally supported and authorized, harmless instructor-approved non-root functional test; compare expected evidence | Any unknown state, discrepancies not explained, application test fails |
| V8 — removal/recovery | Review `dnf history` or `dnf5 history list`, then `history info ID`; remove only the introduced package if explicitly approved and plan has no unrelated effects; `sudo dnf remove PACKAGE` after review; verify absence and pre-state/recovery requirements or restore admitted snapshot through tested procedure | Unrelated removals, pre-existing package, missing recovery point, changed external state |

V5 is a review/cancellation request, not a guarantee of no cache writes. `PACKAGE` is not an actual named package until instructor fills it; never use `bash` as the removal/install experiment. If `sudo` is unavailable, stop; do not switch to root or bypass admission. Actual installation must follow Lesson 26 and Lab 05. V8 removal is not always appropriate; choose tested guest recovery instead, record exactly what was and was not reversed. History contains potentially private details; redact. Do not run blanket upgrades, force operations, key imports, unsupported rollback or service changes. A failed transaction may leave partial state; preserve logs and escalate rather than immediately rerunning. If no guest exists, supply a paper runbook with every V status marked P.

### 10.2 AI, data and platform engineering case studies

**Case A — native Python extension on a heterogeneous fleet.** The developer's Debian build recipe names `python3-dev`. The Fedora worker may need `python3-devel` for its exact interpreter version. Use OS and runtime ABI discovery, repository file/provider lookup and installed-package verification; do not copy package names from one image blindly. Record architecture and release. Application-layer wheel/venv selection belongs to Python coursework. A successful compiler installation does not guarantee an ABI-compatible wheel or correct runtime.

**Case B — inference worker image:** immutable or minimal container images should be rebuilt from approved base images with reviewed package dependencies, not manually upgraded in running workers. Compare image digest, package inventory and runtime smoke test; validate GPU driver/user-space compatibility separately. Keep the OS and language dependency layers explicit. Reproducibility and deployment belong to later DevOps/MLOps tracks; this lesson teaches inventory and transaction judgment.

**Case C — security patch in enterprise RHEL fleet:** an upstream version appears old but may include backported fixes. Compare distribution advisories and exact package release, not upstream version alone. A cached query listing updates is a detection signal, not permission to patch. Plan canary, capacity, service restart and tested recovery; do not use DNF history as sole rollback. See Lesson 40.

**Case D — cross-distro data processing support:** a support ticket says `command not found`. Record current execution environment, intended command provider, approved repository, package version and functional test. On Alpine a glibc-dependent binary may still fail after package installation. On Arch do not create a partial upgrade merely to install a missing tool. On SUSE follow patch/vendor policy. Produce an operation matrix with unknowns instead of a universal shell installer.

## 11. Independent exercises (no complete solutions supplied)

Complete without AI-generated answers, and explain your reasoning aloud. Use only synthetic data or admitted R/V environment. All state-changing tasks remain plans unless separately approved.

1. Explain why `rpm -q P` and `dnf info P` can disagree. Draw the two data sources and identify what each result proves.
2. Given `research-agent-2:4.12-5.vendor.aarch64`, label the NEVRA fields and explain why another `x86_64` package with the same name/version is not interchangeable.
3. Predict ordering of `0:3.0~beta2-4` vs `0:3.0-1`, and `1:2.0-1` vs `0:7.0-8`. Explain what would be needed to confirm ordering on the guest.
4. Model a new app requiring ABI 3 and metrics. An old installed provider has ABI 2; two repository providers have ABI 3, one conflicts with an essential package. Enumerate legal selections and state which assumptions you used.
5. Add a dependent analytics service to the C5 graph and calculate a hypothetical removal closure. Explain why a real solver may behave differently.
6. Interpret a fictional verification report with a changed owner, mode and unreadable attribute. Explain why auto-reinstall is inappropriate without more evidence.
7. A DNF update check returns 100, an install request returns 1, and cache freshness is unknown. Design a typed status-handling policy, including a case for timeout, without triggering an update.
8. Draft a command mapping for Debian, RPM/DNF4, DNF5, SUSE, Arch and Alpine. Separate query, refresh and state-changing actions. Mark every action that can touch repositories.
9. Find the approved distribution-specific package for a hypothetical missing development header; include release, arch and provider evidence. If unavailable, write P and a query plan instead of guessing a name.
10. Calculate a capacity budget for four archives of 5, 7, 2 and 4 MiB, 57 MiB additional installed footprint, 10 MiB staging and 25 MiB margin against 95 MiB available. Explain why it is not a peak bound.
11. Compare an approved signed RPM and an unsigned package with a valid digest. Describe trust checks that must occur before a transaction. No key imports.
12. Design a supervised guest plan for an absent small nonessential package, including exact admission, decline step, evidence, functional test and recovery path. Do not execute without authorization.
13. In an unseen synthetic incident, a package query shows installed but an inference process fails after an update. Write a prioritized diagnostic runbook that separates version, executable path, ABI, config, service and application evidence, then defend it without notes.

## 12. Evidence, mastery and handoff

### 12.1 Evidence record template

```text
Environment/release/image type (redacted):
Machine and native package architecture:
Manager/implementation/version and local manual:
Authorized target, scope, network/cache/privilege boundaries:
Installed NEVRA or package record:
Available metadata, repo scope and freshness:
Capability dependencies, provider choices and predicted effects:
Actual command + status + bounded diagnostic (or S/P label):
Full proposed transaction and approval/cancellation decision:
Trust evidence and independent verification:
Before/after state and functional test:
Recovery point, cleanup and remaining uncertainty:
```

Never include secrets, tokens, private repository endpoints, private package inventories, user names or unredacted internal paths in shared evidence. Record missing results honestly. The fallback demonstrates reasoning and observation only; the live guest gate is separate. Compare the result to a prediction; explain one mismatch and its cause, or state it remains unresolved.

### 12.2 Proposed mastery rubric (20 points)

| Category | Points | Required evidence |
|---|---:|---|
| Architecture and identity | 4 | Independently explain RPM/DNF and NEVRA |
| Dependency and version reasoning | 4 | Correct bounded provider reasoning, EVR interpretation and removal risk |
| Discovery and compatibility | 3 | Select manager and package-name lookup for unseen distribution |
| Safe transaction judgment | 4 | Trust/capacity/approval/recovery gates; correct stop behavior |
| Practical evidence and verification | 5 | Real local query, synthetic model labeled correctly, matching guest inspection, admitted install/verification and controlled recovery |

Recommended threshold 16/20 plus all safety gates and required practical evidence. No compensation for unsafe actions, fabricated evidence or unverified guest operations. If matching guest unavailable, record conceptual/simulation readiness separately; practical administration gate stays P even with high written score. Remediate failed prerequisite with earlier lessons; repeat unseen case before advancing. The rubric is a proposed lesson-level aid, not a replacement for the stage's authoritative mastery framework.

### 12.3 Curriculum handoff

- [Lesson 26 — repositories, signatures, updates and pinning](26-package-repositories-signatures-updates-and-pinning.md): next scheduled lesson; deepen repository trust and selection policy before any guest acquisition/installation.
- [Lesson 40 — OS patching, service restart and rollback planning](40-os-patching-service-restart-and-rollback-planning.md): supervised maintenance, availability and rollback.
- [Lesson 27 — systemd services](../SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md): package installation versus service operation.
- [Lab 05 — package installation and repository inspection](../Labs/05-package-installation-and-repository-inspection.md): full live mastery assessment after prerequisites.
- [Module README](../README.md) and [mastery assessment](../mastery-assessment.md): overall progression and assessment.

Operational references on an admitted guest: `man rpm`, `man rpmkeys`, `man dnf`, `man dnf5`, `man zypper`, `man pacman`, local `apk` help/man pages as appropriate. Match local version and supported vendor documentation; do not install man-page packages solely to satisfy this lesson on a real host.

**Exit criterion:** Explain package database versus repository metadata without notes, predict the safe response to an unsatisfied dependency, select a correct manager for an unfamiliar distribution and produce independently verifiable results. Do not mark live package administration complete while V1–V8 or downstream trust prerequisites remain pending.
