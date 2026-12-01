# Interpret Memory Metrics and Memory Pressure — Assessed Project

**Module:** 09 — Operating System Memory Management  
**File:** `Projects/01-interpret-memory-metrics-and-memory-pressure.md`  
**Phase:** P — Assessed practical project  
**Estimated focused study:** 4–6 hours, including independent verification and review  
**Project role:** Junior engineer investigating a fictional data-preprocessing worker  
**Required route:** supplied MODEL and SAMPLE fixtures; optional bounded LIVE observation has equal credit, never additional credit.

## 1. Project context, purpose and readiness

**Project brief:** act as a junior engineer asked why a fictional data-preprocessing worker intermittently slows and then fails. Deliver a concise, evidence-led memory review with address-translation demonstration, region/ownership reasoning, accounting, cross-platform metric mapping, and scoped OOM diagnosis. Do not manipulate system settings or reproduce the incident. The supplied fictional dataset represents a Linux-like host and memory-limited worker group. The paging model E is independent of that host's real page size. User request prescribes inspection/interpretation, not implementing an OS or profiling application. The assessed project is completed on paper or in an ordinary document; optional live observation demonstrates tool literacy without changing workloads.

**Prerequisites/tools:** G/I mastery, calculator, drawing tool or paper, Markdown/table or ordinary document, optional native monitor; no required scripting, elevated privileges or advanced Linux. Safety preflight §4.2 before any live action. Record sample/LIVE/UNKNOWN labels. Scope the host and group separately; group metric `memory.current` includes memory charged to group under its policy, not equivalent to sum RSS; limit is configured hard cap, not host RAM. All project cases are SAMPLE or MODEL, not actual reports. Do not inspect real group limits unless already safely available; fixtures suffice.

The deliverable is an engineering memory review, not a script, a real incident investigation, or an operating system implementation. The purpose is to connect address translation and protection to observable resource accounting and credible failure diagnosis. A correct answer must describe what the evidence establishes, what it merely supports, and what is still missing. There is no mandatory cloud service, purchase, installation, administrator access or new workload.

### 1.1 Entry gate

Read [project navigation](README.md) and [project acceptance criteria](project-acceptance-criteria.md) before starting. Complete [guided laboratory](../Labs/01-interpret-memory-metrics-and-memory-pressure-guided-lab.md) and [independent laboratory](../Labs/02-independent-practice-and-evidence.md) with separate evidence records; clear their safety and evidence vetoes. Each of the eleven theory gates must be independently at level 2. If a required skill is missing, revisit it before attempting P. Do not assume mastery simply because materials have been delivered.

| Prerequisite lesson | Required competency in this project |
|---|---|
| [01 — physical versus virtual addresses](../01-physical-versus-virtual-addresses.md) | Address widths, units and address capacity |
| [02 — process address spaces and isolation](../02-process-address-spaces-and-isolation.md) | Isolation and context-specific permissions |
| [03 — pages page tables mmu and tlb](../03-pages-page-tables-mmu-and-tlb.md) | Page tables, offsets, MMU and TLB |
| [04 — page faults demand paging and memory mapping](../04-page-faults-demand-paging-and-memory-mapping.md) | Fault resolution and mapping semantics |
| [05 — stack heap code and data segments conceptual](../05-stack-heap-code-and-data-segments-conceptual.md) | Region purpose, layout and thread stacks |
| [06 — allocation deallocation and object lifetime intuition](../06-allocation-deallocation-and-object-lifetime-intuition.md) | Allocation, lifetime and retention |
| [07 — shared libraries and shared memory mappings](../07-shared-libraries-and-shared-memory-mappings.md) | Shared libraries and IPC |
| [08 — swap pagefile and memory pressure](../08-swap-pagefile-and-memory-pressure.md) | Reclamation, swap and pressure |
| [09 — resident memory virtual memory and page cache](../09-resident-memory-virtual-memory-and-page-cache.md) | RSS/PSS/USS and metric scope |
| [10 — copy on write and memory sharing awareness](../10-copy-on-write-and-memory-sharing-awareness.md) | Copy-on-write first-write accounting |
| [11 — out of memory failures and safe diagnosis](../11-out-of-memory-failures-and-safe-diagnosis.md) | Scoped OOM diagnosis and safe mitigation |

### 1.2 Work plan and outputs

| Task | Deliverable | Suggested minutes | Primary acceptance criteria |
|---|---|---:|---|
| P1 | Inventory, ten-row address trace and TLB state ledger | 35–50 | AC01, AC02 |
| P2 | Three architecture diagrams and allocation ledger | 40–60 | AC03, AC04 |
| P3 | Four-process accounting and two-process COW ledger | 35–50 | AC05 |
| P4 | Metric dictionary, complete timeline and three plots | 55–80 | AC06, AC07, AC08 |
| P5 | Scoped diagnosis and four counterfactual analyses | 35–50 | AC09, AC10 |
| P6 | Evidence appendix, independent recheck, report and review | 40–70 | AC11, AC12 (and AC01/AC10) |

Total: 240–360 minutes. These estimates are planning aids, not mastery evidence. Use paper or an ordinary private document for the learner report. Record your first attempt before checking the key. The key is intentionally after P6. It is not a substitute for your own diagrams and calculations. The assessed project must be separate from G and I; do not copy their numbers or claim their evidence as P. Keep the original fixture inputs unchanged; append corrections to your own report rather than editing a source fixture. No extra curriculum-tree files are required.

## 2. Safety, scope and evidence contract

The mandatory route is a paper simulation using the supplied fixtures. All addresses and process/group aliases in P are invented. The timeline and events are fictional, not a benchmark or evidence of real operating-system activity. Use the following labels consistently.

| Label | Use |
|---|---|
| THEORY | Explanation of a mechanism or documented definition |
| MODEL | Assumed paging/allocator/sharing model |
| CALC | Arithmetic or logical result derived from stated inputs |
| SAMPLE | Supplied fictional measurements or diagnostic events |
| LIVE | Actual learner observation made within the safety contract |
| UNKNOWN | Information not accessible, supplied or verified |

Do not treat the author key as LIVE. Unknown values are not zeros. Separate author validation, learner demonstration and documentation-derived definitions. Use only anonymous aliases H, G1/G2, W1/W2, A/B/C/D or your own non-identifying aliases. No actual memory addresses, raw PIDs, paths, credentials, usernames, private memory contents, command-line arguments, environment variables or unrelated screenshots. Do not access real page tables, pagemap, arbitrary memory or restricted mappings. Do not collect raw system logs; use the supplied case and request only an authorized, redacted correlation summary in a hypothetical future investigation.

### 2.1 Optional observation boundary (not required)

Read the full bounded procedure in [Labs README](../Labs/README.md) and the [guided lab](../Labs/01-interpret-memory-metrics-and-memory-pressure-guided-lab.md). Do not reproduce the failure, run a workload, allocate memory intentionally, induce swap or OOM, change cache/overcommit/pagefile/swap settings, install tools, disable protections, edit limits, change drivers/kernel or terminate other processes. No privileged access or elevation. Use a single existing built-in monitor or ordinary unprivileged shell, and at most one disposable blank learner-owned text editor; no new workload or deliberate thread creation. Five samples 10 seconds apart, no more than 60 seconds per series, at most two series per session, total session at most 15 minutes. Reuse an approved series if appropriate, with clear provenance and a distinct P interpretation; a new live session is not required. Test payload allocation = 0 B; intentional swap activity = 0; test-file size = 0. Ordinary OS/monitor/editor overhead is not hard-capped by these figures. No test-file writes, probes or network transfers. Do not open the blank app if headroom is uncertain, available memory is below 512 MiB, policy forbids it or pressure is present. This is a conservative lab boundary, not an OS health threshold. On Windows also avoid near-limit commitment; on macOS require green pressure and adequate headroom or use SAMPLE. Cancel any privilege request. Stop if pressure or responsiveness changes unexpectedly, headroom falls, a command hangs, or authorization is uncertain. Close only your own blank app normally; do not interrupt others or lose unsaved data. Seek local IT support for instability. No second attempt to create a desired effect.

| Preflight and cleanup item | Learner entry (blank) |
|---|---|
| Route, authorization, scope, OS/tool/version or UNKNOWN | |
| Stable responsiveness and applicable headroom checks | |
| Planned interval, series count and permitted resources | |
| No prohibited operation / stop conditions understood | |
| Actual stop reason, actions and normal cleanup (or SAMPLE: no live action) | |

## 3. Mathematical and architectural conventions

