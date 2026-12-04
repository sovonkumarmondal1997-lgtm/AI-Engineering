# NetworkManager, nmcli and network configuration awareness

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC01-Network-Interfaces-Routing-DNS-and-Configuration/`  
**Original lesson number:** 29 · **Scheduled file:** 08/57  
**Status:** Reviewed candidate; see separate review report.  
**Suggested study time:** 3–5 active hours, plus optional supervised VM work and remediation (design estimate).

## 1. Purpose, prerequisites and learning outcomes

Suppose a Linux engineering workstation connects to a network successfully today but loses its address after reboot. Or suppose an AI server is configured to use a new DNS server, yet applications still use the previous resolver. Neither problem is solved by memorizing one more network command. You need to distinguish what the administrator intends, what the network manager has saved, what it has activated, what the kernel actually uses, and what remote peers observe.

This lesson introduces the management layer that coordinates interfaces, addresses, routes and DNS configuration. It is the final lesson in SC01, so study it now, even though the original filename begins with 29. The aim is safe operational awareness and foundational configuration management, not enterprise network automation. No cloud account, GPU, public IP, production credentials or paid service is needed.

### 1.1 Prerequisite checkpoint

Use the preceding lessons rather than relearning their contents here:

| Reference | Required skill |
|---|---|
| [Lesson 01](01-network-interfaces-ip-addresses-subnets-and-loopback.md) | Calculate subnet membership; distinguish address, interface and loopback. |
| [Lesson 02](02-ip-addr-link-route-and-neighbor.md) | Interpret interface flags, address scope, route and neighbor state. |
| [Lesson 03](03-hostname-hosts-resolv-conf-and-nss-resolution.md) | Explain NSS, generated resolver files and symbolic links. |
| [Lesson 04](04-ping-and-icmp-connectivity-limitations.md) | Use only authorized bounded probes; distinguish a permission failure from packet loss. |
| [Lesson 05](05-ip-route-get-default-gateway-and-routing-diagnosis.md) | Determine interface, source and next hop; explain route-lookup limits. |
| [Lesson 06](06-traceroute-tracepath-and-mtr.md) | Interpret path observations without treating missing hop replies as proven failures. |
| [Lesson 07](07-getent-hosts-dig-host-and-nslookup.md) | Separate local lookup from a DNS response; interpret DNS errors. |
| `00-Stage-1-Overview/`, modules 01–03 | Safe command execution, quoting, permissions, service status, backup and evidence. |

Before continuing, sketch an interface with an IP address and a route, calculate the network of `192.168.56.10/24`, and explain why neither a successful route lookup nor a saved DNS address establishes that a service is healthy. If any answer is uncertain, revisit only the relevant lesson. Previous lesson candidates and your own mastery are separate: do not assume a previous file's existence proves practical competence.

### 1.2 Outcomes

By the end, you should independently be able to:

- Explain NetworkManager's role and the distinction between device, connection profile and active connection.
- Identify an appropriate network manager or accurately report why its identity remains unknown.
- Inspect general, device, saved and active profile state with appropriately scoped `nmcli` commands.
- Interpret automatic and manual IPv4/IPv6 methods, gateways, DNS settings and autoconnect behavior.
- Correlate saved settings with kernel address/route state and resolver configuration.
- Explain the differences among NetworkManager, systemd-networkd, Netplan and externally managed environments.
- Design a reversible static-network experiment on a dedicated, recoverable lab adapter, without touching management connectivity.
- Define independent positive, negative and restoration checks; report blocked practical evidence honestly.

## 2. The five-layer model of network configuration

Think of a connection profile as a recipe, a device as the piece of equipment to which the recipe may be applied, and the active connection as one application of that recipe. This analogy is limited: NetworkManager can manage virtual devices, many profiles can refer to one device, and complex connections can involve multiple devices.

```text
 Administrator's intent / configuration source
          |  e.g. approved profile or Netplan YAML
          v
 Stored profile / manager configuration
          |  activation / supported reapplication
          v
 Active connection and manager runtime state
          |  kernel configuration + resolver coordination
          v
 Kernel: interfaces, addresses, routes, neighbors
          |  packets / policy / actual peer response
          v
 Observed service and connectivity behavior
```

A correct value in one layer does not prove the next. A static address can be saved but not activated. An activated profile can have only one IP family working. An IP address can exist while a gateway is unreachable. A peer can answer while a TCP service is down. And an active profile might differ from its saved settings after an administrative edit, external configuration, or temporary device change.

### 2.1 What NetworkManager does

NetworkManager is a user-space service for configuring and coordinating networking on supported Linux systems. It tracks devices and connection settings, negotiates automatic addressing where needed, activates appropriate profiles, configures kernel networking state, and coordinates resolver configuration according to its selected backend. It can work with Ethernet, wireless and various virtual connection types. It does not replace the Linux kernel network stack or become the remote DNS server simply because it configures DNS.

`nmcli` is a command-line client. A typical online command communicates with the NetworkManager daemon through its D-Bus API. Other clients, such as graphical desktop tools, can use the same manager. Access decisions can be governed by policy such as polkit. Being able to inspect status is not authorization to change it. `ip` uses kernel networking interfaces and reports a different layer; it can still be useful when the manager is absent.

```text
 nmcli / GUI --> D-Bus --> NetworkManager --> kernel (netlink)
                                |                |
                                |                +--> interfaces / addresses / routes
                                +--> DHCP / IPv6 auto configuration
                                +--> DNS backend / resolver integration

 ip link / addr / route ---------------------> kernel state
 application --> NSS or own resolver --------> name resolution
