# Official Linux Reference and Documentation Register

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `00-Stage-1-Overview/`  
**Subcategory:** `SC02-Command-References-and-Safe-Execution/`  
**Version:** 1.0 review candidate | **Register checked:** 2026-12-04

## 1. Purpose and learning outcomes

This is the central documentation navigation reference for the entire Linux Fundamentals stage. It teaches you to find the specification, implementation manual, distribution guidance and local evidence needed for a particular engineering task. It is not an installation manifest, a collection of commands to execute, or a substitute for the individual operational lessons.

After using it, you should be able to distinguish a kernel interface from a shell builtin, external executable, service configuration and protocol specification; find documentation for your installed implementation; interpret the synopsis and exit status; reconcile conflicting documentation; record the source version and applicable environment; identify when a capability is absent or access is denied; and verify a small safe example independently. These are foundational engineering competencies, not proof of production administration readiness.

Start with the [learning plan](../SC01-Learning-Planning-Prerequisites-and-Stage-Transition/learning-plan.md), [lab setup](../SC01-Learning-Planning-Prerequisites-and-Stage-Transition/prerequisites-and-linux-lab-setup.md) and [stage transition](../SC01-Learning-Planning-Prerequisites-and-Stage-Transition/stage-0-to-stage-1-transition.md). Use the [command matrix](command-reference-and-installation-matrix.md) to identify candidate tools, not to assume package ownership. Before running anything follow the admission and safety requirements in those files and the [safe-command execution policy](safe-command-execution-policy.md) when available. Use the [progress tracker](../SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md) to record evidence. Links to not-yet-authored curriculum files are navigation targets, not claims that those files are complete.

## 2. Understand what each source can establish

| Source type | What it answers | What it cannot prove |
|---|---|---|
| POSIX or protocol specification | Required interoperable behavior within its defined scope | GNU extensions, package names, actual host configuration |
| Upstream project manual | Intended behavior of a particular implementation and release | Installed binary identity, downstream patches, authorization |
| Kernel documentation and Linux man-pages | Kernel interfaces and Linux-specific semantics | All user-space command behavior or every vendor feature |
| Distribution documentation and package catalog | Distribution integration, repositories, release and architecture-specific package contents | A binary is actually installed, reachable in PATH or usable |
| Installed manual, help and version | Local documentation, implementation and available options | Actual successful execution, operational safety, permissions |
| Approved independent execution | Observed behavior under stated conditions | Universal compatibility or production readiness |

Choose the source according to the question. For a local command, identify the exact implementation and version first; use the installed manual and matching upstream docs. For packaging, prefer the actual release's repository metadata and distribution guidance. For portability, consult POSIX first and identify extensions explicitly. For protocols, consult the relevant RFC and updates; a tool manual explains how the tool uses the protocol. For kernel, device or cloud/WSL capabilities, match the running kernel, driver, platform and permissions. Where these conflict, investigate the version and target before using any command. A locally installed manual can also be stale or belong to a different binary. Do not resolve ambiguity by executing a high-risk command.

## 3. How to find, read and independently verify a reference

### 3.1 Identify the environment

In a previously admitted Bash lab, as an ordinary user, inspect only the necessary metadata. Stop if root or the environment is not authorized. No installation is required.

```bash
id -u
uname -srm
cat /etc/os-release
bash --version
type -a cd ls
command -v ls
```

A UID of 0 means stop live practice. Distribution release, kernel version and Bash version identify different layers. `type -a` can reveal shadowing by functions, aliases and several executables. Never publish full home paths, host names, or identifiers without redaction. `command -v` only establishes resolution; it does not execute or authenticate a program.

### 3.2 Builtins, external commands and manual sections

```bash
help cd
help printf
type -a printf
command -v man
```

A shell builtin is implemented inside the shell. An external utility is a separate executable; some names have both forms. Bash `help` describes its own builtins. `man` may not be installed, and manuals may be omitted in minimal containers. Missing docs are not proof that a command is missing. For a GNU external utility whose identity is already known, e.g. GNU `ls`, `ls --help` and `ls --version` are useful; do not assume every program accepts those flags. Do not invoke an unknown program just to ask its version.

| Section | Typical purpose | Lookup example |
|---|---|---|
| 1 | User commands and programs | `man 1 ls` |
| 2 | System calls | `man 2 open` |
| 3 | Library functions | `man 3 printf` |
| 4 | Devices and special files | `man 4 null` |
| 5 | File formats and configuration | `man 5 fstab` |
| 6 | Games | Usually not required here |
| 7 | Conventions, protocols and overviews | `man 7 signal` |
| 8 | Administrative tools | `man 8 ip` |

Section numbering is a convention, not a privilege guarantee. Use `man -a name` to see matching pages sequentially, `man -f name` or `whatis name` for brief descriptions, `man -k keyword` or `apropos keyword` for indexed searches, and `info` for GNU structured manuals if installed. A missing or stale manual index can cause search failures. `man -w` can show the selected manual path. Read the corresponding section in M03 for installed-option differences. With a usual `less` pager, `/word` searches, `n` moves to the next match, and `q` exits. Pager features differ; never use shell escapes or editors on untrusted files merely to learn navigation.

Read NAME, SYNOPSIS, DESCRIPTION, OPTIONS, EXIT STATUS, ENVIRONMENT, FILES, NOTES, BUGS, SEE ALSO and version or colophon where available. Synopsis brackets normally denote optional elements, ellipses repetitions and uppercase placeholders operands; do not literally type the brackets or placeholder names unless specified. For `ls [OPTION]... [FILE]...`, `ls` is the program, `-l` an option, and a path is an operand. `--` terminates options only when the documented implementation supports it. The synopsis does not promise permission or safety.

### 3.3 Version-aware workflow

1. Write the exact question and the relevant curriculum file/lesson number.
2. Identify environment, shell, resolved command, intended implementation and actual version. If external, establish installed provider with the distribution's package tools; use File 04's workflow and do not trust candidate packages alone.
3. Choose a register ID below, then the matching version, command page or section. For a local manual, search the exact command; for a configuration file, use its section 5 reference. If the register is an upstream repository, use the release tag's docs/man pages, not an arbitrary branch or issue comment.
4. Cross-check a second relevant source: e.g. local manual against project manual, actual package catalog against local ownership, or protocol RFC against client documentation. For an implementation-specific feature, an unrelated blog is not a second authoritative source.
5. Inspect flags, defaults, privilege, side effects, input/output, status, environment, version and dependencies. Establish expected result and how to stop/recover before execution.
6. Test only a small admitted operation using synthetic inputs and actual non-root identity. A documented option does not authorize execution. If hardware, permissions or network are missing, record theory/simulation only; do not fabricate observed output.
7. Record source title, maintaining project, URL or local manual section, selected release/commit, review date, evidence class, actual outcome, discrepancies and next action. Repeat whenever the environment changes.

### 3.4 Detect unreliable or outdated documentation

