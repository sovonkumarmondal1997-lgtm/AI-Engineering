# Linux Hostnames, `/etc/hosts`, `/etc/resolv.conf` and NSS Resolution

**Parent discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC01-Network-Interfaces-Routing-DNS-and-Configuration/`  
**Lesson:** 03 — third scheduled theoretical lesson

## 1. Purpose, prerequisites and learning outcomes

Suppose an AI engineer opens a connection to `model-api.lab.test`. The application initially has a name, not necessarily an IP address. Before the kernel can route an ordinary IP packet to the intended server, the application needs a suitable destination address. The operating system and application have several ways of obtaining that address. A wrong answer, an absent answer, or a slow lookup can make an otherwise healthy service appear unavailable.

This lesson teaches the **client-side name-resolution mechanism** in Linux: the local hostname, static name mappings, resolver configuration, the Name Service Switch (NSS), generated configuration and caching. It is not a lesson in running authoritative DNS servers. Lesson 07 will develop DNS record queries and diagnostic tools in greater depth; Lesson 29 covers network-manager configuration.

### 1.1 Prerequisite check

| Previous learning | What you must bring forward | Check before continuing |
|---|---|---|
| Stage 0 computer networking and Internet fundamentals | Client/server, IP, DNS awareness | Explain why a name and an address are different. |
| Stage 0 security and virtualization | Trust boundaries, host/guest isolation | Explain why changing a shared system configuration affects other users. |
| Module 00 stage overview | Safe execution, lab admission, evidence and documentation | Identify the approved environment, target, permissions and recovery boundary. |
| Module 01 Linux command line | `grep`, pipes, exit status, quoting, `if`, command availability | Interpret exit 0 and nonzero; distinguish reading and writing. |
| Module 02 system administration | File ownership, symbolic links, service status, backups | Explain a symlink versus a regular file. |
| Module 03 text processing | Fields, comments, evidence and redaction | Read a whitespace-separated mapping without sharing unrelated data. |
| [Lesson 01](01-network-interfaces-ip-addresses-subnets-and-loopback.md) | IP families, prefixes, loopback | Explain `127.0.0.1` and `::1`. |
| [Lesson 02](02-ip-addr-link-route-and-neighbor.md) | Kernel links, addresses, routes and neighbors | Explain why an IP route does not resolve a hostname. |

If a prerequisite fails, revise that specific topic and repeat its check. Do not proceed to any dependent practical activity merely because you have read the preceding files.

### 1.2 Outcomes and learning plan

After completing the lesson you should be able to:

- Distinguish a local hostname, a fully qualified domain name (FQDN), a DNS search suffix, an IP address and an application endpoint.
- Read and explain the structure of `/etc/hosts`, `/etc/nsswitch.conf` and `/etc/resolv.conf`.
- Trace a typical glibc application lookup through NSS and explain how other applications can behave differently.
- Interpret source ordering, result statuses and explicit NSS actions.
- Compare a configured NSS lookup with a scoped files-only lookup and distinguish missing local data from DNS failure.
- Explain stub resolvers, recursive resolvers, positive and negative caching, DNS search paths and their limitations.
- Recognize generated resolver configuration, systemd-resolved, NetworkManager and environment-specific behavior.
- Safely collect evidence, propose a justified next test and design a recoverable change plan without modifying the primary system.

Suggested learning allocation: 2–3 active hours plus revision and optional admitted lab work. This is a planning estimate, not a mandatory duration. Follow theory → predict → guided inspection → worked scenarios → independent exercises → evidence → mastery. Use installed `man` pages or the approved stage documentation register for local version-specific options.

## 2. Mental model: from name to address to service

### 2.1 Why names exist

An IP address identifies a network-layer endpoint within a routing context; a hostname is a human- or machine-readable label. An application can use a stable name while the addresses behind it change. For example, clients of a model-serving service can continue to use the same service name when a replacement machine takes over, provided the name system and other service dependencies are correctly updated.

| Term | Illustrative value | Meaning |
|---|---|---|
| Local hostname | `engineer-vm` | Name assigned to the local system/UTS namespace. |
| DNS label | `model-api` | One component of a domain name. |
| FQDN | `model-api.lab.test.` | Complete DNS name, ending at the root (the last dot). |
| Search suffix | `lab.test` | Domain that a resolver may append to a relative name. |
| IPv4 address | `192.168.56.20` | Numerical destination in an example private subnet. |
| IPv6 address | `2001:db8:56::20` | Documentation-only IPv6 example. |
| Application URL | `https://model-api.lab.test:8443/health` | Scheme, name, port and resource path. |

The final root dot is commonly omitted when humans write a fully qualified name. In DNS lookup syntax its presence marks an absolute name; without it, search rules may apply. URL parsing and TLS identity rules are separate, so do not blindly add a dot to production application URLs. `.test` and `.invalid` are reserved names for examples; they are not a license to generate network traffic. Example addresses and names in this file are not discovered targets.

A machine's hostname is not automatically a DNS record. Several names can point to one address; one name may map to several addresses; different DNS views may return different addresses. The name printed by a shell prompt can be customized and is not reliable proof of system identity. DNS answers are not proof of authorization or authenticated server identity.

### 2.2 A typical client-side lookup

```text
Application: https://model-api.lab.test:8443/health
          |
          | parse URL; request address(es) for hostname
          v
User space: application resolver (often libc getaddrinfo)
          |
          +--> NSS hosts database policy, if application uses glibc NSS
          |      +--> files: /etc/hosts
          |      +--> other configured sources / local resolver service
          |      +--> dns: resolver settings -> DNS server
          |
          +<-- address candidates or lookup failure
          |
          | choose address + transport endpoint, try connection
          v
Kernel: routing policy -> output interface / next hop -> packet delivery
          |
          v
Server: listener -> protocol negotiation -> application behavior
```

This is a teaching diagram, not a universal call sequence. DNS lookups can themselves need kernel routing, even before the destination application address is known. A local stub can receive a lookup on loopback and issue a separate network query upstream. The kernel generally routes numerical addresses; it does not consult the application's `/etc/hosts` line to decide a route.

