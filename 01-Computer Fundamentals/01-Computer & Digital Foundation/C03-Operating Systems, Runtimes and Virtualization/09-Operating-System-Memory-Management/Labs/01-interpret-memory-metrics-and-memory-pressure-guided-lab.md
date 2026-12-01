# Module 09 — Guided Laboratory: Interpret Memory Metrics and Memory Pressure

> **Laboratory G — guided, beginner-level, non-destructive.** Required route: supplied MODEL/SAMPLE fixtures and your own CALC reasoning. Optional route: bounded read-only LIVE observation. Study time: 2–4 focused hours. This is not a benchmark, stress test, administration exercise or production incident.

**Navigation:** [Laboratory guide](README.md) · [Module overview](../README.md) · [Learning notes](../learning-notes.md) · [Next: independent practice](02-independent-practice-and-evidence.md)

## 1. Purpose and readiness

The operating system (OS) lets processes use virtual addresses while coordinating protection, physical memory, backing storage and resource limits. A metric is a measurement under a specific definition, not an explanation of the mechanism. This lab connects a single legal byte access to process mappings, physical page accounting, workload behavior and safe incident reasoning. You will reconstruct the mechanism on paper and learn to read system evidence without manufacturing a failure.

By the end, you should independently be able to identify installed versus usable memory; calculate address widths and offsets; trace page tables and the translation lookaside buffer (TLB); distinguish permission, unmapped and nonresident cases; draw process regions; explain demand paging and allocation lifetimes; calculate sharing and copy-on-write (COW) costs; interpret swap activity, memory stalls and availability; and propose a safe, evidence-based OOM diagnosis.

### 1.1 Entry gate

Complete all 11 theory gates at level 2 (independent mastery). If you cannot explain a prerequisite without notes, revisit its lesson before starting the corresponding task. Do not substitute elapsed study time for understanding.

| Lesson | Recall competency | Lab task |
|---|---|---|
| [01](../01-physical-versus-virtual-addresses.md) | Address versus value; address width and units | G1/G2 |
| [02](../02-process-address-spaces-and-isolation.md) | Process identity and R/W/X permissions | G2/G3 |
| [03](../03-pages-page-tables-mmu-and-tlb.md) | Quotient/remainder, page lookup, TLB hit/miss | G2 |
| [04](../04-page-faults-demand-paging-and-memory-mapping.md) | Legal nonresident versus illegal access; mapping axes | G3 |
| [05](../05-stack-heap-code-and-data-segments-conceptual.md) | Code, data, stacks, allocations, mapped regions | G3 |
| [06](../06-allocation-deallocation-and-object-lifetime-intuition.md) | Object lifetime versus allocator retention | G3 |
| [07](../07-shared-libraries-and-shared-memory-mappings.md) | Shared backing versus private writes | G3 |
| [08](../08-swap-pagefile-and-memory-pressure.md) | Stocks, interval rates, pressure and reclaim | G4/G5 |
| [09](../09-resident-memory-virtual-memory-and-page-cache.md) | RSS/PSS/USS, page cache, metric scope | G3/G4/G5 |
| [10](../10-copy-on-write-and-memory-sharing-awareness.md) | Distinct writes, COW permissions and accounting | G3 |
| [11](../11-out-of-memory-failures-and-safe-diagnosis.md) | Limit scope, evidence, cause-specific mitigation | G6 |

Also recall Module 02 binary/hex and binary units, Module 04 CPU load/store, Module 05 hardware memory hierarchy, Module 06 storage I/O and Module 08 process/thread identity and synchronization. No programming, admin access, GPU, real page tables or additional software required.

**Equipment:** paper, pencil, calculator, optionally a plain text editor already available. For LIVE only, one authorized built-in memory monitor or ordinary shell. Check the tool and version against the laboratory guide. If unavailable, choose SAMPLE. The manual page-table and frame ledger is the educational simulator; there is no executable simulator to install.

### 1.2 Study workflow

| Block | Suggested minutes | Output |
|---|---:|---|
| Readiness, safety, G1 | 20–35 | Inventory and capacity calculations |
| G2 | 25–45 | Nine-event trace and independent check |
| G3 | 30–50 | Region, demand-paging, ownership and sharing ledgers |
| G4 | 30–55 | Stocks/rates, two plots, interpretations |
| G5 | 5–20 | Sample observation or optional bounded appendix |
| G6 and review | 10–35 | Incident report, discrepancies, reflection |

Use these times as flexible study estimates, not live execution permissions. The sum is 120–240 minutes. Read the input, predict, work, verify independently, then open the solution section. Correct discrepancies without copying a key as evidence. Keep G separate from later independent I, project P, and fresh mastery K.

## 2. Mandatory safety and evidence contract

Select SAMPLE whenever permission, stability, headroom, tool definition or identity is uncertain. All G1–G6 supplied fixtures are required even when you choose to add LIVE observations. No extra credit for LIVE.

| Boundary | Requirement |
|---|---|
| Workload | Ordinary existing workload only; no artificial load, deliberate allocations, induced faults, swap activity or OOM |
| Test payload | 0 B deliberate allocation; 0 B test files; no intentional swap activity or network transfers |
| Tools | One existing built-in monitor or ordinary unprivileged shell, at most one disposable blank owned text editor; no new workload batches or threads |
| Sampling | Five samples approximately 10 s apart (0,10,20,30,40 s); record actual time; ≤60 s per series, ≤2 series/session, ≤15 min total live session |
| Preflight | Stable authorized system, known scope, adequate headroom; no launch if available memory below 512 MiB, uncertain headroom, policy forbids or pressure is present; Windows additionally avoid near commit limit; macOS green pressure and adequate headroom or use SAMPLE |
| Overhead | Normal monitor/app and OS overhead is not enforceably byte/CPU capped; avoid busy systems and stop if overhead is evident |
| Stop | Cancel privilege prompt, stop on pressure warning, degraded responsiveness, unexpected headroom drop, hang or uncertain access; never retry unsafe actions |
| Cleanup | Close only your own disposable blank app and monitor normally; never terminate another process or an app with important unsaved work |

