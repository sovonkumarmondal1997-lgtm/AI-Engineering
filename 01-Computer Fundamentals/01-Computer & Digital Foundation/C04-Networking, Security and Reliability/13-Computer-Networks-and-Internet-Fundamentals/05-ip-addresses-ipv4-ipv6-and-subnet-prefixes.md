# 05 — IP Addresses, IPv4, IPv6 and Subnet Prefixes

| Curriculum level | Original location |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `13-Computer-Networks-and-Internet-Fundamentals/` |
| File | `05-ip-addresses-ipv4-ipv6-and-subnet-prefixes.md` |

**Learning level:** Beginner to integrated foundational understanding.

**Central question:** How does an operating system represent the destination of an IP packet, and how can we determine which network address range contains that destination?

**Study method:** Convert → predict → draw → calculate → explain → independently verify → correct. Use entry L05 in `learning-notes.md`. All addresses, diagrams, configurations and diagnostic scenarios in this lesson are synthetic (S). They are for reasoning, not live test destinations or instructions to configure a real network. You need only paper, a pen and an optional calculator or existing text editor. No software installation, network requests, packet capture, administrator access, network configuration or cloud spending is required.

## 1. Learning objectives and prerequisite readiness

By the end of this lesson, you should be able to:

- Explain why the Internet layer needs logical addresses in addition to local link-layer identifiers.
- Represent a 32-bit IPv4 address in dotted-decimal and binary notation.
- Represent a 128-bit IPv6 address using hexadecimal groups and expand/compress its text representation correctly.
- Distinguish an address, a prefix, a prefix length, a subnet and an IPv4 subnet mask.
- Explain how the leading bits define prefix membership and how the remaining bits determine the size of an address range.
- Calculate IPv4 network address, last address, total addresses and ordinary usable host range for simple `/24` and `/26` examples.
- Recognize why `/31` and `/32` cannot be interpreted using an unconditional subtraction of two addresses.
- Compare IPv6 addresses against a `/64` prefix without lengthy arithmetic, and recognize that IPv6 does not use IPv4-style broadcast addresses.
- Explain why a network interface can have multiple IP addresses and why matching prefixes is not proof of connectivity.
- Apply address reasoning to service connectivity, cloud subnet diagrams and evidence-based troubleshooting.

### 1.1 Readiness check

| Upstream material | Required knowledge |
|---|---|
| Module 02 — Number Systems and Digital Data Representation | Binary place value, hexadecimal digits, bits, bytes, powers of two. |
| Lesson 01 — Networks, LAN, WAN and Internet | Nodes, links, clients, servers and network interconnection. |
| Lesson 02 — Ethernet, Wi-Fi, Network Interface and MAC Address | Physical/virtual interfaces, local frame delivery and MAC addresses. |
| Lesson 03 — Switches, Routers and Access Points | Local forwarding versus forwarding between IP networks. |
| Lesson 04 — TCP/IP Layer Model and Data Encapsulation | Link versus Internet layer; an IP packet carries addressing information. |

Before proceeding, answer these questions without notes:

1. How many bits are in one byte? In four bytes?
2. What is the decimal value of `00001010`?
3. What is the decimal value of hexadecimal `F`?
4. If a client reaches a remote service through a router, must its first frame carry the remote server's MAC address?

Expected: 8 and 32 bits; 10; 15; no, the local frame normally targets the appropriate next hop. If conversion is difficult, work through section 3 before attempting any subnet arithmetic. If you confuse MAC and IP, revisit lessons 02–04.

### 1.2 Scope boundary

This is an addressing and prefix reasoning lesson, not a course in network administration. Learn simple fixed prefix examples and the mechanisms behind them. Detailed address scopes and loopback are covered in lesson 06; routing and NAT in lesson 07; automatic configuration in lesson 08; DNS in lesson 09. Variable-length subnet design, advanced IPv6 addressing policy, routing protocols, production VPC design and packet capture belong to later curriculum stages. You do not need to memorize classful addressing rules or configure a device.

## 2. Why IP addresses exist

### 2.1 The problem of reaching another network

A switch can deliver a frame within an appropriate local Layer-2 network. But a laptop and an AI inference server may be connected to different networks, separated by many routers. Local link identifiers alone do not express a scalable, hierarchical destination for this journey.

The Internet Protocol (IP) defines a network-layer addressing and packet-forwarding mechanism. An **IP address** is a numeric value interpreted according to an IP version. IP packets contain source and destination addresses. In ordinary unicast communication, the destination indicates the intended receiving IP endpoint; routers consult forwarding information to move the packet toward it.

```text
Synthetic topology: two networks, no NAT or tunneling

  Client A                 Router R                 Server B
  192.168.10.20            interface 1  interface 2 192.168.20.30
        |                  .10.1         .20.1          |
        +--- Network A -------+             +--- Network B ---+
             192.168.10.0/24                   192.168.20.0/24

  IP destination: 192.168.20.30 across both ordinary routed hops
  First frame destination: router's local link identifier
  Second frame destination: server's local link identifier
```

The abbreviated router labels mean `192.168.10.1` and `192.168.20.1`. These are illustrative assignments, not a live network. On a normal routed path without translation or encapsulating tunnels, the destination IP remains the destination while local frame addressing changes at the router. Some IP header fields also change during forwarding, as explained in lesson 04.

### 2.2 Logical address versus physical equipment

IP addresses are associated with network-layer interfaces or logical endpoints, not inherently with the permanent identity of an entire computer. A workstation can use a wireless and wired interface, and a virtual machine can have a virtual adapter. Each can have its own addressing configuration. A single interface can have more than one IP address, including addresses of both IP versions. Addresses can change as the device moves networks or configuration changes. Some special address types can be associated with groups or multiple interfaces; the ordinary unicast examples in this lesson deliberately avoid those complexities.

| Identifier | Main responsibility | Example (synthetic) |
|---|---|---|
| MAC address | Local link-layer delivery on technologies using MAC addresses | `02:00:00:00:00:05` |
| IPv4 address | Network-layer source or destination addressing | `192.168.10.70` |
| IPv6 address | Network-layer source or destination addressing using IPv6 | `2001:db8:1::5` |
| Port number | Transport-layer endpoint context | `443` |
| Hostname | Human/application-friendly name, resolved as appropriate | `api.example` |

A hostname is not an IP address; a port is not part of the IP address; a MAC address is not an IP prefix. IP forwarding does not itself guarantee reliable delivery, service availability, authentication or authorization. Those are distinct responsibilities.

### 2.3 Two versions of IP