```

The arrows represent responsibilities, not every implementation detail. For example, the actual DNS plugin, DHCP implementation and wireless authentication backend depend on configuration and version. The daemon can observe externally configured interfaces as well as configure devices it owns. A device shown in a listing is not necessarily managed by it.

### 2.2 Why persistence matters

In Lesson 02, `ip` inspection queried current kernel state. A privileged `ip addr add` or `ip route add` changes runtime state, not inherently a saved manager profile. Such changes can disappear when a link is reconfigured or when a host reboots, and can conflict with the active manager. Do not use these mutation commands in this lesson. Instead, trace the authoritative configuration first.

A manager-managed profile is an intended configuration. It may persist on disk, exist only in memory or be generated from another source. A persistent change survives a reboot as configuration, but does not guarantee activation at boot, the same DHCP address, or successful service access. An autoconnect policy is another dependency. Think of persistence, activation, kernel state and connectivity as four different verification questions.

## 3. Devices, profiles and active connections

A network device is an interface such as a physical Ethernet NIC, wireless adapter, loopback or virtual NIC. Its Linux interface name might be `enp0s3`, `ens33`, `eth0` or another distribution/hypervisor-specific name. Never assume an interface name from a tutorial. Use the lab inventory. The profile's connection ID is a human-readable name, not necessarily the interface name. Its UUID is a more reliable identifier when names are duplicated. A profile describes connection type and settings, optionally binds to an interface name or hardware identifier, and may have autoconnect preferences. An active connection is a runtime object associated with the activated configuration and one or more participating devices. A stored profile's UUID and an active connection object's D-Bus path are not interchangeable.

Illustrative inventory, not a live measurement:

```text
DEVICE    TYPE      STATE          CONNECTION
lab0      ethernet  connected      Lab automatic
lab1      ethernet  disconnected   --
lo        loopback  unmanaged      --
```

```text
NAME             UUID (redacted label)  TYPE      DEVICE
Lab automatic    UUID-A                ethernet  lab0
Lab manual       UUID-B                ethernet  --
```

Here the first device has an active connection. The second may be a candidate for another compatible profile, but the table alone does not prove compatibility. The second profile is saved and inactive. The displayed loopback state depends on version and policy; newer NetworkManager versions can manage loopback. Do not interpret this synthetic example as a universal default.

### 3.1 Interpreting state

| Manager device state | Initial interpretation | Next evidence |
|---|---|---|
| connected | A connection is active according to the manager | Address families, route, DNS and service checks |
| connecting | Activation is underway | Bounded observation; inspect reason, carrier and IP acquisition |
| disconnected | No active connection on that device | Check intended profile and authorization; do not auto-activate |
| unavailable | Not currently ready for activation | Carrier, radio/driver or specific reason; avoid forced changes |
| unmanaged | Manager is not controlling this device | Identify actual owner/configuration source |
| failed | Activation encountered a failure | Specific state reason and scoped diagnostic evidence |

State labels vary by version and context; consult the installed tool. An administrative `UP` interface may have no carrier. NetworkManager's `connected` is not a promise that both IPv4 and IPv6 work, nor that the Internet or an AI endpoint is accessible. `ipv4.may-fail` and `ipv6.may-fail` influence whether activation may continue when one family's configuration fails; inspect actual addresses rather than assuming both families succeeded.

### 3.2 Profiles and autoconnect

A device can have multiple compatible candidate profiles: for example, a DHCP-based lab profile and a manually addressed lab profile. Normally a single ordinary Ethernet connection is selected for a device at a time; multi-device, VPN and special multi-connect cases exist and are beyond this lesson. A saved inactive profile can still be selected by policy later. `connection.autoconnect` indicates automatic activation eligibility under conditions; it is not a command that immediately starts a connection or a guarantee of boot-time availability. Priority, device compatibility, competing profiles and policy affect selection. A profile can also be deliberately created with autoconnect disabled for a disposable experiment. Disabling autoconnect on an existing management profile can itself change future reachability, so do not do it here.

## 4. Reading `nmcli` safely

General syntax: `nmcli [OPTIONS] OBJECT COMMAND [ARGUMENTS...]`. Prefer full object and command names in documentation. Abbreviations can become ambiguous when versions change. `--wait N` bounds certain manager operations, not every possible process delay; an outer GNU `timeout` limits the client process but does not undo a change already started by the daemon. For inspection examples use `LC_ALL=C` for predictable diagnostic language, `--colors no` when supported and explicit fields where relevant. For local help, use `nmcli --help`, `nmcli device help`, `nmcli connection help` and installed `man nmcli` / `man nm-settings-nmcli` after checking availability. These are version-specific interfaces, not general Linux standards.

### 4.1 General and device inventory

| Read-only invocation | Question answered | Limitation |
|---|---|---|
| `nmcli --version` | Which client version exists? | Does not establish daemon availability. |
| `nmcli general status` | What is the manager's overall reported state? | Connectivity information is not endpoint health. |
| `nmcli general permissions` | What operations does current policy allow? | Permission is not lab authorization. |
| `nmcli device status` | What devices and connections does it report? | Includes devices outside its control. |
| `nmcli device show lab0` | What runtime data is available for that device? | Replace illustrative name with owned lab interface; fields may contain sensitive metadata. |
| `nmcli -f GENERAL,IP4,IP6 device show lab0` | Selected runtime groups | Review exact supported fields; DHCP and DNS details can be sensitive. |
| `ip -br link show` | Which interfaces exist in this namespace? | No manager attribution. |
| `ip -br addr show` | Which addresses exist now? | Does not prove profile persistence. |
| `ip -4 route show` / `ip -6 route show` | Current routes in the default selected display table | Not all policy tables or proof of packet delivery. |

The `general status` command reports current manager state rather than initiating an explicit connectivity recheck. Avoid `nmcli networking connectivity check`, Wi-Fi listing with automatic rescan, and all other active diagnostics in shared or unauthorized environments. The device table may expose interface identifiers and active profile names; inspect privately, record only permitted aliases.

### 4.2 Profile and active-connection inventory

| Read-only invocation | Question answered |
|---|---|
| `nmcli connection show` | Which profiles are known to the manager, including inactive ones? |
| `nmcli connection show --active` | Which connections are active now? |
| `nmcli -f NAME,UUID,TYPE,DEVICE connection show` | Which identifiers and device associations are visible? |
| `nmcli -f profile connection show uuid UUID` | Saved profile groups for a selected UUID; broad output, use narrower fields when possible. |
| `nmcli -f active connection show uuid UUID` | Runtime groups for that profile, when active. |

`UUID` in the examples is a placeholder for an independently inventoried lab profile UUID, not a string to execute literally. Field selectors are global options before the object. Profile fields such as `ipv4.method` refer to settings. Active groups such as `IP4` and `IP6` refer to runtime data. Select only needed fields; for a simple profile compare `connection.id`, `connection.uuid`, `connection.interface-name`, `connection.autoconnect`, `ipv4.method`, `ipv4.addresses`, `ipv4.gateway`, `ipv4.dns`, `ipv4.never-default`, and corresponding IPv6 fields. `nmcli -f ipv4.method,ipv4.addresses,ipv4.gateway,ipv4.dns connection show uuid ...` provides a targeted view on supported versions. A blank stored address for DHCP is expected: the assigned address is runtime data. Do not use `--show-secrets`, Wi-Fi password-display commands, full environment dumps or unrestricted profile exports. Even non-secret DNS and route fields can reveal infrastructure details.

### 4.3 Command statuses and interpretation

Read the local manual for the exact version. Common nmcli exit codes include 0 (operation succeeded), 1 (unspecified error), 2 (invalid invocation/input), 3 (timeout), 4 (activation failure), 5 (deactivation failure), 6 (device disconnection failure), 7 (profile deletion failure), 8 (manager not running) and 10 (specified object not found). The shell can return 127 when a command is not found. GNU timeout commonly returns 124 when its deadline is exceeded. Capture the status immediately after the command. A timeout of the client is not proof that a background manager operation stopped. Do not retry a state-changing operation just because it timed out; inspect actual state first. A status of 0 for an inventory command merely means the inspection completed.

## 5. Automatic and manual IPv4 configuration

### 5.1 DHCP-based operation

For an ordinary Ethernet client, `ipv4.method auto` normally means that the manager obtains IPv4 configuration using DHCP. Other connection types can use different automatic mechanisms. A new DHCP lease exchange can be understood with the following simplified initial-acquisition diagram:

```text
 Client                                  authorized DHCP server
   | -------- Discover --------------------------> |
   | <------- Offer ------------------------------ |
   | -------- Request ---------------------------> |
   | <------- Acknowledgment --------------------- |
   | configure accepted lease and options          |
   | renew/rebind according to lease policy        |
