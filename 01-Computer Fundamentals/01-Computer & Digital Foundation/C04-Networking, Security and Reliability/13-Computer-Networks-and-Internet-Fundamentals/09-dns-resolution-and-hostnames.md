# 09 — DNS Resolution and Hostnames

| Curriculum level | Original location |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `13-Computer-Networks-and-Internet-Fundamentals/` |
| File | `09-dns-resolution-and-hostnames.md` |

**Learning level:** Beginner to integrated foundational understanding.

**Central question:** How does an application turn a human-readable service name into information it can use to contact a service, and how can we distinguish a name-resolution failure from a connection or application failure?

**Study method:** Predict → draw → calculate → interpret → explain → verify. Record your work in entry L09 of `learning-notes.md`. All diagrams, addresses, DNS records, times and diagnostic transcripts in this lesson are synthetic (S), not captured network traffic. The optional public exercise is limited to an authorized ordinary lookup of `example.com` using the already configured resolver. Do not query the illustrative `.example` names or contact documentation IP addresses. Do not install tools, edit network settings, flush caches, change resolvers, bypass organizational policy, or probe other hosts.

## 1. Learning objectives and prerequisite readiness

By completion you should independently be able to:

- Explain why names and IP addresses solve different problems, and distinguish a hostname, domain name, FQDN and URL.
- Read a domain name as a hierarchy of labels, identify its root and top-level domain, and distinguish a domain from a DNS zone.
- Distinguish the application, system name-resolution mechanism, stub resolver, recursive resolver and authoritative name server.
- Draw a conceptual cold-cache lookup with root and TLD referrals, and a cache-hit lookup without unnecessary upstream queries.
- Interpret A, AAAA and CNAME records, multiple addresses and independent record-set TTLs.
- Calculate cache lifetimes from stated assumptions and explain why changing DNS is not an instantaneous global operation.
- Distinguish NXDOMAIN, NOERROR with no requested data, SERVFAIL, REFUSED and timeout.
- Explain why DNS works over both UDP and TCP, and recognize encrypted DNS transports without configuring them.
- Distinguish direct DNS queries from application hostname lookup and distinguish resolution from connection, TLS and HTTP success.
- Perform and document a bounded authorized lookup or complete the supplied paper alternative without fabricating evidence.

### 1.1 Readiness check

| Prior learning | What you need now |
|---|---|
| Module 02 — Number Systems and Digital Data Representation | Bytes, decimal values, seconds and time arithmetic. |
| Lessons 01–04 | Client/server roles, local links, routers, protocol layers and encapsulation. |
| Lesson 05 | IPv4 and IPv6 address notation and prefixes. |
| Lesson 06 | Loopback, localhost and special-purpose addresses. |
| Lesson 07 | Route selection, gateway and next-hop communication. |
| Lesson 08 | DHCP can supply resolver configuration as well as an address and other settings. |

Try these before continuing: (1) identify the difference between a MAC and an IP address; (2) explain what a default gateway does; (3) explain why an IP address alone does not guarantee a service is listening; (4) name the separate purposes of the router and DNS options in a DHCP lease. Expected answers: link-local delivery identifier vs network-layer address; next hop for destinations selected by the default route; the service needs a usable path and a responding endpoint; the router option helps forwarding while the DNS option identifies a resolver. Revisit the relevant earlier lesson if these are unclear.

**Scope:** This lesson explains name resolution and observation, not DNS server deployment, domain purchase, zone editing, DNSSEC validation internals, DNS tunneling, resolver changes or packet capture. TCP, sockets, HTTP and TLS are previewed only to locate the boundaries; lessons 10–13 develop those mechanisms.

## 2. Why DNS exists

### 2.1 Names versus addresses

Imagine a service that returns a prediction from an AI model. Its client needs a usable network destination. A human-friendly name such as `api.example` is easy to remember, but IP forwarding uses IP addresses, not human-readable service names.

If every client hardcoded a particular IP address, moving the service to another server could require changing every client. A name allows the service operator to change the associated address information without necessarily changing the name that clients use. This is indirection: a stable reference points to information that can change independently.

The **Domain Name System (DNS)** is a distributed, hierarchical naming system that stores and retrieves typed information associated with domain names. Translating a name to address records is one major use, but DNS can also hold delegation information, aliases, mail-routing information and other data. It is not simply a single global table of website IP addresses.

```text
Application's configured service name
                |
                v
       Name-resolution mechanism
                |
                v
      Candidate IP address(es)
                |
                v
     Connection / protocol exchange
                |
                v
       Application result or error
```

An application may get addresses from local configuration, its own cache, the operating system, or DNS. DNS is a major mechanism, but not the only way a system maps names to addresses.

### 2.2 Three different identifiers

| Identifier | Example (synthetic) | Role |
|---|---|---|
| Hostname | `api.example` | A name used to identify a host or service for name resolution. |
| IP address | `192.0.2.20` | Network-layer destination information used for routing. |
| Port | `443` | A transport endpoint identifier within the relevant transport protocol. |

One hostname may be associated with multiple IP addresses. One IP address may serve many names. A name is not proof of a particular physical machine, and a name can identify a load balancer or a shared service rather than an individual server.

An application still needs to know which protocol and port to use. Ordinary A and AAAA records do not contain a port number, URL path, HTTP status, credentials or model identifier.

### 2.3 Why DNS matters to engineers

- Backend clients use names to locate services without hardcoding changing infrastructure addresses.
- Cloud services can map stable names to load-balancing infrastructure or private endpoints.
- Data pipelines and model-training workers rely on correct resolution to locate storage and service endpoints.
- TLS identity checking commonly uses the expected service hostname, not just an IP address.
- A DNS outage can affect many unrelated applications simultaneously, so it is a shared dependency worth measuring separately.

DNS does not itself authenticate an API user, allocate IP addresses to interfaces, forward application packets or guarantee application correctness. DHCP, routing, transport and application logic perform different jobs.

## 3. Hostnames, FQDNs and the DNS hierarchy

### 3.1 Labels and fully qualified names

A domain name is composed of labels separated by dots in its familiar textual representation. The root of the global DNS hierarchy is represented by a final dot. For example, `api.example.com.` is an absolute, fully qualified domain name (FQDN).

```text
                    .  (root)
                    |
                   com (top-level domain / TLD)
                    |
                 example
                    |
                   api

Absolute name: api.example.com.
Read from right to left for the hierarchy.
```