Use B for byte, KiB = 1024 B, MiB = 1024 KiB and GiB = 1024 MiB. Decimal GB means 10^9 B. Preserve tool labels and rounding if uncertain. Keep full precision until final display (two decimal places for percentage tables; one or more places if needed for rates). Model E is independent of H, and the MiB allocator and 4 KiB sharing examples are separate educational models. Never fit these larger examples into E's tiny physical space.

| E parameter | Value |
|---|---|
| Addressability | One byte per address |
| VA | 16 bits, 0x0000–0xFFFF, 64 KiB theoretical coverage |
| PA | 15 bits, 0x0000–0x7FFF, 32 KiB modeled RAM |
| Page/frame | 256 B = 2^8 B |
| VPN / PFN / offset | 8 / 7 / 8 bits; 256 possible VPNs; 128 frames |
| Entry | Abstract single-level entry with logical R/W/X permissions and residency |
| TLB | Key (process, VPN); initially empty; no eviction in trace |

No huge pages, aliases within one process, ASLR, kernel mappings, dirty/accessed accounting or timing model in E. All accesses are single-byte user-mode accesses; X means instruction fetch. Unspecified VPN means unmapped. NR is a legal nonresident entry if logical permission allows the access. No PA for NR, PERM or UNMAPPED at that step. No automatic fault resolution in the trace. A TLB hit never bypasses permissions. Install a translation only after a valid permitted resident lookup; never install a failed miss. Mapping changes require invalidation before affected cached translations are reused. Actual hardware and operating systems may use multiple levels, tags, refill strategies and other metadata; these are not modeled. Compute:

```text
VPN = floor(V / P)            offset = V mod P
V = VPN × P + offset          PA = PFN × P + offset (only if OK)
0 <= offset < P               0 <= PFN < 128 in E
```

For the second method, split the four-digit VA into the first two hex digits (VPN) and the last two (offset), concatenate a valid PFN with the same offset, and check the physical bound. Confirm the result by reconstructing the decimal byte address. The formulas for stocks, rates and accounting are introduced beside their tasks; verify every result independently.

## 4. Assessed tasks — complete before reading the key

### P1. Inventory and translation contract

Fictional host H: 64-bit MMU system, installed=16 GiB, OS usable=15.5 GiB, base page=4 KiB, configured swap=4 GiB, process group hard limit=2048 MiB. Identify difference 512 MiB between installed and usable, unknown actual cause; do not subtract group limit from host total to infer user-available memory. Explain E differs (16-bit VA, 15-bit PA, 256 B pages). Calculate all E accesses with empty TLB; annotate first address, largest PFN boundary, legal NR, unmapped and permissions. PFN 0x18 is intentional shared writable IPC.

**P paging table (MODEL E):**

| Process | VPN | PFN | Permission |
|---|---|---|---|
| A | 0x08 | 0x7F | RX |
| A | 0x09 | 0x10 | RW |
| A | 0x0A | NR | RW |
| A | 0x31 | 0x18 | RW |
| B | 0x08 | 0x11 | RX |
| B | 0x41 | 0x18 | RW |

Trace these accesses in order (each one byte):

| Step | Process | VA | Operation |
|---:|---|---|---|
| 1 | A | 0x08FF | X |
| 2 | A | 0x0900 | R |
| 3 | A | 0x0904 | W |
| 4 | A | 0x0800 | W |
| 5 | B | 0x08FF | X |
| 6 | A | 0x0A10 | W |
| 7 | B | 0x0900 | R |
| 8 | A | 0x31C0 | W |
| 9 | B | 0x41C0 | R |
| 10 | B | 0x4101 | X |

#### Procedure and evidence

1. Build the inventory table in common units. Explain the difference between installed RAM and usable RAM without inventing a cause. Record OS version, guest/container status and hardware model as UNKNOWN unless supplied. Host H is not the page model E. Compute the offset bit count for H's base page size, then separately compute E's address count, maximum address, page counts and offset bits. Do not assume 64-bit CPU means 2^64 usable addresses.
2. Starting with an empty TLB, split each supplied VA using quotient and remainder. Write the operation and context. Look for a context-specific cache entry; if absent, consult only that context's supplied table. On a miss, determine legal access and residency before installation. Record a hit even if permission fails. No actual page faults are executed; NR remains NR.
3. Record the PA only if OK; verify it by both arithmetic and hexadecimal decomposition. Trace the highest physical byte and the next-page boundary (different virtual pages need not be contiguous in RAM). Compare A's and B's 0x08 VPN entries. Compare the shared IPC physical byte across A and B and explain visibility requires correct synchronization, not just matching addresses. Do not infer a real byte value.
4. Show final TLB contents and explain why a TLB miss can succeed without a page fault. Keep failed operations distinct from a legal fault that an OS could resolve later.

| Inventory field | Supplied scope/label | Original value | Converted value / interpretation | Evidence label |
|---|---|---|---|---|
| Installed/usable physical RAM | H | | | |
| Base page size / offset width | H | | | |
| Swap capacity | H | | | |
| Group limit | G1/G2 | | | |
| VA/PA ranges and page counts | E | | | |

| Step | Context/VA/op | VPN | Offset | Hit/miss | PFN or reason | Permission/residency result | PA or — | TLB after step | Second-method check |
|---:|---|---|---|---|---|---|---|---|---|
| 1 | | | | | | | | | |
| 2 | | | | | | | | | |
| 3 | | | | | | | | | |
| 4 | | | | | | | | | |
| 5 | | | | | | | | | |
| 6 | | | | | | | | | |
| 7 | | | | | | | | | |
| 8 | | | | | | | | | |
| 9 | | | | | | | | | |
| 10 | | | | | | | | | |

### P2. Draw virtual-memory architecture and lifecycle

Create three distinct diagrams: (a) two process address spaces with private pages, shared IPC, R/W/X, MMU+TLB and table walk; (b) fault-resolution workflow with legal demand-zero, cached file, storage-backed, COW and illegal access branches; (c) process memory layout and object ownership (code/data/stack/heap/mapped regions, shared library and two thread stacks). Use invented addresses, not real address dumps. Explain different VAs can map same physical byte; TLB key context matters; check permissions even on hit. Define file-backed/anonymous and shared/private independently. In allocation case use 20 MiB fully resident arena, live objects 8+5+3 MiB; release 5 and allocate 4; compute live/reusable and why RSS can stay unchanged. Provide a safe mitigation for unwanted retention without writing code or freeing arbitrary memory.

#### Procedure and evidence

Produce three separately labeled diagrams, not three names for the same drawing. A hand sketch is sufficient. Draw arrows that show the data or mapping relationship; include legend and assumptions.

- **Diagram A — translation and isolation:** two separate virtual spaces; A's and B's private pages, one shared IPC frame, context-keyed TLB, MMU, page-table lookup on miss, permission check on both hit and miss, valid PA with unchanged offset. Annotate an illegal write and NR path; never draw a successful PA for either at that step.
- **Diagram B — faults:** CPU translation/protection exception; kernel examines mapping legality and logical permissions; legal demand-zero, cached-file, storage-backed and COW branches; failure to resolve a legal access (limits, backing error); update mapping and ensure translation consistency before retry. An invalid or prohibited access is not remedied by automatically granting access.
- **Diagram C — layout and ownership:** invented code/text, read-only data, initialized and zero-initialized data, dynamic allocation, mapped file/library, two thread stacks and guard gap. Label R/W/X, intended mapping and process ownership. Distinguish private writable library/application state from shared read-only code. Region purpose, backing, permission and current residency are distinct. No universal layout order or stack growth direction is assumed.

For a reproducible layout, choose disjoint half-open page-aligned ranges in E, show size as end minus start and divide by 256 B for page count. Not all regions need be resident, and the P1 table is a separate partial translation fixture, not a complete process layout. State that your schematic is independent of that table unless explicitly matching entries. Show how one process's threads share heap/regions while retaining their own execution state. Explain why a mapped file may be only partly resident.

For the allocator ledger, distinguish live application bytes, reusable allocator blocks, mapped extent and resident arena. Ignore metadata, eviction and fragmentation for the supplied ideal arena. Assume the 4 MiB request fits reusable storage. Explain what would change if the allocator returned wholly free pages to the OS (not guaranteed). Do not propose manually freeing memory of other processes. A future authorized review of object ownership or bounded cache retention is appropriate if evidence supports unwanted retention.

| Event | Live objects and sizes | Live total MiB | Reusable MiB | Mapped MiB | Resident MiB | Balance check |
|---|---|---:|---:|---:|---:|---|
| Initial arena | | | | | | |
| Release object of 5 MiB | | | | | | |
| Allocate object of 4 MiB | | | | | | |

| Backing and sharing axes | Private | Shared |
|---|---|---|
| Anonymous | | |
| File-backed | | |

