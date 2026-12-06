# 34 — `hostnamectl`, `localectl`, and host configuration

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC07-Scheduled-Jobs-Time-and-Host-Configuration/`  
**Scheduled file:** 36/70 · Lesson identifier: 34

## 1. Purpose, prerequisites and learning objectives

Imagine that you operate two Linux machines used for data processing. One machine reports its name as `lab-worker-01`; another program cannot resolve that name. Both machines have identical input files, yet their sorted reports differ. A third engineer finds that a key on a graphical desktop produces a different character from the same key on the Linux text console. These are three different configuration problems: identity and resolution, locale, and keyboard mapping. Changing the hostname will not repair a collation problem; changing the keyboard layout will not generate a UTF-8 locale.

This lesson establishes the Linux administration skills needed to distinguish these layers, inspect their actual state, reason about scope, and plan a reversible configuration change. It is not a lesson on DNS server administration, enterprise identity, Unicode implementation, or remote fleet provisioning. Those topics have separate owners in the curriculum.

| Prerequisite | Knowledge to reuse |
|---|---|
| [Users and groups](../SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md) | Process identity, local vs external lookup, NSS awareness. |
| [Privilege management](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Authorization, least privilege, recovery access. |
| [Service status](../SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md) and [custom service units](../SC06-Systemd-Services-and-Logging/47-custom-systemd-service-unit-configuration.md) | Manager availability, service process environment and lifecycle. |
| [System time](33-system-time-timedatectl-and-chrony-awareness.md) | UTC, timezone vs time formatting; observational administration. |
| [Cron](31-cron-crontab-and-scheduling-syntax.md) and [systemd timers](32-systemd-timers-at-and-time-based-job-management.md) | Noninteractive execution contexts; job configuration vs actual result. |
| Stage 0 and Module 01 | Host/guest distinction, bytes and Unicode, Linux paths, shell quoting, environment inheritance, exit status, redirection, private fixtures. |

Entry diagnostic: explain the difference between a username and a machine name; predict whether `LANG=C` typed before a single external command changes the next command's environment; identify the difference between a terminal, shell and text console; distinguish a timestamp's timezone from its language-specific formatting. Revise upstream lessons if these are unclear. Do not assume that successfully reading this file proves those prerequisites.

By the end, you should independently be able to:

- Draw the relationship between the running hostname, stored hostname, display name, local name resolution and DNS.
- Inspect host identity using supported commands and distinguish static, transient and pretty hostname properties.
- Explain locale categories, precedence, installed locale data and application behavior; predict the result of environment overrides.
- Use `localectl` to inspect supported host locale and keyboard settings, without confusing them with the current shell or desktop settings.
- Compare locale-dependent sorting, numeric formatting, character counts and time display using bounded synthetic data.
- Diagnose a host configuration inconsistency using evidence rather than changing unrelated settings.
- Produce a change, validation and rollback plan for a disposable guest, and know when actual changes are unsafe or unsupported.

Study sequence: mental model → prediction → read-only observation → controlled shell experiments → simulated incidents → independent tasks → mastery. Allow approximately 2–3 active hours plus remediation, a proposed estimate rather than a course requirement. No paid cloud services, GPU or additional hardware are needed.

**Evidence convention:** D = documented behavior; I = illustrative configuration/output/calculation; S = simulated case; E = an actual observation recorded in an identified environment; P = pending live verification. All sample outputs in this file are I or S. Record your own E evidence. A successful command does not establish the health of all dependent applications.

## 2. Host identity: what a hostname actually is

### 2.1 Identify the machine without confusing identity layers

A hostname is a human-readable name associated with an operating-system instance. It helps administrators identify systems in terminals, inventory records and logs. It does not, by itself, authorize access or guarantee that another machine can connect to it.

Consider a fictional training environment:

| Property | Illustrative value | What it represents |
|---|---|---|
| Hostname | `lab-worker-01` | Local OS node name |
| Fully qualified DNS name | `lab-worker-01.example.invalid` | Name in a DNS naming hierarchy; this is a reserved teaching suffix, not a reachable host |
| IP address | `192.0.2.10` | Illustrative network address from a documentation range |
| Account name | `labuser` | A user or service principal on the system |
| UID | `1001` | Numeric account identity in the relevant namespace |
| Pretty hostname | `Training Worker 01` | Descriptive presentation label |
| Application instance label | `ingest-a` | Name assigned by a workload or configuration owner |

The OS can retain its hostname while its IP changes. Multiple names may resolve to one IP, or one name to several addresses. A service may run multiple instances on one machine. Names can be reused after a VM is destroyed. Therefore, a hostname is not a durable globally unique key. Real systems may use provider instance IDs, inventory IDs and application instance IDs for correlation; those identifiers can also be sensitive. Do not publish actual machine IDs, boot IDs, private names or IP addresses in study evidence. Do not regenerate a machine ID merely to repair a name.

### 2.2 How the kernel stores the running hostname

Linux exposes the current nodename through the UTS (UNIX Time-sharing System) namespace. User-space programs can read it through `gethostname()` or related interfaces; `uname -n` reports the network node name. On Linux `/proc/sys/kernel/hostname` is another interface to the current value. This is kernel-maintained state, not necessarily the contents of `/etc/hostname` at the current instant.

```text
                 persistent configuration / boot policy
                             |
                             v
                     hostname manager
                             |
                    authorized update
                             v
              +-------------------------------+
              | kernel UTS namespace          |
              | current nodename              |
              +-------------------------------+
                   |                    |
                   v                    v
             gethostname()           /proc/sys/kernel/hostname
                   |
                   v
            applications / hostname / uname -n
```

A process ordinarily observes the hostname of its own UTS namespace. Containers may receive separate namespaces with different names from the host, or share a namespace depending on their configuration. A container does not necessarily represent a separate machine. Do not create namespaces, modify kernel attributes or request extra capabilities for this lesson. Kernel-level hostname changes require the appropriate privilege in the associated user namespace; systemd-mediated changes also have authorization policies. Having a command installed does not grant those privileges.

A shell prompt is a presentation of context. It may include a shortened, cached, manually supplied or stale name. The shell's `HOSTNAME` variable (where set) is not a substitute for a fresh kernel observation, and assigning it does not rename the machine. This separation becomes important when scripts move between VMs and containers.

### 2.3 Static, transient and pretty hostnames on systemd systems

`hostnamectl` is a client of the systemd host configuration mechanism. On a supported system, it queries or communicates with `systemd-hostnamed` through the system message bus. The hostnamed service may be activated on demand; an inactive snapshot alone does not prove the facility is broken.

| Type | Meaning | Persistence and use |
|---|---|---|
| Static | Administrator-configured system name | Commonly stored in `/etc/hostname`; applied under boot/manager policy. |
| Transient | Runtime name, possibly obtained from network configuration | Fallback when a valid static name is absent; it may change during a boot or across boots. |
| Pretty | Descriptive display label | Commonly stored in `/etc/machine-info` by systemd; not the kernel DNS-style nodename. |

Static and transient are not two simultaneous kernel hostnames. They describe manager policy/properties used to select the effective nodename. A valid static name takes priority over the network-supplied transient fallback in systemd's model. A runtime observation can differ from the stored name if an external tool, provisioning system, boot override or namespace changes it. In the systemd boot model, a valid `systemd.hostname=` kernel-command-line override can take precedence during early boot; then the configured static name, a transient network-supplied name or a compiled-in fallback may determine the name. Observe rather than alter these mechanisms. The pretty name has more flexible character rules; it is not a DNS registration or a login credential.

Example (I): a guest with static `lab-worker-01`, network-suggested `node-23`, pretty `Training Worker 01` normally uses the valid static name. A guest without a configured static name might use a network name or a boot/platform fallback instead. Do not assume all three fields appear as separate lines in every version of `hostnamectl status`; absent, equal or unset values can change the output. Inspect the explicit property selectors where supported.

For portable DNS-style naming use lowercase ASCII letters, digits and hyphens, start and end each label with an alphanumeric character, avoid spaces and underscores, and stay within applicable label and system limits. Linux's conventional hostname limit is 64 bytes (not counting the terminator); systemd validates DNS-style static/transient names, including the shorter DNS label constraint for an individual label. For example, `lab-worker-01` has 13 ASCII bytes and is a valid simple label; a 64-character single label can still violate DNS's 63-octet per-label maximum. A dotted name is not proof that DNS contains it. Choose short, stable names that comply with the organization's inventory policy. Never put customer names, secrets or employee details in hostnames.

## 3. Hostname versus name resolution

A hostname answers “what does this OS instance call itself?” Name resolution answers “what address should this client use for this name?” On Linux, an application using standard libc resolver functions may follow the Name Service Switch (NSS) configuration. This can involve local mappings, DNS, local-hostname modules, multicast mechanisms and other configured sources. An application may instead use its own resolver. Detailed DNS and remote connectivity are deferred to the networking module.

```text
 Local identity                           Name resolution
 -------------                           ---------------
 /etc/hostname (boot config)             Client requests a name
         |                                      |
   effective kernel name                 resolver / NSS policy
         |                                 /         |       \
   hostname / uname -n                hosts file    DNS    other modules
                                                 |
                                       address result or failure