`api.example.com` without the final dot is commonly written and interpreted as the complete name in application contexts. Resolver search rules can nevertheless affect interpretation of names lacking a final dot. A single label such as `api` may be expanded using an organization's configured search suffix. Do not assume two environments interpret it identically. A trailing dot is useful in a DNS query to explicitly specify an absolute name; do not mechanically append it to application URLs or change existing configuration.

Domain names are broader than hostnames: a DNS domain can represent a branch of the hierarchy or own non-host records. Conventional Internet host labels use letters, digits and hyphens with restrictions on their placement; DNS also supports names used for other purposes that do not follow the same hostname conventions. ASCII letter case is not significant in DNS name comparison. Internationalized names have additional representation rules that are outside this lesson.

A traditional analogy is a postal directory: a city narrows the search to streets, and a street to buildings. This helps explain hierarchy, but DNS labels are not a physical route. Two neighboring names may resolve to servers on different continents.

### 3.2 Hostname versus URL

Consider the illustrative URL (do not open it):

```text
https://api.example.com:443/v1/predict?format=json
|-----| |-------------| |-| |---------| |---------|
 scheme    hostname    port    path        query
```

The hostname is `api.example.com`. HTTPS is the scheme, `443` the explicit port, `/v1/predict` the path and `format=json` the query component. Address resolution normally concerns the hostname; DNS is not sent the entire URL as the lookup name. A proxy can instead resolve a destination on behalf of the application.

**Worked example:** Given `https://models.example.com/v2/health`, the hostname is `models.example.com`; the path is `/v2/health`. There is no explicit port. HTTPS normally implies port 443 unless other applicable configuration or protocol mechanisms determine the connection. DNS does not evaluate `/v2/health`.

### 3.3 Domains, zones and delegation

A domain is a portion of the name hierarchy under a name. A DNS zone is an administratively served portion of that hierarchy. A parent zone may delegate a child portion to another set of authoritative name servers, so a domain and a zone need not cover exactly the same set of names.

A parent usually supplies delegation through NS records identifying the child zone's authoritative servers. Address information for a server may be supplied as glue when appropriate to make the delegation usable. Detailed glue and delegation algorithms are deferred.

```text
Root zone .
   | delegation for com.
   v
com. zone
   | delegation for example.com.
   v
example.com. zone
   | example records for api.example.com.
   | or a further delegation for a child zone
```

A parent need not store every record in every child. This distribution permits independent administration and reduces the need for a universal centrally updated database. A registrar is not automatically the authoritative DNS server; registration and DNS hosting are different roles, even if supplied by the same company.

Root name servers are authoritative for the root zone, and TLD name servers for their TLD zones. They normally help the resolver find the next responsible authority for a descendant name rather than supplying the final host address. There are multiple server identities and many deployed instances; the drawing represents logical roles, not counts of machines or a mandatory physical path.

## 4. The participants in name resolution

| Component | Responsibility | What it does not imply |
|---|---|---|
| Application | Requests an address or uses existing connection/address information. | It must always contact DNS directly. |
| System name-resolution facility | Applies configured sources and resolution rules; returns results to the application. | It uses only unicast DNS. |
| Stub resolver | Typically asks a recursive resolver to perform DNS resolution on its behalf. | It independently walks the entire DNS hierarchy. |
| Recursive resolver | Answers from available cache or obtains information from upstream/authoritative DNS servers. | It owns the zone's original data. |
| Forwarder | Passes queries to another resolver according to policy. | It always performs full iteration itself. |
| Authoritative server | Serves DNS information for a zone for which it has authority. | It resolves arbitrary external names for clients. |

A process can perform more than one role, and caches may exist in multiple components. These are conceptual functions, not a requirement to deploy six separate computers. The recursive resolver may run on the same machine, on a router, on an organization's infrastructure or on a permitted external service. A router forwarding packets is not thereby a DNS server, but a consumer router can also run a forwarding resolver.

### 4.1 From application to resolver

```text
App requests resolution of api.example.com
     |
     v
OS resolution facility / app-specific resolver
     |-- local source or cached answer available? --> return address(es)
     |
     | no suitable answer; DNS needed
     v
Stub / local forwarding service
     |
     v
Configured recursive resolver (or approved forwarder)
     |
     v
Cache / upstream resolution
```

The OS may consult a hosts file, local hostname mechanisms, DNS and other configured sources in an order determined by its platform and policy. A browser or runtime may have a separate cache or secure DNS implementation. An application may reuse an existing connection instead of performing a fresh lookup. Do not assume every URL fetch generates a new DNS packet.

The address of a resolver can be provided by DHCP, IPv6 configuration, manual policy or VPN configuration. This is the relationship to lesson 08: a DNS server option tells the client where to ask; it does not give the address of each service. The resolver itself must be reachable through an appropriate path, unless it is local.

### 4.2 Recursion versus iteration

A recursive request asks the receiving resolver to obtain a final answer or an error on the requester's behalf. A typical iterative exchange instead yields an available answer or a referral that guides the querying resolver toward another authority. A full recursive resolver can perform iterative queries as part of satisfying a recursive client request.

Do not confuse **recursive service to the client** with **iterative upstream resolution by the resolver**. A resolver may forward to another recursive service rather than directly contacting root/TLD servers. Authoritative servers need not offer recursive resolution.

## 5. Worked lookup — from a cold cache to an answer

### 5.1 Synthetic setup

Use `api.example.com.` as a conceptual name in an imagined teaching DNS hierarchy. No real record for that name is asserted. Assume the application needs an IPv4 address, has no cached answer, the recursive resolver has usable root-server information but no relevant cached delegation or answer, there is no forwarding resolver, and all necessary DNS communications succeed. The addresses and responses below are invented solely for reasoning.

```text
Client       Recursive resolver      Root       com TLD       example.com authority
  |                  |                 |             |                   |
  | A api...?        |                 |             |                   |
  |----------------->|                 |             |                   |
  |                  | query/referral  |             |                   |
  |                  |---------------->|             |                   |
  |                  |<----------------| com NS      |                   |
  |                  | query/referral                |                   |
  |                  |------------------------------>|                   |
  |                  |<------------------------------| example.com NS    |
  |                  | query A api.example.com.                          |
  |                  |--------------------------------------------------->|
  |                  |<---------------------------------------------------|
  |                  | A 192.0.2.20; TTL 300 s                           |
  |<-----------------| answer; cache relevant data                        |
```

