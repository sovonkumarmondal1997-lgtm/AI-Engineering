# Assessed Project — Operating System Memory Management

**Parent module:** `09-Operating-System-Memory-Management/`  
**File:** `Projects/README.md`  
**Phase:** P — assessed practical project  
**Estimated focused study time:** 4–6 hours for the complete project, including review and correction. This is a planning estimate, not a deadline.  
**Required route:** supplied educational models and fictional case data; optional live observation is read-only, with no extra mastery credit.

[Module overview](../README.md) · [Learning notes](../learning-notes.md) · [Laboratory guide](../Labs/README.md)

## 1. Purpose and engineering context

You have studied how an operating system provides each process with an address space, maps pages to physical frames, handles faults, supports allocation and sharing, and accounts for memory use. In the guided laboratory (G), you practiced the methods with detailed guidance. In independent practice (I), you applied those methods to different inputs without copying the guided solutions. This project (P) assesses whether you can integrate those competencies into one reproducible engineering investigation.

**Project scenario (SAMPLE):** You are a junior engineer asked to investigate a fictional data-preprocessing worker that intermittently slows down and then fails. Your job is to prepare a memory-management review using supplied records, calculations, diagrams and evidence-based reasoning. The scenario contains host-level information, a memory-limited workload group, process observations and a reported failure. They describe different scopes. Your investigation must not assume that every metric reflects the same resource or that a slow worker automatically indicates exhaustion of host RAM.

The project is a small investigation, not a production incident response, an operating system implementation, a benchmark or a performance-optimization exercise. You will propose a safe, cause-specific next step and specify how an authorized future test could validate it. You will not perform the proposed intervention. You do not need to build a data pipeline, train a model, install a profiler, change a container limit, allocate test memory, or reproduce the failure.

### 1.1 Intended outcomes

By the end of the project, you should independently be able to:

- Inventory an environment and distinguish installed RAM, OS-visible usable memory, address-space capacity, process memory and group limits.
- Trace an educational virtual memory access, including address decomposition, translation cache behavior, permissions and fault classification.
- Explain the process memory layout, object lifetime, demand paging and different kinds of mappings using internally consistent diagrams.
- Account for private and shared resident pages and calculate how private copy-on-write (COW) changes the number of physical frames.
- Build a metric dictionary for Linux, Windows and macOS, distinguishing physical residency, commitment, cached memory, paging stocks and rates, and pressure indicators.
- Compute and interpret time-series measurements without crossing invalid identity, scope or workload boundaries.
- Separate an observed error, a plausible explanation, supporting evidence, missing information and a verified conclusion.
- Produce a readable, independently checked report, with source notes, uncertainty, a safety record and measurable validation conditions.

These are Stage 0 computer and operating system foundations. Their later use includes data worker memory budgeting, backend process sizing, ML inference worker memory accounting and infrastructure incident reasoning. Production tuning, programming-language profiling, container administration, GPU memory optimization and distributed orchestration are outside this project's scope.

## 2. Entry gate — verify readiness before starting

Completing the instructional files is not equivalent to mastering them. Use your own independent evidence from the lessons and laboratories. All eleven lesson gates must be at level 2, guided and independent work must be complete, core misconceptions must be corrected and both safety and evidence vetoes must be clear. If you have only read the answer keys, you have not completed the entry gate.

**Common mastery scale:** 0 = incorrect/unable; 1 = partial or completed with guidance; 2 = independently correct, justified and reproducible. Time spent, neat formatting or a high average cannot replace a missing core skill.

| Required lesson | Competency to bring into the project | Score (0–2) / evidence location |
|---|---|---|
| [01 — Physical versus virtual addresses](../01-physical-versus-virtual-addresses.md) | Address labels, capacity, maximum address and physical versus virtual width | |
| [02 — Process address spaces and isolation](../02-process-address-spaces-and-isolation.md) | Separate mappings, permissions, intentional sharing and process/thread distinction | |
| [03 — Pages, page tables, MMU and TLB](../03-pages-page-tables-mmu-and-tlb.md) | Quotient/remainder, VPN, PFN, offset, TLB state and valid physical address | |
| [04 — Page faults, demand paging and mapping](../04-page-faults-demand-paging-and-memory-mapping.md) | Legal nonresident access, illegal access and mapping axes | |
| [05 — Stack, heap, code and data](../05-stack-heap-code-and-data-segments-conceptual.md) | Region purposes, interval boundaries, two thread stacks and mappings | |
| [06 — Allocation, deallocation and object lifetime](../06-allocation-deallocation-and-object-lifetime-intuition.md) | Ownership ledger, reuse, mapped extent and physical residency | |
| [07 — Shared libraries and shared mappings](../07-shared-libraries-and-shared-memory-mappings.md) | Shared backing, synchronization, duplicated versus unique memory | |
| [08 — Swap, pagefile and memory pressure](../08-swap-pagefile-and-memory-pressure.md) | Capacity, occupancy, activity, reclamation and interval-based pressure | |
| [09 — Resident memory, virtual memory and page cache](../09-resident-memory-virtual-memory-and-page-cache.md) | RSS/PSS/USS, metric scope, cache types and platform definitions | |
| [10 — Copy-on-write](../10-copy-on-write-and-memory-sharing-awareness.md) | First versus repeated private writes, frame counts and logical privacy | |
| [11 — OOM failures and safe diagnosis](../11-out-of-memory-failures-and-safe-diagnosis.md) | Resource-domain diagnosis, evidence strength and safe validation | |

