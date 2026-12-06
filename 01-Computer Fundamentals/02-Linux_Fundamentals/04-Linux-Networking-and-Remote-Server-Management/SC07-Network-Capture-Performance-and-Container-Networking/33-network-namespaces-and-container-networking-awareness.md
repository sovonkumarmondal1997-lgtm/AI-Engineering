# 33 — Network Namespaces and Container Networking Awareness

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC07-Network-Capture-Performance-and-Container-Networking/`  
**Original lesson:** 33 | **Scheduled file:** 35/57  
**Learning level:** beginner to advanced foundational awareness  
**Suggested study time:** 2–3 hours, excluding lab admission and provisioning.

## 1. Purpose and learning outcomes

Imagine that you have an AI inference service running in a container on a Linux workstation. You open a terminal on the workstation and try `http://127.0.0.1:8080/health`. The connection fails. Inside the container the same URL works. Is the application broken? Is the port blocked? Are you making the request from the wrong network stack? These are different questions. This lesson gives you the mental model needed to answer them independently.

So far you have inspected interfaces, addresses, routes, sockets, firewalls and performance. In this lesson, you learn that each observation has a network context. A Linux system can contain several logically separate network stacks using the same kernel. A container often uses one of these stacks; its addresses and loopback are then distinct from those of the host.

By the end you should be able to:

- Explain a Linux network namespace and the networking resources it isolates; distinguish it from a VM, a container and a cgroup.
- Identify the network namespace of an observing process, distinguish named from unnamed namespaces, and interpret interface, route and socket inventories in their proper context.
- Explain independent IPv4 and IPv6 loopback interfaces, overlapping port numbers, and why a listening socket is not necessarily reachable from another namespace.
- Trace a frame across a veth pair, explain the role of a Linux bridge, and distinguish switching, IP routing, forwarding, filtering and address translation.
- Explain typical host-to-container and container-to-container communication, port publishing, source/destination address translation and resolver differences.
- Predict connectivity, diagnose a controlled namespace-related failure, choose safe observations and independently validate a synthetic service response.
- Design a minimal two-namespace lab, identify the privilege and isolation requirements, and explain how to remove owned resources without disrupting other workloads.

This is awareness-level Linux networking, not container-runtime implementation, enterprise network segmentation, Kubernetes CNI, service mesh, overlay design or production firewall orchestration. Those topics belong to later engineering disciplines. No container engine, GPU, cloud account or paid API is required. Bridge construction, NAT configuration, container deployment and host firewall changes are deliberately excluded from the practical steps.

## 2. Prerequisites and learning method

| Reuse from earlier curriculum | Admission check |
|---|---|
| Computer and Digital Foundation: OS, virtualization, networking and security | Explain a process, a kernel, a VM virtual NIC and client/server endpoints. |
| Stage overview and Linux command line | Identify the correct shell, quote variables, distinguish stdout/stderr and record exit status. |
| System administration: namespaces, cgroups, permissions, processes | Explain isolation versus resource accounting and why root in a restricted environment may not possess all capabilities. |
| SC01 lessons 01, 02, 03, 05, 07 | Interpret `ip` output, loopback, CIDR, connected routes, neighbor resolution and NSS/DNS. |
| SC02 lessons 08–10 | Identify a listening TCP socket, its bind address and the limits of TCP/UDP tests. |
| SC03 lessons 11–16 | Execute a bounded synthetic HTTP request; separate transport errors, HTTP codes and body correctness. |
| SC06 lessons 28, 36, 37 | Explain filtering and management-access preservation; do not alter security policy just to make a test work. |
| SC07 lessons 30–32 | Explain capture vantage point, measurement scope, TCP statistics and test resource limits. |

Revisit only the missing prerequisite. The exact original filename for interface inspection is [02 — ip addr, link, route and neighbor](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/02-ip-addr-link-route-and-neighbor.md). Socket binding is developed in [08 — ss and port inspection](../SC02-Sockets-Ports-and-Connectivity-Testing/08-ss-listening-sockets-connections-and-port-inspection.md). Firewall architecture is explained in [28 — firewall basics](../SC06-Firewalls-and-Remote-Access-Hardening/28-firewall-basics-ufw-firewalld-and-nftables-awareness.md).

Study rhythm: draw the topology → predict the namespace of each endpoint → inspect the current stack → reason about a simulated case → perform the admitted lab if available → repeat independently → verify cleanup → review the evidence. Do not perform a privileged experiment simply because you can type the commands. A paper fallback is useful but is not proof of practical competence.

## 3. What a network namespace is

### 3.1 A separate logical networking context

A namespace is a Linux kernel mechanism for giving processes a scoped view of some system resources. A network namespace, often shortened to *netns*, gives processes a separate networking context. The kernel remains shared, but network objects can belong to different namespaces. Think of two independent workspaces in the same building, each with its own telephone directory, ports and routing decisions. The analogy is not a security guarantee: both workspaces still use the same underlying building.

```text
                  Linux kernel (shared)
             /             |              \
    Network namespace H   Namespace A    Namespace B
    -------------------   -----------    -----------
    lo, host NIC           lo, veth-a     lo, veth-b
    IPv4/IPv6 stack        IP stack       IP stack
    routes, neighbors      routes         routes
    firewall, sockets      firewall       firewall
          |                   |              |
      host process         process A      process B
```

A socket is associated with the network namespace in which it is created. A new process normally inherits its parent's namespace. A runtime or authorized administrative tool may create a namespace or enter an existing one. Moving a process's execution context does not retroactively relocate every preexisting socket it holds. This matters when applications inherit file descriptors or use a runtime that hands them an already-open socket.

| Network resource | What isolation means in ordinary use |
|---|---|
| Interfaces and addresses | A device belongs to a network namespace; `ip addr` sees that namespace's addresses. |
| IPv4 and IPv6 routing | A route lookup takes place in the applicable namespace; one stack's default route is not another's. |
| Neighbor tables | On-link address resolution is scoped to that networking context. |
| TCP and UDP endpoints | Independent socket spaces permit the same address/port in different namespaces, subject to each stack's own binding rules. |
| Firewall and many network sysctls | Filtering and many networking settings are per namespace; host rules can still affect traffic that traverses the host. Not all kernel settings are namespaced. |
| Network-related proc/sys views | `/proc/net` and networking views reflect the relevant process/namespace; visibility can also depend on mount and access policy. |
| Abstract UNIX-domain socket names | These are network-namespace scoped; pathname-based UNIX sockets additionally depend on filesystem access and permissions. |

An interface named `eth0` in A need not be the same device as `eth0` in B. An interface index is a local identifier, not a globally unique hardware identity. The same name or address can occur in independent namespaces. If later connected to one common network, however, duplicate addresses can create conflicts; separation alone does not make overlapping addressing safe when traffic is interconnected.

### 3.2 Namespaces, containers, virtual machines and cgroups

| Concept | Main responsibility | Important boundary |
|---|---|---|
| Network namespace | Networking visibility and separation | Does not independently isolate filesystem, processes, user identities or resource consumption. |
| Other Linux namespaces | Separate views such as mount, PID, user, UTS and IPC | Each has a different purpose; not all are necessarily enabled or separate. |
| Cgroup | Grouping processes, resource accounting and configured resource controls | CPU or memory limits do not create a separate IP stack. A network namespace does not impose a bandwidth limit. |
| Container | Packaged workload plus runtime-managed isolation, filesystem, configuration and resource policies | Usually shares the host Linux kernel; the networking mode may be shared or isolated. |
| VM | Virtual machine with a guest operating system and its own kernel | Guest still can create multiple namespaces; hypervisor network settings affect reachability. |

