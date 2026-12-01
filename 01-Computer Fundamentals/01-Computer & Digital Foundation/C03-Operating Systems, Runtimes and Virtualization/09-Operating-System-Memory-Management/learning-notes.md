# Learning Notes — Module 09: Operating System Memory Management

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `09-Operating-System-Memory-Management/`  
**File:** `learning-notes.md`  
**Role:** Learner-owned reasoning, evidence and remediation log.

## 1. How to use this file

This is your working notebook, not a replacement for the lessons or a completed answer sheet. Every response field is intentionally blank. Write in your own words after studying the corresponding file. A delivered lesson, copied diagram, or read answer key does not establish your competence.

Start with [README.md](README.md), complete its entry diagnostic and verify the prior Modules 00–08 gates. Set up this log before lesson 01. Study topics 01–11 in numerical order; revisit 07–09 while studying 10. Use [practice-questions.md](practice-questions.md) throughout. After theory, complete the guided lab (G), independent lab (I), assessed project (P), and fresh mastery tasks (K) in the order given in the README.

For each lesson:

1. Recall prerequisites without notes; record gaps.
2. Study the lesson and explain its mechanism in your own words, including why it matters.
3. Draw one annotated diagram or write one labelled formula; identify assumptions and what the representation does not claim.
4. Hand-work one example with intermediate steps and units. Check independently by a reverse calculation, a second ledger, or another justified method.
5. Explain a boundary or error case, one downstream engineering use, and one unresolved question (or explicitly state none after review).
6. Record the source ID and section actually consulted. Complete an independent lesson-gate attempt without the key. Log mistakes, corrections and a fresh retest.
7. Revisit the topic the next day and after one week. Explain without notes before comparing against your earlier entry. Time spent is not a substitute for mastery.

Use `M` for independently master and demonstrate, `A` for explain at awareness depth, and `D` for deferred implementation. Do not turn deferred work into a lab. This module concerns OS memory management, not a repeat of Module 05 hardware memory architecture or a kernel-development course. No programming, GPU hardware or administrative access is required.

## 2. Safety, notation and evidence rules

The full safety contract is in [README.md](README.md) §6 and the roadmap §4.2. Default to paper and supplied cases; live observation is optional and earns no additional mastery credit. Use only permitted read-only built-in views, never elevated access. Do not deliberately allocate memory, exhaust RAM, induce OOM, force paging, inspect arbitrary memory/page tables, collect dumps, change swap/cache/kernel/security settings, or terminate other processes. Do not capture actual memory addresses, PID dumps, command-line arguments, paths, usernames, credentials, environment variables or private content. Use aliases A/B and scope labels instead.

For the optional route, follow the lab instructions and preflight: one monitor and at most one disposable blank owned app; five samples 10 seconds apart, at most two series (≤60 seconds each), total session ≤15 minutes. No test payload allocation, intentional swap or test-file writes (all zero); normal tool overhead is not hard capped. Choose SAMPLE if headroom is unclear, available memory is below 512 MiB, Windows commit is near limit, macOS pressure is not green or policy forbids observation. Stop on privilege prompts, warnings, falling resources or degraded responsiveness. Close only your blank owned app normally. Do not attempt to reproduce an incident.

| Label | Meaning |
|---|---|
| THEORY | Explanation of a mechanism. |
| MODEL | Stated simplified architecture and assumptions. |
| CALC | Your arithmetic or derived quantity; record its underlying input provenance. |
| SAMPLE | Supplied or explicitly invented educational data, not measurements. |
| LIVE | Actually observed by you in an authorized safe environment. |
| UNKNOWN | Unavailable or not verified; state why. |

A calculation from a sample remains CALC based on SAMPLE, never LIVE. If a field cannot be observed, mark UNKNOWN and use the supplied case for equivalent mastery. Record OS, version/tool, scope, timestamp or relative time, interval, units, workload, metric definition and limitations for relevant observations. Never invent missing values or combine incompatible counters.