No root/admin, cache dropping, swap/pagefile changes, disabling protections, page-size or overcommit tuning, kernel/driver changes, real page-table access, `/proc/pagemap`, arbitrary addresses, memory dumps, stress tests, persistent leaks or actual failure reproduction. No forced termination. If unstable, end the lab and seek authorized local IT support. Paper calculations require no OS modifications. The 512 MiB threshold is a conservative educational stop threshold, not a universal health rule.

Use THEORY for mechanism explanations; MODEL for assumed architecture; CALC for derived results; SAMPLE for fictional fixtures; LIVE only for actual observations; UNKNOWN for inaccessible/unverified data. CALC derived from SAMPLE is not LIVE. Record tool/OS version, scope, timestamp/interval, raw units, workload and limitations; record anonymous aliases and identity continuity rather than real PID or process details. Never collect real addresses, memory contents, credentials, serials, environment variables, usernames, paths, command-line arguments, raw logs or unrelated screenshots. Use supplied authorized error excerpts only.

**Start record (complete yourself):** date ___; prerequisite score ___; route ___; reason ___; scope ___; permission/stability check ___; safety understood ___; evidence IDs ___ .

## 3. Shared mathematical conventions

- B = byte; KiB = 1024 B; MiB = 1024 KiB; GiB = 1024 MiB. GB is decimal (10^9 B). Preserve a tool's raw unit if its convention is unclear.
- An n-bit byte-addressed toy space has 2^n labels, maximum address 2^n−1, theoretical capacity 2^n B. This is not installed RAM or actual usable process extent.
- In model E only: 16-bit virtual addresses `0x0000–0xFFFF`, 15-bit physical addresses `0x0000–0x7FFF`, 256 B pages/frames, 64 KiB virtual space and 32 KiB modeled RAM. 256 virtual pages and 128 physical frames; 8 VPN bits, 7 PFN bits, 8 offset bits. No huge pages, aliases within a process, ASLR, kernel mapping, dirty/accessed bookkeeping or cross-page access. One-byte user-mode accesses. Unspecified VPN unmapped.
- For page size P, `VPN = V // P`, `offset = V % P`; `PA = PFN × P + offset` only when resident and permitted. Logical permission and residency are separate. Check `V = VPN × P + offset`, `0 ≤ offset < P`, physical width and unchanged offset. The model's PTE is an abstract record, not real hardware encoding.
- TLB caches translations by (process identity, VPN). Populate only on permitted resident lookup; mapping changes invalidate affected entries before reuse. A hit does not override permissions. No timing or replacement model unless stated.
- Use separate 4 KiB-page or MiB-arena accounting models when expressly specified, never combine them with E's 32 KiB RAM.

```text
Virtual address -> split VPN | offset
     -> TLB lookup (identity, VPN) or abstract table
     -> legal? resident? operation allowed?
          no -> classify exception; no successful PA
          yes -> PFN | unchanged offset -> physical byte address
```

## 4. G1 — Environment and memory inventory

**Input (SAMPLE):** fictional Linux-like desktop, 64-bit CPU with MMU, installed RAM 16 GiB, usable OS-reported RAM 15.5 GiB, base page 4096 B, swap configured 4 GiB. No actual OS/tool version or device identity supplied. This is not your computer; do not infer actual architecture-specific virtual address width, GPU memory or kernel policy.

**Procedure:** 1. Record environment, installed RAM and usable total separately; identify unknowns. 2. Convert installed/usable/swap to MiB; calculate installed minus usable. 3. Express page size in KiB and as a power of two. 4. Calculate offset bits. 5. Contrast the sample page size and E; calculate E's maximum addresses and page/frame counts. 6. Explain why a 64-bit CPU does not establish unrestricted 64-bit VA capacity or 16 GiB usable per process.

| Field | Given value | Derived value / explanation | Evidence and limitations |
|---|---|---|---|
| Installed | 16 GiB | | |
| Usable | 15.5 GiB | | |
| Difference | | | |
| Swap configured | 4 GiB | | |
| Base page | 4096 B | | |
| E VA/PA | 16/15 bits | | |
| Device scope, OS/tool version | Fictional desktop | | |

For optional LIVE inventory use your normal system About/Settings or an already available OS information view; record OS/version, installed RAM if explicitly reported, usable total if exposed, scope physical/VM/container/unknown. Do not collect serials or identifiers. If base page size is not available through safe read-only tooling, mark UNKNOWN and use the SAMPLE 4096 B for arithmetic only (MODEL). Do not infer installed physical RAM from guest or container totals. See G5 before any live tool use.

## 5. G2 — Address translation and permission trace

**MODEL E, independent fixture:** TLB initially empty, capacity sufficient, no eviction. `NR` = legal nonresident, no PFN yet; do not resolve NR during this trace. H/M = translation lookup hit/miss; OK/PERM/NR/UNMAPPED = final operation result. Cache only successful permitted resident lookups. Unspecified page unmapped; permission failure on hit still denied; no PA for non-OK. No COW in this trace.

### 5.1 Exact supplied page table

| Process | VPN | PFN | Permission |
|---|---|---|---|
| A | 0x12 | 0x05 | RW |
| A | 0x13 | 0x09 | RX |
| A | 0x14 | NR | RW |
| A | 0x40 | 0x20 | RX |
| B | 0x12 | 0x0C | RW |
| B | 0x50 | 0x20 | RX |

### 5.2 Exact supplied access sequence