Step by step:

1. The application asks for an address. The system/stub requests the A record from the configured resolver in this example.
2. The resolver checks its cache. Assume no applicable answer exists.
3. With known root-server information, it asks a root authority and obtains information about the relevant TLD delegation.
4. It contacts a TLD authority and obtains the delegation for the child zone.
5. It contacts an authority for that zone and receives the requested A record in this simplified example.
6. It retains cacheable information subject to relevant TTLs and returns the result to the client.
7. The application can now attempt a connection using a candidate address. It has not yet contacted the application's service just because the DNS response arrived.

This is a deliberately simplified cold lookup. Modern resolvers may use QNAME minimization (request only as much of the name as needed at each delegation step), cached NS and glue records, parallel work, retries, further delegations or alias resolution. The drawing does not claim the same full query name is sent to every server, a fixed number of packets is exchanged, or a specific number of servers is contacted.

### 5.2 Cache-hit path

At a later moment a second client asks the same resolver for the same name and type, within a usable cache lifetime and in the same applicable DNS view.

```text
Client B --> recursive resolver --> applicable cached A record
Client B <-- recursive resolver <-- answer with remaining TTL

No upstream root/TLD/authoritative request is required
for this simplified cache hit.
```

A cache hit may also happen earlier in the application or OS. If the answer expires, the resolver might still have cached delegation data and query only the responsible authority rather than start from the root again. Therefore a cache miss does not necessarily require a complete hierarchy walk.

### 5.3 Verify the mechanism

Cover the diagram and redraw the roles. For each arrow ask whether it carries a request, a referral or an answer. Then draw the next arrow after DNS finishes: a service connection attempt. The root server is not an application-traffic relay; DNS lookup traffic and service traffic can follow entirely different paths.

## 6. Resource records — A, AAAA and CNAME

### 6.1 Structure and meaning

A DNS resource record (RR) associates typed data with an owner name. In common human-readable presentations, fields include owner, TTL, class, type and record data. An RRset groups records with the same owner, class and type. `IN` denotes the Internet class in the examples.

The following is a **synthetic teaching dataset**; it is not a live DNS result or a configuration to install.

```text
; Owner             TTL    Class Type   Data
api.example.        120    IN    CNAME  service.example.
service.example.    300    IN    A      192.0.2.20
service.example.    300    IN    A      192.0.2.21
service.example.    180    IN    AAAA   2001:db8:1::20
```

| Type | Record data | Typical purpose |
|---|---|---|
| A | IPv4 address (32 bits) | Locate IPv4 candidates for a name. |
| AAAA | IPv6 address (128 bits) | Locate IPv6 candidates for a name. |
| CNAME | Another domain name | Express that the owner name is an alias. |
| NS | Domain name of a name server | Identify authoritative servers for a zone/delegation. |
| SOA | Zone administrative information, including timing fields | Support zone administration and negative caching. |

A and AAAA are not different DNS transport protocols: an A query can travel over IPv6 and an AAAA query over IPv4. The requested address family and the network used to ask the DNS server are independent.

### 6.2 Alias resolution

The roadmap's example is represented by the first and second lines:

```text
api.example. -- CNAME --> service.example. -- A --> 192.0.2.20
                                           |-- A --> 192.0.2.21
                                           +-- AAAA --> 2001:db8:1::20
```

For an A query, the resolver follows the alias to obtain A data for the target, using cached records or additional queries as appropriate. A response may include both the CNAME and the target A records, or additional resolution may be necessary. The result for an AAAA query is independently typed. A CNAME alone is not a network destination address.

In ordinary DNS data, a CNAME owner cannot simultaneously hold ordinary A/AAAA data at the same name; DNSSEC-related metadata has special rules. An alias chain may cross zone boundaries. Broken or circular aliases can prevent a useful answer. The lesson does not ask you to create or repair one.

A CNAME is **not an HTTP redirect**. It does not instruct the browser to replace the URL path or change the application's expected hostname. For example, the client that requested `api.example` generally still uses `api.example` for application identity purposes, even if DNS found the address through `service.example`. Actual TLS and HTTP semantics are developed in lessons 12–13.

### 6.3 Multiple records and service placement

The two synthetic A records above are members of one A RRset. The client can receive multiple candidate addresses; its networking library or application determines how to select or attempt them. A record order does not universally guarantee a particular first choice. An address can identify a load balancer or proxy, not the ultimate worker.

Multiple A/AAAA records can assist distribution or failover designs, but DNS is not automatically a health-aware load balancer. Clients cache addresses, reuse connections and differ in selection behavior. An unreachable candidate or unhealthy service can still have a valid record. Never infer service health, ownership or number of backend machines from the number of DNS answers alone.

## 7. Caching, TTL and endpoint changes

### 7.1 What TTL means

DNS TTL (time to live) is a lifetime expressed in seconds for caching a record or RRset. It tells a caching resolver how long ordinary cached data may be used before it needs refreshing. It is not an IP TTL hop counter (lesson 07), nor a DHCP lease duration (lesson 08), nor an HTTP request timeout.

For a simplified cache without early eviction, refresh, local overrides or stale-answer policy:

```text
expiry time = cache insertion time + initial TTL
remaining TTL = max(0, initial TTL - elapsed seconds)
```

A resolver can discard data early; some implementations prefetch or use standardized stale-answer behavior during failures. Applications may also cache results according to their own policies. Treat the formula as the ordinary cache-aging model under its explicit assumptions, not a guarantee of every implementation's behavior.

### 7.2 Worked example 1 — remaining TTL

An A RRset is cached at 10:00:00 with TTL 300 seconds.

- 300 seconds / 60 = 5 minutes.
- Ordinary expiration is 10:05:00.
- At 10:02:10, elapsed time is 2 × 60 + 10 = 130 seconds.
- Remaining TTL = 300 − 130 = 170 seconds (2 minutes 50 seconds).

At 10:05:00 the ordinary cached answer is expired. The resolver may refresh it to obtain current information; a request need not happen exactly at expiry. DNS TTL zero means no normal reuse of the record beyond the transaction, not that the address is invalid or the service is down.

### 7.3 Worked example 2 — independent lifetimes

