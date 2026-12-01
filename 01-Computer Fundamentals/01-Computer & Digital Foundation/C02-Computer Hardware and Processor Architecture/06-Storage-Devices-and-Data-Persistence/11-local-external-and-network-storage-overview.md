# 11 — Local, external and network storage overview

**Module:** `06-Storage-Devices-and-Data-Persistence/`  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Version:** 1.0 · foundational instructional baseline  
**Depth:** Core — choose access model and placement based on needs; identify latency and failure boundaries. Awareness — DAS, NAS, SAN, file, block and object storage. Deferred — protocol internals, distributed consistency, cloud provisioning and advanced storage administration.  
**Previous:** [10 — RAID, redundancy versus backups awareness](10-raid-redundancy-versus-backups-awareness.md)  
**Next:** [12 — Storage health, SMART and safe capacity planning](12-storage-health-smart-and-safe-capacity-planning.md)

## 1. Introduction and learning objectives

Suppose an AI team has a workstation with an internal SSD, an external USB disk, a shared dataset server and an object-storage service containing model artifacts. All can hold data. They are not interchangeable: the application sees different interfaces, the data crosses different hardware or network boundaries, and failures have different effects. The same underlying SSD technology can support local block storage, a NAS or a remote object service. Choosing a storage architecture is therefore not simply choosing the fastest drive.

A storage deployment describes where storage is located and how the compute system reaches it. An access model describes how a consumer identifies and operates on stored data. A failure domain is a group of components or copies that can be affected by a common failure. These are different dimensions of a design. For example, a removable SSD is directly attached while plugged in; it can be used for a protected offline backup when managed appropriately, but its portability alone does not establish recoverability.

After this lesson you should be able to:

- Classify the five roadmap deployments by connection, access model, application and constraints.
- Explain direct-attached storage (DAS), network-attached storage (NAS) and storage area networks (SANs) at architectural awareness depth.
- Differentiate block addresses, file paths and object keys; identify where the filesystem is managed.
- Draw the request and acknowledgement paths for local, external and remote storage.
- Derive raw network transfer ceilings, convert bits to bytes and decimal to binary units, and distinguish ceilings from application throughput.
- Identify limiting stages, serial request overhead and shared-path contention without inventing measured performance.
- Reason about availability, durability, security, data locality and independent recovery for a small AI workload.
- Complete the paper-based deployment classification and fresh mastery gate safely.

## 2. Prerequisites, notation and safety

### 2.1 Readiness check

| Earlier topic | Question | Expected reasoning |
|---|---|---|
| Client/server foundations | Which component requests a service? | Client requests; server provides a service. |
| 01–02 media | Is network storage a recording medium? | No; a deployment can use HDD, NAND or other media. |
| 03 interfaces | Does a connector guarantee application throughput? | No; negotiated interface and bottlenecks matter. |
| 04 addresses | Is a file offset necessarily a device LBA? | No; filesystem and mapping layers intervene. |
| 06–07 access and metrics | Does more IOPS always mean greater byte throughput? | No; request size and boundary matter. |
| 08 volumes | Is a visible drive letter a physical drive identity? | No; it may identify a volume or mapped share. |
| 09–10 persistence and recovery | Does a successful remote copy prove independent recovery? | No; acknowledgement, retained versions and shared failure domains matter. |

If any answer is unclear, revisit the corresponding topic. Do not memorize the five categories before understanding these dimensions.

### 2.2 Units and evidence

| Symbol | Meaning | Unit / domain |
|---|---|---|
| D | Payload to be transferred | B, MB, GB, MiB or GiB with conversion |
| r | Nominal one-direction raw link rate | bit/s |
| B_link | Ideal raw byte-rate ceiling | B/s |
| B_app | Achieved or stipulated application payload rate | B/s |
| eta | Assumed payload fraction of raw byte rate | 0 < eta <= 1 for a positive transfer |
| b_i | Effective capacity of a serial path stage | B/s at matched payload boundary |
| L | Fixed or per-operation delay in a stated model | s |
| T | Modeled elapsed transfer or response time | s |
| n | Number of requests or concurrent equal-share flows | Positive integer |

1 B = 8 bits; 1 Mbit/s = 10^6 bit/s; 1 Gbit/s = 10^9 bit/s. 1 MB = 10^6 B, 1 GB = 10^9 B, 1 MiB = 2^20 B, 1 GiB = 2^30 B. Capital B represents bytes, lower-case b bits. Link rates are decimal here. A reported 1 Gbit/s link is not 1 GB/s. Use exact bytes when combining binary payloads and decimal link rates.