| Additional readiness check | Required evidence | Your status |
|---|---|---|
| Prior module readiness | Module 00–08 prerequisite skills and Module 09 entry diagnostic, including all core items | |
| Guided laboratory G | [G1–G6](../Labs/01-interpret-memory-metrics-and-memory-pressure-guided-lab.md): complete, correct, verified worksheet; corrections independently retested | |
| Independent laboratory I | [I1–I5](../Labs/02-independent-practice-and-evidence.md): distinct worksheet, each gate at level 2 | |
| Safety | No unresolved safety or privacy violation; can state stop conditions | |
| Evidence integrity | No fabricated or misclassified observations; corrections and unknowns documented | |
| Independent work | Can reconstruct a trace, a sharing ledger and an interval calculation from new data | |

If a check is incomplete, return to that lesson or laboratory, solve a fresh input and record the result in [learning-notes.md](../learning-notes.md). Do not start P simply because a total score is high. Optional live observation is never an admission requirement. If the relevant metric is unavailable, demonstrate the competency with the supplied sample.

## 3. Project directory and study order

The original project directory is unchanged. It contains exactly these three curriculum files:

```text
Projects/
├── 01-interpret-memory-metrics-and-memory-pressure.md
├── README.md
└── project-acceptance-criteria.md
```

The numeric project filename identifies the practical project. Alphabetical directory order does not specify the order of study. Use the following sequence instead.

| Order | Curriculum file | Purpose and expected action |
|---:|---|---|
| 1 | `README.md` (this file) | Verify entry, understand project scope, choose the sample or sample-plus-observation route and prepare an evidence structure. |
| 2 | [project-acceptance-criteria.md](project-acceptance-criteria.md) | Read all AC01–AC12 requirements, scoring rules and vetoes before starting. |
| 3 | [01-interpret-memory-metrics-and-memory-pressure.md](01-interpret-memory-metrics-and-memory-pressure.md) | Complete the six assessed tasks P1–P6 using its exact supplied fixtures; record an independent submission draft before opening its answer key. |
| 4 | Return to [project-acceptance-criteria.md](project-acceptance-criteria.md) | Review your draft against every criterion, independently verify the mathematics and revise deficient work. |
| 5 | [learning-notes.md](../learning-notes.md) and [practice-questions.md](../practice-questions.md) | Record project reflection, correction/retest history and any outstanding formative practice. |
| 6 | [module-review-and-mastery-check.md](../module-review-and-mastery-check.md) | Complete the separate exit knowledge and fresh practical assessments after meeting all project gates. |

At this stage of sequential curriculum development, the two other project files and the final module practice/review files are scheduled targets. A navigation link to a scheduled file identifies its prescribed path, not proof that it has already been delivered. Do not invent its contents. Use the module development sequence to obtain it before attempting that stage.

```text
G: guided methods and checked corrections
       ↓ entry gate: eleven lesson scores + G complete
I: independent calculations and evidence on fresh fixtures
       ↓ all core skills at level 2; no veto
P preparation: this README → acceptance criteria
       ↓
P1–P6: independent report draft → second-method verification
       ↓
AC01–AC12 review → remediate and retest where needed
       ↓ all twelve at level 2; both vetoes clear
K: separate final knowledge and fresh practical assessments
       ↓ only after all module exit gates
Module 10 readiness
```

### 3.1 Project time and work planning

The following suggested allocation is part of the existing 4–6 focused hour project budget, not an additional requirement. Take breaks; do not stretch the optional monitoring time to match the study duration.

| Work block | Suggested minutes |
|---|---:|
| Read criteria, plan scope and evidence | 20–30 |
| P1 and P2 — address trace, diagrams and lifetime | 55–80 |
| P3 — resident accounting and COW | 30–45 |
| P4 — host/group timeline and plots | 50–75 |
| P5 — alternate diagnoses | 25–40 |
| P6 — observation/sample equivalence, conclusion and review | 60–90 |
| Total | 240–360 (4–6 hours) |

Remediation may require additional study. Do not rush the verification to meet the estimate.

## 4. Required resources and route selection