Suppose the CNAME in section 6 and the target A RRset were both cached at 09:00:00. The CNAME TTL is 120 seconds and A TTL is 300 seconds. At 09:01:30 (90 seconds later):

| RRset | Original TTL | Remaining TTL | Ordinary expiry |
|---|---:|---:|---|
| CNAME | 120 s | 30 s | 09:02:00 |
| Target A | 300 s | 210 s | 09:05:00 |

At 09:03:00 the CNAME has expired, while the target A RRset has 120 seconds left. The resolver needs valid alias information before relying on that chain. If the refreshed alias still points to the same target, the existing unexpired target data may be useful. If the alias changes, the old target's cached A records do not establish the new mapping.

### 7.4 Worked example 3 — address migration

At 12:00 a resolver caches an A RRset pointing to a former service address, TTL 600 s. At 12:04 the authority changes the record to a new address. At 12:06 the earlier resolver can ordinarily still serve the old record with 240 s remaining, because 600 − 360 = 240. A different resolver with no cached data may obtain the new address at 12:06. The old cached entry expires at 12:10 under these assumptions.

```text
12:00 cache old value (600 s)
12:04 authoritative value changes
12:06 resolver A may return old value (240 s remaining)
      resolver B may obtain new value
12:10 ordinary old-cache expiry for resolver A
```

Lowering an authoritative TTL does not retroactively shorten every already cached TTL. A migration may require planning before the change, maintaining the old service during transition, and accounting for application caches and long-lived connections. Do not promise global completion at one exact time. This is design awareness, not an instruction to edit production DNS.

### 7.5 Engineering trade-offs

| Choice | Benefit | Limitation |
|---|---|---|
| Longer TTL | Fewer repeated upstream queries; cache can reduce lookup latency. | Old information can remain usable for longer during changes. |
| Shorter TTL | Ordinary caches can refresh changes sooner. | More frequent lookups and dependency on DNS availability. |
| Multiple candidate addresses | Can support distribution and alternative destinations. | Does not ensure healthy endpoints or uniform client behavior. |
| Cached negative responses | Reduce repeated futile queries and upstream load. | A newly created record may not be seen immediately in every cache. |

Negative caching is not the same as a positive address cache. NXDOMAIN and no-data responses can be cached under negative-caching rules, and resolution failures can also be cached according to applicable standards and implementation policy. A cached failure does not mean a host is permanently nonexistent.

### 7.6 Worked example 4 — lookup work, not measured latency

In a hypothetical workload, 1000 identical eligible lookups arrive at one resolver, 920 are answered from cache and 80 require upstream work. Cache-hit fraction = 920 / 1000 = 0.92 = 92%. Miss fraction = 80 / 1000 = 8%. This does not imply exactly 80 upstream DNS packets; one miss may require multiple queries, or work can be shared among simultaneous requests. It is not a prediction of website speed or a benchmark.

## 8. How DNS messages travel

DNS is an application-layer protocol in the four-layer TCP/IP teaching model. Classic unicast DNS normally uses UDP or TCP on server port 53. UDP provides datagram exchange; DNS adds its own query/response identifiers and retry behavior. TCP provides a byte stream and DNS uses framing appropriate to that transport. General-purpose DNS implementations support TCP as well as UDP; TCP is not restricted to zone transfers.

```text
Classic DNS query over UDP (conceptual)
[link frame [IP packet [UDP datagram [DNS message]]]]

Classic DNS query over TCP (conceptual)
[link frame [IP packet [TCP segment [DNS stream bytes]]]]
```

UDP responses may be truncated, signaled by the TC flag, and a client can retry over TCP to retrieve the complete answer. Larger responses, extensions, network policy and implementation choices can alter transport selection. Do not memorize a fixed maximum size for every UDP DNS response or assume one lookup is one datagram.

Encrypted DNS transports include DNS over TLS (DoT), DNS over HTTPS (DoH), and DNS over QUIC (DoQ). DoH carries DNS exchanges within HTTPS; encryption protects the relevant channel between client and resolver, not necessarily every subsequent query or all metadata. The resolver still processes the name. Encrypted DNS does not guarantee that a name exists, that the returned address is reachable or that an application is trustworthy. DNSSEC provides a different kind of DNS data authenticity/integrity mechanism; its validation details are deferred.

Do not change DNS transport settings to make a lab work. Organizational resolvers may be required for private names, security controls and logging. Tools may use different transports from browsers, so one tool's success is not proof that another path works.

## 9. System host resolution versus direct DNS queries

### 9.1 Why these paths can differ

A system name-resolution API commonly consults configured local sources, potentially including a hosts file, a local cache and DNS. Its result is used by applications that choose that API. An application may instead implement its own lookup path. A direct DNS tool builds a DNS query for a selected name and type and sends it to a DNS server; it is not a complete simulation of every application's name resolution.

| Mechanism | Typical behavior | Limitation |
|---|---|---|
| OS hostname resolution | Apply platform-specific configured resolution sources and address-family handling. | Results may include local entries or filtering not seen by direct DNS tools. |
| `nslookup` | Query DNS server using DNS tool behavior and options. | Does not reproduce all OS hosts-file or application-specific rules. |
| `dig` | Display detailed DNS response information for requested record types. | Reads configured resolver information but does not perform the full OS host-resolution path. |
| Browser / application | May use OS API, independent cache, proxy or encrypted DNS. | A direct tool's output is not a record of what that application actually used. |

Example: in an imagined authorized lab, a local name source maps `api.example` to `127.0.0.1`, but the configured DNS server has no record for that name. An OS lookup that consults the local source may return loopback, while a direct DNS query may return NXDOMAIN. These outcomes can coexist without a faulty DNS server. This is a paper example only; do not add a hosts-file entry or query this synthetic name.

Private or split-horizon DNS can return different data depending on the resolver and network context. An internal name may legitimately fail outside a private network. Do not solve this by switching to an arbitrary public resolver or querying internal hostnames externally. Follow the environment's authorized policy.

### 9.2 DNS response fields

A detailed DNS tool may display status (response code), question, answer, authority and additional sections; flags may indicate authority, recursion requested/available, or truncation. The question contains the requested name, type and class. Answers contain relevant records; authority and additional sections can carry other supporting information. A recursive answer is not necessarily marked authoritative. A non-authoritative answer is not automatically invalid or false.