A traditional application calls a library interface such as `getaddrinfo()` to obtain possible socket-address structures. The library can return multiple IPv4/IPv6 candidates. Which addresses are returned and in which order depends on requested family, flags, sources and system policy. The application then decides which to attempt, sometimes in parallel or with fallback. There may be further steps for TLS, HTTP and authentication. A proxy can resolve the origin name on behalf of the client instead. Some runtimes implement a DNS client directly; browser encrypted DNS and application-level resolver caches are other reasons that `getent` is not a perfect replica of every application.

### 2.3 Four questions to keep separate

| Question | Evidence needed |
|---|---|
| What name was requested? | Exact application input, suffix and environment. |
| Which address did the lookup return? | Scoped lookup evidence from the relevant resolver path. |
| Can traffic get to that address and port? | Route, permitted connectivity and socket tests (later lessons). |
| Is the intended application functioning securely? | Protocol, identity, authorization and application response checks. |

**Worked scenario (illustrative):** A client receives `192.168.56.20` for a model API. Its route and SSH to an authorized server work, but the HTTP service is stopped. Name resolution succeeded; neither a DNS change nor an edit of the hostname will start the application. Conversely, an IP-based test to the same authorized endpoint can work while a name-based test fails. That difference suggests investigating resolution, but differing TLS names, proxies and virtual-host routing are also possible.

## 3. The local hostname and persistent naming

Linux maintains a runtime hostname associated with the UTS namespace. A container may have a different UTS hostname from its host; UTS and network namespaces are different isolation mechanisms. A persistent hostname is commonly configured in `/etc/hostname` on systemd-based distributions and applied during boot. Cloud-init, VM provisioning or container runtimes may supply it instead. A DHCP-assigned or transient hostname may differ from the static configuration. The local hostname, DNS registration and reverse DNS are independent.

The ordinary `hostname` command with no arguments reads the current name on common Linux implementations. `uname -n` reads the kernel nodename. These do not ordinarily require a DNS query. Options such as `hostname -f` on some implementations attempt resolution to derive a canonical name; it is not simply reading a kernel property and may fail or invoke a network lookup. `hostname -I` on supported implementations shows assigned addresses rather than the result of resolving a name; use `ip addr` as taught in Lesson 02 for the interface context. Do not assume every `hostname` implementation supports the same flags.

Do not run `hostname NEWNAME`, `hostnamectl set-hostname` or edit `/etc/hostname` in this lesson. These change state or persistent configuration and may affect logging, provisioning, local applications or cluster membership. An existing hostname does not establish an authoritative FQDN and does not prove uniqueness or access rights.

## 4. `/etc/hosts`: static local name mappings

### 4.1 Format and meaning

This text file associates IP addresses with names in the environment where the application reads it. It is often used for bootstrapping, loopback and small local mappings. The typical entry is:

```text
IP_ADDRESS  CANONICAL_NAME  OPTIONAL_ALIAS_1 OPTIONAL_ALIAS_2  # comment
```

Spaces or tabs separate fields. The first field is a numerical IP address, not a CIDR prefix or URL. The next field is the canonical name for this entry; subsequent fields are aliases. A `#` starts a comment. Blank lines are ignored. Entries may use IPv4 or IPv6. The file cannot encode service port numbers, URL paths, DNS record TTLs or wildcard domain policies.

**Illustrative file only — do not replace your actual `/etc/hosts`:**

```text
127.0.0.1       localhost
::1             localhost ip6-localhost
192.168.56.20   model-api.lab.test model-api
192.168.56.30   dataset.lab.test dataset
2001:db8:56::20 model-api.lab.test model-api
```

Reading the third line field by field: the IPv4 address is `192.168.56.20`; the canonical name in the entry is `model-api.lab.test`; the alias is `model-api`. If the `files` source is consulted and returns this mapping, the name may resolve to that address. The last line provides an IPv6 example for the same name. An application may receive more than one candidate and need a usable route for its chosen family. The canonical name in this file need not be the name the DNS system considers canonical.

On some Debian-derived installations, a line such as `127.0.1.1 engineer-vm` maps the machine name to a loopback address. This is a distribution convention, not a requirement of DNS or IPv4. A peer attempting to connect to a loopback address reaches itself, not the engineer VM. Do not remove an existing line just because it differs from the example.

### 4.2 What a hosts entry does not do

- It does not configure an IP address on an interface or make a remote address reachable.
- It does not create a DNS zone or distribute entries to other machines.
- It does not bind a service to an address or open a firewall port.
- It does not verify the service's certificate or SSH host key.
- It does not expire automatically using DNS TTL.
- It is not a secure allowlist. An incorrect or malicious local mapping can direct clients to unintended endpoints.

Applications may hold cached answers after a change. A host-file edit might affect future lookups through NSS but not an already-open connection or an application that bypasses that source.

## 5. NSS: how Linux selects name-information sources

### 5.1 Why there is a switch

The GNU C Library (glibc) supplies name-service interfaces for hosts as well as other databases such as users and groups. NSS separates the application API from the sources that supply information. A source can be a local file, a DNS resolver or an optional service/plugin. This means an application using the API does not have to know how each source stores data.

`/etc/nsswitch.conf` describes lookup policy on glibc-based systems. For this lesson only the `hosts:` database matters; do not print unrelated databases or change policy.

```text
hosts: files dns
```

Interpretation: consult the local files source first; under normal default action rules, a matching result returns immediately, while a missing entry allows lookup to continue to the DNS source. The actual configuration can contain other sources or bracketed actions.

| Source name | Foundational interpretation | Important condition |
|---|---|---|
| `files` | Read local static mappings for hosts. | Uses the environment's `/etc/hosts`. |
| `dns` | Use the traditional DNS lookup backend. | Reads applicable resolver settings; may send DNS to a local stub. |
| `resolve` | Use systemd-resolved through its NSS module. | Plugin and running service needed. |
| `myhostname` | Synthesize local host-related names through an optional NSS module. | Only if installed and selected. |
| `mdns*` | Optional multicast name-resolution integrations. | Implementation, domain and local policy matter. |

These tokens are not universal; support depends on libc and installed providers. NSS is not a DNS wire protocol. `resolve` and `dns` may reach the same underlying DNS service through different interfaces. Do not add an unfamiliar NSS token or install a module simply because a sample includes it.