```

The branches are conceptual, not an assertion that every system queries all sources in parallel. NSS order, return conditions and the installed resolver determine the actual behavior. In particular, `nss-myhostname` may resolve the locally configured hostname without a DNS record. Success from a local lookup is not evidence of global DNS registration or network reachability.

### 3.1 Configuration file examples (paper only)

`/etc/hostname` commonly contains a configured hostname:

```text
lab-worker-01
```

`/etc/hosts` provides local address-to-name records. This illustrative snippet is not a complete hosts file and must not replace one:

```text
127.0.0.1 localhost
192.0.2.10 lab-worker-01.example.invalid lab-worker-01
```

Each line contains an address followed by a canonical name and optional aliases. A distribution may use an additional loopback address for its local hostname; follow its policy rather than copying a generic example. Local hosts files do not create DNS records for other machines. The address above is documentation data, not an assigned lab network address.

A simplified `hosts` line from `/etc/nsswitch.conf` might be:

```text
hosts: files dns
```

In that example, a successful local-file lookup can avoid DNS. Other systems include `resolve`, `myhostname`, `mdns` and action conditions. Do not change the resolver order during this lesson. These configuration files contain infrastructure details; inspect only authorized lines locally. Never source a configuration file as a shell script merely to read it.

### 3.2 Which observation answers which question?

| Question | Relevant observation | What it cannot establish |
|---|---|---|
| What name does my namespace expose? | `hostname` without arguments or `uname -n` | Persistent setting, other namespaces, DNS records |
| What name is intended at boot? | Approved read of `/etc/hostname` and `hostnamectl --static status` where supported | Actual name after every future boot |
| Can this client resolve a name? | `getent hosts NAME` in an authorized environment | Whether DNS alone answered; whether service is healthy |
| Does an authorized remote client see the same mapping? | Evidence from that client and resolver owner | A local result alone is insufficient |
| Does a service work? | Functional check of the intended service | Merely resolving an address or seeing an active unit is insufficient |

`hostname -f` on common implementations asks for a canonical name using resolver behavior; it can fail or return a surprising result. It is not a reliable synonym for the configured static hostname. Avoid relying on it without understanding the installed implementation. `getent hosts` may query a network resolver and can expose private names; in the guided practical we limit it to approved `localhost`, not arbitrary infrastructure names. On systems using glibc `getent`, exit 2 indicates one or more requested keys were not found; consult local documentation for other statuses. A failure does not prove a DNS outage. `getent ahosts` can provide address information via another libc interface; detailed IPv4/IPv6 analysis belongs downstream.

## 4. `hostnamectl`: safe inspection and configuration awareness

### 4.1 Command reference

Run observational commands only under the admitted conditions in §7. These commands may show private host data; redact values before sharing. Read the installed manual and check version/availability before assuming a command works. A manager client may be installed in a system with no usable bus.

| Command | Purpose | Scope / caveat |
|---|---|---|
| `command -v hostnamectl` | Locate command | Nonzero means not found on current PATH, not necessarily absent from disk. |
| `hostnamectl --version` | Print version | Does not prove hostnamed is available. |
| `hostnamectl status` | Read hostname and related manager properties | Default read query; may print machine/boot IDs and hardware details. |
| `hostnamectl --static status` | Read selected static value | Availability and unset output depend on version. |
| `hostnamectl --transient status` | Read selected transient value | Not independent evidence of a DNS name. |
| `hostnamectl --pretty status` | Read selected pretty value | Display label, may be empty. |
| `hostname` | Read running hostname | No operands; adding a name can change state. |
| `uname -n` | Read kernel node name | Namespace-scoped. |
| `cat /proc/sys/kernel/hostname` | Read known kernel attribute | Do not write to this interface. |
| `cat /etc/hostname` | Read configured name if present/readable | File can be absent or managed externally. |

Query exit status zero means the command reported success, not that all fields are configured. Capture status immediately with `rc=$?`, or use an `if` branch that records the actual result. Nonzero status plus diagnostic is evidence of a failed query. Do not interpret a failed query as proof of an empty hostname. `systemctl` availability, system bus connectivity and policy can affect the result. If the command is not supported, use the non-mutating fallback observations and mark manager-specific competency pending.

Illustrative redacted `hostnamectl status` excerpt (I):

```text
 Static hostname: lab-worker-01
 Pretty hostname: Training Worker 01
       Chassis: vm
Operating System: Example Linux
          Kernel: Linux 6.x