Use the shared educational model E from README §5 and roadmap §4.1: byte addresses, 16-bit virtual addresses, 15-bit physical addresses, 256 B pages/frames, 64 KiB virtual extent, 32 KiB modeled physical RAM. VPN = virtual page number; PFN = physical frame number; PA = physical address; V = virtual address; P = page size in bytes. `VPN = floor(V/P)`, `offset = V mod P`, `PA = PFN × P + offset` for a permitted resident mapping. Verify `V = VPN × P + offset`, offset range and PA range; no PA for a denied, nonresident or unmapped access at that step. R/W/X mean read/write/execute. Use the lesson's stated variant if it explicitly differs from E. The model is not a real ISA or OS configuration. B = byte, KiB = 1024 B, MiB = 1024 KiB, GiB = 1024 MiB; decimal GB = 10^9 B. Identify units and metric definitions rather than assuming equivalence.

## 3. Entry readiness and progress tracker

| Entry item | Learner record |
|---|---|
| Date and study route (paper/SAMPLE or optional LIVE) | |
| Prior Modules 00–08 readiness evidence or gaps | |
| Diagnostic score (out of 14) | |
| Required items 1, 3, 4, 8, 13, 14 all correct? | |
| Remediation and fresh retest evidence | |
| Entry admitted? (≥12/14, all required correct, prior gates met) | |

**Mastery scale:** 0 = unable to demonstrate or incorrect; 1 = partial or requires guidance; 2 = independently correct and reproducible. Blank = not assessed. Do not enter a score for unattempted work. No average replaces a required individual gate.

| Filename/date | Goal | Explanation/diagram | Calculation, assumptions and unit | Evidence type and source | Mistake/correction | Retest + 0–2 score |
|---|---|---|---|---|---|---|
| [01-physical-versus-virtual-addresses.md](01-physical-versus-virtual-addresses.md) / | | | | | | |
| [02-process-address-spaces-and-isolation.md](02-process-address-spaces-and-isolation.md) / | | | | | | |
| [03-pages-page-tables-mmu-and-tlb.md](03-pages-page-tables-mmu-and-tlb.md) / | | | | | | |
| [04-page-faults-demand-paging-and-memory-mapping.md](04-page-faults-demand-paging-and-memory-mapping.md) / | | | | | | |
| [05-stack-heap-code-and-data-segments-conceptual.md](05-stack-heap-code-and-data-segments-conceptual.md) / | | | | | | |
| [06-allocation-deallocation-and-object-lifetime-intuition.md](06-allocation-deallocation-and-object-lifetime-intuition.md) / | | | | | | |
| [07-shared-libraries-and-shared-memory-mappings.md](07-shared-libraries-and-shared-memory-mappings.md) / | | | | | | |
| [08-swap-pagefile-and-memory-pressure.md](08-swap-pagefile-and-memory-pressure.md) / | | | | | | |
| [09-resident-memory-virtual-memory-and-page-cache.md](09-resident-memory-virtual-memory-and-page-cache.md) / | | | | | | |
| [10-copy-on-write-and-memory-sharing-awareness.md](10-copy-on-write-and-memory-sharing-awareness.md) / | | | | | | |
| [11-out-of-memory-failures-and-safe-diagnosis.md](11-out-of-memory-failures-and-safe-diagnosis.md) / | | | | | | |

Use the table as an index to the detailed entries below. Add dates, study time and retest references inside the entries, not fabricated completion marks.

## 4. Eleven learner-owned lesson records

The prompts below tell you what to demonstrate, not what to write as your answer. Source ID suggestions correspond to the roadmap §11 register. Record the actual section and verification status yourself; a suggested ID is not proof you read it.

### `01-physical-versus-virtual-addresses.md`

**Study file:** [01-physical-versus-virtual-addresses.md](01-physical-versus-virtual-addresses.md)  
**Focus:** Distinguish address, stored value, theoretical capacity and installed RAM.  
**Suggested evidence:** Draw a virtual address reaching the memory subsystem; calculate capacity and maximum address for a stated byte-address width.  
**Boundary prompt:** Change the addressable unit or restrict usable width; distinguish physical capacity.  
**Downstream connection to explain:** Capacity planning and compatibility.  
**Source IDs to consider:** R01–R04, R14.