| Resource | Requirement and purpose | Limitation or fallback |
|---|---|---|
| Paper and pencil or an ordinary document | Required for the report, diagrams and intermediate calculations | No special diagramming software required |
| Calculator | Optional arithmetic verification and unit conversion | A second manual method is equally valid |
| Supplied P fixtures | Required for P1–P5 and sample-equivalent P6 | Do not substitute G/I fixtures or actual production logs |
| Educational paging model E | Required for P1 and the relevant P2 diagrams | A hand-drawn page table is the simulator; no executable simulator or hardware inspection |
| Existing OS utility | Optional for P6 read-only observation | Not needed for any core task; use samples if unavailable or unsafe |
| Technical documentation | Source register for definitions and checking | Record section, version when relevant and accessibility; never invent a citation |

No additional hardware, cloud subscription, paid utility, scripting language, Linux administration knowledge, GPU, model-serving framework or privileged account is required. You can complete the entire project offline with the supplied cases and already available learning materials; mark references not accessible and verify them when possible using the prescribed source register. There is no required cloud spend.

**Route A — SAMPLE/MODEL (complete default route):** solve P1–P5, use the six P4 observations as the P6 sample route, label all inputs honestly, independently check the results and produce the same assessed report. A sample has no live OS version, actual PID or actual monitoring utility; record the fictional platform, fixture and relevant documented metric definitions. Do not invent a tool version or claim that a benchmark ran.

**Route B — SAMPLE/MODEL plus optional LIVE:** complete the same required tasks and add a bounded read-only observation appendix, only if your environment is safe and authorized. You may reuse a relevant, accurately labeled earlier safe session's observations with their true dates and limitations; identify the provenance and do your own P analysis. Never relabel them as a new observation. A new live session is not necessary. If the appendix cannot be completed, Route A satisfies the same assessed competency. Neither route permits copying the laboratory solution as project evidence.

## 5. Safety, resource limits and privacy (mandatory)

Read the complete [lab safety and compatibility guide](../Labs/README.md) before any live action. The following contract applies equally to G, I, P and final mastery. The sample route involves no system inspection or workload execution. All proposed mitigations in the report are proposals, not permission to implement them.

### 5.1 Before, during and after optional observation

| Boundary | Required behavior |
|---|---|
| Authorization | Observe only a stable personal/authorized environment; cancel any elevated-access prompt; use SAMPLE if organizational policy or scope is uncertain. |
| Headroom | Do not launch a disposable app if available memory is below 512 MiB, availability is unclear or memory pressure exists. This is a conservative course safety threshold, not a universal health rule or a guarantee above it. |
| Platform checks | On Windows avoid operation near the system commit limit. On macOS require green pressure and adequate headroom, otherwise use SAMPLE. |
| Tools/processes | One built-in monitor or ordinary shell route; at most one disposable blank learner-owned text editor if safe. No new workload batches, threads, process farms or profiling tools. Existing OS/tool overhead is not controlled by the lesson. |
| Duration | Five observations spaced 10 seconds apart, at most 60 seconds per series, at most two series per session, at most 15 minutes total per session. Record actual timestamps. Do not extend monitoring because a desired effect was absent. |
| Resource payload | Intentional test payload allocation = 0 B; intentional swap activity = 0; test-file size = 0 B. No stress, network transfer or test-file writes. Ordinary app/monitor RAM and CPU overhead is not a hard enforced cap. |
| Stop conditions | Stop at pressure warnings, unexpected resource decline, degraded responsiveness, tool hang, access denial or uncertainty about privacy or authorization. Do not attempt to create a pressure signal. |
| Cleanup | Close only the disposable owned blank app normally (no valuable unsaved data); close the monitoring view or interrupt only your own observation command. No force-termination, process priority changes or reboot for this exercise. |
| Escalation | If the machine becomes unstable, cease the lab, preserve important work if safe, seek local authorized support and complete the paper route instead. |

**Prohibited:** deliberate OOM, memory stress, induced paging/thrashing, recursive or excessive allocation, intentionally leaking memory, real fork stress tests, reading arbitrary addresses, real page tables, `/proc/pagemap`, memory dumps, private process contents, restricted mappings, forced termination, modifying cgroup limits, swap or pagefiles, dropping caches, changing overcommit, page size, kernel/driver settings, or weakening memory protection. No privileged commands. Do not inspect unrelated applications, confidential files, production workloads or other users' information.

### 5.2 Privacy and scope

Use aliases such as H, G1, G2, W1, W2, A and B. In the project fixture these are invented names; in optional observation choose neutral aliases without retaining real PIDs, user/account names, hostnames, file paths, raw addresses, command-line arguments, environment variables, credentials, memory contents or unrelated screenshots. Check identity locally, record only the anonymous continuity result. If a permitted view displays unrelated information, transcribe only the required aggregate fields. Store any legitimate evidence privately under your own applicable data policy; do not upload raw system output. Do not retain or share restricted content. If a field is unavailable, record UNKNOWN and why; use the supplied case instead. A privacy breach or other safety failure blocks advancement even if the mathematics is correct.

## 6. Shared mathematical and architectural contracts

Keep all models independent. The fictional project host H and the small paging model E represent different educational purposes. The 4 KiB page-based accounting cases are likewise separate from E. A 64-bit processor does not imply that every 64-bit virtual address is valid or that physical RAM equals theoretical address-space size.