| Step | Process | VA | Operation |
|---:|---|---|---|
| 1 | A | 0x1234 | R |
| 2 | A | 0x12FF | W |
| 3 | A | 0x1300 | X |
| 4 | A | 0x1304 | W |
| 5 | B | 0x1234 | R |
| 6 | A | 0x1401 | W |
| 7 | A | 0x1500 | R |
| 8 | A | 0x4002 | X |
| 9 | B | 0x5002 | R |

### 5.3 Guided method

For every row write process, VA, operation, VPN, offset, H/M, logical permission, residency, result, PA (if any) and TLB state after access. First divide the VA by 256; the high byte is VPN and low byte offset. Then look up the process-specific key. A miss is not necessarily a fault. Consult its mapping; compare the requested operation with the permission. Compute the PA only if legal and resident. On success after miss insert the entry; on a failed lookup insert nothing. For this fixture a cached denied write leaves the existing read/execute translation intact. Reconstruct `PA // 256` and `PA % 256` as the second check.

**Guided first row:** `0x1234 = 18 × 256 + 52 = 4660`. A's VPN `0x12` maps to frame `0x05`; R allowed, resident, M/OK. `5 × 256 + 52 = 1332 = 0x0534`. Verify quotient 5 and remainder 52; add `(A,0x12)` to TLB. For step 2, same key, W allowed, offset 255, PA `0x05FF`. For step 4, RX cached entry still prohibits W. For step 6 do not allocate a frame. For steps 8–9 draw two distinct keys to the same physical code byte.

| Step | VPN | Offset | TLB H/M | Permission/residency | Result | PA or — | State after (keys) |
|---:|---|---|---|---|---|---|---|
| 1 | | | | | | | |
| 2 | | | | | | | |
| 3 | | | | | | | |
| 4 | | | | | | | |
| 5 | | | | | | | |
| 6 | | | | | | | |
| 7 | | | | | | | |
| 8 | | | | | | | |
| 9 | | | | | | | |

For each failed row write the conceptual OS action (not a command). Compare A and B accessing `0x1234`: same numeric virtual address does not mean same physical byte. Compare shared code: different virtual addresses can refer to one physical byte. Explain why a data-cache miss, TLB miss, fault and permission violation are distinct. Verify at least one boundary transition by showing `0x12FF + 1 = 0x1300`, and why physical adjacency does not follow.

## 6. G3 — Layout, faults, allocation and sharing

This task builds four independent paper artifacts. Do not treat different educational models as one physical system.

### 6.1 Region map (MODEL E)

Draw a process with code, initialized and zero-initialized data, heap/allocator region, two thread stacks, private mapped library and intentional shared IPC region. Use page-aligned, nonoverlapping half-open intervals `[start,end)` (end excluded), gaps and guard region. The following starting ranges are supplied for the guided sketch; they are instructional design choices, not real addresses or a required layout.

| Region | Interval | Required permission | Backing/ownership to explain |
|---|---|---|---|
| Code | [0x1000,0x1400) | RX | executable |
| Initialized data | [0x2000,0x2200) | RW | private data |
| Zero-initialized data | [0x2200,0x2300) | RW | private logical zeros |
| Allocator arena | [0x3000,0x3800) | RW | private dynamic storage |
| Private library code mapping | [0x4000,0x4400) | RX | file-backed, physical sharing possible |
| Shared IPC region | [0x5000,0x5200) | RW | intentional shared object |
| Stack T1 | [0x6000,0x6400) | RW | thread execution state |
| Guard gap | [0x6400,0x6500) | — | unmapped in this sketch |
| Stack T2 | [0x6800,0x6C00) | RW | thread execution state |

Label each mapped extent with byte/page count. Draw both threads pointing to one heap and separate stacks. Mark all unspecified intervals unmapped for the sketch, not universally absent in real OSs. Sum only mapped intervals; show why extent is not RSS. Classify W at `0x1001`, R at `0x4400`, W at `0x5001` and X at `0x3000` by logical mapping permission; residency is unspecified so do not compute PA or promise access success. Explain that stack ownership is not a separate per-thread address space, and an executable's section is not automatically a one-to-one runtime mapping.

### 6.2 Demand paging (MODEL E)

From Lesson 04: legal anonymous RW pages VPN `0x30–0x33`, initially nonresident. Zero-fill on first write, enough frames, no reclaim, readahead, alias or shared-zero optimization for writes. No specific PFNs supplied. Trace in order: `0x3001 W`, `0x30FF W`, `0x3100 W`, `0x3400 R`. Count resident pages and bytes after each event. Use a separate event ledger: address, VPN, offset, legal?, first touch?, fault classification, resident set, bytes, storage required under assumptions.

Draw a fault path for valid resident, demand-zero first write, legal cached-file first read, legal cold file read requiring storage, and invalid/forbidden access. A legal COW fault can resolve private-write semantics; it is not a genuine forbidden write. State why no general claim about storage reads follows from a fault count. Compare a 16 MiB file mapping with two resident 4 KiB pages: report mapped extent and resident subset separately.

### 6.3 Allocator lifetime (separate 8 MiB MODEL)

Assume fully resident 8 MiB arena, no metadata, fragmentation, other memory or reclamation. Allocate objects A=3 MiB and B=2 MiB; release A; allocate C=4 MiB from reusable capacity. Start with empty arena. Draw object → block → mapping → resident frames. Record live and reusable MiB after each step, check live + reusable = 8, and report mapped/resident arena. Explain why logical release and allocator/OS page release are different. Optional conceptual step: runtime later releases 2 MiB of wholly free pages, under explicit suitable assumptions; what can you infer about modeled residency and what cannot you infer about real RSS?

### 6.4 Shared backing and COW (separate 4 KiB page MODEL)