```

The four-message mnemonic DORA describes initial acquisition, not every DHCP transaction; renewals may use other sequences. The client may receive an IP address, prefix/mask, default router, DNS servers, search domain and lease duration depending on server options. Some parameters can be absent or locally overridden. DHCP reserves or allocates an address for a period; it does not ensure every application can resolve or reach the Internet. A reservation is configured on the DHCP service, not equivalent to manually configuring a client address. Do not start a DHCP server or request leases on a network outside the admitted lab. The shared IPv4 method can run DHCP and forwarding/NAT and is not a safe substitute for an isolated static lab.

### 5.2 Static addressing

`ipv4.method manual` requires at least one explicit address with a prefix. For a normal routed connection a gateway may be needed for destinations beyond on-link networks; DNS addresses are separate. For an isolated peer-only lab a gateway and DNS are deliberately unnecessary. Manual addressing does not automatically reserve an address on the network. Check allocation, existing DHCP pools, peer configuration, topology and collision risk before any change. An unused-looking IP address in a ping result is not proof of availability.

| Setting | Automatic example | Manual peer-only lab example |
|---|---|---|
| `ipv4.method` | `auto` | `manual` |
| `ipv4.addresses` | not explicitly set | `192.168.56.10/24` |
| `ipv4.gateway` | learned if supplied | unset |
| `ipv4.dns` | learned if supplied; manual overrides possible | unset |
| `ipv4.never-default` | depends on purpose | `yes` |
| `connection.autoconnect` | often enabled by policy | `no` for newly created test profile |

This table is an illustrative profile design, not an instruction to modify existing connections. A DHCP profile can include additional manual settings. `ipv4.never-default yes` prevents NetworkManager from assigning a default route for that connection/IP family; it is not a firewall, nor a guarantee that some external tool cannot change routing. Route metrics are different from default-route eligibility, and DNS policy is not determined solely by route metrics. Verify actual route and resolver state.

### 5.3 Worked reasoning: prefix and lease time

**Theoretical calculation, not a measured topology.** Suppose the learner owns a peer-only isolated network and its address plan has already been allocated:

- A = `192.168.56.10/24`; B = `192.168.56.20/24`.
- A /24 mask is `255.255.255.0`: 8 host bits, 2^8 = 256 addresses.
- Network is `192.168.56.0`; broadcast is `192.168.56.255`; ordinary usable hosts are .1–.254 (254).
- A and B share the same network prefix. Under the assumed ordinary Ethernet connected-route configuration, A uses the local link for B, resolving the peer's link-layer address rather than using a default gateway. This predicts a route, not a reachable peer.
- C = `192.168.57.20/24` is outside that subnet. Without another suitable route, it is not reachable by that connected prefix. Do not change the host's gateway to force it.
- A /28 alternative would have 16 total and conventionally 14 usable addresses. A `.10/28` is in `.0–.15`; `.20/28` is in `.16–.31`. Simply changing both masks from /24 to /28 splits the two addresses into different subnets. This demonstrates why a one-property change can break connectivity.

**Lease example.** If a synthetic lease lasts 8 hours, that is 28,800 seconds. Under the RFC default timing assumptions (server has not supplied different renewal/rebinding timers), T1 = 0.5 × 28,800 = 14,400 seconds = 4 hours; T2 = 0.875 × 28,800 = 25,200 seconds = 7 hours. The example does not prove a real client renewed at those times. Actual timer values and state depend on server options and implementation; the standard also recommends some random variation around the nominal timers and allows earlier renewal. After a network change, compare the assigned address and lease evidence, not just the saved method.

## 6. IPv6 configuration awareness

IPv6 is configured independently from IPv4 in the profile. A dual-stack network can have a working IPv4 connection but no usable IPv6 default route or vice versa. IPv6 router advertisements (RAs) communicate routing and prefix information. SLAAC may construct addresses from advertised prefixes; DHCPv6 may provide addresses and/or other parameters according to network policy. A router advertisement can provide the IPv6 default router; do not assume DHCPv6 supplies a default gateway. An interface may have a link-local address `fe80::/10` that is used on the link and often needs a zone/interface identifier in application commands. Global or unique-local addresses have different intended scopes. Use Lesson 01 for address math and Lesson 05 for routing.

| `ipv6.method` | Foundational meaning |
|---|---|
| `auto` | Automatic configuration using router advertisements and DHCPv6 as applicable |
| `manual` | Explicit IPv6 address/prefix configuration |
| `link-local` | Link-local addressing only for the manager's IP configuration |
| `disabled` | Disable IPv6 for that profile, not a general troubleshooting strategy |
| `ignore` | Do not manage IPv6 configuration through this method; not the same as disabled |

Other supported values and limitations vary by version. Do not force any method on real infrastructure. `ipv6.never-default` applies to IPv6 separately. A gateway is not required for communication to an appropriately configured on-link peer. For the disposable peer-only IPv4 activity in §11, the proposed IPv6 method is `link-local` with `ipv6.never-default yes`, so no managed global IPv6/default path is intended on that adapter; actual state still must be checked. This is not permission to disable IPv6 on a workstation or assume isolation is provided by those settings. Isolation is enforced by the lab topology.

Example: two approved documentation addresses `2001:db8:56:1::10/64` and `2001:db8:56:1::20/64` share the first 64 bits; the address space has 2^64 addresses. Sharing a prefix does not by itself prove that IPv6 regards the peer as on-link: RAs, explicit routes and other configuration influence that. Do not assign documentation prefixes to real networks. The example is for reasoning only.

## 7. DNS settings inside connection profiles

Lesson 03 established the resolver and NSS distinction; Lesson 07 established direct DNS query diagnostics. Now connect those mechanisms to profile configuration.

- `ipv4.dns` / `ipv6.dns`: explicitly configured resolver addresses for each family, subject to backend policy.
- `ipv4.dns-search` / `ipv6.dns-search`: search-domain data; with a split-DNS backend some entries can have routing-only meaning (for example a `~`-prefixed domain). A routing-only domain is not necessarily appended to short hostnames.
- `ipv4.ignore-auto-dns` / `ipv6.ignore-auto-dns`: for automatic configuration, ignore auto-acquired DNS servers/search domains and use explicit values, if any. They do not disable every application resolver or change all system DNS behavior.
- DNS priority and backend policy affect selection among multiple connections. Route priority is not DNS priority. A VPN or other profile can affect resolver behavior; do not change it to fix a lab task.

```text
 DHCP / RA / DHCPv6 --> runtime IP/DNS data
 profile explicit DNS settings --> manager policy / DNS plugin
                                 --> resolver or resolv.conf management
 application --> NSS / own resolver --> actual lookup path
