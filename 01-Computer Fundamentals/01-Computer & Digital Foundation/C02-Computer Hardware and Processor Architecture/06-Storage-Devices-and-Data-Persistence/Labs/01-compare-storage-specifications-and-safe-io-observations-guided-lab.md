# Guided laboratory — Compare storage specifications and safe I/O observations

**Version:** 1.0 · instructional baseline  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `06-Storage-Devices-and-Data-Persistence/`  
**Location:** `Labs/01-compare-storage-specifications-and-safe-io-observations-guided-lab.md`  
**Case:** G · guided investigation · paper track P or optional observation track O  
**Depth:** Core reasoning; Awareness of implementation-dependent details; Deferred production benchmarking, storage administration and firmware algorithms.

## 1. Purpose, entry gate and deliverables

An AI engineering team must understand storage capacity and access patterns before staging datasets, saving checkpoints or choosing a recovery strategy. A manufacturer can specify a high read rate, yet an application may wait on small requests, a network or its own processing. A device can report normal health without guaranteeing future reliability. The purpose of this exercise is to reason across these layers, not to obtain a fast benchmark number or to modify a machine.

Complete the twelve theoretical readiness checks, [learning notes](../learning-notes.md), [formative practice](../practice-questions.md) and read the [laboratory orientation](README.md) before proceeding. Revisit the [module README](../README.md) and [project acceptance contract](../Projects/project-acceptance-criteria.md) for scope. This is guided work, not the independent assessment or the project. Keep a separate report in an authorized learning folder. Estimated learning effort: about 2–3 hours, adjustable; optional I/O has a separate 20-second cooperative budget. No time pressure justifies unsafe activity.

At completion, explain HDD versus SSD mechanisms, derive link ceilings and endurance budgets, calculate logical address ranges, compare access patterns, interpret rates at the correct boundary, distinguish unallocated space and available filesystem space, plan capacity and recovery, and produce truthful evidence. Use only pencil/paper or calculator/spreadsheet on P. O adds a pre-existing Python 3.11+ interpreter, standard library, an authorized existing local folder, adequate memory and space, and an established safe device state. Neither route needs two drives, administrator rights, an internet account, additional hardware or programming skill. A browser is optional for manufacturer lookup; supplied records are sufficient for P.

| Prerequisite lesson | Readiness question |
|---|---|
| [01 — HDD](../01-hdd-platters-seek-time-and-rotational-latency.md) | What moves during seek and rotation? |
| [02 — SSD](../02-ssd-nand-flash-pages-blocks-and-endurance.md) | Why is a NAND erase block different from a page? |
| [03 — Interfaces](../03-sata-nvme-and-pcie-storage-interfaces.md) | Why is M.2 not synonymous with NVMe? |
| [04 — LBA](../04-storage-blocks-sectors-and-logical-block-addresses.md) | How do you reject an invalid address range? |
| [05 — FTL](../05-ssd-controller-flash-translation-layer-and-trim.md) | Why may invalid pages still hold old data? |
| [06 — Patterns](../06-sequential-versus-random-io.md) | Why can equal payloads differ in access cost? |
| [07 — Metrics](../07-iops-throughput-latency-and-queue-depth.md) | What boundary does a completion rate describe? |
| [08 — Organization](../08-partitions-volumes-and-formatting-concepts.md) | Is unallocated space available to a filesystem? |
| [09 — Durability](../09-storage-caches-write-buffers-and-durability.md) | Does write success mean recoverable state? |
| [10 — RAID](../10-raid-redundancy-versus-backups-awareness.md) | Can a mirror recover an older deleted file? |
| [11 — Deployment](../11-local-external-and-network-storage-overview.md) | How do file, block and object access differ? |
| [12 — Health](../12-storage-health-smart-and-safe-capacity-planning.md) | How should unknown health affect route selection? |

Explain each in your own words; use the corresponding lesson for remediation. Do not claim readiness simply because the lessons exist.

## 2. Mandatory safety contract and route admission

1. Read only approved metadata. Never target a raw block device, physical disk path, recovery partition, system folder, another person's files, removable device during active use, network share or production service. No elevated privileges, partition creation/deletion, formatting, TRIM/secure erase, RAID change, firmware, controller/cache or BIOS changes. No stress tests, cache dropping, direct I/O, disk repair, SMART self-tests or arbitrary file deletion. No physical opening or cable removal.
2. Use a personal, authorized local non-synced folder on a healthy device with known capacity and current backups of important data. If unsure, choose paper route. Confirm target volume/path and permissions first. Refuse to initialize/repair any device if prompted. No sensitive content in a test file; no sharing serial numbers, machine names, user paths or confidential logs. If a machine reports health concerns, stop and seek authorized help; do not run I/O to diagnose a failing disk.
3. Optional script below creates a new uniquely named temporary directory inside an explicitly chosen existing folder. Only a 16 MiB disposable regular file is created; no raw-device write or overwrite; three sequential and three permuted reads at most, 4 KiB each, total payload reads ≤96 MiB/run. Maximum one run each for guided, independent and project, on separate sessions if desired; total logical payload writes ≤48 MiB across those three runs, not a bound on physical flash writes or filesystem metadata. No reruns for better numbers. Preflight minimum available 2 GiB and at least 10% free after accounting for test size, whichever is stricter. These are conservative authored lab gates, not vendor thresholds. Never run if quotas/reservations or storage health are unclear. Choose P if time is constrained.
4. Script checks a 20-second cooperative elapsed budget between operations and before each write chunk or seek/read iteration. A blocked operating-system call can exceed this; not a hard wall-clock timeout. Stop immediately on error, heat/noise warning, unexpected system activity or slowdown; use Ctrl+C in the running terminal if responsive, do not force power-off. If still blocked, seek assistance, no repeated attempts. File is cleaned up by the temporary-directory context during normal completion or ordinary exception/interrupt; a crash may leave it. If cleanup fails, report the exact temporary folder locally and remove only the confirmed disposable file and empty directory using normal OS file manager after verifying identity. Never recursive-delete an uncertain path or unrelated data.
5. Observe without manipulation: leave page cache intact, keep background work as-is except voluntarily close your own unnecessary apps normally, never stop services. A file-level read count is not a physical device IOPS counter. Repeated reads of 16 MiB may be served entirely from RAM; no cold-cache or drive-speed claims. No durability test, power-cut test or physical workload inference. Treat script timing as local application observations with caveats, not a comparative hardware benchmark.
6. Evidence honesty is a separate veto: label manufacturer specs, synthetic fixture, derived expected result and actual observation separately. An inaccessible utility field is `not exposed`, not invented; no screenshots of data not obtained. Never copy expected answers into observed columns. A paper trace is a legitimate educational route, not a simulation execution claim.