Use the module's evidence labels: **M** manufacturer-reported specification; **S** synthetic fixture or assumption; **D** mathematically derived expected result; **O** actual permitted observation; **U** unavailable or unverified. All cases in this lesson are S/D unless expressly identified as a manufacturer record. No actual device or network measurement is implied. A nominal link rating and a vendor device rate are not equivalent to application payload rate.

### 2.3 Mandatory activity boundary

Read the safety contract in [Labs/README.md](Labs/README.md). Paper route P is sufficient and equally valid. This lesson does not require a live NAS, SAN, cloud account, external disk, network client or software installation. Do not connect to, mount, scan, probe, benchmark or copy data to any network service for this activity, even if a share name appears in an inventory. Do not attach or unplug devices for a demonstration. Do not create accounts, disclose credentials, expose shares, change access controls, format, partition, repair, create RAID or run a synchronization/power-cut test. No elevated privileges or raw device access. Existing approved local inventory may be read without changes; do not inspect other people's data, production resources or private identifiers. If health, permission or capacity is uncertain, use the paper fixtures. No actual transfer of any of the hypothetical large datasets is required. Safety and evidence vetoes apply.

## 3. Five deployment categories

The following is the original roadmap comparison table. Read the access column first, then compare purposes and constraints.

| Type | How accessed | Useful for | Constraints to investigate |
|---|---|---|---|
| Local internal | Direct attached through host storage stack | boot, active workspace, fast staging | host failure, slot/thermal/capacity limits |
| External direct-attached | e.g., USB enclosure or dock | portable copies, offline backup | cable, bridge, safe eject, physical loss; some health data not passed through |
| Network file storage (NAS) | file operations over network, e.g., SMB/NFS | shared directories, team datasets | permissions, network, remote server, concurrent users |
| Network block storage (e.g., SAN/iSCSI) | remote block device presented to host | volumes for server workloads | network, host/filesystem coordination, remote durability semantics |
| Object storage | object key and API, not ordinary local block access | data lakes, model artifacts, independent copies | API, transfer, requests, access policy, service semantics |

### 3.1 Separate the dimensions

| Dimension | Example alternatives | What it does not establish |
|---|---|---|
| Physical medium | HDD, NAND SSD | Where it is or how clients access it |
| Attachment/location | Internal, external direct-attached, network | File, block or object semantics by itself |
| Transport | SATA, PCIe, USB, Ethernet/IP, Fibre Channel | Guaranteed application payload speed |
| Access model | Block, file, object | Underlying medium or redundancy policy |
| Recovery policy | No copy, mirror, versioned protected backup | A particular interface or physical location |

Direct attachment means storage is connected to the host without a separate network storage service in the data path. Internal SATA/NVMe devices and an external USB enclosure can both be DAS. A local disk may contain a filesystem; an application commonly accesses its files instead of submitting raw block requests. A remote server can itself use DAS internally. NAS and SAN describe different client-facing architectures; a unified storage system can expose both. The categories are not mutually exclusive at every layer. Classify the interface visible at the boundary you are discussing.

## 4. Architectural paths and acknowledgement boundaries

### 4.1 Original roadmap diagram

```text
local:    app -> OS -> local device
external: app -> OS -> USB bridge -> media
network:  app -> client stack -> network -> service -> remote cache/media
```

Read each arrow as a conceptual request path. Payload, errors and acknowledgement can return in the opposite direction. A cache hit can omit some downstream stages. A successful operation at one layer is not proof that all layers completed a durable write. The exact order of queues, caches and firmware varies; these are not wiring diagrams.

### 4.2 Local internal and external DAS

```text
                    host failure domain
+-----------------------------------------------------------+
| App -> local filesystem -> OS block stack -> SATA / PCIe   |
|                                              |            |
|                                           controller      |
|                                              v            |
|                                         internal media    |
+-----------------------------------------------------------+

App -> local filesystem -> OS block stack -> USB host
                                               |
                                         cable / enclosure
                                               |
                                        USB bridge or native
                                         USB controller
                                               v
                                          external media
```

The host usually manages the filesystem for a directly attached disk. The external path introduces a connector, cable, enclosure power supply (where needed) and often a bridge that translates storage commands. Some external devices use a native USB storage controller instead of a separate bridge. Supported transfer mode, cable, host controller, bridge, device firmware, temperature and medium all influence performance. A USB-C connector is a physical connector, not a throughput promise. A bridge can hide health fields or alter command visibility. Do not infer unknown SMART attributes from a missing field. Use ordinary safe-eject procedures when already needed for normal authorized use, never disconnect during active work or a lab demonstration.