IPv4 and IPv6 are distinct versions of the Internet Protocol. Both support the delivery of packets across interconnected networks, but have different address formats and protocol details. Their address lengths are fixed within each version: IPv4 uses 32 bits (4 bytes) and IPv6 uses 128 bits (16 bytes). A prefix never changes that address length.

## 3. Binary, decimal and hexadecimal refresher

### 3.1 Bits and octets

One bit can represent either 0 or 1. An **octet** is exactly eight bits. With eight positions, each having two possible states, there are `2^8 = 256` combinations, representing unsigned values 0 through 255 inclusive.

| Bit position from left | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Place value | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| Example bits | 0 | 1 | 0 | 0 | 0 | 1 | 1 | 0 |

To read `01000110`, add the weights whose bits are 1:

```text
0×128 + 1×64 + 0×32 + 0×16 + 0×8 + 1×4 + 1×2 + 0×1
= 64 + 4 + 2
= 70
```

To reverse the conversion, start with decimal 70. The largest available weight not exceeding 70 is 64; subtract it to get 6. Skip 32, 16 and 8. Use 4, leaving 2; use 2, leaving 0. The selected weights produce `01000110`.

### 3.2 Hexadecimal

Hexadecimal (base 16) uses digits `0`–`9` and `a`–`f` (uppercase is equivalent). Each hex digit corresponds to four bits. Four hex digits therefore represent 16 bits, or two bytes.

| Decimal | Hex | Binary | Decimal | Hex | Binary |
|---:|---|---|---:|---|---|
| 0 | 0 | 0000 | 8 | 8 | 1000 |
| 1 | 1 | 0001 | 9 | 9 | 1001 |
| 2 | 2 | 0010 | 10 | a | 1010 |
| 3 | 3 | 0011 | 11 | b | 1011 |
| 4 | 4 | 0100 | 12 | c | 1100 |
| 5 | 5 | 0101 | 13 | d | 1101 |
| 6 | 6 | 0110 | 14 | e | 1110 |
| 7 | 7 | 0111 | 15 | f | 1111 |

Worked example: hexadecimal `db8` means `0x0db8` when padded to four digits. Its decimal value is `13×256 + 11×16 + 8 = 3512`. Its full 16-bit representation is `0000 1101 1011 1000`. Padding with leading zeros does not change a number. The notation `0x` indicates hex in many programming contexts, but it is not written in an ordinary IPv6 address.

**Check:** Convert 192, 168, 10 and 130 into eight-bit binary. Keep the answers for section 6. The aim is to recognize the structure of an address, not to become a mental arithmetic specialist.

## 4. IPv4 address representation

### 4.1 Dotted-decimal notation

An IPv4 address has four octets. Humans commonly write their decimal values separated by dots. The dots are separators in the text representation, not extra bits in an IP packet.

```text
Decimal:       192      . 168      . 10       . 70
Binary:        11000000 . 10101000 . 00001010 . 01000110
Bit positions: 1 ... 8    9 ... 16   17 ... 24  25 ... 32
               |--------------- 32 bits ----------------|
```

The binary place values reset for each octet when reading the dotted-decimal form. For example, 192 = 128 + 64; 168 = 128 + 32 + 8; 10 = 8 + 2. Combining the four octets gives exactly 32 bits, regardless of how many decimal digits appear on screen.

| Text | Syntactic assessment |
|---|---|
| `192.168.10.70` | Valid ordinary dotted-decimal notation. |
| `192.168.10.256` | Invalid: 256 cannot fit in an octet. |
| `192.168.10` | Missing an octet in standard four-part notation. |
| `192.168.-1.70` | Invalid: negative octet. |
| `192.168.010.070` | Avoid leading zeros; parsers can reject them or interpret legacy notation differently. |

A syntactically correct address is not necessarily assigned, available for a host, safe to contact or globally routable. Those are separate questions. Address-scope categories are the subject of lesson 06.

### 4.2 Address-space size

With 32 bits, the mathematical number of distinct bit patterns is:

```text
2^32 = 4,294,967,296
     = 429 crore 49 lakh 67 thousand 296 (approximately 429.5 crore)
```

This is the size of the raw IPv4 address space, not the count of usable public host addresses. Some addresses have special purposes, some are unavailable for ordinary host assignments, and allocations and network policies impose constraints.

### 4.3 Why hierarchical grouping matters

Imagine a routing system attempting to record every individual destination separately. Address prefixes make it possible to describe a whole range using one entry, when the network topology and routing policy allow it. For example, `192.168.10.0/24` describes a range of 256 consecutive IPv4 values. A router can have forwarding information for that range instead of individual entries for every possible address.

This is the motivation for prefix-based addressing. The destination address remains a full 32-bit value in an IPv4 packet; the prefix is part of addressing and routing configuration, not an extra slash-number field appended to every packet destination.

## 5. CIDR notation, prefixes and subnet masks

### 5.1 Address versus prefix versus subnet

A **prefix** is a fixed sequence of leading bits. A **prefix length** states how many leading bits are fixed. The combination of a canonical base address and prefix length denotes the range of addresses sharing those bits. A **subnet** is a network subdivision associated with addressing configuration; a prefix can describe a subnet, but can also describe an aggregate route or an individual destination.

Classless Inter-Domain Routing (CIDR) uses slash notation to express prefix lengths instead of deriving the boundary from historical fixed address classes.

```text
192.168.10.70/24
|-----------| ||
 IPv4 address  prefix length (decimal count of bits)

Address bits: 11000000 10101000 00001010 | 01000110
               first 24 bits fixed      | last 8 bits variable in the range
```

In an interface configuration, the notation above expresses an individual address with an associated prefix length. The canonical prefix for its range is `192.168.10.0/24`, with every remaining bit set to zero. Both forms are useful, but mean different things. Some software expects a canonical prefix and rejects an address such as `192.168.10.70/24` when used as a network object.

### 5.2 Address length never changes

| Address form | Address length | Prefix length | Remaining bits |
|---|---:|---:|---:|
| IPv4 `/24` | 32 | 24 | 8 |
| IPv4 `/26` | 32 | 26 | 6 |
| IPv4 `/32` | 32 | 32 | 0 |
| IPv6 `/64` | 128 | 64 | 64 |
| IPv6 `/128` | 128 | 128 | 0 |

The general formula is:

```text
Remaining bits h = address length n − prefix length p
Number of bit patterns in prefix = 2^h
```

The slash number is not a count of bytes, devices, routes or available connections. A longer prefix fixes more bits and therefore describes a smaller address range. A shorter prefix fixes fewer bits and describes a larger range.

### 5.3 IPv4 subnet mask