```

The manager may update a local stub such as systemd-resolved, or manage `/etc/resolv.conf` through an appropriate mode or integration. The file can be a generated symlink; it might contain a local stub rather than the final upstream resolver addresses. Never edit it blindly or make it immutable to fight the manager. Inspect link ownership, chosen DNS backend and effective resolver view. With systemd-resolved, `resolvectl status` can show link-specific information when installed and running; record only the approved link. Its absence is not proof of broken DNS. Name-resolution testing must follow the private DNS authorization and egress boundaries from Lesson 07.

Illustrative diagnosis: profile says `ipv4.method auto`, `ipv4.dns` blank, runtime reports an address and a DNS server. This is not necessarily inconsistent; automatic values are runtime state. If a saved manual DNS override differs from runtime settings, investigate whether it has been activated/reapplied, whether other profiles take precedence, or whether a resolver is managed elsewhere. Do not change the system resolver solely because a field differs.

## 8. Persistence, runtime changes and configuration ownership

### 8.1 Command classes and effects

The following is a reference table, not a set of commands to run. State-changing operations are for approved isolated VMs only, after §10 and an instructor-approved plan. Do not run them on the primary interface, over SSH, on the host, in WSL or in a shared container.

| Operation family | Intended effect | Main risk |
|---|---|---|
| `connection show`, `device show` | Observe stored/runtime data | Sensitive metadata exposure |
| `connection add` | Create profile, normally stored persistently by default | Wrong adapter, autoconnect, unintended activation |
| `connection modify uuid ...` | Modify selected profile; normally persistent unless temporary mode | Future activation changes; not always applied immediately |
| `connection up uuid ... ifname ...` | Activate a specifically identified profile on a device | Disconnect existing profile, change address/routes/DNS |
| `device reapply ...` | Attempt to apply supported saved changes to current device | Some changes cannot be reapplied; disruption possible |
| `device modify ...` | Modify currently applied device settings temporarily | May alter live connectivity; not saved to profile |
| `connection down uuid ...` | Deactivate connection | Alternative profile could auto-activate |
| `device down ...` | Disconnect device, preventing automatic activation until manual intervention as documented | Loss of management access |
| `connection delete uuid ...` | Delete specific saved connection | Loss of configuration/access; cannot undo by guessing |
| `connection reload` | Re-read saved connection profiles | May load unintended changed files; not a generic remedy |

Version-specific syntax differs (for example `device disconnect` is an older alias of `device down`). Never experiment with abbreviation or broad default-target operations on a live host. The distinction between modifying stored configuration, changing runtime state and activation is central. `ip` may report changes initiated by another manager or manual configuration. A manager can overwrite/reconcile them later. Do not repeatedly fight the manager with temporary address commands.

### 8.2 Profile storage and backup awareness

The keyfile plugin uses INI-style files, often in `/etc/NetworkManager/system-connections/`, with runtime/vendor locations also possible. Alternative plugins or generated Netplan files can own the source. Keyfiles can include credentials; permissions matter and NetworkManager can ignore files accessible by other users. Never read or archive the entire system-connections directory into a learner evidence folder. Do not use `nmcli connection export` as a universal Ethernet profile backup; export is limited to supported VPN connections. A profile's saved settings are also not identical to a full snapshot of network state.

For a change, identify the actual authoritative source, obtain an approved protected backup of only the relevant configuration and metadata, and verify a VM snapshot and console recovery path. Keep backups outside the target VM if needed for recovery, encrypted/protected by the lab policy. Preserve ownership/mode; store no real secrets in shared evidence. Do not manually edit a generated keyfile if Netplan or an orchestration layer owns it. Backup and restoration must be tested separately, not merely written in a plan.

## 9. Alternatives and environment-specific dependencies

| Environment/manager | Role | Inspection and caution |
|---|---|---|
| NetworkManager | Daemon controls selected devices and profiles | `nmcli` only when available; manager may not own all links |
| systemd-networkd | Manages matching links using `.network` configurations; can create software devices with `.netdev` | `networkctl list` / scoped `networkctl status` if installed, appropriate running daemon; no reload/reconfigure here |
| Netplan | Declarative YAML layer that renders configuration for a backend such as NetworkManager or networkd | Identify per-device renderer and authoritative YAML; no `netplan apply`, `generate` or `try` on a primary host |
| Debian ifupdown or another distro manager | May manage links using its own config and service model | Establish ownership from local docs, not guessed filenames |
| systemd-resolved | Resolver/cache and per-link DNS integration, not a complete interface manager | Check actual DNS source and status; don't mistake it for the route manager |
| Native Linux | Manager selected by installed distro and configuration | Desktops often NM, servers may use networkd; neither is guaranteed |
| VM | Guest interfaces mapped to hypervisor virtual NICs | NAT, bridge and internal networks differ; use isolated internal switch for changes |
| WSL2 | Virtualized networking coordinated by Windows/WSL (NAT or mirrored modes, DNS tunneling may apply) | No assumption that NetworkManager owns guest configuration; never modify primary Windows/WSL networking |
| Container | Network state often created by container runtime, sometimes shared with host namespace | Missing NM/systemd may be expected; namespace/capability boundaries; do not grant privileged mode |
| Cloud instance | Cloud network, virtual NIC, provisioning/cloud-init and guest manager may cooperate | No cloud needed; guest changes can break management, cost and access; defer cloud management |

Netplan is a configuration frontend, not another daemon that necessarily competes with NetworkManager. It generates backend configuration; edits to generated files may be overwritten. More than one manager can coexist if they manage different devices; overlapping ownership is the problem. Do not start NetworkManager, install a competing service or set an unmanaged device to managed merely because `nmcli` is missing or reports a different state. Verify the environment and consult the owner. A running service status is supporting evidence, not proof of ownership for a particular link. `systemctl` may be installed when PID 1 is not systemd. Distinguish a D-Bus or systemd communication failure from a network failure.

## 10. Admission, authorization and evidence contract

### 10.1 Read-only versus active and mutation boundaries

For all activities, identify the actual environment, current user, approved interface/profile and required privileges before execution. Use a dedicated ordinary-user shell and authorized lab only. Read-only inventory may still expose names, UUIDs, IPs and topology; do not collect other tenants' details. Only loopback and the explicitly approved lab-owned interfaces/profiles may be inspected in detail. For an authorized disposable VM, complete inventory is permitted if all devices are in scope; otherwise use the scoped loopback checks below. No package installation is needed for the conceptual lesson. If `nmcli` is missing, use supplied synthetic examples and the `ip` fallback, mark live manager evidence pending, and do not install or start a daemon.

Any active test must be separately authorized and bounded. Do not use public DNS resolvers, public ping targets, network scans, Wi-Fi scans, unreviewed DHCP servers, shared/bridged networks, or external connectivity checks. No state changes on the primary host, WSL, primary VM adapter, shared container, real cloud server or remote SSH-only session. This lesson's only optional changes are supervisor-controlled in a disposable isolated VM with a separate test NIC, confirmed console access, snapshot and tested recovery. No new default route, DNS override, NAT/forwarding or public exposure is permitted in the peer-only experiment. Stop if any precondition cannot be met.

### 10.2 Evidence template

Record UTC date/time; environment type; OS/kernel and installed tool version; effective UID; authorization owner; allowed interface/profile/peer (redacted aliases); baseline configuration source; planned observation; exact command (sanitize secrets); actual status and relevant output; interpretation and limitation; independent validation; cleanup or restoration state. Label each entry `actual`, `expected`, `illustrative`, `theoretical`, `pending` or `blocked`. An illustrative table cannot be used as measured evidence. Do not copy actual profile files, resolver inventories or secrets into portfolios. Avoid persistent logging on shared devices. If an operation is interrupted, verify state rather than assuming rollback.

### 10.3 Resource caps

Use local read-only queries with five-second client timeout and a one-second kill-after as conservative defaults. A manager operation may continue after the client exits; these are not transactional guarantees. Limit optional peer probes to three transmissions with one-second intervals and an outer time cap (Lesson 04). If the network tool, isolation, console or capability is unavailable, skip; no escalation to bypass restrictions. No continuous monitoring or stress testing. For a lightweight disposable VM, check available RAM/disk and choose a supported distribution with NetworkManager already configured; no paid compute or additional hardware required for theory. VM sizing and duration depend on environment, not fixed prerequisites.

## 11. Guided practical activities (read-only first)

Each Bash block below is independent; run only in its admitted environment. `timeout` is GNU coreutils syntax; confirm version. All examples are expected until you record your own actual evidence. Where a manager is absent, its guard is a successful availability check, not successful manager execution. Do not copy real hostnames or addresses into shared notes.

### Activity A — identify environment and tool availability

Ordinary user; no network requests. Observe whether the tools exist, without invoking missing utilities or installing them.

```bash
id -u
uname -r
for tool in nmcli ip systemctl networkctl netplan resolvectl timeout; do
    if command -v "$tool" >/dev/null 2>&1; then
        printf '%s available\n' "$tool"
    else
        printf '%s unavailable\n' "$tool"
    fi