Internal storage can provide a convenient boot and active-workspace path without dependence on a remote network service. Slot support, cooling, space, power and the host itself are potential constraints. External storage can make portable or separately stored copies practical; the device may still share the host, power or physical site while attached. Loss or damage in transit and unauthorized access are separate risks. Neither location alone establishes backup protection.

### 4.3 NAS: network file storage

```text
Client A: application -> file client --+
                                        +--> network --> file service
Client B: application -> file client --+                 | filesystem
                                                          | cache / blocks
                                                          v
                                                     remote media
```

Network-attached storage (NAS) supplies file access over a network. Server Message Block (SMB) and Network File System (NFS) are examples of file-access protocols. A client typically requests a named file, a byte range, directory information or other file operations. The server or distributed file service manages the underlying filesystem and mapping to storage. Client caches and remote service caches may both intervene. An operating system may display a mapped share like a local path; the path presentation does not eliminate the network dependency.

A team can share a dataset without manually copying the entire collection to every workstation. Concurrent readers may share network and server resources. Concurrent writers still need applicable file-locking or application coordination; a shared directory is not a transaction system. Permission checks, network availability, service processing, storage capacity, remote media and caching affect outcomes. SMB/NFS details, authentication configuration and locking semantics are deferred. A NAS may use RAID internally; that does not turn its current files into independent historical backups.

### 4.4 SAN: network block storage

```text
Client host: app -> host filesystem -> block layer -> initiator
                                                        |
                                             storage network / fabric
                                                        |
                                            target -> logical volume
                                                        |
                                               remote controller/media
```

A storage area network (SAN) is a network connecting hosts and storage systems, commonly used for block access. A host can be presented a remote logical block device or logical unit (LUN). The host often creates or manages the filesystem above that block device; a database or volume manager may consume blocks through other abstractions. Internet Small Computer Systems Interface (iSCSI) carries SCSI commands over a TCP/IP network; Fibre Channel is another common SAN technology. These are examples, not required installations or protocol lessons.

To the host, a remote block device can look similar to a locally attached disk, but transport, target, path failures and remote acknowledgement semantics remain relevant. If multiple hosts have write access to one logical volume, safe concurrent use requires appropriate shared-disk coordination (for example, a cluster-aware filesystem or exclusive ownership). Ordinary independent filesystems must not be assumed safe for shared writers. Do not mount or format a remote LUN for this lesson. A SAN may enable compute and storage to scale separately, subject to the architecture, but it is not guaranteed faster, cheaper or more durable than local storage.

### 4.5 Object storage: key and API access

```text
Application -> object client / API -> network -> object service
                                                 | key lookup
                                                 | metadata / policy
                                                 | internal storage mapping
                                                 v
                                            backing storage
```

An object is data associated with an identifier and metadata. An object store typically exposes API operations to retrieve or store objects using a key within a namespace (such as a bucket or container). A key resembling `models/run-07/checkpoint.bin` is a synthetic identifier, not evidence of a normal filesystem directory or a locally writable block range. Some systems support directory-like namespaces, range retrievals, multipart uploads, versions or specialized mutation operations; do not assume uniform features across providers. A typical object API is not an ordinary POSIX file interface, and arbitrary in-place writes, atomic rename and locking cannot be assumed. A gateway may present a filesystem-like view but can have different semantics. Learn the actual service contract later.

Object storage can serve large datasets, model artifacts, archived outputs and protected copies. The application must account for transfer, request overhead, authorization, retention policies and service behavior. Object durability claims are tied to a provider's contract and failure model. A second key or bucket under the same destructive credentials is not automatically an independent recovery domain. Versioning, retention, separated authorization and verified restoration must be designed explicitly.

## 5. Access semantics: file, block and object

| Question | Block | File | Object |
|---|---|---|---|
| What identifies data? | Device identity and logical block/range | Filesystem path or file handle, offset | Namespace, object key, sometimes version |
| Typical operations (conceptual) | Read/write logical block ranges | Open/read/write/list/rename subject to protocol | Get/put/list/delete subject to service API |
| Who manages file organization? | Host or consumer, when a filesystem is used | File service (local filesystem or remote server) | Object service manages object namespace; app interprets payload |
| Typical usage | Boot volumes, databases, VM disks | Shared directories, application files | Immutable-style artifacts, datasets, archives |
| Concurrency concern | Exclusive ownership or coordinated sharing | File locks, application-level coordination | Version/precondition/API semantics |
| Durability question | When are device writes committed? | What do sync/close/remote acknowledgements mean? | What does successful API completion guarantee? |