An IPv4 CIDR subnet mask is a 32-bit pattern containing prefix-length consecutive ones followed by zeros. The ones select the fixed prefix bits; zeros correspond to the remaining bits. The mask can be written in dotted-decimal form.

```text
/24 mask: 11111111.11111111.11111111.00000000
          255     .255     .255     .0

/26 mask: 11111111.11111111.11111111.11000000
          255     .255     .255     .192
```

For `/26`, the first three octets contribute 24 ones. The final octet contributes two more. Its mask value is 128 + 64 = 192. The other six bits are zero.

A useful reference for the partially filled octet:

| Prefix bits in that octet | Binary mask | Decimal |
|---:|---|---:|
| 0 | 00000000 | 0 |
| 1 | 10000000 | 128 |
| 2 | 11000000 | 192 |
| 3 | 11100000 | 224 |
| 4 | 11110000 | 240 |
| 5 | 11111000 | 248 |
| 6 | 11111100 | 252 |
| 7 | 11111110 | 254 |
| 8 | 11111111 | 255 |

This table represents contiguous masks. A pattern such as `11110001` is not a valid contiguous CIDR mask. For this lesson, use `/24`, `/26` and awareness of `/31`, `/32`; the rest of the table is a reference, not a requirement to design complex subnet plans.

### 5.4 How prefix matching works internally: bitwise AND

Bitwise AND compares pairs of bits. The output is 1 only if both inputs are 1.

| Address bit | Mask bit | Result |
|---:|---:|---:|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

AND with a mask preserves the selected prefix bits and clears the remaining bits. This produces the canonical base address. If two addresses, each masked with the **same** chosen mask, yield the same base, they belong to the same mathematical prefix. This statement does not establish that they can exchange traffic.

Operating systems maintain interface and routing information. In an ordinary IPv4 LAN with a connected route matching the configured subnet, the host typically attempts local delivery for a destination in that prefix. Destinations outside that connected range normally need another route, often via a gateway. Actual forwarding decisions also account for other routes, policies and neighbor resolution. IPv6 on-link determination has its own rules, introduced in section 10. Do not equate the arithmetic test with the whole network decision.

## 6. Worked IPv4 subnet example — `/24`

### 6.1 Problem

Determine the canonical prefix and ordinary host range for the synthetic interface address `192.168.10.70/24`.

**Step 1 — Count remaining bits.** `32 − 24 = 8`.

**Step 2 — Calculate address count.** `2^8 = 256`.

**Step 3 — Find the base with the mask.** The last octet is cleared.

```text
Address: 11000000.10101000.00001010.01000110
Mask:    11111111.11111111.11111111.00000000
AND:     11000000.10101000.00001010.00000000
Base:    192     .168     .10      .0
```

**Step 4 — Find the last address.** Keep the first 24 bits; set the last eight to 1. The result is `192.168.10.255`.

**Step 5 — Interpret under the conventional IPv4 broadcast-capable subnet model.** The all-zero remaining part denotes the network address; the all-one remaining part denotes the subnet-directed broadcast address. Neither is normally assigned to an ordinary unicast host on this subnet.

| Item | Result |
|---|---|
| Interface address | `192.168.10.70/24` |
| Mask | `255.255.255.0` |
| Canonical prefix | `192.168.10.0/24` |
| Full address range | `192.168.10.0`–`192.168.10.255` |
| Total addresses | 256 |
| Conventional network address | `192.168.10.0` |
| Conventional broadcast address | `192.168.10.255` |
| Ordinary host range | `192.168.10.1`–`192.168.10.254` |
| Ordinary host address count | 254 |

```text
.0           .1 ............ .70 ............ .254          .255
network      |---------- ordinary host range ---------|    broadcast
```

This is a calculation of the conventional range, not a guarantee that every ordinary address is free to use. For example, a router, another interface or a cloud provider may reserve or already use some addresses. Directed broadcast forwarding is also subject to network policy; no broadcast transmission is required here.

### 6.2 Membership comparison

Do `192.168.10.70` and `192.168.10.100` share `192.168.10.0/24`? Yes: the first three octets match the prefix and all possible final octets belong to the range. Does `192.168.11.70` share it? No: the third octet differs within the fixed first 24 bits.

Note the distinction: `192.168.10.0` and `.255` are also members of the mathematical range, even though they are not ordinary host addresses of this particular subnet. Membership and assignability are separate checks.

## 7. Worked IPv4 subnet examples — `/26`

### 7.1 Why the boundary moves inside an octet

For `/26`, the first 26 bits are fixed. Unlike `/24`, this includes the first two bits of the last octet. The six remaining bits vary, producing 64 addresses in each aligned block.

```text
Last octet:  p p | h h h h h h
             2        6 bits
Possible prefix values within 192.168.10.0/24:

00 | xxxxxx  →   0–63
01 | xxxxxx  →  64–127
10 | xxxxxx  → 128–191
11 | xxxxxx  → 192–255
```

Here `p` denotes a prefix bit and `h` denotes a remaining bit; `x` means either 0 or 1. A `/24` range contains exactly four aligned `/26` ranges because two additional fixed bits have four possible combinations. This simple partition is used only to understand boundaries, not as an advanced network design exercise.

| Canonical `/26` prefix | Last-octet range | Ordinary host last octets | Broadcast last octet |
|---|---|---|---:|
| `192.168.10.0/26` | 0–63 | 1–62 | 63 |
| `192.168.10.64/26` | 64–127 | 65–126 | 127 |
| `192.168.10.128/26` | 128–191 | 129–190 | 191 |
| `192.168.10.192/26` | 192–255 | 193–254 | 255 |

### 7.2 Guided example 1 — `192.168.10.70/26`

This is the required roadmap example. Start with decimal 70 and its binary form `01000110`.

```text
Last octet address:  01 | 000110  (70)
Last octet mask:     11 | 000000  (192)
AND result:          01 | 000000  (64)
Last address:        01 | 111111  (127)
```

The upper 24 bits stay `192.168.10`. The first two bits of the final octet are `01`, so the address is inside the block that starts at 64.

| Item | Answer |
|---|---|
| Prefix length | 26 bits |
| Remaining bits | 6 |
| Mask | `255.255.255.192` |
| Canonical prefix | `192.168.10.64/26` |
| Full range | `192.168.10.64`–`192.168.10.127` |
| Total addresses | `2^6 = 64` |
| Ordinary first host | `192.168.10.65` |
| Ordinary last host | `192.168.10.126` |
| Broadcast | `192.168.10.127` |
| Ordinary host count | `64 − 2 = 62` |

The individual address `.70` is neither the first nor the last value in this block. It is an ordinary host candidate in the conventional model.