### 5.2 Source result statuses and control actions

A source returns a status indicating whether it was able to satisfy the lookup. The NSS policy determines whether to stop or try another source.

| Status | Meaning at NSS level | Default action for normal lookups |
|---|---|---|
| `SUCCESS` | Suitable result returned. | `return` |
| `NOTFOUND` | Requested entry not found by this source. | `continue` |
| `UNAVAIL` | Source unavailable or cannot operate. | `continue` |
| `TRYAGAIN` | Temporary condition; operation may be retried. | `continue` |

A DNS server's wire-level result (such as NXDOMAIN) is not itself an NSS status; the backend translates outcomes into its API. `return` stops the current source search; it does not mean the lookup succeeded. `continue` tries subsequent sources where configured. NSS also supports additional action behavior in some contexts; this lesson uses `return` and `continue` only.

A bracketed rule attaches to the immediately preceding source. `!` inverts the status match. Read rules in order before diagnosing why a later source was not consulted.

**Worked examples (synthetic policy, never install these lines):**

| Policy | First-source outcome | Expected decision under the stated policy |
|---|---|---|
| `hosts: files dns` | `files` finds `model-api` | Return local answer. |
| `hosts: files dns` | `files` returns `NOTFOUND` | Consult `dns`. |
| `hosts: files [NOTFOUND=return] dns` | `files` returns `NOTFOUND` | Stop with missing entry; do not use DNS. |
| `hosts: resolve [!UNAVAIL=return] files dns` | `resolve` returns `UNAVAIL` | Rule does not match; normally continue. |
| `hosts: resolve [!UNAVAIL=return] files dns` | `resolve` returns `NOTFOUND` | Rule matches; stop with missing entry. |

The last example explains why seeing `files` in a policy is not enough to conclude that it is always consulted. Actual resolver software may also use its own caching and synthetic-name rules before querying upstream servers. Avoid assuming a particular backend is installed or that the table predicts all applications.

### 5.3 A lookup decision diagram

```text
Name requested by NSS-aware caller
              |
              v
        first NSS source
              |
         result status
           /       \
   policy return   policy continue
        |               |
    result/fail     another source?
                    /          \
                  yes          no
                   |            |
             next source    final failure
```

With `hosts: files dns`, a locally mapped `localhost` can resolve without contacting a DNS server. `localhost` is also a special-use name whose compliant resolution handling should produce loopback addresses. Several systems synthesize its result. This is why a successful `localhost` lookup is poor evidence of external DNS availability. Do not deliberately break DNS to test this idea.

## 6. `/etc/resolv.conf`: traditional resolver configuration

### 6.1 A resolver is not the DNS database

A stub resolver handles the client-side request and typically delegates to a recursive resolver. The recursive resolver may use cached results or obtain information from the DNS hierarchy. Authoritative servers supply DNS records for their zones. In some deployments, forwarders and local resolver services occupy additional layers. Traditional DNS commonly uses UDP and TCP, usually port 53; encrypted and local IPC mechanisms also exist. A resolver's IP is not necessarily the address of the requested application.

```text
App -> NSS dns or another DNS client -> local stub (if present)
                                         |
                                         v
                                   recursive resolver
                                    /             \
                             cached answer      DNS hierarchy
                                                authoritative data
```

`/etc/resolv.conf` is a compatibility configuration file used by traditional resolver routines and by some tools. Other clients may use a local IPC API, different config or their own resolver. The file is not a list of all application hostnames and does not make a resolver reachable.

### 6.2 Syntax and interpretation

**Synthetic example only:**

```text
# Illustrative lab configuration; do not apply
nameserver 192.168.56.53
nameserver 192.168.56.54
search lab.test staging.lab.test
options ndots:1 timeout:2 attempts:2
```

| Keyword/option | Meaning in a traditional glibc DNS resolver | Caveat |
|---|---|---|
| `nameserver` | Numerical IPv4 or IPv6 address of resolver to contact. | May point at a local stub; not a guarantee of service. |
| `search` | Ordered list of search domains for applicable relative names. | Not DNS registration; queries and ordering vary by implementation. |
| `domain` | Older single-domain search form. | Often superseded by `search`; avoid assuming both lists combine. |
| `options ndots:n` | Threshold of dots used to decide initial absolute versus search processing. | Glibc default 1; not a universal resolver rule. |
| `options timeout:n` | Approximate wait setting in seconds for DNS resolver attempts. | Not the entire application or lookup deadline. |
| `options attempts:n` | Limits resolver retries/attempt behavior. | Multiple servers, families, search suffixes and fallback alter total work. |
| `options rotate` | Selects starting server in rotation on supported resolver. | Not a health check or a guaranteed equal load split. |

The glibc manual describes a limit of three listed nameservers for this traditional interface. Do not generalize that limit to systemd-resolved or all applications. Current glibc typically starts with the first configured server unless applicable options change behavior, and may try other servers on failure. Multiple entries are not a mechanism for reliably combining separate DNS views. A public resolver cannot substitute for an approved private resolver serving internal names.

`timeout:2 attempts:2` does not guarantee that a process returns within four seconds. Candidate names, separate address families, server switching and other resolver paths complicate the upper bound. Use a bounded command when practicing, not a change to global resolver settings. A command deadline is itself distinct from an application-level request deadline. Environment overrides such as `LOCALDOMAIN` or `RES_OPTIONS` can alter traditional glibc behavior per process; other implementations may ignore them. Do not set or unset them on your primary system as a troubleshooting shortcut.

### 6.3 Worked example: search domains and `ndots`

Assume the sample traditional resolver configuration above, a DNS-only lookup and no matching cached or local answer. `model-api` has zero dots. Zero is below `ndots:1`, so the resolver may try `model-api.lab.test`, then `model-api.staging.lab.test`, stopping on a suitable answer or certain error outcomes; an absolute attempt may follow. With `model-api.lab.test` (two dots), the initial candidate is the name as given, treated as absolute; search candidates may follow depending on outcome. `model-api.lab.test.` is explicitly absolute in DNS syntax and does not undergo suffix expansion.