```

A real command can display many other properties. The excerpt is not an expected exact match. The operating system, kernel and virtualization values are supporting context, not evidence of name uniqueness or security.

### 4.2 What changes a hostname? (reference, not executable lab steps)

The systemd 257 syntax includes `hostnamectl hostname NAME`. Older versions commonly document `hostnamectl set-hostname NAME`; check the version's help/manual for supported spelling. A general rename can change static, pretty and transient properties together. If supported, selectors such as `--static`, `--transient` or `--pretty` limit which property is requested. When a pretty and DNS-style name are set together, systemd may simplify the DNS-style representation. A static-only operation does not promise automatic simplification of invalid input. The kernel runtime value and persistent state must each be checked after an authorized change.

These are state-changing operations (class V in an explicitly authorized disposable guest; potentially high impact on a real server). `NAME` is a placeholder, not a command to paste. No rename is required or authorized by this lesson. Do not run `hostname NEWNAME`, `sysctl -w kernel.hostname=...`, write to procfs, use `sudo` to force an unsuccessful query, or edit `/etc/hostname` or `/etc/hosts` as practice on your primary machine. Writing a configuration file may not immediately update the runtime name; a transient rename may disappear later. Provisioning agents, DHCP policy or cloud-init can override manual changes. A hostname change does not normally rewrite DNS records, certificates, all service configurations, monitoring labels or existing application state for you.

### 4.3 Change impact and dependency assessment

A host rename can affect shell prompts, journal attribution, service identities, configurations referencing the old name, monitoring inventory, backup cataloging and name-based access decisions. Some platforms bind a certificate to a DNS name; the TLS client validates the certificate against its intended reference identity, not whichever hostname appears in the server's prompt. A hostname change may indirectly break connectivity if routing, resolution or identity configuration no longer matches. It does not automatically change the TLS certificate.

Before a proposed rename, identify the configuration owner, inventory source of truth, dependent local services, certificates and authorized clients. Verify separately: intended persistent name, effective runtime name, local resolution policy, any separately managed DNS record, and application behavior. Do not attempt a rename on a remote-only or customer system without change authorization, console access and a tested recovery plan. In this lesson the design plan is performed on paper; no guest hostname change is required to satisfy the observational objectives.

## 5. Locale: the rules an application uses to interpret and present data

### 5.1 Locale, encoding, language, timezone and keyboard are different

A locale is a set of cultural and linguistic conventions a program can use for formatting and interpreting data. It affects such things as the ordering of strings, character classification, messages and the decimal separator. A locale is not the physical location of the computer. Setting `LANG=en_US.UTF-8` does not move a computer to the United States or alter its clock.

| Concept | Example | Function |
|---|---|---|
| Language | English, Bengali | Human language of messages and documentation |
| Encoding | UTF-8 | Representation of characters as bytes |
| Locale | `en_US.UTF-8`, `bn_IN.UTF-8` | A named set of conventions, if installed |
| Timezone | `Asia/Kolkata` | Rules converting instants to local civil time |
| Keyboard layout | `us`, `de` | Mapping keys/modifiers to logical input |
| Font | A font supporting Bengali glyphs | Visual rendering of characters |

These can be configured independently. A correctly encoded UTF-8 file may display incorrectly if the font lacks a glyph or the application misinterprets the bytes. A German keyboard does not make a CSV use comma decimals; `LC_NUMERIC` may influence a locale-aware program's formatting, but a file format may require its own invariant syntax. A locale does not convert existing files to another encoding. A terminal can have its own encoding or input configuration; the program must cooperate.

A common locale name structure is `language[_territory][.codeset][@modifier]`. The spelling and availability are implementation-dependent. For example `en_US.UTF-8` describes English with US conventions and UTF-8; `en_US.utf8` is a spelling often listed by glibc. `C` (and `POSIX`) is the standard baseline locale with predictable basic conventions; do not assume it supports locale-aware Unicode processing. `C.UTF-8` or `C.utf8` is a useful UTF-8-oriented variant on many systems, but is not guaranteed to exist or have identical locale data everywhere. Check `locale -a` and test the actual application.

### 5.2 Locale categories

A program can use different rules for different categories. On glibc systems, important environment settings include:

| Variable | Category | Example of observable effect |
|---|---|---|
| `LANG` | Default selection for categories | General fallback |
| `LC_CTYPE` | Character classes, case and multibyte interpretation | Character counting or case-sensitive rules |
| `LC_COLLATE` | Collation (ordering) | Sort and some pattern/range behavior |
| `LC_NUMERIC` | Nonmonetary numeric conventions | Decimal point, grouping |
| `LC_TIME` | Date and time presentation | Month/day names, preferred date display |
| `LC_MONETARY` | Currency presentation | Currency symbol and grouping |
| `LC_MESSAGES` | Messages and language-dependent responses | Translated diagnostics, where available |
| `LC_ALL` | Override all categories | Deliberate uniform locale for a command |

GNU gettext also supports `LANGUAGE` as a message-language preference mechanism in applicable non-C locales. It is not a universal locale override. Additional categories exist on glibc; not every platform supports them. Applications can choose whether and how to honor the C library locale, and may use separate translation systems, ICU or hard-coded formats. A C program begins in the C locale and typically calls `setlocale` to adopt environment settings; this is conceptual awareness, not a C programming prerequisite.

### 5.3 Precedence and inheritance

For a locale-aware category selection through the environment, reason in this order (nonempty settings, valid installed locale):

```text
                    LC_ALL nonempty?
                     /           \
                   yes            no
                    |              |
              use LC_ALL      category LC_* nonempty?
                               /             \
                             yes              no
                              |                |
                        use category          LANG nonempty?
                                             /          \
                                           yes           no
                                            |             |
                                         use LANG      default rules
```

The POSIX C baseline is a safe explicit choice for invariant examples; an invalid locale can cause warnings, rejection or application-dependent fallback. Never equate an exported value with successful locale initialization. The selected locale must actually be available. `locale` displays effective settings for its own execution environment; quoted or unquoted output has implementation-specific meaning and is not a dump of all raw exports.

Worked example (I, assume the named locales are installed):

| LANG | LC_NUMERIC | LC_TIME | LC_ALL | Effective numeric / time / collation |
|---|---|---|---|---|
| `en_US.UTF-8` | unset | unset | unset | US / US / US |
| `en_US.UTF-8` | `de_DE.UTF-8` | unset | unset | German / US / US |
| `en_US.UTF-8` | `de_DE.UTF-8` | `bn_IN.UTF-8` | unset | German / Bengali India / US |
| `en_US.UTF-8` | `de_DE.UTF-8` | `bn_IN.UTF-8` | `C` | C / C / C |

Step through the third row: no `LC_ALL` applies; `LC_NUMERIC` is nonempty so it wins for number formatting; `LC_TIME` is nonempty so it wins for time display; no `LC_COLLATE` is specified, so `LANG` selects collation. In the fourth row `LC_ALL=C` wins over all of those selections. This table describes the category rules, not a promise that every app uses those conventions.

Environment variables belong to processes. Exported settings are passed to child processes when they are launched. A command prefix such as `LC_ALL=C sort data.txt` sets an environment for that external command, without changing the parent shell's saved settings. A subshell `(export LC_ALL=C; command)` confines the export to that subshell and its children. A plain `export LC_ALL=C` in your interactive shell affects future children of that shell, not unrelated already-running processes. A persistent system default does not automatically update every process already running. Scheduled jobs, SSH sessions, login shells, user services and system services can receive different environments. Check actual workload configuration rather than assuming the interactive terminal represents it.

### 5.4 Worked examples: collation and encoding

Suppose a list contains `beta`, `Zebra`, `alpha`, `Alpha`, `10`, `2`. In the C locale using GNU sort's default lexical ordering on these ASCII bytes, predict the order using the first differing byte:

```text
10
2
Alpha
Zebra
alpha
beta
```

ASCII digits precede uppercase letters, which precede lowercase letters. The string `10` comes before `2` because the initial byte `1` is less than `2`. This is lexical, not numerical, ordering. On a different locale, collation might give a different order, but the exact result depends on installed collation tables and options. Do not invent a universal UTF-8 sort order. A UTF-8 locale is about both encoding and conventions; C.utf8 can yield the same order as C on this particular ASCII fixture.

For a second example, `café` encoded in UTF-8 contains four characters at the code-point level (`c`, `a`, `f`, `é`) and five bytes (the precomposed `é` uses two). A trailing newline adds one byte and one character. `wc -c` counts bytes, while `wc -m` counts characters according to its locale and decoder. A decomposed spelling using `e` and a combining accent has different bytes and code-point counts, even if visually similar. Locale selection is not Unicode normalization and character count is not necessarily a count of user-perceived graphemes. This distinction matters for input limits and data validation.

For a numerical example, a locale-aware formatter might render a value as `1234.50` in C and `1234,50` with a comma-decimal convention. These are two representations of the same numeric value, not different amounts. In machine-readable JSON a decimal point is part of the format grammar; do not apply localized decimal formatting to such values. Use explicit schemas/formatters in subsequent programming and data-processing modules. For a timestamp, changing `LC_TIME` changes formatting rules, while `TZ` affects civil time representation; neither disciplines the clock (see lesson 33).

## 6. `localectl`, keyboard layouts and persistent defaults

### 6.1 Architecture and configuration ownership

```text
       administrative defaults                  process / session
 /etc/locale.conf (where used)             login, shell, service, app
 /etc/vconsole.conf (where used)                     |
 distro-specific files                               v
             |                            inherited LANG and LC_* values
    localed / boot / login policy                    |
             |                                       v
    default environment and maps             locale-aware application
             |
      console and graphical defaults  --> session may override