Fill the cells with a conceptual use case and write behavior. Include the rule that shared writable IPC needs coordination and that file visibility is not durability. A logically writable private mapping may temporarily use hardware write protection for COW. Permanently forbidden writes are different.

### P3. Resident accounting and COW

Four processes with 4 KiB pages: A,B,C,D each map one shared 24-page resident library, plus private resident pages 10,14,20,28 respectively. No other pages, metadata or aliases. Compute per-process RSS/PSS/USS and unique physical pages/bytes; compare sum RSS to true unique. Separately, two processes share 20 private-logical resident pages under COW. Child writes pages 0,1,1,5,6,6,9; parent writes pages 3 and 5 (page 5 already private on each side because child wrote it); all pages resident, no other references/metadata, no new copies on already-private writes. Compute shared count, new frames, unique bytes, individual RSS/PSS/USS. Draw first-write and repeat-write arrows. Discuss why worker count and private-write pattern influence total RAM budget; no real fork experiment.

#### Procedure and evidence

Use a separate accounting model with exactly the stated fully resident 4 KiB pages, no aliases, extra owners or overhead. A process's RSS counts all its resident mappings once in this model. PSS (proportional set size) apportions each resident frame by its mapping count; USS (unique set size) counts frames exclusively mapped by that process here. Actual counters have exceptions and may be approximate. Sum RSS may count one frame several times. Do not assume that summing PSS equals total host RAM or that USS equals memory immediately released on exit.

```text
RSS_i = (private_i + shared_i) × page size
PSS_i = private_i × page size + sum(each mapped shared frame size / sharers)
USS_i = private_i × page size
unique = count of distinct physical frames × page size
double-count = sum RSS − unique (for this fully specified model)
```

For the library fixture, calculate in pages first and convert to KiB and B. Independently count the shared library only once, then add every private set. Confirm sum PSS agrees with unique for this complete population. For COW, draw original logical pages and physical frames, then process each write in order. A first relevant write to a still-shared private-logical page creates one additional frame in this model. Both sides then have distinct frames for that logical page; a later write on either side needs no new copy. Track the set of split page numbers, not merely the number of writes. Initial and final RSS need not change. Explain why a common writable IPC mapping instead retains common content and requires synchronization.

| Process | Private pages | Shared pages | RSS KiB | PSS KiB | USS KiB |
|---|---:|---:|---:|---:|---:|
| A | | | | | |
| B | | | | | |
| C | | | | | |
| D | | | | | |
| Sum | | | | | |

| COW event | Page | Already split? | Additional frame? | Split set | Shared pages | Total frames |
|---|---|---|---|---|---:|---:|
| Initial | — | — | — | | | |
| Child W 0 | | | | | | |
| Child W 1 | | | | | | |
| Child W 1 | | | | | | |
| Child W 5 | | | | | | |
| Child W 6 | | | | | | |
| Child W 6 | | | | | | |
| Child W 9 | | | | | | |
| Parent W 3 | | | | | | |
| Parent W 5 | | | | | | |

| COW state | Unique frames / KiB | Shared frames / KiB | Each RSS KiB | Each PSS KiB | Each USS KiB |
|---|---|---|---:|---:|---:|
| Initial | | | | | |
| After child writes | | | | | |
| After parent writes | | | | | |

Explain the first-write cost and why more workers and additional private writes can increase physical footprint. Do not extrapolate this ideal count to actual runtime overhead or guaranteed sharing of model weights.

### P4. Host and workload-group memory timeline

SAMPLE: host usable=15.5 GiB=15872 MiB, swap total=4096 MiB, page units=4 KiB, same host boot/scope through all six samples. Group limit=2048 MiB; group identity unchanged through t40; at t50 restarted as G2 (new event counter scope), so no group-event delta t40→t50. `oom_kill` is group cumulative events, `pswpin/out` host cumulative pages, `some total` host cumulative µs. Latency for matched workload supplied as median per prior interval; no latency for failed interval; at t50 new smaller workload, do not claim like-for-like speedup. RSS/virtual process row belongs to stable worker W1 until t30, absent t40, new W2 at t50; never compute cross-identity RSS rate. Values in MiB except counters/time. Cache value overlaps other fields and is not a sum component.

| t(s) | Host free | Host available | Host cached | Swap used | pswpin | pswpout | PSI some total | Group ID | Group current | Group oom_kill | Worker ID | Worker RSS | Worker Vsize | Latency ms |
|---:|---:|---:|---:|---:|---:|---:|---:|---|---:|---:|---|---:|---:|---:|
| 0 | 500 | 7000 | 4000 | 512 | 200 | 300 | 100000 | G1 | 1200 | 0 | W1 | 600 | 4096 | — |
| 10 | 480 | 6800 | 3950 | 512 | 200 | 300 | 100000 | G1 | 1500 | 0 | W1 | 900 | 4096 | 55 |
| 20 | 400 | 6000 | 3500 | 512 | 200 | 300 | 100000 | G1 | 1850 | 0 | W1 | 1250 | 4096 | 100 |
| 30 | 380 | 5700 | 3400 | 512 | 200 | 300 | 100000 | G1 | 2040 | 0 | W1 | 1500 | 4096 | 220 |
| 40 | 520 | 6900 | 3450 | 512 | 200 | 300 | 100000 | G1 | 350 | 1 | — | — | — | failed |
| 50 | 510 | 6800 | 3500 | 512 | 200 | 300 | 100000 | G2 | 900 | 0 | W2 | 450 | 2048 | 50 |

Supplied error record (fictional): at t35 worker W1 reports allocation failed while batch queue is full; at t36 service supervisor reports W1 terminated unexpectedly, no kernel log linking exact victim in dataset. Group oom_kill rises from 0 to 1 by t40; group memory current drops. At t50 new worker starts with fewer batches and smaller inputs (not comparable workload). Task: calculate host available and non-free percentages, swap occupied percentage, all host interval swap rates and PSI interval fractions; group headroom and fraction at each sample; valid W1 RSS delta rates; explain event counters and reject invalid identity comparisons. Do not infer process kill from an arbitrary exit code. Plot host availability (GiB or MiB with units), group current with hard limit (separate axis/panel), W1 resident values until exit. Annotate t35/t36/t40 as reported events not proven causal chain. Treat group-limit hypothesis strongly supported by local events, host pressure not evidenced by given host metrics; exact victim/cause still requires authorized event correlation, no production changes.

#### Procedure and evidence

First build a metric dictionary. Each metric has a scope, unit, interpretation and non-inference. P4 records synthetic Linux-like quantities; Windows/macOS definitions are conceptual comparisons, not converted P4 measurements. Revisit Lessons 08–09. Use the reference links in Section 7 to confirm the exact metric semantics. In the supplied model group current is charged memory, not sum of RSS, and hard-limit headroom is arithmetic, not a guarantee of allocation success. Group-local and host-wide pressure are separate. Real `memory.max` may be exceeded temporarily in some circumstances; no runtime behavior is inferred from this snapshot alone.

| Metric family | Scope and unit | Definition | What cannot be inferred |
|---|---|---|---|
| Linux usable/free/available/cached | | | |
| Linux swap used and cumulative page transfers | | | |
| Linux RSS/virtual size/PSS/USS | | | |
| Linux PSI some total | | | |
| Group current/max and oom_kill | | | |
| Windows working set, private commit, system committed x/y | | | |
| macOS pressure, app/wired/compressed/cached/swap used | | | |
| Page cache versus CPU cache, TLB, device cache and application cache | | | |

Use these formulas with explicitly matched denominators:

```text
Available % = available / usable × 100
Non-free % = (usable − free) / usable × 100
Swap occupied % = occupied / configured swap × 100
Group headroom MiB = hard limit − current
Group current % = current / hard limit × 100
Swap transfer rate KiB/s = delta page counter × 4 KiB/page / delta seconds
PSI some % = delta some total (µs) / (delta seconds × 1,000,000) × 100
Worker RSS change MiB/s = (later RSS − earlier RSS) / delta seconds
Group kill delta = later counter − earlier counter, only within same scope
```

For every interval: check scope, identity, boot/counter continuity, positive duration, units and metric definition before subtraction. A valid zero delta is different from an invalid interval, missing sample or no baseline. Here all five host intervals are valid, including t40→t50; the group-event interval t40→t50 is invalid because the group changed, and W1 rates cannot cross disappearance/restart. Do not substitute W2 for W1 or infer zero RSS when W1 is absent. A new group's stock can be displayed as its own value, not a continuous trend or recovery. A change in workload invalidates a like-for-like latency conclusion. Cache overlaps other system memory fields; never force an additive total. Non-free percentage is not a universal definition of used memory.

