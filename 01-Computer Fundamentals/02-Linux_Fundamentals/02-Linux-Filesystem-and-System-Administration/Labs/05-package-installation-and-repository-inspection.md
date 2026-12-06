# Lab 05 — Package installation and repository inspection

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Path:** `Labs/05-package-installation-and-repository-inspection.md`  
**Scheduled file:** 55/70  
**Type:** R — read-only observation; F — bounded local fixtures; S — simulation; V — supervised disposable VM administration.  
**Suggested effort:** 4–6 hours including VM preparation, independent work and review.

## 1. Mission, prerequisites and learning outcomes

You have been asked to provision a small command-line utility for an engineering workstation. The ticket is not permission to install arbitrary software. You must identify the distribution, determine whether the utility is already present, establish where a suitable version comes from, inspect the dependency transaction and obtain approval. Finally, demonstrate that the exact installed program works and that protected software is unchanged. A package manager reporting success is one piece of evidence, not the entire acceptance test.

The main implementation uses a supported Debian-family guest with APT and dpkg. An RPM-based guest is an optional alternative comparison, not a reason to install a second distribution's package manager into Debian. The offline rehearsal gives useful hands-on evidence even without repository access; it never substitutes for the mandatory real installation in the approved guest.

Read [Labs/README.md](README.md) before formal learner execution. If it has not yet been generated, admission remains pending. A mentor can separately authorize the self-contained rehearsal. Reuse the ordinary-user, capacity and integrity skills from [Lab 02](02-users-groups-permissions-and-acl-lab-in-disposable-vm.md), [Lab 03](03-disk-capacity-and-inode-diagnosis.md) and [Lab 04](04-archive-checksum-and-restore-verification.md).

| Associated theoretical lesson | Application |
|---|---|
| [24 — APT, apt-cache, dpkg](../SC05-Package-Management-and-OS-Patching/24-apt-apt-cache-dpkg-and-debian-package-management.md) | Local database versus repository index; plan, install and query |
| [25 — DNF, RPM and other managers](../SC05-Package-Management-and-OS-Patching/25-dnf-rpm-and-other-distribution-package-managers.md) | Match distribution and tool semantics; compare RPM transactions |
| [26 — Repositories, signatures, updates and pinning](../SC05-Package-Management-and-OS-Patching/26-package-repositories-signatures-updates-and-pinning.md) | Provenance, key scope, metadata freshness and candidate selection |
| [40 — OS patching and rollback](../SC05-Package-Management-and-OS-Patching/40-os-patching-service-restart-and-rollback-planning.md) | Baseline, approval, scope, acceptance and snapshot recovery |

Recall Stage 0 processes, storage and network basics, Module 01 quoting, status codes, pipes, arrays and shell functions, and the least-privilege principles of SC02. You do not need Python, a GPU, cloud credentials or an external repository account. Learn the guided Bash functions before running them. The independent tasks do not include full answers.

By the end you should be able to:

1. Match the OS and architecture to the package manager rather than choosing based on an executable name alone.
2. Distinguish installed, known, candidate, downloadable and verified-working states; explain why none is interchangeable with the others.
3. Inspect configured software sources in a redacted way and explain the signed-metadata-to-package hash chain.
4. Read package version, architecture, description, dependencies and available disk information and identify missing/stale cache evidence.
5. Build and inspect a tiny local `.deb` fixture without installing it; verify its package identity and extracted marker independently.
6. Simulate a permitted installation and an unsatisfied dependency case, without changing the package database.
7. In a supervised guest, install one reviewed trusted package interactively, check its installed state, executable provenance and functional output, and review removal or revert the snapshot.
8. Record exact statuses, planned versus observed changes, negative tests, protected state and rollback evidence.

## 2. Environment admission, safety and resources

| Boundary | Offline rehearsal (R/F/S) | Live guest implementation (V) |
|---|---|---|
| Environment | Mentor-approved isolated Debian-family Linux, ordinary-user shell, no untrusted APT configuration/hooks, no shared writable host paths | Supported disposable Debian/Ubuntu VM with independent console; no production workloads, no valuable data |
| Required tools | Bash, apt-get, apt-cache, dpkg, dpkg-query, dpkg-deb, GNU coreutils, cmp, find, sort, awk | Same tools; approved sudo access, supported vendor repositories, network and snapshot |
| Network | None; no refresh/download; use cache-only queries and simulation | Explicit approval for official configured sources and bounded refresh/download |
| Resources | Private local `/tmp`, no nested mounts; minimum 16 MiB free and 64 available inodes when reported; two tiny packages, each under 32 KiB after creation | Suggested 2 GiB free before refresh and 1 GiB RAM; mentor sets actual budget based on guest and metadata size, e.g. 250 MiB refresh traffic cap and 10 MiB package download / 20 MiB net installed growth cap |
| Authorization | No sudo/root; no live install, remove, update, upgrades or account changes | Explicit ticket identifying exact guest, snapshot, candidate, dependencies, network budget, approver and recovery owner |
| Recovery | Stop on unexpected result, preserve reference and remove only known lab entries | Snapshot verified before changes; revert disposable guest after saving redacted evidence; removal is not rollback |

A private directory does not create a sandbox for hostile code. The offline exercise assumes trusted installed tools, trusted local configuration, a quiescent package database and no other fixture writer. Never build or extract third-party packages of uncertain provenance. APT simulation is not an isolation boundary; it does not run the transaction, but it reads configuration and may use local metadata. Do not run any simulation with untrusted hooks or configuration. The live guest must contain only disposable state; do not install on a daily workstation, WSL instance attached to important files, container with host mounts or a cloud instance with important credentials.

**Stop conditions:** unexpected packages proposed, upgrades/downgrades/removals outside scope, held package changes, essential packages, service or kernel changes, untrusted or unsigned sources, unexplained key or suite changes, package-manager lock contention, insufficient space, failed snapshot, absent console, budget overrun, network/authentication failures, or a discrepancy between approval and the interactive plan. Do not disable security checks, add random repositories, import unknown keys, run blanket upgrades, force locks, delete lock files, or use automatic confirmation. Do not use `curl | sh` or manually download a random package as a fallback. Never use the synthetic packages in an actual install.

**Evidence classes:** D = documented behavior; I = predicted/illustrative; S = synthetic scenario; E = actual observation in an identified environment; P = pending. Record actual status and independent check for each action. A successful command exit can still mean a query returned no records, an already-installed package needed no changes, or an artifact was extracted rather than installed. Redact account names, real hostnames, internal mirror addresses, authentication material and unrelated inventory. Never print `/etc/apt/auth.conf` or private key material. Preserve small reviewed evidence outside the fixture before cleanup.