This is not a fixed DNS packet count. A/AAAA queries, retries, caches and responses determine how much traffic actually occurs. In a simplified classroom model, two suffix candidates plus one absolute candidate would give at most three candidate strings in that sequence. If each candidate required one A query and one AAAA query with no cache or retries, that would be six questions. Real systems can issue fewer or more DNS messages. Never present this calculation as a measured result or as a timeout guarantee.

A short name may resolve to different resources in the office, a VPN, a VM or a container because search domains differ. A wrong suffix can silently pick the wrong service; use the intended fully qualified name and verify authenticated endpoint identity. Never send internal names to an unapproved resolver for comparison.

## 7. Cache behavior and changes over time

DNS records can carry a time-to-live (TTL), measured in seconds. A caching resolver normally uses TTL to limit how long it can retain an answer; policies such as serving stale answers under failure can complicate observed behavior. Negative results can also be cached according to DNS rules and resolver policy. A cache may exist in several places: application, local service, recursive resolver or other infrastructure. Traditional glibc lookup routines are not by themselves proof of a persistent shared cache. An optional daemon such as nscd may cache NSS lookup results; systemd-resolved may cache DNS results. An application may keep a live connection even after the name changes.

**Worked calculation (theoretical):** A recursive resolver caches a record at 10:00:00 with a TTL of 120 seconds. Under the simplified assumption that the cache is not refreshed or evicted, no stale-answer policy is applied, and its time accounting is correct, the entry has 90 seconds remaining at 10:00:30. At 10:02:00 the original 120-second lifetime has elapsed. This does not guarantee all clients update at that instant. A second cache may have acquired the record earlier or later, and the application may hold an established connection. A cached negative answer may delay seeing a newly added record.

A static hosts entry has no DNS TTL. A local update can be immediate to fresh file reads yet not visible to every application until it does a fresh lookup. Do not flush caches, restart networking or reboot as a default remedy. First identify which layer holds which answer, what changed, which process or scope is affected and how to test it safely. TTL controls caching, not service uptime or security.

## 8. Generated configuration and the actual resolver owner

### 8.1 systemd-resolved

On some Linux systems, systemd-resolved is a local name-resolution service with caching, DNS handling and per-link DNS policy. It may also support local synthetic names, mDNS and LLMNR according to configuration. It can receive requests through an NSS plugin, native local interfaces or a local DNS stub. It can select DNS servers according to routing domains and active links rather than one global list. This is relevant when different names must use different networks, such as private VPN domains (split DNS).

A common configuration has `/etc/resolv.conf` linked to `/run/systemd/resolve/stub-resolv.conf` with `nameserver 127.0.0.53`. That loopback address identifies a local DNS listener in the relevant network namespace, not an upstream Internet DNS server. Another supported mode links to `/run/systemd/resolve/resolv.conf`, listing known DNS servers directly; the traditional file cannot fully encode per-link routing policy. A plain file or a different provider-managed file is also possible. A link to the runtime stub is not proof the daemon is healthy; verify its status in the correct environment.

```text
Network profile / DHCP / VPN -> per-link resolver settings
                                      |
                                      v
                         systemd-resolved service
                          ^                     |
        NSS resolve ------+                     +--> chosen upstream
        DNS client -> 127.0.0.53 local stub ----+
```

The modern service's routing rules can differ from traditional `ndots` or `search` behavior. Use the actual service's documentation and `resolvectl status` (where installed and active) to view current link-specific context. Do not change its config, disable stub listeners or replace its symlink during this lesson.

### 8.2 NetworkManager and alternative managers

NetworkManager can obtain DNS information from active connection profiles, DHCP and VPN configuration. It may write resolver settings itself, cooperate with systemd-resolved or use another configured DNS backend. Its DNS processing mode and resolver-file management mode determine how runtime settings are exposed. A regular `/etc/resolv.conf` can still be generated. `nmcli device status` helps identify managed devices; `nmcli device show` can show current DNS information (avoid exporting full device output). An inactive profile is not proof of effective DNS configuration. Detailed profile inspection and safe changes belong in [Lesson 29](29-networkmanager-nmcli-and-network-configuration-awareness.md).

Netplan can describe persistent networking and delegate to a renderer such as NetworkManager or systemd-networkd. DHCP-client scripts, distribution resolver utilities, cloud provisioning and container runtimes can also generate files. A symbolic link is a pointer to another pathname; editing through it may modify a generated target rather than persistent desired configuration. Replacing it with a regular file may break integration. `ls -l` shows the link; `readlink` reports its stored target; neither establishes the manager's actual policy or upstream connectivity.

```text
Desired configuration (approved source of truth)
     -> manager / DHCP / provisioning
         -> runtime settings and possibly generated /etc/resolv.conf
             -> lookup path used by the application
```

Identify the source of truth before any proposed fix. No `sudo`, resolver-file replacement, immutable flags, daemon restarts or global DNS overrides are necessary for the core lesson.

## 9. Environment and compatibility

| Environment | What may differ | Safe investigation |
|---|---|---|
| Native Linux with glibc | NSS modules, traditional resolver or local service | Inspect hosts policy, file type and actual provider. |
| Linux VM | DHCP or static configuration supplied to guest | Inspect guest state and approved topology, not host defaults. |
| WSL | WSL can generate `/etc/hosts` and `/etc/resolv.conf`; host/guest DNS integration and tunneling can vary by version/config | Identify WSL settings and DNS integration without changing Windows or WSL networking. |
| Docker container | Container-specific hostname and mounts; custom networks may use embedded DNS (commonly `127.0.0.11`) | Inspect inside relevant container; do not equate host and container mappings. |
| Minimal/musl-based system | No full glibc NSS implementation; `getent` may be absent or differ | Check libc and local command help; use documented or conceptual fallback. |
| Cloud/VPN/private network | Provider DNS, private domains, conditional forwarding, interface-specific policy | Ask authorized platform owner; don't substitute an unrelated public resolver. |

Container names and network namespaces need not share the same scope. Docker's default bridge commonly inherits resolver settings; custom networks can use its embedded DNS to resolve connected services and forward other lookups. The actual runtime and configuration matter. Kubernetes DNS architecture and production cloud DNS integration belong to later disciplines.