| Model/quantity | Contract |
|---|---|
| E | Byte-addressed, 16-bit VA (0x0000–0xFFFF), 15-bit PA (0x0000–0x7FFF), 32 KiB modeled RAM, 256 B pages/frames |
| Address fields | 8 VPN bits, 8 offset bits, 7 PFN bits; 256 virtual pages and 128 physical frames |
| Access | One byte in user mode; R/W/X logical permission; unspecified VPN unmapped; NR means legal mapped page without a resident frame if requested access is permitted |
| TLB | Keyed by process identity plus VPN in E; starts empty in P1; populate only on permitted resident lookup; permission still checked on hits; invalidate after changed mappings before reuse |
| Exclusions in E | Single-level abstract table, no aliases within one process, huge pages, ASLR, kernel mappings or dirty/accessed accounting unless specified; no modeled timing or eviction policy |
| Larger page models | Follow P3's explicit 4 KiB assumptions, resident pages, no extra metadata/other references as stated; do not apply E's 32 KiB capacity |
| Host H | A fictional Linux-like host: use its separately supplied physical/usable sizes, page unit, swap and group limits in P1/P4 |
| Units | B, KiB = 1024 B, MiB = 1024 KiB, GiB = 1024 MiB; GB = decimal 10^9 B; preserve tool units when unknown |

### 6.1 Calculation toolkit (method, not the project answer key)

Use this reference to plan work. Derive and show every intermediate calculation in your own report. Do not open the numbered project's solution key until after your independent draft is complete.

| Calculation | Definition under the stated assumptions |
|---|---|
| Byte-addressed capacity | `2^n B` for n independent usable address bits; maximum unsigned address `2^n − 1` |
| Address decomposition | `VPN = floor(V/P)`, `offset = V mod P`; for powers of two, offset bits `log2(P)` |
| Valid physical address | `PA = PFN × P + offset` only for a permitted resident access; no PA for PERM, NR or UNMAPPED at that step |
| Region length | `end − start` for a half-open interval `[start,end)`; divide by page size only where aligned and appropriate |
| Allocator ledger | `live + reusable = arena` in the no-overhead, fully resident example; no automatic equality with actual process RSS |
| RSS/PSS/USS (model) | Count each mapped resident page for RSS; apportion a shared page among its mapping count for PSS; count exclusively mapped pages for USS; assumptions exclude aliases/other mappings |
| Unique modeled resident bytes | Count distinct physical frames once, multiply by page size; under the simple complete population assumptions, sum PSS equals this total |
| Available/non-free fraction | `100 × available / usable`; `100 × (usable − free) / usable` (different metrics) |
| Swap occupancy | `100 × occupied / configured swap` when denominator is positive; zero configured swap does not define a percentage |
| Paging rate | `(counter_end − counter_start) × accounting page KiB / elapsed seconds`; in/out separately; same counter scope and unit |
| PSI interval fraction | `100 × delta_some_total_µs / (elapsed_seconds × 1,000,000)`; a time fraction, not a RAM fraction |
| Group utilization/headroom | `100 × current / limit`, `limit − current` for a finite positive supplied limit; arithmetic headroom is not an allocation guarantee |
| Process trend rate | `(value_end − value_start) / elapsed_seconds`; only comparable values from the same process identity and metric |
| Commitment | `100 × charge / limit` and `limit − charge` on Windows using matching system commit units; not a RAM utilization calculation |

Verification method: recombine VPN and offset to recover the original VA; for permitted accesses recombine PFN and offset to recover PA and check bounds. Use independent count of frames for sharing, compare ledger balances for allocation, and multiply a calculated interval rate by duration to recover its original delta. Preserve full precision until final rounding, and specify the unit and denominator for each percentage. No valid measurement implies no invented zero; use an explicit missing or invalid marker.

Small example unrelated to P (MODEL/CALC): in E, take a permitted resident read of VA `0x0412` with PFN `0x03`. `0x0412 = 1042 = 4 × 256 + 18`, so VPN = `0x04`, offset = `0x12`. PA = `3 × 256 + 18 = 786 = 0x0312`. This independently recovers the same low byte, and PA lies in the 15-bit range. The example demonstrates the checking method, not a hardware observation or a P1 answer. For a 5 s same-scope interval in a separate fictional 4 KiB counter model, a 20-page increase corresponds to `20 × 4 / 5 = 16 KiB/s`; checking `16 × 5 / 4 = 20` recovers the count. These invented examples are not learner performance evidence.

## 7. Task navigation — P1 through P6

The numbered project file is the authoritative task sheet for exact inputs, diagrams and case questions. Do not solve a different scenario as a substitute. Use the following map to organize the report and identify the required outputs before opening that file.