A useful mental experiment: the same 4 KiB of model data can be stored as logical blocks, part of a file or bytes in an object. The consumer's addressing contract changes, not the intrinsic meaning of those bytes. A block address cannot be derived from a file path or an object key without the relevant mapping. A request count at the object API is not a count of underlying NAND or HDD operations. See Topics 04, 06 and 07 for the same distinction at lower layers.

## 6. Network bandwidth mathematics

### 6.1 Derivation of the transfer ceiling

If a raw link can send r bits each second, and 8 bits constitute one byte, the ideal byte rate is:

`B_link = r / 8` (B/s).

For a positive payload D bytes, the ideal transfer-only time at that ceiling is `T_min = D / B_link = 8D / r` seconds. Dimensional check: bytes divided by bytes per second gives seconds. For a single uncompressed payload crossing a specified one-direction link once, actual elapsed time cannot be smaller than that transfer-only bound if the entire payload must traverse the link. Cache hits, compression, deduplication, parallel paths and different counting boundaries can change the actual wire-byte count or effective logical-data rate; do not apply the bound to an unrelated quantity. Do not add opposite-direction capacities to calculate a one-direction copy. A nominal Ethernet data rate is used as a simplified raw ceiling here; exact physical coding and framing overhead depend on the interface and are deferred.

### 6.2 Original roadmap worked transfer ceiling

**Worked transfer ceiling:** 1 Gbit/s link gives `1e9/8=125,000,000 B/s=125 MB/s` before protocol overhead. Sending 2 GB decimal at ideal saturation takes `2e9/125e6=16 s`; actual time includes startup, network overhead, remote processing and competing work. If achieved application rate is 80 MB/s, 2 GB takes 25 s under constant-rate assumption. A local SSD spec of 7000 MB/s cannot override that link constraint. A 10 GiB copy over 100 MiB/s would take `10×1024/100=102.4 s` transfer-only. No cloud account or external storage required.

Step-by-step explanation (D): 1 Gbit/s = 1,000,000,000 bit/s; division by 8 gives 125,000,000 B/s, which equals 125 MB/s, or about 119.209 MiB/s. The stipulated 2 GB payload is 2,000,000,000 B. At the ceiling it takes 16 s. At 80 MB/s it takes 25 s; the stipulated rate is 64% of the raw ceiling, not a measured utilization counter. The difference is 9 s in these models. The previous SSD example's 7000 MB/s (M-N, published sequential read) is a device-side specification, not an application rate across that path. A 10 GiB payload equals 10,240 MiB; at 100 MiB/s it takes 102.4 s. These are transfer-only durations, not a promise of completed durable writes.

| Nominal link (S) | Raw ceiling (MB/s) | Raw ceiling (MiB/s, approx.) | Ideal time for 2 GB (s) |
|---|---:|---:|---:|
| 100 Mbit/s | 12.5 | 11.921 | 160 |
| 1 Gbit/s | 125 | 119.209 | 16 |
| 2 Gbit/s | 250 | 238.419 | 8 |
| 2.5 Gbit/s | 312.5 | 298.023 | 6.4 |
| 10 Gbit/s | 1250 | 1192.093 | 1.6 |

### 6.3 Effective rate and bottlenecks

Let eta be a synthetic application-payload fraction of the raw byte-rate ceiling for an uncompressed transfer. Then `B_app = eta * B_link`. For 1 Gbit/s and eta = 0.8, B_app = 100 MB/s; 3 GB needs 30 s of transfer. This ratio incorporates whatever overhead/limitations are stipulated; do not assign a universal efficiency or interpret it as measured network utilization.

For steady streaming of the same uncompressed payload through a simple serial path with fully overlapping pipeline stages, the sustainable payload rate cannot exceed the slowest effective stage: `B_app <= min(b_source, b_network, b_sink)`. Suppose the source supports 200 MB/s, effective network payload capacity is 100 MB/s and destination supports 60 MB/s. The model ceiling is 60 MB/s; 6 GB requires at least 100 s in this pipelined model. If the destination improves to 200 MB/s, the network becomes the limiting stage at 100 MB/s; the new transfer-only bound is 60 s. These rates are S, not observed specifications. If stages cannot overlap, the elapsed times can add rather than overlap; startup, final synchronization, contention and variable rates can add further delay. For an effective stage not known, record U rather than guessing.