A network namespace alone is not a complete security boundary. Linux capabilities, filesystem mounts, process isolation, system-call restrictions, mandatory access-control policy, application authentication and host protections also matter. A process may be able to access shared files or inherited descriptors even if its network stack is separate. Do not run untrusted code in a bare network namespace and call it a secure sandbox. Do not use an elevated or privileged container to overcome a failed exercise.

### 3.3 Namespace lifetime and naming

The kernel represents namespaces independently of human-friendly names. A named namespace created by `ip netns` is conventionally referenced through `/var/run/netns/NAME` (often `/run/netns` on distributions where `/var/run` is a symlink). An ordinary runtime-created namespace may not have a name in that directory at all. Therefore an empty `ip netns list` means no named entries are visible through that convention; it does not mean that there is only one namespace or no container networking.

A namespace can survive as long as a process or other reference keeps it alive, including an open namespace descriptor or a bind mount. Removing its name does not necessarily destroy it immediately. When the namespace is finally freed, its veth devices are destroyed; physical network devices would return to the initial network namespace. We never move a physical or management interface in this lesson. Stop owned workload processes first and remove only resources that you created. If references remain or deletion fails, use the verified recovery procedure, not indiscriminate process termination.

## 4. Loopback, sockets and port scope

### 4.1 Localhost belongs to the observing stack

IPv4 loopback commonly uses `127.0.0.1`; IPv6 uses `::1`. A fresh network namespace normally has its own `lo` device, which may initially be administratively down. Enabling `lo` in a test namespace is a local configuration action, not enabling the original host's loopback. Inspect actual IPv6 support and addresses rather than assuming that both address families are enabled.

```text
Host network namespace H             Container network namespace C
------------------------             -----------------------------
127.0.0.1:8080 -> host app?           127.0.0.1:8080 -> container app?
              own lo                              own lo
                 X     not the same endpoint         X
```

When a process calls `connect()` with 127.0.0.1, the kernel routes the connection within that process's applicable network context. It does not interpret the address as the physical workstation, the hypervisor or a separate container. The same is true of `::1`. The name `localhost` is resolved using the application's resolver configuration; it commonly resolves to a loopback address, but inspecting the actual result is more reliable than assuming one address family.

A service listening on `127.0.0.1:8080` in C is ordinarily reachable only from C's loopback context. A service listening on C's assigned private IPv4 address can receive requests addressed to that interface if the path and policy permit. `0.0.0.0:8080` listens on wildcard IPv4 addresses in that stack. It is a bind address, not an address to which other clients should send a request. IPv6 `[::]:8080` may also accept IPv4-mapped connections depending on socket configuration and system settings. Prefer the narrowest binding appropriate to the approved use case.

### 4.2 Port reuse and conflicts

A TCP connection is identified by protocol and endpoint addresses/ports within its network context; listening socket conflicts additionally depend on bind address and socket options. For example, independent namespaces A and B can each have a separate TCP listener on `127.0.0.1:8080`. No conflict follows solely from the equal numeric port. Two services in the same namespace attempting the same exclusive TCP bind normally conflict. UDP and TCP have distinct transport port spaces. Sharing a host network stack changes the conflict boundary.

| Scenario (illustrative) | Expected reasoning |
|---|---|
| A: loopback TCP 8080, B: loopback TCP 8080 | Independent listeners can coexist. |
| A: two exclusive listeners on identical TCP address/port | Normally a bind conflict, subject to socket options. |
| Two separate containers publish the same host IP/TCP port | Host-level publication may conflict despite different internal stacks. |
| B listens only on B loopback; A uses B's private veth IP | The route may exist but that listener does not accept the private-IP destination. |
| B uses host networking on native Linux | B's ordinary networking shares the host context, including port conflicts. |

The statement that a port is open is incomplete without protocol, destination address, namespace, vantage point and test outcome. A firewall may block the path even if the destination socket exists. A TCP connection may succeed but an HTTP health response may still be incorrect.

## 5. Virtual Ethernet pairs: connecting separate stacks

A veth pair behaves like a virtual point-to-point Ethernet connection. Frames entering the transmit side of one endpoint become receive traffic on its peer. Both endpoints are kernel-created devices; no second physical NIC is needed. Bringing one end down affects the link state of the pair. The endpoints may be in one namespace or separate namespaces.

```text
Namespace A                                   Namespace B
+-------------------------+                   +-------------------------+
| lo                      |                   | lo                      |
| veth-a: 192.168.56.41/30 |<--- veth pair --->| veth-b: 192.168.56.42/30 |
| own routes and sockets  |                   | own routes and sockets  |
+-------------------------+                   +-------------------------+
          No bridge, external link, default gateway or NAT
```

A veth pair is a link-layer connection. It does not automatically assign addresses, create a default route to a host, provide DNS or authenticate a peer. In a simple same-subnet IPv4 configuration, the normal address assignment creates a connected route unless configured otherwise. When A sends a packet to B, route selection chooses A's veth. IPv4 ARP resolves B's link-layer address as needed; Ethernet frames travel across the pair. B's kernel receives the traffic, applies its local networking and security policy, and delivers an eligible packet to the correct socket. The return follows B's route. IPv6 uses Neighbor Discovery rather than ARP. Neither a veth link nor a connected route alone establishes application health.

### 5.1 Worked subnet calculation (theoretical)

The optional lab uses `192.168.56.40/30`. This is an example private range selected for two directly connected peers in an isolated topology, not a suggested change to your actual host addressing.

1. IPv4 has 32 bits; a /30 leaves `32 − 30 = 2` host bits.
2. Total addresses: `2^2 = 4`.
3. The final mask octet is binary `11111100`, decimal 252. Mask: `255.255.255.252`.
4. The final-octet block starts at 40 and ends at `40 + 4 − 1 = 43`.
5. Conventional network address `.40`; broadcast `.43`; usable hosts `.41` and `.42` (two).
6. Both peers use the same /30; the destination `.42` is on-link from `.41` and vice versa. No default gateway is needed for this peer-to-peer communication.

The addresses are not globally unique. The instructor must verify that the example is suitable for the isolated VM. Do not assign them to host interfaces, a bridged physical LAN or a production container. A /30 is not a requirement for all veth networks; it is a teaching choice for conventional two-host subnet reasoning.

### 5.2 Interpreting interface names and states

Illustrative output from a configured namespace might show `veth-a@if7` with `UP` and `LOWER_UP`. The `@if7` portion can identify a linked interface index; it is not necessarily an interface named `if7` visible in the current namespace. The peer may be in another stack. The administrative `UP` flag and operational link status are different. Read both ends of the owned pair, then examine addresses and routes. Do not bring up an unrelated device in response to a missing peer.

## 6. Linux bridges and typical container network paths