### 7.3 Guided example 2 — `192.168.10.130/26`

Convert the final octet: 130 = 128 + 2 = `10000010`.

```text
Address:       10 | 000010  (130)
Mask:          11 | 000000  (192)
Network:       10 | 000000  (128)
Last address:  10 | 111111  (191)
```

The correct network prefix is `192.168.10.128/26`, with full range `.128`–`.191`, ordinary host range `.129`–`.190`, and broadcast `.191`. Total addresses = 64; ordinary host count = 62. These addresses do **not** share the same `/26` prefix as `.70`, even though both addresses begin with the same three decimal octets.

### 7.4 Arithmetic shortcut and independent cross-check

For `/26` the final octet is the varying octet. The block size is `256 − 192 = 64`. To locate the block containing a final-octet value `x`, divide by 64 and take the integer part (round down), then multiply by 64:

```text
base = floor(x / 64) × 64
last = base + 64 − 1

x = 70:  floor(70 / 64)  = 1 → base 64, last 127
x = 130: floor(130 / 64) = 2 → base 128, last 191
```

`floor` here means rounding down to an integer, not rounding to the nearest integer. This shortcut works for the stated final-octet boundary. The general reliable method remains applying the mask and setting the remaining bits to zero or one. Do not blindly apply `256 − mask` to the whole dotted address or assume every prefix ends within the fourth octet.

### 7.5 Membership versus same leading decimal digits

Compare candidate addresses using the chosen prefix `192.168.10.64/26`:

| Candidate | In prefix? | Reason |
|---|---|---|
| `192.168.10.64` | Yes | First value in range; conventional network address. |
| `192.168.10.100` | Yes | 100 is between 64 and 127. |
| `192.168.10.127` | Yes | Last value in range; conventional broadcast. |
| `192.168.10.128` | No | Start of next block. |
| `192.168.11.70` | No | First 24 bits already differ. |

The address `.70` can be considered a member of many different prefixes simultaneously, including `192.168.10.0/24` and `192.168.10.64/26`. The prefix length defines which range you are discussing. There is no single inherent subnet mask encoded in the address `192.168.10.70` itself.

## 8. Address-count formulas and important exceptions

### 8.1 General mathematics and conventional IPv4 usage

For IPv4 prefix length `p` between 0 and 32 inclusive:

```text
h = 32 − p
Total address patterns = 2^h
```

For a normal broadcast-capable IPv4 subnet with at least two remaining bits, the familiar ordinary host-address calculation is:

```text
Ordinary host count = 2^h − 2
```

The subtraction reflects reserving the conventional network and broadcast addresses. It is not a universal IP formula and is not a promise about actual allocations. In particular, special-use ranges and infrastructure reservations can reduce the set of addresses assignable in a particular environment.

| IPv4 prefix length | Remaining bits | Total address patterns | Typical interpretation (context matters) |
|---|---:|---:|---|
| `/24` | 8 | 256 | 254 ordinary host candidates on a conventional subnet |
| `/26` | 6 | 64 | 62 ordinary host candidates |
| `/30` | 2 | 4 | 2 ordinary host candidates |
| `/31` | 1 | 2 | Both can represent endpoints on an appropriate IPv4 point-to-point link |
| `/32` | 0 | 1 | A single IPv4 address; often a host route or exact-match prefix |

For `/31` the special point-to-point addressing rules allow the two values to be endpoint addresses without the conventional network/broadcast subtraction. This does not authorize assigning arbitrary `/31` prefixes to shared LANs. `/32` specifies exactly one address; `2^0 − 2 = −1` is not a meaningful host count. `/0` mathematically matches all addresses of the family and is commonly used for the default route, not a claim that the entire address space is one directly connected subnet.

### 8.2 Range calculation as an engineering sanity check

For any ordinary IPv4 `/26` block, verify `last − first + 1 = 64` within the final octet. For the example `.64`–`.127`, the count is `127 − 64 + 1 = 64`. The `+1` includes both endpoints. For its ordinary range `.65`–`.126`, `126 − 65 + 1 = 62`. The formulas and inclusive counting agree.

### 8.3 Classful addressing awareness only

Historical Class A, B and C schemes had characteristic network boundaries. Modern prefix-based reasoning must use the actual supplied prefix length rather than guess from the first octet. For example, an address starting with `192` does not necessarily have a `/24` configuration. The `/26` examples demonstrate why that old shortcut is unsafe. You do not need to memorize historical class ranges for this lesson.

## 9. IPv6: a larger address space and different notation

### 9.1 Why IPv6 was introduced

IPv4 has a finite address space, while networks, devices and services have grown considerably. IPv6 expands the address length to 128 bits and introduces an updated IP protocol architecture. A larger address space permits more generous hierarchical allocations and more addressing flexibility. IPv6 is not merely a longer string for an IPv4 packet, and supporting IPv6 at one component does not prove end-to-end IPv6 connectivity.

```text
IPv4:  4 × 8-bit octets  = 32 bits  = 4 bytes
IPv6:  8 × 16-bit groups = 128 bits = 16 bytes
```

The mathematical number of IPv6 address bit patterns is `2^128`, approximately `3.40 × 10^38`. IPv6 has four times as many address bits, but `2^96` times as many raw address patterns as IPv4. The difference is exponential rather than a factor of four. Not all bit patterns are ordinary global unicast addresses. Do not interpret the theoretical number as a count of reachable computers.

### 9.2 Reading full hexadecimal notation

A full IPv6 address in ordinary hexadecimal notation consists of eight 16-bit groups separated by colons. Each group can be written as four hexadecimal digits. These groups are sometimes informally called hextets.

```text
2001:0db8:0001:0000:0000:0000:0000:0005
 |    |    |    |    |    |    |    |
 16   16   16   16   16   16   16   16 bits
```

Eight groups × four hex digits = 32 hex digits. Each represents four bits: 32 × 4 = 128 bits. Colons are text separators, not bits in the address. IPv6 also supports particular mixed hexadecimal/dotted-decimal forms; those are outside the required depth here.

### 9.3 Abbreviation rules

IPv6 has multiple valid textual representations of the same numeric address. Two basic shortening rules are essential:

1. Remove leading zeros inside an individual group. For example, `0db8` becomes `db8`, `0001` becomes `1`, and `0000` becomes `0`. A trailing zero is not a leading zero: `0010` becomes `10`, not `1`.
2. Use `::` to represent a run of one or more complete zero groups in valid IPv6 syntax. It can appear only once in an address, because otherwise the number of zeros in each omitted run would be ambiguous.

