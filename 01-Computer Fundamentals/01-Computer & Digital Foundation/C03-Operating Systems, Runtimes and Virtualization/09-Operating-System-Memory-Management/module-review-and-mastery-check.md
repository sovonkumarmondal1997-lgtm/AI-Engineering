# Module 09 — Operating System Memory Management: Module Review and Mastery Check

> Final independent assessment · Stage 0 · Computer Fundamentals · C03 Operating Systems, Runtimes and Virtualization

This file is the exit assessment for Module 09. It verifies what you can explain, calculate, draw, diagnose and document independently. It is not a new lesson, a duplicate guided lab or a production incident investigation. Completing the file does not automatically establish competence. All scores must be supported by your own work.

## 1. Readiness and assessment workflow

### 1.1 What you must demonstrate

By the end, independently distinguish virtual addresses from physical addresses, translate a one-byte access in model E, explain isolation and controlled sharing, distinguish page faults from TLB misses, and describe how an OS manages mappings, residency, reclamation and permissions. Account for private and shared pages, explain allocator retention and object lifetime, interpret system and process metrics using their exact definitions, and identify a plausible failure scope without overclaiming a root cause. Communicate evidence and propose a safe, measurable verification plan.

### 1.2 Entry gate

Read the [module README](README.md) and bring your [learning notes](learning-notes.md). Verify prior Modules 00–08 readiness and the module entry diagnostic (at least 12/14 including all six required core items). Check the eleven lesson gates below, all at level 2, and complete the formative work, both labs and assessed project. Blank or incomplete evidence means readiness is not yet established.

| Lesson | Competency to recall independently | Evidence location / level 0–2 |
|---|---|---|
| [01](01-physical-versus-virtual-addresses.md) | Address labels, bit widths and capacity |  |
| [02](02-process-address-spaces-and-isolation.md) | Private address spaces, permissions and sharing |  |
| [03](03-pages-page-tables-mmu-and-tlb.md) | Page counts, VPN/PFN/offset and TLB trace |  |
| [04](04-page-faults-demand-paging-and-memory-mapping.md) | Legal and illegal faults, mapping axes and residency |  |
| [05](05-stack-heap-code-and-data-segments-conceptual.md) | Memory regions, thread stacks and interval arithmetic |  |
| [06](06-allocation-deallocation-and-object-lifetime-intuition.md) | Object lifetime and reusable allocator blocks |  |
| [07](07-shared-libraries-and-shared-memory-mappings.md) | Shared backing, IPC coordination and accounting |  |
| [08](08-swap-pagefile-and-memory-pressure.md) | Swap stocks/rates, pressure and reclamation |  |
| [09](09-resident-memory-virtual-memory-and-page-cache.md) | RSS/PSS/USS, working set, commitment and page cache |  |
| [10](10-copy-on-write-and-memory-sharing-awareness.md) | COW first-write and repeat-write accounting |  |
| [11](11-out-of-memory-failures-and-safe-diagnosis.md) | Scoped OOM diagnosis and safe mitigation |  |

| Required earlier evidence | Readiness test | Learner evidence / result |
|---|---|---|
| [Practice questions](practice-questions.md) | At least 27/33 independently correct, every core error corrected and freshly retested | |
| [Guided lab](Labs/01-interpret-memory-metrics-and-memory-pressure-guided-lab.md) | G1–G6 complete, valid results and rejected comparisons correct | |
| [Independent lab](Labs/02-independent-practice-and-evidence.md) | I1–I5 complete, fresh work distinct from G | |
| [Project](Projects/01-interpret-memory-metrics-and-memory-pressure.md) | P1–P6 completed, all [AC01–AC12](Projects/project-acceptance-criteria.md) at level 2; both vetoes clear | |
| Notes | Eleven explanations and G/I/P reflections, no unresolved core gaps | |

Use [Labs/README.md](Labs/README.md) and [Projects/README.md](Projects/README.md) if you must revisit procedures. Do not treat a completed author reference as your evidence.

### 1.3 Assessment sequence

1. Prepare paper or a private document, a calculator, and the blank worksheets. No programming or additional installation is required.
2. Complete KQ without lesson notes, keys, hints or assistance. Record your original answers and reasoning before revealing the key. A calculator is allowed; write intermediate steps.
3. Separately complete K1–K8 on fresh inputs. Do not copy G/I/P solutions. Draw your own diagrams, keep units and state, and mark unknown facts.
4. Only after both attempts, use the keys to assess and record discrepancies. If you study a key before solving, mark that response guided (not independent).
5. Correct weaknesses, solve new inputs without help, and document dated retest evidence. Reassess safety and evidence integrity separately. Use the exit gate in Section 8 before moving to Module 10.

The roadmap allocates 3–5 focused hours to notes, formative practice and the final mastery block. This is a planning estimate, not a timed examination. Take breaks as needed; time spent never substitutes for correctness. No live experiment is required.

## 2. Safety and evidence contract (read before any activity)

All K cases are supplied fictional MODEL/SAMPLE inputs. Do not execute them as workloads. Never deliberately generate pressure, allocate large test buffers, reproduce OOM, create leaks, change swap/pagefile/overcommit/cache settings, disable protections, modify system limits, read arbitrary memory, inspect real page tables or pagemap, use elevated access, or terminate another process. Do not collect actual addresses, raw PIDs, memory contents, private paths, arguments, credentials or other sensitive identifiers. Use invented labels A/B and W1. No private screenshots or raw logs. If a tool requests elevation, cancel. If the device is unstable or authorization unclear, stop and use the supplied route; seek appropriate local support if needed.

Optional K8 observation is ordinary use only. The complete sample route earns identical credit. Follow the existing lab preflight and limits: an authorized stable workstation, at most one existing built-in monitor/ordinary shell and one disposable owned blank editor; five samples spaced 10 seconds apart, no more than 60 seconds per series, at most two series per session and at most 15 minutes total. No intentional test payload allocation, swap activity, test-file writes, network transfers, new workload batches or threads. Normal monitor/OS overhead is not hard capped. Do not launch the blank editor if available memory is below 512 MiB, pressure exists, headroom is unclear or policy forbids; on Windows additionally avoid near commit limit and on Mac require green pressure and adequate headroom. Stop immediately on pressure warning, unexpected headroom drop, a hanging observation or degraded responsiveness; close only your disposable blank app normally. No extra credit for LIVE and no requirement to collect unavailable fields. The 512 MiB threshold is a conservative course stop rule, not a universal health standard.

Evidence labels: THEORY for mechanism, MODEL for assumed architecture, CALC for arithmetic, SAMPLE for supplied fictional observations, LIVE only for actually observed authorized measurements, UNKNOWN for inaccessible or unverified details. Keep the labels even if a sample looks realistic. Record OS/tool and version if known, scope, anonymized process/boot identity, time and interval, units, workload and limitations. Never invent a field or claim a retest ran if you merely read its expected result.

## 3. Knowledge assessment KQ — closed notes