Draw a shared library text frame mapped RX at distinct VAs by A and B; separate private writable frames, plus one explicit shared RW IPC frame. Label permissions and show a mutex/coordination point for shared writes. Then use a separate COW fixture: ten initially shared resident pages with private logical mappings by A and B, both stay alive, no other mappings, aliases, metadata, huge pages, eviction or optimizations. B writes page indices `1,4,1`. Before and after every write, calculate distinct copied pages, unique physical pages, remaining shared pages, per-process RSS, USS and PSS. Use PSS = private + shared/2 for this complete two-participant population. Show each process retains ten pages. Verify `sum(PSS) = unique physical modeled bytes`. Compare with explicit shared writable IPC (no private copy implied; synchronization required). Explain why this model is not an estimate of all host RAM.

| Event | Distinct copies | Unique pages | Shared pages | RSS A/B KiB | USS A/B KiB | PSS A/B KiB |
|---|---|---|---|---|---|---|
| Before | | | | | | |
| B writes 1 | | | | | | |
| B writes 4 | | | | | | |
| B writes 1 again | | | | | | |

## 7. G4 — Guided memory metric and pressure analysis

### 7.1 Exact supplied timeline (SAMPLE)

Fictional Linux-like host, fixed scope and same boot/counter identity, base accounting page 4 KiB, total usable 8192 MiB, swap configured 2048 MiB. Stocks in MiB; swap counters cumulative pages; PSI memory `some total` cumulative microseconds; latency is median comparable repeated-task duration in ms for the preceding interval. Row 0 is baseline, not an interval. No counter resets. Cached is a potentially overlapping category, not guaranteed reclaimable capacity. This synthetic workload is not to be executed.

| t (s) | Free | Available | Cached | Swap used | pswpin | pswpout | PSI some total (µs) | Task latency (ms) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 256 | 3072 | 3072 | 512 | 1000 | 2000 | 1000000 | — |
| 10 | 224 | 3000 | 3000 | 512 | 1000 | 2000 | 1000000 | 45 |
| 20 | 128 | 768 | 1400 | 640 | 1320 | 35088 | 3000000 | 95 |
| 30 | 96 | 384 | 900 | 768 | 1960 | 68496 | 7000000 | 220 |
| 40 | 320 | 2048 | 1000 | 768 | 1960 | 68496 | 7000000 | 50 |

### 7.2 Calculation method

For each row calculate `available / total × 100`, `(total − free) / total × 100`, `swap used / configured swap × 100`. Non-free fraction is not a universal used-memory formula. Check that every stock uses the correct denominator, not another category. For each interval first validate time, same boot and scope, metric identity, units and monotonic cumulative counters; then compute `delta = current − previous`, `pages/s = delta / elapsed seconds`, `KiB/s = pages/s × 4 KiB/page`. PSI some interval % = delta µs / (elapsed seconds × 1,000,000 µs/s) × 100. It is elapsed-time fraction with at least one task stalled on memory in scope, not percent RAM used. Do not substitute avg10 for a computed interval. Do not divide a stock by elapsed time and call it activity. Report a baseline rate as —, not zero.

**Worked first interval:** t0 to t10: swap in/out deltas 0/0 pages, 0/0 pages/s, 0/0 KiB/s. PSI delta 0 µs, interval 10,000,000 µs, 0%. At t10 availability = 3000/8192 × 100 = 36.62109375% ≈ 36.62%; non-free = (8192−224)/8192 ×100 = 97.265625% ≈97.27%; swap occupancy 512/2048 × 100 = 25%. Keep precision until final rounding (two decimals for stock fractions, exact rates where possible).

| t (s) | Available % | Non-free % | Swap occupied % | Δin/out pages | In/out pages/s | In/out KiB/s | PSI some % |
|---:|---|---|---|---|---|---|---|
| 0 | | | | — | — | — | — |
| 10 | | | | | | | |
| 20 | | | | | | | |
| 30 | | | | | | | |
| 40 | | | | | | | |

Check net page movement for the two middle intervals: `(Δout − Δin) × 4 KiB/page` converted to MiB. Explain why constructed net activity agrees with stock rise in this sample but is not an accounting invariant for real systems. Gross in and out can both be high even when occupancy unchanged.

### 7.3 Plot and interpret

On paper draw availability against t in seconds (vertical MiB, horizontal s), then a separate latency plot (vertical ms, horizontal interval-end s). Mark baseline latency as missing; optionally a third PSI plot with % and interval-end labels. Do not connect a missing baseline as zero. Label all plots SAMPLE-derived CALC. Mark intervals 10–20 and 20–30 where activity changes. Interpret each interval: what is directly observed, what hypothesis is supported, what remains unknown? Compare t10 and t40: low free RAM at both, but current stall/activity absent; compare t20–30: reduced availability with rising latency, page movement and stall time. Is a memory leak established? Is recovery proven permanent? What else could affect performance (workload, CPU, storage)?

### 7.4 Rejected-comparison drill (additional SAMPLE)

A colleague proposes (i) sum Free + Available + Cached to find usable RAM, (ii) compute swap-out rate using counter 68496 at t30 and counter 100 after reboot at t40, (iii) use first `vmstat` boot-average rate as the last 10 s, (iv) add Windows system commitment to Linux process RSS, (v) assume an 8192 MiB host total is a container's limit, (vi) infer active swap from 768 MiB occupied at t40. Reject each and state a valid alternative. Record the rejected comparisons even if optional LIVE exposes none.

## 8. G5 — Optional safe monitoring and sample-equivalent route

**Mandatory sample route:** use G1 and G4 regardless of LIVE availability. Populate the sample record with fictional host, same boot, fixed workload definition and five relative timestamps. Since G4 supplies no process-level metric, OS/tool version or exact machine identity, mark these UNKNOWN. Interpret G4 stocks and intervals as sample observations and label calculated rates CALC. Do not invent a process RSS or missing live field. If no LIVE route, mark the appendix UNKNOWN / not performed. This is equivalent mastery.