| Time s | Available % | Non-free % | Swap occupied % | Group headroom MiB | Group current % | W1 RSS change MiB/s | Group kill delta |
|---:|---:|---:|---:|---:|---:|---|---|
| 0 | | | | | | | |
| 10 | | | | | | | |
| 20 | | | | | | | |
| 30 | | | | | | | |
| 40 | | | | | | | |
| 50 | | | | | | | |

| Interval s | Host swap-in KiB/s | Host swap-out KiB/s | Host PSI some % | Group/worker validity reason |
|---|---:|---:|---:|---|
| 0–10 | | | | |
| 10–20 | | | | |
| 20–30 | | | | |
| 30–40 | | | | |
| 40–50 | | | | |

Draw three separate time panels, all with time in seconds on x axis, and MiB on y axis. For host available connect all six points (same host). For group current plot G1 through t40 and G2 as a separate point at t50; add horizontal 2048 MiB limit and annotate scope restart. For W1 RSS plot t0 through t30 only; annotate t35 allocation error, t36 unexpected termination and t40 missing row. Display W2 at t50 as a distinct marker if desired, not a continuation. No connecting line between different identities. Write the latency values as annotations on their prior intervals, and mark the failed interval and new workload separately. A hand-drawn plot with exact labeled points is equivalent; no code required.

#### Incident worksheet (P4)

| Evidence or reported event | Observation, not interpretation | Hypothesis supported/against | Unknown or alternative | Next authorized confirmation |
|---|---|---|---|---|
| Host available, swap rates, PSI | | | | |
| Group current and hard limit | | | | |
| Stable W1 identity/RSS/Vsize/latency | | | | |
| t35, t36, t40 event record | | | | |
| t50 G2/W2/new workload | | | | |

Distinguish allocation error, reported termination, and group OOM kill event. The counter records kills of processes belonging to the accounting scope; hierarchical/local semantics and trigger matter. It does not prove W1 was the killed process or that the local limit caused the kill. Missing victim correlation is a central uncertainty. State competing explanations (other process killed, application-level allocation limit or unrelated termination), and what matching authorized event evidence is needed. Host metrics show no recorded swap movement or PSI stall delta over the sample intervals; they do not guarantee pressure was absent at all times or in all scopes. Avoid conclusions from free RAM alone. Describe a later authorized matched-input test with smaller batches or concurrency, correct output and lower group peak, no relevant new OOM events and acceptable latency. Do not treat t50 as this test.

### P5. Counterfactual diagnosis and platform awareness

Compare these alternative SAMPLE cases (distinct from P4):

- Windows host 8 GiB physical, 2.5 GiB available; committed 11.75/12 GiB; attempted additional private commitment 512 MiB. With fixed limit/no concurrent releases, headroom=0.25 GiB=256 MiB, request larger. Commit constraint plausible; verify exact allocation error and measured commitment at time. Do not suggest disabling pagefile or editing it. Safe proposal: reduce allocation or seek approved capacity review.
- macOS host 8 GiB physical; Memory Pressure green at t0, yellow at t10, red at t20 with latency rising, compressed grows 0.5→1.2→1.8 GiB, Swap Used 0.3→0.8→1.2 GiB; pressure and degraded responsiveness support resource constraint, swap stock changes not exact swap-in/out rates. No numeric Linux PSI equivalence, no fixed universal pressure threshold. Use supplied scenario only.
- Application explicitly reports CUDA/device allocation failure with host available 6 GiB and device allocation near device limit (SAMPLE). Distinguish GPU memory allocation from host OOM; exact GPU allocator behavior deferred to 16. No GPU stress or driver changes.
- Same process RSS after three identical bounded batches 400→600→600 MiB, virtual size constant, no latency issue; intentional caching/pool retention plausible, leak unproven. Need repeated comparable workload, retained object/allocator evidence in future profiling module. No induced leaks.

For each make a table: observation, inferred constraint, alternative, supporting evidence, missing evidence, mitigation and validation. Rank evidence: direct matching authorized error/event > corroborated trend > single snapshot > guess. Strong evidence is not permission to alter system. Root cause confirmed only when appropriate scoped event/limit/workload evidence ties failure to cause and alternative explanations are sufficiently ruled out; remediation effectiveness separately validated.

#### Procedure and evidence

Treat the alternatives as four separate cases, not simultaneous observations of P4. Use the same seven-column structure for each. Explain what actually failed (allocation, workload responsiveness, termination or suspected retention) and at which resource scope. A Windows commitment limit is not Linux RSS; macOS pressure is not PSI; GPU device memory is a distinct resource domain although hardware may share physical memory; a plateau in RSS does not prove or disprove a leak. Use fixed-limit and no-release assumptions for the Windows arithmetic, and label the conclusion conditional. Do not use any real logs or change system settings. Proposals concern a later authorized bounded test by an appropriate owner, not instructions to run a test in this module.

| Case | Observation | Inferred constraint | Alternative | Supporting evidence | Missing evidence | Proposed mitigation and validation |
|---|---|---|---|---|---|---|
| Windows commitment | | | | | | |
| macOS pressure | | | | | | |
| GPU device allocation | | | | | | |
| Retained memory | | | | | | |

For each case, require at least two supporting observations if available; otherwise explicitly mark missing evidence. Distinguish a symptom from a likely constraint and a confirmed causal mechanism. A mitigation recommendation is incomplete without a verification condition and a correctness check. Do not declare that a proposed change succeeded.

### P6. Observation or sample equivalence, reproducibility and handoff

Use §6.2 one approved OS route or sample route. Required: five time points (if only P4 use six), record metric names/units, scope/identity, workload, interval, installed/usable if known, process metric, swap stock and one activity/pressure metric where available; if missing show why and use relevant sample. Use same definitions each row; do not compare unlike metrics; note uncertainty and no prediction of specific live result. No additional memory allocation or workload. Close owned blank app normally and record cleanup. Independently verify calculation ledger using calculator or second method, record any discrepancy and correction. Cite source register entries relevant to each mechanism and metric. Write one-page conclusion: scope, evidence, likely cause and what cannot yet be concluded, safe mitigation proposal, verification conditions (same logical output and matched workload, lower group peak, no relevant new OOM events, acceptable latency), limitations and handoff. No real root cause or remediation claimed for fictional case. User may optionally use a hand-drawn report; no files beyond requested curriculum design added.

#### Procedure and evidence

Choose one route. For SAMPLE, use all six P4 points (not just five), and preserve the changes in worker/group identities and workload. No installation, live measurement, cleanup or system access is necessary. For optional LIVE, the original P4 calculations are still mandatory. Follow Section 2 and the approved observation procedures in the guided lab; do not try to recreate P4. Use one stable OS route: Windows Task Manager Performance > Memory and named Details metric where available; macOS Activity Monitor Memory pane; Linux existing System Monitor or authorized ordinary shell and the prewritten read-only commands in the guided lab. Never collect raw PIDs or output containing sensitive process information. Record exact field names, reported units, tool version if known, scope and time; omit unsupported fields with UNKNOWN. Windows Resource Monitor can be an alternative to Task Manager if already available without elevation, not a concurrent second monitor. On Linux, `free`/`vmstat` definitions vary by version, the first rate report of `vmstat` may be boot-averaged, and `/proc` can expose host rather than effective container capacity. Do not assume `getconf PAGESIZE` gives every mapping size. Preserve the sample route if any field is unavailable. No requirement to obtain process PSS/USS live, access cgroup controls, or observe an actual page fault.

| Sample time | Scope and identity alias | Physical total/installed label and unit | Available/free label and unit | Process metric label/unit | Virtual or commit label/unit | Swap stock label/unit | Activity or pressure label/unit | Workload/limitations |
|---|---|---|---|---|---|---|---|---|
| t0 | | | | | | | | |
| t10 | | | | | | | | |
| t20 | | | | | | | | |
| t30 | | | | | | | | |
| t40 | | | | | | | | |
| t50 (P4 SAMPLE only) | | | | | | | | |

For optional LIVE enter actual times, not assumed times if observation differs. If only P4 is used, the supplied timeline with definitions and limitations serves as this appendix; do not copy it and label it LIVE. Record reason for choosing SAMPLE (e.g. educational design or unavailable field) and route-specific cleanup (not applicable for paper). Time-series verification checks scope and identity before calculating; a missing field does not block mastery if its equivalent sample interpretation is complete. Record redaction confirmation and no real system changes.

#### Independent verification and final report