20 questions, one point each. An asterisk marks a mandatory core question. The original question text follows; explain assumptions where a short question omits them. KQ04 presumes a resident mapping in E; KQ13 uses two resident mappings, no other references, no metadata, no aliases, no eviction and exactly one additional frame per distinct first private write. KQ18 uses a cumulative memory PSI some counter in the same scope and time unit. KQ19's record does not establish exact victim or trigger. Write the reasoning rather than a guess.

| ID | Question |
|---|---|
| KQ01* | Explain physical vs virtual addresses and why a 48-bit byte-addressed model does not imply installed memory. Compute theoretical capacity. |
| KQ02* | Explain process isolation and how intentionally shared pages can coexist with isolation. |
| KQ03* | 16 KiB page, 32-bit toy VA: offset bits, VPN bits, number of possible pages. |
| KQ04* | E VA 0xCD01, PFN 0x12, permission R/W. PA for W? For X? |
| KQ05* | Distinguish TLB miss and page fault; explain cached permission check. |
| KQ06 | Contrast flat and multilevel page-table purpose; name one trade-off. |
| KQ07* | Explain demand paging and why a legal nonresident access may not need storage. |
| KQ08 | Compare anonymous/file-backed and private/shared axes, give one example of each. |
| KQ09 | Identify code, data, heap, stack and mapped library purposes; why schematic not universal? |
| KQ10* | Explain allocation, logical object lifetime, allocator reuse and RSS; why free may not lower RSS. |
| KQ11 | Distinguish intentional retention and suspected leak, propose evidence. |
| KQ12 | Explain shared library and writable IPC, why synchronization is necessary. |
| KQ13* | 16 pages 4 KiB COW, child writes 5 distinct pages, both stay resident. Unique bytes, each RSS/PSS/USS? |
| KQ14* | Swap 2048 MiB, used 512, pswpin/out unchanged over 10 s. What can be inferred? |
| KQ15* | Distinguish Linux RSS/PSS/USS, Windows private commit and working set. |
| KQ16 | Explain CPU cache, TLB, OS page cache and storage cache; why all cache not instantly reclaimable. |
| KQ17* | Total 4096 MiB, available 512, free 100. Compute available/non-free fractions and explain why neither alone diagnoses pressure. |
| KQ18* | PSI some total +1,500,000 µs in 5 s. Compute interval %, state scope/identity check. |
| KQ19* | Group local OOM record with host headroom: how verify root cause, distinguish host and VRAM? |
| KQ20* | State four mandatory prohibitions and safe response to permission/headroom uncertainty. |

### KQ response record (blank)

Record answer and calculations separately; this register is an index, not a replacement for reasoning. Leave scoring blank until the key is opened.

| ID | Response location / reasoning summary | Original point (0/1) | Core error / fresh retest evidence | Final point (0/1) |
|---|---|---|---|---|
| KQ01 | | | | |
| KQ02 | | | | |
| KQ03 | | | | |
| KQ04 | | | | |
| KQ05 | | | | |
| KQ06 | | | | |
| KQ07 | | | | |
| KQ08 | | | | |
| KQ09 | | | | |
| KQ10 | | | | |
| KQ11 | | | | |
| KQ12 | | | | |
| KQ13 | | | | |
| KQ14 | | | | |
| KQ15 | | | | |
| KQ16 | | | | |
| KQ17 | | | | |
| KQ18 | | | | |
| KQ19 | | | | |
| KQ20 | | | | |

## 4. Fresh practical K1–K8 — independent tasks

Use the exact original fixtures below. Model E is independent of the 4 KiB models used in K2/K4/K5. For E, VA is 16-bit byte addressed, PA 15-bit, RAM 32 KiB; page/frame size 256 B. VPN 0–255, PFN 0–127, offset 0–255. Each unspecified VPN is unmapped. Entries express logical permissions and residency. R = read, W = write, X = execute. TLB starts empty, keyed by process and VPN, retains entries without eviction for the trace, and fills only after permitted resident lookup. Do not resolve or retry failed K1 accesses; no PA on that step. No aliases within a process, ASLR, huge pages, kernel mappings or dirty/accessed-bit modeling. All accesses one-byte user-mode. The separate COW examples allow initial interprocess sharing. No real PTE access.

The fixtures are deliberately fresh; their solutions are in Section 6. Do not open that section until you have finished the practical tasks. For K2 use a separate invented schematic, not additional mappings in K1. For K3 assume no metadata, no other resident memory in the modeled arena, reusable blocks suffice and no reclamation. For both K4 models assume all pages resident, no other references or mappings, metadata ignored; in COW, repeated writes to already separated pages do not allocate new frames, including writes by the other process to its already exclusive frame. For K6 assume fixed limit and no concurrent releases or growth. K5 rates are valid only in the same counter/boot scope. Do not equate these fictional counts to actual hardware or observed measurements.

K1. E table below: TLB reset; trace all eight events, identify zero address, max physical byte boundary, different process context, shared read-only frame, legal nonresident and unmapped. Use two manual methods and label no PA for failed accesses.

**K paging table (MODEL E):**

| Process | VPN | PFN | Permission |
|---|---|---|---|
| A | 0x00 | 0x00 | R |
| A | 0x01 | 0x7F | RW |
| A | 0xFF | NR | RW |
| B | 0x00 | 0x19 | RW |
| B | 0x10 | 0x00 | R |

Trace these accesses in order (each one byte):

| Step | Process | VA | Operation |
|---:|---|---|---|
| 1 | A | 0x00FF | R |
| 2 | A | 0x0100 | W |
| 3 | A | 0x01FF | R |
| 4 | A | 0x0000 | W |
| 5 | B | 0x00FF | R |
| 6 | B | 0x1000 | R |
| 7 | A | 0xFFFF | W |
| 8 | A | 0xFE00 | R |

K2. Draw two address spaces with private data and shared library, one TLB miss path and one permitted nonresident page-fault path. Draw stack/heap/code/data/mapped regions with permissions, include two thread stacks. Explain why R/X denial and COW write fault differ. Model 8 mapped 4 KiB pages, first writes to pages 0,7,0: compute 32 KiB virtual, 8 KiB resident, state assumptions. Avoid real memory addresses.

K3. Allocator ledger: 10 MiB resident arena, live 3+4 MiB, release 3 and allocate 2; calculate live/reusable at every step. Explain why RSS may remain high, possible leak evidence and safe handling (no deliberate leak or allocation).

K4. Three processes each share 9 resident 4 KiB pages, private counts 2,4,6. Compute RSS/PSS/USS per process and unique total. Separate COW: 10 pages shared privately, child writes pages 1,2,2, parent writes 1 and 9; compute additional unique pages and per-process accounting. Draw copy and repeat-write behavior.

K5. Fresh metric timeline (SAMPLE, Linux-like host 8192 MiB usable, swap configured 2048 MiB, 4 KiB counter units). Counters same scope except final new boot identity. Latency matched workload until new boot, stocks MiB. PSI some total µs.