For consistent, canonical text, use lowercase hex, remove leading zeros, compress the longest run of at least two all-zero groups, and choose the first run if longest runs tie. Do not compress just one zero group in canonical form, although the broader valid syntax allows it. These formatting choices do not change the address's numeric value.

Worked example:

```text
Full:                   2001:0db8:0001:0000:0000:0000:0000:0005
Leading zeros removed:  2001:db8:1:0:0:0:0:5
Zero run compressed:    2001:db8:1::5
```

### 9.4 Expand a compressed IPv6 address

Problem: expand `2001:db8:1::5`.

- Left of `::` there are three explicit groups (`2001`, `db8`, `1`).
- Right of `::` there is one explicit group (`5`).
- Four groups are explicit, so `8 − 4 = 4` all-zero groups are omitted.
- Insert those groups and pad all groups to four digits.

```text
2001:0db8:0001:0000:0000:0000:0000:0005
```

Second example: `2001:db8::a:0:1` contains five explicit groups (two left, three right), so it omits three zero groups. Its full form is `2001:0db8:0000:0000:0000:000a:0000:0001`.

| Text | Assessment |
|---|---|
| `2001:db8:1::5` | Valid compressed address |
| `2001:0DB8:0001:0000:0000:0000:0000:0005` | Same numeric address in valid noncanonical full notation |
| `2001:db8::1::5` | Invalid: two compression markers |
| `2001:db8:zz::1` | Invalid: nonhexadecimal digits |
| `2001:db8:1:2:3:4:5:6:7` | Invalid: nine explicit groups |
| `2001:db8:00001::5` | Invalid: more than four hex digits in one group |

All IPv6 values beginning `2001:db8:` in these examples are from documentation space. They are not live test addresses.

## 10. IPv6 prefix membership and `/64` reasoning

### 10.1 The first 64 bits

IPv6 prefix notation uses the same general idea of counting fixed leading bits. In the commonly used `/64` subnet model, the first four 16-bit groups contain 64 bits. The remaining four groups contain 64 bits.

```text
2001:0db8:0001:0000 | 0000:0000:0000:0005
     first 64 bits | remaining 64 bits
       prefix      | remainder

Canonical prefix: 2001:db8:1::/64
```

For a standard `/64` example, the remaining 64 bits often represent the interface identifier within the subnet. Do not assume that all IPv6 prefixes use `/64`, all interface identifiers are derived from MAC addresses, or every prefix denotes a directly connected link. A `/128` prefix describes one IPv6 address. Other prefix lengths exist; detailed IPv6 design and special cases are deferred.

### 10.2 Required comparison — `2001:db8:1::5` and `2001:db8:1::9`

Expand before comparing:

```text
A: 2001:0db8:0001:0000 | 0000:0000:0000:0005
B: 2001:0db8:0001:0000 | 0000:0000:0000:0009
   <--- identical --->   <--- may differ --->
       first 64 bits
```

Both are in `2001:db8:1::/64`. They have distinct full 128-bit addresses because the last group differs. Now compare `2001:db8:1:1::5`:

```text
C: 2001:0db8:0001:0001 | 0000:0000:0000:0005
```

C differs in the fourth group, which lies within the first 64 bits. It is outside the chosen `/64` prefix and belongs to `2001:db8:1:1::/64` instead. Comparing only the first three groups would miss this boundary.

### 10.3 Address counts are not host counts

The mathematical size of an IPv6 `/64` range is `2^(128 − 64) = 2^64 = 18,446,744,073,709,551,616` bit patterns. Its first address is `2001:db8:1::`, and its last is `2001:db8:1:0:ffff:ffff:ffff:ffff`. IPv6 does not have broadcast addresses; it provides multicast mechanisms for group delivery. Consequently, the IPv4 subnet formula `2^h − 2` must not be transplanted to IPv6. Some IPv6 values and interface identifier patterns have special meanings or allocation restrictions, and practical device capacity is limited by equipment and policy. The raw count is not a count of deployable hosts.

### 10.4 Mathematical membership versus on-link reachability

A prefix comparison is arithmetic. For IPv6, an address and its prefix relationship do not by themselves establish that other members of the prefix are on the same reachable link. A host uses appropriate on-link and routing information obtained from configuration and mechanisms such as Router Advertisements. Neighbor Discovery supplies additional information for local communication. Those mechanisms are developed later in lessons 07 and 08. IPv4 forwarding also depends on configured routes and the actual link, not just numeric comparison.

The following statements are deliberately different:

- A and B share the first 64 bits (verified by calculation).
- A and B have an authorized, usable route between them (requires configuration evidence).
- A can reach B's listening application (requires service-level evidence).

The first statement is not sufficient to prove either of the others.

### 10.5 Beyond whole-group boundaries (recognition only)

A prefix can end inside a hex group, just as an IPv4 `/26` ends inside an octet. Do not compare a fixed number of printed characters unless the boundary corresponds to those bits. For this module, comparing `/64` groups is sufficient; more complex IPv6 prefix arithmetic is deferred. The general rule remains comparison of the first `p` binary bits.

## 11. Network interfaces, address configuration and engineering applications

### 11.1 One interface, multiple addresses

```text
Synthetic host H
  |
  +-- interface A (e.g. physical Ethernet)
  |     IPv4: 192.168.10.70/26
  |     IPv6: 2001:db8:1::5/64
  |     IPv6: 2001:db8:1::9/64
  |
  +-- interface B (e.g. virtual adapter)
        IPv4: 192.168.20.30/24
```

The example illustrates multiple addresses, not a recommended configuration. A dual-stack host can support IPv4 and IPv6 simultaneously. An interface can also have multiple addresses within one version, including addresses with different roles or lifetimes. The OS chooses a source address and outgoing path according to available configuration and routing behavior. The exact selection policies are beyond this lesson.

A virtual machine or container may use an interface in a distinct network environment. The same numerical private address may occur in separate isolated networks, and overlapping ranges can complicate integration when those networks need to communicate. An IP address is not a permanent globally unique device serial number or a reliable user identity.

### 11.2 IPv4 versus IPv6 comparison

| Dimension | IPv4 | IPv6 |
|---|---|---|
| Address length | 32 bits | 128 bits |
| Ordinary representation | Four decimal octets | Eight hexadecimal groups, optionally compressed |
| Prefix lengths | 0–32 | 0–128 |
| Common example here | `/24`, `/26` | `/64` |
| One-address prefix | `/32` | `/128` |
| Broadcast | Defined for appropriate IPv4 contexts | No IP-layer broadcast; multicast exists |
| Conventional host-count shortcut | Sometimes `2^h − 2` | Do not use IPv4 subtraction rule |
| Interface addressing | One or multiple IPv4 addresses possible | Multiple IPv6 addresses common |