### Transaction and trust architecture

```text
  Approved distribution / release / source configuration
                           |
  Trusted scoped archive key verifies signed Release metadata
                           |
  Authenticated index hash --> Packages index --> expected package hash
                           |                            |
  Local installed status --+--> APT solver --> reviewed transaction
                                         |               |
                                     hold/reject   authorized apply
                                                         |
                                               dpkg unpack/configure
                                                         |
                                 installed state + executable ownership
                                                         |
                                            functional acceptance
```

The trust chain authenticates the repository metadata and its referenced package bytes; it does not prove that software has no vulnerabilities. APT does not generally verify an individual maintainer's signature on every `.deb` as part of this chain. A locally built package below has no such repository chain; its origin is the literal fixture you create, and a digest detects changes relative to that reference. Do not label it repository-authenticated.

## 3. Activity A — identify the environment and observe current package state (R)

### 3.1 Predict the result

`/etc/os-release` describes the distribution identity; it does not establish which package manager is active. `dpkg --print-architecture` reports the Debian package architecture, which need not be the spelling used by `uname -m` (amd64 versus x86_64). An installed package can remain visible through the local database even when no repository indexes are cached. The APT candidate might then be the installed version only. An empty discovery result is not proof that a package does not exist in a supported repository.

The following six fenced `bash` blocks are sequential in one dedicated Bash session. Execute only after admission. They are the offline rehearsal. Other command listings are explicitly marked `text` and must not be pasted as a batch. Stop on any unexpected failure; if the strict shell exits, retain the fixture for mentor-reviewed recovery, never blindly reuse it.

```bash
set -euo pipefail
export LC_ALL=C
if (( EUID == 0 )); then printf 'Ordinary user required\n' >&2; exit 64; fi
for tool in apt-get apt-cache dpkg dpkg-query dpkg-deb stat df mktemp mkdir chmod find sort awk cmp sha256sum wc cat rm rmdir grep sed uname cp truncate; do
  command -v "$tool" >/dev/null || { printf 'Missing tool: %s\n' "$tool" >&2; exit 64; }
done
# Inspect non-secret distribution fields only; do not source arbitrary config.
grep -E '^(ID|VERSION_ID|VERSION_CODENAME)=' /etc/os-release
uname -m
dpkg --print-architecture
apt-get --version | sed -n '1p'
dpkg --version | sed -n '1p'
# Do not persist generated APT caches; no downloads or refresh.
cache_opts=(-o Dir::Cache::pkgcache= -o Dir::Cache::srcpkgcache=)
dpkg-query -W -f='${Package}\t${Version}\t${Architecture}\t${Status}\n' bash
apt-cache "${cache_opts[@]}" policy bash
apt-cache "${cache_opts[@]}" show bash | sed -n '1,20p'
apt-cache "${cache_opts[@]}" depends bash
# Names only: no source-file contents or auth files in the evidence transcript.
if [[ -d /etc/apt/sources.list.d ]]; then
  find /etc/apt/sources.list.d -maxdepth 1 -type f \( -name '*.list' -o -name '*.sources' \) -printf '%f\n' | sort
fi
if [[ -f /etc/apt/sources.list ]]; then printf 'Legacy source list present\n'; fi
# Predict then inspect whether the proposed live candidate is known locally.
apt-cache "${cache_opts[@]}" search '^hello$'
apt-cache "${cache_opts[@]}" policy hello
if dpkg-query -W -f='${Status}\n' hello; then
  printf 'Review reported package state, not query status alone\n'
else
  printf 'No successful local hello query; inspect diagnostic\n'
fi
```

`dpkg-query -W` may report a package with residual configuration, not just installed packages; read the full status. `install ok installed` is the required installed state in the later exercise. `apt-cache show` can show more than one version; the first stanza alone is not the selected candidate. `apt-cache policy` gives version priorities and index locations; compare to the chosen source and selected candidate. The output may include internal repository details on real systems, so use only approved credential-free guest sources and redact before sharing. `apt-cache search` searches local metadata, not the entire Internet. Do not refresh the cache in this offline section. Record whether `hello` is already installed, known but absent, or not known; if a query fails, distinguish no match from tool/database errors. The live exercise requires an absent candidate to demonstrate an actual new installation.

### 3.2 Repository configuration review (R/V; mentor-assisted, no editing)

APT accepts traditional `.list` entries and deb822 `.sources` stanzas. Discover their existence above. In the approved guest, the mentor reads only the approved source records locally and transcribes a redacted summary. Do not dump all `/etc/apt` or expose authentication files. Review both formats; file existence alone does not prove the entry is enabled or trusted. APT configuration can override default source locations; if custom `Dir::Etc` settings are present, request mentor review instead of assuming the standard paths exhaust the list.

The following is a fictional, non-operational teaching example, not a source to add:

```text
Types: deb
URIs: https://mirror.example.invalid/debian
Suites: approved-suite
Components: main
Signed-By: /usr/share/keyrings/approved-archive-keyring.gpg
```

In one-line syntax the same fields would be represented by `deb [signed-by=/path/to/approved-keyring.gpg] URI SUITE COMPONENT`. The keyring path above is illustrative; verify actual key scope and fingerprint through the trusted distribution channel. Some supported sources rely on distribution-provided default archive keys rather than an explicit Signed-By field. Do not create new keys or rewrite configuration to match the example. A configured URI is not proof of reachable or signed metadata; inspect the distribution's existing trust configuration and observed authenticated update. For deb822, `Enabled: no` disables a stanza. Source entries may specify architecture limits. Distinguish release suite/codename, origin and component from package name.

Fill this source-review record before approving the refresh:

| Evidence | Learner entry |
|---|---|
| Guest release and support status | |
| Repository name/approved redacted URI | |
| Suite/codename, components, architecture | |
| Enabled source and key scope | |
| Fingerprint/key provenance independently approved | |
| Signature/expiry checks not bypassed | |
| Cache timestamp and fresh update status | |
| Candidate's actual origin and version | |

APT uses a signed `InRelease` file or `Release` plus detached signature, validates it using trusted archive keys, then validates index and package hashes. Freshness checks and supported release policy matter; a signed old index can still be stale. TLS helps transport security but does not replace repository authentication. Stop if there is an unsigned repository, an unexpected key request, expired metadata, inconsistent clock, release information change or missing independent trust evidence. Ask the maintainer to resolve the underlying issue through documented supported procedures; do not weaken checks.