```

`localectl` is the command-line client for `systemd-localed` on compatible systems. It exposes system-wide locale and keyboard defaults, not the current process's complete environment or active desktop input method. The system message bus and permissions must be available for manager queries and changes. Locale data and keyboard maps must be present separately. The service may be on-demand. Do not start or enable it to repair a failed observation.

Common configuration locations (D, qualified by distribution):

| File | Typical role |
|---|---|
| `/etc/locale.conf` | systemd-style locale assignments such as `LANG` and category `LC_*`; does not permit `LC_ALL` as a system default. |
| `/etc/vconsole.conf` | virtual console keymap and font defaults on systems using this mechanism. |
| `/etc/default/locale` | locale defaults on Debian-family systems where used; integration depends on release. |
| `/etc/default/keyboard` | keyboard configuration on Debian-family systems where used. |
| `/etc/locale.gen` | list of locale definitions to generate on some glibc distributions; not the process's active locale. |
| shell startup / unit environment | user or workload-specific settings; not global configuration. |

These are examples of possible owners, not a checklist of files every distribution must have. The presence of a file does not establish that the currently running session used it. Some defaults may be supplied by image-building tools or boot parameters. Read only approved known files and never blindly source them or overwrite them. For a systemd-style paper candidate:

```ini
LANG=en_US.UTF-8
LC_TIME=en_GB.UTF-8
```

This proposes a default and a time-format override. Both locale names must be verified as installed and supported. `LC_ALL` is inappropriate in `/etc/locale.conf`; set command-scoped overrides where needed. A separate virtual console example (I):

```ini
KEYMAP=us
```

This does not configure all graphical desktop sessions, SSH clients or terminal emulators. It is an example assignment, not a complete file to install.

### 6.2 Query reference

| Command | What it reports | Limit / safety |
|---|---|---|
| `localectl --version` | Installed tool version | No proof of localed connectivity |
| `localectl status` | Configured locale and keyboard defaults | System bus needed on usual setups; not current desktop layout |
| `localectl list-locales` | Available locales for supported configuration | List availability depends on implementation and installed data |
| `localectl list-keymaps` | Available console maps | May be absent in minimal images |
| `localectl list-x11-keymap-layouts` | Available X11/XKB layouts | Requires suitable mapping data; not active session layout |
| `locale` | Effective locale categories in this process | May warn about invalid/unavailable settings |
| `locale -a` | Installed available locales | Use exact supported name; not a language pack installation |
| `locale charmap` | Character map of active locale | Does not inspect encoding of an arbitrary file |
| `locale decimal_point` | Locale's nonmonetary decimal separator | Not a guarantee of app-specific parsing |

Use `localectl --help` and `man localectl`, `man locale` where installed. Query commands are observational even though invoking a manager can trigger normal on-demand service activation. No persistent configuration changes are requested. List outputs may be lengthy; use a pager or inspect just the local subset. For repeatable scripting prefer documented stable formats over parsing localized status text. A zero return code does not guarantee all locale categories are valid: watch for warnings and independently test the target application.

Illustrative `localectl status` (I):

```text
System Locale: LANG=en_US.UTF-8
    VC Keymap: us
   X11 Layout: us
```

Interpretation: the manager reports an intended default locale, console mapping and X11 default. It does not prove an already-running terminal has that `LANG`, that a Wayland desktop uses that layout, or that every language translation is installed. Compare `locale` within the relevant process context and test key input in a non-sensitive session.

### 6.3 Keyboard mapping: hardware to text

A key event is interpreted through a mapping and modifier state to produce a logical key or input action. A Linux virtual console has a kernel console mapping; a graphical session may use XKB, compositor or desktop-specific configuration; a remote terminal receives input interpreted by the client. Input methods can compose multiple events into text. A font then renders the resulting character. These layers are separate. For example, US QWERTY versus German QWERTZ changes the positions of Y and Z and various punctuation keys; the mapping can affect typing a command or passphrase without changing the encoding of files.

Do not test actual passwords or recovery passphrases. Keyboard changes can cause lockout at a graphical login, encrypted-disk prompt or recovery console. `localectl` may update both console and X11 defaults by conversion unless `--no-convert` is specified. The conversion is to a compatible approximation, not a guarantee of exact layout equivalence; GUI session policy may override it. Some early-boot settings require a distro-specific initramfs rebuild, which `localectl` does not automatically perform. Do not rebuild initramfs for this lesson.

### 6.4 State-changing command awareness (paper reference only)

| Syntax (placeholders, do not execute) | Effect to plan |
|---|---|
| `localectl set-locale LOCALE` | Request a system default locale; a single name sets LANG. |
| `localectl set-locale VARIABLE=LOCALE ...` | Request locale assignments; inspect documented behavior and full resulting configuration rather than assume an additive edit. |
| `localectl set-keymap MAP [TOGGLEMAP]` | Request console map, normally also converted X11 default. |
| `localectl set-x11-keymap LAYOUT [MODEL [VARIANT [OPTIONS]]]` | Request X11 defaults, normally also converted console map. |
| `localectl --no-convert set-keymap MAP` | Request console-only mapping without default conversion to X11. |

State-changing commands require explicit authorization, appropriate guest isolation, installed locale/map data, recovery console and a verified rollback plan. They may be authorized via policy rather than a fixed sudo rule. Do not install locales, run locale generation tools, modify `/etc/default/locale`, edit keymaps, restart services or change global settings merely because an experiment differs. If a needed locale is unavailable, use the supported installed alternative and label the untested category. A new locale may need generation or package installation using the distribution's trusted mechanism; that is a separate admitted change, not part of the guided activities.

## 7. Guided practical exercises: observe, predict, verify

### 7.1 Admission and stop conditions

| Activity | Class | Allowed environment |
|---|---|---|
| Read known configuration and tool version | R | Authorized normal-user shell; host/guest scope known |
| Run manager read queries | R | Prefer admitted disposable systemd guest with bus; no force or elevation |
| Create synthetic fixtures and run command-scoped overrides | F | Approved Linux-native private directory, normal user |
| Hostname, locale and keymap changes | V or higher | Paper plan only in this lesson; live mutation requires separately approved disposable guest and recovery |

Before proceeding: use a fresh Bash shell as a non-root user. Identify host vs VM vs WSL/container; confirm HOME is on an approved Linux-native filesystem, not a shared host directory. Confirm a tiny write budget (less than 100 KiB is sufficient) and no real data or credentials. Check that the commands used are installed, and inspect local manuals. Do not use root to bypass an unavailable tool or inaccessible configuration. Stop on unknown target, failed fixture creation, unexpected credential prompt, unexpected manager output, untrusted file or lack of authorization. No network lookups of arbitrary names. Read-only queries may still reveal sensitive infrastructure or trigger legitimate on-demand services; keep results local. No host changes, no service restarts, no arbitrary writes to kernel interfaces.

### 7.2 Activity A — identify the running host and manager (R)

Predict which values should agree if you are observing a single UTS namespace and no concurrent rename. Run individually in the admitted shell, checking statuses (the values are private):

```bash
id -u
ps -p 1 -o comm=
command -v hostnamectl
command -v localectl
hostname
uname -n
cat /proc/sys/kernel/hostname
```

Where available, `hostname` without a name, `uname -n` and the procfs value should agree at a stable instant. A different namespace, concurrent name change, restricted procfs, implementation difference or error can invalidate the comparison. Compare locally, record equality and statuses rather than actual names. Never publish host names or namespace identifiers.

If `/etc/hostname` is readable and approved, inspect it locally with `cat /etc/hostname`; an absent file or a mismatch is an observation, not an instruction to fix it. Next, in a preconfigured disposable systemd guest, run:

```bash
hostnamectl --version
hostnamectl status
rc=$?
printf 'hostnamectl query status=%s\n' "$rc"
localectl status
rc=$?
printf 'localectl query status=%s\n' "$rc"
```

If a manager query fails, do not continue with more manager calls as though the service exists. Read the diagnostic and record unavailable bus, denied policy, unsupported implementation or unknown. In a functioning guest, inspect the explicit hostname selectors from §4 and compare configured vs effective values. Inspect `localectl list-locales` and relevant map list only as needed; record whether each is supported. Compare `locale` with the locale manager's default. A mismatch can be valid due to inheritance/overrides. Mark manager-specific practical evidence P if unavailable. Use the sample output in §4/6 for S interpretation only.

Optional local resolution check in an admitted environment (it may follow configured NSS policy, so skip if even a local lookup is not permitted):

```bash
getent hosts localhost
rc=$?
printf 'lookup status=%s\n' "$rc"
```

Expected in many setups (I): one or more loopback results. Exact IPv4/IPv6 result varies. Do not compare against a hard-coded IP as the sole oracle. Do not perform a lookup of `example.invalid` or arbitrary production hostnames. A successful lookup says something about that resolver context, not remote connectivity.

### 7.3 Activity B — compare locale scope (R)

Run the following commands individually in a normal shell. `locale` and `locale -a` may display configuration or installed names; keep only relevant category evidence.

```bash
locale
locale -a
locale charmap
LC_ALL=C locale charmap
LC_ALL=C locale decimal_point
LC_ALL=C printf '%s\n' sample
```

The last example is the roadmap's simple command-scoped override; it prints the same ASCII sample and is not alone proof that a locale changed. `LC_ALL=C locale charmap` on a glibc system typically reports an ASCII-compatible charmap such as `ANSI_X3.4-1968`; do not require that exact spelling on other implementations. Decimal point should be `.` under C. Use an external `locale` command to observe the scope.

Compare a before/inside/after experiment. `locale` must work without unexpected errors before running; if it warns about invalid settings, diagnose first.

```bash
before=$(locale) || exit 1
inside=$(LC_ALL=C locale) || exit 1
after=$(locale) || exit 1
printf '%s\n' "$inside"
if [ "$before" = "$after" ]; then
    printf '%s\n' 'parent locale observation unchanged'