A resolver may synthesize or filter results under policy, so interpretation must name the context: which query, which resolver path and which time. You do not need to memorize wire-format fields in this module.

## 10. DNS failure classes and diagnostic reasoning

### 10.1 Distinguish a response from absence of a response

A DNS response code (RCODE) is protocol information. A timeout is an observation made by the querying system when an acceptable response does not arrive before its waiting limit. They are not interchangeable.

| Outcome | Meaning in this context | What it does not establish |
|---|---|---|
| NOERROR with requested A/AAAA data | The resolver supplied usable address record data for the query. | A service is listening or healthy. |
| NOERROR, no requested data (NODATA) | A negative answer indicating no requested record type for the applicable name; interpret aliases, referrals and other response information before classifying. | The name itself necessarily does not exist. |
| NXDOMAIN (Name Error) | The response says the applicable queried name does not exist in the DNS view; with an alias chain, the error may refer to its final target. | Every resolver in every network has the same answer, or the name can never be created. |
| SERVFAIL | The responding server was unable to complete the operation successfully. | A specific upstream server or DNSSEC error is conclusively responsible. |
| REFUSED | The responding server declined to perform the requested operation, often for policy reasons. | The queried name is nonexistent. |
| Timeout / no usable reply | The query did not receive an acceptable answer within the client's waiting limit. | The name does not exist, the entire Internet is down, or a firewall definitely caused the failure. |

A resolver's view can differ because of caching, private zones or policy. A query for a name and a query for its alias target can produce different negative responses. An empty answer section alone is insufficient to identify NODATA; for example, a referral can have no requested address answer but contain delegation information.

### 10.2 Synthetic response cards

These are condensed teaching summaries, not literal `dig` or `nslookup` output and not observed results. All use the imagined `.example` namespace and must not be sent over a network.

| Card | Question | Response / observation | Interpretation |
|---|---|---|---|
| A | `service.example.` A | NOERROR, A `192.0.2.20` | An IPv4 candidate was supplied. |
| B | `service.example.` AAAA | NOERROR, negative answer, no AAAA, SOA in authority | No AAAA data in this synthetic view. The name may still have A data. |
| C | `missing.example.` A | NXDOMAIN, negative answer | Name error in the selected view. |
| D | `service.example.` A | SERVFAIL | Resolver reported failure, reason not yet known. |
| E | `service.example.` A | REFUSED | Server declined the operation. |
| F | `service.example.` A | No accepted reply before deadline | Timeout; no RCODE observed by the client. |

Cards A and B illustrate a compatible pair of results. Cards D–F describe alternative independent scenarios, not subsequent real queries to one server. A and B do not mean that IPv6 is disabled on the host, and B alone does not mean the service is unavailable.

### 10.3 DNS success versus service success

```text
Usable network configuration
    |
    v
Name resolution ---> candidate IP address(es)
    |
    v
Route / next hop / transport connection
    |
    v
TLS negotiation and identity verification (for HTTPS)
    |
    v
HTTP request and response
    |
    v
Application/business outcome
```

This is a simplified fresh HTTPS-over-TCP path. Proxies, cached data, connection reuse and QUIC can change details. An application may resolve through a different mechanism from your diagnostic tool. A DNS query can succeed while a service connection fails. A service may also be reachable by an already known address or through an existing connection even when fresh DNS lookup is failing.

A few distinctions you will develop in subsequent lessons:

- A transport connection failure can happen even with a correct address because of a route, policy, listener or other connectivity issue.
- TLS certificate validation can fail after a connection is established; a successful DNS answer does not verify service identity.
- An HTTP 404 means an HTTP component returned a response indicating that the requested resource was not found or not disclosed. It is not a DNS response code and does not establish that the origin service was reached.
- A successful HTTP response does not prove the returned prediction or business operation is correct.

Do not replace a hostname in an HTTPS URL with an arbitrary IP address to bypass a resolution error. The selected application virtual host, certificate identity and routing may depend on the hostname. Do not disable certificate verification.

## 11. Engineering applications and safe troubleshooting

### 11.1 Industry scenarios

| Context | How DNS contributes | Engineering consideration |
|---|---|---|
| Backend microservices | Clients can use stable service names while instances change. | Resolution, connection pooling and application health are separate. |
| Cloud inference endpoint | A name can identify a managed load balancer or private endpoint. | Use approved resolver/network context; public and private answers can differ. |
| Distributed training | Workers locate storage or coordination endpoints. | DNS failures can interrupt job startup; distinguish lookup errors from worker failures. |
| DevOps deployment | An endpoint can be migrated by updating name data through approved operations. | Plan cache lifetime, existing connections, rollback and service health. |
| MLOps observability | Resolution latency and errors can be separately recorded. | Avoid logging credentials, private names or full user queries unnecessarily. |
| AI agent/tool integration | Agents call named tools and model APIs. | A failed lookup is not a model hallucination or an inference-quality failure. Bound retries and escalate through the authorized operator. |

Consider a data pipeline unable to call its embedding service. A DNS result alone cannot tell whether model weights are loaded, the service is accepting requests, the caller is authorized or the system has sufficient compute. The correct diagnosis follows evidence at each boundary, not the assumption that the most visible error is the root cause.

### 11.2 Troubleshooting matrix

Use the following to reason about an incident, not as a list of commands to execute against production systems. Any extra live tests require separate authorization and belong to later lessons/labs.

| Observed symptom | Plausible explanations | Least-invasive next step |
|---|---|---|
| No configured usable resolver is visible | Missing DHCP/configuration, platform-specific resolver representation, policy | Inspect approved local configuration read-only; report unknowns. |
| DNS query times out | Resolver path unavailable, delayed service, filtering, loss, tool waiting limit | Check existing interface and routing observations; stop after bounded attempt. |
| NXDOMAIN | Misspelling, absent name, wrong DNS view, cached negative response | Check exact intended hostname and authorized context with owner; no speculative lookups. |
| NOERROR/NODATA for AAAA | Name has no AAAA in that view | Inspect supplied A evidence if available; do not assume total failure. |
| SERVFAIL | Upstream resolution trouble, delegation issues, validation failure, resolver malfunction | Record response and context; escalate to responsible resolver administrator. |
| REFUSED | Query type or client not permitted, resolver not offering recursion | Check authorized policy; do not bypass the server. |
| Old address after change | Cached earlier RRset, another DNS view, application cache | Compare timestamps and supplied TTL/change evidence. Do not flush caches to force a result. |
| DNS tool returns address but application cannot connect | Different application resolution path, stale connection/address, route, policy, service listener | Separate app-specific evidence from DNS evidence; defer transport test to approved lab. |
| HTTP 404 after successful lookup | Requested path, proxy or service routing issue | Verify request path and component evidence; not a reason to change DNS. |