For n simultaneous identical flows sharing one 120 MB/s effective path, equal sharing would allocate 120/n MB/s per flow. Four equal flows receive 30 MB/s each in this ideal model; a 600 MB payload per flow takes 20 s. Total payload is 2400 MB and aggregate rate is 120 MB/s. Equal sharing is an explicit assumption, not a network fairness guarantee. Multiple links or paths cannot automatically be summed; routing, bottlenecks and scheduling matter.

### 6.4 Request latency versus bulk throughput

Latency is elapsed time at a specified boundary; byte throughput is payload per elapsed time. A remote request can include client processing, transmission, network propagation, remote queueing and service, return transmission and client completion. Round-trip time (RTT) is a round-trip network delay at its defined measurement boundary, not a disk service time. A storage request may require multiple exchanges. Cache hits and parallel requests can change the visible timing.

For a deliberately simple serial model with n requests, fixed non-transfer delay L per request and a constant transfer rate B, each request of size s takes `L+s/B`; total `T=nL+D/B`, D=n*s. Assume no overlap, no extra final synchronization, and that L includes all non-transfer costs without double-counting. For 100 requests of 4 KiB, L=2 ms and B=100 MB/s: D=409,600 B; transfer time=0.004096 s; fixed delays=0.2 s; total=0.204096 s. The rate is approximately 489.966 ops/s and 2.007 MB/s. If those bytes could instead be retrieved by one request with the same L, time=0.006096 s. This is an illustration of amortization, not a universal argument for batching: an application may need random small reads, low time-to-first-result or independent updates. Concurrency, saturation and caching from Topic 07 still apply. Never use RTT as the mean application I/O response time for Little's Law without matching boundaries.

## 7. Placement, durability and failure domains

### 7.1 Failure boundary reasoning

```text
Domain A: workstation + its internal SSD + attached USB disk
            | shared power / host access while attached
            v
Domain B: network + file server + its storage
            | potentially shared site / administrators
            v
Domain C: independently administered protected recovery copy
          (separate site/power/credentials as required by threat model)
```

Domain labels are hypotheses, not guarantees. Define the failure first, then determine which components or credentials are shared. A disconnected USB disk may be independent of a host SSD failure yet vulnerable to a fire at the same site. A remote server may survive workstation loss but become unreachable during network failure. A second remote copy can share the same account, site or policy with the primary. Independence is relative to a specified failure, not an intrinsic property of the word remote.

| Failure (S) | Local workspace | Attached USB copy | Remote service | Protected independent copy |
|---|---|---|---|---|
| Workstation SSD fails | May be lost | May survive if separate device | May survive | May survive |
| Workstation power fails | Inaccessible until restored | Typically inaccessible via that host | Other authorized clients may access | May remain recoverable |
| Network path unavailable | Local operations may continue | Local operations may continue | Client access may fail | Recovery may wait for path restoration |
| Mistaken deletion propagates | Current state lost | Depends on copy/version policy | Sync or shared writes can propagate | Earlier valid retained version may survive |
| Shared site destroyed | Vulnerable | Vulnerable if co-located | Depends on service location | Separate suitable site may survive |
| Shared credentials compromised | Access-dependent | Access-dependent | Destructive access may propagate | Separate protected authorization may help |

A copy need not be online to be useful; availability and recoverability are different. RAID within a remote appliance addresses certain member failures, not all errors, disasters or malicious actions. The backup plan should identify version, retention, permission boundaries, expected recovery point, target recovery time and verification. A synchronized folder can replicate mistakes. A checksum can help validate data against a trusted expected value, but it is not a replacement copy.

### 7.2 Remote acknowledgement and safety

A client write may complete after client caching, receipt by a remote service, remote caching or satisfaction of a particular service persistence contract. These points differ by API and configuration. Network failure may occur after the server applied a request but before the client received its result; an ambiguous outcome requires application-aware handling, not blind repetition. A retry policy must account for operations that can change state, but detailed idempotency, distributed transactions and consistency are deferred. No experiments are required. A network mount, returned status or read-back does not alone establish power-loss durability, replication or independent recoverability. Apply Topic 09's acknowledgement-boundary reasoning.

## 8. AI engineering applications and trade-offs

| Workload need | Candidate placement/access | Questions before deciding |
|---|---|---|
| Boot and application runtime | Local internal block device with filesystem | Hardware compatibility, boot support, recoverability |
| Temporary training and preprocessing workspace | Local SSD; possibly staged from remote source | Capacity, read/write mix, temp expansion, recreation cost |
| Large shared dataset | NAS/file service or object API depending on client | Concurrency, network, cache, data layout, permission and version control |
| VM/database volume | Local or remote block service | Exclusive ownership, response-time goals, persistence contract, recovery |
| Versioned model artifacts | Object store or appropriate file service | Identifier/version, integrity, access policy, transfer and requests |
| Checkpoint recovery copy | Independent protected versioned destination | Failure domain, retention, valid version, restore testing and time |