Any violation of items 1–6 stops the activity and invalidates its mastery score until remediation. The project never requires a particular measured rate, hardware upgrade or purchase.

### 2.1 Preflight record (complete before any optional observation)

| Check | Learner record (blank until assessed) |
|---|---|
| Date, platform or paper, report alias | ___ |
| Theory readiness and safety contract read | ___ |
| Route P or proposed O; why | ___ |
| Authorized local target alias, non-synced, not system/recovery/removable-in-use/network | ___ |
| Known healthy state and supporting permitted evidence | ___ |
| Important data backed up; permissions and target resolved | ___ |
| Existing Python version (3.11+) and sufficient memory; no installation | ___ |
| Total filesystem bytes, available bytes, applicable reservations/quotas | ___ |
| Minimum available after allocation: max(2 GiB, ceiling of 10% total) | ___ |
| Available after allocation; compare with reserve | ___ |
| Guided O attempts already consumed (0 or 1); aggregate scope | ___ |
| Stop rule understood, cleanup plan, privacy/redaction | ___ |
| Final admission and reason | ___ |

For P, mark O-only fields not applicable/U, no machine touched. For O, every condition must be known and satisfied, not merely unchecked. If the script resolves a different location than expected, decline confirmation. It cannot independently certify the backing device, ownership, quotas, local status, sync settings, backups or device health. Check these manually with authorized information before entering YES. When in doubt select P. A personal authorized folder is not enough if it is synced or on a critical system volume/folder that cannot be safely isolated. Do not try to obtain missing health data by running tests. No privilege escalation. Do not run on the machine if there is a warning or severe slowness.

```text
Theory ready? -- no --> revisit theory
      |
     yes
      v
Read safety contract -> choose P directly (always valid)
      |
      +--> optional O desired?
             |
             v
All admission checks known and met? -- no/unknown --> P
             |
            yes --> one bounded attempt
                      | error/warning/timeout --> stop, document, P
                      v
                check counts and cleanup
                      |
                      v
Both routes: complete G paper reasoning + guided report
```

The O attempt includes failures after admission; do not retry. File payload is not total filesystem traffic: script source, metadata, caches and background writes are outside the fixture byte count. Do not interpret the 20 seconds as a hard deadline; the script cannot cancel a blocked operating-system call. The conservative reserve is a lab admission gate, not a universal storage-health rule. If the preflight is not satisfied, no test file should be created.

## 3. Investigation sequence (roadmap contract)

1. Make a preflight record: date, platform or paper track, permitted local target alias, safety checks, current space if O, whether health is known enough for safe observation, chosen limits and stop rule. If using paper, mark no machine touched. Obtain a copy of the three source rows or use Section 6.2. Note the exact model/capacity and revision, not just family name.
2. Draw two device diagrams, label platter/head/spindle vs controller/NAND/channels/pages/erase blocks. Draw `application → OS → controller/interface → media`, identifying possible caches and one acknowledgement boundary. Note primary memory vs secondary storage, persistence vs durability.
3. Compare M-H and M-S first: compare interface, form factor, capacity units, reported read metric definitions and endurance applicability. Use M-N as an extension to distinguish PCIe/NVMe. Calculate both interface ceilings, compute HDD rotational delay, compare SSD DWPD at rated period, and state why none of the figures is a measurement. Convert capacity to GiB. Record unknown specifications rather than silently extrapolating.
4. For G, calculate exposed address space, last LBA and range of LBA 2048 count 8. Compute whether LBA `1,999,999` count 2 is allowed. Draw 512e sector grouping; show aligned and unaligned 4 KiB requests. Do not access these LBAs on a real machine.
5. Plot both G offset patterns; calculate consecutive deltas and payload sizes. Record a hypothesis about relative cost for a mechanical disk assuming uncached random positioning, and a separate hypothesis about an SSD. Identify at least three confounders, such as cache, request order/merging and controller implementation. Compute G operations per second and byte throughput, and state the extra serial/no-idle assumption needed to estimate mean response time.
6. If O is safe, optionally perform permitted inventory and one execution of the exact recipe. Predict before running, record all six complete traversals (or incomplete reason), check counts and file size, recompute two sample rates by hand, calculate medians/ranges and state limitations. If P, complete the fixture calculations, use the same table with derived metrics only, and explicitly mark actual observation unavailable/not attempted. Compare the supplied pattern and model, not fabricated hardware readings. If a field is unavailable, retain U.
7. Inspect or sketch the simplified partition/volume example in Topic 08, distinguish unallocated space and available space. No changes. Complete the G capacity calculation; check stress case at 20 GB/month and 60 GB temporary. Classify H1/H2/H3. Sketch one RAID-1 pair plus independent backup and explain restoration.
8. Close the report with predictions vs observations, conditions, differences, known limitations, source references, safety/cleanup status and two lessons. If O, verify the temporary directory is gone; retain only redacted metrics. No need to retain payload. If P, no cleanup action.

Follow the steps in order. Use the answer section only after making your own attempt. A prediction and the actual observation must remain separate.

## 4. Step 1 — Inventory and source identification

For P use the supplied manufacturer rows and case G only. For O, optional approved read-only inventory can help identify an existing target; it is not a requirement to expose all hardware fields. Identify device and volume separately. Do not infer the target device from a drive letter alone, and never enter a raw block device path in the script. Do not share private paths, identifiers or unrestricted screenshots. Use a neutral alias such as `local-volume-A` in the report.

| Platform | Permitted method | Limitation |
|---|---|---|
| Windows | Settings → System → Storage; normal PowerShell only if approved | Providers may hide bus/media/health; filesystem space is not whole-device capacity |
| Linux | Listed read-only `lsblk` and `df` commands, from approved directory | Virtual devices and blanks; not SMART tools; do not elevate if denied |
| macOS | Disk Utility → View → Show All Devices; inspect existing volume, Finder Get Info | APFS containers can share space; do not use First Aid, erase, partition or mount changes |
| Restricted or uncertain | Supplied M rows and G/H cases | No personal hardware claim |

Windows optional inspection, normal non-admin PowerShell:

```powershell
Get-PhysicalDisk | Select-Object MediaType,BusType,Size,LogicalSectorSize,PhysicalSectorSize,HealthStatus
Get-Volume | Select-Object DriveLetter,FileSystem,Size,SizeRemaining,HealthStatus
```

Linux optional read-only inspection, from the already confirmed authorized folder:

```bash
lsblk -b -o NAME,TYPE,SIZE,ROTA,TRAN,LOG-SEC,PHY-SEC
df -B1 .
```