| Record field | Your independent notes |
|---|---|
| Date / focused time / prerequisite recall | |
| Learning goal and M/A/D depth | |
| Own-word explanation (what, why, how) | |
| Annotated diagram or labelled formula (attach or write below) | |
| Hand-worked example: inputs, assumptions, steps and units | |
| Independent verification method and result | |
| Boundary/error case and expected outcome | |
| Downstream use and trade-off | |
| Unresolved question or none after review | |
| Evidence label(s), source ID and exact section, access status | |
| Lesson gate attempt: task, actual result, evidence reference | |
| Mistake, correction and independent fresh retest | |
| Mastery score (0/1/2) and next action | |
| Next-day closed-notes recall / date / result | |
| One-week closed-notes recall / date / result | |

**Diagram and calculation workspace:**

<!-- Insert your own model-labelled diagram or formula and intermediate calculation steps here. -->

### `02-process-address-spaces-and-isolation.md`

**Study file:** [02-process-address-spaces-and-isolation.md](02-process-address-spaces-and-isolation.md)  
**Focus:** Explain per-process mappings, R/W/X protection and intentional sharing.  
**Suggested evidence:** Draw two process contexts and a shared frame; trace the same virtual address in both and fill a permission matrix.  
**Boundary prompt:** A write to a read/execute page; same virtual address in different processes.  
**Downstream connection to explain:** Worker isolation and tenant protection.  
**Source IDs to consider:** R02–R04, R13–R14.

| Record field | Your independent notes |
|---|---|
| Date / focused time / prerequisite recall | |
| Learning goal and M/A/D depth | |
| Own-word explanation (what, why, how) | |
| Annotated diagram or labelled formula (attach or write below) | |
| Hand-worked example: inputs, assumptions, steps and units | |
| Independent verification method and result | |
| Boundary/error case and expected outcome | |
| Downstream use and trade-off | |
| Unresolved question or none after review | |
| Evidence label(s), source ID and exact section, access status | |
| Lesson gate attempt: task, actual result, evidence reference | |
| Mistake, correction and independent fresh retest | |
| Mastery score (0/1/2) and next action | |
| Next-day closed-notes recall / date / result | |
| One-week closed-notes recall / date / result | |

**Diagram and calculation workspace:**

<!-- Insert your own model-labelled diagram or formula and intermediate calculation steps here. -->

### `03-pages-page-tables-mmu-and-tlb.md`

**Study file:** [03-pages-page-tables-mmu-and-tlb.md](03-pages-page-tables-mmu-and-tlb.md)  
**Focus:** Explain pages, frames, PTEs, MMU, TLB and lookup outcomes.  
**Suggested evidence:** Use model E to split a virtual address and translate a permitted mapping; show a hit, miss and fault.  
**Boundary prompt:** Page boundary, unmapped or nonresident page, forbidden access; no physical address for unsuccessful access.  
**Downstream connection to explain:** Memory-intensive computation and virtualization.  
**Source IDs to consider:** R01–R04.

| Record field | Your independent notes |
|---|---|
| Date / focused time / prerequisite recall | |
| Learning goal and M/A/D depth | |
| Own-word explanation (what, why, how) | |
| Annotated diagram or labelled formula (attach or write below) | |
| Hand-worked example: inputs, assumptions, steps and units | |
| Independent verification method and result | |
| Boundary/error case and expected outcome | |
| Downstream use and trade-off | |
| Unresolved question or none after review | |
| Evidence label(s), source ID and exact section, access status | |
| Lesson gate attempt: task, actual result, evidence reference | |
| Mistake, correction and independent fresh retest | |
| Mastery score (0/1/2) and next action | |
| Next-day closed-notes recall / date / result | |
| One-week closed-notes recall / date / result | |

**Diagram and calculation workspace:**

<!-- Insert your own model-labelled diagram or formula and intermediate calculation steps here. -->