## 4. Activity B — capture a local baseline and create two small package fixtures (F)

The fixture is not a trusted distribution package. It has no maintainer scripts and never enters the real package database. It lets you see package metadata, inspect contents and ask the real solver about dependencies. We create two versions of the same synthetic package: one depends on already-installed Bash, the other on a deliberately nonexistent synthetic dependency. The package is `lab55-demo`, not `hello`. The latter is reserved for the live guest. Use only names which have no installed or residual record in this environment. If the name is present, stop and have the mentor redesign the isolated exercise; never remove an unrelated package to free a name.

The baseline is a bounded local record of package names, versions, architectures and status from `dpkg-query -W`, sorted for comparison. Do not publish its contents. A stable record in this rehearsal proves only the selected database fields did not change, not that every system byte is unchanged. The normal-user shell has no authorization to write the real package database.

```bash
umask 077
available=$(df -B1 --output=avail /tmp | awk 'NR==2 {print $1}')
inodes=$(df --output=iavail /tmp | awk 'NR==2 {print $1}')
[[ $available =~ ^[0-9]+$ && $inodes =~ ^[0-9]+$ ]] || exit 64
(( available >= 16777216 && inodes >= 64 )) || exit 64
for name in lab55-demo lab55-no-such-dependency-2026; do
  if dpkg-query -W "$name" >/dev/null 2>&1; then
    printf 'Fixture name already exists: %s\n' "$name" >&2; exit 64
  else
    rc=$?; [[ $rc == 1 ]] || exit 64
  fi
  known=$(apt-cache "${cache_opts[@]}" pkgnames "$name")
  [[ -z $known ]] || { printf 'Fixture name appears in cache\n' >&2; exit 64; }
done
lab=$(mktemp -d /tmp/lab55-packages.XXXXXXXX)
readonly lab
[[ -d $lab && ! -L $lab && $(stat -c '%u:%a' "$lab") == "$EUID:700" ]] || exit 64
printf 'Private fixture: %s\n' "$lab"
# Use a fixed format and complete inventory, not a screenshot alone.
inventory() {
  dpkg-query -W -f='${binary:Package}\t${Version}\t${Architecture}\t${Status}\n' | sort
}
inventory > "$lab/before.tsv"
mkdir -m 755 "$lab/build"
mkdir -p "$lab/build/DEBIAN" "$lab/build/usr/share/lab55-demo"
chmod 755 "$lab/build/DEBIAN" "$lab/build/usr" "$lab/build/usr/share" "$lab/build/usr/share/lab55-demo"
printf 'lab55-ready\n' > "$lab/build/usr/share/lab55-demo/marker.txt"
chmod 644 "$lab/build/usr/share/lab55-demo/marker.txt"
write_control() {
  local version=$1 dependency=$2
  printf 'Package: lab55-demo\nVersion: %s\nArchitecture: all\nMaintainer: Lab <lab@example.invalid>\nDepends: %s\nDescription: Synthetic package inspection fixture\n' "$version" "$dependency" > "$lab/build/DEBIAN/control"
  chmod 644 "$lab/build/DEBIAN/control"
}
write_control 1.0-1 bash
dpkg-deb --build --root-owner-group "$lab/build" "$lab/good.deb"
write_control 1.0-2 lab55-no-such-dependency-2026
dpkg-deb --build --root-owner-group "$lab/build" "$lab/bad.deb"
for artifact in "$lab/good.deb" "$lab/bad.deb"; do
  [[ -f $artifact && ! -L $artifact && $(stat -c '%h' "$artifact") == 1 ]] || exit 64
  bytes=$(stat -c '%s' "$artifact")
  (( bytes > 0 && bytes <= 32768 )) || exit 64
  chmod 600 "$artifact"
done
(cd "$lab"; sha256sum good.deb bad.deb > artifacts.sha256)
printf 'lab55-ready\n' > "$lab/expected.txt"
chmod 600 "$lab/expected.txt" "$lab/artifacts.sha256" "$lab/before.tsv"
```

`dpkg-deb --build --root-owner-group` records root ownership inside the archive without needing actual root privileges. It does not create an installed root-owned file in the live filesystem. The `DEBIAN/control` file describes the package; `Architecture: all` is a claim that this fixture is architecture independent (plain text), not a general statement that all packages run everywhere. The package version has upstream version `1.0` and Debian revision `1` or `2`. The literal Maintainer is fictional and is not a signature. `Depends` states a package relationship for the solver; it does not execute Bash or the missing dependency. The fixed synthetic payload is exactly 12 bytes including newline. Both package files are bounded after construction from known input; this is not a generic package size enforcement mechanism. The inventory is proportional to the local package count; admit only a small disposable environment and stop if output size is unexpectedly large.

## 5. Activity C — inspect package metadata, integrity and extraction (F/R)

A `.deb` is a structured archive with control metadata and data payload. There can be pre/post-installation and removal scripts, triggers and other behavior in real packages; extracting data members does not execute those scripts or register the package. Inspection is not a proof that an arbitrary script is safe. In this exercise you know the build inputs and package identities; only that exact local fixture may be extracted. Do not use `dpkg -i` or install the fixture through APT.

```bash
(cd "$lab"; sha256sum --strict -c artifacts.sha256)
for artifact in good bad; do
  dpkg-deb --info "$lab/$artifact.deb"
  dpkg-deb --contents "$lab/$artifact.deb"
done
[[ $(dpkg-deb -f "$lab/good.deb" Package) == lab55-demo ]]
[[ $(dpkg-deb -f "$lab/good.deb" Version) == 1.0-1 ]]
[[ $(dpkg-deb -f "$lab/good.deb" Architecture) == all ]]
[[ $(dpkg-deb -f "$lab/good.deb" Depends) == bash ]]
[[ $(dpkg-deb -f "$lab/bad.deb" Version) == 1.0-2 ]]
[[ $(dpkg-deb -f "$lab/bad.deb" Depends) == lab55-no-such-dependency-2026 ]]
dpkg --compare-versions 1.0-1 lt 1.0-2
# A new private destination, not / or /usr. Never extract third-party input.
mkdir -m 700 "$lab/extract"
dpkg-deb -x "$lab/good.deb" "$lab/extract"
marker="$lab/extract/usr/share/lab55-demo/marker.txt"
[[ -f $marker && ! -L $marker && $(stat -c '%h' "$marker") == 1 ]]
[[ $(stat -c '%s:%a' "$marker") == 12:644 ]]
cmp -s "$lab/expected.txt" "$marker"
files=$(find "$lab/extract" -mindepth 1 -printf '%P\n' | sort)
expected=$(printf '%s\n' usr usr/share usr/share/lab55-demo usr/share/lab55-demo/marker.txt | sort)
[[ $files == "$expected" ]]
# Do not confuse an extracted file with an installed package.
if dpkg-query -W lab55-demo; then printf 'Unexpected package record\n' >&2; exit 1
else rc=$?; [[ $rc == 1 ]]; fi
printf 'Local extraction verified; no installed fixture record\n'
```

