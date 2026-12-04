# Linux Name Resolution and DNS Diagnostics: getent hosts, dig, host and nslookup

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC01-Network-Interfaces-Routing-DNS-and-Configuration/`  
**File:** `07-getent-hosts-dig-host-and-nslookup.md`  
**Audience:** Foundational Linux engineering, beginner to advanced within this lesson's scope.

## 1. Purpose, learning outcomes and prerequisites

When an AI application reports that it cannot reach a model-serving API, it may not have obtained an IP address at all. Or it may have resolved the name correctly and failed while connecting to the resulting address. These failures belong to different layers. A name-resolution tool should answer a precise question; it is not an all-purpose service-health check.

In Lesson 03 you learned the local resolution mechanisms: `/etc/hosts`, `/etc/nsswitch.conf`, `/etc/resolv.conf`, and the possibility of a managed local resolver. This lesson adds DNS protocol reasoning and the ability to compare an application's usual system lookup with an explicit DNS server query. It also teaches how to interpret positive, negative and incomplete answers without treating every empty result as an outage.

After studying and practising this file, you should be able to:

- Explain DNS names, delegation, recursive lookup, authoritative answers and caching.
- Distinguish A, AAAA, CNAME, MX, TXT, NS, PTR and supporting SOA records; construct reverse lookup names.
- Use glibc `getent hosts` and `getent ahosts` appropriately, including address-family selection and lookup failure handling.
- Choose and interpret BIND-family `dig`, `host` and `nslookup` commands against an explicitly authorized DNS server.
- Read DNS message flags, response sections, TTLs, record data and response codes. Distinguish NXDOMAIN, NODATA, SERVFAIL, REFUSED, transport timeout and local invocation errors.
- Explain why a direct DNS answer may disagree with an NSS lookup and investigate search suffixes, caching, local overrides and resolver selection.
- Collect minimal, reproducible, privacy-preserving evidence and independently verify the expected name, type and address.
- Keep all network testing local or within an authorized isolated laboratory, respecting resource caps and recovery procedures.

### Prerequisite checkpoint

| Earlier lesson | Required capability |
|---|---|
| [01 — interfaces and addresses](01-network-interfaces-ip-addresses-subnets-and-loopback.md) | Recognize IPv4, IPv6, loopback and a prefix. |
| [02 — ip utility](02-ip-addr-link-route-and-neighbor.md) | Inspect interfaces and assigned addresses without modifying them. |
| [03 — resolver configuration](03-hostname-hosts-resolv-conf-and-nss-resolution.md) | Explain local files, NSS order, generated resolver files and application-specific resolution. |
| [04 — ping](04-ping-and-icmp-connectivity-limitations.md) | Separate a failed name lookup from a failed Echo exchange. |
| [05 — routing diagnosis](05-ip-route-get-default-gateway-and-routing-diagnosis.md) | Interpret a read-only route lookup without claiming delivery. |
| [06 — path diagnostics](06-traceroute-tracepath-and-mtr.md) | Understand that missing diagnostic responses do not prove forwarding failure. |

Reuse earlier shell quoting, exit-status handling, scoped text inspection, evidence redaction and safe-command policies. If you cannot yet explain why `localhost` can be resolved without a DNS packet, revisit Lesson 03. Do not repeat earlier lessons unnecessarily. A suggested study budget is 3–5 active hours including independent practice; time spent is not mastery evidence.

## 2. DNS fundamentals and the boundary between two lookup paths

DNS (Domain Name System) is a distributed system for storing and retrieving typed information associated with names. It is not simply a phone book of names and IPv4 addresses. It also supports IPv6 addresses, aliases, mail routing information, delegation and other data.

A DNS name is a sequence of labels, separated in its presentation form by dots. `api.lab.test.` is an absolute name ending at the DNS root, indicated by the final dot. `api` is a short name which can depend on local search rules. A hostname is a name used to identify a host; DNS also stores names that do not identify hosts. DNS names are normally compared without ASCII letter-case sensitivity, but text stored in resource records need not be case-insensitive. The `.test` suffix is reserved for testing; that does not by itself make a query safe, local or resolvable. The laboratory must explicitly own the name and DNS endpoint.

Consider a client starting a request for `api.lab.test.`:

```text
Application asks for an address
    |
    +-- System lookup (e.g. getaddrinfo through glibc)
    |      |
    |      +-- NSS hosts policy -> files -> other sources as configured
    |                                |
    |                                +-- DNS-capable resolver, if reached
    |
    +-- Application-specific resolver (possible alternative)
           |
           +-- Its own cache, DNS library, proxy or encrypted DNS path

Explicit DNS tool (dig/host/nslookup) --> chosen DNS endpoint
```

The system lookup is governed by the local implementation, NSS modules and configuration. The DNS tool asks a DNS server for resource records. It does not normally consult `/etc/hosts` for the record associated with the query name. A server itself may synthesize an answer from local host data; even then the DNS tool obtained a DNS response, not a direct NSS files lookup. A tool may resolve the server's name before sending the query if a hostname is used as the server argument. Use an inventoried numeric resolver address to avoid that hidden dependency.

Applications may not use glibc NSS. A language runtime, browser, container library or proxy may implement caching or resolution differently. A successful `getent` lookup is evidence of the selected system lookup path, not proof that every application will use that same address.

DNS over ordinary UDP or TCP usually uses destination port 53. DNS messages can also be transported using other mechanisms, including encrypted protocols. A record of type AAAA can be requested over IPv4 transport; a record of type A can be requested over IPv6 transport. The question's record type and the transport address family are different choices.

## 3. Recursive resolution, authority and caching

### 3.1 Who does what?

| Component | Responsibility |
|---|---|
| Stub resolver | Submits a request to a resolver rather than following the whole delegation chain itself. |
| Recursive resolver | Obtains the answer on behalf of the requester, from cache, forwarding or iterative resolution. |
| Forwarder | Sends queries onward to another configured resolver; it need not perform all iterative steps itself. |
| Authoritative server | Serves data for a zone for which it has authority. |
| Root and parent zones | Provide delegations needed to find the relevant authoritative servers. |

A zone is an administratively served portion of the DNS namespace. A domain is a subtree of the namespace; a zone may exclude delegated child zones. The recursive resolver can ask a root server, receive referral information about a parent, ask a server for that parent, and continue until it gets an authoritative answer or an error. It may already have some of this information cached. A private zone may instead be reached through internal delegation, conditional forwarding or explicit local configuration. No public root queries are required for this lesson.

```text
Illustrative private DNS topology (not actual addresses)