### `04-page-faults-demand-paging-and-memory-mapping.md`

**Study file:** [04-page-faults-demand-paging-and-memory-mapping.md](04-page-faults-demand-paging-and-memory-mapping.md)  
**Focus:** Explain fault handling, demand residency and independent mapping axes.  
**Suggested evidence:** Draw fault resolution paths; compute mapped extent versus touched resident bytes with explicit assumptions.  
**Boundary prompt:** Cached file read versus storage-backed fault versus denied access.  
**Downstream connection to explain:** Mapped datasets and model loading.  
**Source IDs to consider:** R01–R02, R05, R08, R14–R15.

| Record field | Your independent notes |
|---|---|
| Date / focused time / prerequisite recall | |
| Learning goal and M/A/D depth | |
| Own-word explanation (what, why, how) | |
| Annotated diagram or labelled formula (attach or write below) | |
| Hand-worked example: inputs, assumptions, steps and units | |
| Independent verification method and result | |
| Boundary/error case and expected outcome | |
| Downstream use and trade-off | |
| Unresolved question or none after review | |
| Evidence label(s), source ID and exact section, access status | |
| Lesson gate attempt: task, actual result, evidence reference | |
| Mistake, correction and independent fresh retest | |
| Mastery score (0/1/2) and next action | |
| Next-day closed-notes recall / date / result | |
| One-week closed-notes recall / date / result | |

**Diagram and calculation workspace:**

<!-- Insert your own model-labelled diagram or formula and intermediate calculation steps here. -->

### `05-stack-heap-code-and-data-segments-conceptual.md`

**Study file:** [05-stack-heap-code-and-data-segments-conceptual.md](05-stack-heap-code-and-data-segments-conceptual.md)  
**Focus:** Describe conceptual process regions and thread stacks without fixed layout assumptions.  
**Suggested evidence:** Draw code, data, heap, mappings, two stacks and gaps; compute sizes of half-open intervals.  
**Boundary prompt:** Exclusive endpoint; local value optimized into a register; mapped size is not RSS.  
**Downstream connection to explain:** Runtime behavior and service memory.  
**Source IDs to consider:** R01–R03, R05, R09, R14.

| Record field | Your independent notes |
|---|---|
| Date / focused time / prerequisite recall | |
| Learning goal and M/A/D depth | |
| Own-word explanation (what, why, how) | |
| Annotated diagram or labelled formula (attach or write below) | |
| Hand-worked example: inputs, assumptions, steps and units | |
| Independent verification method and result | |
| Boundary/error case and expected outcome | |
| Downstream use and trade-off | |
| Unresolved question or none after review | |
| Evidence label(s), source ID and exact section, access status | |
| Lesson gate attempt: task, actual result, evidence reference | |
| Mistake, correction and independent fresh retest | |
| Mastery score (0/1/2) and next action | |
| Next-day closed-notes recall / date / result | |
| One-week closed-notes recall / date / result | |

**Diagram and calculation workspace:**

<!-- Insert your own model-labelled diagram or formula and intermediate calculation steps here. -->

### `06-allocation-deallocation-and-object-lifetime-intuition.md`

**Study file:** [06-allocation-deallocation-and-object-lifetime-intuition.md](06-allocation-deallocation-and-object-lifetime-intuition.md)  
**Focus:** Separate object lifetime, allocator ownership and physical residency.  
**Suggested evidence:** Draw allocation/release/reuse lifecycle and calculate a live/free arena ledger.  
**Boundary prompt:** Released object but retained allocator pages; growth alone is not proof of leak.  
**Downstream connection to explain:** Application reliability and memory retention.  
**Source IDs to consider:** R01, R09–R10, R14.