Before opening the key, create a calculation ledger with a separate check method. Examples: reconstruct VAs from quotient and remainder; independently enumerate unique frame identities; use complement of free fraction for non-free; reconstruct page-count delta from rate × interval / page size; verify headroom + current = limit. Verify percentages and units without relying on rounded intermediate values. Validate plot coordinates against original tables, separate group segments, and leave missing points absent. For numerical results verify the unrounded calculation, not exact formatting alone.

| Item | Original input and units | First result / method | Independent method and result | Difference | Correction / fresh retest |
|---|---|---|---|---|---|
| P1 trace | | | | | |
| P2 arena | | | | | |
| P3 sharing and COW | | | | | |
| P4 stocks and intervals | | | | | |
| P5 Windows headroom | | | | | |

Your report should be understandable without the reviewer guessing assumptions. Use the following sequence within one private report or learning-notes entry; no extra required curriculum files:

1. Scope, route, environment inventory, safety and limitations.
2. P1 original inputs, all translations and second-method checks.
3. P2 three diagrams, mapping axes, lifecycle ledger and explanations.
4. P3 library and COW tables, frame drawings and engineering implications.
5. P4 metric dictionary, raw inputs, stock and interval ledger, rejected comparisons and three plots.
6. P4 incident evidence and P5 counterfactual table; bounded mitigation proposal and validation conditions.
7. P6 evidence appendix, reference notes, calculation verification, discrepancy/remediation log and concise conclusion.

Write a one-page executive-style technical conclusion: what resource scope was investigated; which observations support the leading hypothesis; what is not known; the next authorized evidence to request; the proposed future mitigation and a matched-workload correctness/performance verification plan. Include all source statuses and limitations. Keep unverified performance results out of the conclusion.

## 5. Worked solutions — open only after completing your first attempt

The following are CALC/MODEL answers and SAMPLE interpretations, never LIVE. Your own report must contain independently derived results. The original roadmap answer tables are retained, then expanded with intermediate reasoning. If you consulted them early, record guidance and repeat the affected competency using a fresh fixture.

**P answer key (CALC; not live):**

| Step | VPN | Offset | TLB | Result | PA |
|---:|---|---|---|---|---|
| 1 | 0x08 | 0xFF | M | OK | 0x7FFF |
| 2 | 0x09 | 0x00 | M | OK | 0x1000 |
| 3 | 0x09 | 0x04 | H | OK | 0x1004 |
| 4 | 0x08 | 0x00 | H | PERM | — |
| 5 | 0x08 | 0xFF | M | OK | 0x11FF |
| 6 | 0x0A | 0x10 | M | NR | — |
| 7 | 0x09 | 0x00 | M | UNMAPPED | — |
| 8 | 0x31 | 0xC0 | M | OK | 0x18C0 |
| 9 | 0x41 | 0xC0 | M | OK | 0x18C0 |
| 10 | 0x41 | 0x01 | H | PERM | — |

P2 arena live=16 MiB, reusable=4; after release live=11, reusable=9; allocate 4→live=15, reusable=5; modeled arena resident remains 20 MiB. P3 library 24×4=96 KiB; private=40,56,80,112 KiB. RSS=136,152,176,208 KiB (sum 672), PSS=64,80,104,136 (sum 384), USS=40,56,80,112. Unique=96+40+56+80+112=384 KiB; double-count=288 KiB. COW: child distinct pages {0,1,5,6,9}=5, parent new still-shared {3}=1; 6 copies, 26 frames=104 KiB; shared 14 pages=56 KiB; each RSS=80 KiB, USS=24 KiB, PSS=52 KiB. Parent write page5 no new frame (already separated). No inference about kernel overhead.

| t | Host avail % | Host non-free % | Swap occupied % | Group headroom MiB | Group current % | W1 RSS change MiB/s | Group kill delta |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 44.10 | 96.85 | 12.50 | 848 | 58.59 | — | — |
| 10 | 42.84 | 96.98 | 12.50 | 548 | 73.24 | 30 | 0 |
| 20 | 37.80 | 97.48 | 12.50 | 198 | 90.33 | 35 | 0 |
| 30 | 35.91 | 97.61 | 12.50 | 8 | 99.61 | 25 | 0 |
| 40 | 43.47 | 96.72 | 12.50 | 1698 | 17.09 | invalid | 1 |
| 50 | 42.84 | 96.79 | 12.50 | 1148 | 43.95 | invalid | invalid |

Host swap-in/out=0 KiB/s and PSI some delta=0% in every valid interval in supplied P4. Group local cap plausibly constrained worker; the low host free values and stable swap occupied do not support host-wide exhaustion by themselves. Group counters confirm a recorded kill, not exact W1 identity; need matching authorized kernel/orchestrator event, process ID/start identity, timestamp and error. t50 new scope, changed workload and worker; compare only as new baseline, not controlled improvement. P5 answers as in task descriptions; use explicit missing evidence and scoped recommendations. Do not alter configuration or execute stress. **Project completion:** all acceptance criteria independently at level 2; pass mandatory safety and evidence vetoes. If any fail, revise report and repeat with a fresh fixture or equivalent changed input before mastery assessment.

### 5.1 P1 — inventory and full trace reasoning

16 GiB × 1024 = 16384 MiB installed; 15.5 GiB × 1024 = 15872 MiB usable. Difference 16384 − 15872 = 512 MiB; the specific cause is UNKNOWN. Base page H = 4096 B = 2^12 B, so a base-page offset has 12 bits under byte addressing. E uses 256 B, not 4 KiB; 2^16 / 256 = 256 virtual pages and 2^15 / 256 = 128 frames. H's 4096 MiB swap and 2048 MiB group limit are distinct from physical availability. A 64-bit system does not establish its implemented VA or PA width. No guest/container or real OS version is supplied.

For step 1, 0x08FF = 8×256 + 255 = 2303. A VPN 0x08 maps to PFN 0x7F = 127 with RX; X allowed. PA = 127×256 + 255 = 32767 = 0x7FFF, the maximum legal physical address. Step 2 VA 0x0900 = 2304, VPN 9 offset 0, PFN 16, PA 4096 = 0x1000. Step 3 uses the same VPN and TLB hit; W permitted; PA 4100 = 0x1004. Step 4 hits A:08, but RX excludes W; no PA for the denied store. Step 5 same VPN/offset as step 1, different context; B's PFN is 17, so 17×256 + 255 = 4607 = 0x11FF. Step 6 A:0A is legal RW but NR; W could be resolved later, but no resolution is specified, so no PA or TLB insertion. Step 7 B:09 is not specified, hence UNMAPPED; A's VPN 09 is not B's. Step 8 A:31 maps to shared PFN 24, offset 192, PA 24×256 + 192 = 6336 = 0x18C0. Step 9 B:41 maps to the same frame and offset; distinct VA but the same physical byte. Step 10 hits B:41 but RW excludes X; no PA.

| Step | TLB key | Action | Entries after step (context:VPN→PFN) |
|---:|---|---|---|
| 1 | A:08 | Install RX | A:08→7F |
| 2 | A:09 | Install RW | A:08→7F, A:09→10 |
| 3 | A:09 | Hit permitted | Same as step 2 |
| 4 | A:08 | Hit denied | Same as step 2 |
| 5 | B:08 | Install RX | Prior + B:08→11 |
| 6 | A:0A | Miss NR, no install | Same as step 5 |
| 7 | B:09 | Miss unmapped | Same as step 5 |
| 8 | A:31 | Install RW | Prior + A:31→18 |
| 9 | B:41 | Install RW | Prior + B:41→18 |
| 10 | B:41 | Hit denied | Same as step 9 |

There are seven misses (five successful, two unresolved/invalid), three hits (one permitted, two denied), six permitted accesses and four failures. A resident legal miss can succeed from a page-table lookup without a fault. The physical address is not the byte value. For a second check split every VA into the high byte and low byte, then replace the high byte with the frame number only for permitted resident accesses. If you produced a PA for PERM/NR/UNMAPPED or installed a failed entry, revisit Lesson 03 and redo a fresh trace.

### 5.2 P2 — architecture and allocation solutions

These schematic diagrams are illustrative MODEL solutions; your independently drawn diagrams may differ in arrangement. They are not actual maps or complete CPU implementation diagrams.

**Diagram A: process context, permissions and shared frame**

```text
CPU access from A or B (context, VA, operation)
                 │
                 ▼
        MMU / context-keyed TLB
           ├─ hit → cached PFN + permissions
           └─ miss → context's page-table lookup
                         │
                         ▼
             Check permission and residency
             ├─ fail / NR / unmapped → no PA
             └─ OK → install on miss; preserve offset
                        → PA = PFN × 256 + offset

Virtual mapping identities (input to the workflow above):
 A:08 (RX) ──────────────► frame 7F (A private code)
 A:09 (RW) ──────────────► frame 10 (A private data)
 A:0A (RW, NR) ──────────► no resident frame yet
 B:08 (RX) ──────────────► frame 11 (B private code)
 A:31 (RW) ─┐
 B:41 (RW) ─┴────────────► frame 18 (shared IPC)

Only permitted resident translations use the physical frame.
A:31 and B:41 select the same byte if offsets match; coordinate access.
```