Client VM                         DNS VM
system lookup / DNS tool -------> approved private DNS endpoint
                                  |
                                  +-- locally served lab.test zone
                                  +-- cache, if resolver supports it
                                  +-- no forwarding outside the lab

A normal recursive Internet lookup can follow delegations:
Stub --> Recursive --> Root --> parent --> authoritative
          <---- answer/referral processing and cache ---->
```

The second diagram is conceptual; the arrows from recursive to successive servers represent separate exchanges, not packets traversing root servers en route to the authoritative server. A single service can provide both recursive and authoritative functionality under appropriate policy, but the roles remain distinct.

### 3.2 Time to Live (TTL)

A record's DNS TTL is a duration in seconds that controls ordinary cache reuse. A resolver may cache a received RRset (records of one owner, class and type) for up to its applicable TTL, subject to resolver policy. Clients and intermediaries can cache independently. A lower TTL can permit changes to be noticed sooner at the cost of more lookups. A higher TTL can reduce repeated queries but may leave cached old information after a service moves. TTL is not a service uptime promise, not the DNS round-trip time, and not the IP TTL that is decremented by routers.

**Worked example — theoretical, not a measurement.** A recursive resolver caches an A record at 10:00:00 with TTL 300 seconds. At 10:02:10, 130 seconds have elapsed. In the simple cache model, 300 − 130 = 170 seconds remain. It reaches the ordinary expiration point at 10:05:00. If the authoritative record changed at 10:01:00, this cache could still return the old address until expiration. Different caches may have fetched at different times. Prefetch, serve-stale behavior, application caches and resolver policy may alter observations. Never infer a worldwide change deadline from one TTL.

Negative answers can also be cached. In the common RFC 2308 model, the TTL for a cacheable negative answer is derived from the smaller of the SOA RR TTL and its MINIMUM field. Example: 900 s and 120 s yield 120 s; after 35 s, 85 s remain in the simple model. A newly created name can therefore remain absent to a cache that previously received NXDOMAIN. Modern resolvers can also cache resolution failures under applicable standards. Do not assume every failure forces a fresh upstream query.

**Cost intuition:** under a simplified model, 60 requests per minute to the same name/type via a shared cache over five minutes means 300 requests. If all requests are evenly spread, the cache starts cold, TTL is 300 seconds, and the interval is `[0,300)` seconds, just one upstream lookup could be needed. This is a theoretical example; evictions, extra types, multiple clients, failed lookups and application caches affect real counts. Never benchmark a production resolver by flooding it.

## 4. DNS resource records and reverse lookups

A resource record has an owner name, TTL, class (normally IN), type and type-specific data. In the following illustrative lab records, the addresses are documentation examples, not actual targets.

```text
api.lab.test.       300 IN A      192.0.2.20
api.lab.test.       300 IN AAAA   2001:db8::20
inference.lab.test. 120 IN CNAME  api.lab.test.
lab.test.           600 IN MX     10 mail.lab.test.
lab.test.           600 IN MX     20 backup-mail.lab.test.
lab.test.           300 IN TXT    "environment=training"
lab.test.           600 IN NS     ns1.lab.test.
20.2.0.192.in-addr.arpa. 300 IN PTR api.lab.test.
```

| Record | Meaning | What it does not establish |
|---|---|---|
| A | Name to 32-bit IPv4 address | Address is reachable or server is healthy |
| AAAA | Name to 128-bit IPv6 address | Client has working IPv6 routing |
| CNAME | Alias to a canonical DNS name | HTTP redirect, port or authentication |
| MX | Mail exchange hostname with preference | A mail server is accepting mail |
| TXT | Text data, often used by domain policies | Ownership or permission by itself |
| NS | Name server for a zone or delegation | Resolver will necessarily choose that server |
| PTR | Pointer name; frequently reverse DNS | Identity or forward/reverse consistency |
| SOA | Zone authority metadata, including serial and timing fields | All caches hold the current zone data |

A and AAAA may have several records per name. Record order in a response does not guarantee the order in which applications connect. MX uses a smaller numeric preference for preferred mail exchangers, other conditions being equal; it is not an HTTP priority. A CNAME can lead to another lookup; a chain may lead to A and AAAA data, or fail. An ordinary CNAME owner cannot coexist with other ordinary record data at the same name (DNSSEC metadata has special rules). Do not build complex DNS zones in this lesson.

### 4.1 Reverse IPv4 and IPv6

A forward address lookup asks which address belongs to a name. Reverse DNS asks for PTR data associated with an address-derived DNS name. Reverse records may not exist, may point to different names, and are administered under their own reverse zones. Neither direction guarantees the other; an application must use proper authentication, not DNS names as proof of identity.

IPv4: `192.0.2.20` has four decimal octets. Reverse them and append the reverse namespace: `20.2.0.192.in-addr.arpa.`. This is the DNS question name for the PTR record, not the IP address of a resolver.

IPv6: `2001:db8::20` expands to `2001:0db8:0000:0000:0000:0000:0000:0020`. Remove colons, reverse the 32 hexadecimal digits individually, separate each with a dot, and append `ip6.arpa.`. The result is:

```text
0.2.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.8.b.d.0.1.0.0.2.ip6.arpa.
```

This is nibble reversal, not reversal of 16-bit groups. Prefer the tool's `-x` option when an actual authorized reverse query is necessary. A reverse query may disclose internal addressing; query only the assigned private reverse zone.

## 5. `getent`: examine the system's name service

On glibc-based Linux, `getent` accesses NSS databases. For this lesson always give a single explicit key; do not enumerate all hosts or other databases.

Syntax: `getent [option] database key`. `hosts` selects the hosts database, while `ahosts`, `ahostsv4` and `ahostsv6` use address-information lookups for a hostname. `getent hosts` uses host-entry interfaces and can look up a numeric address in reverse. `getent ahosts` uses `getaddrinfo` with unspecified address family; address-family configuration, filtering and sorting may influence returned results. `ahostsv6` includes the IPv4-mapped address mechanism: an address such as `::ffff:192.0.2.20` is not proof of a native AAAA record. Depending on local availability and implementation, not every address family appears. `ahosts` may display the same address in STREAM, DGRAM and RAW rows. These refer to socket-type candidates, not three distinct DNS records or three active services.

| Invocation (illustrative syntax) | Diagnostic question |
|---|---|
| `getent hosts localhost` | Does the normal hosts lookup find this local name? |
| `getent ahosts localhost` | Which address/socket-type candidates does this system lookup return? |
| `getent ahostsv4 localhost` | What IPv4 candidates are available? |
| `getent ahostsv6 localhost` | What IPv6-family candidates are available, including possible mapped addresses? |
| `getent -s files hosts localhost` | Can the files NSS backend resolve the name, overriding ordinary source selection for this invocation? |
| `getent -s files hosts 127.0.0.1` | Is there a matching local hosts entry for this numerical address? |

The `-s files` option is glibc-specific, not a universal interface. It requests the files backend rather than rewriting `/etc/nsswitch.conf`; use it in an admitted local environment with an understood NSS implementation and cache behavior. Do not equate its result with a DNS response. On glibc, exit 0 indicates success; 1 means missing arguments or an unknown database, 2 indicates at least one requested key not found, and 3 indicates unsupported enumeration. A status 2 alone does not identify which source failed or a DNS RCODE. Capture the status immediately; outer `timeout` may return a different code (normally 124 for deadline expiry, 137 for SIGKILL, with other invocation-error codes possible).

Example (illustrative only; local policy and host entries vary):

```text
$ getent hosts localhost
::1             localhost
$ getent ahostsv4 localhost
127.0.0.1       STREAM localhost
127.0.0.1       DGRAM
127.0.0.1       RAW
```

The first output does not prove IPv4 is absent. The second does not prove an application is listening on loopback. DNS TTL, response flags and DNS server identity do not generally appear in `getent` output.

## 6. `dig`: inspect a DNS transaction

`dig` (Domain Information Groper) is a DNS query and response inspection utility. BIND-family syntax is `dig [@server] [name] [type] [options]`. The server receives a DNS message with a question (name, type, class). Unless explicitly specified, the server is selected from local configuration, and the query type commonly defaults to A. Defaults and flags vary; use the installed version's documentation. Here every active example uses a numeric authorized server, an absolute name, an explicit type and a finite runtime.

The following syntax templates are for an approved private lab only, not copy-and-run on your primary computer. Define `LAB_DNS` as the inventoried numeric IP of the authorized DNS server, `LAB_NAME` as the exact approved absolute DNS name; use the lab admission steps in §10 first.

```text
 timeout -k 1s 5s dig -r @"$LAB_DNS" -q "$LAB_NAME" -t A +nosearch +time=2 +tries=1
 timeout -k 1s 5s dig -r @"$LAB_DNS" -q "$LAB_NAME" -t AAAA +nosearch +time=2 +tries=1