else
    printf '%s\n' 'unexpected difference: investigate'
fi
```

Why use command substitution and quoting? Quoting preserves line breaks as one string, preventing field splitting. A comparison of before and after tests the scope of this experiment, while `inside` demonstrates the selected override. It is not a proof about unrelated processes. If the original effective locale is already C, the output may be very similar; the experiment still verifies that the parent's observation did not change. Do not use an unqualified `export LC_ALL=C` to alter your everyday shell as a workaround.

If an installed UTF-8 locale is available, choose the exact name listed by `locale -a`. A common example is `C.utf8`; do not use it unconditionally. Assign a shell variable to the selected name in this dedicated shell. The conditional example below uses an exact common glibc spelling and cleanly skips if missing:

```bash
if locale -a | LC_ALL=C grep -Fxq 'C.utf8'; then
    UTF8_LOCALE=C.utf8
    LC_ALL="$UTF8_LOCALE" locale charmap
    LANG="$UTF8_LOCALE" LC_CTYPE="$UTF8_LOCALE" LC_ALL=C locale charmap
else
    printf '%s\n' 'C.utf8 unavailable; select an installed UTF-8 locale manually or skip'
fi
```

The first charmap should indicate UTF-8 and the second uses C despite the other two assignments. This uses `grep -F -x -q` only as an exact-membership check (not a new text-processing topic); complex filtering is deferred. If your system lists another exact locale name, use that name after inspecting it and verifying the charmap. A command warning means the result may be unreliable; check stderr as well as exit status.

### 7.4 Activity C — private fixture and deterministic sort (F)

Open a new admitted Bash shell. Run `id -u`, `cd -- "$HOME"`, `pwd -P` first; visually confirm a Linux-native, authorized private home. The following creates fresh synthetic files and is not a system configuration change. If any command fails stop; keep fixture data local. The examples assume GNU coreutils and standard glibc locale tools.

```bash
[ "$(id -u)" -ne 0 ] || exit 1
cd -- "$HOME" || exit 1
umask 077
LAB=$(mktemp -d -- "$HOME/host-config-lab.XXXXXXXX") || exit 1
cd -- "$LAB" || exit 1
printf '%s\n' beta Zebra alpha Alpha 10 2 > names.txt || exit 1
printf '%s\n' 10 2 Alpha Zebra alpha beta > expected.txt || exit 1
printf 'caf\303\251\n' > utf8.txt || exit 1
LC_ALL=C sort -- names.txt > c-sorted.txt || exit 1
cmp -- expected.txt c-sorted.txt
rc=$?
printf 'comparison status=%s\n' "$rc"
```

Expected `cmp` status 0 for identical bytes, 1 for differences, and an error status for trouble (GNU cmp uses 2). If the comparison is not 0, stop and inspect the fixture and tool behavior; do not overwrite expected output to make the test pass. `printf` octal escapes intentionally create the precomposed UTF-8 bytes independent of how your editor saves text. The `umask` protects the fixture, and affects only this shell and children until the shell exits. No global locale is changed.

Inspect the sorted output and verify order independently by comparing the first differing ASCII bytes. Check the UTF-8 fixture:

```bash
wc -c < utf8.txt
LC_ALL=C wc -m < utf8.txt
```

On the GNU/glibc track these return 6 and 6, respectively (C treats each byte as a character for this GNU utility test). With the selected valid UTF-8 locale, substitute its exact name into the scoped commands in Activity B and compare `wc -m < utf8.txt`. For example, if `C.utf8` is confirmed installed:

```bash
LC_ALL=C.utf8 wc -m < utf8.txt
LC_ALL=C.utf8 sort -- names.txt > utf8-sorted.txt
cmp -- c-sorted.txt utf8-sorted.txt
rc=$?
printf 'collation comparison status=%s\n' "$rc"
```

The UTF-8 character count is expected to be 5, including newline. `cmp` may return 0 or 1 depending on locale/input. Either can be valid; any other error must be diagnosed. Do not interpret equal sort output for this ASCII input as proof that two locales are equivalent. If another installed UTF-8 locale is used, create its output at the same new fixture path, compare the observed order and record which locale was selected. If no suitable locale exists, leave this gate pending rather than changing the system or installing software just for this activity.

Optional decimal-separator check: if a valid `de_DE.utf8` or equivalent installed locale is available, use its exact name with `locale decimal_point` and compare to C. If missing, use the worked example in §5 as I. Do not hard-code a decimal comma based only on the name; record observed data. The numeric example does not require parsing an actual localized CSV.

### 7.5 Activity D — build a small reproducible reporting script (F)

The problem: two developers sort the same manifest using different default locales. We need an invariant byte-order report, verified against a known oracle, without altering system configuration. The script below is a guided example, not a production artifact. It uses the tiny fixture created in Activity C. Work only inside that same private directory; confirm `pwd -P` matches LAB, check ownership and that `names.txt` and `expected.txt` are the regular files you created. Stop if unexpected files or links exist. This script reads only fixed synthetic file names. It does not accept arbitrary input or run privileged operations.

Create `make-report.sh` with an editor or the literal here-document below. The quoted delimiter prevents expansion while creating the script.

```bash
cat > make-report.sh <<'SCRIPT'
#!/bin/sh
# Run only inside the private host-config lab directory.
set -u
umask 077
if [ "$(id -u)" -eq 0 ]; then
    printf '%s\n' 'refusing root' >&2
    exit 2
fi
if [ ! -f names.txt ] || [ -L names.txt ] || \
   [ ! -f expected.txt ] || [ -L expected.txt ]; then
    printf '%s\n' 'missing or unsuitable fixture' >&2
    exit 2