`dpkg-deb -f` selects fields from archive metadata. The independent oracle is the explicit fixture contract, not just a second invocation of the same tool. `dpkg --compare-versions` uses Debian version ordering, which differs from lexicographic string comparison and from RPM ordering. Do not use shell arithmetic to compare package versions. `dpkg-deb -x` extracts data to a specified directory, not the control database. Verify the member inventory before accepting extraction and compare exact marker bytes, not just presence. The package staging root is 0755 (as appropriate for an archive filesystem root); the extraction directory may inherit that mode, but its enclosing private laboratory parent remains 0700. No data outside the lab may be overwritten. The checksum records are local references, not cryptographic proof of distribution provenance.

## 6. Activity D — dependency simulation, negative tests and independent state check (R/F/S)

APT resolves requested package relationships against installed state, known candidates, conflicts and solver policy. A `Depends` relationship normally must be satisfied for configuration. Alternatives, version restrictions, virtual packages, Pre-Depends, recommends and conflicts complicate real transactions. Do not compute a real package closure by counting lines in a simple `apt-cache depends` output. APT may propose upgrading, adding or removing packages to satisfy a request. The actual transaction preview is the plan you must review.

In this section `-s` means simulation and `--no-download` disallows package downloads; empty cache paths prevent saving generated binary caches. Both the good and bad packages are given as explicit local paths. This does not enable an unsigned repository; it tests a local file only and is not a signature verification. The host database is queried, not modified. No new repository is added. APT diagnostics and formatting vary by version. The exact good plan below is expected only when Bash is healthy, the fixture name is absent and no existing package state is broken. Stop and record a blocked test if the environment differs. Do not repair the host.

```bash
(cd "$lab"; sha256sum --strict -c artifacts.sha256)
# Good fixture: expect exactly one new package and no upgrades/removals.
apt-get -s --no-download "${cache_opts[@]}" install "$lab/good.deb" > "$lab/good-plan.txt" 2>&1
cat "$lab/good-plan.txt"
good_actions=$(awk '/^(Inst|Remv|Conf|Purg) / {print $1, $2}' "$lab/good-plan.txt")
[[ $good_actions == $'Inst lab55-demo\nConf lab55-demo' ]] || { printf 'Unexpected simulated plan; stop\n' >&2; exit 1; }
# Bad fixture: unsatisfied dependency expected, not permission to repair.
if apt-get -s --no-download "${cache_opts[@]}" install "$lab/bad.deb" > "$lab/bad-plan.txt" 2>&1; then
  printf 'Unexpected successful dependency resolution; stop\n' >&2; exit 1
else
  bad_status=$?
  cat "$lab/bad-plan.txt"
  [[ $bad_status == 100 ]]
  grep -Fq 'lab55-no-such-dependency-2026' "$lab/bad-plan.txt"
fi
# Independently verify that no fixture package was installed.
if dpkg-query -W lab55-demo; then exit 1
else rc=$?; [[ $rc == 1 ]]; fi
inventory > "$lab/after.tsv"
cmp -s "$lab/before.tsv" "$lab/after.tsv"
printf 'Installed-state inventory unchanged\n'
```

Read the simulated `Inst` (install/unpack), `Conf` (configure) and any `Remv`/`Purg` lines. APT often reports status 100 for errors, not uniquely unsatisfied dependencies; the named missing relationship in the diagnostic and absence of planned success are additional evidence. A simulated package action is not executed. Compare the sorted before/after inventory and absence of the fixture record, which disambiguates output from state. Do not blindly apply this parser to an arbitrary real transaction. Review full plan output; this fixture intentionally has a narrow action set.

### Additional bounded failure test: digest and version contract

```bash
# A disposable local copy of a tiny known package; never parse/extract it after corruption.
cp -- "$lab/good.deb" "$lab/corrupt.deb"
truncate -s 12 "$lab/corrupt.deb"
original_hash=$(sha256sum "$lab/good.deb"); original_hash=${original_hash%% *}
corrupt_hash=$(sha256sum "$lab/corrupt.deb"); corrupt_hash=${corrupt_hash%% *}
[[ $original_hash != "$corrupt_hash" ]]
(cd "$lab"; sha256sum --strict -c artifacts.sha256)
# The wrong version is parseable and the original is still valid.
[[ $(dpkg-deb -f "$lab/bad.deb" Version) != $(dpkg-deb -f "$lab/good.deb" Version) ]]
cmp -s "$lab/expected.txt" "$marker"
printf 'Corrupted copy rejected; original artifact and marker preserved\n'
```

The wrong version is not necessarily malicious or defective in real operations. It fails a particular approved contract. A valid archive with the wrong version or dependency set is not interchangeable with the expected artifact. A digest from the same untrusted source would not solve this problem. Here the independently generated reference is appropriate for this self-created fixture, but is not a signature or a trusted repository index. Do not attempt to repair the corrupted archive; retain the intact original and reject the copy.

## 7. Activity E — live guest transaction approval and trusted package installation (V)

**Mandatory live gate:** this activity requires a separately approved disposable VM. The offline blocks do not demonstrate live installation. If no suitable guest, functioning official repositories, network approval, snapshot or recovery console is available, mark the live gate P. Do not improvise by running on your current host. The suggested utility is GNU Hello (`hello` in the Debian-family repository where available); it is a small ordinary command-line demonstration with no intended service. The actual candidate, dependencies and size are distribution- and release-dependent. If it is already installed, held, unavailable or requires unexpected dependency changes, stop and ask the mentor to select an approved equivalent with a deterministic smoke test; do not uninstall preexisting software to manufacture an absent baseline.

### E1. Admit the guest and record a recovery baseline