An application may be reachable over one IP version but not another. Supporting both means checking both address families, routes, policies and service behavior rather than assuming equivalence. An IPv6 address is not automatically encrypted or safer merely because of the protocol version.

### 11.3 Practical engineering examples and trade-offs

| Situation | Why this lesson matters | Boundary or trade-off |
|---|---|---|
| Cloud subnet design | Estimate address-range size and recognize subnet boundaries. | Provider reservations, quotas, connectivity and address assignment policy affect practical capacity. |
| Backend API client | Interpret a destination address and identify the relevant address family. | A correct IP does not imply an open port or working application. |
| Data pipeline | Reason about reachability between a database network and processing workers. | Identical-looking addresses in isolated networks can require deliberate integration design. |
| Kubernetes and virtual machines | Understand why a host can have several addresses and virtual interfaces. | Workload addressing and overlays have additional mechanisms, taught later. |
| AI inference infrastructure | Understand the destination addresses of inference endpoints and workers. | Address prefixes organize connectivity; they do not replace authorization or traffic policy. |
| Inventory and observability | Distinguish address, prefix length, interface, version and evidence timestamp. | Never treat an IP as definitive identity or publish internal addressing details unnecessarily. |

A larger IPv4 prefix range (shorter prefix length) offers more mathematical address values. A smaller range can support finer network organization, but may provide too few addresses after reservations. Prefix-based segmentation alone does not enforce a security boundary. Network isolation requires the appropriate routing, forwarding and policy controls. These engineering trade-offs explain why address planning matters; they are not instructions to redesign a real network.

## 12. Evidence-based troubleshooting and guided practical activity

### 12.1 Diagnostic reasoning without changing configuration

An address-related symptom is a starting point, not a confirmed cause. Work from the exact observed or supplied configuration and compare the intended address family and prefix. In later laboratories, read-only diagnostic tools will help gather that evidence. This lesson uses only supplied synthetic cases so it is safe on Windows, Linux, macOS or without a computer.

| Supplied symptom (S) | Plausible hypothesis | Safe next reasoning step | Not established |
|---|---|---|---|
| A purported IPv4 address contains 300 | Input or notation error | Check the four octets and allowed range. | The state of the actual network. |
| A and B share the first three decimal octets but use `/26` | They could belong to different ranges | Compute both canonical prefixes using the same mask. | That either host is misconfigured. |
| A and B are in the same mathematical range but a request fails | Link, neighbor resolution, policy or application issue | Check intended topology and distinguish address evidence from service evidence. | That the prefix caused the failure. |
| The same IPv6 address appears in long and short forms | Representation difference | Expand both to eight groups and compare. | Two distinct interfaces or devices. |
| An interface is described as having both IPv4 and IPv6 addresses | Dual-stack configuration is possible | Classify the two families separately. | That both families have usable remote routes. |
| Two different environments use overlapping IPv4 ranges | Possible addressing conflict during interconnection | Compare their intended isolation and routing context. | That isolated networks currently have a conflict. |

Keep a diagnostic record with the observation, expected result, interpretation, alternative hypothesis and safe next check. Mark the calculations and supplied configurations as synthetic (S). If a future authorized live observation is unavailable, mark it U (unavailable); do not silently substitute synthetic data and label it O (observed). An inferred mechanism should be marked I (inferred), not captured data. Redact real assigned IPs, interface names that reveal organizational details and unrelated configuration when sharing evidence.

### 12.2 Guided exercise — Trace two address ranges on paper

**Purpose:** Practise identifying prefixes and distinguishing address membership from delivery and service availability. This is a lesson-level activity, not the later `Labs/` guided laboratory or assessed project.

**Tools:** paper or a private plain-text editor and an optional calculator. Do not ping, browse, scan, create a server, run networking commands or configure the example addresses. No OS-specific procedure is required.

Synthetic topology:

```text
  Network A: 192.168.10.64/26            Network B: 192.168.10.128/26

 A1 .70     A2 .100        Router         B1 .130     B2 .190
    |          |           .65 | .129       |           |
    +----------+---------------+ +----------+-----------+
       Switch A                R              Switch B
```

Each abbreviated IPv4 label begins `192.168.10.`. Assume each network is a separate ordinary broadcast-capable LAN, router interfaces are assigned as shown, the relevant connected routes exist, and no NAT is present. Do not assume the router has additional routes or that all traffic is allowed.

**Procedure:**

1. Convert the final octets of A1 and B1 into binary. Underline the first two bits of each final octet.
2. Calculate the mask, range, first and last ordinary host and broadcast for both prefixes.
3. Determine which devices belong to A's prefix and which belong to B's. Include the router interfaces, not the router as a single undifferentiated address.
4. Predict whether A1-to-A2 communication is a local-link delivery or a routed delivery in the stated topology. Repeat for A1-to-B1.
5. Explain whether a destination `.127` is a member of A's prefix and whether it is a normal unicast host candidate there.
6. Redraw the topology with `2001:db8:1::/64` and `2001:db8:1:1::/64` as two hypothetical IPv6 ranges. Use endpoints `2001:db8:1::5`, `2001:db8:1::9`, and `2001:db8:1:1::5`. Expand them and compare their first four groups.
7. Record what is known from arithmetic and the supplied assumptions, what is inferred, and what would require authorized live evidence.

**Expected reasoning:** A1 = `01000110`, B1 = `10000010`. Network A ranges from `.64`–`.127` with ordinary hosts `.65`–`.126`. Network B ranges from `.128`–`.191` with ordinary hosts `.129`–`.190`. Each contains 64 bit patterns. A1, A2 and router `.65` are in A; B1, B2 and router `.129` are in B. Under the stated conventional topology, A1-to-A2 is on-link and A1-to-B1 uses the router. The `.127` value is a member of A's prefix but is its conventional broadcast address. The addresses `2001:db8:1::5` and `2001:db8:1::9` in the first range share the first 64 bits; the address containing fourth group `1` is in the other prefix. Successful delivery is not an observed result and is not proven by the worksheet.

**Deliverable:** In entry L05 of `learning-notes.md`, write the two binary conversions, a table of the two IPv4 ranges, the three expanded IPv6 addresses, a labelled topology diagram and a short paragraph describing why a shared prefix is not enough to prove connectivity. Mark every example S; record any misconception and how you corrected it.

## 13. Independent practice

Attempt the tasks without copying worked solutions. Show your reasoning, not only the final address. Use paper or an existing calculator; all tasks are synthetic and require no live network.

### Task 1 — Address representation