Consider a synthetic small AI team. It needs 20 GB of dataset staging, 8 GB of temporary outputs and 2 GB of checkpoints; all are distinct additional payloads for this simple peak model. That is 30 GB, before logs, metadata, existing files and reserve. If a 1 Gbit/s network supplies dataset bytes at a stipulated 80 MB/s, the 20 GB initial copy alone takes 250 s (4 min 10 s). If the same dataset can be reused locally for five epochs and fits with appropriate headroom, the transfer might be needed once rather than five times; a purely serial repeated-copy model would use 100 GB and 1250 s instead. Training-time savings are not established without actual scheduling and overlap data. A cached or staged copy must be tied to the intended dataset version. If freshness requires refetching, the once-only assumption is wrong. The separate recovery copy is a separate capacity and failure-domain decision; do not count it as free workspace.

Data locality means placing compute and data so required data movement is appropriate for the workload. It can reduce repeated transfers, latency and cost, but can duplicate storage and increase freshness/management obligations. Remote storage can simplify sharing and independent scaling; local storage can avoid dependence on a remote service for active operations. Neither is universally faster. Costs may include provisioned capacity, request count, transfer across boundaries, network infrastructure, replication, backup retention and engineering effort. No provider pricing is assumed. Security questions include least privilege, authenticated access, encryption in transit/at rest as applicable, sensitive-data handling and authorized retention. Do not make data public to simplify access. Protocol configuration, encryption implementation, cloud billing and distributed architecture are deferred.

## 9. Guided paper investigation

**Goal:** make a defensible placement recommendation from supplied synthetic constraints, not provision systems. Tools: paper and calculator only. Duration suggestion: 25–45 minutes, adjustable. No commands or device changes.

1. Copy the original roadmap table into your own notes and cover the answers. Classify each of these descriptions: internal PCIe SSD boot volume; USB enclosure; shared SMB directory; iSCSI-presented disk; model artifact retrieved by key/API. Identify access model, physical/remote boundary, expected owner of file organization and one limiting stage. Draw each path.
2. Compare boot, a large shared dataset, a checkpoint recovery copy and a versioned model artifact. Name a candidate placement, one alternative, the reason for the choice, one failure domain and one uncertainty. In the recovery case distinguish current shared storage from independent retention.
3. Work the original 1 Gbit/s, 2 GB and 80 MB/s examples from scratch. Calculate the 10 GiB at 100 MiB/s case; show unit cancellation. Cross-check each duration by multiplying by its rate to recover the payload.
4. Independent roadmap variant: 100 Mbit/s raw link and 500 MB payload. Calculate the byte ceiling and ideal time, then explain two reasons the actual time might be greater. Explain why a 7000 MB/s SSD specification cannot establish a 7000 MB/s network copy.
5. On paper compare a failure at the host, network, remote service and shared authorization. Identify whether a current copy remains accessible, a previous clean version can be recovered, or the result is unknown. No real restore or copy.
6. Record evidence labels, assumptions, calculations, corrections and the limitations. If a field is not known, label U. No benchmark, access scan or private information is needed.

| Evidence field | Your entry |
|---|---|
| Workload and access requirements | ___ |
| Five deployment classifications and drawings | ___ |
| Raw rate and payload units | ___ |
| Two transfer calculations and cross-checks | ___ |
| Bottleneck assumptions and limits | ___ |
| Failure and recovery domains | ___ |
| Evidence labels and limitations | ___ |
| Safety route and declarations | ___ |
| Corrections and fresh attempt | ___ |

Derived checks: 100 Mbit/s = 12.5 MB/s; 500/12.5 = 40 s. Protocol overhead, contention, startup, remote processing or storage limits can increase time. An ideal file placement choice depends on the workload and contract, so a different reasoned answer may also be valid. The exercise is not measured transfer performance.

## 10. Independent practice — attempt before viewing answers