fi
# Prevent unbounded input in this teaching example.
bytes=$(wc -c < names.txt) || exit 2
[ "$bytes" -le 1024 ] || exit 2
bytes=$(wc -c < expected.txt) || exit 2
[ "$bytes" -le 1024 ] || exit 2
if [ -L report.txt ] || { [ -e report.txt ] && [ ! -f report.txt ]; }; then
    printf '%s\n' 'unexpected report destination' >&2
    exit 2
fi
# Temporary file and destination are on the same fixture filesystem.
tmp=$(mktemp ./report.tmp.XXXXXXXX) || exit 2
trap 'rm -f -- "$tmp"' EXIT
trap 'exit 2' HUP INT TERM
if ! LC_ALL=C sort -- names.txt > "$tmp"; then
    printf '%s\n' 'sort failed' >&2
    exit 2
fi
if ! cmp -s -- expected.txt "$tmp"; then
    printf '%s\n' 'verification failed; report not replaced' >&2
    exit 3
fi
mv -fT -- "$tmp" report.txt || exit 2
printf '%s\n' 'verified report published'
SCRIPT
sh -n make-report.sh || exit 1
sh make-report.sh
rc=$?
printf 'script status=%s\n' "$rc"
cmp -- expected.txt report.txt
```

The `-T` option of GNU mv treats the destination as a file path, not a directory; this lesson uses the GNU implementation. The temporary file is created privately, sorted with an explicit locale, independently compared, then renamed into the report destination. A failed comparison leaves any previous report intact. This is bounded teaching logic, not a general defense against concurrent adversarial changes, a secure parser, a distributed lock or a crash-durable transaction. The private directory and absence of other writers are assumptions. Atomic rename within the same filesystem is distinct from crash durability (lesson 18). No untrusted inputs or symlink races are part of the exercise. Stop rather than rerun automatically after unexpected failure.

Controlled negative test: preserve the known good input and report, then change just the synthetic input by adding an unexpected line. Verify the report did not change. Execute in the same admitted fixture only, once; these paths must be unused before starting the negative test.

```bash
cp -- names.txt original-names.txt || exit 1
cp -- report.txt before-failure.txt || exit 1
printf '%s\n' unexpected >> names.txt || exit 1
sh make-report.sh
rc=$?
printf 'negative-test status=%s\n' "$rc"
[ "$rc" -eq 3 ] || exit 1
cmp -- before-failure.txt report.txt || exit 1
cp -- original-names.txt names.txt || exit 1
sh make-report.sh || exit 1
cmp -- expected.txt report.txt || exit 1
```

Expected (I): the first negative run returns 3 with a verification failure; the prior report remains equal to the saved copy. Restoring input and rerunning returns 0, with the report matching the oracle again. Check that no `report.tmp.*` files remain by inspecting `ls -la` of the private fixture. An exit code alone is insufficient; the independent byte comparison matters. This deliberately simulates input drift, not a real system fault. The script does not test concurrent writers, invalid arbitrary path inputs or locale behavior of every installed utility.

### 7.6 Cleanup and evidence

Record expected and actual results, local version details, statuses, discrepancies, and whether any optional checks were skipped. Redact the private path and identity before sharing. Keep only synthetic evidence that you need. Verify `pwd -P` is the exact created directory; check `ls -la` for unexpected entries and inspect the known file types. Stop if an unexpected link, mount, file or owner is present. Close any other process using the directory. The commands below remove only the named files you created, not recursively; absent optional files are acceptable.

```bash
rm -f -- names.txt expected.txt utf8.txt c-sorted.txt utf8-sorted.txt \
    make-report.sh report.txt original-names.txt before-failure.txt