An evidence-based report should distinguish: **symptom** (what happened), **hypothesis** (one possible explanation), **test** (bounded observation that can discriminate hypotheses) and **confirmed cause** (supported by enough evidence). Never present a plausible cause as verified merely because it sounds likely.

### 11.3 Security and privacy boundaries

DNS queries can disclose the names being requested to resolvers and, depending on the transport and architecture, other network parties. Internal service names may reveal architecture. A successful lookup is not authorization to contact a returned endpoint. Only inspect environments and query names you are permitted to use. Do not enumerate names, scan records, send repeated failure traffic, query a third-party resolver, test DNSSEC errors, or alter DNS, VPN, proxy, firewall, hosts files or caches in this lesson.

## 12. Guided practical activity — trace and classify a DNS lookup

**Purpose:** Reinforce name hierarchy, caching and response interpretation before later transport and HTTP labs. This activity is not the module's final laboratory or project.

**Materials:** Paper or an existing plain-text editor, a private authorized workspace, and optionally an already installed DNS utility on Windows, Linux or macOS. No account, paid service, installation, administrator access or additional equipment is needed.

### 12.1 Part A — draw and calculate (required; offline)

1. Write `api.example.com.` on paper and identify the root, TLD, domain and leftmost label.
2. From memory draw an application, stub, recursive resolver, root authority, TLD authority and zone authority. Label requests, referrals and the final answer. Assume no relevant cached data except root-server information.
3. Draw a second client asking the same resolver for the same A data 90 seconds later. The initial answer TTL is 300 seconds. Compute remaining TTL and show why no upstream query is required in the simplified cache-hit model.
4. Reconstruct the alias chain from section 6. Label which data is an alias, which is an IPv4 address and which is an IPv6 address. Write one sentence about why a CNAME is not an HTTP redirect.
5. Classify all six synthetic response cards in section 10. For each, state what the observation establishes and what is still unknown.

**Expected paper results (S):** Remaining TTL is 210 seconds. The cache-hit drawing should have a client-to-resolver exchange only under the stated assumptions. The A answer supplies IPv4 candidates; the AAAA answer supplies IPv6 candidates; the CNAME points to a name. NXDOMAIN and timeout are different kinds of outcome.

### 12.2 Part B — bounded DNS observation (conditional live exercise)

Proceed only on your own authorized environment with permission for ordinary DNS resolution of `example.com` through the already configured DNS path. If policy is unknown, public DNS is prohibited, the available tool would circumvent approved encrypted DNS policy, or tooling is unavailable, skip to Part C. `example.com` is maintained for documentation; results and availability are not guaranteed. Do not query `api.example`, `service.example`, documentation IP addresses, company hostnames or any other target in this activity.

**Preflight:** Verify the tool is already available using local help or trusted existing documentation. Choose one platform-appropriate command below. `dig` is not a standard built-in Windows utility and may be absent on Linux or macOS. Do not install it. Use a normal user shell; do not copy a prompt prefix or use elevated privileges. The commands send DNS queries, so they are not purely offline inspections.

| Environment | Choose one ordinary lookup command |
|---|---|
| Windows (PowerShell or Command Prompt) | `nslookup -type=A example.com` |
| Linux with existing dig | `dig +time=2 +tries=1 example.com A` |
| macOS with existing dig | `dig +time=2 +tries=1 example.com A` |
| Linux/macOS without dig but with nslookup | `nslookup -type=A example.com` |

`dig` timeout and tries options constrain query attempts, but do not guarantee a total two-second process deadline (multiple configured servers, fallback or local configuration can affect behavior). If a tool remains waiting for approximately 15 seconds, stop your own command with Ctrl+C; do not repeatedly retry. For `nslookup`, the default retry and timeout behavior depends on implementation. If local help does not support the supplied options, use the roadmap's basic `nslookup example.com` once if permitted; this may ask for more than one record type. If neither is available, mark live execution unavailable. Do not specify an alternate DNS server or use iterative `+trace`.

1. Predict a response class before running: a positive answer is possible, but so are a negative response, server failure, policy refusal or timeout. Do not predict a particular IP or TTL.
2. Run only your selected command once. If it fails, record the failure and stop. Do not initiate a second command to force success. A separately authorized optional AAAA query for the same name may be performed after a successful A query if needed for learning; it is not required. With `dig`, use `dig +time=2 +tries=1 example.com AAAA`; with `nslookup`, use `nslookup -type=AAAA example.com`. If not specifically permitted, skip it.
3. Read the result. Identify the question, response class if shown, record type and count, and TTL if displayed. Some tools do not show all fields; write `not displayed` rather than invent values. Distinguish the resolver's own address in a `Server`/`Address` line from the returned answer addresses. If the resolver reports an alias, record only the necessary redacted fact that an alias appeared.
4. Privately record actual vs expected and the evidence type. Do not paste full raw output into a public journal. Redact resolver names/addresses, assigned addresses, internal suffixes, user paths and unrelated fields. The shared report can retain `example.com`, requested type, answer count, response class and non-sensitive timing/TTL if available. Represent address values with labels such as `IPv4-candidate-A`. Never treat real output as a reusable fixed answer for this document.
5. Stop. No connection to the returned service address is required. A DNS answer is the end of this activity, not permission to probe the server. No service was started, no configuration was changed and no cleanup of networking state is needed; record only actions you actually performed. If you saved notes, keep them private and redacted.

### 12.3 Part C — paper alternative and interpretation (required if B blocked)

Use the supplied cards A–F from section 10 rather than generating live failure scenarios. Label each result **S (synthetic)**. Mark the live activity **U (unavailable/not performed)** with the reason, such as `tool unavailable` or `DNS query not authorized`. The conceptual learning goal can be practiced offline; the live observation remains pending if required for the later module project.