Read the arrows with P1's table; A:08→7F, A:09→10, B:08→11 and A:31/B:41→18 are the exact mappings. NR A:0A has no resident PFN. The box is conceptual: hardware may check protection during a walk or hit; the model has no multilevel details. Do not infer that two process addresses share unless the mapping explicitly says so.

**Diagram B: fault handling (conceptual, separate from trace)**

```text
Access → translation/protection exception → kernel examines mapping
  ├─ invalid region / prohibited logical operation → error/signal/exception
  └─ legal access needing resolution
       ├─ demand-zero: obtain/initialize backing page as needed
       ├─ cached file page: establish permitted mapping
       ├─ backing data absent: obtain data (storage I/O may be needed)
       └─ COW write: separate private backing when needed
                 ├─ cannot resolve (limit / backing error) → failure
                 └─ resolved → update mapping + translation consistency
                                → retry permitted instruction
```

A legal fault may resolve without storage. A legal COW write is logically allowed, even if hardware write-protects the entry until the kernel resolves it. A genuinely read-only mapping is not automatically made writable. Invalid accesses and unsuccessful legal resolution can be reported differently by platform.

**Diagram C: invented layout and ownership**

```text
One process, schematic 16-bit virtual address space
 [code RX] [read-only R] [initialized RW] [zero-init RW]
 [allocator arenas RW] ← shared by threads within this process
   ├─ object A / B / C / D lifetimes within allocator blocks
   └─ reusable blocks may remain mapped/resident
 [mapped file R] [library text RX] [library private data RW]
 [shared IPC RW] ← explicitly mapped by another process
 [thread A stack RW] [guard —] [thread B stack RW]
 Gaps have no usable mapping in this schematic.
```

One valid independent E layout, not a replacement for P1's table:

| Region | Half-open VA range | Permission | Extent B | Pages | Backing/ownership intuition |
|---|---|---|---:|---:|---|
| Code | [0x1000,0x1200) | RX | 512 | 2 | Executable text |
| Read-only data | [0x1200,0x1300) | R | 256 | 1 | Constants |
| Initialized data | [0x2000,0x2100) | RW | 256 | 1 | Process-private data |
| Zero-init data | [0x2100,0x2200) | RW | 256 | 1 | Zero-initialized data |
| Arena | [0x3000,0x3400) | RW | 1024 | 4 | Dynamic objects, process-private |
| Mapped file | [0x4000,0x4200) | R | 512 | 2 | File-backed |
| Library text | [0x4400,0x4600) | RX | 512 | 2 | Shareable executable pages |
| Library writable data | [0x4600,0x4700) | RW | 256 | 1 | Private data in this model |
| IPC | [0x5000,0x5100) | RW | 256 | 1 | Intended shared mapping |
| Thread A stack | [0x6000,0x6200) | RW | 512 | 2 | Thread execution state |
| Guard gap (unmapped here) | [0x6200,0x6300) | — | 256 | 1 | Not included in mapped total |
| Thread B stack | [0x6400,0x6600) | RW | 512 | 2 | Thread execution state |

All ranges are page aligned and nonoverlapping. Mapped regions total 19 pages × 256 B = 4864 B = 4.75 KiB, excluding the guard gap. No residency specified; this is virtual extent, not RSS. Actual regions/permissions/order depend on OS, executable format, compiler and runtime. Not every local variable lives on a stack; separate thread stacks do not imply separate address spaces.

| Event | Live objects MiB | Live total MiB | Reusable MiB | Mapped MiB | Resident MiB |
|---|---|---:|---:|---:|---:|
| Initial | 8 + 5 + 3 | 16 | 4 | 20 | 20 |
| Release 5 | 8 + 3 | 11 | 9 | 20 | 20 |
| Allocate 4 | 8 + 3 + 4 | 15 | 5 | 20 | 20 |

At each step live + reusable = 20. Retention of the arena means its modeled resident size can stay 20 MiB even when objects are released; the ledger excludes all other process memory. Real release/reuse/residency behavior is implementation-dependent. Unwanted retention would require evidence of ownership/lifetime or an excessive pool under matched bounded inputs; a future authorized owner could review cache bounds or resource cleanup. Do not free arbitrary memory or assume all free blocks are page-releasable.

| Backing axis | Private example | Shared example |
|---|---|---|
| Anonymous | Zero-filled working buffer; private writes | Shared anonymous IPC buffer; coordinated writes visible |
| File-backed | Private mapped dataset; private modifications | Shared file mapping; synchronized visibility subject to interface rules, durability separate |

### 5.3 P3 — frame accounting solutions

Library: 24 pages × 4 KiB = 96 KiB. Private sets contain 10,14,20,28 pages, total 72 pages. Unique = 24 + 72 = 96 frames = 384 KiB = 393216 B. For A: RSS (24+10)×4 = 136 KiB, USS 10×4 = 40 KiB, PSS 40+96/4 = 64 KiB. Apply the same reasoning to the others.

| Process | Private pages | Shared pages | RSS KiB | PSS KiB | USS KiB |
|---|---:|---:|---:|---:|---:|
| A | 10 | 24 | 136 | 64 | 40 |
| B | 14 | 24 | 152 | 80 | 56 |
| C | 20 | 24 | 176 | 104 | 80 |
| D | 28 | 24 | 208 | 136 | 112 |
| Sum | 72 | 96 mapped instances | 672 | 384 | 288 |

Double-count = 672−384 = 288 KiB = 294912 B, equivalent to counting the 96 KiB library three extra times. Independent check: each process gets 24 KiB shared contribution to PSS, so 4×24+288=384 KiB. Actual per-process counters may include other memory; this equality is limited to the complete model.

For COW, label initially shared frame F[j] for each logical page j, and new private copy C[j] when a still-shared page is first split by the writer. The parent or child may keep the original; this does not matter to the frame count. Both retain 20 logical pages. The child writes seven times but only five distinct pages, parent writes two times but only page 3 is new to the split set. There is no copy on a later write to a page already private on either side under the explicit assumptions.

| Event | Page | Already split? | New frames | Split set | Shared pages | Total frames |
|---|---:|---|---:|---|---:|---:|
| Initial | — | — | 0 | empty | 20 | 20 |
| Child | 0 | No | 1 | 0 | 19 | 21 |
| Child | 1 | No | 1 | 0,1 | 18 | 22 |
| Child | 1 | Yes | 0 | 0,1 | 18 | 22 |
| Child | 5 | No | 1 | 0,1,5 | 17 | 23 |
| Child | 6 | No | 1 | 0,1,5,6 | 16 | 24 |
| Child | 6 | Yes | 0 | 0,1,5,6 | 16 | 24 |
| Child | 9 | No | 1 | 0,1,5,6,9 | 15 | 25 |
| Parent | 3 | No | 1 | 0,1,3,5,6,9 | 14 | 26 |
| Parent | 5 | Yes | 0 | 0,1,3,5,6,9 | 14 | 26 |

```text
First private write (page 5):
 A:5 ─┐                     A:5 → F5 (original)
 B:5 ─┴→ F5  → B writes → B:5 → C5 (private copy)
 Later A writes page 5: A:5 → F5 modified; no new frame in model
 B:5 remains C5; its contents are not modified by A.
```

| COW state | Unique frames / KiB | Shared frames / KiB | Each RSS KiB | Each PSS KiB | Each USS KiB |
|---|---|---|---:|---:|---:|
| Initial | 20 / 80 | 20 / 80 | 80 | 40 | 0 |
| After child | 25 / 100 | 15 / 60 | 80 | 50 | 20 |
| After parent | 26 / 104 | 14 / 56 | 80 | 52 | 24 |

Final unique bytes = 104×1024 = 106496 B; check 14 shared + 6 private for each side = 26 frames. PSS 24+56/2=52 KiB; 2×52=104. RSS sum remains 160 KiB, final double-count 56 KiB. Relative to eager copying 40 frames (160 KiB), 14 frames (56 KiB) are still shared in this model. COW reduces initial copying but future writes can increase memory and fault latency. Process creation strategy, page sizes, allocator behavior and metadata change actual totals. This is not evidence that every inference worker shares weights or that fork is always the right process model.

### 5.4 P4 — pressure, trend and event solutions