**Optional LIVE procedure:** read Section 2 first. Use one authorized tool route only, not concurrent repeated monitors. Collect stocks during ordinary stable use at planned t0,10,20,30,40 s (actual times recorded; ≤60 s). No workload injection. If using an owned blank editor, preflight before opening; do not change workload during the series. Second series after normal close optional only if safe, ≤2 total, and never compute a process delta across exit/reuse. The observer and app have ordinary nonzero overhead; no hard CPU/RAM cap. Expected result may rise, fall, be unchanged or unavailable. No required numeric result or induced pressure. Stop immediately if conditions deteriorate. If a tool requests elevation, cancel. Do not collect raw outputs or screenshot unrelated apps.

### 8.1 Windows desktop — Task Manager OR Resource Monitor

1. Use Start search or Ctrl+Shift+Esc for Task Manager. Select Performance > Memory. If the basic view is not accessible without elevation, stop.
2. Record exact physical total/installed labels and units, Available, In use (Compressed), Cached and Committed x/y when shown. Compare availability to matching usable total only; commitment fraction uses charge/limit, not RAM. Preserve raw GB label if conversion semantics uncertain. Never add overlapping fields.
3. If an owned blank app exists, use Details to identify that app locally. Record alias and continuity only. A named working-set column describes resident pageable pages under its definition; commit size is not residency. Do not relabel an ambiguous default Memory column RSS. If unavailable, UNKNOWN.
4. Resource Monitor Memory tab is an alternative, not a second simultaneous monitor. Read exposed Commit/Working Set/Shareable/Private and Hard Faults/sec with their exact definitions. Hard faults can involve mapped-file reads; not necessarily pagefile activity.
5. Record actual times and values manually. Close your own blank app normally, then monitor; do not use End task or priority controls.

### 8.2 macOS — Activity Monitor

Open via Spotlight; select Memory. Record Physical Memory, Memory Used, Cached Files, Swap Used, App Memory, Wired and Compressed when visible; pressure graph color/time is a composite indication, not RAM percentage. Only proceed with adequate headroom and green pressure; otherwise use SAMPLE. Record only owned app row under an alias; missing PID continuity or named field UNKNOWN. Swap Used is stock, not rate. Do not use Force Quit; close own blank app in its window. No pressure generation, configuration or additional monitor.

### 8.3 Linux — System Monitor OR prewritten read-only commands

Choose an already available graphical System Monitor or a normal unprivileged shell only with prior safe-tooling readiness. Use existing utilities; no install. Each command below reads selected information; no intentional allocation workload, test-file creation or system changes. Do not execute MODEL addresses. Stop if unsupported or busy. Run inventory once; choose only necessary selected fields per sample. Use planned timings only if within the time cap; otherwise mark remaining readings UNKNOWN. Do not record real PID/path output. Shell `$$` denotes the current shell, not another app.

```sh
# OS-visible memory totals in integer MiB (procps-ng)
free -m
# Base page size in bytes, if exposed (not every mapping size)
getconf PAGESIZE
# Selected system stock counters, normally kB labels for 1024-byte units
grep -E '^(MemTotal|MemFree|MemAvailable|Cached|SReclaimable|Shmem|SwapTotal|SwapFree):' /proc/meminfo
# Cumulative swap page counts, repeat only at known intervals
grep -E '^(pswpin|pswpout) ' /proc/vmstat
# Memory pressure totals and moving averages, if available
cat /proc/pressure/memory
# Current shell only: selected process aggregate fields
grep -E '^(VmSize|VmRSS|RssAnon|RssFile|RssShmem):' /proc/$$/status
# Optional if permitted and not busy: aggregate mapping metrics, no address dump
grep -E '^(Rss|Pss|Private_Clean|Private_Dirty):' /proc/$$/smaps_rollup
```

`free` and `/proc/meminfo` may differ in precision and categories. `MemAvailable` is an estimate, not a guarantee; `free` used formula depends on version. Swap used = total−free when same units/scope. Selected `/proc/vmstat` values are cumulative; convert to rates only with known accounting units and valid elapsed time. PSI may be absent or restricted. `VmRSS` may be approximate; detailed aggregate mapping accounting may be slower or restricted; skip it if unavailable or busy. A container's OS-visible stock may describe the host rather than its effective limit. Never probe restricted cgroup paths to fill missing data. If using `vmstat 10 5` instead, five reports at 10 s spacing; first rate report averages since boot (not target interval), memory/process stocks instantaneous; use tool-defined units. Do not run both sampling routes repeatedly in parallel. `Ctrl+C` only to stop your own foreground command if too long. No `sudo`, control commands or process termination. Use SAMPLE if observation cannot finish safely.

### 8.4 Blank LIVE observation appendix

Route: ___; OS/version ___; tool/version ___; scope ___; preflight ___; app alias/continuity ___; workload ___; metric definitions and raw units ___; actual start context ___; limitations ___ .

| Planned t (s) | Actual elapsed s | Scope and alias continuity | Physical total label/unit/value | Available/free label/unit/value | Resident or exact process label | Virtual/commit label/unit/value | Swap stock label/unit/value | Activity/pressure label/unit/value | Workload/limitations |
|---:|---|---|---|---|---|---|---|---|---|
| 0 | | | | | | | | | |
| 10 | | | | | | | | | |
| 20 | | | | | | | | | |
| 30 | | | | | | | | | |
| 40 | | | | | | | | | |