| Record field | Your independent notes |
|---|---|
| Date / focused time / prerequisite recall | |
| Learning goal and M/A/D depth | |
| Own-word explanation (what, why, how) | |
| Annotated diagram or labelled formula (attach or write below) | |
| Hand-worked example: inputs, assumptions, steps and units | |
| Independent verification method and result | |
| Boundary/error case and expected outcome | |
| Downstream use and trade-off | |
| Unresolved question or none after review | |
| Evidence label(s), source ID and exact section, access status | |
| Lesson gate attempt: task, actual result, evidence reference | |
| Mistake, correction and independent fresh retest | |
| Mastery score (0/1/2) and next action | |
| Next-day closed-notes recall / date / result | |
| One-week closed-notes recall / date / result | |

**Diagram and calculation workspace:**

<!-- Insert your own model-labelled diagram or formula and intermediate calculation steps here. -->

### `07-shared-libraries-and-shared-memory-mappings.md`

**Study file:** [07-shared-libraries-and-shared-memory-mappings.md](07-shared-libraries-and-shared-memory-mappings.md)  
**Focus:** Explain shared library pages, shared writable mappings and synchronization.  
**Suggested evidence:** Draw private and shared pages for multiple processes; calculate RSS sum and unique resident bytes.  
**Boundary prompt:** Double-counted shared pages; authorized shared write requires coordination.  
**Downstream connection to explain:** Multiprocess services and IPC.  
**Source IDs to consider:** R05–R06, R11, R20, R22.

| Record field | Your independent notes |
|---|---|
| Date / focused time / prerequisite recall | |
| Learning goal and M/A/D depth | |
| Own-word explanation (what, why, how) | |
| Annotated diagram or labelled formula (attach or write below) | |
| Hand-worked example: inputs, assumptions, steps and units | |
| Independent verification method and result | |
| Boundary/error case and expected outcome | |
| Downstream use and trade-off | |
| Unresolved question or none after review | |
| Evidence label(s), source ID and exact section, access status | |
| Lesson gate attempt: task, actual result, evidence reference | |
| Mistake, correction and independent fresh retest | |
| Mastery score (0/1/2) and next action | |
| Next-day closed-notes recall / date / result | |
| One-week closed-notes recall / date / result | |

**Diagram and calculation workspace:**

<!-- Insert your own model-labelled diagram or formula and intermediate calculation steps here. -->

### `08-swap-pagefile-and-memory-pressure.md`

**Study file:** [08-swap-pagefile-and-memory-pressure.md](08-swap-pagefile-and-memory-pressure.md)  
**Focus:** Distinguish swap capacity, occupancy, activity, reclaim and pressure.  
**Suggested evidence:** Draw a reclamation decision flow; compute occupancy and a valid interval rate using supplied counter units.  
**Boundary prompt:** Stable occupied swap versus active paging; counter reset or scope change.  
**Downstream connection to explain:** Infrastructure capacity and latency.  
**Source IDs to consider:** R02, R07, R11–R13, R15, R17–R19, R21.

| Record field | Your independent notes |
|---|---|
| Date / focused time / prerequisite recall | |
| Learning goal and M/A/D depth | |
| Own-word explanation (what, why, how) | |
| Annotated diagram or labelled formula (attach or write below) | |
| Hand-worked example: inputs, assumptions, steps and units | |
| Independent verification method and result | |
| Boundary/error case and expected outcome | |
| Downstream use and trade-off | |
| Unresolved question or none after review | |
| Evidence label(s), source ID and exact section, access status | |
| Lesson gate attempt: task, actual result, evidence reference | |
| Mistake, correction and independent fresh retest | |
| Mastery score (0/1/2) and next action | |
| Next-day closed-notes recall / date / result | |
| One-week closed-notes recall / date / result | |

**Diagram and calculation workspace:**

<!-- Insert your own model-labelled diagram or formula and intermediate calculation steps here. -->

### `09-resident-memory-virtual-memory-and-page-cache.md`

**Study file:** [09-resident-memory-virtual-memory-and-page-cache.md](09-resident-memory-virtual-memory-and-page-cache.md)  
**Focus:** Explain residency, RSS/PSS/USS, page cache and tool-specific metric meanings.  
**Suggested evidence:** Construct a shared-page accounting ledger and a platform-labelled metric comparison.  
**Boundary prompt:** Low free memory alone; overlapping counters; commitment versus residency.  
**Downstream connection to explain:** Observability and memory budgeting.  
**Source IDs to consider:** R07, R11, R14–R18.