| Task | Scope and expected deliverables | Relevant acceptance criteria (orientation) |
|---|---|---|
| P1 — Inventory and translation contract | Inventory H; distinguish E; complete all ten ordered one-byte access rows; record lookup state, permission, PA or failure and independent verification. | AC01, AC02, AC03 |
| P2 — Architecture and lifetime | Three distinct diagrams: two processes/translation/protection and shared IPC; fault resolution; regions/ownership including two thread stacks. Explain mapping axes and synchronization; complete the arena ledger and ownership reasoning. | AC03, AC04 |
| P3 — Resident accounting and COW | Four-process library sharing and separate two-process COW exercise; RSS/PSS/USS per process, unique frame counts, summed RSS, double counting, first/repeated-write diagram and memory-budget implications. | AC05, AC06 |
| P4 — Host and workload-group timeline | Six-point input table, scope dictionary, stock fractions, host interval rates, group headroom/fractions, valid worker RSS rates and invalid comparisons; host availability plot, separate group current/limit plot, worker series ending at disappearance, reported event annotations and scoped diagnosis. | AC06, AC07, AC08, AC09 |
| P5 — Counterfactual diagnosis | Four separate Windows, macOS, device-memory and retention cases. Distinguish evidence, plausible constraint, alternatives, missing confirmation, safe proposal and future validation. | AC06, AC09, AC10 |
| P6 — Reproducibility and handoff | Required sample route (P4 six points) or additional safe optional observation (five points); provenance, source notes, comparison limits, independent verification, conclusion, cleanup and handoff. | AC01, AC10, AC11, AC12 |

The crosswalk is navigational; multiple tasks contribute to each criterion. Only the dedicated acceptance-criteria file defines the complete assessment contract. Do not treat a single checked task as passing its associated criteria automatically.

### 7.1 How to separate host, group and process evidence

```text
Fictional host H — usable RAM, free/available, swap, host PSI
    └── Workload group G — charged memory and configured group limit
          └── Worker W — process virtual size and resident metrics

E — separate paper translation model (not a measurement of H)
4 KiB sharing model — separate physical-frame ledger (not H's actual pages)
```

A host stock measures the OS-visible environment, which may itself be a VM; a group measurement has its own resource-accounting rules and can include more than user-space resident pages; a process resident measure can include shared pages. They are not components of a single additive table. Group usage is not the sum of process RSS. An OOM-kill counter counts events in its documented scope; it cannot name the worker by itself or prove the exact trigger. The fictional error record and time points must remain separate evidence from your hypotheses. A changed worker/group identity can invalidate a process/group delta even when the host series remains valid. A changed workload can invalidate a performance comparison even when units and timestamps match. Use the scope and workload notes provided in the numbered project file.

### 7.2 Metric dictionary — prepare before calculating

Make a dictionary in your report with exact field labels, scope, type (stock, cumulative counter, rate or composite indicator), units, source, and what the field cannot establish. The following is a guide to the concepts, not actual measurements.

| Concept | Applicable metric examples | Interpretation boundary |
|---|---|---|
| Virtual extent | Linux VmSize/VSZ | Not current RAM or exact commitment |
| Resident process memory | Linux RSS/VmRSS, Windows Working Set | Shared pages may be counted for multiple processes; Windows working set describes pageable residency and excludes some allocations |
| Proportional/unique resident accounting | Linux PSS; conceptual USS (private resident approximation) | Not exact total host usage or guaranteed reclaim on exit; detailed accounting has limitations |
| Physical memory | Linux MemTotal/MemFree/MemAvailable | Available is an estimate, not guaranteed free RAM; cache fields can overlap |
| File cache | Linux Cached and related fields; macOS Cached Files | Reclaimability varies; not CPU cache, TLB, device buffer or application cache |
| Swap | Swap total/used; Linux pswpin/pswpout cumulative counts | Occupancy is a stock, activity is an interval measure; hard faults are not all pagefile reads |
| Pressure | Linux PSI some/full; macOS Memory Pressure | PSI represents stall time in its measured scope; macOS graph is a separate OS indicator, not convertible to PSI from the supplied fields |
| Commitment | Windows system Committed charge/limit, process private committed memory | Not working set or actual bytes currently in the pagefile |
| Group resources | Linux cgroup v2 memory.current/max/events | Scope and hierarchy matter; `oom_kill` increase is not proof of a particular worker or trigger |
| Device memory | GPU/VRAM allocation error and device capacity | Different resource domain from host RAM; integrated/unified memory requires platform context |

If a field is unavailable in a given OS, do not invent an equivalent. Keep the sample's platform assumptions and preserve the exact tool label in any actual observation.

## 8. Optional observation — navigation and compatibility

Follow the detailed, prewritten instructions in the [guided laboratory](../Labs/01-interpret-memory-metrics-and-memory-pressure-guided-lab.md) and the [lab README](../Labs/README.md). The full sample route is sufficient. These notes describe how to select a route, not an additional monitoring experiment.