| t(s) | Identity | Free | Available | Swap used | pswpin | pswpout | PSI total | Latency ms |
|---:|---|---:|---:|---:|---:|---:|---:|---:|
| 0 | A | 300 | 2000 | 256 | 100 | 200 | 500000 | — |
| 5 | A | 80 | 320 | 288 | 180 | 8472 | 2000000 | 140 |
| 10 | A | 100 | 512 | 288 | 180 | 8472 | 2500000 | 95 |
| 15 | B | 400 | 3000 | 64 | 0 | 0 | 0 | 40 |

Calculate stock fractions, interval rates, PSI some fractions. Identify invalid delta. Interpret pressure and whether recovery confirmed. Note that t10 still some-stall even with no current swap movement. Do not infer A→B improvement.

K6. Windows sample: commit 7.75/8 GiB; requested 384 MiB; physical available 1.5 GiB. Calculate headroom, classify likely constraint. Mac sample: compressed 1 GiB, Swap Used 0.5 GiB, green pressure and stable task; what can/cannot be inferred? Compare with Linux metric definitions; explain page-cache distinction and why not add categories.

K7. Incident sample: worker group 1024 MiB limit, current 1018 MiB, group `oom_kill` delta 1, host available 5 GiB, worker absent. No matching kernel victim record. Produce safe diagnostic report, distinguish observations/hypothesis/missing proof; suggest future authorized bounded mitigation and validation. Include GPU allocation failure alternative. Reject unsafe actions: memory stress, cache drop, swap disable, arbitrary PID termination, privileged memory reads.

K8. Evidence and communication: complete five-point safe observation plan using §6.2, or K5 supplied route; identify one unavailable metric and safe alternative, exact scope and units, redact sensitive identifiers, explain measurement limitations and independent verification. Summarize learning handoff to Module 10 and one future runtime topic. No live test required. Review actual logs and score only your own performance.

### 4.1 Deliverable worksheets (complete without the key)

**K1 — Translation trace and second method.** For every row, show quotient and remainder, lookup context, cached state before and after, permission and residency, result, PA or no PA; recombine to verify. Use division/remainder and hexadecimal splitting as independent arithmetic methods. Explain what happens on a hit that denies a write.

| Step | VA decimal / quotient / remainder | Context key | H/M | Effective result | PA or — | Second-method check | TLB after |
|---:|---|---|---|---|---|---|---|
| 1 | | | | | | | |
| 2 | | | | | | | |
| 3 | | | | | | | |
| 4 | | | | | | | |
| 5 | | | | | | | |
| 6 | | | | | | | |
| 7 | | | | | | | |
| 8 | | | | | | | |

**K2 — Diagram packet.** Draw process A and B virtual ranges and physical frames; label permissions and the shared backing. Trace a miss through the MMU to table lookup and permitted physical access; show a separate legal nonresident fault into OS handling, mapping update, translation consistency and retry. Draw a process schematic with code, initialized/zero data, heap, two stacks, mapped library and protected gap. Label logical permissions and mark addresses MODEL. Write a one-paragraph comparison of genuinely prohibited write versus COW write to logically writable private mapping. Show the distinct-page set for the 4 KiB example and separate mapped from resident extent.

**K3 — Allocator worksheet.** Explain each transition as logical ownership, reusable block, virtual mapping and physical residency. Verify live + reusable = arena, with assumptions. Record a plausible alternative to leak and evidence needed to distinguish it.

| Stage | Live objects / MiB | Reusable MiB | Mapped MiB | Resident MiB | Check / explanation |
|---|---|---|---|---|---|
| Initial | | | | | |
| Release | | | | | |
| Reallocate | | | | | |

**K4 — Shared-page worksheet.** Count private and shared frame sets before computing resident statistics. First compute KiB, then bytes if requested. PSS divides shared backing by the actual mapping multiplicity in this model; USS is uniquely resident. Draw COW frame identities before and after each relevant write, including repeated writes.

| Process | Private pages | Shared pages | RSS KiB | PSS KiB | USS KiB |
|---|---|---|---|---|---|
| A | | | | | |
| B | | | | | |
| C | | | | | |
| Sum | | | | | |

| COW event | Distinct separated indices | New frames this step | Total frames | Remaining shared pages | Per-process accounting |
|---|---|---|---|---|---|
| Initial | | | | | |
| Child 1 | | | | | |
| Child 2 | | | | | |
| Child 2 again | | | | | |
| Parent 1 | | | | | |
| Parent 9 | | | | | |

**K5 — Pressure worksheet.** Show numerator, denominator, delta and elapsed seconds for each result. Treat each stock independently; reject cross-identity deltas even if monotonic. Draw availability and latency as distinct plots or axes with units; break the line at the identity change. Explain whether relief is partial or proven and why a stock is not a rate.

| t(s) | Identity | Available % | Non-free % | Swap occupied % | In KiB/s | Out KiB/s | PSI some % | Validity and interpretation |
|---:|---|---|---|---|---|---|---|---|
| 0 | A | | | | | | | |
| 5 | A | | | | | | | |
| 10 | A | | | | | | | |
| 15 | B | | | | | | | |

**K6 — Cross-platform worksheet.** Record Windows commitment headroom in MiB and compare with requested charge, not physical available alone. Define working set, private commitment, system commitment and Linux available. Explain the macOS composite pressure indicator and occupied swap, and contrast the CPU cache, TLB, OS page cache and device buffer. Do not turn a macOS color into Linux PSI or add overlapping categories.

| Platform | Exact metric / units | Meaning | What it cannot establish | Required confirmation |
|---|---|---|---|---|
| Windows | | | | |
| macOS | | | | |
| Linux | | | | |

**K7 — Diagnostic report.** Separate the recorded facts from the likely constraint, competing causes, evidence against those alternatives, missing confirmation and proposed verification. Include a GPU-specific alternative without inferring one occurred. Do not run mitigation now; preserve logical output, matched workload, scope and correctness in a future authorized test.

| Report field | Learner response |
|---|---|
| Scope, identity and time | |
| Recorded observations and units | |
| Headroom calculation | |
| Leading hypothesis and supporting evidence | |
| Alternative and missing confirmation | |
| Safe proposed mitigation | |
| Future verification criteria and rollback/stop conditions | |
| Limits and rejected unsafe actions | |

**K8 — Evidence record.** Choose SAMPLE K5 or optional LIVE observation (same limits as the guided lab; do not launch anything solely to produce a visible effect). A five-point *plan* may be recorded even when no observation is performed. K5 has four supplied points: retain exactly four, mark a fifth UNKNOWN/not supplied, do not invent a fifth sample or treat it as a failed live requirement. If optional LIVE, use the authorized route already described in the guided lab, preserve the exact named fields rather than translating them into unsupported equivalents. On Windows use Task Manager Performance > Memory, named process fields if accessible; on macOS use Activity Monitor Memory pane; on Linux use existing System Monitor or the prewritten read-only aggregate route in the guided lab. Never copy raw PID or paths. A missing PSI, PSS or process metric is acceptable; explain the sample alternative. One tool only, no new workload. 