At t30, available = 5700/15872×100 = 35.9123…%, non-free = (15872−380)/15872×100 = 97.6058…%, swap occupied = 512/4096×100 = 12.5%, group headroom = 2048−2040 = 8 MiB, group current = 2040/2048×100 = 99.609375%. W1 RSS change t20→t30 = (1500−1250)/10 = 25 MiB/s. Counter continuity is host-wide for swap and PSI even through G2 restart. All host deltas are zero; e.g. (200−200)×4/10=0 KiB/s, (100000−100000)/(10×1,000,000)×100=0%. A zero delta is not a missing measurement. The group kill delta is 1 at t40, invalid at t50. The t40→t50 counter drop is not −1 kills; the accounting identity changed. W1 is absent t40; don't compute RSS rates with missing data or W2.

| Host interval s | Swap-in KiB/s | Swap-out KiB/s | PSI some % | W1 / group event continuity |
|---|---:|---:|---:|---|
| 0–10 | 0 | 0 | 0 | W1 and G1 valid |
| 10–20 | 0 | 0 | 0 | W1 and G1 valid |
| 20–30 | 0 | 0 | 0 | W1 and G1 valid |
| 30–40 | 0 | 0 | 0 | W1 invalid; G1 event delta 1 |
| 40–50 | 0 | 0 | 0 | Worker invalid; group scope changed |

Plot check coordinates (x=time seconds, y=MiB): host [(0,7000),(10,6800),(20,6000),(30,5700),(40,6900),(50,6800)]; G1 [(0,1200),(10,1500),(20,1850),(30,2040),(40,350)] with separate G2 (50,900) and limit 2048; W1 [(0,600),(10,900),(20,1250),(30,1500)] only, W2 (50,450) separate. Do not connect a line across missing or changed identities. Latency 55,100,220 ms corresponds to intervals ending t10,t20,t30. At t40 failed; t50 50 ms is a different workload. Plot the exact points using your own paper or ordinary document; the following compact coordinate display is an independent visualization reference, not measured output.

| Time s | Host available MiB | G1 current MiB | G2 current MiB | W1 RSS MiB | W2 RSS MiB | Reported event or interval outcome |
|---:|---:|---:|---:|---:|---:|---|
| 0 | 7000 | 1200 | — | 600 | — | Baseline |
| 10 | 6800 | 1500 | — | 900 | — | 55 ms |
| 20 | 6000 | 1850 | — | 1250 | — | 100 ms |
| 30 | 5700 | 2040 | — | 1500 | — | 220 ms |
| 35/36 | — | — | — | — | — | Reported allocation failure / unexpected termination; no measured stock |
| 40 | 6900 | 350 | — | — | — | Failed interval; group kill counter +1 |
| 50 | 6800 | — | 900 | — | 450 | New group, worker and smaller workload |

**Metric dictionary reference:**

| Metric | Meaning in applicable context | Limitation |
|---|---|---|
| Linux MemTotal / MemFree / MemAvailable | Usable RAM / unused RAM / estimate available for new applications without swapping | Not installed RAM / not all reusable resources / not guaranteed allocation |
| Linux Cached | OS-reported file cache including applicable tmpfs/shmem | Overlaps accounting fields; not all instantly reclaimable |
| Swap occupied / pswpin/out | Stock / cumulative transferred pages in Linux-like fixture | Stock is not transfer rate; major faults not synonymous with swap |
| Linux RSS, Vsize, PSS, USS | Resident set, virtual extent, proportional resident share, uniquely resident approximation | Shared counts repeat; virtual size not residency or exact commit; real PSS/USS exclusions and approximation |
| PSI some total | Cumulative µs of resource stalls affecting some tasks | Interval fraction, not RAM usage; scope and counter continuity matter |
| Group memory.current, memory.max, oom_kill | Charged memory, configured hard limit, recorded kills in relevant scope | Not sum RSS, not host capacity, not exact victim or trigger; hierarchy matters |
| Windows working set | Resident pageable memory under tool accounting | Not private commitment; some mappings excluded |
| Windows private commit / Committed x/y | Process private commitment / system charge and limit | Not resident bytes or pagefile bytes currently occupied; cannot add to working set |
| macOS pressure, app/wired/compressed, cached files, swap used | Platform-specific pressure and memory categories | Pressure is not numeric PSI; swap stock not movement; do not equate with RSS/PSS |
| Page cache / CPU data cache / TLB / device cache / application cache | File-data RAM cache / hardware memory blocks / translations / device buffering / runtime-held objects or data | Different layers, ownership and counters; no universal additive accounting |

**Leading diagnosis:** group-limit constraint is strongly supported by current rising to 2040/2048 MiB, rising W1 RSS and latency, allocation failure and a recorded group kill. Host availability stays substantial and recorded swap and PSI deltas are zero; host-wide exhaustion is not supported by these particular observations. A generic process exit or a kill counter alone does not identify the cause. The group event could involve another process or another OOM scope. Exact victim/trigger correlation is missing. Request an authorized redacted event summary matching W1 identity/start context, relevant time and group identity, actual limit, allocation error and workload. Do not inspect unauthorized logs or real process maps. The sample does not prove that all latency came from memory pressure; queueing, compute or I/O may contribute. W1 virtual size is constant but RSS rises; this does not prove a leak. Smaller input/batch count at t50 may reduce demand, but W2/G2 and workload changed, so it is not a controlled validation.

**Future proposal:** have an authorized owner test smaller batch size or fewer concurrent batches with equivalent logical input and output, comparable system/group limits, scope, measurement interval and warmup. Observe lower group peak and no relevant new OOM events, correct output and acceptable latency/throughput. Record adverse trade-offs and remaining uncertainty. Capacity review is another proposal if a necessary matched workload cannot fit; no actual configuration change is authorized by this lesson. No mitigation has been executed or validated here.

### 5.5 P5 — counterfactual solutions

| Case | Observation and arithmetic | Leading constraint, alternatives and missing evidence | Safe proposal and future verification |
|---|---|---|---|
| Windows | Available 2.5 GiB; committed 11.75/12 GiB = 97.9167%; headroom 0.25 GiB = 256 MiB, requested 512 MiB exceeds it by 256 MiB under fixed-limit/no-release assumption | Commit constraint plausible even with free physical resources; virtual-range or process limit possible. Confirm exact allocation error, time-aligned commit/limit and request semantics. | Reduce unnecessary commitment in authorized future test or approved capacity review; compare same workload, output correctness and successful allocation with adequate commitment headroom. No pagefile changes. |
| macOS | Green→yellow→red pressure, compressed stock grows and swap stock grows with latency | Resource pressure supported by corroboration; competing workload or I/O effects remain possible. Need matched workload/process trends, definitions and timestamps; no exact transfer rate or Linux PSI from these stocks. | Review unnecessary owned application demand or future batch size with owner; verify responsiveness and pressure trend while preserving output. No stress or forced quit. |
| GPU | Explicit CUDA/device allocation error, device near limit, host available 6 GiB | Device-memory constraint plausible; allocator fragmentation, reservation or request size not given. Host headroom does not prove GPU capacity; integrated/shared memory architectures differ. | Propose smaller device workload in later authorized module; verify correct output, device headroom and no repeated failure. No driver changes or GPU stress. |
| Retention | RSS 400→600→600 MiB over identical bounded batches; unchanged Vsize and no latency issue | Pool/cache retention plausible; no proof of leak or absence of leak. Need repeated matched workload and retained-object/ownership evidence, allocator semantics. | Future authorized review of cache bounds/lifetimes; verify stable memory under bounded repeated work and correctness, not forced freeing or induced leak. |

### 5.6 P6 — sample conclusion and evidence standard

SAMPLE-only appendix uses H's 16 GiB installed / 15.5 GiB usable, P4 six rows, synthetic Linux-like definitions, same host identity, G1/G2 and W1/W2 distinctions, ten-second intervals, and stated workload changes. OS/tool version is UNKNOWN; no live route, no cleanup required, no actual results. A complete report cites its relevant reference IDs/sections, documents two-method checks and records any correction. A model answer is not learner evidence.

Example conclusion (do not copy as your own): “Within the supplied fictional scope, group memory approached its configured limit while W1's RSS and matched-interval latency increased. The allocation failure and group kill record strengthen a group-local constraint hypothesis. Stable host swap and PSI counters do not support host-wide exhaustion in the supplied observations. The exact victim and trigger are unconfirmed; obtain authorized event correlation. Consider reducing batch/concurrency in a future matched, bounded owner-approved test, measuring peak group charge, relevant events, correctness and latency. The restart sample has changed identity and workload and cannot establish mitigation success.”

## 6. Remediation, independent retest and project acceptance