A Linux bridge is a software implementation of link-layer switching. When several interfaces are attached as bridge ports, it learns source MAC addresses and associates them with ports in a forwarding database (FDB). It can forward known unicast frames toward the learned destination and flood suitable unknown/broadcast traffic within the relevant bridge domain subject to filtering and bridge configuration. It does not perform IP routing merely because it forwards Ethernet frames.

```text
Native Linux engine host (namespace H)
+----------------------------------------------------------------+
| physical / VM NIC         IP routing + filtering (if configured) |
|            |                     |                              |
|            +------------------ host network stack                |
|                                  |                              |
|                      br-lab (illustrative gateway .1)           |
|                      /                             \            |
|                  host-veth-A                   host-veth-B      |
+----------------------|-----------------------------|------------+
                       | virtual pair                | virtual pair
                +------|------+               +------|------+
                | eth0 .2     |               | eth0 .3     |
                | lo, routes  |               | lo, routes  |
                | app A       |               | app B       |
                +-------------+               +-------------+
                namespace A                   namespace B
```

This is one common bridge-based Linux container design, not a universal diagram. The bridge's host-side IP may act as a gateway if configured. A bridge may also have no IP address and still forward Ethernet frames. In the diagram, the physical NIC is not a bridge port: routing is a separate step when permitted. A and B on the same bridge subnet can exchange frames through their veth peers and bridge, subject to network isolation and packet-filtering policy. Communication to another subnet requires a route and an appropriate forwarding path. Direct peer traffic does not necessarily traverse a router or undergo NAT.

A bridge FDB maps MAC addresses to bridge ports; an IP neighbor table maps on-link network addresses to link-layer neighbors; an IP route selects a next hop or output interface for a destination prefix. These are distinct data structures. A wrong FDB assumption will not fix a missing route; a route change is not a substitute for verifying a socket bind.

Typical container network modes (awareness only):

| Mode | Meaning in a typical Linux container runtime | Diagnostic implication |
|---|---|---|
| Bridge | Separate stack, veth attachment to a host bridge, runtime policy | Inspect both stacks, bridge path and any publishing rules. |
| Host | Shares host network stack on native Linux | No separate loopback/port namespace for that workload; host port conflict possible. |
| None | Usually independent stack with loopback and no externally attached interface | No general external connectivity; verify actual runtime behavior. |
| Shared container/network namespace | Multiple workloads may use one network context | Loopback communication can work between them; ports share one bind scope. |
| Rootless/user-space network backend | May use a user-space forwarding mechanism rather than the ordinary host bridge arrangement | Check runtime version and network driver; do not assume veth/NAT/host socket layout. |

The kernel is the mechanism; the runtime chooses networking mode, creates or joins namespaces and may provision devices, IP addresses, DNS and filtering. Docker is a concrete example, not a prerequisite for this lesson. Other runtimes and desktop environments differ. Do not create bridges, enable forwarding or attach any physical NIC in the optional experiment.

## 7. Routing, NAT and port publishing

### 7.1 Routing versus filtering versus translation

Routing chooses a path. Forwarding is the act of relaying traffic between interfaces when the host is acting as a router. Filtering permits, rejects or drops traffic according to policy. Network Address Translation (NAT) rewrites selected addressing information; port translation can also rewrite transport ports. These mechanisms may work together but perform different jobs. NAT does not authenticate a client, encrypt a packet or replace a firewall. A private IP address is not a guarantee of privacy or isolation.

In many bridge-based Linux deployments, outbound traffic from a container to an external network traverses the container's gateway, host routing and filtering, and may undergo source NAT or masquerading. The translated connection can use a host address/port; state tracks return traffic so the response can be mapped back to the original connection. Some networks instead use directly routed container addresses, proxy-based forwarding or different mechanisms. IPv6 behavior can differ from IPv4. Do not assume translation is required for every path.

```text
Illustrative outbound connection (not a lab command)

Container 172.20.0.2:49152 -> allowed test destination:443
                   |
              host routing / policy
                   |
         possible source address/port translation
                   |
Host address:translated-port -> destination:443
                   |
         return traffic mapped to original flow
```

### 7.2 Listening versus publishing

A service must bind and listen in its own stack. Publishing a port arranges an additional path from a host address/port to a service endpoint in a container. The implementation may use kernel translation/filtering, a proxy or another driver-specific mechanism. In a typical bridge configuration, a host request directed to a published port may be mapped to the container's private IP and internal port. Merely declaring an exposed port in image metadata does not publish a host port, start a server or prove reachability.

| Layer | Illustrative endpoint | What it controls |
|---|---|---|
| Container listener | `172.20.0.2:8000` or `0.0.0.0:8000` in C | Which local destination addresses the application accepts. |
| Host publication | `127.0.0.1:18000` → C port 8000 | Which host endpoint the mapping is intended to accept and where it forwards. |
| Host and runtime policy | Filtering, routing, forwarding, network mode | Whether traffic can actually travel along the intended path. |
| Application | `/health`, authorization, response body | Whether the expected function succeeds. |

Example of Docker port specification, **read only; do not execute a container deployment for this lesson**:

```text
-p 127.0.0.1:18000:8000/tcp
```

Interpretation: intended host IPv4 loopback address, host port 18000, container port 8000 and TCP protocol. It is not a request to bind the application inside C to C's loopback; the runtime typically forwards toward the container's network-facing address. A loopback-only application in C may therefore be inaccessible through the mapping. Use an appropriately scoped listener inside an authorized lab container when later coursework requires deployment. A host loopback mapping reduces exposure in common configurations, but actual reachability depends on runtime version, routing, direct access to the container address and filtering. Older Docker releases before 28.0.0 had a documented same-L2 reachability issue for localhost-published ports. Check the installed version and test from approved vantage points; never treat the mapping as an unconditional security boundary.

Omitting the host address can publish to all host addresses by default in common Docker bridge configurations. This may include IPv6. Publishing a service such as Jupyter or a model API without authorization can expose it. The earlier private SSH-tunnel approach remains preferable for authorized personal remote access when appropriate. A host-level firewall frontend may not govern container-forwarded traffic in the way you expect: runtime-created packet-filter rules and chain ordering can alter which path is used. Inspect effective ownership and policy; do not flush rules or edit runtime-managed chains manually.

### 7.3 Worked destination tracing (theoretical)

Assume native Linux host H, isolated C with address 172.20.0.2, an authorized mapping H loopback 18000 → C TCP 8000, a working route, and appropriate policy. C's service listens on its network-facing address.

1. A host-local client targets H's `127.0.0.1:18000`.
2. The mapping mechanism selects C's service endpoint at `172.20.0.2:8000`.
3. The request reaches C through the actual runtime path and is eligible for the listener.
4. C returns the application response; the runtime's path returns it to the host client.
5. The host client must validate status and the expected body, not just the TCP connection.

Changing only the container listener to `127.0.0.1:8000` would generally break that usual container-IP forwarding path even though a container-local loopback request succeeds. Changing the host mapping to a wildcard may broaden exposure without fixing the listener. The correct repair depends on an approved exposure requirement. Do not make either change blindly.

## 8. DNS and resolver behavior across namespaces

DNS is not the same mechanism as a network namespace. The namespace determines the network path used to contact a resolver; the resolver configuration and application determine what queries are attempted. `/etc/hosts`, `/etc/resolv.conf`, NSS, application caches and custom DNS clients still matter. A bare network namespace does not automatically provide different filesystem configuration files. A container runtime may mount generated versions of resolver and hosts files. `ip netns exec` may create a mount namespace to apply namespace-specific configuration from `/etc/netns/NAME/` at normal `/etc/` paths. The lab does not create or edit those files.