```

| Parameter | Interpretation |
|---|---|
| `-r` | BIND dig: ignore user `.digrc` options, reducing hidden configuration. |
| `@server` | Query this DNS endpoint; use its verified numeric address. |
| `-q name`, `-t type` | Explicit question name and type. |
| `+nosearch` | Do not expand using the search list. |
| `+time=2` | Set the per-query timeout to two seconds in BIND dig. |
| `+tries=1` | Set one try (includes initial query), unlike `+retry=1`. |
| `timeout -k 1s 5s` | Bound process duration; terminate at five seconds and escalate after another second if needed. |

Ordinary DNS queries often start over UDP. A UDP response with TC (truncated) set may cause the tool to retry via TCP. A configured attempt limit is not a guarantee of exactly one network packet: fallback, protocol negotiation and implementation behavior can add exchanges. A timeout cap is not a precise packet-rate cap. Keep the entire lab isolated, allow only the approved DNS endpoint, verify no forwarding outside the lab, and keep the number of command invocations low. `+tcp` forces TCP in supported versions; use only if TCP is explicitly authorized too. `-4`/`-6` select the transport address family, not record type. `+norecurse` clears the recursion-desired bit; it does not force a server to be authoritative or bypass its cache. Do not use `+trace`, `+nssearch`, zone transfer types AXFR/IXFR, batch scans or public names in the lab.

### 6.1 Response anatomy

This is a constructed example of a recursive resolver's response, not captured output:

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 12345
;; flags: qr rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1
;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;inference.lab.test.       IN A
;; ANSWER SECTION:
inference.lab.test.  120 IN CNAME api.lab.test.
api.lab.test.        300 IN A     192.0.2.20
;; Query time: 4 msec
;; SERVER: 192.0.2.53#53(192.0.2.53) (UDP)
```