| Record field | Your independent notes |
|---|---|
| Date / focused time / prerequisite recall | |
| Learning goal and M/A/D depth | |
| Own-word explanation (what, why, how) | |
| Annotated diagram or labelled formula (attach or write below) | |
| Hand-worked example: inputs, assumptions, steps and units | |
| Independent verification method and result | |
| Boundary/error case and expected outcome | |
| Downstream use and trade-off | |
| Unresolved question or none after review | |
| Evidence label(s), source ID and exact section, access status | |
| Lesson gate attempt: task, actual result, evidence reference | |
| Mistake, correction and independent fresh retest | |
| Mastery score (0/1/2) and next action | |
| Next-day closed-notes recall / date / result | |
| One-week closed-notes recall / date / result | |

**Diagram and calculation workspace:**

<!-- Insert your own model-labelled diagram or formula and intermediate calculation steps here. -->

### `10-copy-on-write-and-memory-sharing-awareness.md`

**Study file:** [10-copy-on-write-and-memory-sharing-awareness.md](10-copy-on-write-and-memory-sharing-awareness.md)  
**Focus:** Explain private copy-on-write versus shared writable memory.  
**Suggested evidence:** Draw before/after page ownership; calculate unique resident bytes and per-process accounting for distinct writes.  
**Boundary prompt:** Repeated write to already private page; avoid counting copies twice.  
**Downstream connection to explain:** Multiprocess model serving and worker startup.  
**Source IDs to consider:** R05–R06, R11, R22.

| Record field | Your independent notes |
|---|---|
| Date / focused time / prerequisite recall | |
| Learning goal and M/A/D depth | |
| Own-word explanation (what, why, how) | |
| Annotated diagram or labelled formula (attach or write below) | |
| Hand-worked example: inputs, assumptions, steps and units | |
| Independent verification method and result | |
| Boundary/error case and expected outcome | |
| Downstream use and trade-off | |
| Unresolved question or none after review | |
| Evidence label(s), source ID and exact section, access status | |
| Lesson gate attempt: task, actual result, evidence reference | |
| Mistake, correction and independent fresh retest | |
| Mastery score (0/1/2) and next action | |
| Next-day closed-notes recall / date / result | |
| One-week closed-notes recall / date / result | |

**Diagram and calculation workspace:**

<!-- Insert your own model-labelled diagram or formula and intermediate calculation steps here. -->

### `11-out-of-memory-failures-and-safe-diagnosis.md`

**Study file:** [11-out-of-memory-failures-and-safe-diagnosis.md](11-out-of-memory-failures-and-safe-diagnosis.md)  
**Focus:** Classify allocation failure, scoped OOM and host pressure without unsupported root-cause claims.  
**Suggested evidence:** Draw a diagnosis flow; use a supplied incident timeline to calculate headroom or a valid rate and justify mitigation.  
**Boundary prompt:** Host RAM versus GPU VRAM; scope-specific limits; insufficient evidence.  
**Downstream connection to explain:** SRE, AI infrastructure and incident reasoning.  
**Source IDs to consider:** R02, R09, R13, R15, R19, R23.

| Record field | Your independent notes |
|---|---|
| Date / focused time / prerequisite recall | |
| Learning goal and M/A/D depth | |
| Own-word explanation (what, why, how) | |
| Annotated diagram or labelled formula (attach or write below) | |
| Hand-worked example: inputs, assumptions, steps and units | |
| Independent verification method and result | |
| Boundary/error case and expected outcome | |
| Downstream use and trade-off | |
| Unresolved question or none after review | |
| Evidence label(s), source ID and exact section, access status | |
| Lesson gate attempt: task, actual result, evidence reference | |
| Mistake, correction and independent fresh retest | |
| Mastery score (0/1/2) and next action | |
| Next-day closed-notes recall / date / result | |
| One-week closed-notes recall / date / result | |