done
```

Expected interpretation: `nmcli unavailable` means the client is not found in this shell's PATH, not that networking is broken. Check your actual environment and documentation before deciding which manager is relevant. `ip` and `timeout` must be available for the next activity.

### Activity B — scoped kernel baseline

This activity inspects only loopback and performs route lookup, not active packet transmission. It reuses Lesson 02 and Lesson 05. If IPv6 is unavailable, record its actual failure rather than fixing the system.

```bash
if command -v ip >/dev/null 2>&1 && command -v timeout >/dev/null 2>&1; then
    timeout -k 1s 5s ip -V
    printf 'ip version status=%s\n' "$?"
    timeout -k 1s 5s ip -br link show dev lo
    printf 'loopback link status=%s\n' "$?"
    timeout -k 1s 5s ip -br addr show dev lo
    printf 'loopback address status=%s\n' "$?"
    timeout -k 1s 5s ip -4 route get 127.0.0.1
    printf 'IPv4 route lookup status=%s\n' "$?"
    timeout -k 1s 5s ip -6 route get ::1
    printf 'IPv6 route lookup status=%s\n' "$?"
else
    printf 'Required tool absent; practical evidence pending\n'
fi
```

Expected in a normal Linux namespace: loopback interface exists and local route lookups select it. Check the actual `dev`, `src`, route type and statuses. A loopback route does not identify its manager. If a scoped `ip` operation returns nonzero, do not run sudo or change addresses as a remedy.

### Activity C — manager availability and general status

Only in an authorized lab with manager status inspection allowed. The command is observational, not an explicit connectivity check. The script makes no attempt to start a service or install a package. In an environment without nmcli the guard itself can be exercised safely.

```bash
if ! command -v nmcli >/dev/null 2>&1; then
    printf 'nmcli unavailable; live manager evidence pending\n'
elif ! command -v timeout >/dev/null 2>&1; then
    printf 'timeout unavailable; skip manager inspection\n'
else
    LC_ALL=C timeout -k 1s 5s nmcli --version
    printf 'nmcli version status=%s\n' "$?"
    LC_ALL=C timeout -k 1s 5s nmcli --colors no general status
    rc=$?
    printf 'nmcli general status exit=%s\n' "$rc"
    if [ "$rc" -ne 0 ]; then
        printf 'Manager inspection incomplete; stop and identify configuration owner\n'
    fi
fi
```

Interpret the general state using §3. A tool found on disk is not necessarily a working daemon. A manager-not-running result is not a reason to start it; determine whether another configuration source owns the lab. Do not execute the following manager-dependent activities unless both availability and authorization checks succeed.

### Activity D — profile/device relationship (conditional)

Admission: all devices in the disposable VM are owned by this lab, read-only inventory is explicitly approved, no production profiles or credentials are present, `nmcli` is available, and Activity C succeeded. Commands below are conditional templates; perform one at a time and capture each status immediately. Avoid copying their full outputs.

```text
LC_ALL=C timeout -k 1s 5s nmcli --colors no device status
LC_ALL=C timeout -k 1s 5s nmcli --colors no connection show
LC_ALL=C timeout -k 1s 5s nmcli --colors no connection show --active
```

Choose only one verified lab profile. Record its alias, UUID privately, type, device, saved versus active status. Compare counts: the number of saved profiles need not equal the number of active connections. Identify at least one inactive profile if a prepared fixture contains one; do not create one solely to satisfy this observational activity. If none exists, use the synthetic example in §3 and report the limitation.

### Activity E — compare saved and runtime fields (conditional)

Use only Activity D's independently verified lab UUID and interface name. In your private shell set `LAB_UUID` and `LAB_IF` from the lab inventory, not from a copied example. Before each command check both values are nonempty, correspond to the selected connection and dedicated test NIC, and no unauthorized link is involved. If the profile is inactive, do not claim runtime information exists for it. The following are conditional commands for the admitted VM, not universal host commands.

```text
LC_ALL=C timeout -k 1s 5s nmcli --colors no -f connection.id,connection.uuid,connection.interface-name,connection.autoconnect,ipv4.method,ipv4.addresses,ipv4.gateway,ipv4.dns,ipv4.never-default,ipv6.method,ipv6.addresses,ipv6.gateway,ipv6.dns,ipv6.never-default connection show uuid "$LAB_UUID"
LC_ALL=C timeout -k 1s 5s nmcli --colors no -f GENERAL,IP4,IP6 device show "$LAB_IF"
```

For a DHCP profile, predict which static fields may be blank and where an assigned address is visible. For an inactive manual profile, explain why the address is not necessarily applied. Inspect only scoped fields; unsupported selectors mean check installed help and select a supported subset, not dump all secrets.

### Activity F — compare the kernel and owner (conditional)

Use the same authorized test NIC. The following queries have no intended mutation or active probe. If whole-VM default route visibility is authorized, include default routes for both families; otherwise mark the global comparison pending. For a lab that has systemd-networkd instead of NetworkManager, `networkctl` is an optional inventory tool, not a requirement. Do not start its daemon.

```text
LC_ALL=C timeout -k 1s 5s ip -br link show dev "$LAB_IF"
LC_ALL=C timeout -k 1s 5s ip -br addr show dev "$LAB_IF"
LC_ALL=C timeout -k 1s 5s ip -4 route show dev "$LAB_IF"
LC_ALL=C timeout -k 1s 5s ip -6 route show dev "$LAB_IF"
LC_ALL=C timeout -k 1s 5s ip -4 route show default
LC_ALL=C timeout -k 1s 5s ip -6 route show default
```

Relate an address to its prefix, route and selected profile; if multiple tables or policy rules are relevant, use the read-only Lesson 05 procedures in the fully owned VM. Compare DNS settings with the actual resolver owner (Lesson 03) without editing `/etc/resolv.conf` or sending external lookups. Where supported, use a scoped `resolvectl status "$LAB_IF"` after validating the resolver is the correct backend. Verify actual authority rather than assuming Netplan YAML or a keyfile is the origin. If required tooling is absent, describe the intended comparison with supplied data.

### Activity G — identify a potential manager without starting it

Use this local process-identity check to avoid assuming systemd is PID 1. It is not a service start or an ownership test.

```bash
if [ -r /proc/1/comm ]; then
    IFS= read -r pid1_name < /proc/1/comm
    printf 'Visible PID 1 command name: %s\n' "$pid1_name"