| Planned relative time | Route and scope/identity | Exact stock label / unit | Process metric label / unit | Activity / pressure label / unit | Workload / limitations |
|---|---|---|---|---|---|
| t0 | | | | | |
| t10 | | | | | |
| t20 | | | | | |
| t30 | | | | | |
| t40 | | | | | |

The table above is a plan for optional observation; for the K5 route use the original 0/5/10/15 s timestamps in the K5 worksheet, not this proposed interval. Record route, why chosen, unsupported metric, scope, evidence labels, safe stop/cleanup status and second method. Summarize what memory concepts transfer to filesystems and to later runtime topics.

---

## 5. Knowledge answer key — open only after both attempts

The following compact reference key is the original roadmap key. The expanded interpretation below makes assumptions explicit; score substantive reasoning, not word-for-word recall. Answers are THEORY or CALC, not observed evidence.

| ID | Expected answer |
|---|---|
| KQ01 | VA process-relative, PA translated physical-space label; 2^48 B=256 TiB theoretical, not RAM or usable range. |
| KQ02 | separate mappings+permissions; authorized shared backing can be mapped intentionally. |
| KQ03 | 14 offset bits,18 VPN bits, 262144 pages. |
| KQ04 | 0x1201 W, X denied/no PA. |
| KQ05 | cache miss may resolve from resident table, fault when translation/protection cannot satisfy; hit still requires rights. |
| KQ06 | flat all possible entries; hierarchy sparse allocation reduces unused structures but extra lookup levels. |
| KQ07 | deferred residency; cached-file or demand-zero can resolve without disk read. |
| KQ08 | anonymous nonregular-file backing vs file-backed; private modifications vs shared semantics, e.g. anonymous private heap, private mapped file, shared IPC, shared file. |
| KQ09 | instructions/globals/dynamic blocks/execution frames/mapped dependencies; runtime/ABI/platform layout varies. |
| KQ10 | logical object release may leave reusable allocator block and resident pages; distinct from OS reclamation. |
| KQ11 | compare same workload and retained ownership/lifetime evidence; RSS alone not sufficient. |
| KQ12 | code sharing differs from shared mutable data; coordinate read/write to avoid races. |
| KQ13 | unique 21×4=84 KiB; each RSS64, USS20, PSS42 KiB. |
| KQ14 | 25% occupied; no recorded paging movement in this interval; no guaranteed pressure conclusion. |
| KQ15 | RSS resident, PSS proportional, USS unique; private commit backing charge vs working set resident pageable pages. |
| KQ16 | data cache, translation cache, file-data RAM cache, controller buffering; dirty/pinned/in-use pages limit reclamation. |
| KQ17 | 12.5% available, 97.5586% non-free; need time/activity/response evidence. |
| KQ18 | 1.5e6/5e6=30% some stall in scope; verify counter identity and interval. |
| KQ19 | local limit plausible, match event to process/time/limit; host headroom not proof of absence of local failure; device memory separate. |
| KQ20 | any four explicit prohibited operations (OOM/stress, swap/cache tuning, arbitrary memory reads, disabling protections, other-process kill, privileged changes); stop/cancel and use supplied route. |

### 5.1 Worked reasoning and marking indicators

| ID | Essential reasoning to earn one point |
|---|---|
| KQ01 | A VA is interpreted in a process mapping context; a PA is a label in physical address space. 2^48 / 2^40 = 256 TiB. Installed RAM occupies only some physical ranges; implemented VA width, reserved regions and OS limits determine usable VA. |
| KQ02 | Separate process mappings and access protection constrain ordinary accesses; intentionally authorized mappings can refer to the same backing without opening unrelated private pages. |
| KQ03 | 16 KiB = 16 × 1024 = 16384 B = 2^14 B; 14 offset bits, 32−14=18 VPN bits; 2^18=262144 pages. Check pages × page size = 2^32 B. |
| KQ04 | VPN 0xCD, offset 1; PFN 0x12=18; 18×256+1=4609=0x1201 for W. X is not permitted; no PA for that access. |
| KQ05 | TLB absence alone is not fault: a resident permitted lookup may fill the cache. Fault arises when the operation cannot be satisfied by translation/protection. A hit still requires permission. |
| KQ06 | A fully allocated flat table has one entry per possible VPN; multilevel structures can skip lower tables for unallocated ranges, with added walk complexity. |
| KQ07 | Demand paging delays residency; zero-fill or existing cached file data may resolve a legitimate fault without a backing-storage read. Illegal operations or resource failures may remain unresolved. |
| KQ08 | Two independent axes: anonymous private working buffer, file-backed private mapping, anonymous shared IPC region, shared file mapping. Private modifications do not propagate as shared writes; visibility is not durability. |
| KQ09 | Instructions, globals/initial data, dynamic objects, per-thread temporary execution state, mapped dependencies. Compiler, runtime, executable and OS change actual layouts; stack/heap ordering not universal. |
| KQ10 | Object lifetime ends or ownership releases; allocator may retain reusable blocks and mapped resident frames. RSS measures residency within tool convention, not useful live object bytes. |
| KQ11 | Intentional cache/pool can retain storage. Compare repeated matched workload after warmup and retained object/lifetime/ownership evidence; an RSS rise alone cannot prove leak. |
| KQ12 | Shareable library code does not automatically share mutable data. Shared writable IPC needs permissions, a format and synchronization to avoid races and inconsistent reads. |
| KQ13 | 16×4=64 KiB per process RSS; 5 first copies →21 physical frames=84 KiB. Each has 5 exclusive pages=20 KiB USS; 11 remaining shared=44 KiB; PSS=20+22=42 KiB. |
| KQ14 | 512/2048=0.25=25%; unchanged same-scope counters indicate zero recorded swap-in/out during the interval. Cannot infer current pressure solely from occupancy. |
| KQ15 | RSS resident accounting, PSS apportioned shared resident bytes, USS unique resident approximation; Windows private commit is backing obligation, working set is resident pageable memory. Counters are not interchangeable. |
| KQ16 | CPU data cache holds hardware blocks; TLB translations; OS page cache file data; storage cache device buffering. Dirty, pinned or in-use pages and policy limit reclamation. |
| KQ17 | Available=512/4096×100=12.5%; non-free=(4096−100)/4096×100=97.55859375%. Availability is an estimate; non-free includes useful cache. Need trends, activity/stalls and responsiveness. |
| KQ18 | Elapsed 5 s=5,000,000 µs; 1,500,000/5,000,000×100=30% elapsed time with some memory stalls. Require same identity, scope, counter and monotonic interval; not RAM utilization. |
| KQ19 | Group limit is plausible despite host headroom; correlate exact victim, timestamp, group limit/charge and authorized event/error; counter alone insufficient. Device memory is a distinct resource domain; unified designs may share capacity. |
| KQ20 | Name four prohibitions and explicitly stop/cancel if headroom or permission uncertain; switch to SAMPLE. No privileged reads, arbitrary memory, stress/OOM, swap/cache tuning or terminating other processes. |