**Diagram and calculation workspace:**

<!-- Insert your own model-labelled diagram or formula and intermediate calculation steps here. -->

## 5. Laboratory, project and assessment reflection

Keep G, I, P and K separate. This log supplements rather than replaces their required reports, worksheets and acceptance evidence. Never reuse the guided solution as independent evidence.

### G — Guided laboratory

**Reference:** [Labs/01-interpret-memory-metrics-and-memory-pressure-guided-lab.md](Labs/01-interpret-memory-metrics-and-memory-pressure-guided-lab.md)  
**Coverage:** G1–G6: environment, translation, layout/sharing, pressure analysis, safe monitoring or sample equivalent, diagnostic report.

| Reflection item | Your record |
|---|---|
| Date / time spent / prerequisite gate | |
| Route and actual tasks attempted | |
| Evidence references and labels (separate observations from calculations) | |
| Scope, units, assumptions, sources and limitations | |
| Most important mechanism or conclusion in own words | |
| Independent check, invalid comparison or boundary case | |
| Safety/privacy and evidence review | |
| Error, correction and new retest result | |
| Mastery score / outstanding gaps / next action | |

### I — Independent practice

**Reference:** [Labs/02-independent-practice-and-evidence.md](Labs/02-independent-practice-and-evidence.md)  
**Coverage:** I1–I5: fresh paging, allocation/layout, sharing, timeline, diagnosis and independent verification.

| Reflection item | Your record |
|---|---|
| Date / time spent / prerequisite gate | |
| Route and actual tasks attempted | |
| Evidence references and labels (separate observations from calculations) | |
| Scope, units, assumptions, sources and limitations | |
| Most important mechanism or conclusion in own words | |
| Independent check, invalid comparison or boundary case | |
| Safety/privacy and evidence review | |
| Error, correction and new retest result | |
| Mastery score / outstanding gaps / next action | |

### P — Assessed project

**Reference:** [Projects/01-interpret-memory-metrics-and-memory-pressure.md](Projects/01-interpret-memory-metrics-and-memory-pressure.md)  
**Coverage:** P1–P6: inventory and translation, architecture, resident accounting/COW, timelines, counterfactual diagnosis, reproducibility and handoff.

| Reflection item | Your record |
|---|---|
| Date / time spent / prerequisite gate | |
| Route and actual tasks attempted | |
| Evidence references and labels (separate observations from calculations) | |
| Scope, units, assumptions, sources and limitations | |
| Most important mechanism or conclusion in own words | |
| Independent check, invalid comparison or boundary case | |
| Safety/privacy and evidence review | |
| Error, correction and new retest result | |
| Mastery score / outstanding gaps / next action | |

### K — Fresh mastery and remediation

**Reference:** [module-review-and-mastery-check.md](module-review-and-mastery-check.md)  
**Coverage:** Closed-notes knowledge test and separate K1–K8 fresh practical tasks; answer key only after attempt.

| Reflection item | Your record |
|---|---|
| Date / time spent / prerequisite gate | |
| Route and actual tasks attempted | |
| Evidence references and labels (separate observations from calculations) | |
| Scope, units, assumptions, sources and limitations | |
| Most important mechanism or conclusion in own words | |
| Independent check, invalid comparison or boundary case | |
| Safety/privacy and evidence review | |
| Error, correction and new retest result | |
| Mastery score / outstanding gaps / next action | |


### 5.1 Observation and metric context (only for relevant G/I/P work)

| Field | Learner record |
|---|---|
| Route and evidence classification | |
| OS and version, tool/interface and version if known | |
| Scope (host/VM/container/process; alias only) | |
| Timestamp or relative time, interval and workload | |
| Safety preflight and stopping/cleanup result | |
| Metric name, exact definition and source | |
| Unit, stock or counter/rate, identity/reset checks | |
| Actual value or supplied case reference | |
| Calculation steps and independent check | |
| Unknowns, incompatible metrics, rejected comparisons | |
| Interpretation, uncertainty and limitation | |