## 10. Safe lab admission and tools

Use an authorized, isolated Linux VM or an approved local Linux environment for observational tasks. No GPU, paid service, real AI endpoint, credentials or external DNS query is required. The recommended baseline is a glibc Linux environment with Bash, `hostname`, `uname`, `grep`, `awk`, `ls`, `readlink`, `getent`, GNU `timeout` and `ip`. Check actual installed providers; `getent` is commonly from libc-bin on Debian/Ubuntu; utilities may differ on other distributions. No package installation is required if tools are already available. If a command is unavailable, record the limitation and use the conceptual alternative; do not elevate privileges or install unknown packages. Optional `resolvectl`, `nmcli` and `systemctl` are for environments where those managers are already present and admitted, not requirements to install or enable them.

**Authorization rules:** only inspect permitted system files and scoped local names. All live lookup exercises must use an isolated lab with egress restricted to approved resources. A lookup that appears local can still trigger DNS or multicast depending on policy. Confirm an appropriate local mapping and lookup policy first. The `getent -s files` option selects the files backend for the glibc tool invocation; it is not a security sandbox. Respect the isolation boundary even when using it. Do not execute any sample name or address from the theoretical sections as a real network target. Do not publish actual names, search domains, resolver IPs, machine IDs or service configuration. Keep evidence redacted and access-controlled.

Inspect and understand each command before running it. The following availability block does not perform a network lookup:

```bash
for tool in hostname uname grep awk ls readlink getent timeout ip; do
    if command -v "$tool" >/dev/null 2>&1; then
        printf '%s: available\n' "$tool"
    else
        printf '%s: missing; check prerequisite\n' "$tool"
    fi
done
```

For supported GNU/glibc implementations, `getent --version` and `getent --help` identify behavior. Use the local manuals `man 5 hosts`, `man 5 nsswitch.conf`, `man 5 resolv.conf` and `man 1 getent` if installed. Those are functional tool references, not permission to execute every command shown in them. Do not run unbounded lookups or enumerate unrelated NSS databases.

## 11. Guided read-only practical activities

Every sample output below is illustrative or an expected pattern, not a claim about your environment. Run independently and record the observed result, command status and any skipped steps. Do not reroute, modify host configuration or contact an unapproved resolver to reproduce a scenario.

### Activity A — Identify the runtime hostname

```bash
hostname
uname -n
```

On conventional Linux implementations these should identify the kernel hostname/nodename. Compare privately. An illustrative output is `engineer-vm` on both lines. The actual names are sensitive operational metadata; record only whether they agreed. Neither command tests DNS. A differing output warrants checking the implementation and execution environment before drawing conclusions. If desired, inspect whether `/etc/hostname` exists and is readable; it may be absent or managed by provisioning. Do not change it.

### Activity B — Inspect local mappings and NSS policy

```bash
grep -E '^[[:space:]]*hosts[[:space:]]*:' /etc/nsswitch.conf
```

`grep -E` uses extended regular expressions; `^` anchors the pattern at the beginning, `[[:space:]]*` allows indentation/spacing, and `hosts` identifies the database. Status 0 means a line matched, 1 means no match, and values above 1 indicate errors in GNU grep. A missing line or file does not prove name resolution is disabled: actual libc defaults and implementation matter. Do not assume duplicate policy lines have a universal interpretation.

Inspect only the intended loopback records in the local file. This command prints only the first address and the fact that the name token `localhost` appears, rather than unrelated aliases:

```bash
awk '{sub(/#.*/, ""); for (i=2; i<=NF; i++) if ($i=="localhost") {print $1, "localhost"; break}}' /etc/hosts
```

The command is an inspection aid using whitespace-separated fields and comment removal; it is not a complete NSS parser. On an admitted environment the expected pattern contains `127.0.0.1 localhost` and possibly `::1 localhost`. The actual record and order may differ. An empty result with successful awk execution means the filter found no exact token, not necessarily a missing file or DNS failure. If the file is unreadable, record that rather than escalating. If a mapping for localhost points to a non-loopback address, stop and seek the lab owner; do not contact it. Inspect private metadata only and never publish full host tables.

### Activity C — Inspect the resolver file's ownership clues

```bash
ls -ld /etc/resolv.conf
if [ -L /etc/resolv.conf ]; then
    readlink /etc/resolv.conf
else
    printf 'Not a symbolic link (or path absent)\n'
fi
```

`ls -ld` inspects the path itself; `-L` in the shell test means the path is a symlink, whereas `ls -L` has a different meaning. A displayed arrow indicates a symlink. `readlink` returns the stored target, which may be relative. A successful `readlink` does not prove the target exists; a dangling link can still be read. For example, `/etc/resolv.conf -> /run/systemd/resolve/stub-resolv.conf` suggests a particular systemd-resolved mode, but not whether it works. If it is a regular file, the responsible manager is still unknown. Do not publish local path details if they disclose private environment information.

The following filter summarizes recognized directives without exposing their values. It is intentionally not a configuration validator.

```bash
awk '$1=="nameserver" || $1=="search" || $1=="domain" || $1=="options" {print $1, "[values withheld]"}' /etc/resolv.conf
```

A nameserver directive alone does not prove any resolver is active; a `search` line does not prove any of its domains exist. Read values privately only where authorized and compare them with the approved configuration. No writes occur. If a file is unreadable or missing, stop the inspection and consult the lab owner. Do not overwrite it with an internet example.

### Activity D — Files-only lookup, normal NSS lookup and address candidates

Confirm that your installed `getent` supports the glibc `-s`/`--service` option before this activity. Confirm the lab isolation and valid local loopback mapping first. The command syntax is `getent [options] DATABASE KEY`; the key is a name or numerical address depending on database. Do not run `getent hosts` without a key (it can enumerate entries). For `hosts`, output typically has address followed by names. `ahosts` uses the modern address-info interface and may include repeated addresses with different socket types.

```bash
timeout -k 1 5 getent -s files hosts localhost
```