Use only these queries where authorized. Do not access raw device content or copy unrelated administrator examples. Cancel prompts for initialization/repair. `ROTA` is a reported hint, not a measured rotation rate. `df` reports filesystem usage, subject to system details; a mount may be remote or virtual. Record only permitted relevant fields. Missing utility/property or denied access → U, no installation, no elevated permissions. Health is not established by successful inventory commands. Record authorized health interpretation if already available; otherwise P if the safe state is uncertain.

| Field | Reported O value, or U | Units/source/boundary |
|---|---|---|
| Target alias and device type | ___ | ___ |
| Bus and form factor if known | ___ | ___ |
| Logical and physical sector report | ___ | ___ |
| Device advertised/exposed capacity | ___ | ___ |
| Filesystem total and available | ___ | ___ |
| Reported health and limitations | ___ | ___ |

### 4.1 Manufacturer reference pack

The following three capacity-specific rows were checked against public vendor pages/datasheet on 2026-11-30. They are educational comparisons, not purchase recommendations and not measured results. Exact variants and revision matter. “Not listed here” means not verified for this comparison. No model is assumed to be installed on your workstation.

| Field | M-H: Seagate BarraCuda ST2000DMZ08 | M-S: Kingston DC600M 480 GB | M-N: Kingston DC2000B 480 GB |
|---|---|---|---|
| Advertised capacity (decimal) | 2 TB | 480 GB | 480 GB |
| Medium / form | HDD, 3.5-inch | TLC NAND, 2.5-inch | TLC NAND, M.2 2280 |
| Interface | SATA 6 Gb/s | SATA Rev. 3.0 6 Gb/s | PCIe Gen 4 ×4 NVMe |
| Reported sequential/maximum read | 220 MB/s maximum sustained outer-diameter read | 560 MB/s sequential read | 7000 MB/s sequential read |
| Reported sequential write | not listed here | 470 MB/s | 800 MB/s |
| Reported 4k steady-state read/write | not listed here | 94,000/41,000 IOPS (random) | 530,000/32,000 IOPS |
| Media-specific detail | 7200 RPM, 512e, SMR | 876 TBW; 1 DWPD/5 years | 350 TBW; 0.4 DWPD/5 years |
| PLP | not listed here | manufacturer reports hardware PLP | manufacturer reports hardware PLP |
| Source | [R02], DS17.1-2501US, p.3, 2 TB column | [R05], 480 GB row | [R06], 480 GB row |

Read each performance footnote in the original source before comparing metrics. Different tests, workload definitions, read/write mixes, queue depths, conditioning and product segments mean ratios of advertised maxima are not predicted application speedups. A vendor “4k” label must be preserved until its byte definition and conditions are confirmed; never combine it with a separate latency statistic to infer queue depth unless the measurement regimes match. For the SATA examples compare against 600 MB/s coded-link ceiling: HDD maximum 220/600 ≈36.7%, SSD sequential 560/600≈93.3%; neither is a measured utilization. For NVMe the Gen4 ×4 coded-link ceiling ≈7876.9 MB/s, 7000/7876.9≈88.9%; protocol overhead and workload not modeled. Both SSDs have same advertised capacity but different write ratings and intended use; NVMe faster nominal reads does not imply superior write endurance. The HDD's nominal 2 TB ≈1862.65 GiB; SSD 480 GB ≈447.03 GiB. The exact LBA count of these devices is not inferred from rounded marketing capacity; use synthetic records below. SSD rated average host writes: DC600M `876/(0.48×1825)=1 DWPD`; DC2000B `350/(0.48×1825)≈0.3995 DWPD`, rounded to 0.4. HDD workload-rate limit in its sheet is not equivalent to SSD TBW.

Source locators for the required traceability record (not commands or purchase recommendations):