Read the header first. The transaction ID helps correlate a request and reply; it is not authentication. `qr` indicates response; `rd` means recursion desired; `ra` means recursion available. `aa` indicates an authoritative answer according to the server; it is not a security guarantee. `tc` indicates truncation. `ad` is a DNSSEC-related authenticated-data assertion from a validating server, not independent proof of a secure server or application. `cd` is checking-disabled. Do not change DNSSEC validation to make a test succeed.

The question section identifies the requested name and type. The answer section holds relevant records, potentially aliases and their targets. The authority section may contain referral NS records or SOA information for a negative response. The additional section can carry supporting data such as address records or an EDNS pseudo-record; it does not necessarily contain additional answer records. EDNS permits protocol extensions including larger negotiated UDP DNS message sizes; the displayed buffer size is not path MTU. Section counts are record/question counts, not numbers of unique hosts. An absent authority section in a positive recursive answer is not itself a failure.

`Query time` is the tool's observed time for the transaction; it is not necessarily server computation time, a one-way delay, or the application response time. `SERVER` identifies the immediate responder, which may be a local stub or forwarder. It does not necessarily identify the ultimate authoritative source. Examine the actual query status and answer semantics before using an address.

`+short` is useful for extracting compact answers after a successful diagnosis, but hides context and may include aliases alongside addresses. Never use it as the only health gate. `+noall +answer` similarly hides diagnostic context. Use a full response for the first investigation; keep header, question, relevant answer and responder in the sanitized evidence. `dig -x IP` constructs the PTR question for a numeric IPv4 or IPv6 address. Supply the same explicit resolver and bounds; no reverse lookup outside the assigned zone.

## 7. `host` and `nslookup`: focused alternatives

`host` is a simpler DNS lookup utility. It often displays concise human-readable answers and has a type selector `-t`. Without a specified type it can issue multiple types of queries (commonly A, AAAA and MX for a name in BIND host); use one explicit type. A numeric argument can request a reverse lookup by default. BIND host supports `-W` for waiting time, `-R` for retry count, `-v` for verbose details and `-T` to use TCP. Check the installed implementation before relying on flags. `-W` is not a complete process deadline, and a retry setting need not be a strict packet cap.

`nslookup` can work interactively or non-interactively; for reproducible exercises choose non-interactive mode, set a type, provide the absolute name and the authorized numerical server. BIND nslookup supports options such as `-type=A`, `-timeout=2`, `-retry=1` and `-debug`. In interactive mode the commands `server`, `set type=A`, `set timeout=2`, `set retry=1` and `exit` select state; do not launch an uncontrolled interactive session in a practical assessment. Different implementations expose different options and exit behaviors. A display saying non-authoritative answer commonly means the response is not marked authoritative; it does not imply invalid data.

Authorized private lab syntax templates (not executed on an unknown system):

```text
 timeout -k 1s 5s host -t A -W 2 -R 1 "$LAB_NAME" "$LAB_DNS"
 timeout -k 1s 5s nslookup -type=A -timeout=2 -retry=1 "$LAB_NAME" "$LAB_DNS"
```

Use a disposable lab user with clean reviewed tool configuration and inherited environment. If the installed version lacks an option, do not substitute an unbounded command: consult its manual, or leave the activity pending. Prefer `dig` when exact protocol flags, negative response sections or TTL details are required. Prefer `host` for a quick concise type-specific answer and `nslookup` when interpreting existing operational instructions that use it. Prefer `getent` when testing the system's selected NSS behavior. Do not mechanically expect the same output format or error status across the tools.

## 8. DNS status, exit status and diagnosis

Separate three categories: (1) local command and process status, (2) DNS message-level result, and (3) fulfillment of the expected application requirement. A program can receive an error response successfully; the process exit status may be zero while the application's requirement fails. BIND dig documents status 0 for receipt of a DNS response, including NXDOMAIN; 1 for usage error, 8 for batch-file access failure, 9 for no reply and 10 for internal error. Verify your version and distinguish outer timeout status from child status. Do not use host/nslookup exit values as interchangeable with dig. Check output as well as status, even when a tool normally returns nonzero for a negative result.

| Observation | Meaning | Appropriate next check |
|---|---|---|
| NOERROR, expected A record | Server answered with applicable address data | Validate address against fixture, then separately check route/transport/service |
| NOERROR, no requested RRset (NODATA) | Name can exist without that type; referrals/aliases can also lack a direct answer | Inspect CNAME, authority and question; distinguish negative result from referral |
| NXDOMAIN | Queried name does not exist according to this response; with alias chains the terminal name may be absent | Verify spelling, exact suffix, view, aliases, zone and negative cache |
| SERVFAIL | Server could not complete the operation | Check authorized resolver/upstream health, validation and service logs; do not disable security |
| REFUSED | Server refuses this operation under policy | Check authorization and expected resolver role; escalate, do not bypass policy |
| FORMERR | DNS message was regarded as malformed | Inspect version, requested feature and authorized fixture |
| No reply / deadline | No usable response observed before a limit | Check local errors, route, protocol and expected resolver endpoint; do not infer a name error |
| Command not found / invalid option | Local tooling failure | Verify tool provider and version |

For example, the following synthetic response indicates a name error rather than a timeout:

```text
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 23456
;; flags: qr aa rd; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 0
;; QUESTION SECTION:
;missing.lab.test. IN A
;; AUTHORITY SECTION:
lab.test. 120 IN SOA ns1.lab.test. admin.lab.test. 1 3600 600 86400 120
```

In a separate fixture where `v4-only.lab.test.` has only an A record, an illustrative NOERROR/NODATA response for `v4-only.lab.test. AAAA` would instead show NOERROR, no answer of that type and appropriate negative-response SOA information. Do not equate an empty answer with NXDOMAIN; an empty answer may be a referral, negative answer or intermediate result. A timeout does not provide an RCODE. REFUSED and SERVFAIL provide responses and are not synonymous with an unreachable resolver.

Compare these constructed diagnostic excerpts (each is a separate hypothetical test, not captured output):

```text
Case 1: existing name without the requested AAAA RRset
status: NOERROR, ANSWER: 0, AUTHORITY: 1
QUESTION: v4-only.lab.test. IN AAAA
AUTHORITY: lab.test. 120 IN SOA ns1.lab.test. admin.lab.test. 1 3600 600 86400 120

Case 2: resolver returns an error
status: SERVFAIL, ANSWER: 0
QUESTION: api.lab.test. IN A

Case 3: no reply before the client limit
communications error / timed out (illustrative wording)
no DNS header or response RCODE available
```

For Case 1, compare the expected record type and verify that the name exists in the independent manifest. For Case 2, record the server response and investigate the resolver's ability to answer; it has not asserted that the name is absent. For Case 3, verify the selected numeric resolver and route, then obtain authorized service-side evidence if available. Do not convert missing replies into a DNS status or infer the exact cause from a timeout. A positive answer can still be stale or incorrect for the intended environment.

## 9. Search domains, split DNS and diagnostic workflow

Revisit Lesson 03 for `/etc/resolv.conf` syntax and resolver managers. A glibc search list might contain `lab.test`; with typical `ndots:1` behavior, `api` may be tried with that suffix before its absolute form. `api.lab.test.` is absolute and avoids search-suffix expansion. A dotted name without a trailing dot may be tried in a different order depending on `ndots`, resolver implementation and error response. Search expansion can increase delay and expose internal names; multiple queries or other resolver sources can occur. Do not assume the DNS tool's default search behavior matches NSS. For exact direct comparisons use a trailing dot and `+nosearch` where supported.

Split DNS means the resolver or view chosen for a particular name can depend on network interface, VPN, tenant or organizational policy. An internal resolver may return a private address while another resolver returns a different answer or no record. Do not consult a public resolver as a workaround for an internal name. Local stub addresses (such as a configured loopback endpoint) are not inherently incorrect, but only work within the appropriate namespace and if the service exists. Containers can have different resolver configuration; WSL or NetworkManager may regenerate files; systemd-resolved can implement per-link resolution policy. Inspect the actual manager and local policy; do not replace a generated symlink, hard-code DNS addresses or flush caches as the first step.

### Evidence-driven decision tree

```text
Define exact intended name, type, environment and resolver
    |
    v
Check local NSS policy + configuration owner (read-only)
    |
    v
Compare system lookup with approved DNS query
    |
    +-- NSS works; DNS differs --> files override? cache? different view/type?
    +-- DNS works; NSS fails ----> NSS rules? search? runtime? family filtering?
    +-- both fail --------------> distinguish DNS code from local/no reply error
    +-- both agree -------------> compare to independent expected address
                                    |
                                    v
                           route get -> port -> TLS -> HTTP/application
```

The last stages are subsequent lessons. For route diagnosis reuse Lesson 05: a read-only route lookup to the approved numerical DNS server can help establish the expected interface and source, not the existence of DNS service. A numerical IP succeeding in a connection test while hostname lookup fails suggests a name-resolution problem only after controlling for the intended service identity, address, protocol and proxy. Never use an IP substitution to bypass TLS or SSH identity checks.

| Scenario (illustrative) | Evidence and hypothesis | Safe action |
|---|---|---|
| Files-only `getent` returns old address; direct DNS returns new one | Local entry exists, possible override | Verify normal NSS order and application path; request authorized owner correction |
| Direct A succeeds; AAAA NODATA | IPv4 record exists, no IPv6 RRset shown | Check address-family requirement and IPv6 routing separately |
| Short name fails; exact FQDN works | Search policy or relative name likely relevant | Compare effective search policy; use intended FQDN where appropriate |
| NXDOMAIN immediately after provisioning | Name absent in this view or cached negative answer | Verify independent authoritative fixture and cache TTL; escalate owner |
| SERVFAIL for one zone, others succeed | Zone-specific resolution/validation problem possible | Collect scoped status and escalate resolver owner |
| Resolver timeout and route exists | Route does not establish delivery | Check authorized service/port and logs; no broad scan |
| Different valid A records on two clients | Cache, multiple records or split view possible | Compare environment and expected address set, not raw ordering |

## 10. Practical admission, environment and command safety

You need an authorized Linux lab and ordinary test user. The base exercises require glibc `getent`, Bash, GNU `timeout`, awk/grep and optionally iproute2. Native Linux or a disposable guest is preferred. WSL, containers and non-glibc systems may implement name service or tool flags differently. Verify the exact distribution, utility provider, version, namespace and local help. Typical Debian/Ubuntu tooling is libc-bin for getent and bind9-dnsutils/dnsutils plus bind9-host or related release-specific packages for BIND clients. Fedora-family packages differ. Package names are examples, not installation instructions. Do not install a server or start a competing resolver to complete this lesson. Use trusted release documentation and the stage's approved installation procedure if necessary.

Two tiers are available:

- Tier A: read-only local lookup against known loopback entries, no DNS network query needed. Confirm an admitted private Linux environment, local files backend and any cache/IPC behavior. Only run the ordinary NSS example when policy and isolation ensure no unintended network lookup; otherwise use files-only checks or paper examples. Do not enumerate sensitive hosts, credentials or resolver settings.
- Tier B: isolated VM network, approved client and private DNS endpoint, numeric IP and port 53 inventoried, explicitly owned private zone and reverse zone, no external forwarding or other network egress for these queries. A prepared local DNS fixture bound to a private interface or loopback can be used if its owner has verified configuration, TCP/UDP permissions, positive/negative answers, and response/resource bounds. A recursive cache is optional for TTL practice. The fixture is instructor-provided; DNS server installation, delegation and zone administration are outside the lesson. Do not create a DNS service on a shared machine.

Before any query, record authorization, client and resolver ownership, exact name and type, expected answer/RCODE from a fixture manifest independent of the query tool, permitted protocol, runtime and number of attempts, and cleanup. Use no public DNS names, public resolvers, real customer domains or secret data in queries. Test one query at a time, no loops or concurrent requests, maximum 10 tool invocations across one guided DNS scenario (including any manual repeat). Internal retries and fallback exchanges may add packets; count actual requests at the authorized fixture if measurement is necessary. Each DNS command has a five-second outer deadline with one-second kill-after. These are proposed conservative lesson caps, not a security boundary; the isolated topology and endpoint authorization remain mandatory. If approval, isolation or tools are absent, skip live DNS work and mark pending. Do not change resolver configuration, disable DNSSEC, alter privileges or run commands as root.

Privacy: DNS queries and responses may expose service names, IPs, infrastructure roles and TXT records. Keep raw output in private storage only if required; share only synthetic names, record types, status, sanitized timing and approved addresses. Never collect whole resolver logs, zone dumps or real application secrets. A private workspace follows the stage safety contract; no persistent file is needed for the base exercises.

## 11. Guided activities — local read-only checks

All Bash blocks below are intentionally separate. Use Bash in a scoped lab shell and read each block before running. Expected behavior is not an observed result on your machine. A blocked or unavailable command is not a learner failure and is not a practical pass. Do not use `sudo`.

### Activity A — identify available tools and local resolution policy

```bash
for tool in getent dig host nslookup timeout; do
    if command -v "$tool" >/dev/null 2>&1; then
        printf '%s available\n' "$tool"
    else
        printf '%s unavailable\n' "$tool"
    fi
done
getent --version | head -n 1
```

This only identifies command availability, not version compatibility or authorized DNS access. The version line is expected for glibc getent. If not glibc, verify its local implementation and do not assume `-s` works.

```bash
# Inspect only the NSS hosts rule and known localhost entries.
grep -E '^[[:space:]]*hosts:' /etc/nsswitch.conf
awk '$1=="127.0.0.1" || $1=="::1" {for(i=2;i<=NF;i++) if($i=="localhost") print $1,"localhost"}' /etc/hosts
```

Predict whether local resolution is possible without DNS. If the file does not contain a known localhost entry, stop the corresponding test; do not edit it. Inspect locally, do not publish internal NSS policy without permission. The awk filter is a bounded teaching filter for typical hosts entries, not a full hosts parser (comments and aliases need appropriate handling in general).

### Activity B — compare files-only forward and reverse lookups

```bash
# Admitted glibc lab with known localhost entry; no external lookup.
for key in localhost 127.0.0.1; do
    timeout -k 1s 5s getent -s files hosts "$key"
    rc=$?
    printf 'files hosts lookup status=%s\n' "$rc"
    if [ "$rc" -ne 0 ]; then break; fi
done
```

Expected: successful local name and reverse-entry lookup where the entries exist. Identify the name and address. These are local files-derived host entries, not PTR responses from DNS. A reverse files lookup can return the first canonical name and aliases as configured. Do not assume reverse data in DNS matches it.

### Activity C — inspect address-family candidates

```bash
for db in ahosts ahostsv4 ahostsv6; do
    timeout -k 1s 5s getent -s files "$db" localhost
    rc=$?
    printf '%s status=%s\n' "$db" "$rc"
    if [ "$rc" -ne 0 ]; then break; fi
done
```

Identify distinct addresses, socket types and the name field. Compare family results; some environments do not return IPv6 candidates even though an IPv6 entry exists. No network service is tested. If an invocation is missing expected output, document the local family configuration and implementation rather than changing it.

### Activity D — controlled missing files entry

Before running, verify the synthetic key is absent from the authorized local hosts file (inspect exact tokens, ignoring comments) and that the chosen backend/cache path is local only. If present, stop; do not delete or modify it.

```bash
key=lesson07-absent.lab.test
if ! found=$(awk -v k="$key" '{sub(/#.*/, ""); for(i=2;i<=NF;i++) if(tolower($i)==tolower(k)) found=1} END{print found+0}' /etc/hosts); then
    printf 'Cannot inspect fixture; stop\n' >&2
elif [ "$found" != 0 ]; then
    printf 'Fixture name exists; stop without mutation\n' >&2
else
    timeout -k 1s 5s getent -s files hosts "$key"
    rc=$?
    printf 'Missing files lookup status=%s\n' "$rc"
    case "$rc" in
        2) printf 'Expected key-not-found result\n' ;;
        *) printf 'Unexpected result; investigate or mark pending\n' >&2 ;;
    esac
fi
```

The fixture is deliberately absent. An expected status 2 in glibc means no key was found by this invocation, not NXDOMAIN. The awk guard assumes conventional hosts input and stops if inspection fails; independently verify file readability and scope before the activity. A successful result would require investigation, not deletion. No direct DNS query was performed by design.

