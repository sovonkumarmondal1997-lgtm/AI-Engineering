# Module 09 — Operating System Memory Management: Laboratory Guide

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `09-Operating-System-Memory-Management/`  
**File:** `Labs/README.md`  
**Purpose:** laboratory navigation, readiness, safe tooling, evidence requirements and transition to the assessed project.

## 1. Read this before starting

Read the [module README, especially Section 6, Safety and evidence contract](../README.md#6-safety-and-evidence-contract), before any practical activity. The roadmap's §4.2 safety contract applies throughout the laboratory and project phases. This guide does not authorize an exception to it.

The purpose of the laboratories is to turn the theoretical knowledge from Lessons 01–11 into reproducible engineering reasoning. You will trace memory accesses on paper, calculate memory accounting, interpret supplied monitoring timelines and diagnose supplied failures. You may optionally observe ordinary memory use on an authorized, stable computer. **The full supplied-data route is mandatory for both laboratories; live observation is optional, earns no extra credit and may be omitted entirely.** A monitor is not a load generator, and this is not a stress-test lab.

You do not need to induce page faults, fill RAM, force swapping, change a configuration, write a program or inspect the actual page tables of your machine. The paper paging model E is your address-translation simulator. The supplied numerical cases are your pressure and failure simulator. They represent simplified mechanisms, not measurements or hardware specifications.

This README is the laboratory entry point, not a third lab and not an additional graded theory lesson. The procedures, complete fixtures, answer keys and deliverable requirements belong to the two numbered lab files. Read this guide before opening them; return to it if you need a safety or evidence check.

### 1.1 What you will be able to demonstrate

- Trace a virtual address through a process-specific mapping, TLB (Translation Lookaside Buffer) and permission check, explaining why a miss is not necessarily a page fault.
- Connect page faults, demand paging, memory regions and application object lifetime to physical residency without equating virtual extent with RAM.
- Account for private and shared resident memory and copy-on-write (COW) using page identities, RSS, PSS and USS under stated assumptions.
- Interpret free, available, cached, committed and resident memory, swap occupancy and swap activity in their proper operating-system and resource scope.
- Calculate interval rates, reject invalid comparisons and explain harmful memory pressure using multiple corroborating indicators rather than a utilization threshold alone.
- Produce a bounded diagnostic report separating observed facts, hypotheses, uncertainty, mitigation proposals and future verification.
- Keep reproducible, anonymous, accurately labeled evidence; perform optional read-only observation safely or choose the equally valid supplied-data route.

## 2. Entry requirements and readiness gate

Start G only when the eleven theory lesson gates are independently at mastery level 2. Passing the earlier module-entry diagnostic does not replace this requirement. Revisit the relevant lesson and complete a fresh example if a core competency is still at 0 or 1. Keep the [learning notes](../learning-notes.md) open for recording your own explanations and corrections, but close worked keys during independent tasks.

| Lesson to revisit | Core readiness evidence |
|---|---|
| [01 — Physical versus virtual addresses](../01-physical-versus-virtual-addresses.md) | Calculate address ranges and capacities; distinguish an address, value, physical capacity and virtual extent. |
| [02 — Process address spaces and isolation](../02-process-address-spaces-and-isolation.md) | Explain process-specific mappings and R/W/X, including deliberately shared pages. |
| [03 — Pages, page tables, MMU and TLB](../03-pages-page-tables-mmu-and-tlb.md) | Split addresses, translate permitted resident accesses and distinguish H/M from fault classifications. |
| [04 — Page faults and demand paging](../04-page-faults-demand-paging-and-memory-mapping.md) | Classify a legal nonresident access, forbidden access and cached-file fault; explain mapping versus residency. |
| [05 — Stack, heap, code and data](../05-stack-heap-code-and-data-segments-conceptual.md) | Draw conceptual regions and compute half-open interval sizes without assuming real layouts. |
| [06 — Allocation and object lifetime](../06-allocation-deallocation-and-object-lifetime-intuition.md) | Balance a live/reusable arena ledger; explain why deallocation need not lower RSS. |
| [07 — Shared libraries and memory mappings](../07-shared-libraries-and-shared-memory-mappings.md) | Count unique shared/private bytes and explain synchronization. |
| [08 — Swap, pagefile and pressure](../08-swap-pagefile-and-memory-pressure.md) | Distinguish stock from flow; calculate counter deltas and stall fractions safely. |
| [09 — Residency, virtual memory and page cache](../09-resident-memory-virtual-memory-and-page-cache.md) | Interpret RSS/PSS/USS, commitment and cache metrics in scope. |
| [10 — Copy-on-write](../10-copy-on-write-and-memory-sharing-awareness.md) | Track distinct writes, copies and shared frame identities. |
| [11 — OOM failures and safe diagnosis](../11-out-of-memory-failures-and-safe-diagnosis.md) | Distinguish allocation failure, pressure, termination, host/group limits and RAM/VRAM. |

Prerequisite arithmetic: powers of two, binary/hexadecimal, integer division with remainder, unit conversion, differences, proportions, percentages and rates. Prior Module 00 evidence/safety conventions and Module 08 process identity and synchronization concepts apply. No programming or advanced terminal skills are required. If you lack safe command-line readiness, choose the paper route; Module 11 will teach terminal fundamentals later.

### 2.1 Readiness record (fill yourself)

| Check | Evidence / status |
|---|---|
| Previous prerequisites and module-entry diagnostic satisfied | |
| All 11 lesson gates at 2, independently demonstrated | |
| Model E arithmetic and permission rules recalled | |
| Stock, rate, scope and counter reset distinctions recalled | |
| Can explain evidence labels and stop conditions | |
| Paper/calculator available; optional observation choice made | |
| Outstanding misconception and fresh retest, if any | |

Do not mark a check complete because an instructional file was delivered or because you read an answer. A blank record is not proof of readiness.

## 3. Exact laboratory tree and study order

```text
09-Operating-System-Memory-Management/
└── Labs/
    ├── 01-interpret-memory-metrics-and-memory-pressure-guided-lab.md
    ├── 02-independent-practice-and-evidence.md
    └── README.md
```

| Order | File / activity | Estimated focused time | Purpose and exit evidence |
|---|---|---|---|
| 1 | This README | Included in lab preparation | Read safety, select route and verify theory readiness. |
| 2 | [G — Guided laboratory](01-interpret-memory-metrics-and-memory-pressure-guided-lab.md) | 2–4 h | G1–G6 worksheets, diagrams, calculations, observation or sample alternative, diagnostic report and corrected discrepancies. |
| 3 | [I — Independent practice and evidence](02-independent-practice-and-evidence.md) | 2–3 h | Fresh I1–I5 outputs and reasons for rejected comparisons, solved without the G key. |
| 4 | [Projects README](../Projects/README.md) | Project phase | Understand assessed project scope and required evidence. |
| 5 | [Project acceptance criteria](../Projects/project-acceptance-criteria.md) | Project phase | Read AC01–AC12 and both vetoes before opening the assessed project. |
| 6 | [P — Assessed project](../Projects/01-interpret-memory-metrics-and-memory-pressure.md) | 4–6 h | Complete the separate project report and satisfy every acceptance criterion. |
| 7 | [Practice questions](../practice-questions.md) and [module review](../module-review-and-mastery-check.md) | As specified in module README | Formative practice throughout the module; fresh summative and practical review last. |

Lab study estimate: 4–7 focused hours for G and I combined. This is a planning estimate, not a deadline, and not permission to keep a live monitor running for hours. The much shorter observation limits in Section 5 govern every optional live session. The entire module retains the 31–49 hour planning estimate. Keep all file paths and names unchanged; references to later deliverables are navigation targets in the module tree.

```text
11 theory gates at level 2 + safety readiness
                   |
                   v
      G: predict -> work -> check -> correct -> fresh retest
                   | all core outputs correct, both vetoes clear
                   v
      I: fresh inputs -> solve closed-key -> verify -> correct
                   | separate complete I report, both vetoes clear
                   v
      Projects README -> acceptance criteria -> P project
                   |
                   v
      Formative remediation + fresh module review (K)
                   |
                   v
      Module 10 only after all module exit gates pass
```

The optional LIVE appendix does not change these dependencies. An unavailable monitor field cannot prevent sample-route mastery. A guided answer key is not an independent result; after correction you must demonstrate the relevant skill on fresh inputs.

### 3.1 Guided versus independent versus assessed work

| Attribute | G — guided | I — independent | P — assessed |
|---|---|---|---|
| Inputs | Prescribed G fixtures and worked hints | New I fixtures, not G answers | Separate P fixtures and required reports |
| Assistance | Guided steps; check key after prediction | Close G and I keys during solving | Follow project instructions and acceptance criteria; retain independent evidence |
| Evidence | Intermediate work, diagrams, correction and reflection | Complete fresh reasoning, independent verification, rejected comparisons | Inspectable final deliverable mapped to AC01–AC12 |
| Optional observation | One safe session or SAMPLE route | No new session required; same permitted observation may be referenced with provenance | As allowed by project instructions; no additional credit for live |
| Completion | All core results independently correct | All valid outputs and invalid-comparison decisions independently correct | Each criterion at 2, safety/evidence vetoes clear |

Keep G and I as **two distinct artifacts**, even if one approved observation session supplies an optional appendix to both. Reference the same evidence ID if reused; do not relabel it as a fresh observation. Do not copy G calculations into I or reuse project inputs as an independent lab. G/I/P/K fixtures are invented educational cases and must remain distinguishable.

## 4. Tools and compatibility register

### 4.1 Required tools (platform independent)

| Tool | Purpose | Requirements and limits |
|---|---|---|
| Paper or existing text editor | Draw process maps, fill ledgers, document reasoning | Readable Markdown or printed material; no additional software or experimental files. Keep records separate from any optional observation session. |
| Calculator or manual arithmetic | Check page arithmetic, units, rates and totals | Basic arithmetic; hexadecimal may also be converted manually. |
| Paper model E | Trace translation, permissions, TLB state and resident pages | Use only stated fictional tables; no executable simulator or hardware probe. |
| Supplied G/I cases | Interpret pressure, allocation, sharing and failure evidence | Use provided values and assumptions. Never reproduce the conditions on the host. |
| Clock or existing timing display, optional | Record actual observation intervals | No additional monitoring agent; only needed for live observation. |

You may complete the module without internet access during study, without a specific processor, without a VM/container, and without installing a monitoring package. No memory-intensive test application is required. Do not run pseudo-code, hexadecimal addresses or supplied logs as commands. Use the printed or displayed exercises as data.

### 4.2 Optional built-in tools (choose one route only)

| Platform / interface | What you may observe | Compatibility and limitations | Safe fallback |
|---|---|---|---|
| Windows Task Manager | Performance > Memory; Details for an owned process if available | Built-in on supported Windows desktop systems; normal user view only. Column names and permissions vary. | SAMPLE G/I; UNKNOWN unavailable columns. |
| Windows Resource Monitor | Memory tab, named working set/commit/private/shareable and hard fault rate if exposed | Optional alternative to Task Manager, not an additional concurrent monitor. Cancel if elevation is requested. | Task Manager instead, or SAMPLE. |
| macOS Activity Monitor | Memory pane, pressure graph, physical memory, cached files, compressed/wired/app memory, swap used if shown | Built-in on macOS; exact fields and labels vary by release. Do not equate macOS categories to Linux RSS/PSS. | SAMPLE; UNKNOWN absent field. |
| Linux graphical System Monitor | Memory/resources and owned process metrics if exposed | Availability varies by desktop, distribution and access rights; exact metric definition matters. | One ordinary shell if ready, otherwise SAMPLE. |
| Linux `free` and `vmstat` | System memory/swap stocks and paging statistics | procps-ng utilities where installed; not guaranteed in minimal environments. Version and units vary. | Supplied timeline. |
| Linux `getconf`, `grep`, `cat` | Base page size or selected read-only kernel-reported counters | Requires existing utilities and relevant `/proc` files with ordinary read permission. PSI and rollup may be absent or restricted. | MODEL page size and SAMPLE data. |

No installation, elevated permissions, performance recorder, external simulator, custom kernel module, configuration change or additional enterprise infrastructure is required. Do not run multiple monitors to gather all fields. If a particular column cannot be displayed in the chosen interface safely, it is UNKNOWN, not a reason to change system policy.

### 4.3 Metric definition reference points

The parent roadmap's reference register contains R07 (free), R11 (Linux `/proc`), R12 (PSI), R13 (control groups), R14–R16 (Windows address space, working set, pagefile and private commit), R17 (Apple Activity Monitor), R18 (vmstat), R21 (page size and counters) and R23 (Windows monitoring). Consult the applicable definition and local tool/version, not just the column label. Record the source ID and relevant definition in your learning notes. Use [Lesson 09](../09-resident-memory-virtual-memory-and-page-cache.md) as the internal metric dictionary, and [Lesson 08](../08-swap-pagefile-and-memory-pressure.md) for pressure and rate interpretation.

- Windows working set, private working set and private commit are different measures; the default Memory column is not automatically total working set or Linux RSS. Hard faults may read mapped-file backing as well as paging storage.
- Linux `free` reports usable OS memory and swap; modern documented `used` is total minus available, but verify the installed version. `/proc` memory fields labeled kB commonly use 1024-byte units; preserve the original label and precision. `Cached`, `Shmem` and reclaimable categories are not a disjoint physical ledger.
- macOS pressure is an OS-specific composite indication, not a RAM-used percentage. Occupied swap is not a paging rate. Do not force a cross-platform conversion of pressure colors into PSI percentages.
- A container's reported `/proc/meminfo` may represent a broader host view than its effective memory constraint. A virtual machine's OS total is not proof of installed host RAM. Unknown scope invalidates a comparison, not the learner's access to the paper route.

## 5. Mandatory safety and resource contract

### 5.1 Select your route before starting

**SAMPLE (default):** use all supplied fixtures. This is the complete required route. No live access, specialized hardware or permissions are needed. If live data are unavailable, do not simulate a measurement and call it live; label the live field UNKNOWN.

**LIVE (optional supplement):** observe existing ordinary usage only on a stable, authorized personal workstation. You may use one built-in monitor or ordinary shell and at most one disposable blank learner-owned text editor. No deliberate memory-allocation workload, no extra threads, process batches or synthetic activity. The permitted bounded observation may include a blank owned app only when preflight passes. Prefer already-open authorized tools; never inspect unrelated processes or workloads.

| Preflight | Required decision |
|---|---|
| Device authorized for observation? | If uncertain, use SAMPLE. |
| Stable responsiveness, no pressure warning? | If no, stop and use SAMPLE. |
| Available memory and usable headroom known? | If unknown, or available is below 512 MiB, do not launch a blank app; choose SAMPLE if unsure. |
| Windows commit headroom adequate? | If near the limit or uncertain, use SAMPLE. |
| macOS green pressure and adequate headroom? | If not clear, use SAMPLE. |
| Tool available without elevated access? | If permission requested or unavailable, cancel and use SAMPLE. |
| Important unsaved work and sensitive information protected? | Do not make important applications experimental subjects; choose SAMPLE if privacy cannot be maintained. |

512 MiB is a conservative lab stop boundary, not an operating-system health threshold or guarantee of safety. Ordinary tool/app overhead and background activity vary. A green indicator or a large number alone does not guarantee that another allocation is safe.

### 5.2 Hard procedural boundaries

| Resource or action | Boundary |
|---|---|
| Deliberate test payload allocation | 0 B |
| Intentional swap activity | 0 |
| Test-file size / test-file writes | 0 B / none |
| Monitoring interfaces | One at a time; one existing built-in monitor or ordinary shell |
| Additional disposable application | At most one blank learner-owned editor, subject to preflight |
| Deliberate workload/thread creation | None |
| Observation points | Five points per series, planned t0, t10, t20, t30, t40 seconds |
| Observation duration | At most 60 seconds per series, at most two series per session, at most 15 minutes total session |
| Privilege, network transfer, system modifications | None |

The zero-payload limit describes intentional learning workloads, not the real RAM/CPU consumption of the monitor, shell, helper utilities, editor or OS. There is no enforceable byte or CPU ceiling for normal tool overhead; ordinary sampling commands may briefly run helper processes. The permitted one-shell route is for those bounded read-only calls, not for launching extra workloads or background jobs. If these limits cannot be respected, use SAMPLE. Take fewer observations if stopping is necessary; safety outranks completing a table.

### 5.3 Explicitly prohibited activities

Do not deliberately exhaust RAM, commit or virtual memory; create persistent leaks, memory corruption or heavy recursive allocations; generate swap, thrashing or OOM; execute a memory stress tool; access real page tables, `/proc/pagemap`, arbitrary physical addresses, private process memory, restricted mappings or memory dumps; alter swap/pagefile settings, page sizes, overcommit, caches, reclaim policies, kernel parameters, security, drivers or operating-system configuration. No root/admin, forced termination, service changes or modification of important data. No test-file writes, network transfers, unattended scripts or benchmark workloads. Do not change priorities or use other processes as experimental material.

### 5.4 Stop, cleanup and recovery

Abort immediately if responsiveness degrades, a pressure warning appears, available resources drop unexpectedly, a tool asks for elevation, an observation hangs, policy is uncertain or privacy cannot be assured. Cancel the prompt; stop your own foreground observation if needed. Close only your disposable blank app normally and close your own monitor normally; do not end other tasks or use forced termination. If stability is affected, seek local IT support rather than retrying. Record that the observation stopped, what was unavailable and the sample alternative selected. Do not restart a stress experiment, clear caches or reboot as part of this lab. Report no invented result or expected decrease after cleanup.

## 6. Shared mathematical and evidence conventions

### 6.1 Educational model E (paper only)

| Property | Definition |
|---|---|
| Addressability | Byte-addressed; one-byte user-mode access in each trace |
| Virtual address | 16 bits, `0x0000–0xFFFF`, 64 KiB theoretical space |
| Physical address | 15 bits, `0x0000–0x7FFF`, 32 KiB modeled RAM |
| Page/frame size | 256 B = 2^8 B |
| VPN, offset, PFN | 8-bit VPN, 8-bit offset, 7-bit PFN |
| Counts | 256 virtual pages, 128 physical frames |
| Mapping | Single-level abstract page table; unspecified VPN unmapped |
| Logical permissions | R read, W write, X execute, — no access |
| TLB | Keyed by process identity + VPN; cache only permitted resident lookups; initial state and eviction assumptions specified by fixture |

No huge pages, ASLR, kernel mappings, aliases within one process or dirty/accessed-bit accounting unless stated. Larger sample cases with 4 KiB pages or MiB-sized allocations are separate from E; do not mix their page sizes. The educational model is not a claim about x86, Arm, RISC-V or the learner's hardware.

For address V and page size P: `VPN = floor(V/P)`; `offset = V mod P`; on a permitted resident mapping, `PA = PFN × P + offset`. Check offset range, reconstruction of V, physical range, and PA quotient/remainder independently. A TLB hit/miss (H/M) is separate from result OK/PERM/NR/UNMAPPED. Denied, nonresident and unmapped accesses have no PA at that step. In trace fixtures where NR is not resolved, do not invent a new frame. Mapping changes invalidate stale cached translations before reuse. Do not assume hardware refill implementation from this model.

### 6.2 Arithmetic and metric checks

Use B, KiB, MiB, GiB for binary units (1024 steps); decimal GB is 10^9 B. Preserve raw platform labels when their unit convention is not established. Report rounding at the end, not during intermediate calculation.

| Skill | Verification rule |
|---|---|
| Half-open interval `[start,end)` | Bytes = end − start; no +1. Check alignment and overlap separately. |
| Allocator ledger | Live + reusable = arena only under the stated no-overhead model; residency tracked separately. |
| Shared resident memory | Count distinct frame identities once; RSS sums can duplicate shared frames. In full modeled populations, PSS sum equals counted unique bytes under stated assumptions. |
| COW | Count distinct still-shared page splits, not total write operations; track private/shared frame ownership. |
| Capacity fraction | Named numerator / compatible positive denominator × 100; do not confuse availability and non-free fraction. |
| Swap occupancy | Used / configured × 100, only if configured capacity positive. |
| Cumulative counter rate | (end − start) / elapsed time; same counter, scope, identity, units and boot; multiply by known accounting bytes/page if required. |
| PSI interval | Cumulative stall-time delta / elapsed time in same units × 100, not memory utilization. |
| Diagnostics | Corroborate with multiple compatible observations; document alternative explanations and missing evidence. |

A stock is an amount at one time, a counter accumulates events or time, and a rate describes change over an interval. Do not take a difference of already-computed rates and label it a cumulative counter rate. First `vmstat` CPU/I/O rates may be averages since boot, not the next sampling interval; process and memory stocks remain point observations. Reject negative counter deltas unless the fixture explicitly establishes a valid accounting explanation; a reset or different boot/scope means no valid interval delta. Negative changes in a stock can be legitimate.

## 7. What each laboratory requires

### 7.1 G — Guided laboratory (G1–G6)

| Task | Method | Required evidence |
|---|---|---|
| G1 — Environment | Compare installed versus usable capacity, page size, OS/scope. | Inventory with units, assumptions and unavailable fields. |
| G2 — Address and permissions | Follow model E trace, predict TLB and access results, verify independently. | Complete trace table with VPN, offset, H/M, result, permitted PA and failure actions. |
| G3 — Layout, faults, allocation and sharing | Draw aligned regions, classify fault events, balance allocator and sharing ledgers. | Diagrams, page and object calculations, COW/shared distinction. |
| G4 — Metrics and pressure | Compute rates and stock fractions from supplied timeline and interpret trends. | Full metrics table, calculation steps, paper trend plots and qualified interpretation. |
| G5 — Safe observation | Complete SAMPLE alternative; optional bounded LIVE appendix using one route. | Evidence labels, scope, exact metric names, recorded limitations, safety/cleanup result. |
| G6 — Diagnosis | Use supplied failure, classify constraint and propose a future authorized verification. | Incident report with missing evidence, scoped mitigation and success criteria. |

For each G task, read the input and assumptions, predict the result, solve manually, independently check arithmetic/logic, compare with its key, and write corrections. Reattempt any core error using fresh values without hints. Finish the G worksheet and reflection before starting I.

### 7.2 I — Independent practice (I1–I5)

| Task | Independent expectation |
|---|---|
| I1 — Fresh paging | New process mappings and access sequence; complete trace without consulting the G key. |
| I2 — Allocation and layout | New region/ownership ledger and reasoning, including virtual versus resident distinction. |
| I3 — Fresh sharing | Calculate frame ownership, shared/private accounting and COW transitions. |
| I4 — Fresh Linux-like timeline | Compute valid intervals and explicitly reject invalid scope/counter comparisons. |
| I5 — Diagnostic reasoning and evidence | Evaluate supplied failure scenarios; provide evidence, uncertainty, safe recommendations and independent checks. |

Work closed-key. The distinct I worksheet must include two diagrams, address and sharing ledgers, interval calculations with rejected-row reasoning, Windows/macOS metric comparison, diagnostic report, relevant source links, optional safe-observation appendix if performed, and corrected errors with explanations. Use the new I fixtures and a second verification method. Only then consult I's key, record discrepancies and independently retest weak areas with fresh examples. A fresh optional live session is not required; refer to the same approved appendix by evidence ID if appropriate. Do not treat the G answer key as a solution for I.

## 8. Optional observation workflow — navigation and evidence only

The numbered guided lab contains the complete approved platform procedures. Use its G5 and optional live tool instructions for exact steps. This section prepares you to choose and interpret the tool; it does not replace G5 or expand the permitted command set. Do not run commands just because they are listed in the compatibility register.

1. Pass Section 5 preflight. Select one interface. Identify OS and version, tool and version if known, resource scope and an anonymous owned-process alias if relevant. Do not record serials, paths or actual process IDs.
2. Identify what the tool displays: on Windows choose the Memory performance pane or permitted named process fields; on macOS the Memory pane; on Linux choose the permitted graphical view or one prepared ordinary-shell route. If a tool needs elevation, stop. For Linux, exact prewritten reads and their interpretation are in the guided lab; never improvise `/proc` exploration.
3. Record the first observation at t0; take four further observations at approximately ten-second spacing, measuring actual elapsed time. Keep the ordinary workload unchanged; do not open extra applications to produce changes. If a second series is permitted after normal closing, it is separate and must still satisfy all session limits. Do not subtract a process metric across process exit or identity reuse.
4. Check raw labels, units, scope, identity, timestamp, sampling interval and whether each field is a stock, cumulative counter or interval rate. Record unavailable information as UNKNOWN. Read values manually and retain only selected anonymous fields; no broad screenshots or raw process output.
5. Compare only valid same-definition observations. Derive a rate only from compatible cumulative counter deltas or preserve the tool's reported rate as such. Document rounding, sampling skew and missing fields. Values may rise, fall or remain stable; there is no required measured outcome.
6. Stop and clean up normally. If live is not possible or becomes unsafe, stop immediately and finish all supplied-data activities. Mark any partial observations honestly; do not fill them with example numbers.

### 8.1 Blank observation record (optional)

Route/evidence ID: ___; OS/version: ___; tool/version: ___; scope: ___; ordinary workload: ___; alias/identity check: ___; preflight outcome: ___; metric definition/source: ___; raw units: ___; actual timestamp or relative time: ___; limitations: ___.

| Planned t (s) | Actual elapsed time | Physical total label/unit/value | Available or free label/unit/value | Process resident or exact label/unit/value | Virtual/commit label/unit/value | Swap stock label/unit/value | Activity/pressure label/unit/value | Scope, identity, workload, limitation |
|---:|---|---|---|---|---|---|---|---|
| 0 | | | | | | | | |
| 10 | | | | | | | | |
| 20 | | | | | | | | |
| 30 | | | | | | | | |
| 40 | | | | | | | | |

Do not fill an unavailable column with a conceptually different counter. If memory use is displayed only at low precision, do not infer a small real change from rounded equality. If reading fields sequentially, note that they are not guaranteed simultaneous. For a counter or process identity reset, label the affected interval invalid; preserve valid other observations separately. Use the G4 supplied timeline for all mandatory rate and pressure calculations regardless of optional live outcome.

## 9. Evidence and independent verification contract

| Label | Meaning |
|---|---|
| THEORY | Your mechanism explanation. |
| MODEL | Explicit simplified architecture and assumptions. |
| CALC | Arithmetic or manually derived trace, with intermediate steps. |
| SAMPLE | Supplied invented educational observations or error cases. |
| LIVE | Observation you actually made, with context and limits. |
| UNKNOWN | Not available or not verified. |

A calculation made from SAMPLE is CALC derived from SAMPLE. A predicted hardware result is MODEL/CALC, not LIVE. A supplied case containing an error message is not a real incident. Record what was actually completed, what was expected, and what remains unknown. The same numeric answer can be reached without independent understanding; retain intermediate reasoning and the second check.

### 9.1 Reproducible artifact structure

Keep your G and I records separately in your learner workspace or on paper. The following are record sections, not additional files in the original module tree. No extra project-tree file is required.

| Record section | Required content |
|---|---|
| Header | G or I identifier, date, route, relevant lesson, tools and assumptions. |
| Task input | Exact fixture ID and initial state, including page size, units, scope and counter identity. |
| Work | Formula or mechanism, diagram, intermediate steps and calculated results. |
| Independent check | Second arithmetic method, frame-set/ledger reconstruction, or reasoned boundary test. |
| Interpretation | Meaning, limitations, incompatible/rejected comparisons and missing evidence. |
| Diagnosis | Observation, hypothesis, supporting/contradicting evidence, unknown, safe proposal and future success criterion. |
| Optional appendix | Only genuine LIVE observations, or UNKNOWN if unavailable; indicate shared evidence provenance. |
| Review | Discrepancies, correction, fresh retest result, mastery score, safety and evidence declaration. |

Use [learning-notes.md](../learning-notes.md) for reflection, G/I records and spaced recall. Do not paste an answer key into the record as an executed result. Do not collect private memory contents, actual virtual or physical addresses, credentials, environment variables, usernames, serials, private paths, command-line arguments, raw PID dumps or unrelated screenshots. If locally identifying an owned process, retain only its alias and an identity continuity check. Avoid saving any raw confidential system output. Record only authorized supplied error evidence, not unrelated application logs.

### 9.2 Small verification examples (illustrative, not lab fixtures)

**MODEL/CALC — translation cross-check:** suppose A VPN `0x09` maps to PFN `0x03`, R allowed and resident, in E. VA `0x09AB` yields offset `0xAB` = 171; PA = 3 × 256 + 171 = decimal byte address 939 (`0x03AB`). Check quotient 3, remainder 171. This is not a measured address or a G/I trace row.

**SAMPLE/CALC — interval validation:** a fictional same-scope cumulative swap-out counter increases from 120 to 200 pages in 10 s with accounting unit 4 KiB/page. Delta = 80 pages, rate = 8 pages/s = 32 KiB/s. If the second reading were from a new boot, reject that calculation even if the numeric difference were positive. This is not a live observation.

**MODEL/CALC — accounting:** two processes each map 2 KiB private resident and the same 4 KiB resident shared object once. Each RSS = 6 KiB; sum = 12 KiB; unique = 8 KiB; PSS each = 4 KiB; USS each = 2 KiB. Under the stated all-participants model, check sum PSS = 8 KiB. Do not apply this equality blindly to total host RAM.

These miniature examples illustrate checking methods. The actual G and I tasks use their own independent fixtures.

## 10. Common mistakes and remediation

| Problem | Safe correction |
|---|---|
| Page size or offset wrong | Return to Lesson 03; write the page size and address width before splitting. |
| TLB hit treated as unrestricted access | Check permission even on a cached entry. Leave PA blank for failures. |
| All virtual bytes counted as resident | Revisit 04–06; track extent, residency and live object bytes separately. |
| Summed RSS used as unique RAM | Draw distinct physical frame identities; recheck 07, 09 and 10. |
| Every repeated write counted as a new COW copy | Track which pages remain shared before each write. |
| Cached and available added to total used | Identify overlapping counters and definition; avoid unsupported reconciliation. |
| Occupied swap interpreted as current paging | Use compatible interval rates and stall/latency evidence. |
| Counter reset ignored | Reject the interval, retain valid stocks, record reason. |
| Different OS column names assumed equivalent | Record exact tool metric and version; use paper alternative if definition is uncertain. |
| High RSS labeled a leak or process exit labeled OOM | Write competing hypotheses and missing confirmation; revisit 06 and 11. |
| Monitor lacks field, asks for access or system becomes unstable | Stop; mark UNKNOWN; use SAMPLE. Never escalate access or induce a failure. |
| Expected output written as LIVE | Correct provenance and repeat evidence review before advancing. |

Do not fix an incorrect number by memorizing the answer. Identify the incorrect assumption or operation, redo the relevant lesson example, test a fresh fixture independently, and record the result. Review after one day and one week without notes. Time spent is not a substitute for mastery.

## 11. Completion gates and handoff

Use the existing 0–2 scale: 0 = incorrect or unable to demonstrate; 1 = partial or guided; 2 = independently correct and reproducible. Do not average away missing core evidence.

| Gate | Requirement | Learner status / evidence |
|---|---|---|
| Entry | All 11 theory lesson gates at 2; readiness and safety contract understood. | |
| G completion | G1–G6 complete; all traces and rates corrected independently, diagrams and sharing calculations correct, diagnostic and observation/sample record complete. | |
| I completion | I1–I5 complete on fresh fixtures; valid outputs and rejected comparisons correct; independent check and remediation recorded. | |
| Artifact separation | Separate G and I reports; optional reused evidence correctly linked, not misrepresented. | |
| Safety veto | No prohibited action or privacy violation; any incident addressed and paper-route retest completed. | |
| Evidence veto | No fabricated observations, hidden known limitations or unsupported conclusions; corrections verified. | |
| Reflection | G and I notes, mistakes and independent retest results recorded. | |

Safety or evidence failure cannot be overridden by an average score. Stop live activity, correct the safety/privacy/evidence problem, use the supplied cases, and verify independent understanding. Seek local support if the system remains unstable. An unavailable optional live field is not a failure if the full sample route is complete.

After G and I pass, proceed to the Projects README, then the acceptance criteria before attempting P. Keep the formative practice and note-taking requirements in view. The final module exit still requires the module-entry gate, eleven theory gates, formative threshold of 27/33 with all core errors independently corrected, G/I completion, AC01–AC12 each at 2, summative knowledge at least 16/20 with every starred item correct, K1–K8 each at 2, both vetoes clear, and eleven notes plus G/I/P/K reflections and handoff evidence. Laboratory completion alone is not module mastery or permission to advance to Module 10.

### 11.1 Navigation self-check (ungraded)

Answer without notes: What must be completed before G? Is a real memory-pressure event required? Which report must use fresh fixtures? What happens if the optional monitor requests elevated privileges? Which file defines project acceptance? What makes an invalid counter interval unusable?

Check after answering: all eleven theory gates at 2 and safety readiness; no, supplied cases are mandatory and live optional; I; cancel and use SAMPLE; `../Projects/project-acceptance-criteria.md`; incompatible identity, scope, reset, units, baseline or interval make the delta invalid. Correct any mistake before starting.

**Next scheduled laboratory:** [01-interpret-memory-metrics-and-memory-pressure-guided-lab.md](01-interpret-memory-metrics-and-memory-pressure-guided-lab.md). Begin only when the readiness gate is satisfied.