Before the first write, record the approved guest identifier (redacted), distro release, architecture, snapshot identifier and time, recovery-console access, package-manager version, clock sanity, free space for `/`, `/var` and temporary/cache locations, and availability of a recovery image. Check that no other package transaction or automatic update is in progress. Use the VM management interface to create and verify the snapshot; do not treat an untested snapshot as a guaranteed backup. The operator and reviewer confirm the guest target independently, especially when the shell is remote. Keep evidence outside the VM in a permitted location before reverting it. The live commands below are individual reference steps, not a single script. Do not type the word `PACKAGE` as a literal argument; this runbook uses `hello` only after approval.

| Baseline item | Verification method / required record |
|---|---|
| Supported guest release | OS release fields and trusted vendor support policy |
| Exact package name | `apt-cache policy hello` and `dpkg-query` result, not just binary name |
| No residual or installed fixture record | Query package status; if residual exists, stop/replan |
| Installed inventory | Sorted package/version/architecture/status fields saved privately |
| Existing binary or shell alias | `type -a hello` if present; unexpected binary stops the plan |
| Space and inodes | `df -h / /var /tmp` and `df -i / /var /tmp` with mount scope |
| Package database health | `dpkg --audit` and a reviewed dependency-health query; no repair |
| Backup/recovery | Verified snapshot and independent console; known rollback trigger |
| Authorized source policy | Completed source-review record from Activity A |

In the approved guest create a private evidence directory under mentor-approved local scratch with mode 0700. The baseline inventory command used earlier may be repeated there; use a new filename and verify file type, ownership and status. Do not copy the whole package database or protected configuration to shared evidence. Inspect audit output: an empty successful result is not the same as an unsuccessful command. If the system is broken or a transaction is active, defer to the responsible administrator; this lab does not include package-database repair.

### E2. Refresh approved repository metadata (first supervised write)

A metadata refresh writes package-index state, may contact the network and may invoke configured hooks. It does not by itself install normal package upgrades, but it is not a read-only operation. The mentor confirms all configured sources are supported and allowed, not just the one containing Hello, and that release/key policy, expected traffic and space budgets are acceptable. Review actual local APT manual for supported options. With the ordinary user in the explicitly approved guest only, the operator may run this individual command after approval:

```text
sudo apt-get update
```

This intentionally does not include automatic confirmation or a signature bypass. Where supported, the mentor may choose the documented `--error-on=any` option to make any update error fatal, but still reviews warnings. Record status immediately and inspect complete output. A successful return can coexist with warnings or reused stale indexes; if any source fails, index freshness is uncertain or authentication/release change is reported, stop. Never proceed with unresolved warnings. Record before and after timestamp/evidence for the required authenticated indexes. Do not use `apt upgrade`, `full-upgrade`, `dist-upgrade` or an indiscriminate package refresh of another environment. If cost/size exceeds the approved budget, stop through the normal administrative procedure and consult the mentor; do not kill package-manager processes arbitrarily.

### E3. Discover and review the exact candidate

```text
apt-cache search '^hello$'
apt-cache policy hello
apt-cache show hello
apt-cache depends hello
apt-get -s install hello
```

These read/query/preview steps do not install the package. Use the same approved source state and policy for the real action. As the mentor reviews the plan, compare selected candidate version with the matching metadata stanza (if necessary `apt-cache show hello=APPROVED_VERSION`, replacing the placeholder only after review). `Size` in package index metadata is package download bytes; `Installed-Size` is normally KiB of estimated installed package space. These are not peak scratch-space guarantees. Candidate priority and version rules may differ when pinning or target release settings apply. Do not edit preferences, change holds or force a version to make the lab pass. A normal priority example: version 1.0 at priority 500 and 2.0 at priority 100 can select 1.0, subject to installed-version and downgrade rules. Inspect `apt-cache policy`; signed status alone does not select a version.

A simulation as a normal user can lack access to configuration visible to a privileged process and does not lock the database. The final privileged transaction may differ if state changes. The mentor should compare the approved exact version and complete planned change set immediately before confirming. If any mismatch appears, cancel and replan. Never assume a simulation is a guarantee of the actual transaction. Keep the plan bounded to one utility and reviewed necessary dependencies; prohibit changes to existing package versions or removals for this introductory lab. The approval record should contain all additions (including dependencies), their versions, origin, architecture, download size, installed-size estimate, expected configuration side effects, protected packages, rollback trigger and functional test.

### E4. Quantitative transaction planning (I/S)

Illustrative values only, not the current Hello package metadata: package A download 160 KiB, installed estimate 450 KiB; new dependency B download 80 KiB, installed estimate 200 KiB. Existing dependency C is already installed and unchanged. Then expected additional downloads are 240 KiB = 245,760 bytes, and nominal installed-size growth is 650 KiB = 665,600 bytes. If retained download cache and installed files share the same filesystem, a conservative additive budget begins at 890 KiB before temporary staging, metadata, logs and reserve. Suppose 2 MiB = 2,048 KiB is reserved for this toy transaction's extra work and 4 MiB is available: modeled required capacity is 2,938 KiB, leaving 1,158 KiB. It is a preliminary screen, not a promise of actual peak usage; on separate mounts budget each independently. Real refresh metadata may greatly exceed the package payload. Include enough space for VM snapshot copy-on-write growth at the hypervisor layer too.

| Plan field | Expected | Observed / approved |
|---|---|---|
| New package name/version/architecture | One approved utility and exact version | |
| New dependency list | Every addition explicitly approved | |
| Existing package upgrades/removals | Zero | |
| Download bytes and installed estimate | Within approved budget | |
| Repository authentication | Existing approved policy, no bypass | |
| Required service/reboot changes | None expected; stop for surprise | |
| Human approval | Signed-off transaction; no automatic yes | |

### E5. Apply only the approved transaction

Once E1–E4 are satisfied, the mentor authorizes the individual command below. The version placeholder is an instruction to construct the exact reviewed argument, not a literal command to run. For example, if the real candidate is `X`, the argument is `hello=X` (use the actual complete version, including epoch/revision if present). Do not copy an illustrative version from this document. If exact-version selection cannot be approved or available candidate changes, stop.

```text
sudo apt-get install 'hello=APPROVED_VERSION'
```

Inspect the final interactive plan, including the total additions, package versions (where shown), size and any proposed changes. Confirm only if it matches the reviewed plan; otherwise respond no and re-evaluate. APT may not prompt for all no-change cases, which is why preflight requires an absent package. Do not supply `-y`, allow unauthenticated packages, force dependency repairs or proceed after warnings. Package installation can execute maintainer scripts and triggers as privileged operations; do not treat a small utility as risk-free. Record actual status and sanitized transaction summary. If an unexpected service restart, configuration prompt, failure or partial install occurs, stop and use the recovery decision in Activity F. Never use repeated force flags to override a failing package manager.