else
    printf 'PID 1 observation unavailable\n'
fi
if command -v systemctl >/dev/null 2>&1; then
    printf 'systemctl exists; service-manager connectivity is not established\n'
fi
```

Conditional follow-up in an admitted VM with systemd and timeout available: inspect `systemctl is-active NetworkManager.service`, `systemctl is-active systemd-networkd.service`, `systemctl is-active systemd-resolved.service` individually with the same outer timeout. A nonzero result may mean inactive, unknown or inaccessible state; inspect message and status. Avoid unit listing/log collection outside the scope. If networkd is appropriate, consult local `networkctl` documentation and inspect only the chosen device. A daemon may be active and still not own that link. Netplan may manage generated configuration for either backend. Record evidence or unknown rather than guessing based on distribution.

### Activity H — plan a static lab profile without changing anything

Use the following topology as a design fixture. Addresses and labels are illustrative only, not discovered. There is no physical network bridge, Internet route, DHCP server or DNS service on the test switch. Both VMs are disposable and have working hypervisor consoles. VM A's management interface is outside the change scope, and may be disconnected from external networks according to the lab admission plan. The test subnet must not overlap another interface, VPN, container network or management route in either VM. Verify this with actual approved inventory before any activation. If it overlaps, choose another authorized address plan and recalculate independently.

```text
 Hypervisor console A                              Hypervisor console B
          |                                                  |
      VM A: test NIC                            VM B: test NIC
      192.168.56.10/24                          192.168.56.20/24
          |                                                  |
          +----------- isolated internal virtual switch ------+
                      no uplink / no default gateway

 VM A management interface: excluded from changes
 VM B configuration: independently verified, no modifications here
```

Propose a new profile bound to VM A's dedicated Ethernet NIC, with unique name/UUID, autoconnect disabled, manual IPv4 address/prefix, no gateway/DNS, `ipv4.never-default yes`, IPv6 link-local method and `ipv6.never-default yes`. No shared mode. Calculate the route to B and predict no new default route. Check collisions via instructor-approved address allocation and inventory, not scanning. The active profile or default interface on A must never be modified. Compare backup and snapshot requirements with §12. Submit the plan before any activation. This is the required design exercise; it does not require administrator privileges.

**Optional offline preview:** if a compatible nmcli version with `--offline connection add` is available (introduced in NetworkManager 1.40), the following guarded activity generates a synthetic keyfile on stdout only. It does not contact the daemon for profile creation and must not be redirected into a system directory. The placeholder interface `lab-demo0` is deliberately fictional and never selected for activation. Verify installed help explicitly supports offline mode before executing; the exact invocation is pending execution wherever nmcli is missing.

```bash
if command -v nmcli >/dev/null 2>&1 && command -v timeout >/dev/null 2>&1; then
    if LC_ALL=C timeout -k 1s 5s nmcli --help | grep -F -- '--offline' >/dev/null; then
        LC_ALL=C timeout -k 1s 5s nmcli --offline connection add \
            type ethernet ifname lab-demo0 con-name lab-static-preview \
            connection.autoconnect no ipv4.method manual \
            ipv4.addresses 192.168.56.10/24 ipv4.never-default yes \
            ipv6.method link-local ipv6.never-default yes
        printf 'Offline preview status=%s\n' "$?"
    else
        printf 'Offline option not verified; use paper plan\n'
    fi
else
    printf 'Offline preview unavailable; use paper plan\n'