Convert decimal 172 and 203 to eight-bit binary. Convert `11100100` back to decimal. Convert hexadecimal `00af` into decimal and 16-bit binary. Explain why an IPv4 octet cannot contain decimal 256.

### Task 2 — IPv4 `/24` reasoning

For `192.0.2.45/24`, find the mask, base, last address, conventional ordinary host range and total count. Test membership of `192.0.2.254`, `192.0.2.255` and `192.0.3.45`. Separate mathematical membership from ordinary assignability. These are documentation examples only.

### Task 3 — IPv4 `/26` boundary arithmetic

For `192.168.50.205/26`, calculate the base and last address twice: first by binary AND, then with the final-octet block-size shortcut. Find the host range and count. Test `192.168.50.191`, `192.168.50.192` and `192.168.50.250` against that prefix.

### Task 4 — Same address, different prefixes

For the pair `192.168.25.63` and `192.168.25.64`, compare membership under `/24` and `/26`. Explain why their roles differ between those two prefix lengths in a conventional broadcast-capable subnet. Neither address should be configured based on this paper exercise.

### Task 5 — Formula boundaries

Find the raw number of addresses in `/24`, `/26`, `/30`, `/31` and `/32` IPv4 prefixes. Explain the point-to-point exception and what a one-address prefix means. Then answer: does a `/26` cloud subnet guarantee exactly 62 usable virtual machine addresses?

### Task 6 — Expand and compress IPv6

Expand `2001:db8:abcd::2` to eight four-digit groups. Compress `2001:0db8:0000:0000:000a:0000:0000:0001` canonically. Explain why `2001:db8::a::1` is invalid. Convert `00af` into its shortened hex group, and explain why `00a0` must not become `a`.

### Task 7 — IPv6 prefix comparison

Compare these values against `2001:db8:2:10::/64`:

- `2001:db8:2:10::1`
- `2001:0db8:0002:0010:0000:0000:0000:0002`
- `2001:db8:2:11::1`

Write their first four groups in full, identify members and explain why the count of raw address patterns is not a count of reachable services. Note that `10` here is hexadecimal (decimal 16).

### Task 8 — Engineering investigation

A supplied inventory shows Worker A with `192.168.50.65/26` and Worker B with `192.168.50.130/26`. A teammate claims: “The first three numbers match, so they are on the same subnet. The failed inference request proves a router is broken.” Write a four-sentence response: correct the prefix assertion; name the two canonical ranges; explain the limits of the failure evidence; and describe the next safe information to request from an authorized operator. Then explain why the presence of an IPv6 address on Worker A would not resolve the question by itself.

### 13.1 Answer and reasoning guide

Read only after attempting the exercises. If an answer is incorrect, repeat with a new example and document the correction.

**Task 1:** 172 = 128 + 32 + 8 + 4 = `10101100`. 203 = 128 + 64 + 8 + 2 + 1 = `11001011`. `11100100` = 128 + 64 + 32 + 4 = 228. `00af` = 10×16 + 15 = 175, or `0000000010101111`. Eight bits represent values 0–255, so 256 needs a ninth bit.

**Task 2:** Mask `255.255.255.0`; base `192.0.2.0/24`; last `192.0.2.255`; total 256; ordinary range `192.0.2.1`–`192.0.2.254`. `.254` and `.255` are both members, but `.255` is conventional broadcast rather than an ordinary unicast host candidate. `192.0.3.45` is outside the prefix.

**Task 3:** 205 = `11001101`. Mask `11000000` leaves `11000000` (192) after AND. `floor(205/64) = 3`; `3×64 = 192`. Last = 192 + 63 = 255. Prefix `192.168.50.192/26`; ordinary host range `.193`–`.254` (62 addresses). `.191` is outside, `.192` belongs but is the network address, `.250` belongs and is in the ordinary host range.

**Task 4:** Both are within `192.168.25.0/24` and both are ordinary host candidates in that conventional `/24`. Under `/26`, `.63` is the last address of `.0/26`, while `.64` is the first of `.64/26`. They are in separate `/26` ranges, and their respective conventional roles are broadcast and network. The address alone does not determine these roles.

**Task 5:** Raw counts 256, 64, 4, 2, 1 respectively. Both `/31` values can be endpoints on suitable point-to-point links; `/32` is an exact one-address range. A cloud subnet may reserve additional addresses or impose other restrictions, so 62 is not a guaranteed cloud host capacity.

**Task 6:** Expanded form: `2001:0db8:abcd:0000:0000:0000:0000:0002`. Canonical compression of the second value: `2001:db8::a:0:0:1` (two zero runs of length two; choose the earlier run). The third expression is invalid because there are two `::` markers. `00af` becomes `af`; `00a0` becomes `a0`. Removing a trailing zero would change the value.

**Task 7:** First four groups of A and B are `2001:0db8:0002:0010`, matching the specified prefix. C has `2001:0db8:0002:0011` and does not match. The `/64` describes `2^64` patterns, not an actual population or guarantee of network or application reachability.

**Task 8:** A is in `192.168.50.64/26` and B in `192.168.50.128/26`; they do not share a `/26`. The failed request is a symptom that may arise from route, link, security policy, endpoint or application problems. Request a redacted, read-only report of intended topology, relevant configured routes and the application failure class from the authorized operator before drawing conclusions. A's IPv6 address may support a different path, but without B's IPv6 addressing, suitable routing and service information, IPv6 connectivity is not established.

## 14. Common misconceptions and corrections

| Incorrect assumption | Correct reasoning |
|---|---|
| An IP address is permanently built into a computer. | IP addressing is logical; an interface can receive different or multiple assignments. |
| An IP address is the same as a MAC address. | IP addresses support network-layer addressing; MAC addresses support relevant local link-layer delivery. |
| IPv4 addresses are 32 bytes long. | They are 32 bits, or four bytes. |
| The number of decimal digits determines the size of an IPv4 address. | Each octet is eight bits irrespective of its printed decimal length. |
| `/24` means 24 devices or bytes. | It fixes 24 leading address bits. |
| Every IPv4 address starting with 192 has a `/24`. | Use the actual configured or supplied prefix, not historical classes. |
| `192.168.10.70/26` is the canonical network address. | It is an address with prefix length; the canonical range begins at `.64/26`. |
| Addresses beginning with three matching decimal octets are always in the same subnet. | Compare the specified prefix bits; `/26` extends into the fourth octet. |
| The last IPv4 octet always determines the network/host division. | The boundary depends on the prefix length and can occur in other octets. |
| The highest value in every IPv4 prefix is always an unusable broadcast address. | That interpretation applies to conventional broadcast-capable subnet examples, not all prefixes or uses. |
| Always subtract two to calculate the usable addresses. | The shortcut has a specific conventional IPv4 context; `/31`, `/32`, IPv6 and provider reservations require different reasoning. |
| A mathematically valid address is available for assignment. | Address use also depends on purpose, allocation, existing assignments and policy. |
| IPv6 is just a longer IPv4 address. | It is a different IP version with a 128-bit address and different protocol details. |
| `::` can be used more than once. | Only one marker is allowed in a single IPv6 address. |
| All zeros in IPv6 can be deleted. | Remove only leading group zeros or compress complete consecutive zero groups under the proper rules. |
| All IPv6 prefixes are `/64`. | `/64` is common in ordinary IPv6 subnetting, but other lengths exist. |
| IPv6 has broadcast addresses, just like IPv4. | IPv6 uses multicast for relevant group delivery, without IP-layer broadcast. |
| Matching prefix bits proves that two devices can communicate. | It proves range membership. Actual on-link determination, routes, policy and services require separate evidence. |
| IPv6 automatically means encrypted traffic. | Protocol version does not automatically supply application confidentiality or authorization. |