| Environment | Approved choice if already available and permitted | Fields to interpret or mark UNKNOWN |
|---|---|---|
| Windows desktop | Task Manager, Performance > Memory; Details for only the owned sample process. Resource Monitor Memory tab may be used instead, not concurrently. | Available, installed/usable labels if known, Committed x/y, exact Working set or Commit size label if exposed; hard faults are not necessarily pagefile reads. |
| macOS | Activity Monitor, Memory pane | Physical Memory, Memory Used, Cached Files, Swap Used, Wired/Compressed/App Memory when shown and pressure graph. No forced quit. |
| Linux desktop | Existing System Monitor | Use exact metric labels; implementation and access vary. |
| Linux ordinary shell | Only the prewritten read-only route from the guided lab, if you have prior safe-tooling readiness | `free`, base page size, selected `/proc/meminfo`/`/proc/vmstat` fields, optional PSI and own-shell aggregate stats; no raw mapping data. |
| Unsupported or restricted environment | Supplied P4/P5 datasets | Complete every required calculation, source note and interpretation; mark live fields UNKNOWN or not attempted. |

`free` and `vmstat` may not be installed on minimal Linux systems; do not install anything for P. The first `vmstat` rate report may be averaged since boot; later rate reports use the sampling period, while stock fields are instantaneous. Use the tool's documented definition and units; do not compare boot averages to interval rates. Linux `/proc` access, PSI and aggregation availability depend on kernel and permissions. A VM/container's reported system counters may refer to a wider scope than its enforced memory limit. Do not try to discover private group limits or escalate privileges. Windows/macOS views may differ by release. No claim that every named metric is exposed by default. The sample route avoids all these dependencies.

### 8.1 Observation record (blank, if used)

Record date, relative time or timestamp, OS/version, tool/metric definition, scope, workload, identity continuity, units and limitations; avoid actual identifiers. Complete the supplied-data timeline regardless of whether you add a LIVE appendix.

| Time | Scope / alias / identity continuity | Physical total label + unit | Available/free label + unit | Process resident label + unit | Virtual/commit label + unit | Swap stock label + unit | Activity/pressure label + unit | Workload / limitations |
|---|---|---|---|---|---|---|---|---|
| t0 | | | | | | | | |
| t10 | | | | | | | | |
| t20 | | | | | | | | |
| t30 | | | | | | | | |
| t40 | | | | | | | | |

This is a blank worksheet, not reported system output. With Route A, reference P4's six points and P5 where relevant; fill the analogous fields from the samples and identify unavailable ones. For every interval check elapsed time, identical metric definitions, accounting unit, reset status, source scope, workload and identity as applicable. Record normal cleanup for real observation, or “sample route; no live action or cleanup required” if true. Do not claim the optional session was executed merely because the steps were read.

## 9. Required report and evidence organization

Produce **one distinct assessed P report**, on paper, in Markdown or an ordinary document, with all calculation sheets and diagrams embedded or stored privately as appropriate. Do not add required curriculum-tree files, folders, scripts or datasets. The following headings are suggested internal report sections, not new filenames. You may use the project area of [learning-notes.md](../learning-notes.md) for the learner-owned reflection and reference to your report. Preserve the original instructional files.

| Report section | Minimum evidence |
|---|---|
| Cover / context | Date or attempt ID, fictional investigation scope, selected route, assumptions, independent-work declaration and safety preflight |
| Inputs / definitions | Exact P1–P5 supplied tables or clear references to rows; model E contract; host/group/process separation; metric and unit dictionary |
| P1 trace | Ordered address/permission table, intermediate arithmetic, TLB state and boundary checks; no PA for unresolved/denied access |
| P2 diagrams and ledger | Three required diagrams; region labels, permissions, backing relationships and ownership ledger; explain state changes |
| P3 resident accounting | Library and COW frame ledgers, per-process metrics, unique memory comparison, first/repeated write explanation |
| P4 timeline | All required fractions and valid rates, separate plots and reported-event annotations, rejected comparisons with reasons |
| P5 comparison | Four distinct case analyses with evidence and alternative hypotheses |
| P6 evidence and verification | Sample-equivalent record or optional live appendix, source notes, second-method checks, discrepancies, correction and retest history, cleanup |
| One-page conclusion | What happened in the fictional case; strongest scoped hypothesis; what is not yet proven; safe proposed mitigation and future test conditions; limitations and downstream handoff |
| Assessment | AC01–AC12 scores with evidence locations and both veto outcomes, based on your actual work |

A plot may be hand-drawn, not software-generated. Label axes with time and units, show the group cap, stop W1's series when it is absent, distinguish G1 from G2, and annotate reported events without asserting an unverified causal chain. Do not connect measurements across a discontinuity as though they describe the same entity. A new baseline is not a matched before/after performance result. A missing value is not zero.

### 9.1 Evidence classification and source integrity

| Label | Meaning | Example of appropriate use |
|---|---|---|
| THEORY | Documented technical mechanism | How a TLB or copy-on-write works |
| MODEL | Explicit educational architecture or assumptions | E page table, idealized resident frame set |
| CALC | Arithmetic derived from identified inputs | Page counts or interval rates computed from SAMPLE data |
| SAMPLE | Invented case, table or error record supplied for learning | P4 host timeline and fictional worker error |
| LIVE | Actually observed by the learner in authorized conditions | Transcribed non-identifying monitor value with time and scope |
| UNKNOWN | Not observed, unavailable or not reliably established | Missing process identity confirmation or unavailable live PSI |