`-s files` requests a files-source override for this invocation, not a persistent NSS edit. `timeout -k 1 5` sends the default SIGTERM after five seconds and requests SIGKILL one second later if the command has not stopped. This bounds the normal foreground test; it is not a network sandbox. For the usual local file a representative result is `::1 localhost ip6-localhost`. A particular lookup may return IPv6 first; that does not demonstrate that IPv4 is absent. If the mapping is missing, record the negative result and skip the configured NSS lookup until the lab policy and permitted paths are confirmed. No `sudo`.

Only after confirming the actual hosts policy, isolation and valid local mapping, run:

```bash
timeout -k 1 5 getent hosts localhost
timeout -k 1 5 getent ahosts localhost
```

Illustrative `ahosts` output:

```text
127.0.0.1   STREAM localhost
127.0.0.1   DGRAM
127.0.0.1   RAW
```

The first column is an address; the second is a socket-type label; the final name may be displayed on only one line. `STREAM` commonly represents TCP-style stream sockets and `DGRAM` datagram sockets; `RAW` describes a raw socket address-info candidate, not evidence that a raw socket was opened or privileges were granted. These are candidate descriptors, not connection tests. Several rows with the same address do not necessarily mean multiple machines. Family support, `getaddrinfo` flags (including address-configuration behavior), source policy and versions may change the output. An IPv6 result is not proof of global IPv6 connectivity.

To request each address family explicitly using the same local files source on supported glibc versions:

```bash
timeout -k 1 5 getent -s files ahostsv4 localhost
timeout -k 1 5 getent -s files ahostsv6 localhost
```

`ahostsv4` uses the IPv4 family; `ahostsv6` requests IPv6 and can return IPv4-mapped IPv6 candidates under applicable conditions. A missing IPv6 result is not definitive proof that IPv6 is disabled. Compare with Lesson 02's interface information.

```bash
ip -br addr show dev lo
```

This read-only kernel query is an independent observation of loopback configuration, not a name lookup. If the hosts file contains a loopback mapping but the relevant address family is not usable, name lookup can succeed while a connection fails. Do not create interfaces or change address configuration to force expected output.

### Activity E — Controlled local missing-entry case

Use the reserved synthetic name `absent-lesson03.invalid` only with the files override in the isolated lab. First inspect the local file privately to confirm the name is absent; if unexpectedly mapped, choose a different reserved test label, verify absence and record that choice. Do not use the normal NSS path for this negative test. The purpose is to observe an absent local entry, not to elicit a DNS query. The following guarded block works even when Bash's `errexit` is enabled because the lookup occurs in an `if` condition.

```bash
if timeout -k 1 5 getent -s files hosts absent-lesson03.invalid; then
    printf 'Unexpected mapping; stop and investigate the fixture\n'
else
    rc=$?
    printf 'lookup exit status: %s\n' "$rc"
fi
```

| Status | Meaning for GNU/glibc `getent` and GNU `timeout` |
|---|---|
| 0 | Lookup command succeeded; inspect returned data. |
| 1 | Missing required argument or unknown database in documented `getent`. |
| 2 | One or more supplied keys not found in the selected database. |
| 3 | Requested enumeration is unsupported (not expected here). |
| 124 | GNU `timeout` reached its deadline under normal circumstances. |
| 125–127 | Wrapper/internal error or command invocation/availability problem; consult local help. |
| 137 | SIGKILL reported by the wrapper or shell; treat as an interrupted test, not a lookup result. |

An expected status is 2. The outer `if` block may finish with status 0 because `printf` succeeded, so record `rc`, not only the status of the whole block. Status 2 does not prove a DNS server returned NXDOMAIN. A file-only lookup did not test authoritative DNS. A timeout is not a verified missing entry. If any unexpected result occurs, record it and do not retry with elevated privileges or new targets.

### Activity F — Identify manager information where available

This is optional observational work in the admitted lab. Run each command only if the named implementation is installed and the relevant manager is already operating; `systemctl` may be unavailable or fail in containers without systemd as init. Commands can reveal network metadata, so keep output private and redact it. The guards report absence without installing services.

```bash
if command -v resolvectl >/dev/null 2>&1; then
    timeout -k 1 5 resolvectl status
else
    printf 'resolvectl unavailable; manager check pending\n'
fi
```

`resolvectl status` displays global/per-link DNS configuration for systemd-resolved. Look for configured servers and domains, current server and protocol settings as applicable. Failure to communicate with the service can mean it is absent or inactive; it does not establish that every DNS lookup fails. Do not execute `resolvectl dns`, `resolvectl domain`, `resolvectl flush-caches` or a service restart to remedy that.

```bash
if command -v nmcli >/dev/null 2>&1; then
    timeout -k 1 5 nmcli device status
else
    printf 'nmcli unavailable; manager check pending\n'
fi
```

`nmcli device status` identifies managed/unmanaged device state and active connections. A device listed as connected does not prove correct resolver settings. Do not run `nmcli connection modify` or display secrets. Follow Lesson 29 for deeper active-profile diagnosis. If neither manager is present, examine the distribution/provisioning documentation and record the provider as unknown rather than guessing from file format.

### Activity G — Consolidate actual evidence

Create a private learning record (use the approved workspace from the roadmap). Do not alter system configuration. Enter only necessary sanitized fields.

| Evidence item | Your observation | Interpretation and limit |
|---|---|---|
| Date/time, distribution, tool versions, authorization | ___ | Environment scope only |
| Runtime hostname/nodename agree? | ___ | Not proof of DNS registration |
| Loopback mapping and `ip` state | ___ | Name mapping vs kernel state |
| NSS hosts source order | ___ | Applies to clients using this policy |
| Resolver file type/manager clues | ___ | Not proof of effective upstream DNS |
| Files-only and normal lookup result/status | ___ | No general DNS availability claim |
| Family candidates | ___ | Not actual socket connections |
| Missing-entry test status | ___ | Local absence only |
| Optional manager check | ___ | Actual / pending / not applicable |
| Cleanup and limitations | ___ | No configuration changed |

No listener, credential, background process or modified resolver configuration is created by these activities. Close the practice terminal when done and keep only authorized, sanitized notes. No cleanup command targeting system files is appropriate.

## 12. Troubleshooting and independent verification