If B was performed, still answer this question using the paper data: Which observation would establish that an HTTP request failed? Answer: the DNS cards do not establish HTTP failure; an application-level observation is needed. You do not need to perform an HTTP request in this lesson.

### 12.4 Record evidence in L09

| Field | Learner entry (leave blank until completed) |
|---|---|
| Timestamp/timezone and environment | |
| Authorization and tool/version, or unavailable reason | |
| Concept in own words | |
| Cold-cache and cache-hit drawings | |
| Predicted response / calculation | |
| Selected command, if executed | |
| Actual response class, requested record type, redacted answer count and TTL if shown | |
| Evidence type (O/I/S/U) and what it establishes | |
| What it does not establish / alternative explanation | |
| Misconception and correction | |
| Mastery answer and remaining gap | |

O = observed directly by you; I = inferred; S = synthetic or illustrative; U = unavailable/not performed. For example, seeing an A answer is O if you actually ran the permitted query. Inferring that a resolver queried a root server is I, and often unsupported without additional evidence. The paper trace is S. Do not treat an answer from a direct DNS tool as an observed browser connection, or claim you observed any packet-level event from this activity.

## 13. Independent practice

Attempt these closed-notes. Draw before checking solutions. All scenarios below are synthetic and offline.

### Exercise 1 — names and boundaries

For `https://inference.example.com:8443/v1/models?limit=3`, identify hostname, scheme, port, path and query. Write the hostname in absolute DNS form. Which portion is supplied as a normal address-lookup name? Does DNS determine whether the path is valid?

### Exercise 2 — cold lookup and delegation

Draw the path from a stub to a recursive resolver and then from root to TLD to zone authority. Label the two referrals and final answer. Explain why the DNS authority does not have to be the same machine as the API server. Add a cache-hit path for the same answer.

### Exercise 3 — record types and aliases

Given this dataset:

```text
predict.example.   60 IN CNAME worker.example.
worker.example.   240 IN A     192.0.2.45
worker.example.   240 IN A     192.0.2.46
worker.example.   180 IN AAAA  2001:db8:2::45
```

Identify the alias target, IPv4 candidates and IPv6 candidate. Explain whether the alias is an HTTP redirect. Does having two A records prove two healthy physical servers?

### Exercise 4 — cache arithmetic

A resolver inserts the CNAME and A RRset from exercise 3 at 14:00:00. At 14:00:45, how much TTL remains for each? At 14:01:30, which has expired, and what remains? Assume no refresh or early eviction.

### Exercise 5 — a change during caching

Resolver R1 caches an old A RRset at 08:00 with TTL 900 seconds. The authoritative data changes at 08:05. R2 has no cached answer and retrieves the new value at 08:10. Could R1 still return the old value at 08:10? Calculate its ordinary expiry and remaining TTL. Why does this not prove every client will change at expiry?

### Exercise 6 — classify errors

Match each observation to the best description: (a) NXDOMAIN; (b) SERVFAIL; (c) timeout; (d) NOERROR/NODATA for AAAA; (e) REFUSED. Descriptions: 1. no accepted response before deadline; 2. responding server unable to complete operation; 3. negative name-existence result; 4. server declines operation; 5. negative answer for requested type without name error. For each, give one conclusion you must not draw.

### Exercise 7 — divergent resolution paths

In an imagined lab, a local name source maps `model.example` to `127.0.0.1`. Direct DNS for that name returns NXDOMAIN. An application using the local source attempts a connection and receives a connection-refused error. Explain all three results without contradicting yourself. What does the last error establish and what remains uncertain?

### Exercise 8 — incident report

An engineer supplies these facts: an authorized A query returned an address; an HTTPS client later received HTTP 404; a colleague suspects that DNS is down. Write four sentences: observation, limitation, hypothesis and next authorized check. Do not claim that the DNS query used by the client or the origin service was directly observed. Then compute the hit rate for a hypothetical resolver serving 450 of 500 lookups from cache.

### Answer guide — consult only after attempting

1. Scheme `https`, hostname `inference.example.com`, port `8443`, path `/v1/models`, query `limit=3`; absolute DNS form `inference.example.com.`. The hostname, not the complete URL, is used for ordinary address lookup. DNS does not evaluate the path.
2. Stub → recursive resolver; resolver → root (TLD referral) → TLD (zone referral) → authoritative server (answer); resolver returns address data to stub. Arrows between resolver and each authority are request/reply pairs, not a packet forwarded along one chain. DNS authority serves naming data; application server handles the service. In a usable answer cache hit the recursive resolver need not contact authorities.
3. Alias target `worker.example.`, IPv4 candidates `192.0.2.45` and `192.0.2.46`, IPv6 `2001:db8:2::45`. Alias resolution does not rewrite the URL as an HTTP redirect. Addresses may lead to shared infrastructure or unavailable endpoints.
4. At 45 s: CNAME 60 − 45 = 15 s; A 240 − 45 = 195 s. At 90 s: CNAME expired; A has 150 s remaining. Refresh alias information before relying on the old chain.
5. Ordinary expiry 08:15; at 08:10 elapsed 600 s, remaining 300 s. R1 may return the old value. Client caches, stale-answer policies and existing connections can differ; expiry is not a global cutover guarantee.
6. a→3, b→2, c→1, d→5, e→4. Respectively do not infer universal permanent absence, a specific root cause, nonexistent name, complete lack of address records, or absence of the name.
7. The OS lookup may use a local source independently of direct DNS. Direct DNS reports a name error in its view. The app then attempts loopback transport and its connection is refused; no suitable listening endpoint or an active reject is plausible. The exact cause requires authorized listener and policy evidence. DNS need not have caused the connection failure.
8. Observation: the direct query supplied an address, and the HTTPS client reported 404. Limitation: neither establishes the exact resolution path the client used or which component produced the HTTP response. Hypothesis: the path or service/proxy routing may be wrong. Next check: review the authorized request path and responding component's supplied evidence. Hit rate = 450 / 500 × 100 = 90%.

## 14. Common misconceptions and corrections