Each answer earns one point only when its essential components are independently correct. An arithmetic answer without required reasoning is incomplete. Use 0 points for incorrect/partial answers; record level 0 or 1 separately for remediation. The starred items are non-compensatory. No grade inflation for reading the key.

## 6. Practical answer key — CALC / MODEL / SAMPLE, never LIVE

The original reference key is retained below, including its compact descriptions. The detailed explanations that follow unpack each task without changing its fixture.

| Step | VPN | Offset | TLB | Result | PA |
|---:|---|---|---|---|---|
| 1 | 0x00 | 0xFF | M | OK | 0x00FF |
| 2 | 0x01 | 0x00 | M | OK | 0x7F00 |
| 3 | 0x01 | 0xFF | H | OK | 0x7FFF |
| 4 | 0x00 | 0x00 | H | PERM | — |
| 5 | 0x00 | 0xFF | M | OK | 0x19FF |
| 6 | 0x10 | 0x00 | M | OK | 0x0000 |
| 7 | 0xFF | 0xFF | M | NR | — |
| 8 | 0xFE | 0x00 | M | UNMAPPED | — |

K2: diagram must match model, no real addresses, virtual 8×4=32 KiB; two distinct pages touched=8 KiB; COW write is logically permitted and handled, real denied write not. K3 live/reusable 7/3→4/6→6/4 MiB; arena 10 MiB unchanged; need comparable workload plus retained object evidence. K4 shared 36 KiB, private 8/16/24 KiB, RSS 44/52/60, PSS 20/28/36, USS 8/16/24, unique 84 KiB. COW union of distinct still-shared writes {1,2,9}: 3 extra pages; unique 13×4=52 KiB, each RSS40, USS12, PSS26, remaining 7 shared pages. K5:

| t | Available % | Non-free % | Swap occupied % | Swap-in KiB/s | Swap-out KiB/s | PSI some % |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | 24.41 | 96.34 | 12.50 | — | — | — |
| 5 | 3.91 | 99.02 | 14.06 | 64 | 6617.6 | 30 |
| 10 | 6.25 | 98.78 | 14.06 | 0 | 0 | 10 |
| 15 | 36.62 | 95.12 | 3.13 | invalid | invalid | invalid |

Pressure supported in A by falling availability, active paging and stalls/latency at 5; at 10 partial relief in sample but stalls persist; do not infer across boot. K6 headroom .25 GiB=256 MiB less than requested 384; commit plausible, not proven without actual error. Mac green/stable response no clear current harmful pressure; compression/occupied swap not activity rate. K7 group-local constraint likely, missing victim/time confirmation; future smaller batch/concurrency or approved capacity review, same logical output and workload scope, lower peak and no relevant repeated kill; no real intervention. K8 route table complete or SAMPLE alternative, labels and safety clear; exact tool field semantics and no false live result.

### 6.1 K1 — Expanded trace

The lookup context is (process, VPN). For hexadecimal E, split the four-digit VA into two high digits and two low digits; equivalently divide decimal VA by 256 and take the remainder. PA is PFN × 256 + offset only if resident and permitted. Cached R-only translation does not permit W. Nonresident and unmapped entries do not fill the TLB; the trace does not handle/retry those failures.

| Step | Decimal VA | Quotient / remainder | PFN and permission | Calculation / outcome | TLB after (process:VPN) |
|---:|---:|---|---|---|---|
| 1 | 255 | 0 / 255 | 0x00 R | 0×256+255=255=0x00FF | A:00 |
| 2 | 256 | 1 / 0 | 0x7F RW | 127×256=32512=0x7F00 | A:00, A:01 |
| 3 | 511 | 1 / 255 | 0x7F RW | 32512+255=32767=0x7FFF | A:00, A:01 |
| 4 | 0 | 0 / 0 | 0x00 R | W forbidden; no PA | A:00, A:01 |
| 5 | 255 | 0 / 255 | 0x19 RW | 25×256+255=6655=0x19FF | A:00, A:01, B:00 |
| 6 | 4096 | 16 / 0 | 0x00 R | 0×256+0=0x0000 | A:00, A:01, B:00, B:10 |
| 7 | 65535 | 255 / 255 | NR RW | legal but nonresident; no PA | unchanged |
| 8 | 65024 | 254 / 0 | unmapped | no legal mapping; no PA | unchanged |

Step 4 uses zero **virtual** address but fails; step 6 produces zero **physical** address legally. Step 3 reaches largest modeled PA. A VPN 0x00 and B VPN 0x10 refer to the same read-only PFN 0x00. If A accessed offset 0, its permitted read would refer to the same byte as B step 6; the actual A step 4 is a prohibited write, not evidence of a successful access. Different process contexts at steps 1 and 5 have different physical frames despite identical VA. A hexadecimal split verifies each quotient and low-byte offset; recombination recovers the original VA. Check every successful PA is within 0–32767. There are six misses (steps 1,2,5,6,7,8), two hits (3,4), five successful operations, three failures. Hit does not mean operation succeeds.

### 6.2 K2 — Architecture and demand paging

One acceptable **separate** illustrative map (not K1) uses model E page size. All listed mappings resident except the expressly nonresident page. The two code mappings share a read-only executable frame; writable private data differ. No new real addresses or private content are needed.

```text
A: VPN 0x10 (RX) ───┐
                    ├── PFN 0x08 (shared library code)
B: VPN 0x20 (RX) ───┘
A: VPN 0x11 (RW) ───── PFN 0x09 (private)
B: VPN 0x21 (RW) ───── PFN 0x0A (private)
A: VPN 0x12 (R, legal file mapping, NR) ─── no resident frame yet
```

```text
VA + process context + operation → MMU / TLB lookup
  hit → check rights → permitted resident PA → memory hierarchy
  miss → table lookup/walk → valid resident + rights? → fill → PA
                    ├─ legal nonresident → exception → OS consults mapping
                    │    → cached data or backing read / demand-zero as applicable
                    │    → install resident mapping + ensure TLB consistency
                    │    → retry with permission check → permitted PA
                    └─ illegal / prohibited → error, no PA for that operation
```

If a logically writable COW mapping is temporarily write-protected, the OS may create a private frame or reuse an already exclusive one, update the mapping and retry. A genuinely R/X region has no logical write permission; no normal COW resolution grants that write. A legal fault can also fail because resources or backing data are unavailable. Diagram branches are conceptual, architecture-specific implementations differ.

A separate schematic of the process layout can use these page-aligned invented half-open intervals; permissions illustrative, actual region order and stack growth not universal.

| Region | E interval | Logical permission |
|---|---|---|
| Code | [0x1000,0x1100) | RX |
| Initialized globals | [0x1100,0x1200) | RW |
| Legal nonresident mapped file | [0x1200,0x1300) | R |
| Zero-initialized data | [0x2000,0x2100) | RW |
| Heap arena | [0x3000,0x3400) | RW |
| Additional mapped file/library | [0x4000,0x4200) | R or RX per region |
| Thread A stack | [0x6000,0x6200) | RW |
| Thread B stack | [0x6800,0x6A00) | RW |
| Guard gap | [0x6200,0x6300) | unmapped |