For Docker Engine, default bridge and user-defined networks can have different DNS behavior; user-defined networks commonly use an embedded DNS service that can resolve container names on an appropriate network and forward external queries. The embedded resolver may use a loopback address specific to its runtime implementation, for example `127.0.0.11`. That does not mean a resolver at `127.0.0.1` on the host is reachable from every isolated stack. Never assume a runtime DNS address is universal. A host stub resolver may be inaccessible from a separate namespace, or a runtime may adapt configuration. Name resolution, route selection, TCP and HTTP must be diagnosed separately.

Use `getent hosts localhost` in the current approved context for local resolver awareness; do not query arbitrary Internet names for this lesson. In the two-namespace lab, use the numeric peer address only. It needs neither a DNS server nor a default route. If a container name fails but a known approved numerical endpoint works, investigate resolver settings and network membership, not a blanket firewall disable. If both fail, check route, link, listener and filtering before deciding that DNS is the root cause.

## 9. Read-only inspection: establish the vantage point first

Perform these steps only in a system you are authorized to inspect. Prefer your dedicated Linux guest or restricted approved lab. Record locally; redact actual namespace identifiers, unrelated routes, host addresses and process names before sharing. Reading network state does not normally change it, but the output may be sensitive. Do not enumerate other users' processes or access the container engine socket without authorization.

```bash
command -v ip
command -v ss
command -v readlink
ip -V
uname -r
readlink /proc/self/ns/net
ip netns list
printf 'named_namespace_list_rc=%s\n' "$?"
ip -br link show dev lo
ip -br addr show dev lo
ip route get 127.0.0.1
```

`readlink /proc/self/ns/net` asks for the namespace reference of the executing readlink process, which normally inherits the shell's networking context. Example only: `net:[4026500123]`. The number is an opaque kernel identifier for correlation while the namespace exists; it is not an IP, port, namespace name or durable fleet ID. It can be reused after object lifetime. `readlink /proc/$$/ns/net` in an ordinary shell asks about that shell PID. Be careful with local shell expansion: placing `$$` in a command interpreted by the outer shell may identify a different process than intended. Use `/proc/self/ns/net` in the selected execution context for simple comparisons.

`ip netns list` reports named namespaces visible through the iproute2 convention. A zero exit status with no lines is a normal possible result. A permission error is not proof of an empty inventory. `ip -br` requests brief output. `show` restricts the operation to observation. `ip route get` requests a kernel lookup, not an actual transmitted probe. `lo` can show operational `UNKNOWN` while working normally; check flags and addresses, not the status word alone.

Optional, only within an authorized owned namespace, inspect your relevant known test port and selected route:

```bash
ss -ltn 'sport = :8080'
ip -6 route get ::1
```

The port is illustrative; replace it with your actual owned test port if using this for a real service. `ss -ltn` shows listening TCP endpoints numerically; a filtered empty result does not establish that nothing is listening in other namespaces. A failed IPv6 lookup may indicate that IPv6 is unavailable or differently configured, not that IPv4 has failed. Do not enable IPv6 or alter any system setting just to match a sample.

| Tool / syntax | Meaning and privilege considerations |
|---|---|
| `ip netns list` | Read named namespace entries; usual ordinary-user inspection, access-dependent. |
| `readlink /proc/self/ns/net` | Observe current network namespace reference. |
| `ip -br addr show` / `ip route show` | Address and route inventory in current stack. |
| `ss -ltn` / `ss -lun` | Local stack TCP listening / UDP listening-unconnected sockets; `-p` visibility varies. |
| `bridge link show` / `bridge fdb show` | Inspect bridge membership and forwarding database in an authorized lab. No output can be normal; use only if a relevant bridge exists and avoid unrelated data. |
| `ip -n NAME -br addr show` | Run an ip operation in a named namespace; selecting it may require administrative permissions even though observation is read-only. |
| `ip netns exec NAME COMMAND ...` | Execute a specified program in a named network context, with mount handling for namespace-specific files. The command itself may be observational or mutating. Requires appropriate privileges. |
| `ip netns pids NAME` | Report visible processes whose primary network namespace matches NAME; not a complete inventory of all references to it. |

Optional container-runtime inspection, only for a learner-owned already-running lab container and authorized engine account: inspect the runtime's network mode and published port list through its supported interface, then compare the container's own `ip`, `ss` or application diagnostic output if those tools are present. Do not mount a Docker socket, join the docker group, start new containers or install privileged debugging images for this awareness lesson. Docker daemon access can confer extensive host privileges. A missing utility in a minimal container is an observability limitation, not a reason to weaken isolation.

## 10. Optional disposable VM laboratory: admission and preparation

This activity is designed for an instructor-owned, disposable native Linux VM (Tier C in the module roadmap). It changes kernel network objects and creates named namespace references. **Do not run on your physical host, primary workstation OS, WSL instance, shared container, production server or a VM accessed only through SSH.** Do not attempt it in the execution environment used to read this file. The instructor must explicitly authorize creation, inspection, execution and deletion of exactly the lab resources. Without admission, use section 15 instead and mark the live gate pending.

| Requirement | Verification before starting |
|---|---|
| Isolation | Isolated disposable VM with working hypervisor console, no bridged real LAN or public port forwards; no unrelated workloads. No external network is needed. |
| Recovery | Snapshot of known-good guest state; verify console and recovery procedure. Record authorized baseline. |
| Privilege | Instructor-approved sudo/root for namespace operations, ordinary account for the HTTP fixture. Kernel network namespace support and relevant privileges must be available. |
| Software | iproute2, GNU timeout, readlink, curl, Python 3 standard library and runuser from util-linux; Bash. Check installed manuals and `command -v`. No package installation in the experiment. |
| Names | Exactly two unique named namespaces and two virtual devices, reserved and confirmed absent before creation. No other users or automation creating these names. |
| Traffic | At most four HTTP requests per run, one at a time, max four seconds/request, no retries, no outside targets; two 60-second service phases. |
| Data | One synthetic 13-byte file, no real tokens, private data or model artifacts; request only the exact file path, not a directory listing. |
| Scope | No default gateway, bridge, NAT, firewall mutation, sysctl changes, physical interface moves, packet capture or load test. |

Creating named namespaces can require `CAP_SYS_ADMIN` and appropriate mount permissions; configuring interfaces/addresses requires `CAP_NET_ADMIN` in the applicable user namespace. Entering a namespace also has capability and ownership requirements. Root UID by itself is not enough on restricted systems. Do not grant extra capabilities, disable security policies or attempt alternate privilege tricks if the environment refuses. Ask the instructor or take the fallback. No privileged change to the real host is part of this lesson.

### 10.1 Reserve and record lab resources

In an ordinary Bash login shell on the admitted VM console, record the exact authorized test account and paths. These variable assignments do not create namespaces. Fixed names below are examples reserved for this exercise; stop if any are already present. Use the same inventoried values in every terminal. An instructor should ensure there are no preexisting per-namespace configuration directories or namespace-name mount points with these names (including dangling symlinks). The example uses an ordinary account with a sudo authorization appropriate to this disposable VM.