cd -- "$HOME" || exit 1
rmdir -- "$LAB"
rc=$?
printf 'fixture removal status=%s\n' "$rc"
```

If rmdir fails because the directory is not empty, preserve the evidence and inspect it rather than escalating or recursively deleting. Confirm the exact lab directory no longer exists after successful cleanup. Exit the dedicated shell to discard its temporary variables and umask. No persistent host configuration was modified; no global rollback is necessary. If you accidentally changed host settings, stop, notify the configuration owner, preserve console access and follow the authorized recovery plan; do not guess prior values or run additional modifications.

## 8. Safe host configuration change planning (S)

The guided lab intentionally does not change the hostname, global locale or keyboard. Nevertheless, an engineer must understand the lifecycle of an authorized change. The following is a paper exercise for an isolated, disposable guest with no customer data, external dependencies or host shares. Do not execute the state-changing commands in §4 and §6 merely to complete this plan.

### 8.1 Change request: standardize a training guest

The fictional guest currently has static name `lab-old`, pretty name `Training Old`, UTF-8 system locale and a US console layout. The request is to use `lab-worker-01` and make a reporting task deterministic. The initial proposal is to set `LC_ALL=C` globally and rename the guest immediately. Reject the global override: a command-specific `LC_ALL=C` for the reporting task achieves its explicit byte-order requirement without affecting unrelated language and UTF-8 behavior. Treat the rename as a separate change with its own owner and justification. There is no reason to change the keyboard in this request.

| Phase | Required action and decision |
|---|---|
| Define desired state | Document exact intended static and pretty names, whether transient should change, why report needs C, and which settings remain unchanged. |
| Inventory | Verify guest identity and console access; read baseline runtime name, persisted configuration, manager properties, current locale, installed locales and applicable keyboard settings. |
| Dependency check | Find authorized synthetic service and job configurations that reference old name; identify provisioning ownership, name-resolution owner, log labeling, certificates, inventory and backups. Avoid global searches. |
| Safeguards | Obtain approval and maintenance window; take recoverable guest snapshot, verify an independent backup of relevant configuration (including metadata and absent-file states), check recovery credentials without logging them. |
| Candidate review | Validate name rules and installed locale values; compare proposed configuration to baseline; determine whether other properties are affected by the selected version-specific command. No copy-paste of unrelated config. |
| Execution plan | Authorized operator performs one smallest scoped change at a time in guest only; no elevation if not needed, no forced operations or network changes. Stop at unexpected output. |
| Validation | Check persistent name and runtime name independently, verify expected manager properties, authorized local resolution and dependent synthetic service/job output; compare report bytes and confirm unrelated locale/keyboard remain unchanged. |
| Persistence check | Plan a supervised later reboot in the isolated guest only if needed and approved; confirm boot behavior and provisioning policy. No reboot required here. |
| Rollback | Trigger on mismatch, lost access, unintended locale/keymap change or functional failure; restore exact captured prior settings including absent fields through approved owner procedure; verify current and persistent state. Use recovery console/snapshot if needed. |
| Close | Record actual vs intended state, tests, residual risk, rollback availability and configuration owner sign-off. |

Snapshot recovery may discard newer data or fail to restore state outside the guest. An independent configuration backup must be readable and sufficiently complete; a text copy without ownership/mode metadata may be inadequate for operational restoration. Do not overwrite a file known to be managed by a provisioning agent without the owner's approval. If a change crosses local configuration boundaries (DNS, external inventory or certificates), a guest snapshot alone cannot restore those external dependencies. Escalate to their owners rather than inventing a repair.

For a separate keyboard change, plan a console that remains accessible even if mapping changes, record both VC and graphical defaults, validate the exact layout and variant, assess early-boot and login effects, use non-secret test strings, and restore both mappings if necessary. Do not use a login passphrase to test a keyboard, perform a live mapping change on your primary system, or deliberately introduce a lockout.

## 9. Troubleshooting and diagnostic reasoning

### 9.1 Investigation procedure

1. Identify the symptom precisely: wrong local name, failed lookup, unexpected locale, wrong displayed characters, unexpected keyboard input, or failed configuration-manager query.
2. Identify the relevant process, namespace, machine, session and version. Ask whether the behavior occurs in the login shell, a job, a service, a GUI or a remote client. Do not infer service environment from a shell prompt.
3. Collect bounded observational evidence: a command result and its status, the approved configuration source, and one independent check. Use the least privilege necessary.
4. Form one hypothesis and predict the next observation. Compare it against actual evidence before proposing a change.
5. Prefer the smallest scoped, reversible correction. For example, choose command-scoped locale for an invariant report instead of global locale modification.
6. Re-run positive and negative functional checks. Record what remains unknown and escalate if ownership or safety is unclear.

| Symptom | Possible explanation (not a diagnosis) | Next evidence / safe action |
|---|---|---|
| `hostnamectl` fails but `hostname` works | Client installed, system bus or manager unavailable | Record PID 1 and diagnostic; use `uname -n`/procfs, mark manager gate pending. |
| Static name and running name differ | Runtime override, boot override, provisioning or namespace mismatch | Compare namespace context and approved persisted file; consult owner. Do not rename immediately. |
| Local hostname lookup works but another client cannot resolve it | Local hosts entry or NSS module; different resolver contexts | Confirm actual resolver path in authorized scope, ask resolver owner for remote evidence. |
| Prompt still shows old name | Prompt cached or hard-coded | Compare fresh kernel read; inspect own prompt config, not DNS. |
| `localectl status` shows UTF-8 but `locale charmap` shows ASCII | Process override or different context | Check LC_ALL/LC_CTYPE/LANG for the target process by approved, scoped method; do not dump entire environment. |
| Locale warning about setting LC_* | Name unavailable, malformed or invalid locale data | `locale -a`, exact installed spelling and charmap; use a valid scoped setting or escalate generation needs. |
| Two sorted files differ | Different inputs, options, locale tables or utility versions | First compare input bytes; compare command options, locale, version and exact expected order. |
| A CSV numeric field is rejected | Localized decimal format conflicts with schema | Inspect synthetic value and parser requirements; specify invariant format at producer/parser boundary. |
| UTF-8 text shows incorrect glyphs | Bytes, decoding, terminal or font problem | Compare known fixture byte count and UTF-8 charmap; check rendering separately. Do not change keyboard blindly. |
| Keys produce unexpected punctuation | Console or desktop input map differs | Compare reported defaults and session-specific input settings; test harmless text, preserve console access. |
| Change lost after guest restart | Transient state or provisioning owner | Review captured persistent setting and boot policy; seek authorized reconciliation. |

### 9.2 Guided simulated incidents

**Incident A — wrong layer of identity.** A fictional service logs `lab-worker-01`, local `getent` succeeds, but an authorized external test client reports unresolved name. The local `/etc/hosts` includes the name. This is consistent with local-only resolution, not proof of a DNS failure. The smallest next check is to obtain the external client's configured resolution evidence through its owner. Renaming the host again would introduce an unrelated state change. Even after resolution works, verify the intended service through a functional test, not just the lookup.

**Incident B — scheduled manifest differs.** Same known input bytes and sort implementation; interactive `locale` reports a UTF-8 language-specific collation, but a scheduled task uses C. Order differs. The test contract requires bytewise ASCII ordering. Set `LC_ALL=C` specifically for the sort operation in a reviewed job script, then test the exact output against an independent expected file and test rejection of changed input as in Activity D. If application-level Unicode ordering is required instead, document the selected collation and version requirements; do not force C universally. There is no need to change global locale, scheduler timezone or system clock.

**Incident C — false proof of locale change.** `localectl` reports the proposed locale after a hypothetical approved change, but an existing service still formats numeric values using old conventions. The service may retain its original environment or use its own formatting library. Inspect only relevant, authorized unit settings and application diagnostics. The next step is a review of the application-specific configuration and an approved test in a new process. Restarting all services is neither evidence nor an acceptable default remedy. Revisit service reload and restart boundaries in SC06 if a specific restart is justified.

**Incident D — keyboard and encoding confusion.** A graphical desktop inserts unexpected punctuation while files have correct UTF-8 byte sequences. A console default is US, the desktop uses another input source. This supports investigating the session's active mapping, not rewriting the dataset or locale files. No real passwords should be typed for diagnosis. A harmless key sequence and the desktop's input settings are appropriate evidence. Record the difference between default and session state.

### 9.3 Compatibility and operational limits

| Environment | What can be learned safely | What remains conditional |
|---|---|---|
| Native Linux | Kernel name observations, shell locale and synthetic fixture | No global mutation on primary machine. Manager availability varies. |
| Disposable Ubuntu/Debian guest | Manager queries if systemd and bus available; distro-specific config locations; private fixture | Installed locale packages and integration differ by release; no state change required. |
| Fedora/RHEL-compatible guest | Compare systemd-style files and available locale data | Do not assume Debian package/file paths or locale generation tools. |
| WSL | Linux shell locale, kernel name in WSL context, fixture in Linux home | WSL version/configuration affects systemd availability; WSL may set hostname and generate hosts entries. Windows keyboard and WSL graphical integration differ. No WSL/Windows configuration edits. |
| Restricted container | Namespace name and locale experiments if tools present | Manager/bus, locale data, keymaps and procfs may be missing; never mount host bus or request privileged mode. |
| Cloud VM | Inspect if already available and authorized; reason about provisioner-owned defaults | Cloud-init/provider policy can override settings; no paid cloud instance needed. Do not change metadata or public DNS. |
| No suitable environment | Predict scope, interpret illustrative outputs, paper change plan | Actual manager, locale and fixture evidence remains P. |

Locale behavior depends on libc, installed data, utility implementation and application choices. BusyBox or musl-based systems can have different options and locale support from GNU/glibc. The script uses GNU `sort`, `cmp`, `mktemp`, `mv -T` and normal POSIX shell semantics; it is not a claim of universal portability. If an option is unavailable, use a compatible admitted guest or perform the paper exercise. Missing map files or a headless guest do not establish a keyboard defect. Do not purchase tools or create a privileged environment for this lesson.

## 10. Engineering applications and trade-offs

Host identity and locale management are ordinary operational foundations, not separate AI algorithms. Their value appears whenever reproducibility, diagnosis and safe configuration ownership matter.

| Discipline | Practical example | Engineering judgment |
|---|---|---|
| Software engineering | Deterministic build manifest | Use explicit collation where contract requires it; keep user-facing text localized. |
| Data engineering | Sorting partition names and numeric export | Explicit input encoding/schema and locale-aware or invariant formatting as appropriate; sort order is not numeric order. |
| DevOps/SRE | Identify nodes in monitoring and operational runbooks | Correlate stable inventory ID with name, namespace and timestamp; verify changes through actual service health. |
| ML engineering/MLOps | Reproducible dataset/model artifact manifest | Explicit encoding, consistent sorting and verified checksum manifest; do not infer dataset equivalence from names alone. |
| Generative AI/agent engineering | Multilingual text ingestion and log analysis | Preserve UTF-8 and Unicode semantics; forcing C across the whole application can harm language-aware processing. |
| Backend/distributed systems | Service identity and logs across instances | Distinguish host name, service endpoint, DNS and authenticated identity; avoid relying on a local prompt for global routing. |
| Cloud/platform/AI infrastructure | Provisioned GPU or batch worker identities | Use image/provisioner ownership and stable identifiers; avoid unmanaged renames and extra compute costs. |

Engineering trade-offs: C locale provides a simple invariant for byte-oriented tools, but language-appropriate collation may be important for human-facing search and reporting. A UTF-8 locale preserves multibyte interpretation, but identical locale names do not guarantee identical collation tables across versions. Explicit configuration and verification increase maintenance effort but reduce debugging ambiguity. System-wide defaults simplify baseline administration but affect many workloads; per-workload configuration narrows the blast radius and must be documented. Local host mappings are easy for tiny offline labs but do not scale as distributed naming infrastructure. Detailed service discovery, DNS, infrastructure-as-code and production rollout strategies belong to later modules.

For professional handoff, document the owner, environment version, expected hostname and locale contract, affected process, redacted diagnostic evidence, rollback condition and unresolved questions. Never treat hostname, locale or keymap change as a performance optimization without evidence. No hardware purchase or costly benchmark is necessary here.

## 11. Independent exercises (do not consult complete solutions before attempting)

Perform the independent exercises only within the admission rules. Explain your reasoning in your own words, then compare predictions with observations. The prompts specify acceptance checks but intentionally do not supply complete solutions.

### Foundation

1. Draw three distinct layers for local name, resolver and application service identity. Label what `/etc/hostname`, `/etc/hosts`, `uname -n` and `getent hosts` answer. Explain two things a lookup success cannot prove.
2. Given a valid static name, a different DHCP-proposed transient name and a pretty display label, predict the manager's normal selection. Describe two exceptions/limitations and how you would check the current runtime name without changes.
3. Classify `lab-gpu-2`, `Lab GPU 2`, a 64-character single-label ASCII name and a dotted DNS-style name: suitable static/transient name, display name, or requires validation. Explain the label/system limit distinction, not just the length.
4. Given LANG, LC_TIME, LC_COLLATE and LC_ALL values, construct a category-precedence matrix with at least four combinations (assume installed locale names); include an unset LC_ALL and a conflicting nonempty LC_ALL. Predict the effective category for each.
5. In a new private fixture, create a tiny valid UTF-8 string with one non-ASCII character. Predict byte and character count including any newline. Compare C and an available UTF-8 locale. Identify encoding vs display vs collation.

### Intermediate

6. Create a new six-line synthetic ASCII manifest with digits and mixed case. Independently calculate the bytewise ordering before invoking sort. Run one command-scoped C experiment and one installed UTF-8 experiment. Compare bytes and statuses, then prove your parent shell observation remained unchanged. Explain why equal outputs do not mean equivalent locales.
7. Inspect an authorized guest using `hostnamectl status`, `localectl status` and relevant read-only fallback commands. Submit a redacted three-column inventory of configured, observed and unknown properties. If a bus or tool is missing, document the error and what still can be verified. Do not elevate or install anything for the exercise.
8. A job produces a localized decimal separator that violates a documented machine format. Propose a small command-specific change or explicit format contract. Define one valid and one rejected input and how you would verify output, without changing the system locale. Use synthetic data only.
9. In a fresh fixture, design your own small report command or shell script with a deterministic locale, bounded input, explicit error detection and independent oracle. Test a correct input and one controlled changed input; preserve an existing good output on failure. Do not copy Activity D verbatim. Demonstrate cleanup and explain what the script does not protect against.

### Advanced within scope

10. Draft a no-execution change request for a guest hostname rename. Include identity, configuration owner, runtime and persistent settings, service dependencies, local/remote resolution ownership, backup, recovery console, validation and rollback. Include a scenario in which the change should be rejected.
11. A headless guest reports no console keymap and the graphical desktop on another machine maps keys differently. Explain what can be concluded and what requires separate session evidence. Propose a harmless test and safe rollback plan on paper; do not change maps.
12. Write a short incident report: a scheduled data-processing task running under a different locale produces a manifest mismatch after a provisioned guest is renamed. Separate the hypotheses; list evidence to confirm or refute each; identify a minimally scoped correction and verify both functional behavior and identity context. Do not infer a DNS outage, clock problem or locale bug without evidence.

Hints if blocked: start with the ownership diagram, ask which layer the command observes, and inspect local help for exact options. For the independent script use known synthetic expected output rather than comparing the same command twice. Seek prerequisite revision if you cannot interpret status or quoting. Keep solutions out of your assessment record until you have attempted the tasks.

## 12. Evidence and mastery verification

### 12.1 Evidence template

Record only synthetic or redacted observations. For every activity include:

| Field | Your entry |
|---|---|
| Lesson and activity | File 34, exercise identifier |
| Environment/version | Distribution, relevant utilities, libc where known, PID 1, guest/host context (redacted) |
| Safety admission | Normal-user status, approved target, fixture isolation, budget and stop condition |
| Hypothesis / expected result | Before running the command |
| Command and status | Redacted command/context; exact return code and relevant diagnostic |
| Actual observation (E) | Relevant category, equality, counts or output; no private host identifiers |
| Independent oracle | Expected manifest/byte count, fresh kernel comparison or actual workload check |
| Difference and explanation | If unexplained, mark incomplete instead of guessing |
| Cleanup / recovery | Verified fixture removal or plan-only rollback; no mutation to real system |
| Evidence class and decision | E, D, I, S or P; completed, partial, blocked, remediation needed |

Do not submit whole environment dumps, `/etc/machine-id`, real DNS names, private IPs, raw journal records, secrets or login screenshots. Record redacted equality or field presence rather than exact host identity. A documented behavior or sample manager output is not live execution evidence.

### 12.2 Lesson-level proposed mastery gate

| Competency | Required demonstration |
|---|---|
| Identity and configuration | Explain static/transient/pretty, runtime/persistent and hostname vs resolver independently; draw and defend the model. |
| Local observation | Compare actual runtime name using two independent read interfaces and identify namespace/manager limits. |
| Manager inspection | Interpret actual hostnamectl/localectl results in an admitted functioning guest; verify version and compare with process locale and available settings. Mark pending if unavailable. |
| Locale selection | Correctly predict category precedence for at least four combinations and prove a per-command override does not mutate parent settings. |
| Data reproducibility | Verify a known bytewise sort and valid UTF-8 count, compare alternative locale and explain differences. Missing UTF-8 support leaves that practical gate pending. |
| Independent engineering | Complete own bounded synthetic task, positive/negative verification, preserved prior output or appropriate failure behavior, cleanup. |
| Operational safety | Submit authorized paper change/rollback plan with smallest scope, dependency check and stop criteria; no live global change is necessary. |
| Evidence integrity | Label all actual, hypothetical and pending results correctly, redact identities and explain what was not proved. |

These are proposed lesson checkpoints, not source-defined numeric marks. The module's eventual mastery assessment and lab acceptance criteria govern formal progression. No unsafe operation is required to satisfy this lesson. Do not mark a manager competency demonstrated solely on paper; a simulated answer can pass conceptual reasoning, not a live operational gate. Remediation: revisit §2–3 for identity errors; §5–6 for locale or keyboard confusion; Module 01 environment and shell scripting for scope/errors; §7 for independent evidence; §8–9 for unsafe change planning. Repeat the relevant independent task with new synthetic data. Seek an approved preconfigured guest if a practical gate remains blocked.

## 13. Knowledge consolidation and next curriculum handoff

Remember the distinctions: kernel name is not a DNS record; a stored name is not necessarily the running name; pretty hostname is a descriptive label; locale is not timezone, keyboard or encoding conversion; system defaults are not every process's effective environment; an available executable is not proof its manager works. Verify the relevant layer and result before changing configuration. A command-scoped C locale can stabilize byte-oriented sorting, but is not a general-purpose global setting for multilingual AI applications.

SC07 is now conceptually complete: recurring cron, systemd timers and one-time jobs, time synchronization, and host configuration. Reuse these foundations in [Lab 07](../Labs/07-scheduled-job-with-cron-or-systemd-timer.md) and [local service operations project](../Projects/02-local-service-operations-and-log-retention-runbook.md). Scheduled-job activation, timestamp and locale evidence should remain separate from actual job success. Module 03 extends text processing and locale-sensitive tool use; Module 04 owns detailed DNS, SSH and networking; Module 05 owns performance diagnosis. Do not duplicate those topics here.

The next scheduled topic is [35-ulimit-prlimit-and-resource-limits.md](../SC08-Resource-Limits-Kernel-Parameters-and-Isolation/35-ulimit-prlimit-and-resource-limits.md) (37/70). It develops process resource constraints and inheritance rather than host naming. Reuse the process-context reasoning from this lesson, but wait for the next learning instruction. Completion of this file alone does not establish module mastery.