An official-looking domain is not enough: verify the owning project's homepage links to the documentation, the release selector matches your tool, and the section actually answers your question. Distinguish release documentation from `latest`, `master`, development branches, community mirrors and historical manuals. Prefer a fixed version or release tag in a reproducible runbook. A newer upstream flag may not exist in a long-term-support distribution. A vendor guide for one OS is not a portable procedure for another. An inaccessible page is not evidence of invalidity; use a matching installed manual or official release index and retain the access limitation. Do not disable certificate validation, signature verification, security controls or browser protections to retrieve a resource. Do not paste commands from search snippets or AI responses without checking the original documentation and their effects.

## 4. Documentation catalog

IDs are stable navigation labels for this file only. Modules use original numeric prefixes 00–06; exact subcategories appear in §5. **R** = the named online entry was retrieved during the register check (an index/selector/project page counts only as such); **U** = direct retrieval unavailable or denied; use the noted fallback and recheck before depending on that URL. R does not mean every linked child page or installed-version claim has been verified. All links are for consultation, not blanket authorization to execute examples. Local manuals, help and release-specific docs remain the final implementation check.
### 4.1 Kernel and system interfaces

| ID / documentation | Maintainer | Technical scope | Module | Applicability / recommended usage | Access |
|---|---|---|---|---|---|
| K01 — [Linux kernel documentation](https://docs.kernel.org/) | Linux kernel community | Kernel, administration, userspace ABI, security | 00–06 | Select installed kernel series; not a distribution manual | R |
| K02 — [The /proc Filesystem](https://docs.kernel.org/filesystems/proc.html) | Linux kernel community | Process and system counters, procfs | 02,05,06 | Only authorized readable entries; not all fields exist | R |
| K03 — [Control Group v2](https://docs.kernel.org/admin-guide/cgroup-v2.html) | Linux kernel community | Controllers, limits, memory events, resource accounting | 02,05,06 | v2 only; check actual cgroup hierarchy | R |
| K04 — [Pressure Stall Information](https://docs.kernel.org/accounting/psi.html) | Linux kernel community | CPU, memory and I/O pressure | 05,06 | Kernel/config dependent; distinguish pressure from utilization | R |
| K05 — [Perf events and tool security](https://docs.kernel.org/admin-guide/perf-security.html) | Linux kernel community | Performance counter access and privilege | 05,06 | Kernel policy and PMU access vary; do not weaken restrictions | R |
| K06 — [Memory management concepts](https://docs.kernel.org/admin-guide/mm/concepts.html) | Linux kernel community | Virtual memory, paging, caches, NUMA | 05 | Concepts rather than exact local capacity | R |

### 4.2 Manual page discovery

| ID / documentation | Maintainer | Technical scope | Module | Applicability / recommended usage | Access |
|---|---|---|---|---|---|
| M01 — [Linux man-pages project](https://www.kernel.org/doc/man-pages/) | Linux man-pages maintainers | Linux userspace interfaces and system calls | 01–06 | Project home, not all external command manuals | R |
| M02 — [Linux man pages online](https://man7.org/linux/man-pages/) | Michael Kerrisk / contributing upstream projects | Searchable manual collection by section and project | 00–06 | Rendering may be newer than installed tool; read COLOPHON | R |
| M03 — [man(1)](https://man7.org/linux/man-pages/man1/man.1.html) | man-db project, via man7 | Manual section, search, paging | 00,01 | Check installed man implementation | R |
| M04 — [Debian Manpages](https://manpages.debian.org/) | Debian project | Release and package-specific manuals | 00–06 | Choose actual Debian suite; not Ubuntu/Fedora package proof | R |
| M05 — [Ubuntu Manpage Repository](https://manpages.ubuntu.com/) | Canonical / Ubuntu | Release-specific installed-package manuals | 00–06 | Use local man or M02 if site unavailable | U |

### 4.3 GNU utilities and Bash

| ID / documentation | Maintainer | Technical scope | Module | Applicability / recommended usage | Access |
|---|---|---|---|---|---|
| G01 — [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html) | GNU Bash maintainers | Builtins, grammar, quoting, expansion, job control, Bash scripting | 00,01,03,06 | Select installed Bash; not POSIX sh generally; fallback G02 | U |
| G02 — [bash(1)](https://man7.org/linux/man-pages/man1/bash.1.html) | GNU Bash maintainers, via man7 | Shell reference and builtin semantics | 00,01,03,06 | Check version; local help is implementation-specific | R |
| G03 — [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/coreutils.html) | GNU Coreutils project | Files, identity, text, date, checksums and utility semantics | 00–06 | GNU implementation; fallback G04/M02/M04 | U |
| G04 — [ls(1)](https://man7.org/linux/man-pages/man1/ls.1.html) | GNU Coreutils project, via man7 | Example of generated GNU command manual | 00,01 | Use corresponding local page for each other Coreutils tool | R |
| G05 — [GNU Findutils project](https://www.gnu.org/software/findutils/) | GNU Findutils | find, xargs | 02,03 | Fallback G06 and local xargs(1) | U |
| G06 — [find(1)](https://man7.org/linux/man-pages/man1/find.1.html) | GNU Findutils, via man7 | Predicates, actions, path and filename semantics | 02,03 | Actions can mutate files; check version and scope | R |
| G07 — [GNU grep project](https://www.gnu.org/software/grep/) | GNU grep | Text search and regex dialects | 03 | Fallback G08 | U |
| G08 — [grep(1)](https://man7.org/linux/man-pages/man1/grep.1.html) | GNU grep, via man7 | Patterns, options and exit status | 03 | Not equivalent to every regex engine | R |
| G09 — [GNU sed project](https://www.gnu.org/software/sed/) | GNU sed | Stream editing and substitution | 03 | Fallback G10 | U |
| G10 — [sed(1)](https://man7.org/linux/man-pages/man1/sed.1.html) | GNU sed, via man7 | Addresses, expressions and substitutions | 03 | In-place flags and behavior vary | R |
| G11 — [GNU AWK project](https://www.gnu.org/software/gawk/) | GNU gawk | Pattern-action and aggregations | 03 | Other awk implementations differ; fallback G12 | U |
| G12 — [gawk(1)](https://man7.org/linux/man-pages/man1/gawk.1.html) | GNU AWK, via man7 | Records, fields, programs and GNU extensions | 03 | Check awk provider before using gawk extensions | R |
| G13 — [GNU tar project](https://www.gnu.org/software/tar/) | GNU tar | Archive format and operations | 02,03 | Fallback G14; extraction not inherently safe | U |
| G14 — [tar(1)](https://man7.org/linux/man-pages/man1/tar.1.html) | GNU tar, via man7 | Archive listing, creation, extraction and status | 02,03 | Match implementation and options | R |
| G15 — [GNU manuals index](https://www.gnu.org/manual/manual.html) | GNU project | Info manuals, diffutils, gzip, binutils, screen, nano, wget, other GNU programs | 01–05 | Fallback installed info and M02/M04; exact project version required | U |

### 4.4 Specifications and protocol standards

| ID / documentation | Maintainer | Technical scope | Module | Applicability / recommended usage | Access |
|---|---|---|---|---|---|
| S01 — [POSIX.1-2024 utilities index](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/contents.html) | The Open Group / IEEE | Portable shell and utility specification, Issue 8 | 01,02,03,06 | Standard is not a GNU extension reference; online retrieval pending | U |
| S02 — [RFC 8259: JSON](https://www.rfc-editor.org/info/rfc8259/) | IETF / RFC Editor | JSON grammar and interoperability | 03,04 | Does not define all JSONL conventions | R |
| S03 — [RFC 4180: CSV](https://www.rfc-editor.org/info/rfc4180/) | IETF / RFC Editor | Common CSV format, quoting and MIME type | 03 | Informational RFC; real dialects differ | R |
| S04 — [YAML 1.2.2 specification](https://yaml.org/spec/1.2.2/) | YAML language working group | YAML syntax and data model | 03 | Parser/version/schema differences | R |
| S05 — [Unicode Standard](https://www.unicode.org/versions/latest/) | Unicode Consortium | Unicode characters and encoding | 01,03 | Select relevant version, do not assume byte count equals character count | R |
| S06 — [RFC 9293: TCP](https://www.rfc-editor.org/info/rfc9293/) | IETF / RFC Editor | TCP protocol fundamentals | 04,05 | Protocol standard not proof of network reachability | R |
| S07 — [RFC 9110: HTTP Semantics](https://datatracker.ietf.org/doc/html/rfc9110) | IETF | HTTP methods, status and request/response semantics | 04,05 | Separate application semantics from transport/TLS | R |
| S08 — [RFC 8446: TLS 1.3](https://datatracker.ietf.org/doc/html/rfc8446) | IETF | TLS handshake and security protocol | 04 | Other TLS versions require their own specifications | R |
| S09 — [RFC 1035: DNS](https://datatracker.ietf.org/doc/html/rfc1035) | IETF | DNS messages and resource records | 04 | Base specification; consult updates and RFC 1034 for concepts | R |

### 4.5 Distribution and package-management documentation

| ID / documentation | Maintainer | Technical scope | Module | Applicability / recommended usage | Access |
|---|---|---|---|---|---|
| D01 — [Ubuntu Server documentation](https://ubuntu.com/server/docs/) | Canonical | Install, administration, firewall, AppArmor, OpenSSH and system operations | 00–06 | Select applicable release and feature; server vs desktop differ | R |
| D02 — [Ubuntu package management](https://ubuntu.com/server/docs/how-to/software/package-management/) | Canonical | APT, package lifecycle and trusted repositories | 00,02 | Check actual release and local metadata | R |
| D03 — [Ubuntu Packages](https://packages.ubuntu.com/) | Ubuntu project | Search release and architecture-specific binary packages/files | 00,02 | Direct retrieval blocked; local APT metadata, D02; do not infer provider | U |
| D04 — [Debian documentation](https://www.debian.org/doc/) | Debian project | Installation, release notes, reference and FAQ | 00–06 | Select installed suite | R |
| D05 — [Debian package catalog](https://packages.debian.org/) | Debian project | Search packages and contents | 00,02 | Select suite and architecture | R |
| D06 — [Fedora documentation](https://docs.fedoraproject.org/en-US/) | Fedora project | Release guidance, system administration and security | 00–06 | Access denied here; D07/D08 and local manuals; do not infer release policy | U |
| D07 — [Fedora Packages](https://packages.fedoraproject.org/) | Fedora project | Package build, file lists, release differences | 00,02 | Confirm exact release, architecture, repository and binary provider | R |
| D08 — [DNF5 documentation](https://dnf5.readthedocs.io/en/latest/) | DNF5 project | Package queries, install, update and transaction semantics | 02 | DNF4 and DNF5 differ; match installed version | R |
| D09 — [RPM documentation](https://rpm.org/docs/) | RPM project | Package queries, installed ownership and signature semantics | 02 | Choose installed RPM series | R |
| D10 — [Red Hat Enterprise Linux documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/) | Red Hat | Enterprise administration, SELinux, storage, networking | 02,04,05 | Select major/minor version; RHEL is not Fedora | R |

### 4.6 Lab and virtualization platforms

| ID / documentation | Maintainer | Technical scope | Module | Applicability / recommended usage | Access |
|---|---|---|---|---|---|
| E01 — [Windows Subsystem for Linux documentation](https://learn.microsoft.com/en-us/windows/wsl/) | Microsoft | Installation, WSL versions, configuration and troubleshooting | 00,01,02,04,05 | WSL build/Windows release and Linux distribution all matter | R |
| E02 — [VirtualBox User Guide 7.2](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/) | Oracle | VM setup, networking, disk isolation, snapshots | 00,02,04 | Observed title page; navigate matching installed release sections | R |
| E03 — [Docker Engine security](https://docs.docker.com/engine/security/) | Docker | Namespaces, capabilities and container isolation | 00,02,04,05 | Container not equivalent to independent VM; no daemon access by default | R |

### 4.7 Administration, security and storage

| ID / documentation | Maintainer | Technical scope | Module | Applicability / recommended usage | Access |
|---|---|---|---|---|---|
| A01 — [util-linux upstream repository](https://github.com/util-linux/util-linux) | util-linux maintainers | Mounts, devices, namespaces, limits, topology and terminal utilities | 01,02,04,05 | Select release tag and corresponding manual; package splits independent | R |
| A02 — [systemd manual index](https://www.freedesktop.org/software/systemd/man/latest/) | systemd project | Units, timers, journal, boot, host identity and resource control | 00,02,04,05 | Latest index may exceed local version; use matching local manual | R |
| A03 — [sudo manuals](https://www.sudo.ws/docs/man/) | Sudo project | Privilege policy and configuration | 02 | Fallback A04/A05; never bypass policy | U |
| A04 — [sudo(8)](https://man7.org/linux/man-pages/man8/sudo.8.html) | Sudo project, via man7 | Privilege execution and options | 02 | Policy and authorization are local | R |
| A05 — [sudoers(5)](https://man7.org/linux/man-pages/man5/sudoers.5.html) | Sudo project, via man7 | Privilege policy syntax and restrictions | 02 | Read only here; edits belong in disposable VM | R |
| A06 — [lvm(8)](https://man7.org/linux/man-pages/man8/lvm.8.html) | LVM2 project, via man7 | Logical volume management entry point | 02 | Virtual disk only in admitted labs; read subcommand manual | R |
| A07 — [cryptsetup(8)](https://man7.org/linux/man-pages/man8/cryptsetup.8.html) | cryptsetup project, via man7 | Encryption and LUKS overview | 02 | Do not run formatting or key changes to learn documentation | R |
| A08 — [rsync documentation](https://rsync.samba.org/documentation.html) | rsync project | Backup, transfer and synchronization | 02,04 | Check versions at both ends, deletion and trailing slash behavior | R |
| A09 — [rsync(1)](https://man7.org/linux/man-pages/man1/rsync.1.html) | rsync project, via man7 | Options and dry-run semantics | 02,04 | Dry run not proof of actual write success | R |
| A10 — [chrony documentation](https://chrony-project.org/documentation.html) | chrony project | NTP daemon, chronyc, config | 02 | Actual service and installed release | R |
| A11 — [SELinux userland project](https://github.com/SELinuxProject/selinux) | SELinux Project | Policy tools and userland | 02 | Read distribution guide D10 and actual policy; no disabling controls | R |
| A12 — [AppArmor Documentation](https://apparmor.net/) | AppArmor project | Profiles, enforcement and diagnosis | 02 | Check actual kernel/distribution integration; D01 | R |
| A13 — [Zstandard project](https://github.com/meta/zstd) | Zstandard maintainers | Compression CLI and release documentation | 02,03 | Choose release-tag manual; avoid decompression resource exhaustion | R |
| A14 — [XZ Utils](https://tukaani.org/xz/) | XZ Utils maintainers | XZ compression and utilities | 02 | Fallback local xz manual/M04; match release security updates | U |

### 4.8 Shell tooling and structured data

| ID / documentation | Maintainer | Technical scope | Module | Applicability / recommended usage | Access |
|---|---|---|---|---|---|
| T01 — [tmux wiki](https://github.com/tmux/tmux/wiki) | tmux project | Terminal multiplexer and sessions | 01,04 | Session permissions and local version | R |
| T02 — [GNU nano documentation](https://www.nano-editor.org/docs.php) | GNU nano project | Terminal editing | 01 | Fallback local nano manual/G15 | U |
| T03 — [Vim help files](https://vimhelp.org/) | Vim project help, rendered by vimhelp.org | Modes, editing and help | 01 | Online rendering may differ; local :help takes priority | R |
| T04 — [ShellCheck upstream project](https://github.com/koalaman/shellcheck) | ShellCheck maintainers | Shell script static analysis | 01,06 | Lint is not runtime proof; choose correct shell dialect | R |
| T05 — [Python documentation](https://docs.python.org/3/) | Python Software Foundation | When scripting or structured parsing is better in Python | 01,03 | Select installed Python release; detailed coding deferred | R |
| T06 — [ripgrep upstream project](https://github.com/BurntSushi/ripgrep) | ripgrep maintainers | Regex and recursive search | 03 | Respect ignore and hidden-file defaults; match release | R |
| T07 — [csvkit documentation](https://csvkit.readthedocs.io/en/latest/) | csvkit maintainers | CSV utilities and dialect handling | 03 | Select matching release; not interchangeable with cut | R |
| T08 — [Miller documentation](https://miller.readthedocs.io/en/latest/) | Miller maintainers | Structured record transforms | 03 | Match major version and selected input format | R |
| T09 — [jq manual](https://jqlang.org/manual/) | jq project | JSON and JSONL filters, types and status | 03,04 | Select installed version; streaming and null semantics | R |
| T10 — [Go yq documentation](https://mikefarah.gitbook.io/yq) | Mike Farah / yq contributors | YAML-oriented Go yq CLI | 03 | Not the Python jq-wrapper; inspect provider | R |
| T11 — [Python yq documentation](https://kislyuk.github.io/yq/) | Andrey Kislyuk / yq contributors | YAML/XML/TOML conversion to jq filters | 03 | Requires matching jq; flags differ from Go yq | R |

### 4.9 Networking and remote access

| ID / documentation | Maintainer | Technical scope | Module | Applicability / recommended usage | Access |
|---|---|---|---|---|---|
| N01 — [OpenSSH manual index](https://www.openssh.org/manual.html) | OpenSSH project | ssh, sshd, keys, configs, SCP, SFTP, agents | 02,04 | Online OpenBSD pages reflect development version; Linux package may differ | R |
| N02 — [curl command-line manual](https://curl.se/docs/manpage.html) | curl project | HTTP, TLS, proxies, retries and timeout options | 00,04,05 | Choose local version and TLS backend; no secrets in evidence | R |
| N03 — [OpenSSL documentation selector](https://docs.openssl.org/) | OpenSSL project | TLS and certificate tools | 04 | Selector redirects to master; use installed release, not master by default | R |
| N04 — [iproute2 release archive](https://www.kernel.org/pub/linux/utils/net/iproute2/) | Linux iproute2 maintainers | Upstream release artifacts and version selection | 04,05 | Archive is not itself command manual; N05/N06 | R |
| N05 — [ip(8)](https://man7.org/linux/man-pages/man8/ip.8.html) | iproute2 project, via man7 | Network link, address, route and namespace operations | 04 | Read specific object manual; state changes need authorization | R |
| N06 — [ss(8)](https://man7.org/linux/man-pages/man8/ss.8.html) | iproute2 project, via man7 | Socket and listening-port inspection | 04,05 | Namespace and privilege limit visibility | R |
| N07 — [NetworkManager documentation](https://networkmanager.dev/docs/) | NetworkManager project | NetworkManager and nmcli | 04 | Running manager and profile ownership required | R |
| N08 — [BIND 9 ARM](https://bind9.readthedocs.io/en/latest/) | Internet Systems Consortium | DNS and dig/host/nslookup references | 04 | Observed latest may be development docs; select installed BIND release | R |
| N09 — [firewalld documentation](https://firewalld.org/documentation/) | firewalld project | Zones, runtime/permanent rules and firewall-cmd | 04 | Do not change remote/primary host rules; approved console recovery | R |
| N10 — [nftables wiki](https://wiki.nftables.org/) | Netfilter project | nftables concepts, rules and examples | 04 | Check installed nftables/kernel and actual policy | R |
| N11 — [tcpdump manual](https://man7.org/linux/man-pages/man8/tcpdump.8.html) | tcpdump project, via man7 | Packet capture and filters | 04 | Capture only authorized interfaces; bounded samples, redaction | R |
| N12 — [iperf3 documentation](https://software.es.net/iperf/) | ESnet | Controlled network throughput measurement | 04 | iperf3 not iperf2; approved endpoints and limits | R |

### 4.10 Performance, hardware and accelerators

| ID / documentation | Maintainer | Technical scope | Module | Applicability / recommended usage | Access |
|---|---|---|---|---|---|
| P01 — [procps-ng repository mirror](https://github.com/procps-ng/procps) | procps-ng maintainers | ps, top, free, vmstat, uptime and process tools | 05 | Mirror; use release and local command manual for semantics | R |
| P02 — [sysstat upstream project](https://github.com/sysstat/sysstat) | sysstat maintainers | iostat, mpstat, pidstat, sar | 05 | Version, sampling interval and collector configuration affect metrics | R |
| P03 — [strace project](https://strace.io/) | strace maintainers | System call tracing documentation | 05 | Own process, ptrace restrictions, possible overhead/secrets | R |
| P04 — [strace(1)](https://man7.org/linux/man-pages/man1/strace.1.html) | strace project, via man7 | Trace selection and output | 05 | No unauthorized process attach | R |
| P05 — [perf(1)](https://man7.org/linux/man-pages/man1/perf.1.html) | Linux perf maintainers, via man7 | perf command entry point | 05 | Check perf-stat and matching kernel/tool version; K05 | R |
| P06 — [perf_event_open(2)](https://man7.org/linux/man-pages/man2/perf_event_open.2.html) | Linux man-pages project | Performance event kernel interface | 05 | PMU availability and policy are conditional | R |
| P07 — [hwloc documentation entry](https://www.open-mpi.org/projects/hwloc/) | Open MPI / hwloc project | Hardware topology, lstopo and NUMA | 05 | VM may hide topology; select version | R |
| P08 — [smartmontools](https://www.smartmontools.org/) | smartmontools project | SMART storage health and smartctl | 05 | Access denied here; M04/local smartctl manual; real device access restricted | U |
| P09 — [nvme-cli upstream project](https://github.com/linux-nvme/nvme-cli) | Linux NVMe community | NVMe inventory and health commands | 05 | Device, kernel and plugin support; avoid mutating subcommands | R |
| P10 — [NVIDIA System Management Interface](https://docs.nvidia.com/deploy/nvidia-smi/) | NVIDIA | GPU inventory, sampling, processes and topology | 05 | Driver/GPU/WSL subset; do not use management modes here | R |
| P11 — [AMD SMI documentation](https://rocm.docs.amd.com/projects/amdsmi/en/latest/) | AMD | AMD GPU management and telemetry | 05 | Match driver/runtime and supported devices | R |
| P12 — [AMD ROCm documentation](https://rocm.docs.amd.com/) | AMD | ROCm compatibility and versioned documentation, legacy ROCm SMI | 05 | Use version-specific docs for rocm-smi; not all flags transferable | R |
| P13 — [fio documentation](https://fio.readthedocs.io/en/latest/fio_doc.html) | fio project | Flexible I/O Tester, workload and output semantics | 05 | Check correct executable identity; no benchmark in orientation | R |
| P14 — [stress-ng upstream project](https://github.com/ColinIanKing/stress-ng) | stress-ng maintainers | Stress workload options and limits | 05 | Authorized disposable lab, bounded resource/time budget only | R |


## 5. Curriculum-to-documentation navigation map

Use the original subcategory names below to find the appropriate references. Each entry includes all numbered filenames within that subcategory by number; the exact lesson text is owned by its module. The module 00 entries are unnumbered supporting files. The capstone reuses prior documentation rather than introducing an unrelated toolchain.

### 5.1 `00-Stage-1-Overview/`

| Original subcategory | Entries / lesson numbers | Start with IDs (catalog §4) |
|---|---|---|
| `SC01-Learning-Planning-Prerequisites-and-Stage-Transition/` | 3 entries | D01, E01, E02, G02, K01 |
| `SC02-Command-References-and-Safe-Execution/` | 3 entries | G01, G02, G03, M02, M03, M04, D02, D05, D07 |
| `SC03-Progress-Mastery-and-Role-Readiness/` | 2 entries | M02, K01, D01 |

### 5.2 `01-Linux-Fundamentals-and-Command-Line/`

| Original subcategory | Entries / lesson numbers | Start with IDs (catalog §4) |
|---|---|---|
| `SC01-Linux-Architecture-Environment-and-Command-Basics/` | 6 entries — 01, 02, 03, 04, 05, 06 | K01, G02, G04, M03, D01, E01, E02 |
| `SC02-Filesystem-Navigation-and-Safe-File-Operations/` | 6 entries — 07, 08, 09, 10, 11, 12 | G03, G04, A01, M02 |
| `SC03-Command-Resolution-Expansion-and-Quoting/` | 3 entries — 13, 14, 15 | G01, G02, G03, S01 |
| `SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/` | 4 entries — 16, 17, 18, 19 | G01, G02, G03, S01 |
| `SC05-Shell-Environment-Configuration-and-Productivity/` | 5 entries — 20, 21, 22, 23, 24 | G01, G02, S05 |
| `SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/` | 6 entries — 25, 26, 27, 28, 29, 43 | G02, T01, T02, T03, G15, A01 |
| `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/` | 8 entries — 30, 31, 32, 33, 34, 35, 36, 37 | G01, G02, S01 |
| `SC08-Reliable-Secure-and-Portable-Shell-Scripting/` | 5 entries — 38, 39, 40, 41, 42 | G01, G02, T04, T05, S01 |

### 5.3 `02-Linux-Filesystem-and-System-Administration/`

| Original subcategory | Entries / lesson numbers | Start with IDs (catalog §4) |
|---|---|---|
| `SC01-Filesystem-Architecture-and-File-Search/` | 5 entries — 01, 02, 03, 11, 12 | K01, K02, G05, G06, A01, A02, M04 |
| `SC02-Users-Groups-Permissions-and-Privilege-Management/` | 7 entries — 04, 05, 06, 07, 08, 09, 10 | G03, A01, A03, A04, A05, D01, D10, M04 |
| `SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/` | 6 entries — 13, 14, 15, 16, 17, 18 | A01, A06, K01, D01, D10, M02 |
| `SC04-Archives-Compression-and-Integrity-Verification/` | 5 entries — 19, 20, 21, 22, 23 | G13, G14, G03, G15, A13, A14, M04 |
| `SC05-Package-Management-and-OS-Patching/` | 4 entries — 24, 25, 26, 40 | D02, D03, D04, D05, D06, D07, D08, D09 |
| `SC06-Systemd-Services-and-Logging/` | 5 entries — 27, 28, 29, 30, 47 | A02, D01, M04 |
| `SC07-Scheduled-Jobs-Time-and-Host-Configuration/` | 4 entries — 31, 32, 33, 34 | A02, A10, M04 |
| `SC08-Resource-Limits-Kernel-Parameters-and-Isolation/` | 3 entries — 35, 36, 48 | G02, A01, K03, K02, K01 |
| `SC09-System-Security-Secrets-and-Mandatory-Access-Control/` | 4 entries — 37, 41, 42, 49 | N01, A07, A11, A12, D01, D10 |
| `SC10-Backups-Synchronization-and-Restore/` | 2 entries — 38, 39 | A08, A09, G03 |
| `SC11-System-Boot-Maintenance-and-Recovery/` | 2 entries — 43, 50 | A02, D01, D10 |
| `SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/` | 3 entries — 44, 45, 46 | A01, A06, A02, D01, D10, M04 |

### 5.4 `03-Linux-Text-and-Data-Processing/`

| Original subcategory | Entries / lesson numbers | Start with IDs (catalog §4) |
|---|---|---|
| `SC01-Text-Data-Fundamentals-and-File-Inspection/` | 3 entries — 01, 02, 03 | G03, S05, M04 |
| `SC02-Search-Pattern-Matching-and-Regular-Expressions/` | 4 entries — 04, 05, 06, 07 | G07, G08, T06, S01 |
| `SC03-Field-Extraction-Joins-Sorting-and-Deduplication/` | 4 entries — 08, 09, 10, 11 | G03, S01 |
| `SC04-Text-Transformation-and-Stream-Editing/` | 3 entries — 12, 13, 14 | G09, G10, G03 |
| `SC05-AWK-Data-Processing-and-Aggregation/` | 3 entries — 15, 16, 17 | G11, G12, S01 |
| `SC06-Safe-Bulk-Processing-Stream-Splitting-and-Formatting/` | 4 entries — 18, 19, 20, 21 | G05, G06, G03, A01 |
| `SC07-Binary-Inspection-Encoding-and-Normalization/` | 4 entries — 22, 23, 24, 25 | G03, G15, A01, S05, M04 |
| `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/` | 6 entries — 26, 27, 28, 29, 30, 31 | T05, T07, T08, T09, T10, T11, S02, S03, S04 |
| `SC09-Compressed-Streams-and-Log-Processing/` | 2 entries — 32, 33 | G15, A13, G08, A02 |
| `SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/` | 6 entries — 34, 35, 36, 37, 38, 39 | G01, G02, G03, T09, T05, K01, M04 |

### 5.5 `04-Linux-Networking-and-Remote-Server-Management/`

| Original subcategory | Entries / lesson numbers | Start with IDs (catalog §4) |
|---|---|---|
| `SC01-Network-Interfaces-Routing-DNS-and-Configuration/` | 8 entries — 01, 02, 03, 04, 05, 06, 07, 29 | N04, N05, N07, N08, S09, M04 |
| `SC02-Sockets-Ports-and-Connectivity-Testing/` | 3 entries — 08, 09, 10 | N06, M04, S06 |
| `SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/` | 6 entries — 11, 12, 13, 14, 15, 16 | N02, N03, G15, S07, S08 |
| `SC04-SSH-Authentication-Configuration-and-Remote-Execution/` | 6 entries — 17, 18, 19, 20, 21, 27 | N01, D01 |
| `SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/` | 5 entries — 22, 23, 24, 25, 26 | N01, A08, A09, T01 |
| `SC06-Firewalls-and-Remote-Access-Hardening/` | 3 entries — 28, 36, 37 | N09, N10, D01, D10, N01 |
| `SC07-Network-Capture-Performance-and-Container-Networking/` | 4 entries — 30, 31, 32, 33 | N11, N12, N05, E03, S06 |
| `SC08-API-and-Remote-Service-Health-Diagnostics/` | 2 entries — 34, 35 | N02, T09, A02, S07 |

### 5.6 `05-Linux-Performance-Monitoring-and-Troubleshooting/`

| Original subcategory | Entries / lesson numbers | Start with IDs (catalog §4) |
|---|---|---|
| `SC01-Performance-Fundamentals-and-System-Baselines/` | 3 entries — 01, 02, 03 | K01, K02, K04, P01, P02 |
| `SC02-Process-Inspection-Signals-and-Scheduling/` | 4 entries — 04, 05, 06, 07 | P01, G02, A01, M04 |
| `SC03-CPU-Memory-and-System-Activity-Monitoring/` | 7 entries — 08, 09, 10, 11, 12, 13, 14 | P01, P02, K02, K06, A01 |
| `SC04-Storage-IO-Open-Files-and-File-Descriptors/` | 4 entries — 15, 16, 18, 19 | P02, K02, M04 |
| `SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/` | 4 entries — 17, 26, 27, 28 | A01, P08, P09, A02, M04 |
| `SC06-System-Call-Tracing-Profiling-and-NUMA/` | 4 entries — 20, 21, 22, 23 | P03, P04, P05, P06, P07, K05 |
| `SC07-Resource-Limits-and-Pressure-Monitoring/` | 2 entries — 24, 25 | K03, K04, K02 |
| `SC08-GPU-Monitoring-and-Accelerator-Compatibility/` | 5 entries — 29, 30, 31, 32, 33 | P10, P11, P12 |
| `SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/` | 5 entries — 34, 35, 36, 37, 38 | K02, K04, K06, P01, P02 |
| `SC10-Application-Network-and-Service-Troubleshooting/` | 3 entries — 39, 40, 41 | A02, N02, N06, G02, M04 |
| `SC11-ML-Training-and-AI-Inference-Performance/` | 2 entries — 42, 43 | P10, P11, P12, P02, K03 |
| `SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/` | 3 entries — 44, 45, 46 | P13, P14, K05, P02 |

### 5.7 `06-Integrated-Capstone-and-Linux-Readiness/`

| Original subcategory | Entries / lesson numbers | Start with IDs (catalog §4) |
|---|---|---|
| `SC01-Integrated-Capstone-Projects-and-Evidence/` | 4 entries — 01, 02, 07, 08 | G02, G03, A02, N01, N02, T09, P02 |
| `SC02-Practical-Examinations-and-Incident-Assessment/` | 3 entries — 03, 04, 05 | G02, T04, M02, A02, K02, N06 |
| `SC03-Engineering-Readiness-and-Stage-Transition/` | 2 entries — 06, 09 | D01, M02, K01, P10 |

## 6. Tool-by-tool documentation lookup index

The following index preserves the 150 command-family rows of File 04 version 1.1, including its conditional supporting utilities. It is a documentation routing index, **not** a revalidation of that file's package mappings. Each command name may be looked up individually in M02/M04/M05 or the installed manual; select the appropriate section using `man -f` or the index. Builtins and keywords use Bash `help` and G02; for mixed forms, check both. `.` and `[` are shell tokens: use `help .` or `help test` for Bash, not an invented package. For an external `[` use the installed implementation's manual. `time` may be a shell keyword or an external utility. Do not blindly execute the names listed here. For grouped rows, resources are complementary, not a claim that each resource covers each token. If no dedicated upstream manual is indexed, use the installed manual plus release-specific distribution manual M04/M05, then follow its project homepage and matching release. This is particularly important for optional tools such as `nc`, `iotop`, `smartctl`, and `locate` where providers or compatibility vary.

| Original lesson association | Exact command family (File 04) | Documentation routes in addition to local manual / M02 / M04 / M05 |
|---|---|---|
| 01:03,04,30,40 | `bash` | G01, G02 |
| 01:03 | `sh` | G01, G02 |
| 01:05,13 | `help`; `type`; `command`; `hash` | G01, G02 |
| 01:05 | `man`; `apropos`; `whatis` | M03 |
| 01:05 | `info` | G15 |
| 00;01:06;02:04 | `whoami`; `id`; `uname` | G03, G04 |
| 01:06;04:03 | `hostname` | M02, M04, M05, D01, D10 |
| 01:07 | `pwd`; `cd` | G03, G04, G01, G02 |
| 01:07 | `ls` | G03, G04 |
| 01:09 | `mkdir`; `rmdir`; `touch`; `mktemp` | G03, G04 |
| 01:10;02:38;03:37 | `cp`; `mv`; `ln`; `rm` | G03, G04 |
| 01:11;03:03 | `cat`; `tac`; `head`; `tail` | G03, G04 |
| 01:11 | `less` | M02, M04, M05, D01, D10 |
| 01:11 | `more` | A01 |
| 01:12;03:01 | `file` | M02, M04, M05, D01, D10 |
| 01:12;02:03 | `stat`; `readlink`; `realpath` | G03, G04 |
| 01:13 | `which` | M02, M04, M05, D01, D10 |
| 01:13 | `whereis` | A01 |
| 01:18;03:20 | `tee` | G03, G04 |
| 01:19,32,35 | `true`; `false`; `test`; `[`; `exit`; `return` | G03, G04, G01, G02 |
| 01:20,21 | `export`; `unset`; `set`; `declare`; `local` | G01, G02 |
| 01:20,21 | `env`; `printenv` | G03, G04 |
| 01:21;03:01 | `locale`; `localedef` | M02, M04, M05, D01, D10 |
| 01:22,23,30 | `source`; `.`; `history`; `alias`; `unalias`; `bind`; `complete` | G01, G02 |
| 01:25 | `jobs`; `bg`; `fg`; `disown`; `wait` | G01, G02 |
| 01:25 | `nohup` | G03, G04 |
| 01:26;04:26 | `screen`; `tmux` | T01, G15 |
| 01:27;02:33 | `date` | G03, G04 |
| 01:27 | `cal` | A01 |
| 01:28 | `printf`; `echo`; `read` | G03, G04, G01, G02 |
| 01:29 | `clear`; `reset` | M02, M04, M05, D01, D10 |
| 01:29 | `stty`; `tty` | G03, G04 |
| 01:43 | `nano`; `vim` | T02, T03 |
| 01:31,34,35,36,37,38,39 | `shift`; `break`; `continue`; `getopts`; `trap`; `shopt` | G01, G02 |
| 01:40 | `shellcheck` | T04 |
| 01:42;03:26;04:08-10 | `python3` | T05 |
| 02:11;03:19 | `find` | G05, G06 |
| 02:12 | `locate`; `updatedb` | M02, M04, M05, D01, D10 |
| 02:04;04:07 | `getent` | M02, M04, M05, D01, D10 |
| 02:04 | `groups` | G03, G04 |
| 02:05 | `passwd` | M02, M04, M05, D01, D10 |
| 02:05 | `useradd`; `usermod`; `userdel`; `groupadd`; `groupmod`; `groupdel`; `gpasswd` | M02, M04, M05, D01, D10 |
| 02:06-08 | `chown`; `chgrp`; `chmod` | G03, G04 |
| 02:07 | `umask` | G01, G02 |
| 02:09 | `getfacl`; `setfacl` | M02, M04, M05, D01, D10 |
| 02:10 | `sudo`; `visudo` | A03, A04, A05 |
| 02:10 | `su` | A01 |
| 02:13;05:36 | `df`; `du` | G03, G04 |
| 02:14;05:17 | `lsblk`; `findmnt`; `blkid` | A01 |
| 02:15 | `mount`; `umount` | A01 |
| 02:16,44 | `fdisk`; `lsblk`; `parted` | A01 |
| 02:16,44 | `pvs`; `vgs`; `lvs`; `pvcreate`; `vgcreate`; `lvcreate` | A06 |
| 02:16 | `mdadm` | M02, M04, M05, D01, D10 |
| 02:17,44 | `fsck`; `mkfs` | A01 |
| 02:17,44 | `e2fsck`; `mkfs.ext4` | M02, M04, M05, D01, D10 |
| 02:18 | `sync` | G03, G04 |
| 02:19 | `tar` | G13, G14 |
| 02:20;03:32 | `gzip`; `gunzip`; `zcat`; `zgrep` | G15 |
| 02:20 | `bzip2`; `bzcat`; `bunzip2` | M02, M04, M05, D01, D10 |
| 02:20 | `xz`; `xzcat`; `unxz` | A14 |
| 02:20;03:32 | `zstd`; `zstdcat`; `unzstd` | A13 |
| 02:21 | `zip`; `unzip` | M02, M04, M05, D01, D10 |
| 02:22;03:39 | `sha256sum`; `sha512sum` | G03, G04 |
| 02:23 | `cmp`; `diff` | G15 |
| 02:24,26,40 | `apt`; `apt-cache`; `apt-get` | D02, D04, D05 |
| 02:24 | `dpkg`; `dpkg-query` | D02, D04, M04 |
| 02:25,26,40 | `dnf`; `rpm` | D06, D08, D09 |
| 02:27,28,47,50;05:41 | `systemctl` | A02 |
| 02:29;05:26 | `journalctl` | A02 |
| 02:47,50 | `systemd-analyze` | A02 |
| 02:30 | `logrotate` | M02, M04, M05, D01, D10 |
| 02:31 | `crontab` | M02, M04, M05, D01, D10 |
| 02:32 | `at`; `atq`; `atrm` | M02, M04, M05, D01, D10 |
| 02:33 | `timedatectl`; `chronyc` | A02, A10 |
| 02:34 | `hostnamectl`; `localectl` | A02 |
| 02:35 | `ulimit` | G01, G02 |
| 02:35 | `prlimit` | A01 |
| 02:36;04:33;05:24 | `lsns`; `unshare`; `nsenter` | A01 |
| 02:48 | `sysctl` | P01 |
| 02:37;04:18 | `ssh-keygen` | N01 |
| 02:41 | `cryptsetup` | A07 |
| 02:42,49 | `getenforce`; `sestatus`; `ausearch` | G03, G04, A11, D10 |
| 02:42,49 | `aa-status` | A12, D01 |
| 02:38,39;04:23 | `rsync` | A08, A09 |
| 02:43,50 | `shutdown`; `reboot`; `poweroff` | A02 |
| 02:45 | `swapon`; `swapoff`; `mkswap` | A01 |
| 02:46 | `mount.nfs`; `showmount` | M02, M04, M05, D01, D10 |
| 02:46 | `automount` | M02, M04, M05, D01, D10 |
| 03:02 | `wc` | G03, G04 |
| 03:04-06 | `grep` | G07, G08 |
| 03:07 | `rg` | G07, G08, T06 |
| 03:08,09 | `cut`; `paste`; `join`; `comm` | G03, G04 |
| 03:10,11 | `sort`; `uniq` | G03, G04 |
| 03:12 | `tr` | G03, G04 |
| 03:13,14 | `sed` | G09, G10 |
| 03:15-17 | `awk`; `gawk` | G11, G12, M04 |
| 03:18 | `xargs` | G05, G06 |
| 03:20 | `split`; `csplit` | G03, G04 |
| 03:21 | `fold`; `nl` | G03, G04 |
| 03:21,22 | `column`; `hexdump` | A01 |
| 03:22 | `strings` | G15 |
| 03:22 | `od` | G03, G04 |
| 03:22 | `xxd` | T03 |
| 03:23 | `iconv` | M02, M04, M05, D01, D10 |
| 03:24 | `base64` | G03, G04 |
| 03:25 | `dos2unix`; `unix2dos` | M02, M04, M05, D01, D10 |
| 03:27 | `csvcut`; `csvstat`; `csvgrep`; `csvclean` | T05, T07 |
| 03:27 | `mlr` | T08 |
| 03:28-30;04:34 | `jq` | T09 |
| 03:31 | `yq` | T10, T11, S04 |
| 04:02,05,33 | `ip` | N04, N05, N06 |
| 04:04 | `ping` | M02, M04, M05, D01, D10 |
| 04:06 | `traceroute`; `tracepath`; `mtr` | M02, M04, M05, D01, D10 |
| 04:07 | `dig`; `host`; `nslookup` | N08 |
| 04:29 | `nmcli` | N07 |
| 04:08;05:40 | `ss` | N04, N05, N06 |
| 04:09;05:18 | `lsof` | M02, M04, M05, D01, D10 |
| 04:10 | `nc` | M04, D01 |
| 04:11-13,34 | `curl` | N02 |
| 04:14 | `wget` | G15 |
| 04:15 | `openssl` | N03 |
| 04:17-21,24,25,27 | `ssh`; `ssh-agent`; `ssh-add`; `ssh-copy-id` | N01 |
| 04:17,36 | `sshd` | N01 |
| 04:22 | `scp`; `sftp` | N01 |
| 04:28,37 | `ufw`; `firewall-cmd`; `nft` | D01, N09, N10 |
| 04:30,31 | `tcpdump` | N11 |
| 04:32 | `iperf3` | N12 |
| 05:03 | `uptime`; `w` | P01 |
| 05:04 | `ps` | P01 |
| 05:04 | `pstree` | M02, M04, M05, D01, D10 |
| 05:05 | `pgrep`; `pkill` | P01 |
| 05:05 | `kill` | G01, G02, A01, P01 |
| 05:06 | `top`; `htop` | P01 |
| 05:07 | `nice`; `renice` | G03, G04, A01 |
| 05:08 | `lscpu`; `nproc` | G03, G04, A01 |
| 05:10,11 | `free`; `vmstat` | P01 |
| 05:12-15 | `pidstat`; `mpstat`; `sar`; `iostat` | P02 |
| 05:16 | `iotop` | M02, M04, M05, D01, D10 |
| 05:17 | `lspci`; `lsusb` | M02, M04, M05, D01, D10 |
| 05:26 | `dmesg` | A01 |
| 05:27 | `sensors` | M02, M04, M05, D01, D10 |
| 05:28 | `smartctl`; `nvme` | P08, P09 |
| 05:20 | `strace` | P03, P04 |
| 05:21 | `time` | G02, M04 |
| 05:22 | `perf` | P05, P06, K05 |
| 05:23 | `numactl`; `lstopo` | P07 |
| 05:29-31,33 | `nvidia-smi` | P10 |
| 05:32,33 | `amd-smi`; `rocm-smi` | P11, P12 |
| 05:44 | `fio`; `stress-ng` | P13, P14 |
| 05:44;01:25 | `timeout`; `sleep` | G03, G04 |

## 7. Worked reference decisions and safe verification

These are examples of reasoning, not instructions to install tools or change a machine.

| Scenario | Sources and method | Correct decision |
|---|---|---|
| `cd` versus external `ls` | G02 + local `help cd`; G04 + installed `man 1 ls` | Builtin and external command use different documentation routes. |
| A tutorial uses Bash arrays in `sh` | G01/G02 + S01, identify actual `sh` implementation | Do not assume Bash syntax in POSIX shell. Read correct dialect; defer if standard text unavailable. |
| An option exists in the online systemd index but fails locally | A02 + installed `systemctl` version and manual | Record version discrepancy; do not upgrade merely to copy tutorial. |
| `yq` syntax differs across systems | T10 and T11 + actual executable identity | Go yq and Python yq are distinct; select the appropriate manual before translating syntax. |
| JSON null and missing fields behave unexpectedly | S02 + T09 selected version | Verify filter semantics on small synthetic input; avoid assuming text search validates JSON. |
| WSL command is installed but a service is unavailable | E01 + D01 + A02 | Installed binary is not evidence of service manager or device availability; choose alternate admitted environment or record blocked. |
| `scp` examples differ between OpenSSH versions | N01 + installed `scp` manual and release notes | Do not assume every version uses the same transfer protocol/defaults. |
| `curl` returns data but service is unhealthy | N02 + S07 and actual documented status behavior | Distinguish transport success, HTTP status and application-level result. Do not retry mutating requests blindly. |
| A GPU tool is missing | P10 or P11/P12 + actual driver/device compatibility | No hardware purchase or driver installation required for theory; recorded metrics are simulation/recorded evidence. |
| `fio` resolves but belongs to another project | P13 + actual binary/package identity | Flexible I/O Tester must be identified, not the unrelated Fiona CLI. Do not benchmark in orientation. |
| `perf` cannot access counters | K05 + P05/P06 and local security policy | Missing permission/counter does not mean a fault to fix by sudo; use recorded data or an authorized lab. |
| Package file lists differ across distributions | D03/D05/D07 + actual local ownership | Record release, architecture and package; do not transfer provider names across distros. |

### 7.1 Bounded exit-status reference exercise

Only after lab admission, in Bash as a non-root user, predict each result. These commands use shell builtins; they do not touch files or the network. If a shell is configured to terminate on failure, run the second command in the conditional as shown, rather than changing the global shell settings.

```bash
true
printf 'true status: %s\n' "$?"
if false; then
    printf 'unexpected success\n'
else
    printf 'false status: %s\n' "$?"
fi
```

Expected (illustrative) values: 0 and 1. The status is captured immediately; another command changes `$?`. Consult G02 and the installed Bash help. Repeat independently with an equivalent condition from the same manual. A successful demonstration of these builtins does not establish all commands' exit conventions. `grep` no-match status, for example, is separately documented in G08. Do not run a command merely because it appears in a manual example.

### 7.2 Source reconciliation worksheet

| Field | Record actual information |
|---|---|
| Date / exact curriculum path and lesson | — |
| Question / required behavior | — |
| Host/guest, distro, architecture, shell, kernel | — (redact unnecessary identifiers) |
| Command name, resolved implementation, package provider, version | — |
| Register ID and title | — |
| URL or local manual section; version/tag/release | — |
| Specific section / paragraph / option consulted | — |
| Second authoritative source and matching context | — |
| Agreement, difference, or unresolved issue | — |
| Predicted output/status and safety decision | — |
| Observed output/status or reason blocked | — |
| Evidence class and redacted evidence location | — |
| Follow-up action and review date | — |

Example (illustrative, not observed): `cd`, local Bash builtin, `help cd`, G02 version to be recorded; question: which directory is targeted with no operand? Check installed help and matching manual. If they agree and HOME is a trusted approved location, test only when navigation practice is admitted. Record your actual prediction and outcome. Do not publish HOME's value.

## 8. Maintenance, evidence and mastery

This register is a reference baseline dated above, not a permanent certification of websites or tool behavior. Revalidate at first use, whenever a tool, driver, kernel, distribution, service or lab changes, and before a consequential operation. For a failed link, search from the verified project homepage or matching distribution's manual index, record the new location and status in your own evidence record, and report any correction to the curriculum owner rather than silently editing frozen material. If a mandatory source or behavior cannot be verified, mark the affected activity pending/blocked; use a lower-risk theoretical exercise if permitted. Do not claim verification based solely on availability of an index.

Independent practice: (1) identify a builtin and an external utility; (2) locate both matching references and note exact sections; (3) explain one platform/version mismatch using the worksheet; (4) find one command in the distribution package catalog and explain why a candidate is not proof of installation; (5) choose an optional network, storage or GPU tool and state its authorization and capability requirements without running it. Complete the bounded exercise only after live admission.

Mastery gate (aligned with overview G5): two independently located command references, one builtin and one external; actual version/context recorded; at least one discrepancy resolved or explicitly flagged; no unsafe execution, invented versions or evidence. If a live lab is unavailable, record theoretical understanding separately from live evidence. G5 does not override G3 safety or G4/G8 live-admission gates. The original downstream lab and project rubrics take precedence. Reuse the worksheet in every module and capstone to support reproducibility, incident diagnosis, dependency reviews and production runbooks. Real-world examples include documenting a Bash deployment script, selecting a CSV/JSON parser for data engineering, matching systemd and container capabilities for SRE, and verifying driver/runtime support for an ML training host. Those later engineering tasks are not required to complete this overview.

**Handoff:** Use the [safe-command execution policy](safe-command-execution-policy.md) for the next scheduled file, and revisit this register before each later command or tool installation. Continue with the existing module tree; no new curriculum directory is required.