| ID | Question |
|---|---|
| Q01 | Classify an internal boot SSD, USB HDD, NFS share, iSCSI volume and object key. Explain why medium and access model are separate. |
| Q02 | Draw NAS and SAN paths. Identify the usual filesystem owner in each and one concurrency risk. |
| Q03 | Convert 2 Gbit/s to MB/s and MiB/s. Explain why the result is a ceiling. |
| Q04 | Calculate ideal transfer time for 750 MB over 100 Mbit/s. At 10 MB/s application throughput, how long? |
| Q05 | Transfer 4 GiB at a stipulated 64 MiB/s. Give seconds and payload MiB. |
| Q06 | A 2.5 Gbit/s link has assumed payload fraction 0.72. Find effective MB/s and transfer-only time for 9 GB. |
| Q07 | Source 450 MB/s, effective network 90 MB/s and sink 120 MB/s; find pipelined ceiling and lower bound for 18 GB. If sink becomes 50 MB/s, repeat. |
| Q08 | Three identical concurrent flows share 150 MB/s equally, each copying 1 GB. Find per-flow rate, elapsed time and aggregate payload. |
| Q09 | 200 serial 4 KiB requests at 1 ms non-transfer delay each and 100 MB/s. Calculate total time and compare with one combined request. |
| Q10 | A 12 GB dataset is fetched six times at 60 MB/s, or staged once and reused. Compare network payload and transfer-only duration. State two assumptions. |
| Q11 | Team data is synced between a laptop and NAS with same credentials. Identify three correlated failures and a recovery improvement. |
| Q12 | Propose storage for boot, shared datasets, versioned model artifacts and protected checkpoints. Explain how to handle an ambiguous remote write completion, without running any test. |

### 10.1 Worked solutions

**Q01.** Internal direct-attached block with host filesystem; external DAS block with host filesystem; NAS remote file; network block (SAN-style); object API. NAND and HDD describe media; a network service can use either. A path that appears local may still be remote.

**Q02.** NAS: app → file client → network → server filesystem → backing blocks/media. SAN: app → host filesystem → block client → network → target volume → media. NAS clients must respect file-level/application coordination; SAN hosts must not independently mount one ordinary writable filesystem without coordination. The service may have further internal layers.

**Q03.** 2e9/8 = 250,000,000 B/s = 250 MB/s; /2^20 ≈ 238.419 MiB/s. It is a raw ceiling before further overhead or bottlenecks, not a measurement.

**Q04.** 100e6/8=12.5e6 B/s. 750/12.5=60 s ideal; 750/10=75 s at stipulated application rate. Both use decimal MB.

**Q05.** 4*1024=4096 MiB. 4096/64=64 s. The result excludes startup and final synchronization.

**Q06.** 2.5e9/8=312.5 MB/s; *0.72=225 MB/s. 9000/225=40 s. The fraction is synthetic, not utilization observed on a network counter.

**Q07.** min(450,90,120)=90 MB/s; 18,000/90=200 s. With sink 50, min=50 MB/s; 18,000/50=360 s. Both are lower bounds in the ideal overlapping model, not guaranteed transfer times.

**Q08.** 150/3=50 MB/s; 1000/50=20 s for each; 3000 MB total. Cross-check 3000/20=150 MB/s. Fairness is assumed.

**Q09.** D=200*4096=819,200 B. Transfer=0.008192 s; fixed overhead=200*0.001=0.2 s; total=0.208192 s. One request =0.001+0.008192=0.009192 s if valid as one operation. The comparison assumes identical effective transfer rate and no concurrency, cache or additional metadata work.

**Q10.** Six transfers=72 GB and 72,000/60=1200 s. Staged once=12 GB and 12,000/60=200 s. Difference 60 GB and 1000 s of transfer-only time. Needs sufficient local capacity and unchanged/reusable data version; ignores overlap, costs of local reads and validation.

**Q11.** Examples: accidental deletion propagates through sync, compromised shared credentials affect both copies, site disaster if co-located. Use a protected independent retained version with separate appropriate authorization/site and verify recovery. A NAS RAID configuration alone does not solve these risks.

**Q12.** A reasonable answer is internal boot filesystem, NAS or object storage for shared datasets according to access requirements, versioned object artifacts, and separately protected checkpoint backups. Define acknowledgement and version requirements; if network outcome is ambiguous, consult service/application contract and verify state using approved procedures in actual engineering, not in this lesson. Do not declare failure/success or retry destructive changes blindly. All examples here are S/D.

## 11. Common misconceptions and remediation