### E6. Verify installation independently

First query the package database:

```text
dpkg-query -W -f='${Package}\t${Version}\t${Architecture}\t${Status}\n' hello
dpkg-query -L hello
dpkg-query -S /usr/bin/hello
```

The expected installed state is `install ok installed` and the exact approved version. For the usual Debian GNU Hello package, `/usr/bin/hello` is the intended executable; verify with the installed package file list and owner query before executing it. If the approved variant uses a different path, adapt the contract before execution. An alias, shell function or earlier binary on PATH could hide the installed program; do not rely on `which` or an ambiguous `hello` invocation. Run the exact verified path as ordinary user:

```text
LC_ALL=C /usr/bin/hello --version
LC_ALL=C /usr/bin/hello
```

For GNU Hello, the first command should identify GNU Hello and its upstream program version, which may differ from the Debian package revision. The second should return status 0 and the literal line `Hello, world!` in the C locale. Capture status and exact stdout (including newline for byte-level check) in a new private evidence file and compare against a separately written literal expected line using `cmp`. Do not execute unknown package binaries as root. A zero status and wrong output is a failure. A version string alone does not establish correct function or trusted provenance. Confirm the file belongs to the expected package, database status/version are correct and output matches. `dpkg-query -S` is database ownership evidence, not a cryptographic proof that the file has not been modified; stronger integrity checks require a trusted artifact reference and applicable tooling.

Capture a second sorted full inventory privately. Use `diff -u` to compare with the baseline; distinguish status 0 (same), 1 (different), greater than 1 (trouble). For this real installation, differences are expected, but must consist only of reviewed additions and related expected status changes; verify protected package versions and installed states remain identical. Verify disk usage within scope, check package audit and any relevant service/reboot indicators according to distribution policy. No service change is expected for Hello; unexpected changes require investigation. A successful install alone is not acceptance.

## 8. Activity F — controlled removal, rollback and RPM comparison (V/S)

### F1. Removal is a separate transaction

Do not remove anything from the baseline. If the approved utility was absent before and installed by you, controlled removal may be appropriate. Review its reverse dependencies and actual plan. APT may propose extra removals; stop if any unrelated or preexisting package would be affected. Do not run `autoremove`, broad purge or wildcard removal. Use the following only after separate removal approval:

```text
apt-cache rdepends hello
apt-get -s remove hello
sudo apt-get remove hello
```

The first is a metadata query, not proof all reverse dependencies are actually installed. Inspect the complete simulation and the final prompt; confirm only the allowed plan. Check the actual status afterward: `dpkg-query -W` may report `deinstall ok config-files` or no record. Both can be consistent with no longer installed, depending on package contents; the goal is not-installed, not a forced purge. Check the approved executable path no longer belongs to an installed package and is absent if expected. If another owner or unexpected leftover is found, preserve evidence, stop and investigate. Do not delete arbitrary files in `/usr` by hand. Dependencies, auto/manual markers, logs, cache, triggers or configuration side effects can remain after removal. Removal does not restore the pre-change snapshot or all state. Do not use `apt clean` as a blanket cleanup step here.

### F2. Snapshot restoration and failure management

The required end state of the disposable VM is the approved snapshot or a documented disposal authorized by the mentor. Preserve redacted evidence outside it first. Confirm no ongoing transaction before a normal controlled VM shutdown/revert; if the package manager is mid-transaction or the guest is unstable, consult the recovery owner and use the approved VM recovery procedure rather than interrupting blindly. On restart check guest identity, package baseline, absent utility, protected package versions and appropriate functional baseline. A package inventory match does not prove every side effect is undone; the snapshot scope and recovery verification matter. Reverting a guest discards post-snapshot writes; use only when all such writes are approved for disposal. A guest snapshot may not cover external services or attached storage; this lab must not depend on them. If revert fails, stop, preserve diagnostics and escalate rather than claiming successful rollback.

### F3. RPM/DNF paper comparison or approved alternative guest

No second VM is required. If the mentor provides a supported RPM-family guest, inspect local documentation and use the native package manager version. The following comparison is documented/illustrative, not a command sequence for Debian. DNF4 and DNF5 differ; DNF5 uses `dnf5 repo list` and `dnf5 repo info`, while DNF4 uses `dnf repolist` and `dnf repoinfo`. A distribution may expose DNF5 under `dnf`. Read the installed help first. Cache-only options do not make all commands side-effect-free; use approved guest configuration and separate network/cache authorization. Do not import keys or turn off signature checks to make a query work.

| Engineering question | Debian family | RPM family example |
|---|---|---|
| Installed package details | `dpkg-query -W bash` | `rpm -qi bash` |
| Installed files / owner | `dpkg-query -L bash`, `dpkg-query -S PATH` | `rpm -ql bash`, `rpm -qf PATH` |
| Repository discovery | `apt-cache search NAME` | DNF search or `repoquery` |
| Repository inspection | `apt-cache policy`, approved `.sources`/`.list` | DNF4 `repolist` / DNF5 `repo list`, approved `.repo` files |
| Candidate metadata | `apt-cache policy`, `apt-cache show` | `dnf info NAME`, `repoquery` with installed version syntax |
| Preview an install | `apt-get -s install NAME` | `dnf --assumeno install NAME` where supported; review and decline |
| Install / remove | Reviewed interactive APT | Reviewed interactive native DNF |
| Verify package bytes/signature | APT signed repository metadata hash chain | RPM package signature, e.g. `rpm -K FILE` for an approved local RPM, with trusted keys and applicable policy |

DNF's `--assumeno` is not identical to APT `-s`: it answers prompts negatively but repository access, metadata refresh/cache activity and preliminary operations may occur. Do not treat it as a strict dry-run or an offline guarantee. In a guest, review repo and package signature settings separately (`gpgcheck` or version-specific `pkg_gpgcheck` and `repo_gpgcheck`); configured values, trust keys and actual checks matter. RPM records include epoch, version, release and architecture (often described together as EVRA/NEVRA with the name). Use the native comparison rules, not dpkg ordering or string comparison. An RPM query of installed state is not a repository query. DNF transaction history is useful audit evidence but history undo is not a guaranteed rollback; version availability and supported downgrade policy matter. Never downgrade core OS packages for this lab. Record a paper comparison of the Debian transaction to RPM if no authorized second guest is available; mark RPM live work P rather than pretending it was executed.

## 9. Activity G — offline cleanup and evidence preservation (F)