| Misconception | Correction |
|---|---|
| DNS is a single worldwide address table. | It is a distributed hierarchical system for typed name data. |
| DNS forwards the application request. | It supplies information; application transport follows its own path. |
| A hostname always identifies a single physical computer. | A name can represent a shared or changing service and multiple addresses. |
| A URL and a hostname are the same. | A URL has other components; DNS address queries use names. |
| A domain and a zone are identical. | Delegation divides administration into zones. |
| Root servers store all website addresses. | They serve root-zone data, often providing referrals for descendant names. |
| Every lookup contacts root, TLD and authority. | Caches, forwarders and local sources can change or eliminate upstream exchanges. |
| Recursive and authoritative mean the same thing. | One obtains answers on behalf of clients; the other serves zone data. |
| A CNAME contains the destination IP. | Its data is a domain name. |
| CNAME changes the HTTP URL. | DNS alias resolution is distinct from HTTP redirection. |
| An AAAA lookup must travel over IPv6. | Query transport and requested address family are independent. |
| DNS always uses UDP. | DNS also supports TCP and encrypted transports. |
| TTL means the number of routers a DNS answer crosses. | DNS cache TTL is measured in seconds; IP TTL/Hop Limit is different. |
| TTL expiry destroys the record on the authoritative server. | It limits ordinary cache reuse, not authoritative existence. |
| NXDOMAIN means the same as timeout. | NXDOMAIN is a response code; timeout is lack of an acceptable response in time. |
| No AAAA answer means no host exists. | NODATA and NXDOMAIN differ; A records may exist. |
| `dig` reproduces every application lookup. | OS sources, browser caches, proxies and resolver policies can differ. |
| DNS success proves an AI API is healthy. | It supplies naming information, not transport/TLS/HTTP/business success. |
| Changing to a public resolver is a harmless troubleshooting shortcut. | It can bypass authorized policy and expose internal names or change DNS views. |

## 15. Knowledge assessment and mastery verification

### 15.1 Closed-notes questions

Answer in your own words with a diagram or example wherever useful.

1. Why introduce a naming layer when routing already uses IP addresses?
2. What are the root and TLD of `api.example.com.`? How does a hostname differ from a URL?
3. What is the difference between a domain and a DNS zone?
4. Explain the difference between a stub resolver, recursive resolver and authoritative server.
5. Draw cold-cache and cache-hit resolution paths and explain where delegation information appears.
6. Distinguish A, AAAA and CNAME. Can an A query be sent over IPv6?
7. If an answer is cached at 11:00:00 with TTL 180 s, calculate its expiry and remaining TTL at 11:01:20.
8. Explain why a lower TTL configured now may not immediately change earlier cached answers.
9. Distinguish NXDOMAIN, NODATA and timeout. Why does an empty answer section alone not establish NODATA?
10. Why can DNS use TCP as well as UDP? What does encrypted DNS protect, and what does it not prove?
11. Why might an application's result differ from `nslookup` or `dig`?
12. A client receives HTTP 404 after a successful DNS query. What can you infer, what cannot you infer, and what is the next safe reasoning step?

### 15.2 Answer cues

1. Stable names allow address information to change; routing still uses network-layer addresses. 2. Root is `.`, TLD is `com`; URL includes scheme/path and possibly other fields. 3. Domain is a hierarchy subtree; zone is an administered served portion. 4. Stub asks, recursive obtains/caches, authoritative serves zone data. 5. Cold path may involve root and TLD referrals and final authority; usable cache hit avoids that work. 6. IPv4 address, IPv6 address, alias name; yes. 7. Expiry 11:03:00; elapsed 80 s, remaining 100 s. 8. Previously inserted TTLs age independently. 9. Name error, negative type result, no acceptable reply; an empty answer might be a referral. 10. TCP supports reliable DNS exchanges including truncated UDP fallback; encrypted DNS protects the relevant transport channel, not service existence or total anonymity. 11. Local resolution sources, caches, resolver paths and application policy differ. 12. Some HTTP component responded; the separate DNS result does not prove the application's exact path or origin; examine authorized path/status/component evidence.

### 15.3 Lesson-level mastery checklist

This is a formative self-check, not a replacement for the module's project acceptance criteria or final mastery assessment. Aim to answer all questions accurately without notes; correct any errors and retry with a fresh example.

- [ ] Explain why DNS is necessary for convenient, adaptable naming and what it cannot establish.
- [ ] Separate hostname, domain, FQDN, URL and IP address; draw the hierarchy.
- [ ] Explain stub, recursive, forwarding and authoritative roles without conflating them.
- [ ] Draw and explain cold-cache and cache-hit paths including delegation.
- [ ] Interpret A/AAAA/CNAME data and explain why aliases are not HTTP redirects.
- [ ] Independently solve cache-lifetime and migration examples with units.
- [ ] Distinguish NXDOMAIN, NODATA, SERVFAIL, REFUSED and timeout.
- [ ] Explain DNS transport and why system hostname lookup can differ from direct DNS.
- [ ] Correctly classify DNS versus connectivity, TLS and HTTP evidence in an unfamiliar scenario.
- [ ] Complete the paper activity and independent exercises; perform the conditional live activity only if authorized, record real observations or mark it unavailable, and update L09.

If hierarchy is unclear, revisit sections 3–5; for aliases, revisit section 6; for incorrect calculations, repeat section 7 with a new insertion time and TTL; for failure confusion, redraw section 10 and redo exercises 6–8. If the live exercise was blocked, keep the evidence gate pending rather than pretending it happened. If a safety rule was violated, stop further tests and address the issue before repeating any authorized activity.

## 16. Summary and next learning boundary

DNS is a distributed hierarchical application-layer naming system. Applications may obtain addresses through a system name-resolution facility, a stub/recursive resolver or an application-specific path. A cold lookup can follow delegations; usable cached data can shorten that path. A records describe IPv4 addresses, AAAA records describe IPv6 addresses, and CNAME records describe aliases. TTL constrains ordinary cache reuse. Negative responses and timeouts are distinct diagnostic outcomes, and a DNS result does not prove a transport connection, TLS identity, HTTP response or business success.

**Teach-back:** In two minutes, explain to another beginner how a service name becomes a candidate IP address, how caching affects that process, and why a successful DNS lookup is not a successful AI inference request. Then show your drawings and corrected L09 entry.

**Next scheduled lesson:** `10-tcp-udp-connections-and-reliability.md`. Once a destination is known, the next question is how transport protocols move data between endpoints. That lesson develops TCP's ordered byte stream, UDP datagrams, delivery and reliability contracts. Later lessons address ports, sockets, HTTP, HTTPS and diagnostics in detail. Do not begin those lessons until the current learning step has been reviewed.