```bash
NS_A=m4n33-a
NS_B=m4n33-b
IF_A=m4n33-a0
IF_B=m4n33-b0
IP_A=192.168.56.41
IP_B=192.168.56.42
PORT=18080
LAB_USER=$(id -un)
printf 'user=%s namespaces=%s,%s interfaces=%s,%s\n' \
  "$LAB_USER" "$NS_A" "$NS_B" "$IF_A" "$IF_B"
id -u
ip netns list
ip -br link
ip route show
ip -6 route show
```

Do not continue if `id -u` is 0 for the ordinary learner shell, if names collide, or if you cannot inspect the baseline reliably. Verify the exact names with the instructor, including absence from the named namespace inventory and relevant device/configuration paths. Record the guest's original interface/route inventory privately. Preserve the original namespace reference. A no-output result for `ip netns list` is not a complete proof of system isolation; VM admission is independent.

Create a unique private workspace using the stage convention. `mktemp -d` creates a new directory; if it fails, stop. Do not reuse a prior file or overwrite an existing artifact.

```bash
umask 077
LAB_DIR=$(mktemp -d "$HOME/linux-netns-lab.XXXXXXXX") &&
  cd "$LAB_DIR" && mkdir -m 700 public-demo &&
  printf 'id,value\n1,5\n' > public-demo/artifact.csv
printf 'setup_rc=%s\n' "$?"
wc -c public-demo/artifact.csv
sha256sum public-demo/artifact.csv
```

Expected size: 13 bytes. Verify the directory is new, belongs to the ordinary account, contains only the synthetic file in `public-demo`, has mode 700, and is accessible to the test account. Save the absolute path privately so the service terminal can use the same value. If setup failed, do not proceed. The expected content is independent of the server implementation. The remaining exercises use a standard-library HTTP server solely as a supplied fixture; Python programming is not a prerequisite. It is not a production server and must never be made public.

## 11. Guided optional activity A — create the two namespaces and veth link

**Privileged, state-changing; instructor console only.** Run the following commands one at a time and inspect the status immediately. The instructor must maintain a ledger of objects successfully created by this run. Never run cleanup for an object that existed before your run. If any command fails or yields an unexpected object, stop, retain the ownership ledger, and go to section 16 or recover using the VM snapshot. Do not proceed with a partially configured topology. Do not run an entire code block as a blind script.

```bash
sudo ip netns add "$NS_A"
sudo ip netns add "$NS_B"
```

`add` creates a namespace and names it. Verify each successful addition before creating the next. Do not reuse an existing namespace by the same name. Inspect namespace identities and initial state before enabling the link:

```bash
sudo ip netns exec "$NS_A" readlink /proc/self/ns/net
sudo ip netns exec "$NS_B" readlink /proc/self/ns/net
sudo ip -n "$NS_A" -br link show
sudo ip -n "$NS_B" -br link show
sudo ip netns list
```

Expected: distinct namespace references for A, B and the console's original stack, and normally an initially down loopback device in each new namespace. If the output shows existing interfaces, routes, workloads or other unexplained state, stop. `ip -n NAME` selects a named context for an ip operation. `ip netns exec` starts a program in the selected network namespace; it is not a full container or VM launch.

Create one pair directly into the two owned namespaces. This does not attach either side to the host's original network stack:

```bash
sudo ip link add "$IF_A" netns "$NS_A" type veth peer name "$IF_B" netns "$NS_B"
```

`type veth` specifies virtual Ethernet; `peer name` supplies the other endpoint. Both names and destinations must match the approved ledger. Confirm the installed iproute2 syntax beforehand. If this form is unsupported, stop and use the conceptual exercise; do not improvise by moving existing NICs.

Inspect both endpoints, then assign the planned addresses and enable the four owned interfaces. Each command is privileged and changes only the named test stack; `addr add` does not replace existing addresses. `link set ... up` enables only the specified test interface.

```bash
sudo ip -n "$NS_A" -br link show
sudo ip -n "$NS_B" -br link show
sudo ip -n "$NS_A" addr add "$IP_A/30" dev "$IF_A"
sudo ip -n "$NS_B" addr add "$IP_B/30" dev "$IF_B"
sudo ip -n "$NS_A" link set dev lo up
sudo ip -n "$NS_B" link set dev lo up
sudo ip -n "$NS_A" link set dev "$IF_A" up
sudo ip -n "$NS_B" link set dev "$IF_B" up
```

Do not add a default route or enable forwarding. No interface from the original stack should have been moved or modified. Verify actual state instead of trusting the configuration exit codes:

```bash
sudo ip -n "$NS_A" -br addr show
sudo ip -n "$NS_B" -br addr show
sudo ip -n "$NS_A" route show
sudo ip -n "$NS_B" route show
sudo ip -n "$NS_A" -6 route show
sudo ip -n "$NS_B" -6 route show
sudo ip -n "$NS_A" route get "$IP_B"
sudo ip -n "$NS_B" route get "$IP_A"
sudo ip -n "$NS_A" route get 127.0.0.1
sudo ip -n "$NS_B" route get 127.0.0.1
```

Illustrative abbreviated output, not recorded lab execution:

```text
A: m4n33-a0  UP  192.168.56.41/30
B: m4n33-b0  UP  192.168.56.42/30
A route: 192.168.56.40/30 dev m4n33-a0 proto kernel scope link src 192.168.56.41
B route: 192.168.56.40/30 dev m4n33-b0 proto kernel scope link src 192.168.56.42
```

IPv6 link-local addresses/routes may exist automatically; they do not imply an external route. Check both families: no default route or external attachment is intended. If an unexpected route/interface appears, stop and investigate. Route lookup is a prediction of the kernel's routing decision, not proof of reachability. Do not send probes to confirm the absence of Internet connectivity; inspect the topology and routes instead. Check the original console's namespace, original interfaces and routes against the baseline. Small unrelated ephemeral kernel counters may vary; distinguish those from configuration drift.

## 12. Guided optional activity B — demonstrate independent loopback and peer reachability

### 12.1 Test plan and resource constraints

Use two console terminals. Terminal S runs the bounded HTTP fixture, terminal T performs the authorized tests. Restore the variables from the verified record in both terminals (do not copy unrelated values or guess paths). In T remain the ordinary test account. Namespace entry is privileged, so `sudo ip netns exec ... runuser -u "$LAB_USER" -- ...` drops the application to the approved ordinary account after entry. The instructor must confirm `runuser` behavior and that the account can read the exact fixture path. If the identity or environment does not match, stop rather than running a network service as root. No sudo password or credential is recorded.

Test only these four requests: (1) B local loopback positive, (2) A local loopback negative, (3) A to B private address while B only listens on loopback negative, (4) A to B private address after B binds its private address positive. Each is one bounded HTTP GET against the owned fixture endpoint, not a scan. Do not retry a failed request blindly. The data budget is small; application payload on each successful GET is 13 bytes plus protocol overhead. The test is not a throughput benchmark.

Before starting a listener, inspect its port in each namespace:

```bash
sudo ip netns exec "$NS_A" ss -ltn "sport = :$PORT"
sudo ip netns exec "$NS_B" ss -ltn "sport = :$PORT"
sudo ip netns exec "$NS_B" runuser -u "$LAB_USER" -- id -un
```