### Activity E — ordinary NSS comparison (conditional)

Only in an approved isolated environment after checking hosts policy, local cache and the known local mapping, run the following individually. If a network NSS source might be contacted outside the authorized scope, do not execute. Do not use a missing key with ordinary NSS outside Tier B.

```text
 timeout -k 1s 5s getent hosts localhost
 timeout -k 1s 5s getent ahosts localhost
```

Compare to files-only results. A difference may be due to address selection or NSS sources. Even matching results do not prove identical internal execution. Record exact invocation and exit status immediately for each, not the status of a later `printf` or pipeline. No real service or DNS health conclusion follows.

## 12. Guided activities — private DNS fixture (conditional)

These are instructions for the admitted Tier B lab; all expected outputs remain hypotheses until observed. Obtain a fixture manifest before running. For example, the instructor can provide a local-only zone with `api.lab.test.` A and AAAA entries, `alias.lab.test.` CNAME, an existing IPv4-only name, a known absent name, reverse data and an optional synthetic SERVFAIL or timeout condition. The instructor supplies actual lab addresses rather than the documentation addresses used above. If no such fixture exists, use the labeled response examples in this file and mark live DNS pending. Do not create a private resolver by editing your primary machine's configuration.

### Activity F — compare two record types with dig

Set `LAB_DNS` to the inventoried numeric private resolver and `LAB_NAME` to its approved absolute test name. These variables are intentionally not set to default addresses. Confirm the server and port separately using the lab inventory, route observation and owner evidence. If variables are unset, empty or unverified, stop. Check `dig -v` and the installed manual; make sure the flags in §6 exist. Run the two §6 commands separately. For each, record the actual exit status immediately using `rc=$?; printf 'status=%s\n' "$rc"` before issuing another command. Inspect question, status, flags, owner, type, TTL, data and server; compare to manifest. If a record is unexpectedly absent, do not retry blindly. Report pending or investigate within scope. A/AAAA types do not select the client's transport family.

### Activity G — compare concise DNS tools

After verifying versions and flags, run one `host` and one `nslookup` command from §7 using the same approved name, type and endpoint. Record exit status immediately and compare record values against the manifest and dig response, not exact output formatting. Compare the three tools' visibility into authority, flags and TTL. If output conflicts, check query name, type, responder, time and cache before deciding which is correct. Do not treat two tools returning the same data from one resolver as two independent authorities.

### Activity H — negative and reverse cases

Within the remaining invocation budget, query a manifest-defined absent absolute name with explicit type A. Observe NXDOMAIN or the fixture's documented alternative. Record both DNS response and dig exit status. Then query AAAA for an approved existing IPv4-only name and inspect whether the response is NODATA. Compare the RCODE and authority information. A SERVFAIL or timeout can be illustrated from the provided samples; live injection requires a dedicated instructor fixture, not a production DNS outage. If it is not available, mark pending. A reverse query template for an inventoried authorized address `LAB_REVERSE_IP` in the private reverse zone is:

```text
 timeout -k 1s 5s dig -r @"$LAB_DNS" -x "$LAB_REVERSE_IP" +nosearch +time=2 +tries=1
```

Only run this after verification of the reverse zone and exact address; capture status immediately. Compare the PTR target with the manifest and do not assume forward-confirmed reverse DNS is authentication. If the private resolver has a controlled local cache, two bounded identical queries separated by a documented interval can illustrate TTL behavior; use the available invocation budget, don't loop or flush caches. A static authoritative server may return the same TTL repeatedly, so this is not evidence of broken caching. If the time or resource cap is reached, stop and record pending.

### Activity I — reconcile system and DNS paths

Use the instructor's separately prepared local mapping that exists in files but not in the private DNS zone. Confirm the fixture entry and lookup policy without modifying any file. Compare the result of `getent -s files hosts` for that exact mapping, ordinary `getent hosts` (only if the complete lookup chain remains private), and a direct type A query to the approved DNS endpoint. Predict the difference before testing. Account for the invocation budget; use a separate admitted scenario if required. Provide an explanation of the two paths, and independently verify each against the manifest. Never add a real infrastructure hostname to `/etc/hosts` merely to make the demonstration work.

## 13. Evidence, troubleshooting and real-world trade-offs

For every test record UTC date/time, environment, tool implementation/version, approved target and name/type, command (redacted), predicted result, actual status, response code if present, expected vs actual address set, TTL if reported, limitations, interpretation, independent verification and cleanup. Use these status values: observed and verified, observed but inconsistent, blocked, pending or illustrative. A hypothetical response must never appear in an actual-results column. A route lookup, successful process exit, positive DNS answer and healthy API are separate claims. Keep outputs small; redact identifying data. Stop test fixtures through their owner and verify baseline; no changes to network policy or caches were required by the base activities.

| Evidence | Example format (template, no measured data) |
|---|---|
| Test ID / time | DNS-01 / UTC timestamp |
| Scope | Approved client / resolver alias / name and type |
| Expected | Manifest ID, expected RCODE and address set |
| Observed | Exit status, RCODE, relevant answer, TTL, or explicit blocker |
| Interpretation | Narrow claim and alternative explanation |
| Independent check | Compare to pre-existing fixture oracle, review effective lookup path |
| Cleanup | No mutation / owner stopped fixture / pending confirmation |