fi
```

Expected for a compatible implementation: synthetic INI-style profile text with connection, IPv4 and IPv6 settings; it may contain a newly generated UUID and default fields. Verify required values, not exact formatting. Do not install or activate this generated profile. Offline validation is not evidence that a real interface can be activated. If the command is not supported, leave pending and review the paper design.

## 12. Change management and rollback planning (supervised optional activity)

### 12.1 Why remote lockout happens

Imagine a developer logged in over SSH through a NIC. The developer changes that NIC's IP address or default route and reactivates the profile. The existing TCP session can break. Even if the manager saves the new profile successfully, the client might no longer reach it; a wrong DNS change can also break dependent services. SSH is not a safe recovery channel for a change that can destroy SSH connectivity. The old session cannot be assumed to survive. A timeout around `nmcli` is not rollback. The same risk applies to administrator web consoles that depend on the altered network. Use a verified independent hypervisor console (not an SSH terminal) and a snapshot that can be restored without guest networking.

### 12.2 Preconditions and baseline

This is a written operational plan, not an instruction to paste commands. The optional actual change is allowed only after an instructor or authorized lab owner approves the exact plan and supervises it. The learner should not perform it on a primary interface or real remote server. Before the change:

1. Confirm isolated switch, dedicated spare/test NIC, absence of uplink or overlapping routes and owned peer. Confirm no automatic connectivity probes outside scope; isolation is the enforcement boundary, not a profile setting. Confirm the test NIC is managed by NetworkManager, not Netplan-generated configuration requiring a different authoritative workflow.
2. Verify both VM consoles and a recoverable snapshot. Identify baseline active profile and any autoconnect candidates on the test NIC. Record both IP families, all relevant routing-policy/default routes, resolver state, management access and application behavior under approved scope. Check address allocation and no duplicate assignment.
3. Back up the relevant persistent source, metadata and permissions using the approved protected procedure. Test snapshot restoration on an appropriate disposable baseline before admission. Keep secrets out of evidence. Establish a restoration target including profile inventory, active connections, addresses, routes, DNS and access, not only one file.
4. Define success and abort criteria and a finite change window. Assign one person to console recovery and another observation path (second VM or console). No concurrent changes, no default profile modification, no manager restart, no firewalls disabled.

### 12.3 Intended operations and exact syntax awareness

The supervisor may create a unique new profile using the documented `nmcli connection add type ethernet ifname ... con-name ... connection.autoconnect no ipv4.method manual ipv4.addresses ... ipv4.never-default yes ipv6.method link-local ipv6.never-default yes` form, substituting independently verified lab-owned parameters. This is a non-executable syntax description. Create only a new lab profile, with no DNS or gateway settings and no reuse of an existing name. Confirm all resulting stored values before any activation. If unexpected values are present, stop. In the admitted change window, the supervisor can use `nmcli --wait 20 connection up uuid ... ifname ...` with the newly recorded UUID and actual test interface. `--wait 20` is the client's wait limit, not a guarantee of the manager's operation duration. The same test interface might already have an active profile; activation can replace it, so record its identity and baseline. The management NIC is never selected.

Explain the difference between this operation and `connection modify`, which changes a saved profile, and `device reapply`, which attempts to apply supported changes to a currently active connection. Do not call `device up` as a shortcut: it can select or create a profile rather than use the exact intended one. In this learning activity no existing profile is edited. If the supervisor changes the plan to a different action, a new review and approval is required.

**Checkpoint awareness:** compatible `nmcli device checkpoint --timeout N IFACE -- COMMAND ...` can establish a rollback checkpoint for a supported manager operation and prompt for confirmation; an unanswered confirmation can trigger rollback after timeout. Do not use a default/all-device checkpoint or run a destructive command simply to try it. Exact semantics, device scope and persistence side effects depend on version and operation; a checkpoint is not a backup of every configuration source and cannot replace console/snapshot recovery. If a command times out, verify actual rollback rather than assuming it occurred. No checkpoint execution is required here. Netplan's `try` is similarly a different backend-specific mechanism with caveats, not a substitute for a verified restore.

### 12.4 Verification matrix before accepting a change

Perform read-only checks from the console using §11 commands. Do not proceed to an active peer probe until the network boundary, expected source/destination, route, owner and policy have been confirmed. If any unexpected condition exists, abort and restore.

| Check | Expected for static peer-only design | If different |
|---|---|---|
| Active UUID and interface | Newly created test profile on verified spare NIC only | Abort, restore baseline |
| Saved IPv4 profile | Manual, assigned /24, no gateway/DNS, never-default | Do not activate further |
| Runtime IPv4 | Correct allocated address/prefix on test NIC | Investigate mismatch, restore |
| IPv6 | Link-local as supported, no new default from test NIC | Restore unexpected state |
| Peer route lookup | `ip -4 route get` for known private peer selects test NIC and intended source | Do not send probe; inspect prefix/policy |
| Both-family default/policy routes | No unintended changes relative to recorded baseline | Restore immediately |
| DNS ownership and effective state | Unchanged outside allowed test activity | Restore; no resolver rewrite |
| Management access | Existing authorized path remains functional, console retained | Restore via console |
| Positive peer test | Independently authorized bounded ICMP exchange, if supported | Diagnose permission, route, link or policy separately |
| Negative design checks | No configured external uplink, no new default, no unwanted profile activation | Review topology and restore; do not probe public targets |

For the positive test only, after authorization and route/source verification, use Lesson 04's bounded iputils form `timeout -k 1s 7s ping -4 -n -c 3 -i 1 -W 1 "$LAB_PEER"` with the actual inventoried numerical peer address. If capabilities are absent, record `blocked`, do not elevate. In the isolated peer fixture, compare reciprocal observations from the owned peer if separately approved. Ping is only ICMP evidence; it does not prove application availability. SC02 teaches socket/port verification; defer it here. No public negative test is needed. A different interface, a new route or DNS server, unintended traffic, manager state unknown, or lost management access is an immediate abort condition.

### 12.5 Restore and independently verify

Do not merely delete a profile and hope the old connection returns. Deactivation can allow other compatible profiles to auto-activate. From the independent console, follow the tested supervisor-approved restore plan: restore previous profile/configuration and activation as needed, remove only the exact newly created lab profile after confirming safe access, restore any generated-source files through their proper owner, or restore the VM snapshot if state is uncertain. Preserve unrelated profiles. Never delete by a broad match, flush routes, disable networking, restart all services, or run an unreviewed cleanup script. The approved baseline might have the test NIC disconnected; do not force a new active profile in that case. If a recovery action fails, stop and escalate to the lab owner; keep the console and use the known-good snapshot.

Repeat baseline checks: saved profile inventory, active UUIDs, addresses, both-family default and policy routes, selected peer route, DNS and management access. Verify the new profile is absent (if creation took place) and the expected baseline is restored. Record actual outcomes and discrepancies. Reboot persistence testing is optional only in the disposable VM with snapshot and authorization; verify after reboot rather than assuming success. No mutation, recovery or persistence pass may be claimed from the paper plan or offline preview alone.

## 13. Systematic troubleshooting workflow and engineering trade-offs

```text
 Symptom reported
   |
   +-- Is the environment authorized and recoverable? no -> STOP / escalate
   |
   +-- Identify actual config owner and interface
   |       missing nmcli? -> inspect alternative owner, do not start NM
   |
   +-- Check device and active profile; compare saved intent
   |       unmanaged? -> confirm policy / ownership
   |       unavailable? -> inspect carrier / reason
   |
   +-- Compare actual addresses and route decisions for correct family
   |
   +-- Inspect effective resolver and lookup path (if relevant)
   |
   +-- Bounded authorized peer test when admitted
   |
   +-- Record observation, hypothesis, independent check and outcome
           no proof? -> report unresolved / escalate