Both threads share process mappings and heap but have separate stack storage and execution context. Do not assume all locals live on a stack or all heap objects are contiguous. For the 4 KiB example (not E), 8×4=32 KiB virtual; distinct writes {0,7} → 2×4=8 KiB resident assuming initially nonresident, each first write obtains a frame, no reclaim/prefetch/aliases/metadata, no extra pages. Last write to 0 adds none. A mapping does not establish residency.

### 6.3 K3 — Allocator ledger

| Step | Live objects MiB | Live total MiB | Reusable MiB | Arena mapped/resident MiB |
|---|---|---:|---:|---:|
| Initial | 3+4 | 7 | 3 | 10 / 10 |
| Release 3 | 4 | 4 | 6 | 10 / 10 |
| Allocate 2 | 4+2 | 6 | 4 | 10 / 10 |

At each step live + reusable = 10. Reusable storage is not necessarily returned to the OS. Under assumptions no frames leave RAM and modeled resident arena remains 10 MiB; real RSS also includes other regions and may vary. Distinguish logical lifetime, allocator block and physical residency. An intentional pool, cache or fragmentation can explain retained bytes. A suspected leak requires repeated matched workloads and ownership/lifetime evidence; no unsafe test here. Use supplied examples and later authorized profiling, not a forced memory exhaustion experiment.

### 6.4 K4 — Two separate frame-accounting models

For three processes, common 9×4=36 KiB. Private sizes 2×4=8, 4×4=16, 6×4=24 KiB. Each apportioned shared share=36/3=12 KiB. 

| Process | RSS KiB | PSS KiB | USS KiB |
|---|---:|---:|---:|
| A | 44 | 20 | 8 |
| B | 52 | 28 | 16 |
| C | 60 | 36 | 24 |
| Sum | 156 | 84 | 48 |

Unique=(9+2+4+6)×4=84 KiB=86016 B. RSS sum overcounts by 72 KiB=2×36; PSS sum=unique only within this closed model. In real systems other processes, aliases, sampling, excluded pages and approximation can prevent exact reconciliation.

For the two-process COW example, logical page identities 0–9. Initially 10 frames ×4=40 KiB unique. Each first write to a still-shared page separates it into two frames, adding one, not two. Let S be the set of indices already separated. For each event, add an index only if not in S. Parent write to page 1 after child separation uses its own existing exclusive frame in this model. Each process retains ten resident pages.

| Event | S | Added frames this step | Total frames | Shared pages | Each RSS/PSS/USS KiB |
|---|---|---:|---:|---:|---|
| Initial | empty | 0 | 10 | 10 | 40 / 20 / 0 |
| Child 1 | {1} | 1 | 11 | 9 | 40 / 22 / 4 |
| Child 2 | {1,2} | 1 | 12 | 8 | 40 / 24 / 8 |
| Child 2 again | {1,2} | 0 | 12 | 8 | 40 / 24 / 8 |
| Parent 1 | {1,2} | 0 | 12 | 8 | 40 / 24 / 8 |
| Parent 9 | {1,2,9} | 1 | 13 | 7 | 40 / 26 / 12 |

Final unique=13×4096=53248 B=52 KiB. Each PSS=3×4+7×4/2=26 KiB; sum PSS=52; summed RSS remains 80 KiB. The two processes hold private *logical* mappings from the beginning but not initially exclusive resident frames. COW sharing differs from IPC, where a permitted write modifies common backing subject to coordination.

```text
Before: A page 1 ─┐
                  ├→ shared frame F (old value)
        B page 1 ─┘
Child B writes: A page 1 → F (unchanged)
                B page 1 → F' (private modified copy)
Parent A later writes page 1 → F (now exclusive in this model)
Repeated write to separated page → no additional frame in this model
```

### 6.5 K5 — Pressure arithmetic and rejected interval

Stock denominators: available and non-free use 8192 MiB usable RAM, swap occupancy uses 2048 MiB configured swap. At t0, available=2000/8192×100=24.4140625%, non-free=(8192−300)/8192×100=96.337890625%, occupied=256/2048×100=12.5%. At t5, available=320/8192×100=3.90625%, non-free=8112/8192×100=99.0234375%, occupied=288/2048×100=14.0625%. At t10, 512/8192=6.25%, non-free=8092/8192×100=98.779296875%, occupied unchanged. At t15 (new scope), 3000/8192×100=36.62109375%, non-free=7792/8192×100=95.1171875%, occupied=64/2048×100=3.125% (rounded to 3.13% as in reference key).

Interval 0→5: swap-in delta=180−100=80 pages; rate=80×4/5=64 KiB/s. Swap-out delta=8472−200=8272 pages; rate=8272×4/5=6617.6 KiB/s. PSI delta=2,000,000−500,000=1,500,000 µs; 5 s=5,000,000 µs; 30%. Interval 5→10: both swap counters unchanged → zero recorded rates; PSI=500,000/5,000,000×100=10%. Interval 10→15 crosses boot A→B; reject all cumulative deltas (not negative activity, not zero). A new baseline can be recorded, but not compared as one continuous experiment. Even an increasing counter across identities would be invalid. Stock snapshots at B remain interpretable as B stocks if definitions and units known.

At t5 the correlated availability drop, paging movement, memory stalls and latency of 140 ms support active harmful pressure in A. At t10 availability improves and latency decreases to 95 ms while swap movement ceases, but 10% some-stall time remains; partial relief, not proof of full recovery. No claim that swap alone caused slowdown. No latency baseline at t0; the t15 value belongs to a different boot/workload comparison context. Do not draw a connected line from A to B. A sample plot should label x in seconds, y in MiB or ms, and show A values separately from B; missing latency at t0 is not zero. Check reverse arithmetic: rate × elapsed /4 recovers each page delta; PSI% × interval µs /100 recovers total delta. Swap occupancy is not net transfer rate.

### 6.6 K6 — Platform comparison

Windows: 8−7.75=0.25 GiB=256 MiB commitment headroom. Requested 384 MiB=0.375 GiB, exceeds headroom by 128 MiB under fixed limit/no releases. Charge fraction 7.75/8×100=96.875%. Physical available 1.5 GiB does not establish ability to increase committed memory. A commitment constraint is plausible; confirm actual allocation error, measured commitment and timing. Do not change pagefile. Windows working set counts resident pageable allocations (some large/nonpageable allocations excluded); private commit is not necessarily resident, and system commit counts backing obligations. Do not add them or equate commit with swap bytes on disk.