### 12.1 A layered workflow

```text
Application reports a name-related failure
  -> Verify exact requested name and application context
  -> Inspect local name mappings and NSS source/action order
  -> Compare approved local lookup with expected result
  -> Identify resolver owner, search policy and correct scope
  -> If needed, query authorized DNS in Lesson 07
  -> Check route to intended numerical endpoint in Lesson 05
  -> Test transport and application in SC02/SC03
  -> Confirm security identity, expected response and recovery
```

This is a diagnostic workflow, not a requirement that every incident starts with DNS. Select the next test based on the symptom. For a DNS timeout, the route to the resolver itself may be the earlier necessary check. Verify one hypothesis at a time. Preserve known-good configuration and escalate if the authorized boundary is unknown.

| Observation | Plausible explanations (not established causes) | Next safe discriminator |
|---|---|---|
| `hostname` works; application cannot resolve its name | No mapping, wrong suffix, app uses other resolver | Inspect local mapping, NSS and relevant application configuration. |
| `getent hosts localhost` succeeds; private name fails | Local source works; private DNS path may differ | Confirm intended FQDN and approved resolver; defer direct DNS to Lesson 07. |
| Files-only result differs from expected service IP | Stale local mapping or wrong expectation | Compare authorized inventory and source order; verify independently. |
| Files-only missing; configured lookup succeeds | Other source supplies answer | Trace policy; don't infer source from result alone. |
| `/etc/resolv.conf` contains a loopback server | Local stub or proxy configured | Identify actual owner and service; inspect status. |
| Symlink exists but target missing | Generated file not present, mount/provider issue | Verify owner and target safely; escalate instead of overwriting. |
| Short name selects wrong service | Search suffix ambiguity or mapping collision | Review intended absolute DNS name; verify service identity later. |
| Host lookup works but container lookup fails | Different files, namespace, embedded DNS, policy | Inspect the application environment, not just the host. |
| Lookup returns address but connection refused | No listener or a rejection; unrelated to resolution alone | Later port and service checks against authorized endpoint. |
| Name sometimes returns older address | Cache, multiple records, split DNS, deployment delay | Compare expected version, scope and cache policy; no blind flush. |

### 12.2 Worked cases

**Case 1 — Two independent sources.** Assume a synthetic local hosts file maps `dataset.lab.test` to `.30`, and an approved DNS record maps it to `.31`. The NSS policy is `hosts: files dns`; files returns SUCCESS for the requested family. A normal NSS lookup may return `.30` without consulting DNS. A direct DNS tool pointed at the approved resolver could return `.31`. Neither observation alone proves the correct destination: consult the intended inventory, understand the application's actual resolver and verify the service identity. Do not edit the local entry or change the DNS server until ownership and change authorization are established.

**Case 2 — Per-link DNS.** A private VPN has an internal resolver for `corp.test`; the default network resolver serves other names. `/etc/resolv.conf` shows only a local stub. Concluding that the stub is the upstream DNS server misses the policy layer. Inspect link-specific resolver settings in the admitted environment. If `corp.test` fails when the VPN is disconnected, a missing route or policy is plausible but not established; the resolver's availability and intended private domain mapping must be checked. Do not leak private names to public resolvers.

**Case 3 — Different address families.** A synthetic record yields both IPv4 and IPv6. The lookup tool displays only one, while a client tries the other first. This could be driven by family flags, source configuration and address-selection policy. Check both family candidates and actual interface/route state in the same namespace. Do not disable IPv6 globally to make a demonstration work.

### 12.3 Controlled change plan (design exercise only)

The roadmap permits an instructor-approved mapping exercise in an isolated VM only after backup and console access. The core lesson does not apply any change. If an instructor later admits this exercise, use the following plan, not a copy-and-run recipe:

1. Identify the exact disposable VM, owner, affected application, approved test name/address and whether a runtime/provisioning manager owns the target file. Confirm isolated networking, a recovery console and known-good access.
2. Capture a private backup/snapshot of only the intended configuration, including symlink identity, target, owner and permissions as applicable. Verify that restoration is possible. A copy of a link may not preserve its target content, so plan for both where needed.
3. Choose the authoritative configuration source. For a test-only static hosts entry, change only the instructor-approved mapping using the approved admin procedure. For generated resolver configuration, use the actual manager's procedure in Lesson 29. Do not disable generation or replace links blindly.
4. Validate syntax and planned semantics; predict exactly which source should return which result. Make one controlled change, preserve other mappings and protect credentials. Do not edit public or production configurations.
5. Perform independent before/after lookup tests using the same application context, key and family. Compare local files-only and normal lookups, and verify unrelated approved baseline mappings remain intact. Actual endpoint verification belongs to later lessons and must retain TLS/SSH identity checks.
6. If any unexpected result or loss of access occurs, stop and restore through the console/snapshot. Verify original file/link metadata, lookup behavior and management access. Record cleanup and remaining uncertainties. If authorization, backup or recovery is absent, do not perform the change; mark live verification pending.

A later SC03 lesson uses an invocation-scoped `curl --resolve` mapping with an authorized loopback mock and preserves TLS verification. This avoids global edits for a specific HTTP test. It is not a replacement for NSS testing or a way to bypass organizational DNS policy. Do not execute it before the applicable mock setup and HTTP/TLS lesson.

## 13. Common mistakes, trade-offs and engineering applications

| Mistake | Better engineering reasoning |
|---|---|
| Treat `/etc/hosts` as a distributed DNS database. | It is a local source; central DNS and local overrides have different scopes. |
| Assume nameserver = target service IP. | A resolver returns records for names; it is a separate service. |
| Assume `hosts: files dns` describes all Linux clients. | Inspect actual policy and application resolver. |
| Replace `/etc/resolv.conf` whenever DNS fails. | Identify owning manager, runtime versus desired state and recovery first. |
| Conclude that a failed lookup proves an outage. | Separate missing entry, temporary failure, policy, family and network reachability. |
| Use a public DNS server for an internal name. | Keep private name queries within approved resolvers. |
| Clear every cache after a configuration change. | Identify the cache and test the relevant layer; cache flush may harm other clients. |
| Treat a correct DNS answer as server identity. | Verify TLS certificate or SSH host fingerprint separately. |