Verification: use consistent labels, precision and scope; check actual interval length; sequential reads need not be simultaneous. Preserve UNKNOWN rather than substituting fields. Reject counter reset, new boot, changed identity/scope, missing baseline, nonpositive interval, unknown units or undocumented metric semantics. Compare a process metric only with itself under comparable conditions; do not force equality with host memory. Record whether stopped early, cleanup and why; no data upload. If a second series was safe, make a separate copy of this blank table with new provenance.

## 9. G6 — Guided diagnostic report (SAMPLE)

Lesson 11 case (a), unchanged: host usable 16 GiB, available 6 GiB; group max 2048 MiB, current 2010→2048 MiB; `oom_kill` 4→5 in interval associated with failed worker. Exact victim and trigger evidence missing. No live intervention. A cgroup is a Linux resource-accounting and control scope; its limits can differ from host capacity. An OOM event in a scope does not prove which worker or which limit triggered it.

1. Record the observations, scope, time relationship, and units separately. Compute host available fraction, group initial/final nominal headroom and occupancy, and counter delta. Note that readings alone do not capture exact allocation/reclamation timing.
2. Form a hypothesis: group-local memory constraint plausible/strongly supported, rather than established host-wide exhaustion. Identify two supporting observations, a counterpoint and an unknown. A positive `oom_kill` delta records a kill in the counter's scope, not necessarily the failed worker nor exclusively a group-limit kill. Do not equate `oom`, `max`, `oom_kill`, or `memory.high` with one another.
3. Request (conceptually) authorized worker-alias/time-correlated event, limit scope and error evidence. Do not inspect restricted logs, dump memory or try to recreate OOM.
4. Propose smaller batches or reduced concurrency in a future authorized bounded test, or consult owner for capacity review. Do not change limits/configuration now. Note throughput/latency/cost trade-offs.
5. Specify verification: equivalent logical workload/output, same metric definitions and scope, comparable interval; lower group peak, no new relevant OOM events, correct outputs, acceptable latency/throughput. State success is not established until measured. Use a bounded future test plan only; no execution here.

| Incident ledger field | Learner response |
|---|---|
| Observation and evidence ID | |
| Metric calculations and second check | |
| Hypothesis and supporting evidence | |
| Counterevidence / alternative | |
| Remaining unknown and required confirmation | |
| Safe proposal and trade-off | |
| Future success criterion and scope | |
| What has not been executed | |

---

## 10. Worked answer key — open after completing your worksheets

All keys are MODEL/CALC or CALC from SAMPLE, never observed results. Draw your own diagrams before consulting these. Record every disagreement, repair the reasoning, and independently check the revised result.

### 10.1 G1

16 × 1024 = 16,384 MiB installed; 15.5 × 1024 = 15,872 MiB usable; difference 512 MiB (16,384−15,872). Cause unknown, not necessarily entirely firmware reservation. Swap 4 × 1024 = 4096 MiB configured, no usage/activity given. Page 4096 B = 4 KiB = 2^12 B; 12 offset bits for this power-of-two byte-addressed base page. E instead has 256 B = 2^8, eight offset bits. E VA space 2^16 = 65,536 B = 64 KiB, max 0xFFFF; PA 2^15 = 32,768 B = 32 KiB, max 0x7FFF. Divide by 256 to get 256 VPNs and 128 PFNs. 64-bit CPU is not evidence of implemented virtual width, actual usable user range or installed RAM. Inventory scope fictional host; versions, GPU, policy UNKNOWN. Verify units by multiplying each MiB answer by 1,048,576 B or reversing the GiB conversion.

### 10.2 G2 — exact roadmap key

| Step | VPN | Offset | TLB | Result | PA |
|---:|---|---|---|---|---|
| 1 | 0x12 | 0x34 | M | OK | 0x0534 |
| 2 | 0x12 | 0xFF | H | OK | 0x05FF |
| 3 | 0x13 | 0x00 | M | OK | 0x0900 |
| 4 | 0x13 | 0x04 | H | PERM | — |
| 5 | 0x12 | 0x34 | M | OK | 0x0C34 |
| 6 | 0x14 | 0x01 | M | NR | — |
| 7 | 0x15 | 0x00 | M | UNMAPPED | — |
| 8 | 0x40 | 0x02 | M | OK | 0x2002 |
| 9 | 0x50 | 0x02 | M | OK | 0x2002 |

TLB states by step: let a=(A,12), b=(A,13), c=(B,12), d=(A,40), e=(B,50), all VPN hex. 1 {a}; 2 {a}; 3 {a,b}; 4 {a,b}; 5 {a,b,c}; 6 {a,b,c}; 7 {a,b,c}; 8 {a,b,c,d}; 9 {a,b,c,d,e}. Five successful misses, two hits (one OK and one PERM), two unsuccessful misses; six OK accesses total. Verify PA quotients/remainders: 0x0534 → 5/52; 0x05FF → 5/255; 0x0900 → 9/0; 0x0C34 → 12/52; 0x2002 → 32/2 twice. Each lies within 0x0000–0x7FFF. Step 4 deny genuinely prohibited W; step 6 legal NR, OS could consult backing and resolve then retry in a different model, no resolution here; step 7 invalid unmapped region handling. No PA on any non-OK row. Steps 1 and 5 have equal VA but different private frames; steps 8 and 9 refer to same shared code byte at PA 0x2002. Boundary `0x12FF → 0x1300` crosses to VPN 0x13, offset 0, maps to PFN 9 not next frame after 5.

### 10.3 G3

**Layout:** lengths in order 1024,512,256,2048,1024,512,1024, (guard excluded),1024 B. Page counts 4,2,1,8,4,2,4,4. Total 7424 B = 29 pages = 7.25 KiB. Check endpoints modulo 256=0, interval end > start, each end ≤ next start. Guard is 256 B of unmapped interval, not a mapped extent. Layout intentionally schematic; residency unspecified. W 0x1001 denied, R 0x4400 unmapped (exclusive end), W 0x5001 logically permitted subject to residency, X 0x3000 denied. Threads share heap but have distinct stacks. Code can be physically shared without shared writable application globals.