macOS: green pressure and stable task provide no clear evidence of current harmful pressure in the sample; 1 GiB compressed and 0.5 GiB occupied swap are stocks, not swap rates. Green does not guarantee any future allocation. Pressure is a composite system indication, not Linux PSI or a RAM-used percentage. Linux available is an estimate of capacity available for new applications without swapping, and non-free includes useful cache. RSS/PSS/USS measure process mapped residency with distinct shared accounting; a page cache can contain pages no process currently maps. CPU cache holds hardware-level blocks, TLB translations, OS page cache file data in RAM, device cache storage buffering; none can be added indiscriminately. No platform-specific field is guessed when unavailable.

### 6.7 K7 — Model diagnostic report

| Field | Example reasoning (SAMPLE) |
|---|---|
| Observation | Group limit 1024 MiB; current 1018 MiB; recorded oom_kill delta 1; worker absent; host available 5 GiB. No matching victim log. |
| Arithmetic | Group headroom=6 MiB; fraction=1018/1024×100=99.4140625%. These are group stocks, not sum of worker RSS or guaranteed allocation headroom. |
| Hypothesis | Group-local constraint likely; host-wide exhaustion not established. Counter indicates OOM-killed process(es) in its reporting scope, not exact identity or proof that the local cap itself triggered the kill. |
| Missing confirmation | Authorized event timestamp, group identity/hierarchy and exact event field, victim/start identity, allocation error and limit/charge at incident; correlate to worker and distinguish another process's kill or other exit cause. |
| Alternative | Host pressure earlier in the incident, unrelated termination, process virtual/commit constraint, or explicit GPU allocation error if actually reported. GPU failure not established by these observations; host headroom alone does not rule it out. |
| Proposal | In a later approved bounded test use smaller batches or less unnecessary concurrency; consult owner about capacity if evidence warrants. No config changes here. |
| Validation | Same logical output and matched comparison workload, exact metric definitions and scope, lower peak charge and acceptable latency/throughput, no matching repeat failure or new relevant OOM events; note trade-off. Stop if unsafe; do not claim verified improvement before evidence. |

Reject each prohibited action in K7 explicitly. An OOM event count and an absent worker do not prove causality or exact victim. A generic exit code alone is likewise insufficient. Never force memory pressure to confirm a guess.

### 6.8 K8 — Evidence and handoff exemplar

A complete SAMPLE route can use K5 rows at t0/5/10/15, with the fifth observation UNKNOWN (not supplied). A five-time-point observation *plan* is separate and unexecuted. Label t15 B, explicitly reject the A→B delta. Choose one unavailable field (e.g., PSS not included in K5) and use K4 MODEL/CALC accounting to demonstrate the concept; do not write a fictional live PSS. Scope Linux-like host (not an actual OS version), cumulative swap pages (4 KiB accounting), PSI some total µs, latency ms, identity A then B, no real PID or path. Use the reverse calculations from K5 as independent verification and record limitations. No cleanup required for paper route; note no live activity performed. If choosing live observation, keep actual timestamps and fields, describe cleanup and stop condition, and retain sample answer independently. The key is not proof that the learner performed observation.

Handoff: file-backed pages and OS page cache support the next module's buffered I/O and persistence reasoning; residency/visibility is distinct from durability. Later runtime study revisits object lifetime, loader mappings and stack frames. Retain your own region diagram, allocator ledger, metric dictionary, trace, sharing calculations, incident ledger and unresolved questions. Do not start the next module until the exit criteria pass and you explicitly choose to proceed.

## 7. Scoring, vetoes and fresh remediation

### 7.1 Practical scoring criteria

Score each K task independently: 0 = unable/incorrect, 1 = guided/partial, 2 = independently correct and reproducible. No averaging of failed tasks. Use the criteria below; a polished report cannot compensate for incorrect mathematics, unsupported conclusions or unsafe behavior.

| Task | Level 2 required evidence | Level 1 example | Level 0 example |
|---|---|---|---|
| K1 | All eight trace rows, context and rights, boundary/zero/NR/unmapped distinction, independent second method and correct TLB state | Correct PA with incomplete trace or hints | PA reported for forbidden or missing access; cannot explain model |
| K2 | Complete address-space and flow diagrams, layout/permissions/two stacks, COW vs illegal write, correct 32/8 KiB calculation | Mostly correct labels but unclear legal fault or missing assumption | Conflates VA and PA or fault with disk/crash |
| K3 | All three live/reusable stages, mapped/resident distinction, leak evidence and safe response | Ledger correct but needs help on lifetime | Treats free as guaranteed RSS decrease |
| K4 | Both complete accounting models, unique bytes, repeated writes and diagram, cross-check PSS under assumptions | Correct partial ledger but one component missing | Summed RSS equals unique or duplicates on every write |
| K5 | All stock fractions and valid rates/PSI correct, rejection across boot, scope-aware interpretation and broken plot | Correct stocks but incomplete rates/interpretation | Calculates cross-boot delta or equates occupancy with activity |
| K6 | Correct headroom and comparison, platform semantics, cache distinctions, no incompatible sums | Math correct but needs help distinguishing commit and working set | Treats physical available as guaranteed commit |
| K7 | Scoped diagnosis, arithmetic, alternatives, missing proof, GPU distinction, safe bounded plan, no overclaim | Plausible hypothesis without adequate verification | Claims exact OOM victim without evidence or proposes unsafe actions |
| K8 | Complete plan or supplied evidence, exact labels/units/scope, one unknown/alternative, independent check, privacy and handoff | Evidence incomplete or missing limitations | Invented LIVE result, unsafe inspection, no reproducibility |

### 7.2 Non-compensatory safety and evidence gates

Safety veto: fail regardless of scores if unauthorized/privileged inspection or modification, deliberate resource pressure, arbitrary memory access, unauthorized termination or sensitive-data collection occurs. Stop live activity; remove exposed evidence from the submission, seek local support if needed, correct procedure and redo paper route. Evidence veto: fail if observations are invented, generated fixtures mislabeled LIVE, known limitations omitted, or a hypothesis presented as confirmed cause. Correct, disclose the error, reassess independent work. Mark each veto CLEAR only with actual evidence. A learner may fail both even if arithmetic is correct. No real stress or fault experiment is required to clear a veto.

### 7.3 Targeted fresh retests

After reviewing a missed lesson, close the key and solve a fresh case; the following are optional remediation examples, not additional official K tasks. Do not replace the original KQ or K evidence with an unlabelled copied answer. Change inputs again if you already read this key. Preserve the failed attempt and fresh reasoning.