Return to the same offline shell from Activities A–D; do not run this in a guest after changing its package database. Preserve the small sanitized evidence record before cleanup. No package removal is necessary: the offline fixture was never installed. Use a fixed allowlist of created names and types and refuse unknown entries. The following checks assume a private quiescent workspace on approved local storage, not a hostile concurrent writer. A failed guard means stop and inspect; never replace this procedure with recursive forced deletion.

```bash
[[ $lab == /tmp/lab55-packages.* && -d $lab && ! -L $lab ]]
[[ $(stat -c '%u:%a' "$lab") == "$EUID:700" ]]
(cd "$lab"; sha256sum --strict -c artifacts.sha256)
cmp -s "$lab/expected.txt" "$marker"
[[ ! -e $lab/final.tsv && ! -L $lab/final.tsv ]] || exit 64
( set -C; inventory > "$lab/final.tsv" )
cmp -s "$lab/before.tsv" "$lab/final.tsv"
allowed_files=(before.tsv after.tsv final.tsv good.deb bad.deb corrupt.deb artifacts.sha256 expected.txt good-plan.txt bad-plan.txt build/DEBIAN/control build/usr/share/lab55-demo/marker.txt extract/usr/share/lab55-demo/marker.txt)
allowed_dirs=(build build/DEBIAN build/usr build/usr/share build/usr/share/lab55-demo extract extract/usr extract/usr/share extract/usr/share/lab55-demo)
expected_tree=$(printf '%s\n' "${allowed_files[@]}" "${allowed_dirs[@]}" | sort)
actual_tree=$(find "$lab" -mindepth 1 -printf '%P\n' | sort)
[[ $actual_tree == "$expected_tree" ]] || { printf 'Unexpected inventory; stop cleanup\n' >&2; exit 64; }
for name in "${allowed_dirs[@]}"; do
  [[ -d $lab/$name && ! -L $lab/$name && $(stat -c '%u' "$lab/$name") == "$EUID" ]] || exit 64
done
for name in "${allowed_files[@]}"; do
  [[ -f $lab/$name && ! -L $lab/$name && $(stat -c '%u:%h' "$lab/$name") == "$EUID:1" ]] || exit 64
done
for name in "${allowed_files[@]}"; do rm -- "$lab/$name"; done
rmdir -- "$lab/build/DEBIAN" "$lab/build/usr/share/lab55-demo" "$lab/build/usr/share" "$lab/build/usr" "$lab/build" \
  "$lab/extract/usr/share/lab55-demo" "$lab/extract/usr/share" "$lab/extract/usr" "$lab/extract" "$lab"
[[ ! -e $lab && ! -L $lab ]]
printf 'Offline fixture removed; selected installed inventory unchanged\n'
```

The final inventory file must not already exist; noclobber adds a safeguard against replacing an existing regular file. The inventory comparison and artifact checks precede deletion. A mismatch must be investigated, not suppressed. If the block terminates before removing entries, the mentor can examine the exact fixture names and recover any needed evidence. If partial cleanup occurred, construct a new explicit remaining-inventory plan and verify each object before removal; do not rerun the original block assuming all names remain. The fixed name list and private parent do not defend against a privileged concurrent attacker or nested mounts; admission excludes these conditions. This lab never deletes actual package-manager files or caches.

## 10. Troubleshooting and engineering judgment

Use the evidence chain rather than guessing. The following cases are simulations; do not create a broken package database or insecure repository to reproduce them.

| Symptom | Evidence to inspect | Safe decision |
|---|---|---|
| `Unable to locate package` | Release, sources, enabled components, index freshness, query status | Verify official metadata in approved guest; no random repository |
| Package known but no candidate | `apt-cache policy`, architecture, pins, holds, release | Investigate policy and support; do not force |
| Signature or key error | Exact redacted error, trusted source and clock, approved key provenance | Stop; escalate to repository owner |
| Missing dependency | Full plan, relation/version, installed state, available metadata | Replan against approved sources; never force install |
| Upgrade/removal surprise | Compare actual plan with approved change set | Cancel, record discrepancy, request review |
| Lock busy | Existing legitimate transaction, responsible administrator | Wait for approved completion; never delete lock files |
| Disk or inode insufficiency | Path-specific df and mount identity, refresh budget | Defer; request authorized capacity remediation |
| Query reports installed but utility fails | Status/version, file list, exact executable path, exit status and actual output | Hold acceptance; inspect symptoms and recover guest |
| Removal leaves files | Residual config state, package ownership, snapshot scope | Do not delete manually; revert disposable guest |

**Case 1 — stale cache:** A workstation reports Bash as both installed and candidate, with only the local status database listed. Hello search returns no rows. This supports only a local cache observation. It does not establish repository absence or current security status. Check source and index freshness in an approved guest; avoid treating an empty query as proof of global unavailability.

**Case 2 — dependency drift:** The reviewed transaction adds one utility and one dependency. At the interactive prompt it also proposes upgrading a core library and removing another package. The original approval no longer applies. Cancel before confirmation, preserve the changed plan, compare versions, metadata and policy, then obtain a new approved plan or choose another candidate. Do not accept because the requested package is small.

**Case 3 — trust failure:** An official-looking HTTPS mirror produces an unexpected signing-key error. Transport encryption is not the archive trust root. Confirm the source and keys through the distribution's official channel and review system time and release status. Do not mark a source trusted manually, disable checks or accept a random key fingerprint from the same failing source.

**Case 4 — incomplete acceptance:** dpkg says `install ok installed` and the program's version prints correctly, but its functional marker differs from the approved output. Check exact executable ownership/path, locale, arguments and baseline. The package database is not an application health test. Preserve evidence; in a disposable guest, rollback according to the plan if the discrepancy cannot be resolved safely.

**Case 5 — rollback misconception:** The package was removed but the metadata cache and newly pulled dependencies remain. That is not surprising: removal and restoration have different objectives. Verify the snapshot scope and restore the guest, preserving the evidence outside it first. Do not remove unrelated packages automatically to force inventory equality.

### Engineering relevance and boundaries

For AI engineering, system package provenance matters for compilers, CUDA-related prerequisites, native libraries and dataset utilities. A Python environment does not isolate every system library or driver, and `pip` is not a substitute for the distribution's package manager. For data engineering, predictable versions and approved repositories reduce drift across workers. For SRE and DevOps, plan review, signed metadata, immutable base images, smoke tests and reversible changes support reliable provisioning. For software engineering, package ownership and executable identity help debug PATH shadowing and native dependencies. For security engineering, a trusted repository is one supply-chain control, not proof of safety; inventory, vulnerability handling and reproducibility still matter. Do not introduce GPU drivers, production patching, container builds, advanced supply-chain signing, fleet automation or Python dependency management into this bounded lab; those have their own curriculum owners.