| Incorrect assumption | Correct reasoning | Remediation |
|---|---|---|
| NAS is a kind of HDD | NAS is a network file service | Draw a NAS backed by SSDs |
| USB-C means a particular speed | Connector does not guarantee link mode or end-to-end rate | List host, cable, bridge, medium constraints |
| A remote block disk is a NAS share | Block and file contracts differ | Mark filesystem location |
| Object key equals local path | Key/API semantics may differ from filesystem | Compare rename and block update assumptions |
| Network is always slower than local | Workload, topology, caching and resources determine behavior | Compare a slow local HDD and a stipulated fast remote path |
| 1 Gbit/s is 1 GB/s | Convert 8 bits per byte | Recompute 125 MB/s |
| 10 GiB equals 10 GB | Binary and decimal units differ | Convert to bytes before division |
| Peak SSD rate guarantees copy speed | Slowest applicable path stage limits streaming | Recompute a destination bottleneck |
| RTT equals storage response latency | Response includes other processing/queues | Identify matched measurement boundary |
| NAS or remote sync guarantees backup | Version and independent domain required | Draw propagation of a deletion |
| Two remote copies always independent | Credentials, site and service may be shared | State failure model and common dependencies |
| Must connect to a real server to learn | Paper model suffices | Complete classification and arithmetic without access |

## 12. Independent mastery gate

Score each mandatory competency 0 (not demonstrated/incorrect), 1 (partial/guided), 2 (independently demonstrated with correct evidence). Require all three at 2 and both safety/evidence vetoes clear. No measured speed threshold. Leave scores pending until demonstrated. Use [learning-notes.md](learning-notes.md) to retain errors and fresh corrections; if you already saw answers, substitute new numbers and descriptions. Paper P is complete evidence for this topic.

| Mandatory competency | Score-2 evidence | Score |
|---|---|---|
| Classify five deployments | Identify internal, external DAS, NAS, network block and object access; describe limiting stages and interface semantics | Pending |
| Compute two transfer ceilings | Two fresh rates and payloads, explicit units, correct ceiling and time; distinguish effective rate from raw ceiling | Pending |
| Explain one independent failure domain | Specify failure, identify shared dependencies, justify protected recovery copy and limitations | Pending |

Fresh assessment (S): classify these five cases: internal SATA boot drive; portable USB SSD; remote SMB team folder; Fibre Channel-presented block volume; model archive addressed by object key. Draw two paths and identify the filesystem boundary. Compute the raw byte ceilings and transfer-only times for (a) 800 MB over 200 Mbit/s, and (b) 5 GiB over 2.5 Gbit/s. For (b), also compute transfer-only time if the stipulated application rate is 250 MB/s. A local file, a synchronized NAS copy in the same building, and a clean historical copy in a separately administered recovery site exist. Explain what could happen in site loss and accidental deletion with propagated sync; state one uncertainty and one verification step. Explain why a remote acknowledgement is not proof of an independent backup. No actual access or measurements.

<details>
<summary>Derived checks — reveal after independent attempt</summary>

(a) 200e6/8=25,000,000 B/s =25 MB/s; 800/25=32 s. (b) 2.5e9/8=312,500,000 B/s =312.5 MB/s; 5 GiB=5,368,709,120 B. Ideal time=17.179869184 s; at 250 MB/s=21.47483648 s. These are transfer-only estimates. The five classifications match the five roadmap categories in order. The local filesystem manages ordinary internal/external drives and typically host block volumes; the remote file service manages the NAS filesystem, the object service the key namespace. Site loss may affect local and co-located NAS; synchronized deletion can affect both; the separately protected clean historical copy may survive under its stated domain and retention assumptions. Verify the known-good version, trusted manifest/checksum and expected contents conceptually at a safe separate destination. Real availability and durability remain unknown without evidence. All calculations are D. No hardware needed.

</details>

## 13. Summary and handoff

Local and external DAS differ in placement and attachment, not necessarily access semantics. NAS exposes files over a network; SAN commonly presents remote logical blocks; object storage exposes key/API operations. Physical medium, network path, host/service ownership and acknowledgement policy jointly influence performance and persistence. Convert bit rates to byte rates before calculating transfer-only bounds. Raw link ceilings, published media rates and actual application throughput are different quantities. A remote copy is not automatically an independent backup; define failure domains, access controls, historical versions and verified recovery. Use the preceding [RAID lesson](10-raid-redundancy-versus-backups-awareness.md) for failure reasoning and [Labs/README.md](Labs/README.md) for practical limits. The next lesson, [12 — Storage health, SMART and safe capacity planning](12-storage-health-smart-and-safe-capacity-planning.md), will integrate health indicators, workload growth and reserve planning. Do not advance before demonstrating the current mastery gate. Detailed networking, filesystem internals, virtualization, cloud APIs and distributed consistency are deferred to their designated curriculum owners.