Expected: no existing listening TCP socket on that port in either stack; expected ordinary username. If a listener exists, do not terminate it. Stop the exercise and verify ownership and scope. The instructor verifies there are no unexplained namespace processes. For the following server, run from the dedicated console, after confirming `LAB_DIR` is an absolute path to the exact private workspace created above. The service should only serve `public-demo`, never your home directory or current directory as a whole. No real files or credentials.

### 12.2 Phase 1 — B loopback listener only

In terminal S, **privileged namespace selection, ordinary-user fixture**:

```bash
sudo ip netns exec "$NS_B" runuser -u "$LAB_USER" -- \
  timeout -k 2s 60s python3 -m http.server "$PORT" \
  --bind 127.0.0.1 --directory "$LAB_DIR/public-demo"
```

The command runs in the foreground with a 60-second timeout and two-second kill grace. Confirm GNU timeout compatibility and that Python supports `--bind` and `--directory`. Do not background the command or start a second copy. In T, before testing, verify an actual listener in B on the exact address/port, not wildcard:

```bash
sudo ip netns exec "$NS_B" ss -ltn "sport = :$PORT"
```

Only proceed if the server is still running and listening on `127.0.0.1:18080` (actual reserved port). Use the expected artifact content in the ordinary shell's private workspace. The following commands use `-q` as curl's first option to avoid inherited `.curlrc`, `--noproxy '*'` strictly for the authorized isolated synthetic endpoints, `--connect-timeout 2` and `--max-time 4` to bound requests, and no redirects or retries. Do not reuse this proxy bypass option for organizational endpoints.

Request 1 (B local success), in terminal T and in the same private workspace. `mktemp` reserves a unique file owned by the learner; do not reuse the path for any other output. If creation fails, stop. Compare the exact bytes and exact HTTP status independently. Commands after `curl` are for interactive evidence, not a production health-check script.

```bash
BODY_B=$(mktemp "$LAB_DIR/body-b.XXXXXXXX")
# Stop here if mktemp failed or the path is not the owned fresh file.
CODE_B=$(sudo ip netns exec "$NS_B" runuser -u "$LAB_USER" -- \
  curl -q --noproxy '*' --connect-timeout 2 --max-time 4 -sS \
  -o "$BODY_B" -w '%{http_code}' "http://127.0.0.1:$PORT/artifact.csv")
RC_B=$?
printf 'curl_rc=%s http_status=%s\n' "$RC_B" "$CODE_B"
if [[ "$RC_B" == 0 && "$CODE_B" == 200 ]] && \
    cmp -s "$LAB_DIR/public-demo/artifact.csv" "$BODY_B"; then
  printf 'B loopback: expected response verified\n'
else
  printf 'B loopback: unexpected result; stop\n' >&2
fi
```

Expected: curl status 0, HTTP 200 and exact 13-byte match. `cmp -s` returns zero for byte equality. A zero curl status alone is not a valid response assertion. If the check fails, stop and diagnose before performing any negative case.

Request 2 (A loopback negative), with B's listener verified still running and A's matching loopback port verified absent. Do not test the original host's loopback because it could have an unrelated service on that port.

```bash
sudo ip netns exec "$NS_A" ss -ltn "sport = :$PORT"
sudo ip netns exec "$NS_A" runuser -u "$LAB_USER" -- \
  curl -q --noproxy '*' --connect-timeout 2 --max-time 4 -sS \
  -o /dev/null -w 'http=%{http_code}\n' "http://127.0.0.1:$PORT/artifact.csv"
printf 'curl_rc=%s\n' "$?"
```

Expected in the simple lab: connection failure, commonly curl code 7 and HTTP `000`, because A's loopback is not B's. `000` is a curl indication of no obtained HTTP status, not an HTTP response code. A timeout or unexpected HTTP response requires investigation; do not label it as proven isolation. Recheck B's listener and A's context. An error due to sudo, namespace entry or tool availability is not a network result.

Request 3 (A to B private IP, B loopback-only): check B's listener still binds only loopback and A's route selects the veth pair. Then:

```bash
sudo ip netns exec "$NS_A" runuser -u "$LAB_USER" -- \
  curl -q --noproxy '*' --connect-timeout 2 --max-time 4 -sS \
  -o /dev/null -w 'http=%{http_code}\n' "http://$IP_B:$PORT/artifact.csv"
printf 'curl_rc=%s\n' "$?"
```

Expected: no successful HTTP response, typically connection refusal in an otherwise permissive fresh stack. A route exists but B's loopback listener is not a listener for its private IP. The negative test alone does not prove that the bind is the sole cause. Phase 2 supplies the controlled positive comparison. If the server timed out before the negative request, discard that comparison; do not count it as valid evidence. All failed attempts count toward the test budget. Stop S using Ctrl-C or allow its deadline to expire; inspect B's listener and confirm that the exact fixture terminated before Phase 2.

### 12.3 Phase 2 — B private-address listener

**Still only in the admitted isolated two-namespace VM.** Confirm that B's actual assigned address is `IP_B`, no default route or external link has appeared, and the prior server has exited. Start one new fixture explicitly bound to B's private veth address (not wildcard) in S:

```bash
sudo ip netns exec "$NS_B" runuser -u "$LAB_USER" -- \
  timeout -k 2s 60s python3 -m http.server "$PORT" \
  --bind "$IP_B" --directory "$LAB_DIR/public-demo"
```

In T verify B's `ss` output shows exactly the expected private address and test port. Repeat the body assertion for request 4, this time from A and targeting B's veth address:

```bash
sudo ip netns exec "$NS_B" ss -ltn "sport = :$PORT"
BODY_A=$(mktemp "$LAB_DIR/body-a.XXXXXXXX")
# Stop here if mktemp failed or the path is not the owned fresh file.
CODE_A=$(sudo ip netns exec "$NS_A" runuser -u "$LAB_USER" -- \
  curl -q --noproxy '*' --connect-timeout 2 --max-time 4 -sS \
  -o "$BODY_A" -w '%{http_code}' "http://$IP_B:$PORT/artifact.csv")
RC_A=$?
printf 'curl_rc=%s http_status=%s\n' "$RC_A" "$CODE_A"
if [[ "$RC_A" == 0 && "$CODE_A" == 200 ]] && \
    cmp -s "$LAB_DIR/public-demo/artifact.csv" "$BODY_A"; then
  printf 'A to B veth: expected response verified\n'
else
  printf 'A to B veth: unexpected result; stop\n' >&2
fi
```

Observe the neighbor tables without generating additional traffic:

```bash
sudo ip -n "$NS_A" neigh show dev "$IF_A"
sudo ip -n "$NS_B" neigh show dev "$IF_B"
```

A successful exchange may leave neighbor entries mapping the peer's IP to its MAC. Neighbor cache state can change with time; `STALE` need not mean broken, and an absent entry is not by itself proof of a failed request. The earlier exact response check is stronger functional evidence for this specific path. Stop S, confirm the listener is gone and perform cleanup in section 16. No further requests are needed.

## 13. Interpreting expected observations and common failure modes