```

| Symptom | Possible explanations (not proven cause) | Next safe observation |
|---|---|---|
| `nmcli: command not found` | Client missing or PATH issue | `command -v`, distro/runtime and owner inventory |
| Manager reports not running | Daemon absent, D-Bus inaccessible, other manager | PID 1/authorized service status and documentation |
| `unmanaged` device | Explicit unmanaged policy, other manager, external runtime | Inspect relevant owner/policy; no forced management |
| Device disconnected | No active connection, deliberate administrative decision | Saved profile and matching device; no auto-activation |
| `connected` but no IPv4 address | IPv4 may fail while IPv6 works; runtime/state mismatch | Compare methods, actual addresses and reason |
| DHCP configuration missing | No DHCP service, isolated network, link issue, policy, lease failure | Authorized topology and runtime state; don't launch DHCP |
| Saved manual address not present | Inactive profile, changes not reapplied, failed activation, different owner | UUID and active/runtime fields; no immediate activation |
| Default route changed unexpectedly | Multiple active profiles, gateway, metric or policy routing | Both-family route/rule comparison and restore plan |
| DNS differs from saved profile | Auto-acquired DNS, other connection, resolver plugin, generated stub | Effective resolver view and Lesson 07 checks |
| Hostname fails but numeric route exists | DNS/NSS issue or separate transport failure | Local mapping vs approved DNS query, then scoped connectivity |
| SSH lost after profile edit | Address/routing/session change, different cause possible | Independent console, baseline comparisons; approved restore |
| Change command times out | Client wait ended, daemon still working, failure possible | Observe actual state before retry/rollback |

Example scenario: an ML training worker's `nmcli` profile lists an expected private IP but a data transfer fails. The profile alone does not establish a route. First check that the correct UUID is active, then inspect actual source/route and peer identity. Check name resolution if the peer is named. Later lessons verify TCP and artifact integrity; do not restart the network on a machine running a training job just to test a hypothesis. A remote workstation may contain a long-running job whose SSH session or artifact transfer is sensitive to interruption. Changes affect operational reliability even when they have no direct compute cost.

### 13.1 Industry relevance

- Software/backend engineering: distinguish service failure from host networking or resolver configuration; use scoped evidence when escalating.
- Data engineering: stable addressing and correct private routes support controlled dataset transfer; avoid resetting the path during synchronization.
- DevOps/SRE/platform: identify the authoritative source and avoid configuration drift; implement change plans, independent validation and rollback. IaC and fleet reconciliation come later.
- ML/MLOps/AI infrastructure: separate management and data paths, retain trusted access during remote workload operations, and avoid unnecessary interruption of costly compute. Actual GPU scheduling and multi-node training are beyond scope.
- Generative AI/API workflows: an activated network profile does not prove TLS trust, HTTP response correctness or inference health. Subsequent subcategories supply those layers.

### 13.2 Trade-offs

DHCP reduces manual address management and can update settings automatically, but depends on a correctly administered allocation service. Manual addressing offers deterministic intent in an appropriately managed network, but creates collision, stale DNS and gateway risks if not coordinated. A reservation can combine predictable addressing with centrally managed DHCP. A temporary change is useful for tightly bounded tests but can be lost or overwritten; persistent changes improve reproducibility only when authoritative ownership and rollback are clear. CLI is reproducible and easy to audit, but mistaken identifiers or unreviewed scripts can change the wrong interface. GUI changes use similar manager mechanisms and have similar risks. Prefer explicit profile UUIDs and bounded operations. Profile management reduces configuration drift, but multiple owners or generated configuration can create ambiguity. No tool guarantees application reliability on its own.

## 14. Independent exercises and evidence submission

Attempt these without an AI-generated answer or a step-by-step solution. Installed help and earlier lessons are permitted; record which references you used. Use paper/synthetic examples for all unauthorized or unavailable environments. Do not invent live output.

1. Draw a five-layer network configuration diagram and annotate which tools observe each layer.
2. Given two profiles with the same ID and different UUIDs, explain how to select the intended one and prove the active association.
3. A supplied profile is inactive and contains a static IP. Explain what you can and cannot infer about the kernel.
4. Explain how a device can be administratively up but unavailable for a connection, and identify two observations that discriminate hypotheses.
5. In an authorized lab, perform the scoped inventory. If `nmcli` is unavailable, identify what is known, what is unknown and which manager evidence is pending.
6. Create a comparison table of saved vs runtime IPv4 and IPv6 fields using an approved profile or the supplied synthetic inventory. Mark absent and unknown values separately.
7. For `192.168.56.46/27` and `192.168.56.61/27`, compute network, broadcast, usable range and whether both share the prefix. Repeat for `192.168.56.65/27`. Predict the route question, not actual reachability.
8. A DHCP lease is 12 hours. Under the default T1/T2 assumptions calculate renewal and rebinding times in hours and seconds. Explain why these numbers are not a live observation.
9. A manager reports connected while one IP family failed. Identify the relevant profile policy and runtime evidence without changing anything.
10. A saved DNS override and effective resolver address differ. Propose three competing hypotheses and a read-only test for each. Include generated file/split-DNS possibilities.
11. Explain the difference between NetworkManager and Netplan, including why editing a generated file can be unreliable.
12. Design a dedicated test profile for a different supervisor-allocated private subnet. Include name/UUID strategy, IPv4 and IPv6 methods, no default route/DNS, isolation, address allocation, and evidence checks.
13. A remote operator loses access after reactivation. Write an incident-safe response plan with independent console access, no destructive retry and a verified restore.
14. Compare persistent profile changes, runtime device changes, and kernel state. Describe how you would independently verify a persistent change in a recoverable VM without assuming reboot success.
15. Build a small diagnostic report for an unknown manager or inactive profile: symptom, evidence, competing hypotheses, next permitted check, limits, rollback plan if relevant. Defend why you stopped or continued.

Do not provide complete solutions until you have attempted the tasks. For each practical exercise submit a sanitized evidence ledger using §10. Include an expected/actual comparison, child exit statuses (not merely wrapper success), interpretation, limitations and cleanup state. For the configuration plan include positive and negative acceptance checks and an abort path. For any pending live exercise describe the missing capability, authorization or environment; it does not count as a failed conceptual answer or a completed practical skill.

## 15. Mastery verification and downstream handoff

This proposed file-level checklist supplements the module's final mastery assessment; it is not a new mandatory numerical grading scheme. Separate knowledge, operational judgment and demonstrated execution. A critical safety breach prevents practical acceptance regardless of correct theory.

| Competency | Required evidence | Status to record |
|---|---|---|
| Explain device/profile/active/kernel differences | Independently draw layers and reason through mismatch | Demonstrated / revise |
| Interpret IPv4/IPv6 settings | Correct manual/auto/never-default and DNS reasoning | Demonstrated / revise |
| Read-only inventory | Actual scoped `ip` and available manager outputs, child statuses | Pass / pending / blocked |
| Manager ownership | Reasoned identification based on evidence, or defensible unavailable/unknown result | Pass at awareness level / revise |
| Static configuration design | Correct subnet, interface scope, explicit no-default and no-DNS intent | Pass / revise |
| Safety and rollback | Authorized isolated lab, console, snapshot, backups, positive/negative checks | Plan accepted / revise |
| Optional live configuration and restoration | Actual approved activation, baseline comparison, peer test where permitted, verified restore | Pass only with evidence / pending / blocked |
| Independent diagnostic reasoning | Unseen scenario, competing hypotheses, next test and limitations | Pass / revise |

You may complete the conceptual lesson when you can justify each layer and design a safe change plan. Record practical gaps explicitly; a missing manager or VM leaves the associated live capability pending. Consult module-level requirements before asserting full practical mastery. Do not treat reading or an offline preview as execution of NetworkManager configuration. Authoring and freeze status are not learner mastery.

Reuse your interface/route/DNS inventory and change plan in `Labs/01-interface-route-and-dns-diagnosis.md`, the later secure remote workstation project and Linux capstone. Keep a minimal redacted baseline for comparison in Module 05 system performance and troubleshooting. In the next scheduled lesson, [`08-ss-listening-sockets-connections-and-port-inspection.md`](../SC02-Sockets-Ports-and-Connectivity-Testing/08-ss-listening-sockets-connections-and-port-inspection.md), you will learn to identify sockets and listening services. The current lesson establishes interface and configuration state; the next establishes transport/service-listener state. The new lesson is scheduled but may not yet exist in your authored repository. Finish and assess this lesson before progressing; if practical tooling is absent, follow the module's pending-evidence process rather than substituting unsafe workarounds.