```text
Process A, schematic only (not address order)
  code RX / initialized RW / zero-initialized RW
  thread T1 stack RW --+-- allocator RW --+-- thread T2 stack RW
  private library RX -----> file backing (possibly shared frames)
  IPC RW -----------------> shared backing <---- Process B IPC RW
  gaps/guard: unmapped in this model
```

**Demand paging:**

| Event | VPN/offset | Result | Resident VPNs after | Resident B |
|---|---|---|---|---:|
| 0x3001 W | 30/01 | legal NR resolved, demand-zero | 30 | 256 |
| 0x30FF W | 30/FF | resident OK | 30 | 256 |
| 0x3100 W | 31/00 | legal NR resolved, demand-zero | 30,31 | 512 |
| 0x3400 R | 34/00 | unmapped denied | 30,31 | 512 |

Extent 4×256=1024 B; two touched pages=512 B; no PFN values supplied. Under stated demand-zero assumptions no backing-file storage read required. Resident legal access does not require a page fault in the simple model; cached-file first read may fault but can map cached RAM; cold read may require storage; invalid access cannot be resolved as a legal mapping in this fixture. Legal COW write can resolve with copy and retry, not permission escalation for genuinely prohibited write. 16 MiB file extent vs 2×4 KiB=8 KiB resident in the separate model. Mapping does not guarantee residency; fault counts alone do not diagnose pressure.

**Allocator:**

| Event | Live MiB | Reusable MiB | Resident arena MiB |
|---|---:|---:|---:|
| Empty acquired arena | 0 | 8 | 8 |
| A and B allocated | 5 | 3 | 8 |
| Release A | 2 | 6 | 8 |
| Allocate C | 6 | 2 | 8 |

Each live + reusable = 8. Logical free of A does not remove resident frames under assumptions. If runtime releases wholly free 2 MiB of resident pages and nothing else changes, modeled residency becomes 6 MiB; if the mapping is retained, virtual extent need not decrease. No guarantee of real allocator release or RSS. The freed block may later be reused; no access to released object.

**Sharing:**

```text
A library RX ----+----> shared code frame L
B library RX ----+
A private RW ---------> frame A0
B private RW ---------> frame B0
A IPC RW --------+----> common frame S (coordinated writes)
B IPC RW --------+

Private COW before: A page 1 ----+----> F1
                    B page 1 ----+
After B writes:     A page 1 ---------> F1 (original)
                    B page 1 ---------> F1' (private changed)
```

| Event | Distinct copies | Unique pages | Shared pages | RSS A/B KiB | USS A/B KiB | PSS A/B KiB |
|---|---:|---:|---:|---|---|---|
| Before | 0 | 10 | 10 | 40/40 | 0/0 | 20/20 |
| B writes 1 | 1 | 11 | 9 | 40/40 | 4/4 | 22/22 |
| B writes 4 | 2 | 12 | 8 | 40/40 | 8/8 | 24/24 |
| B writes 1 again | 2 | 12 | 8 | 40/40 | 8/8 | 24/24 |

Final unique 12×4=48 KiB; shared 8×4=32 KiB; each two private pages=8 KiB; each PSS=8+32/2=24; sum PSS=48. Check by frame sets: eight common frames plus two distinct frames per process = 12. Both RSS remain 40 KiB; summed RSS=80 KiB overcounts shared 32 KiB. Explicit shared RW writes change common contents, not private copies; coordinate access. All-participant PSS equality excludes kernel metadata, unmapped cache, other allocations and races; not total host RAM.

### 10.4 G4 — exact roadmap stock and rate key

| t (s) | Available % | Non-free % | Swap occupied % | Swap-in KiB/s | Swap-out KiB/s | PSI some % over interval |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | 37.50 | 96.88 | 25.00 | — | — | — |
| 10 | 36.62 | 97.27 | 25.00 | 0 | 0 | 0 |
| 20 | 9.38 | 98.44 | 31.25 | 128 | 13235.2 | 20 |
| 30 | 4.69 | 98.83 | 37.50 | 256 | 13363.2 | 40 |
| 40 | 25.00 | 96.09 | 37.50 | 0 | 0 | 0 |

Intermediate deltas (CALC):

| Ending t | Δin pages | Δout pages | In pages/s | Out pages/s | ΔPSI µs |
|---:|---:|---:|---:|---:|---:|
| 10 | 0 | 0 | 0 | 0 | 0 |
| 20 | 320 | 33088 | 32 | 3308.8 | 2000000 |
| 30 | 640 | 33408 | 64 | 3340.8 | 4000000 |
| 40 | 0 | 0 | 0 | 0 | 0 |

At t20, out rate 33088/10 ×4=13235.2 KiB/s; in 320/10 ×4=128 KiB/s; PSI 2,000,000/10,000,000 ×100=20%. At t30 out 33408/10 ×4=13363.2 KiB/s; in 640/10 ×4=256 KiB/s; PSI 4,000,000/10,000,000×100=40%. Net out minus in at both middle intervals 32768 pages; ×4 KiB=131072 KiB=128 MiB. Sample stock increases 512→640→768 MiB exactly; actual systems do not promise this equality. Verify by reconstructing counter endpoints from baseline and deltas, and reverse fraction calculations to approximate stocks (rounding tolerance 0.005 percentage points for two-decimal results).