| Observation | Possible meaning | Safe next step |
|---|---|---|
| A and B have distinct namespace references; both have `lo` | Separate network contexts are present | Compare actual addresses and routes; not proof of full container isolation. |
| `ip netns list` is empty | No named entries visible | Correlate the observing process's namespace reference; do not infer absence of all containers. |
| `ip netns add` or `exec` returns permission denied | Missing capability, mount permission or security-policy restriction | Stop; use admitted VM or fallback. Do not try `--privileged`. |
| veth link down or missing | Setup incomplete, peer state or wrong namespace | Inspect both owned endpoints and ledger. Do not touch physical or host interfaces. |
| Route get succeeds, TCP fails | Listener missing/wrong bind, policy, neighbor/link or another failure | Check socket and address in destination context; compare positive control. |
| B local works but A loopback fails | Expected loopback separation if all preconditions hold | Confirm both stacks and B still listening. |
| B local works but A private-IP fails | Wrong bind, peer route/link/filter or service failure | Compare the same owned listener bound to the private address under approved lab conditions. |
| HTTP 200 but wrong bytes | Application content mismatch or wrong endpoint | Reject as failed functional validation. Do not call it healthy. |
| Published host port is absent from `ss` | Kernel-based forwarding may not have a user-space listening socket in host stack; or no mapping exists | Check actual runtime configuration, policy and authorized client test; `ss` alone cannot prove publication. |
| Host resolves a name, container does not | Different resolver configuration, network mode, DNS path or app resolver | Review specific config and authorized resolution path; no global DNS edits. |
| Host tcpdump does not show container loopback | Wrong capture vantage point | Reason about interface and namespace; no packet capture is required here. |

A refused TCP connection can occur because no socket matches the destination or due to an explicit reject. A timeout can reflect many possible causes. A missing route, denied namespace entry and wrong HTTP body are different failure layers. Record the actual command exit status and message, test context, intended destination and competing hypotheses. Only claim a cause after evidence distinguishes it from alternatives. No blanket security changes, firewall flushing, service restarts or broad address probing.

## 14. Visibility, portability and engineering trade-offs

- On native Linux, a process's network stack is selected by its namespace; the runtime may add a bridge, filtering or user-space forwarding. Kernel configuration, iproute2 version, capabilities, SELinux/AppArmor, system policy and user namespace ownership can restrict behavior.
- In a VM, the guest has its own kernel and virtual NICs; the hypervisor's network configuration is separate. A host-only virtual network can still include the physical host. Verify isolation, not just private IPs.
- WSL2 and Docker Desktop may introduce a Linux VM, NAT, mirrored networking, port-forwarding components or desktop/host security controls. Host, guest and container loopback are not safely interchangeable assumptions. Use a disposable native Linux guest for privileged namespace exercises. Do not modify WSL networking.
- Rootless container networking can have different interface, DNS and port-publishing implementations; an absent host bridge is not proof of no networking. Minimal images may omit iproute2, curl or a shell. Do not install unknown tools or mount the host engine socket to debug.
- Namespaces make port reuse and scoped configuration possible, but they add diagnostic contexts and runtime management complexity. A bridge can simplify same-host interconnection; it also creates a shared segment whose access must be governed. Host networking may remove a layer of forwarding but shares exposure and port conflicts. Port publishing is useful for controlled access, but adds another policy and lifecycle surface.
- Network separation alone does not reserve network bandwidth, CPU, memory or GPU resources. Benchmark paths under matched conditions as in lessons 31–32; namespace and VM placement affect interpretation. Do not extrapolate a veth microbenchmark to a production network.

Engineering applications:

| Discipline | Typical foundational use |
|---|---|
| Software/backend | Identify why a local API succeeds within its container but fails from the host; validate bind, mapping and response. |
| Data engineering | Diagnose connection paths between pipeline workers and a private data service without exposing storage endpoints. |
| DevOps/SRE/platform | Collect scoped inventories, prevent accidental publication and route incident evidence to the owner of the relevant layer. |
| ML/MLOps | Keep training and inference development services private, verify artifact/service paths and avoid conflating network issues with model or application failures. |
| Generative AI/agent engineering | Separate tool/API endpoints, reason about allowed service communication and preserve authentication independently of network placement. |
| AI infrastructure | Interpret namespace-specific TCP metrics and endpoint resource effects before capacity testing; later coursework covers orchestration and production network architecture. |

## 15. Guided fallback — synthetic evidence and reasoning

Use this section when privilege, suitable VM, runtime, or tooling is missing. These observations are invented solely to teach the diagnostic method. They are not measured output and do not demonstrate live namespace configuration.

```text
Context H: net:[10001], no lab listener examined
Context A: net:[10002], lo up, veth-a 192.168.56.41/30
Context B: net:[10003], lo up, veth-b 192.168.56.42/30
A routes: connected 192.168.56.40/30 via veth-a; no default
B routes: connected 192.168.56.40/30 via veth-b; no default
B phase 1 socket: 127.0.0.1:18080 LISTEN
A phase 1 socket: none on test port
B -> B localhost: HTTP 200, expected body
A -> A localhost: connection refused
A -> B private IP: connection refused
B phase 2 socket: 192.168.56.42:18080 LISTEN
A -> B private IP: HTTP 200, expected body
```

Guided interpretation: B's first successful result confirms the fixture in B's local context. A's loopback request cannot target B's listener. The connected route means A knows an output path to B's private address, but the first B socket is not bound to that destination. The matched positive comparison after rebinding supports the listener-scope explanation under the stated assumptions. The evidence does not demonstrate external isolation, actual packet-filter rules, all protocols, IPv6 connectivity or complete application security. No production claim follows from these hypothetical results.

On paper, draw the separate stacks, label both endpoint addresses and explain why no default gateway is required. Then draw the separate conceptual bridge design in section 6 and trace a host-published connection using section 7. Identify which steps are configuration, which are observation, which are active tests and which are cleanup. Record the live competency as pending. Use your read-only current-stack inventory from section 9, where authorized, as actual evidence of only that limited skill.

## 16. Safe cleanup, rollback and recovery

Only the instructor may perform the following state-changing cleanup on the admitted disposable VM. Do not delete anything unless the ownership ledger proves it was created by the current run. If only A was created, clean up only A; if B creation failed, never delete a preexisting B. Do not use `ip -all netns delete`, broad process-killing pipelines, `killall`, global resets or firewall changes. Do not delete `/run/netns` files manually. A snapshot is the recovery method if ownership is unclear or mount/namespace references prevent normal cleanup.

1. Stop the fixture using its dedicated foreground terminal or allow its bounded timeout. Check termination and status. No server should be left running in A or B. Do not kill an arbitrary PID based on port alone.
2. Inspect both owned namespaces, if present. Check the exact listener port and visible primary-namespace processes. If there is an unexpected process or an owned process still running, identify it, verify its ownership, and stop only that process via its approved terminal or management procedure. `ip netns pids` does not enumerate all references; an empty result does not prove there are no retained descriptors or mounts.

```bash
sudo ip netns exec "$NS_A" ss -ltn "sport = :$PORT"
sudo ip netns exec "$NS_B" ss -ltn "sport = :$PORT"
sudo ip netns pids "$NS_A"
sudo ip netns pids "$NS_B"
```

3. If both endpoints exist and the ledger confirms the pair belongs to this run, delete one endpoint from A; deleting a veth endpoint destroys the pair. If pair creation failed, omit the pair-deletion command rather than guessing. Confirm both ends are absent. This action destroys the test link and interrupts any traffic through it; only perform it after the workload is stopped.