For diagnosis distinguish observation, hypothesis, supporting/contradicting evidence, missing evidence, conclusion, cause-specific proposed mitigation, and future authorized validation. Record no live pressure experiment. Use supplied cases.

### 5.2 Formative, project and summative score record

| Gate | Required result | Actual evidence / result |
|---|---|---|
| Formative practice | ≥27/33 and all core errors independently corrected | |
| G and I | Separate complete reports; valid outputs and rejected comparisons correct | |
| P | AC01–AC12 each 2; both vetoes clear | |
| Knowledge | ≥16/20; every starred item correct | |
| Fresh practical | K1–K8 each 2; both vetoes clear | |

Use [Projects/project-acceptance-criteria.md](Projects/project-acceptance-criteria.md) for the detailed project criteria. Do not invent criteria or mark acceptance before the evidence exists.

| Project criterion | Score 0/1/2 | Evidence / correction / retest |
|---|---|---|
| AC01 | | |
| AC02 | | |
| AC03 | | |
| AC04 | | |
| AC05 | | |
| AC06 | | |
| AC07 | | |
| AC08 | | |
| AC09 | | |
| AC10 | | |
| AC11 | | |
| AC12 | | |

| Fresh practical task | Score 0/1/2 | Evidence / correction / retest |
|---|---|---|
| K1 | | |
| K2 | | |
| K3 | | |
| K4 | | |
| K5 | | |
| K6 | | |
| K7 | | |
| K8 | | |

## 6. Mistake, source and remediation registers

Use a fresh task, not the same memorized answer. For a 0 or 1, revisit the responsible lesson, correct the misconception, attempt a new example without the key and record actual independent results. Repeat cross-topic assessments if the gap affects multiple mechanisms. If safety or evidence integrity fails, stop the live activity, correct the problem and repeat using paper cases. A high score cannot waive either veto.

| Date / exact file | Original mistake and reason | Correction in own words | Fresh task / evidence label | Independent result / score | Next retest date / status |
|---|---|---|---|---|---|
| | | | | | |

Record sources by roadmap reference ID (R01–R23), actual section and relevant version. If unavailable or partial, say so; do not claim direct review. Do not reproduce private data or long passages from sources.

| Source ID | Section / version / access date | Access status (full, partial, inaccessible, not consulted) | Claim or definition checked | Limitations / alternative checked |
|---|---|---|---|---|
| | | | | |

## 7. Exit checklist and Module 10 handoff

- [ ] Entry diagnostic and all previous readiness gates satisfied.
- [ ] Eleven independently written lesson entries, each with own explanation, diagram/formula, calculation, assumptions, units, source/section, boundary case, downstream use and question.
- [ ] All 11 lesson gates independently at 2; core misconceptions corrected and freshly retested.
- [ ] G and I completed separately, with reflections and correct outputs/rejected comparisons.
- [ ] P completed; AC01–AC12 each at 2, project reflection recorded.
- [ ] Formative ≥27/33 with all core mistakes corrected.
- [ ] Summative ≥16/20 with every starred question correct; K1–K8 each at 2, K reflection recorded.
- [ ] Safety and evidence vetoes clear; no sensitive data or fabricated observations.
- [ ] Source limitations, remaining questions and remediation recorded; next module readiness assessed.

| Handoff record | Your response |
|---|---|
| Three mechanisms I can explain independently | |
| Evidence demonstrating my weakest skill is now mastered | |
| Remaining awareness/deferred depth and why | |
| Unresolved core gaps (if any, do not advance) | |
| Safety and evidence veto status, supporting evidence | |
| Review date and readiness for `10-Filesystems-Files-and-Data-Formats/` | |

The notebook gate requires all eleven independently written notes, G/I/P/K reflections, all core misconceptions corrected and retested, and no sensitive data. Complete the separate module-review gate before progressing. Do not treat this blank template or the mentor's file review as learner completion.

**Next study file after setup and entry admission:** [01-physical-versus-virtual-addresses.md](01-physical-versus-virtual-addresses.md).