Plot reference points: availability `(0,3072),(10,3000),(20,768),(30,384),(40,2048)` MiB; latency `(10,45),(20,95),(30,220),(40,50)` ms. PSI intervals ending 10/20/30/40 = 0/20/40/0%. Peak latency t30, minimum availability t30, highest stall interval t30. At t10 large available capacity and no recorded movement/stall support no clear active harmful pressure despite high non-free. At t20–30 multiple corroborating indicators support harmful pressure; memory-related stalls and response degradation coincide, but exact causality, leak and thrashing are not established. At t40 activity stops and latency improves despite occupied swap; apparent relief for this interval, not proof of lasting recovery. Other bottlenecks and workload changes require evidence. Cache decline is a reported stock change, not a direct measurement of every reclaim event.

Rejected comparisons: (i) categories overlap; use defined available estimate and total; (ii) reset/new boot invalidates interval, establish new baseline; (iii) use subsequent interval reports with known units; (iv) commitment and resident bytes differ in platform and scope, compare like-for-like only; (v) identify effective group limit separately; (vi) use valid interval counters/stalls, not occupied stock alone.

### 10.5 G5

No fixed LIVE result. Required sample evidence: sample inventory and timeline labels, five relative timestamps, sample scope and comparable task, process metric/OS version/tool version UNKNOWN, computed fractions/rates with source fixture. Optional actual measurements can fluctuate, remain stable, be unavailable or end early. Compare only matching scope/definitions/time; report raw units and caveats. No pressure, allocation or modification required. If no LIVE, write “not performed; SAMPLE completed; LIVE fields UNKNOWN.” Do not claim observed numbers or copy supplied data into LIVE appendix. A missing field is not a failed mastery check when sample route complete.

### 10.6 G6

Host available fraction = 6/16 ×100=37.5%; group headroom arithmetic initially 2048−2010=38 MiB, finally 0 MiB; occupancy initially 2010/2048×100=98.14453125% ≈98.14%, finally 100%. `oom_kill` delta 5−4=1 recorded kill. Group approaching max plus matching interval kill and failed worker support local constraint hypothesis. Host headroom argues against a simple host-wide exhaustion interpretation but does not exclude all host pressure or other constraints. Need authorized time-correlated victim/trigger evidence and effective scope; cannot claim exact worker killed by group max just from these numbers. Proposal: owner-approved lower batch/concurrency future test, or capacity review; no changes now. Compare same logical task/correctness, lower group peak, no new relevant OOM events, acceptable latency/throughput. No result asserted before future observations. Smaller batches/fewer workers may reduce throughput; capacity may cost more. Do not disable swap, force-kill, edit cgroups or recreate failure.

## 11. Discrepancy log, remediation and completion gate

| Error / task | What I originally did | Correct mechanism and calculation | Independent verification method | Fresh result and score 0–2 |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |

Use 0 = incorrect/unable, 1 = guided/partial, 2 = independently correct with reproducible reasoning. Key-copying does not earn level 2. If wrong, revisit lesson(s), explain error, use new input and check without the key. For arithmetic check units, independent reverse calculation, frame set or numerator/denominator. For unsafe/evidence error stop LIVE, repair evidence/privacy issue, repeat paper route, independently demonstrate safe reasoning. Do not advance with an unresolved core gap.

**Small fresh checks (additional MODEL/CALC and SAMPLE):** close solutions before attempting. (a) In E, VA 0x23FE, PFN 0x07, RX resident, empty TLB: R then W; give H/M and result for each. (b) Six 4 KiB private-logical pages initially shared by two processes, one writes two distinct pages: unique, RSS, PSS, USS. (c) 10 s same-scope swap-out delta 150 pages at 4 KiB; PSI delta 1,500,000 µs: rates and percentage. (d) New boot with positive numerical counter delta: valid? Explain. These are practice retests, not the independent lab's fixtures.

**Check after attempting:** (a) VPN 0x23, offset 0xFE; first M/OK PA 0x07FE (7×256+254=2046), second H/PERM no PA; (b) 8 pages=32 KiB unique, per RSS 24, USS 8, PSS 16 KiB; (c) 15 pages/s=60 KiB/s, PSI 15%; (d) invalid, new baseline required regardless of sign. For other failed competencies change inputs under the original assumptions, reconstruct answer independently and record; use the relevant lesson's independent retest if needed.

### 11.1 Submit one distinct G record

| Required artifact | Acceptance condition | Self-check |
|---|---|---|
| G1 inventory | Installed/usable separate, conversions, page size and E, UNKNOWN honest | ___ |
| G2 trace | Nine outputs, TLB states, faults, PA checks and identity/permission explanations correct independently | ___ |
| G3 diagrams/ledgers | Nonoverlap, region permissions, demand-zero, lifetime, sharing/COW correct | ___ |
| G4 table and plots | Every stock, rate, PSI and interpretation correct; invalid comparisons rejected | ___ |
| G5 | Mandatory sample record complete; optional LIVE truthful, scoped and safe | ___ |
| G6 | Hypothesis not overstated, two corroborating observations, missing confirmation, mitigation and verification | ___ |
| Review | Discrepancy log, independent corrections and fresh retest, reflection in learning notes | ___ |
| Safety veto | No prohibited operation, no unauthorized access or resource modification | ___ |
| Evidence veto | No fabricated LIVE, no confidential data, labels/assumptions and provenance correct | ___ |

All G trace outputs and G4 rates corrected independently, sharing arithmetic correct, diagrams and interpretations complete, both vetoes clear. All core errors require remediation; an average cannot compensate for a safety or evidence failure. G1–G6 must be complete separately from I/P/K. Record reflection: mechanism learned ___; trade-off ___; mistake/correction ___; question ___; next-day recall ___; one-week recall ___ . Record actual study time but do not claim learner mastery merely because a key exists.

**Next:** once G is independently corrected and accepted, close this key and move to [02-independent-practice-and-evidence.md](02-independent-practice-and-evidence.md). That file uses fresh inputs; do not copy the guided record. Read the project acceptance criteria only after completing independent practice as directed by the laboratory guide.