```bash
sudo ip -n "$NS_A" link delete dev "$IF_A"
sudo ip -n "$NS_A" -br link show
sudo ip -n "$NS_B" -br link show
```

4. Delete only successfully created named namespaces, one at a time, after verification. The following two commands apply only when both were created by this run. Removing the name does not itself guarantee that all references are gone. Verify the command results; if deletion fails, stop and recover rather than using force.

```bash
sudo ip netns delete "$NS_A"
sudo ip netns delete "$NS_B"
ip netns list
readlink /proc/self/ns/net
ip -br link
ip route show
ip -6 route show
```

5. Compare the original stack with the baseline: same namespace reference, original device names/states and addresses, expected routes, no owned lab veth devices or named namespaces, no owned service processes. Verify the hypervisor console still works. If unexpected drift or retained resources remain, mark cleanup incomplete and restore the known-good snapshot through the console or escalate to the instructor. Do not declare cleanup from a zero exit code alone.
6. Preserve only the small, sanitized evidence record. Remove the exact disposable synthetic response files and workspace using the previously learned safe file-deletion procedure after reviewing paths and ownership, or keep the private workspace until assessment and delete it then. Never publish raw system inventory or credentials. If snapshot rollback discards evidence, record that fact in the assessment. No firewall, host interface, DNS, host routes or container engine configuration was intended to change.

## 17. Independent practice (attempt before requesting solutions)

Complete these without copying the guided conclusions. Draw diagrams and justify every answer. Practical variants require the same admission, new reserved names, verified cleanup and identical caps. If unavailable, clearly mark them conceptual. Do not create bridges, NAT or containers merely to answer a question.

1. Explain the difference between a network namespace, a VM and a cgroup. Give two resources a network namespace separates and two that it does not independently isolate.
2. Draw a host and two independent containers, each with a TCP service on port 8080. Explain which requests go to which stack if all three use their own loopback addresses.
3. In a hypothetical lab using `192.168.56.48/30`, calculate the mask, network, broadcast and usable addresses. Draw a veth pair and predict the connected routes. Do not assign this subnet to your real network.
4. `ip netns list` returns zero with empty output. Another owned process appears to have a different namespace reference. Explain how both can be true and what evidence you still need.
5. Given a link pair with one endpoint down, explain what to inspect before attempting any remediation. Identify which actions are observational and which change state.
6. Compare a bridge FDB entry, an IP neighbor entry and an IP route. Describe the function of each for two peers on a bridge and for a destination on a different subnet.
7. An application inside C binds `127.0.0.1:9000`. A host mapping is configured to target C's network-facing IP and port 9000. Design a diagnostic sequence and explain the role of authentication even after the path works.
8. A host has no TCP listening socket shown by `ss` for a purported published port. List two alternative explanations and the evidence needed to distinguish them. Do not inspect an unauthorized runtime.
9. Host name resolution works while a container's application cannot resolve an approved internal service name. Write a hypothesis matrix covering network membership, resolver settings and route reachability. Do not edit global DNS or test public names.
10. Identify why publishing a port on host loopback cannot substitute for an exposure review. Include runtime version, address family, direct routing and policy in your reasoning.
11. Design a fresh two-namespace lab using the computed subnet from question 3, including authorization, names, exact interface ownership, expected positive/negative comparisons, test caps and rollback. If the instructor approves, repeat the minimal experiment independently and collect actual evidence. Do not run it otherwise.
12. A namespace name has been deleted but a previously owned process still appears to use its namespace. Explain the lifecycle problem, how you would verify owned process termination and when snapshot recovery is appropriate. Avoid bulk kill commands.

## 18. Evidence record and mastery gate

Maintain a private record for each attempt. Evidence types are distinct: documented behavior, theoretical calculation, illustrative output, simulated observation, actual command observation, actual synthetic service response and independently verified live connectivity. A real execution of a synthetic fixture is actual evidence of that fixture, not of production AI performance. An unavailable tool is a blocker, not a failed learning outcome by itself.

```text
UTC timestamp / learner / authorized environment and owner:
Distribution, kernel, iproute2, curl and Python versions (where applicable):
Approved scope, console recovery, snapshot and ordinary test account:
Original namespace and sanitized interface/address/route baseline:
Planned namespace names, veth endpoint names, address family, subnet and port:
Actual namespace identities (redacted) and owned-object creation ledger:
Exact commands and exit statuses (redacted); evidence kind for each:
Actual interface states, addresses, routes and selected output devices:
Listener address and namespace before each request / fixture readiness:
Expected vs actual HTTP code, curl status and independent byte comparison:
Negative cases / positive control / competing hypotheses / limitations:
Test count and deadlines; stop conditions; owned process termination:
Pair and named-reference removal; baseline restoration and recovery outcome:
Conceptual gate / read-only gate / optional live competency: pass or pending:
```

Proposed lesson acceptance gate (not a numerical grading rule from the roadmap):

- Explain namespace-scoped resources, independent loopback and port reuse without notes, and distinguish network separation from full security isolation and cgroup limits.
- Trace veth, bridge, route, NAT and port-publishing paths and explain DNS variability. Predict the behavior of a loopback-only service versus a private-interface service and distinguish connection from application health.
- Independently calculate the two-host /30 example, interpret an empty named list, and record an authorized read-only namespace reference and interface observation with correct limitations.
- For live optional competence, only in an admitted VM, demonstrate two distinct named contexts, both owned veth endpoints, expected addresses and connected routes, bounded positive and negative cases with exact body validation, and complete cleanup. Explain deviations rather than manipulating unrelated security controls. If no admitted VM is available, record this live gate as pending and complete the synthetic reasoning variant. Do not claim practical namespace creation or cleanup mastery from a paper exercise.
- Identify at least two competing causes for a connectivity failure, choose safe corroborating checks, independently solve the practice questions, and explain when to stop/escalate. Unsafe privileged operations or unauthorized exposure fail the safety gate irrespective of technical success.

## 19. Next learning steps

This completes the topic sequence in `SC07-Network-Capture-Performance-and-Container-Networking/`. Integrate namespace vantage point with [30 — authorized tcpdump capture](30-network-capture-with-tcpdump-on-authorized-lab-interfaces.md), [31 — retransmissions and network performance](31-tcp-retransmissions-latency-throughput-and-packet-loss.md) and [32 — bounded iperf3 testing](32-iperf3-bandwidth-testing-on-authorized-lab-hosts.md). Reuse the scope and evidence model in [Lab 08 — controlled network latency and packet capture](../Labs/08-controlled-network-latency-and-packet-capture-lab.md) and [Project 03 — AI API connectivity and remote service diagnostics runbook](../Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md).

Next study [34 — API endpoint health checks with curl and jq](../SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md). These downstream files may not yet exist. The next Linux performance-monitoring module extends evidence-based troubleshooting; later DevOps and platform engineering modules own production container networking and orchestration. Do not begin those advanced topics before the relevant prerequisite gates.

**Core takeaway:** Always identify the observing network namespace before interpreting an address, route, socket, capture or service response. Namespace isolation, virtual connectivity, publishing, filtering and application health are separate concerns. Verify the intended path with bounded authorized tests and preserve the original system.