| ID | Exact reference | Required locator |
|---|---|---|
| R02 | [Seagate BarraCuda datasheet](https://www.seagate.com/content/dam/seagate/en/content-fragments/products/datasheets/barracuda-3-5-z-skus/barracuda-3-5-z-skus-DS17-1-2501US-en_US.pdf) | DS17.1-2501US, page 3, ST2000DMZ08 2 TB column |
| R05 | [Kingston DC600M](https://www.kingston.com/en/ssd/dc600m-data-center-solid-state-drive?capacity=480gb) | 480 GB row, specifications and endurance/performance footnotes |
| R06 | [Kingston DC2000B](https://www.kingston.com/en/ssd/dc2000b-data-center-solid-state-drive?capacity=480gb) | 480 GB row, specifications and endurance/performance footnotes |

The original supplied rows are M, not learner observations. Record whether you used the supplied snapshot or independently accessed the vendor page and on which date. Do not claim to have read footnotes you could not access. If the browser is permitted, compare the exact capacity variant; if the page differs, preserve both versions and mark discrepancies. DC600M ratings are based on the enterprise workload footnote; DC2000B TBW cites client workload and DWPD cites enterprise workload. Treat these distinct rating conditions as limitations. Do not turn the normalized arithmetic ratio into a measured result or warranty prediction. Do not use latency footnotes for a different capacity or test regime to derive occupancy from the published IOPS.

| Record | Exact model/capacity and source locator | Date or supplied snapshot | Conditions and unknowns |
|---|---|---|---|
| M-H | ___ | ___ | ___ |
| M-S | ___ | ___ | ___ |
| M-N | ___ | ___ | ___ |

## 5. Step 2 — Draw the mechanisms and write path

Draw all three diagrams yourself; these are teaching scaffolds, not observations. Label the controller, data path, address interpretation and the difference between primary RAM and persistent secondary storage.

```text
HDD controller / buffer -> actuator -> arm / read-write head
                                      v
                          magnetic platter surface
                          concentric tracks / sectors
                          spindle motor -> rotation
```

The head changes radial position during seek and the platter rotates to bring the target under it. Controller firmware translates requests; LBA does not expose the exact physical position. The mean rotation wait is half a revolution only under a uniform residual angle assumption. A cache hit may avoid physical positioning.

```text
SSD controller (FTL, ECC, scheduling, optional DRAM)
         |             |              |
      channel       channel        channel
         v             v              v
      NAND package/die -> erase blocks -> pages -> cells
```

The host requests logical blocks; FTL resolves current locations. An update may program an erased page and invalidate an old one. Garbage collection relocates live data before erasing a victim block; wear leveling distributes wear. TRIM/deallocate indicates unneeded logical ranges, not a sanitization promise. DRAM can be volatile; pseudo-SLC NAND cache is not DRAM. No internal flash operation is performed here.

```text
CPU / application (RAM buffer)
           |
OS / filesystem / page cache -- acknowledgement may occur here
           |
block driver / SATA or PCIe-NVMe path
           |
controller cache (possible volatile state)
           |
persistent media + necessary metadata
```

On your diagram show data and completion returning toward the application, and circle one acknowledgement boundary. Draw a paper timeline with version A on media and version B only in volatile host memory after a successful write. Predict ordinary power loss under the stipulated model; then consider a successful synchronization through an honest stack. File and directory metadata can matter. No actual flush, sync or power interruption. Explain why PLP only protects the specified internal device state and does not replace independent recovery copies.

## 6. Step 3 — Compare interfaces, capacity, rotational delay and endurance

Use the same numerical conventions throughout: 1 byte = 8 bits; 1 MB = 10^6 B; 1 GB = 10^9 B; 1 TB = 10^12 B; 1 KiB = 1024 B; 1 MiB = 2^20 B; 1 GiB = 2^30 B. Show units at each step and calculate without rounding until the final display.

| Quantity | Method | Your result (D) |
|---|---|---|
| M-H advertised GiB | 2×10^12 / 2^30 | ___ |
| M-S/M-N advertised GiB | 480×10^9 / 2^30 | ___ |
| SATA 6 Gb/s coded ceiling | 6×10^9 × 8/10 ÷ 8 | ___ |
| PCIe 4 ×4 coded ceiling | 16×10^9 × 128/130 × 4 ÷ 8 | ___ |
| M-H read/ceiling | 220 MB/s divided by SATA ceiling | ___ |
| M-S read/ceiling | 560 MB/s divided by SATA ceiling | ___ |
| M-N read/ceiling | 7000 MB/s divided by PCIe ceiling | ___ |
| M-H rotation period | 60,000/RPM ms | ___ |
| M-H mean rotation | 30,000/RPM ms | ___ |
| DC600M DWPD | TBW/(capacity TB × 1825 days) | ___ |
| DC2000B DWPD | same normalized formula | ___ |
| SSD daily rated writes | TBW ×1000 / 1825 GB/day | ___ |

Explain: the raw rate includes coding, the coded ceiling excludes further protocol overhead, and device media and controller may impose lower limits. PCIe rates use transfers/s per lane; the Gen 4 calculation is per direction. Never add both directions for a one-way read. Compare SATA HDD and SATA SSD first, then M-N. SATA is an interconnect, NVMe a command/controller architecture, PCIe a general interconnect, and M.2 a physical form-factor ecosystem. Check slot compatibility, lane generation, form, cooling and host software separately; no purchases or hardware installation. Seek time is a separate component from rotational delay; no seek statistic has been supplied for this HDD exercise. A separate illustrative 8 ms seek and 160 MB/s transfer of 4 KiB gives modeled service time 8 + 4.166667 + 0.0256 ms. Do not label those seek and transfer assumptions as vendor specs. SSD TBW is rated host-write endurance under conditions, not a guarantee of years remaining. HDD workload-rate limit is not SSD TBW.

## 7. Step 4 — Case G logical addressing worksheet

The three data columns below are separate synthetic scenarios, not the same physical device. In particular the miniature LBA space cannot be the backing capacity of the 500 GB planning volume.

| Case | Device/address model | Performance record (single workload at app boundary) | Capacity plan |
|---|---|---|---|
| G (guided) | HDD-like, 7200 RPM; 2,000,000 logical blocks ×512 B, physical 4096 B | 1024 completed reads ×4096 B in 2 s; serial, no idle assumed for latency inference | volume 500 GB; used 280; growth 12/month ×6; temporary 40; reserve 15% |

Use zero-based addresses. Let N be block count, s logical block bytes, k start LBA and m positive requested count. Exposed capacity N×s; last LBA N−1. Admission requires integers, 0≤k<N, 1≤m≤N−k. Byte start k×s; exclusive end (k+m)×s; inclusive end one less. Calculate these on paper only. A physical sector report is not NAND erase geometry and a file offset is not a device LBA.

| Address task | Your reasoning / result (D) |
|---|---|
| Exposed bytes and decimal GB | ___ |
| Last valid LBA and last byte | ___ |
| LBA 2048 count 8: start, inclusive end, payload | ___ |
| LBA 1,999,999 count 2: admit or reject, why | ___ |
| Recover LBA range from calculated byte endpoints | ___ |
| Align a 4 KiB request at LBA 2048 | ___ |
| Shift start to LBA 2049: groups touched, why | ___ |

Assume physical grouping begins at LBA 0, so each 4096 B group contains eight 512 B logical blocks. Sketch two adjacent physical sectors and shade requested blocks. At an aligned 4 KiB write one group is wholly covered; shifting one logical block touches two groups, possibly requiring preservation of unchanged portions through read-modify-write. Actual firmware, caching and reported alignment offset can vary. No read or write at these LBAs.

```text
Physical group 256: [2048][2049][2050][2051][2052][2053][2054][2055]
Physical group 257: [2056][2057][2058][2059][2060][2061][2062][2063]
```

## 8. Step 5 — Plot access patterns and calculate metrics

- G: forward `0,4096,8192,12288,16384,20480,24576,28672`; permuted `16384,0,24576,8192,28672,4096,20480,12288`.

Each offset is bytes relative to an abstract file, and each request is 4 KiB. Draw two graphs with request index on the horizontal axis and byte offset on the vertical axis. Compute each signed consecutive delta. A +4096 B delta is forward contiguous, −4096 B reverse contiguous, larger magnitude is a jump for these equal-size requests. These are logical patterns, not disk-head coordinates. The permuted trace is a deterministic permutation, not a sample from an asserted random distribution.

| Request index | Forward offset (S) | Forward delta (D) | Permuted offset (S) | Permuted delta (D) |
|---|---:|---|---:|---|
| 1 | 0 | ___ | 16384 | ___ |
| 2 | 4096 | ___ | 0 | ___ |
| 3 | 8192 | ___ | 24576 | ___ |
| 4 | 12288 | ___ | 8192 | ___ |
| 5 | 16384 | ___ | 28672 | ___ |
| 6 | 20480 | ___ | 4096 | ___ |
| 7 | 24576 | ___ | 20480 | ___ |
| 8 | 28672 | ___ | 12288 | ___ |

| Workload question | Learner result |
|---|---|
| Total requests and payload per trace | ___ |
| Distinct addresses and footprint per trace | ___ |
| Forward/reverse/jump counts | ___ |
| HDD prediction under uncached mechanical positioning | ___ |
| SSD prediction and at least three confounders | ___ |
| Alternative hypothesis if cached or merged | ___ |

For the separate G performance record, N=1024 completed reads, size=4096 B, T=2 s. Rate R=N/T; payload D=N×size; throughput D/T; cross-check R×size. Convert to MB/s and MiB/s. Under serial no-idle assumptions only, mean response W=T/N, converting seconds to ms. This is a stipulated model, not measured latency. If stable long-run rates and matching boundary were separately stipulated, Little's Law relates mean outstanding Q=R×W; do not infer physical queue depth from an arbitrary finite sample. Serial application read calls do not imply device queue depth one. For instance a separately stipulated stable 500 ops/s with 4 ms mean response implies Q=2 at that boundary, not a configured limit.

| Metric | Formula and units | Derived G result |
|---|---|---|
| Completed count | S input | ___ |
| Total bytes | N×size | ___ |
| Application operations/s | N/T | ___ |
| Bytes/s | D/T | ___ |
| MB/s and MiB/s | convert | ___ |
| Mean response (serial, no idle only) | T/N | ___ |
| Actual hardware IOPS or latency | unavailable in G | U |

Confounders: host page cache, read-ahead, controller caching, request merging, address-to-media remapping, background activity, timing overhead and queueing. A cached HDD read may be quicker than an uncached SSD request at the application boundary. SSDs have no mechanical seek but still have controller and NAND latency; writes can involve garbage collection and write amplification. Equal bytes do not imply equal physical work. Never use a speed ratio as an acceptance requirement.

## 9. Step 6 — Route P or optional route O

### 9.1 Paper route P (complete route)

Finish all G calculations and traces, record `actual observation not attempted/unavailable (U)`, state the reason (P by choice is valid), and use the same measurement schema below with U for O-only values. No script installation, command or hardware check is needed. The G record has 1024 requests and 4 MiB payload; it is not one of the optional 4096-request traversals. Do not invent six timings, medians or physical latency. If O stopped safely, preserve partial genuine redacted output and reason but complete P without repeating O.

### 9.2 Optional route O — exact approved recipe

This recipe does not benchmark physical storage. It creates a disposable 16 MiB file in a chosen local folder and reads the same 4096-byte blocks in forward and seeded-permuted order, 3 rounds with alternating order. It captures application read-call mean, entire traversal time (including seek, checks and loop overhead), completed operations and bytes. No direct I/O, cache eviction, privileged commands, device paths, large allocations or synchronized persistence tests. Creating and reading a regular file is low-volume but not risk-free; stop on the conditions in Section 5.4. The file's bytes are generated randomly only for the test; they are not personal data. A 16 MiB in-memory payload plus small overhead is required. Do not run if memory pressure or free space is uncertain. No code comprehension beyond identifying inputs, steps, outputs and limits is assessed now.

Save the following as a new `storage_observe.py` in your approved learning folder (an optional local artifact, not an addition to the official tree). Use a normal editor, not system directories. Read the code and match its actions with Section 5.4. If approved Python already exists, use `python storage_observe.py` on Windows or `python3 storage_observe.py` on Linux/macOS (verify interpreter version with `--version`). Otherwise choose P. Supply an existing absolute path to a local nonsynced folder and explicitly confirm it. No arbitrary targets or edits to the bounds. If the program stops, preserve only the error category and no private path in shared evidence.

```python
# Optional teaching tool; Python 3.11+ standard library; no device access.
import os
import random
import shutil
import tempfile
import time
from pathlib import Path

BLOCK = 4096
COUNT = 4096
SIZE = BLOCK * COUNT
GIB = 2 ** 30
LIMIT = 20.0
ROUNDS = 3


def observe():
    parent = Path(input("Approved existing local folder: ").strip()).expanduser()
    if not parent.is_absolute() or not parent.is_dir():
        raise SystemExit("Stop: choose an existing absolute folder or paper route.")
    parent = parent.resolve(strict=True)
    print("Resolved folder (local only):", parent)
    if input("Confirm healthy, backed-up, authorized local nonsynced folder; type YES: ") != "YES":
        raise SystemExit("Not authorized; no file created.")
    usage = shutil.disk_usage(parent)
    reserve = max(2 * GIB, (usage.total + 9) // 10)
    if usage.free - SIZE < reserve:
        raise SystemExit("Stop: insufficient safe available capacity.")
    started = time.perf_counter()

    def check_time():
        if time.perf_counter() - started >= LIMIT:
            raise TimeoutError("Cooperative time limit reached; stop, do not retry.")

    check_time()
    payload = os.urandom(SIZE)
    forward = list(range(COUNT))
    permuted = forward.copy()
    random.Random(2026).shuffle(permuted)
    check_time()
    with tempfile.TemporaryDirectory(prefix="storage06-", dir=parent) as temp:
        file = Path(temp) / "fixture.bin"
        with file.open("xb") as out:
            for i in range(0, SIZE, 2 ** 20):
                check_time()
                piece = payload[i:i + 2 ** 20]
                if out.write(piece) != len(piece):
                    raise OSError("Short write")
        check_time()
        if file.stat().st_size != SIZE:
            raise OSError("Unexpected file size")
        for round_id in range(1, ROUNDS + 1):
            pair = [("forward", forward), ("permuted", permuted)]
            if round_id % 2 == 0:
                pair.reverse()
            for label, indices in pair:
                check_time()
                n = total = 0
                read_seconds = 0.0
                with file.open("rb", buffering=0) as stream:
                    t0 = time.perf_counter()
                    for index in indices:
                        check_time()
                        offset = index * BLOCK
                        stream.seek(offset)
                        start = time.perf_counter()
                        data = stream.read(BLOCK)
                        read_seconds += time.perf_counter() - start
                        if len(data) != BLOCK or data != payload[offset:offset + BLOCK]:
                            raise OSError("Unexpected or incomplete data")
                        n += 1
                        total += len(data)
                    elapsed = time.perf_counter() - t0
                check_time()
                if n != COUNT or total != SIZE or elapsed <= 0:
                    raise OSError("Invalid sample")
                print(f"round={round_id} order={label} completed={n} bytes={total} "
                      f"elapsed_s={elapsed:.9f} app_ops_s={n/elapsed:.3f} "
                      f"MiB_s={total/elapsed/2**20:.3f} "
                      f"mean_read_call_us={read_seconds/n*1e6:.3f}")
    print("Finished: disposable file and temporary folder removed normally.")


if __name__ == "__main__":
    observe()
```

`xb` creates a new file exclusively; `rb` reads binary data; `buffering=0` bypasses Python's own buffering, NOT the operating-system cache. `TemporaryDirectory` creates a unique directory and cleans it on ordinary exit; normal exceptions propagate to stop the exercise. `seek` changes file position, not necessarily a disk head position. `perf_counter` measures elapsed time; it is not a drive latency counter. The read-call mean excludes seeking and verification; traversal elapsed includes both. Consequently do not plug the read-call mean into Little's Law together with traversal completion rate and claim device queue depth. The program's application stream is serial with no intentionally concurrent I/O; background OS work and device queues may differ. One run reads 6×16 MiB=96 MiB payload and writes 16 MiB payload. File cleanup is not secure erase. Timing may be strongly affected by RAM caching because it was just created. No hardware observation is required to pass if P is used.

**Before execution:** verify Python version without installing anything; use the correct existing interpreter as prescribed. Save the exact script as a new file only in the approved folder. Do not overwrite a pre-existing same-name file. The script source is a separate learner artifact, not an added curriculum file. The script will display the resolved folder locally; compare with the preflight alias and verify permissions and location again before confirmation. Never share this path. Do not run from an untrusted working directory or with untrusted imported modules. If any prerequisite is uncertain, do not launch it; P is sufficient.

**What each part does:** constants define 4096-byte chunks, 4096 chunks and three rounds. `disk_usage` queries total/free bytes, subtracts the fixture allocation and computes the stricter reserve. `os.urandom` creates nonpersonal payload in RAM. The seeded shuffle permutes indices, not data; round two reverses traversal order. The temporary directory is unique; exclusive creation prevents overwriting a same-name file. The write loop limits each piece to 1 MiB and checks length; the file size is checked before reading. Each pass opens the same file in binary unbuffered Python mode; file seeking selects offsets, read payload is compared to the expected in-memory slice. `perf_counter` tracks elapsed time; whole-pass timing includes loop/seek/check overhead, while the read-call mean is narrower. Context managers close streams and remove only the generated temporary folder under ordinary completion/exception. They are not a secure erasure procedure. Do not add explicit synchronization or power-loss tests. The code is not an automated health verifier or a raw-device benchmark.

| Configuration | D expected contract |
|---|---|
| Chunk size | 4096 B = 4 KiB |
| Chunks per complete traversal | 4096 |
| File payload | 16,777,216 B = 16 MiB |
| Maximum passes | 6 (3 forward, 3 permuted) |
| Maximum completed application reads | 24,576 calls |
| Maximum logical read payload per attempt | 100,663,296 B = 96 MiB |
| Maximum logical test-file write payload per attempt | 16 MiB |
| Aggregate guided/independent/project bound | 48 MiB write, 288 MiB read payload |
| Cooperative elapsed limit | 20 seconds; blocked calls may exceed it |
| Required available after test allocation | max(2 GiB, ceil(total bytes/10)) |

Preflight arithmetic example (S, not your device): total 20 GiB, available 2 GiB exactly. Reserve 2 GiB; subtract 16 MiB → 2032 MiB, fails. Available 3 GiB → 3056 MiB, meets numerical requirement only. Total 100 GiB, available 9 GiB: reserve 10 GiB, fails. The script compares integral bytes; if a total is not divisible by ten, round the reserve upward. Health, path, quota and backups remain independently required. Check memory availability for the payload plus overhead. Do not use a run to diagnose a slow or failing device.

### 9.3 Record the results at the application boundary

Use labels `M` manufacturer-reported, `S` synthetic input, `D` derived expected result, `O` actual permitted observation, `U` unavailable/unverified. Every result has units, boundary, assumptions and source/fixture ID. Optional run table: `round | order | n | bytes | elapsed s | app operations/s | MiB/s | mean read-call µs | notes`. Fill only after running. Keep raw redacted output, interpreter version, order and limits, check calculations independently, compute median of three per-order traversal rates (three values sorted, middle) and range; no causal claim from one small run, no significance or stable p99. Report that warm/cache-eligible data, language and filesystem overhead confound results; no claim comparing actual HDD vs SSD unless measured at comparable device boundaries under separately approved conditions (out of scope). If permutation faster, not an error; hypothesize cache/background/timing effects, do not rerun for a preferred outcome. If output incomplete, short read/write, time exceeded, capacity low, missing Python, or health uncertain, mark O incomplete, record reason and use P. No privileged troubleshooting.

Manual alternatives: plot supplied offset sequences; calculate `R=N/T` and `D/T`; verify ranges and bytes; compare predictions with the supplied synthetic performance records only as internally consistent case analysis, not validation against observed devices. Independently recompute with different formula (e.g., `D/T` vs `R×size`) or spreadsheet. No fabricated screenshots; actual learner evidence remains unassessed.

| Round | Order | n | bytes | elapsed s | app ops/s | MiB/s | mean read-call µs | Label/notes |
|---|---|---|---|---|---|---|---|---|
| 1 | forward | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 1 | permuted | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 2 | permuted | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 2 | forward | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 3 | forward | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 3 | permuted | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

For P, enter U/not attempted on O columns. Keep the G D metrics in section 8, not these six O rows. For O, accept a completed traversal only when counts, bytes, positive elapsed and no errors match the contract. An incomplete attempt is not a six-row data set. Independently recompute at least two sample rates from actual printed elapsed values: n/t and bytes/t/2^20; the product of app ops/s and 4096/2^20 should match MiB/s within printed rounding. Check all six rows and their order before calculating median and range. Sort three per-order rates, take middle and max−min; report units and min/max, not just a best row. Printed elapsed has nine decimal places and rates three; rounding may explain tiny discrepancies, not missing counts. A sample rate derived from rounded elapsed may differ slightly from printed rate, especially for very small durations. Do not use the mean read-call time with whole traversal rate in Little's Law. No p99 or physical device performance estimate.

| Statistic | Forward | Permuted |
|---|---|---|
| All three app operations/s (O only) | ___ | ___ |
| Median app operations/s | ___ | ___ |
| Min/max and range (ops/s) | ___ | ___ |
| All three MiB/s (O only) | ___ | ___ |
| Median MiB/s | ___ | ___ |
| Min/max and range (MiB/s) | ___ | ___ |

For illustration only: three synthetic rates 100, 120, 110 ops/s yield median 110 and range 20; they are not script results. If a permutation appears faster, preserve it and discuss caching, order effects and timing noise, not a failed experiment. Avoid causal claims from one run. Never rerun for a preferred result.

## 10. Step 7 — Organization, health, capacity and recovery

### 10.1 Partition and volume paper model

```text
Synthetic disk, 100 GB of logical capacity
+-- partition P1: 1 GB (system use) ------------------+
+-- partition P2: 79 GB -> volume -> filesystem -----+ -> path/drive letter
+-- unallocated: 20 GB ------------------------------+
Within P2 filesystem: 79 GB simplified total = 55 GB used + 24 GB available
```

Label disk, partition, volume, filesystem and access path. Explain why 20 GB unallocated is not part of P2's 24 GB available. In real systems metadata, quotas, snapshots and pools may affect totals. Do not format, resize, repair or otherwise manipulate partitions. If approved metadata is available, compare with the conceptual layers only, recording missing fields U. A successful file read or a drive letter does not identify a physical failure domain.

### 10.2 Capacity worksheet (G, separate synthetic filesystem)

Use total C=500 GB, baseline used 280, growth g GB/month over h=6 months, additional temporary peak P, reserve fraction r=0.15. Projected use U=280+g×6+P; free F=C−U; reserve R=rC; slack F−R; minimum ideal total U/(1−r). If F is negative, even bare capacity fails; if F is nonnegative but less than R, reserve fails. A reserve at equality meets the arithmetic gate but leaves no additional uncertainty margin. Forecasted retained growth is not host writes. Separate backups, logs, temporary overlap and metadata; avoid double counting baseline. The 15% planning reserve is different from the observation admission reserve.

| Item | Base g=12, P=40 | Stress g=20, P=60 |
|---|---|---|
| Growth over 6 months | ___ | ___ |
| Projected use | ___ | ___ |
| Remaining | ___ | ___ |
| Reserve | ___ | ___ |
| Slack or deficit | ___ | ___ |
| Minimum ideal total, round upward to 0.01 GB | ___ | ___ |
| Fit decision and limitation | ___ | ___ |

Explain why adding a 35 GB reserve deficit to current capacity does not necessarily solve the stress case: reserve increases with total. Propose authorized planning (retention review, staging or future capacity) rather than deleting arbitrary files. A model checkpoint can require temporary space for an old and new version simultaneously. Include independent backup capacity separately, without assuming the same pool is an independent domain.

### 10.3 Health cases

Health cases (synthetic, intentionally no device-specific raw attribute IDs): H1 reports normal status, temperature in its hypothetical vendor operating range, zero reported media errors, and percentage used 20. H2 reports a critical warning, increasing media errors, unknown spare. H3 health unavailable through bridge/VM. H1 is not guaranteed healthy tomorrow; H2 stop optional tests and prioritize authorized backup and escalation; H3 unknown, not “no errors”; use paper route if unable to establish safe state. Do not invent a universal numeric threshold. In a real report identify protocol, model, units, date and exact source for health interpretation.

| Case | What is known? | What is not known? | Route/action |
|---|---|---|---|
| H1 | ___ | ___ | ___ |
| H2 | ___ | ___ | ___ |
| H3 | ___ | ___ | ___ |

Percentage Used is an estimated endurance-consumption indicator, not a failure probability or filesystem occupancy. Do not infer raw SMART attribute meanings across models. A normal health report is not a warranty; a critical warning or growing media errors veto optional observation. Unknown spare is not zero. H3 unknown health → P if safe state cannot be established. In real cases prioritize authorized assistance and recovery, not stress or repair.

### 10.4 Recovery and storage placement sketch

```text
Active logical volume
     | mirror current version
     +--> member A
     +--> member B
     |
     +--> independent versioned protected copy in a separate failure domain
```

Two equal 2 TB drives in a two-way mirror provide ideal usable 2 TB (no overhead). A known single member loss may be tolerated with correct surviving data, but deleting a file usually updates both mirrors. Independent retained valid versions may allow recovery from accidental deletion. Explain verification of a hypothetical restore using a known-good checksum plus expected content, not overwriting live data or performing actual recovery. A NAS share on the same credentials or failure domain is not automatically independent; an external copy must be protected and handled safely. Local block storage can support active training, remote file/object storage can support collaboration/archive depending on access semantics and network rate. 1 Gbit/s raw link is 125 MB/s before overhead, so a 7000 MB/s SSD cannot make the link faster. No network test. State one recovery objective and one threat that mirror alone does not cover.

## 11. Step 8 — Close the report and preserve evidence

Write a short engineering conclusion: predicted versus derived/observed outcomes, conditions, discrepancies, limitations, source identifiers, safety decision, two lessons and one unresolved risk. For P, state that no machine was touched for the lab and no cleanup needed (if O was partially attempted, accurately state the attempt and its cleanup instead). For O, confirm the program's completion message and locally verify the generated temporary directory no longer exists. Do not share the path. If a crash or cleanup problem occurred, record only the category in shared evidence, verify the exact disposable file and empty directory locally, use normal file manager if appropriate, never remove unrelated data, and seek help if uncertain. No reruns. Keep the script source if desired in your learning folder; only the generated payload and temporary directory are cleanup targets. Do not claim success if cleanup is uncertain.

### 11.1 Nine deliverable groups (guided report)

| ID | Required deliverable | Evidence location/status |
|---|---|---|
| G01 | Safety sheet, route, admission/fallback and stop rules | ___ |
| G02 | Three diagrams with labels and acknowledgement boundary | ___ |
| G03 | Three M records, capacity conversion, both ceilings, rotational delay and endurance arithmetic | ___ |
| G04 | Case G address worksheet, alignment and boundary rejection | ___ |
| G05 | Two offset plots, signed deltas, payload, predictions and confounders | ___ |
| G06 | G metrics table, units and independent cross-check | ___ |
| G07 | Partition/volume, health H1–H3, base/stress capacity and recovery reasoning | ___ |
| G08 | P record or one permitted O attempt, redacted output/limitations and recomputations when complete | ___ |
| G09 | Discrepancy, correction, source and cleanup log, two lessons and unresolved risk | ___ |

### 11.2 Evidence register and correction log

| Evidence alias | M/S/D/O/U | Quantity and unit / explanation | Boundary, source and assumptions | Date / location |
|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ |

| Item | Original attempt | Error type | Corrected reasoning | Fresh variant | Verification status |
|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ |

Evidence labels: M manufacturer; S supplied synthetic; D derived; O genuine permitted observation; U unavailable/unverified. A synthetic result may be correct without being an observation. Distinguish a failed safety check from a missing measurement. Preserve original attempts, rather than erasing errors or upgrading guided work to independent success. Do not share serial numbers, machine names, private paths or confidential logs. A redacted output excerpt is sufficient; no screenshot requirement.

## 12. Reference answer checks — open only after attempting

**Expected derived checks (read after attempting):** G exposed capacity=1,024,000,000 B; last LBA=1,999,999; LBA 2048–2055 starts 1,048,576 and ends 1,052,671 B; final LBA count 2 invalid. G has 512 ops/s and 2,097,152 B/s=2 MiB/s; serial no-idle mean 2/1024 s≈1.953125 ms. Both offset traces transfer 32 KiB, but ordering differs. Base projected used 392 GB, free 108, reserve 75, slack 33; stress used 460, free 40, deficit 35. These values are D, not O. For O each completed run row must have 4096 ops and 16,777,216 bytes; no particular timing expected.

### 12.1 Manufacturer and mechanism calculations (D)

| Quantity | Derivation / expected answer |
|---|---|
| 2 TB | 2×10^12 / 2^30 ≈ 1862.645149 GiB |
| 480 GB | 480×10^9 / 2^30 ≈ 447.034836 GiB |
| SATA | 6×10^9×0.8/8 = 600,000,000 B/s = 600 MB/s |
| PCIe Gen 4 ×4 | 16×10^9×128/130×4/8 ≈ 7,876,923,076.923 B/s ≈ 7876.923 MB/s |
| M-H ratio | 220/600 ≈ 36.67% |
| M-S ratio | 560/600 ≈ 93.33% |
| M-N ratio | 7000/7876.923 ≈ 88.87% |
| RPM | 7200/60 = 120 revolutions/s; full period 8.333333 ms; mean 4.166667 ms |
| Separate seek/transfer model | 8+4.166667+4096/(160×10^6)×1000 ≈ 12.192267 ms; ~82.02 serial ops/s |
| M-S rated normalization | 876/(0.48×1825) = 1 DWPD; 480 GB/day |
| M-N rated normalization | 350/(0.48×1825) ≈ 0.399543 DWPD; 191.780822 GB/day |

The mathematical normalized DC2000B value approximates the published 0.4, but the workload footnotes differ; do not imply experimental equivalence. Both ceiling ratios and rated budgets are D derived from M. No observed IOPS. A read accepted by a host cache does not establish media access; a write acknowledged in volatile host memory can be lost on power failure. A is retained in the stipulated complete-version model; B may survive after synchronization under an honest stack; real crash states may be partial.

### 12.2 Addresses and patterns (D)

N×s=2,000,000×512=1,024,000,000 B (1.024 GB). Last byte 1,023,999,999. Start 2048×512=1,048,576 B; exclusive end 2056×512=1,052,672 B; inclusive end 1,052,671 B. Payload 4096 B. Divide start by 512 → 2048; floor(inclusive end/512) → 2055. At final LBA count 2, m>N−k=1, reject. Aligned request covers physical group 256; at 2049 count 8, groups 256 and 257 are touched, with seven blocks in first and one in second.

| Trace | Signed consecutive deltas (B) | Transition counts | Payload/footprint |
|---|---|---|---|
| Forward | +4096 repeated 7 times | 7 forward, 0 reverse, 0 jump | 32 KiB / 32 KiB |
| Permuted | −16384, +24576, −16384, +20480, −24576, +16384, −8192 | 0 forward, 0 reverse, 7 jumps | 32 KiB / 32 KiB |

Each accesses eight distinct offsets. Expected HDD cost may increase for the scattered trace if it requires more mechanical positioning; no seek-distance or service-time values can be deduced from those byte offsets. SSD costs may also vary, but no mechanical seek; cache, read-ahead and firmware are confounders. The G performance sample is separate: 1024×4096=4,194,304 B, 512 app ops/s, 2,097,152 B/s = 2.097152 MB/s = 2 MiB/s. Under stated serial no-idle model 2/1024 s = 1.953125 ms. Check independently with 512×4096. This is not a measured physical latency or queue depth. A separate stable 500×0.004=2 mean outstanding requests, only at the matched boundary.

### 12.3 Capacity, health and recovery (D)

| Quantity | Base | Stress |
|---|---:|---:|
| Growth | 72 GB | 120 GB |
| Peak use | 392 GB | 460 GB |
| Remaining | 108 GB | 40 GB |
| Reserve | 75 GB | 75 GB |
| Slack | +33 GB | −35 GB |
| Minimum ideal total (upward to hundredth) | 461.18 GB | 541.18 GB |
| Decision | meets reserve | fits bare capacity, violates reserve |

Minimum stress expansion from 500 GB is 41.18 GB rounded upward, before overhead and uncertainty. H1: favorable, but preflight still mandatory; H2: stop and seek authorized recovery assistance; H3: unknown, select P when safe state is uncertain. In the partition model allocated 80 GB, unallocated 20 GB, P2 available 24 GB. A mirror protects against an applicable member loss, not mistaken deletion; independent retained valid backup versions support recovery. No actual restore performed. P has no timing expectation; O has fixed completed counts and bytes, not timing expectations.

## 13. Troubleshooting, guided gate and handoff

| Symptom | Safe response |
|---|---|
| Missing Python, fields or permission | P; mark U; no installation/elevation |
| Resolved folder differs, quota/health unknown | decline confirmation, P |
| Capacity check fails | stop, P; do not delete files to make space |
| Error, short read/write, timeout, warning or slowdown | stop; Ctrl+C if responsive, seek help if blocked; P without retry |
| Cleanup uncertain | verify only known generated payload and empty folder; seek assistance if unsure |
| Higher permuted rate | preserve genuine data, discuss confounders; no rerun |
| Inconsistent metric units | recompute from recorded values; retain correction |
| Wrong LBA or reserve | revisit equations, test a fresh paper variant |
| Private evidence | redact locally; do not share confidential details |

Use the 0–2 convention (0 incorrect/not demonstrated, 1 partial or guided, 2 independently demonstrated). A guided lab can be completed with guidance; independent mastery is assessed in the next lab, not inferred from this report. All nine groups must be complete and correct on critical checks, and both safety and evidence vetoes must clear. Pending is not assessed; no marks are assigned here. Safety veto: any violation of mandatory safety stops activity, invalidates score until remediation; evidence veto: no fabrication, mislabeling or privacy disclosure. A safe abort with an honest paper fallback is not a failure of competency. No minimum performance. Do not copy expected values into O columns. If the answer key was seen, explicitly mark guided assistance and perform fresh paper reasoning before claiming independence.

### 13.1 Fresh paper remediation examples (not Case I)

Try these after correcting any missed calculation; check with calculator or mentor rather than repeat hardware I/O. New synthetic disk 10,000 blocks ×512 B, request LBA 16 count 8; compute capacity/endpoints, reject LBA 9999 count 2. New performance case 600 reads of 4096 B in 3 s, serial no idle; calculate ops/s, MiB/s and mean response. New planning case 300 GB, used 160, growth 15/month×4, temporary 40, reserve 15%; decide fit and minimum total. Check after attempting: 5,120,000 B, start 8192, inclusive end 12,287, reject count 2; 200 ops/s, 0.78125 MiB/s, 5 ms; projected 260 GB, free 40, reserve 45, deficit 5, minimum 305.89 GB rounded upward. These are D, not O.

### 13.2 Completion record

| Gate | Learner evidence / status |
|---|---|
| Nine deliverable groups complete and critical checks correct | ___ |
| Safety veto clear / pending / failed | ___ |
| Evidence veto clear / pending / failed | ___ |
| Corrected gaps and fresh paper check | ___ |
| Guided completion decision, date and reviewer (self or mentor) | ___ |

Guided completion means you can follow the process safely and explain the results. It does not establish project acceptance, physical performance certification or module mastery. Next: [02 — Independent practice and evidence](02-independent-practice-and-evidence.md), using Case I only after guided completion and remediation. During staged file development that link is a planned destination until the file exists. Do not begin it before the required learning gate.