## 15. Knowledge assessment and mastery verification

### 15.1 Closed-notes assessment

1. What problem does an IP address solve, and how does it differ from a MAC address?
2. How many bits and bytes make up IPv4 and IPv6 addresses? Why are their textual lengths different from their binary lengths?
3. Convert `01010101` to decimal and decimal 192 to binary.
4. Explain the difference between address length and prefix length. What does `/26` mean for IPv4?
5. For `192.168.10.70/24`, derive the canonical prefix, mask and ordinary host range.
6. For `192.168.10.130/26`, derive the mask, canonical prefix, full range, broadcast and ordinary host range. Show the last-octet AND operation.
7. Are `.70` and `.130` in the same prefix when both have the first three octets `192.168.10` and use `/26`? Why?
8. Why is the IPv4 `2^h − 2` rule conditional? Give one exception and explain `/32`.
9. Expand `2001:db8:1::5` into eight groups. Why is `::` limited to one occurrence?
10. Explain why `2001:db8:1::5` and `2001:db8:1::9` share a `/64` prefix. Does `2001:db8:1:1::5` share it?
11. What does it mean for one interface to have several addresses? Does the presence of both address versions prove remote connectivity?
12. A request fails between two addresses with matching prefix bits. What is established and what remains to be investigated?

### 15.2 Answer cues

| Question | Essential answer |
|---|---|
| 1 | Network-layer addressing and routing across networks; MAC concerns the relevant local link. |
| 2 | IPv4 32 bits/4 bytes; IPv6 128 bits/16 bytes; dots, colons and digit compression are text formatting. |
| 3 | 85; `11000000`. |
| 4 | Total bits of the address versus leading bits that define a range; `/26` fixes 26 of 32 bits. |
| 5 | `192.168.10.0/24`, `255.255.255.0`, `.1`–`.254` conventional ordinary hosts. |
| 6 | `10000010 AND 11000000 = 10000000` (128); mask `255.255.255.192`, prefix `.128/26`, range `.128`–`.191`, broadcast `.191`, ordinary `.129`–`.190`. |
| 7 | No; `.70` matches `.64/26`, `.130` matches `.128/26`. |
| 8 | Conventional network/broadcast reservation applies only in relevant subnet context; `/31` point-to-point rules allow both endpoints; `/32` represents one address. |
| 9 | `2001:0db8:0001:0000:0000:0000:0000:0005`; a second marker would make group expansion ambiguous. |
| 10 | First four groups are the same for the first two; the third differs in the fourth group. |
| 11 | Addresses may be assigned to one logical interface in one or both families; configuration is not proof of a working remote path. |
| 12 | Membership can be calculated; verify topology, route/on-link information, neighbor resolution, traffic policy and service evidence as appropriate. |

### 15.3 Mastery gate and remediation

Suggested practice target: at least 10 of 12 complete correct answers, with all incorrect answers corrected and reassessed on fresh examples. This is a lesson-level self-check, not the official module acceptance criteria. Regardless of score, do not mark L05 mastered until you can independently complete the following:

- [ ] Distinguish IP address, MAC address, port and hostname.
- [ ] Convert a new IPv4 octet to and from binary.
- [ ] Explain 32-bit versus 128-bit addresses and the meaning of a slash prefix.
- [ ] Derive a `/24` mask, prefix, address range and ordinary host range.
- [ ] Derive a `/26` range using both AND and block boundaries, including the required `.130` example.
- [ ] Distinguish total address patterns from ordinary host candidates and explain `/31` and `/32`.
- [ ] Expand and canonically compress an unfamiliar IPv6 address.
- [ ] Compare two IPv6 addresses under a `/64` and explain the absence of IPv6 broadcast.
- [ ] Explain multiple addresses per interface and why membership does not guarantee reachability.
- [ ] Complete the guided and independent paper activities with correct evidence labels and correct any misconception in L05.

If conversion fails, return to section 3 and upstream module 02. If IPv4 prefix arithmetic fails, return to sections 5–8 and use new final-octet values 31, 95, 160 and 224. If IPv6 expansion fails, return to sections 9–10 and count explicit groups first. If troubleshooting reasoning fails, return to sections 10–12 and lesson 04. Record the failed checkpoint, correction and reassessment result. Do not report any live diagnostic or module laboratory as completed from these paper tasks.

## 16. Summary and next learning boundary

An IP address is a fixed-width network-layer value: IPv4 uses 32 bits and IPv6 uses 128 bits. A prefix describes a shared leading bit pattern. Its length determines the size of the mathematical address range, while address assignment and delivery depend on additional rules and configuration. IPv4 masks and bitwise AND make prefix boundaries explicit. The ordinary host-count rule is conditional, not a universal property of all IP addresses. IPv6 hexadecimal groups and zero compression change textual representation, not address size; a `/64` comparison checks the first 64 bits. Multiple addresses can belong to one interface. An address or prefix alone cannot prove the network path or application works.

Before moving on, solve a new `/26` example and an IPv6 `/64` comparison without notes. Explain your result to yourself using binary or expanded groups rather than merely reciting the answer. Complete L05 in `learning-notes.md`, including your own reasoning, synthetic evidence labels, misconceptions and remaining gaps.

**Next theoretical lesson:** `06-private-public-ip-addresses-loopback-and-localhost.md`. It builds on the address and prefix model to distinguish private, globally routable and special-purpose addresses, loopback, localhost and local service-binding boundaries. Do not assume the address types in that lesson are already mastered or configure a live service at this stage.