Use these labels at input and result level. A value calculated from a sample is CALC (from SAMPLE); it is not LIVE. Source documentation supports the meaning of a field, not the authenticity of an invented timeline. If source access is partial or a version differs, document the limitation. Do not substitute a guessed number, a generated screenshot or an expected answer for real evidence. No claim of real incident causation or remediation effectiveness is possible from the fictional scenario alone.

### 9.2 Reusable diagnostic and review worksheets

Use one incident entry for P4 and separate entries for each of the four P5 cases. These blank templates are part of the report organization, not completed examples.

| Observation / source and time | Scope and identity | Hypothesis / confidence | Supporting evidence | Alternative and contrary evidence | Missing confirmation | Safe proposal | Future success criteria |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

Evidence quality generally increases from guess, to snapshot, to consistent trend, to matching authorized error/event with resource scope and identity. Even strong evidence does not authorize system modifications. To confirm a cause, correlate the actual failure, affected identity and resource constraint and rule out credible alternatives. In the fictional case, explicitly state any missing confirmation. Future validation is separate: require an authorized bounded test with matched logical output and workload, lower appropriate memory peak, no relevant new failure events, acceptable latency and preserved correctness. A smaller batch may change throughput or runtime; do not claim measured improvement without a comparable result.

| Check / task | First calculation or inference | Independent method | Agreement or discrepancy | Corrected result / reason | Fresh retest date / evidence |
|---|---|---|---|---|---|
| | | | | | |

First attempt all tasks independently, then use the key as a check rather than the source of your calculations. Verify each mathematical result using a second arithmetic route or physical frame ledger; cross-check that no metric's definition, scope or unit changed. When a result disagrees, preserve the original error, state the correction, and redo the competency on fresh inputs. Do not overwrite mistakes to create a false first-pass record.

## 10. Source register and verification practice

Use the module roadmap's reference IDs consistently with prior lessons and labs. The following links identify technical reference families, not sources of the fictional inputs. Choose the relevant section for each claim and record actual reading status. A link in a register does not prove that you read it. If unavailable, mark partial/inaccessible, use the supplied concept notes, and resolve material uncertainties before asserting a conclusion.