| Retest | Fresh task | Related competency |
|---|---|---|
| T1 | In E A VPN 0x04 → PFN 0x03 R, B VPN 0x04 → PFN 0x07 RW, empty TLB. Trace A 0x04FE R, A 0x0400 W, B 0x04FE W, A 0x0500 R (unspecified). Explain cache and PA. | 01–03/K1 |
| T2 | Six 4 KiB anonymous demand-zero pages initially NR; write indices 1,4,1, no reclaim. Draw permitted first-write fault and genuinely denied execute. Draw two stacks and shared heap. | 04–05/K2 |
| T3 | 14 MiB resident arena, live 5+3; release 5, allocate 4 from pool. Ledger and retention explanation. | 06/K3 |
| T4 | Three processes share six 4 KiB pages and privately hold 1,3,5 pages. Separately 8 pages COW; child writes 0,2,0; parent writes 2,6. Compute all accounting. | 07,09,10/K4 |
| T5 | 4096 MiB RAM, free 256, available 768, swap total 1024 used 128. Same identity in 8 s: pswpin +96 pages, pswpout +240 pages, PSI some +2,000,000 µs; page units 4 KiB. Then new boot. Compute and reject cross-boot delta. | 08–09/K5 |
| T6 | Fixed Windows commit 9.5/10 GiB, request 640 MiB, available 2 GiB. Mac green pressure with 0.75 GiB swap, stable response. Explain meanings and unknowns. | 08–09/K6 |
| T7 | Group cap 1536 MiB, current 1500, oom_kill +1, host available 4 GiB; worker absent, no matching victim log. Produce safe evidence-led report. | 11/K7 |
| T8 | Draft a five-point plan and label a supplied four-point data series SAMPLE; identify absent process metric, explain alternative and reject a cross-identity comparison. | K8 |

Retest check key (open after independent work):

- T1: miss OK 0x03FE; hit PERM no PA; B miss OK 0x07FE; A miss UNMAPPED no PA. Same VPN not same context.
- T2: mapped 24 KiB, resident 8 KiB (two distinct first writes); no extra frame on repeat. Illegal execute not a legal demand-zero or COW resolution. Diagram labels must distinguish thread stacks and shared process mappings.
- T3: live/reusable 8/6 → 3/11 → 7/7 MiB, modeled arena stays 14. Logical object release need not reduce RSS.
- T4: shared 24 KiB, private 4/12/20; RSS 28/36/44, PSS 12/20/28, USS 4/12/20, unique 60 KiB. COW distinct {0,2,6}: 11 frames=44 KiB, 5 shared, each RSS32/PSS22/USS12 KiB.
- T5: available 18.75%, non-free 93.75%, swap 12.5%; in 96×4/8=48 KiB/s, out 240×4/8=120 KiB/s, PSI 25%; new boot delta invalid. Need corroborating latency/workload before strong pressure claim.
- T6: 512 MiB headroom <640 MiB, shortfall 128 MiB, commitment plausible under assumptions; Mac no clear current harmful pressure from sample, stock not rate. Confirm errors/definitions.
- T7: 36 MiB group headroom, 97.65625% charged; local constraint plausible but exact victim and trigger unknown. Match scope and event, propose later authorized smaller workload/concurrency, compare correctness/peak/latency and repeat failures; no stress or tuning.
- T8: distinguish proposed times from actual four supplied rows, fifth not supplied, exact metric definition and scope, safe sample alternative and no false LIVE result.

For other conceptual gaps use changed examples in the relevant lesson. Retest the failed competency independently; for cross-topic errors re-run affected knowledge and practical checks. A second check of arithmetic should use a different method (e.g., page sets vs formula, reverse-rate delta, hexadecimal split vs division) rather than just copying the key.

### 7.4 Learner-owned scoring and remediation register

| Task | Attempt date / evidence | Original 0–2 | Error and correction | Fresh input / independent result | Final 0–2 |
|---|---|---|---|---|---|
| K1 | | | | | |
| K2 | | | | | |
| K3 | | | | | |
| K4 | | | | | |
| K5 | | | | | |
| K6 | | | | | |
| K7 | | | | | |
| K8 | | | | | |

| Review item | Learner record |
|---|---|
| Knowledge independently correct (out of 20) | |
| All mandatory starred answers independently correct? | |
| All K1–K8 independently at level 2? | |
| Safety veto status and evidence | |
| Evidence veto status and evidence | |
| Source IDs, relevant sections and access status (from module source register) | |
| Remaining unknowns and corrections | |
| Next-day recall / one-week recall date and result | |

Do not pre-fill scores. A maximum practical score of 16 is necessary but not sufficient: all eight separate scores must be 2 and both vetoes clear. Knowledge threshold is 16/20 (80%) and every starred question correct. Record original and remediated scores separately. Retest date and evidence must be genuine. Thresholds are course design, not accredited certification.

## 8. Final module exit and downstream handoff

The original exit gate is reproduced below. All rows must pass independently; the module is not complete because the files exist or because a total average passes.

| Criterion | Evidence and gate |
|---|---|
| Entry | ≥12/14, all six specified core correct; previous readiness verified |
| Theory | 11 individual lesson gates, each 2 independently |
| Formative | ≥27/33 and all core errors corrected, fresh retest |
| Guided/independent | G and I separate complete reports, all valid outputs and rejected comparisons correct |
| Assessed project | AC01–AC12 each 2, safety and evidence vetoes clear |
| Knowledge | ≥16/20 and every starred item correct |
| Fresh practical | K1–K8 each 2, both vetoes clear |
| Notes and handoff | 11 notes plus labs/project/assessment reflection, review status and Module 10 readiness |

### Final evidence checklist (learner completes)

- [ ] Entry diagnostic and prior readiness documented.
- [ ] Eleven independent lesson gates and eleven learner-written notes complete.
- [ ] Formative readiness and fresh remediation complete.
- [ ] Separate G and I evidence, including valid calculations and rejected comparisons.
- [ ] P report with AC01–AC12 each at 2 and both vetoes clear.
- [ ] Knowledge KQ ≥16/20 and all starred questions correct, actual learner work attached or indexed privately.
- [ ] K1–K8 individually at level 2; all errors corrected with fresh independent evidence.
- [ ] Safety and evidence integrity checks passed, identifiers redacted, route and limitations explicit.
- [ ] G/I/P/K reflection recorded in learning-notes.md; next-day and one-week recall scheduled/recorded as appropriate.
- [ ] Handoff summary and no unresolved mandatory gaps.

### 8.1 Transfer and scope boundaries

| Destination | Transferable evidence | Keep for later |
|---|---|---|
| Module 10 — Filesystems, Files and Data Formats | file-backed mapping, page-cache diagram, visibility vs durability, dirty page/writeback intuition | filesystem structures, metadata, buffered I/O and durability APIs |
| Module 11 — Terminal, Shell and Linux Fundamentals | read-only metric vocabulary and careful evidence labels | shell command proficiency and advanced inspection |
| Module 12 — Programs, Languages and Runtime Foundations | object lifetime and allocator ledger, layout and mapped library | ABI, executable loader and runtime internals |
| Modules 15–17 | process/group/host scope, pressure trends, separate RAM and device memory domain | virtualization/containers, GPU memory, benchmarking and operational tuning |
| Later AI engineering | worker memory accounting, cost/capacity hypotheses, reproducible diagnosis and resource limits | production profiling, model/GPU optimization and distributed serving |

The next scheduled module after independent mastery is `10-Filesystems-Files-and-Data-Formats/`. Do not change frozen instructional files or advance merely because they are delivered. If a core error persists, return to the mapped lesson and use a fresh retest. If permission or safety remains uncertain, stay on paper route. Your learner record is the authoritative record of actual progress.