## 11. Independent practical exercises and reasoning

Complete these after the guided work. Predict each result before executing. Do not use the guided outputs as your evidence or modify the original fixture after cleanup. Ask for a separate mentor-approved fresh fixture/environment. Independent work must remain under the same budgets and authorization. No complete solutions are provided.

1. **Inventory comparison:** pick one different already-installed approved harmless package. Record local database status, architecture, candidate and known origins. Explain what can and cannot be inferred if indexes are unavailable.
2. **Version ordering:** build a new bounded self-authored package fixture with a changed Debian revision and a changed literal marker. Use native version comparison, independently declared expected bytes and package metadata checks. Never install it.
3. **Dependency variant:** change one synthetic dependency to a deliberately unavailable unique name, predict the plan status and diagnostic; verify before/after inventory with no live transaction.
4. **Source-review variation:** review two redacted fictional source records, one with an unexpected suite and one with an unapproved key scope. Identify which gate fails and what independent evidence you would request. Do not edit system sources.
5. **Budget and acceptance plan:** choose a different approved small absent utility in the disposable guest, calculate package and dependency space, write the functional test and approval criteria before performing the supervised transaction. If no approved guest is available, keep this P.
6. **Recovery drill:** in the approved VM review removal of only the newly installed utility, compare post-removal and original baseline, preserve evidence and verify snapshot restoration. If unavailable, write a recovery plan and label it S/P, not actual execution.

Answer without consulting your notes first, then verify against local documentation and evidence:

- What does an installed package record tell you that an APT repository index cannot, and vice versa?
- Why can the candidate equal the installed version when no repository index exists?
- Why is a signed repository not equivalent to an individual signed `.deb` or vulnerability-free package?
- What is the difference between `apt-get update`, a simulation and an installation?
- Why is the architecture value `all` appropriate for the synthetic fixture, but not necessarily for a native executable?
- Why can an already satisfied dependency reduce new download requirements without reducing the dependency list?
- Why should a reviewer inspect proposed removals, upgrades and configurations, not only the requested package?
- Why is `dpkg-deb -x` not installation, even if a file appears under a path named `usr` in the fixture?
- What independent observations distinguish an actual successful install from a zero-change transaction?
- Why do content hashes not independently establish origin if the expected hash came from the same untrusted source?
- What remains after a package removal, and why is a snapshot still needed?
- Why is DNF's declined confirmation not the same as a guaranteed offline APT simulation?
- How would you distinguish download bytes, estimated installed growth and peak transaction space when the cache and target filesystem are on different mounts?

## 12. Deliverables, evidence, acceptance and mastery

Submit a private evidence sheet with the following columns. Every observed result includes exact command or approved action, status, relevant redacted output, expected state, independent oracle, discrepancy, recovery and final cleanup status. Record local OS, utility versions and environment class. Keep raw sensitive data in approved private storage; do not upload full inventory or credential-bearing configuration. Separate offline rehearsal and live transaction records.

| Evidence item | Expected | Actual (E/P) | Independent check | Status / follow-up |
|---|---|---|---|---|
| Distribution and manager | Native supported Debian-family | | OS release and architecture | |
| Installed vs candidate | Correct distinction | | Database and policy | |
| Source and trust review | Supported signed sources, scoped approval | | Mentor reviewed source/key policy | |
| Good synthetic package | 1.0-1, all, Bash dependency, 12-byte marker | | Literal contract, digest and cmp | |
| Bad dependency plan | Rejected | | Named relation and status | |
| Offline inventory | No changes | | Sorted before/after exact comparison | |
| Live approved package plan | Absent utility, exact candidate, reviewed additions | | Approved change set | |
| Actual installed state | Exact version and installed status | | dpkg-query, file ownership | |
| Functional smoke test | Expected exact output and status | | Literal expected marker | |
| Removal/revert | No unintended changes; restored guest baseline | | Post-recovery inventory and functional checks | |
| Cleanup | Only synthetic resources removed | | Final inventory and path absence | |

Use the following gates as a rubric, not a substitute for evidence. All required gates must pass for full laboratory mastery. A blocked live gate stays pending, even if every simulation passes.

| Gate | Acceptance requirement |
|---|---|
| A0 Safety admission | Read lab overview; authorize ordinary-user environment and separate disposable VM; verified recovery access, source and budgets |
| A1 Environment and repository observations | Correct distro/manager, installed/candidate distinction, redacted trust assessment |
| A2 Fixture metadata and integrity | Both artifact identities, hashes, extracted bytes and types verified; no package record |
| A3 Solver and failure discrimination | Correct good plan, named missing dependency, negative digest test, stable database inventory |
| A4 Live transaction approval | Supported source, verified metadata refresh, exact candidate and approved dependencies/space, no bypass or unapproved changes |
| A5 Actual install and functional acceptance | New installed package record with exact version; expected owned binary and smoke-test output; protected baseline |
| A6 Controlled removal/recovery | Reviewed removal when appropriate, verified snapshot restore or authorized disposal; no mistaken rollback claim |
| A7 Evidence and cleanup | Redacted complete records, fixture-only cleanup and explicit unresolved issues |
| A8 Independent mastery | New practical variation predicted, verified and explained without copying guided results |

Suggested review sequence: mentor checks A0 first (unsafe execution invalidates acceptance), then reviews artifacts and actual results against the predeclared contract. Ask the learner to explain why a signed repository, a solver plan, an installed record and functional output are four distinct pieces of evidence. Have them identify a hypothetical incorrect source, a changed dependency plan and a wrong output, and explain stop/recovery decisions without notes. Mark the independent task accepted only after the learner performs it and can defend decisions. If live installation or recovery is unavailable, record the precise blocker and schedule supervised completion in a later authorized session; no simulation-only mastery.

## 13. Curriculum continuation

This lab consolidates SC05 and prepares you to investigate real services in [Lab 06 — Systemd service status and journal investigation](06-systemd-service-status-and-journal-investigation.md). Reuse the baseline, authorization, negative tests, independent functional acceptance and recovery principles; the next lab owns service state and journal diagnosis. This lab does not authorize installing additional services, changing systemd units or performing operating-system patching. Revisit the [module roadmap/navigation](../README.md) when available. Retain the original file order and do not advance on the basis of a generated file or author-side test alone.