| Source ID | Reference and target use |
|---|---|
| R01 | [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/) — virtualization, paging and free-space management |
| R02 | [Linux memory management concepts](https://docs.kernel.org/admin-guide/mm/concepts.html) — demand paging, reclaim, caches |
| R03 | [Linux page tables](https://docs.kernel.org/mm/page_tables.html) — translation and PFN; E is an artificial model |
| R05–R06 | [mmap(2)](https://man7.org/linux/man-pages/man2/mmap.2.html), [fork(2)](https://man7.org/linux/man-pages/man2/fork.2.html) — mappings and Linux COW |
| R07 | [free(1)](https://man7.org/linux/man-pages/man1/free.1.html) — total, free and available definitions; version-specific used field |
| R09 | [malloc(3)](https://man7.org/linux/man-pages/man3/malloc.3.html) — allocator and failure concepts |
| R10 | [Python design FAQ](https://docs.python.org/3/faq/design.html) — runtime-specific memory management awareness |
| R11 | [Linux proc documentation](https://docs.kernel.org/filesystems/proc.html) — resident/proportional accounting and meminfo |
| R12 | [Pressure Stall Information](https://docs.kernel.org/accounting/psi.html) — stall fractions and cumulative totals |
| R13 | [Control group v2](https://docs.kernel.org/admin-guide/cgroup-v2.html) — memory scope, limits and event counters |
| R14 | [Windows virtual address spaces](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/virtual-address-spaces), [page state](https://learn.microsoft.com/en-us/windows/win32/memory/page-state) — address range, reservation and commitment |
| R15–R16 | [Windows working set](https://learn.microsoft.com/en-us/windows/win32/memory/working-set), [page files](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/introduction-to-the-page-file), [process memory counters](https://learn.microsoft.com/en-us/windows/win32/api/psapi/ns-psapi-process_memory_counters_ex) — residency, commitment and private memory |
| R17 | [Apple Activity Monitor memory](https://support.apple.com/en-au/guide/activity-monitor/-actmntr1004/mac) — pressure, swap, compression; direct regional pages may be rate-limited |
| R18 | [vmstat(8)](https://man7.org/linux/man-pages/man8/vmstat.8.html) — sampling and rate-report differences |
| R19 | [Linux overcommit accounting](https://docs.kernel.org/mm/overcommit-accounting.html) — policy-specific allocation commitments |
| R21 | [getpagesize(2)](https://man7.org/linux/man-pages/man2/getpagesize.2.html), [proc_vmstat(5)](https://man7.org/linux/man-pages/man5/proc_vmstat.5.html) — base page size and Linux counter names |
| R23 | [Windows performance troubleshooting](https://learn.microsoft.com/en-us/troubleshoot/windows-server/performance/troubleshoot-performance-problems-in-windows) — diagnostic orientation only; no production collectors or intervention |

| Claim/task | Source ID, link and section | Relevant version/date if known | Access status | Definition or limitation in own words |
|---|---|---|---|---|
| | | | | |

The full reference register remains in the supplied roadmap. Do not require reading every specification or running documentation commands. The report's technical notes should be concise and traceable. Advanced architecture-specific and runtime behavior is deferred.

## 11. Acceptance and review workflow

Read [project-acceptance-criteria.md](project-acceptance-criteria.md) before P. The table below is a tracking index aligned to the original twelve criteria, not a replacement for the complete rubric. Evaluate after the independent draft, source review and correction. Scores remain blank until you have actual work to assess.

| Criterion | Evidence focus | Score (0–2) | Evidence / correction |
|---|---|---|---|
| AC01 Environment & safety | Scope, inventory, preflight, route, cleanup | | |
| AC02 Address math | Ten trace rows, permissions, boundary, two verification methods | | |
| AC03 Architecture | Three complete diagrams, legitimate sharing, two stacks | | |
| AC04 Mapping and lifetime | Mapping axes, faults, ledger, ownership/residency distinctions | | |
| AC05 Sharing accounting | RSS/PSS/USS, unique frames, distinct COW writes and assumptions | | |
| AC06 Metrics and units | Platform definitions, cache/commit and compatible denominators | | |
| AC07 Pressure calculations | All six stock/headroom rows and five valid host intervals; identity rejection | | |
| AC08 Trend analysis | Scoped plots, W1 valid rates, no false new-worker comparison | | |
| AC09 Diagnosis | All P4/P5 evidence, alternatives, missing confirmation, no overclaim | | |
| AC10 Safe mitigation | Scoped proposal and future authorized verification, no intervention | | |
| AC11 Observation/evidence | Sample or optional LIVE equivalence, provenance, privacy and unknowns | | |
| AC12 Communication/review | Readable reproducible report, sources, corrections, handoff | | |
| Safety veto | No unauthorized, privileged, privacy-invasive or destabilizing action | Pass / fail | |
| Evidence veto | No fabricated or misclassified observations, concealed limitations or unsupported certainty | Pass / fail | |

**Mandatory project gate:** all twelve criteria individually at level 2, with both vetoes clear. A 0 or 1 must be remediated; 23/24 is not sufficient. These are instructional criteria, not a professional certification. Optional live observations carry no additional credit. Do not grade the author's example, the supplied answer key, a classmate's work or prior G/I output as your own P submission.

If a core item is incorrect, return to the relevant lesson and G/I method, change the numbers or obtain an equivalent fresh fixture, attempt it independently without the key, then record reasoning, calculation and retest result. Retain the original report and revision date in your private learning record. A safety or evidence veto is not repaired by averaging scores: stop unsafe actions, remove exposed evidence from the submission, seek appropriate local support where needed, correct the record, and re-evaluate using the paper route. Do not fabricate a successful retest. Use your learning notes for next-day and one-week recall.

## 12. Final project readiness and handoff checklist

- [ ] All eleven lesson gates at level 2; G and I independent work complete, safety and evidence vetoes clear.
- [ ] Read the full project acceptance criteria before beginning the project.
- [ ] Completed a distinct independent P1–P6 report using exact P inputs, not copied G/I answers.
- [ ] Included all required diagrams, trace rows, accounting and timeline calculations, plots, scope and metric definitions.
- [ ] Rejected invalid intervals/identity comparisons, separated observation and hypothesis, handled all P5 cases and stated missing confirmation.
- [ ] Proposed safe, scoped mitigation and future validation; did not change settings or reproduce failure.
- [ ] Sample-equivalent P6 evidence complete; any optional live observations genuinely observed, safe, bounded and redacted.
- [ ] Source links and reading/access status recorded; calculation verification and corrections complete; one-page conclusion and handoff prepared.
- [ ] AC01–AC12 each independently at level 2; both mandatory vetoes clear.
- [ ] Completed project reflection in `learning-notes.md`; any formative gaps remediated.

Project completion is not final module completion. After the project gate, follow [module-review-and-mastery-check.md](../module-review-and-mastery-check.md) for the separate knowledge and fresh practical assessments. The full exit contract includes the entry diagnostic, eleven theory gates, formative score of at least 27/33 plus core remediation, complete G/I evidence, twelve project criteria at 2, knowledge score of at least 16/20 with every starred item correct, K1–K8 individually at 2, complete learning-note reflections and clear safety/evidence vetoes. Do not advance to Module 10 until all required gates are met.

**Next file in the project learning sequence:** [project-acceptance-criteria.md](project-acceptance-criteria.md). Read the assessment contract first, then perform the numbered project. Do not open the project answer key before recording your independent submission draft.