**Trade-offs:** Static mappings are simple, predictable and inexpensive for small controlled labs, but drift as infrastructure changes and must be distributed consistently. DNS centralizes many mappings and supports dynamic updates, but introduces resolver availability, caching and propagation behavior. Caches reduce latency and upstream load at the cost of temporarily retaining older answers. Search suffixes improve usability but add ambiguity and possible query overhead. Per-link resolver policies support private networks but make troubleshooting more complex. Application-specific resolution can offer special functionality while making system-wide diagnostics less representative.

**Industry application:** Data ingestion clients must reach the intended private data service; a stale local mapping can send a job to an older endpoint. Backend services and AI API clients benefit from separating resolution latency from connection and application timing. MLOps engineers need the intended registry or model-serving name to resolve within the workload namespace. SRE and platform engineers compare affected network contexts and evidence before changing shared configuration. Cloud and AI infrastructure engineers consider resolver dependencies, private service discovery, reliability and latency. This lesson teaches the underlying diagnostic reasoning; deployment automation, enterprise DNS, service meshes and production service discovery are later topics. No actual model invocation or billed API call is required.

## 14. Independent practice and reasoning

Attempt these without copying the worked cases. For command tasks use the same admitted local scope, isolated network and read-only commands from §11. Write predictions before execution. Do not look up real private names, edit configuration or perform new network tests. A paper answer does not pass a required practical check.

1. Explain the difference between the runtime hostname, an FQDN, a search suffix, an address and an application URL using a new synthetic service name.
2. Draw the lookup path from a glibc application to a files source and then, if applicable, to a DNS backend. Add the kernel routing step for an actual connection.
3. Given a hypothetical hosts entry `192.168.56.40 storage.lab.test store`, identify all fields and explain whether another VM automatically learns this mapping.
4. For `hosts: files [NOTFOUND=return] dns`, predict what happens if the files source returns NOTFOUND. Explain the difference between returning and succeeding.
5. For `hosts: resolve [!UNAVAIL=return] files dns`, explain how UNAVAIL and TRYAGAIN would differ. State the assumptions you need.
6. For a traditional resolver with `search a.test b.test` and `ndots:2`, list potential candidate names for `worker.api`; contrast with `worker.api.`. Describe why the candidate list is not a measured number of packets.
7. A synthetic cache stores an answer with a TTL of 300 s at 14:20:00. Calculate remaining lifetime at 14:21:15 under the simplified assumptions in §7; explain why the application might still use an existing connection after expiry.
8. Use the authorized local environment to inspect the runtime name, relevant hosts policy and resolver file type. Record redacted evidence and explain which manager conclusions are justified or unknown.
9. Compare a files-only and normal lookup of `localhost` (admission required). Compare the address candidates with the actual loopback interfaces, identify repeated address/type rows, and explain the limitations of each command.
10. Use the approved missing-entry fixture from Activity E. Record the immediate lookup status and distinguish it from the status of the reporting command. Explain what the test does and does not establish.
11. Given a synthetic host mapping to `.40`, DNS mapping to `.41`, and a client's error, design a discriminating test sequence without changing global resolver settings. Identify the authorization and identity requirements.
12. A container lookup fails although its host has a matching hosts entry. List two competing hypotheses, the environment to inspect, and the evidence you would need to establish a cause.
13. Design a reversible test-only hosts mapping change plan, including ownership, symlink/target metadata where relevant, independent verification and recovery. Do not implement it on the primary system.
14. An engineer proposes setting a public resolver and disabling certificate validation to make an AI API work. Identify separate risks and propose an authorized diagnostic sequence that preserves security controls.

For each independent task, record your own reasoning, assumptions, expected versus actual evidence where applicable, and uncertainties. If a command or manager is unavailable, use a labeled supplied example for conceptual practice and mark the relevant practical evidence pending. Full solutions are intentionally not supplied here.

## 15. Mastery gate and handoff

Use this file-level checklist in addition to the stage's progress tracker and the eventual module mastery assessment. It is a learning aid, not certification or a substitute for the original stage gates.

- [ ] Independently distinguish hostname, FQDN, DNS record, address and application endpoint.
- [ ] Explain all three configuration files and read a hosts line and an NSS action without prompting.
- [ ] Predict a files-first success and a policy-controlled missing entry, explaining why neither proves DNS health.
- [ ] Explain search suffixes, `ndots`, resolver timeouts and caching with a new worked calculation.
- [ ] Identify the actual file type and resolver owner or provide evidence that ownership is unresolved.
- [ ] Produce authorized, sanitized live evidence of loopback inspection, local mapping, NSS lookup and a controlled missing-entry case.
- [ ] Distinguish documented behavior, illustrative output, actual observation and pending environment-dependent work.
- [ ] Diagnose a new name-resolution scenario using competing hypotheses and a discriminating test; preserve authorization and identity checks.
- [ ] Explain a safe change and rollback plan without editing the primary configuration.

If a knowledge check fails, revisit the relevant section and attempt a fresh variant. If the mandatory live lookup evidence is missing, record the practical gate as pending and repeat in an appropriate admitted lab. Optional manager-specific evidence may be not applicable to an environment; do not pretend to have tested it. Successful guided repetition is not independent mastery. Practical or theory status must reflect your actual performance, not the existence of this file.

**Previous:** [02 — ip addr, link, route and neighbor](02-ip-addr-link-route-and-neighbor.md).  
**Next:** [04 — ping and ICMP connectivity limitations](04-ping-and-icmp-connectivity-limitations.md).  
**Further application:** [05 — routing diagnosis](05-ip-route-get-default-gateway-and-routing-diagnosis.md), [07 — getent and DNS diagnostic utilities](07-getent-hosts-dig-host-and-nslookup.md), [29 — NetworkManager awareness](29-networkmanager-nmcli-and-network-configuration-awareness.md), and [Lab 01 — interface, route and DNS diagnosis](../Labs/01-interface-route-and-dns-diagnosis.md). Follow their original scheduled order and their own admission requirements. Later SC03 and SC08 use the same layered reasoning for HTTP/TLS and remote API health diagnostics.