In data engineering, DNS failure can prevent a batch task from connecting to its database; a stale record can direct it to an old endpoint. In DevOps and platform engineering, DNS/service-discovery views can differ across hosts and containers. In ML and MLOps, a training job may fail before downloading a dataset because its internal storage endpoint name cannot resolve. In LLM engineering, a client may report API-connectivity failure although the model is not at fault. In backend and distributed systems, caching reduces resolution overhead but complicates migrations. DNS is not load balancing or readiness verification by itself, even when multiple address records are used. These are example applications, not proof of specific incidents.

Trade-offs: recursive resolution is convenient and cache-efficient but adds an intermediary; direct authoritative queries can help isolate source data but may not reflect the client's normal view. Full dig output supports reasoning but can expose more sensitive metadata than a concise answer. TTL choices balance change responsiveness and upstream traffic. Using exact FQDNs avoids ambiguous search expansion but does not override intentional NSS or split-DNS policy. Encryption and validation have separate security goals; neither replaces SSH host-key or TLS hostname checks. Avoid unsolicited public DNS queries, unnecessary retries, or production tests; local lab learning has no paid API or cloud requirement.

## 14. Independent practice — attempt before requesting solutions

Use the diagrams and record definitions, not memorized output strings. For exercises 1–10 use only paper or supplied synthetic records. For 11–15 follow the admission conditions and stop if unavailable. Keep answers and evidence separate; there is no complete solution key in this lesson.

1. Draw the lookup path for a glibc application using `hosts: files dns` and a direct DNS client. Explain when the two answers could differ.
2. Define a zone, a delegation, recursive resolver and authoritative server, and explain why a response's server address does not identify the ultimate authoritative server.
3. For an A record cached at 09:12:20 with TTL 240 seconds, calculate the ordinary remaining TTL at 09:14:05 and the expiration time. Explain two reasons real caches could differ.
4. For SOA TTL 600 and MINIMUM 90, find the illustrative negative TTL and remaining time after 28 seconds. Explain why a newly added record may still appear missing.
5. Construct the PTR question names for `198.51.100.17` and `2001:db8::5` without using a lookup tool; verify the derivation using a local calculator or offline library.
6. Explain which record type you would ask for when examining IPv6 addresses, mail exchange preferences, aliases, delegation and reverse lookup. Which information can never prove API correctness?
7. Given `NOERROR`, ANSWER 0, AUTHORITY 1 SOA, explain the likely response classification and what information is still required. Compare with NXDOMAIN and REFUSED.
8. A query returned a DNS message with SERVFAIL and the client process exited zero. Explain which claims are supported and why a health check must not accept the result solely on that exit code.
9. A UDP response has TC set. Explain what a compatible client may do next, and why `+tries=1` is not a strict network-packet count.
10. A private short hostname resolves in one VM but not another; the exact FQDN works in both. Design a safe investigation of search suffixes and resolver policy without making configuration changes.
11. Independently execute a scoped files-only localhost lookup and one controlled missing-key test. Verify the status and explain why neither is a DNS RCODE.
12. With a private manifest, perform a full A query and compare address/type/RCODE to the expected outcome; show why `+short` alone is insufficient.
13. Compare `host` and `nslookup` with the full dig response for the same approved endpoint and record type. Document any output and implementation differences; record pending if unavailable.
14. With approved negative fixtures, distinguish a no-data answer, a name error and a no-reply observation. Construct a table of observation, hypothesis, next safe test and escalation owner; no fault injection outside the disposable lab.
15. Given a files override and direct DNS response that disagree, collect independent system and DNS-path evidence and design an application diagnosis handoff to Lesson 08 or subsequent HTTP lessons. Do not infer that either endpoint is healthy from address data alone.

For any unavailable activity, write the planned command, intended observation and limitation; do not manufacture evidence. Ask for review of your reasoning after attempting the exercises.

## 15. Mastery gate and next lesson

| Capability | Evidence required |
|---|---|
| Conceptual DNS and NSS reasoning | Correctly explain the two lookup paths and resolver roles without notes; distinguish app-specific behavior. |
| Records and calculations | Correctly identify all seven main record types, reverse name construction and TTL arithmetic. |
| Local system lookup | Independent local positive and negative result with exit statuses and scope. |
| Direct DNS diagnostic tools | Actual approved A/AAAA query, response interpretation and tool comparison; negative cases classified correctly. |
| Diagnostic reasoning | Explain one NSS/DNS disagreement and distinguish NXDOMAIN/NODATA/SERVFAIL/no reply; corroborate with fixture or label simulation. |
| Safety and evidence | No unauthorized queries or configuration mutation; time and query bounds, redaction and documented cleanup. |
| Independent verification | Correct record/type/name/address checked against manifest; no claim of service health solely from DNS. |

Suggested file-level gate: satisfy each applicable conceptual and safety criterion, demonstrate the admitted practical activities independently and explain the result. If live DNS tools or the private fixture are unavailable, conceptual understanding can be assessed but the corresponding practical mastery remains pending. No score overrides a missing mandatory practical demonstration or security violation. Remediate the specific gap and repeat only the failed activity in an admitted environment. Reading alone is not mastery.

This lesson feeds into [29 — NetworkManager and nmcli awareness](29-networkmanager-nmcli-and-network-configuration-awareness.md), the next file in original tree order. You will distinguish persistent connection profiles from runtime interface and resolver state. Then [08 — socket and port inspection](../SC02-Sockets-Ports-and-Connectivity-Testing/08-ss-listening-sockets-connections-and-port-inspection.md) extends the diagnostic chain from successful name/address selection to transport-layer evidence. Reuse the evidence in [Lab 01](../Labs/01-interface-route-and-dns-diagnosis.md), and later API/remote-service diagnosis. Do not move to advanced DNS server implementation, dynamic updates, PKI, Kubernetes networking or enterprise DNS security architecture in this foundational lesson.