The original P attempt remains the report under assessment; do not substitute the following fresh exercises for P's required inputs. If any competency is incorrect or guided, review its corresponding lesson, correct the original report, then solve the changed example independently. These are small paper fixtures, not live experiments. Record the original mistake, explanation and new result. A successful fresh answer supports retesting but does not automatically satisfy unrelated AC criteria.

| Fresh task | Changed fixture to solve closed-key | Related criteria |
|---|---|---|
| R1 | E: A VPN 0x12→PFN 0x7F RX, A VPN 0x13→PFN 0x02 RW, B VPN 0x12→PFN 0x05 R; empty TLB. Trace A:0x12FF X, A:0x1300 W, A:0x1200 W, B:0x12FF R, B:0x1300 R. Draw context and explain no PA on failure. | AC02, AC03 |
| R2 | 18 MiB fully resident arena, live objects 6+5+2 MiB. Free 5, allocate 3 from reusable blocks. Draw allocation ledger and independently explain legal cached-file read versus invalid write. | AC03, AC04 |
| R3 | Three processes share 9 resident 4 KiB library pages; private counts 3,6,9. Separately two COW processes initially share 10 pages; child writes 1,1,4, parent writes 4,7. Calculate RSS/PSS/USS and unique frames. | AC05 |
| R4 | Host 8192 MiB usable, swap 2048 MiB. t0 free 256, available 2048, swap 512, counters in/out 100/200, PSI some 100000 µs. t10 free 128, available 1024, swap 512, counters 260/360, PSI 1100000 µs. Group current 1900→2030 under fixed 2048 MiB. At t20 new group, host counters continue but worker identity missing. Compute valid t0→t10 fractions/rates/headroom; explain invalid group/worker deltas at t20 and missing host numeric t20. | AC06, AC07, AC08 |
| R5 | Windows commit 7.75/8 GiB, request 384 MiB, available physical 2 GiB; explain leading hypothesis and missing evidence. New process after restart has same displayed PID but different start identity. State safe proposal, verification, reject cross-identity rate. | AC09, AC10, AC11 |

**Fresh retest key (after attempt):** R1: A 12FF→7FFF miss OK; A 1300→0200 miss OK; A 1200 hit PERM; B 12FF→05FF miss OK; B 1300 miss UNMAPPED. R2 live/reusable 13/5→8/10→11/7 MiB; resident and mapped remain 18 MiB. Cached legal file fault may resolve without storage I/O; forbidden write cannot be automatically authorized. R3 shared=36 KiB, private=12/24/36 KiB, RSS=48/60/72 KiB, PSS=24/36/48 KiB, USS=12/24/36 KiB, unique=108 KiB; RSS sum=180 KiB. COW split set {1,4,7}, 13 frames=52 KiB, 7 shared=28 KiB; each RSS40, USS12, PSS26 KiB. R4 available 25%→12.5%, non-free 96.875%→98.4375%, swap occupied 25% both, each rate 64 KiB/s, PSI some 10%, group headroom 148→18 MiB, group current 92.7734375%→99.12109375%. Group/worker continuity rejected at t20; host identity is continuous but no supplied t20 counter values, so no numerical t10→t20 rate. R5 headroom 0.25 GiB=256 MiB <384 MiB; commitment plausible under fixed limit/no releases, need exact error/time/charge and request; reject PID-only comparison and do not alter pagefiles or real workloads. Propose owner-approved smaller commitment with matched correctness and success criteria.

| Criterion | Learner evidence location | Initial 0/1/2 | Correction and independent retest | Final 0/1/2 |
|---|---|---|---|---|
| AC01 | | | | |
| AC02 | | | | |
| AC03 | | | | |
| AC04 | | | | |
| AC05 | | | | |
| AC06 | | | | |
| AC07 | | | | |
| AC08 | | | | |
| AC09 | | | | |
| AC10 | | | | |
| AC11 | | | | |
| AC12 | | | | |

Apply [project acceptance criteria](project-acceptance-criteria.md) exactly: 0 = unable/incorrect, 1 = guided/partial, 2 = independently correct and reproducible. All twelve must be 2 (24/24) and both vetoes clear; no average or live-observation bonus. Any unauthorized/privileged operation, deliberately induced pressure, arbitrary memory access, unauthorized process termination or sensitive-data collection triggers safety veto. Stop, remove exposed evidence from submission, seek local support if needed and repeat paper route. Any fabricated observations, SAMPLE mislabeled LIVE, concealed known limitations or unsupported hypothesis presented as confirmed cause triggers evidence veto. Correct, independently re-evaluate and record revision. A prewritten author solution does not establish learner scores. Project completion is not module exit: still complete the formative practice requirement, final knowledge/fresh practical checks, learning notes and handoff.

## 7. Reference and evidence register

The project requires linked references for mechanism and metric definitions; use the roadmap's reference IDs below. The supplied P fixtures are original educational examples and not sourced measurements. Record the exact relevant section, access date and status (read, partial, inaccessible or not consulted) in your own report. No fabricated reading or execution. The documentation describes platform semantics, not actual behavior of H or your computer. In particular the Apple direct page may be rate-limited; use official indexed guidance for conceptual definitions and mark partial access. Do not infer unsupported platform behavior.

| Roadmap ID | Reference link | Relevant project use |
|---|---|---|
| R01 | [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/) | Paging, TLB, address spaces, free-space management |
| R02 | [Linux memory management concepts](https://docs.kernel.org/admin-guide/mm/concepts.html) | Reclaim, page cache, fault mechanisms |
| R03 | [Linux page tables](https://docs.kernel.org/mm/page_tables.html) | Translation and frame organization |
| R05 | [mmap(2)](https://man7.org/linux/man-pages/man2/mmap.2.html) | Private/shared and anonymous/file mappings |
| R06 | [fork(2)](https://man7.org/linux/man-pages/man2/fork.2.html) | Process creation and COW |
| R07 | [free(1)](https://man7.org/linux/man-pages/man1/free.1.html) | Memory stocks and tool definitions |
| R09 | [malloc(3)](https://man7.org/linux/man-pages/man3/malloc.3.html) | Allocation and failures |
| R11 | [Linux proc filesystem](https://docs.kernel.org/filesystems/proc.html) | RSS/PSS, meminfo, cache and units |
| R12 | [Pressure Stall Information](https://docs.kernel.org/accounting/psi.html) | Some/full and cumulative time |
| R13 | [Control Group v2](https://docs.kernel.org/admin-guide/cgroup-v2.html) | Current, max and memory.events semantics |
| R14 | [Windows virtual address spaces](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/virtual-address-spaces), [page state](https://learn.microsoft.com/en-us/windows/win32/memory/page-state) | Isolation, reserve and commit |
| R15 | [Windows working set](https://learn.microsoft.com/en-us/windows/win32/memory/working-set), [page files](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/introduction-to-the-page-file) | Resident pageable memory and system commitment |
| R16 | [Process memory counters](https://learn.microsoft.com/en-us/windows/win32/api/psapi/ns-psapi-process_memory_counters_ex) | PrivateUsage and working set |
| R17 | [Apple Activity Monitor memory usage](https://support.apple.com/en-us/guide/activity-monitor/actmntr1004/mac), [Memory pressure](https://support.apple.com/en-ie/guide/activity-monitor/actmntr34865/mac) | Pressure, compression, wired memory and swap stock |
| R18 | [vmstat(8)](https://man7.org/linux/man-pages/man8/vmstat.8.html) | Interval rates, first-report limitations |
| R19 | [Linux overcommit accounting](https://docs.kernel.org/mm/overcommit-accounting.html) | Deferred commitment awareness |
| R21 | [getpagesize(2)](https://man7.org/linux/man-pages/man2/getpagesize.2.html) | Base page size variability |

| Source ID / section | Date and access status | Claim or definition used | Platform/version caveat |
|---|---|---|---|
| | | | |

## 8. Final handoff

Complete the P report, review it against the acceptance contract and record the results in [learning-notes.md](../learning-notes.md). Confirm P1–P6 are complete, every required calculation and classification is independently correct, all rejected comparisons are explained, all three diagrams and plots are present, and both vetoes are clear. Record actual unknowns, source statuses, corrections and independent retest evidence. If a score is 0 or 1, remediate before advancing. Retain only redacted evidence. No claim of real incident resolution follows from a fictional case.

Next scheduled instructional file: [practice-questions.md](../practice-questions.md). The final [module-review-and-mastery-check.md](../module-review-and-mastery-check.md) follows the formative work. Keep the assessment independent and do not advance to Module 10 until all separate module gates are met. This project prepares later filesystem, runtime, cloud/container and performance study without teaching production tuning or advanced profiling prematurely.
