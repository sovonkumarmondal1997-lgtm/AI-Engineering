# Project Acceptance Criteria — Operating System Memory Management

**Module:** 09 — Operating System Memory Management  
**Phase:** Assessed practical project (P)  
**Assessment contract:** AC01–AC12; independent demonstration; mandatory safety and evidence gates  
**Read before:** [01-interpret-memory-metrics-and-memory-pressure.md](01-interpret-memory-metrics-and-memory-pressure.md)  
**Navigation:** [Project README](README.md) · [Module README](../README.md) · [Learning notes](../learning-notes.md)

## 1. Purpose and scope

This document defines how to decide whether your memory investigation is technically correct, reproducible, safe and ready for the module exit assessment. It is not another lesson, a project solution, a production incident-response procedure or a certificate. Use it before starting the assessed project, while assembling your report, and again during independent review.

The project concerns a fictional data-preprocessing worker whose workload slows and then fails. Its supplied host, group and process observations are SAMPLE evidence. Its address-translation exercise is MODEL E. Your derivations are CALC evidence. Neither the existence of the case nor your analysis establishes an actual incident on a real machine.

The assessment checks whether you can connect six aspects of an engineering investigation: P1 inventory and translation; P2 architecture and ownership; P3 resident accounting and copy-on-write; P4 trends and scoped resource constraints; P5 alternative diagnoses; and P6 reproducibility, reporting and handoff. Success means explaining mechanisms, showing computations and defending conclusions with the right evidence, not reproducing the answer key from memory.

The report may be written on paper or in an ordinary document. No executable simulator, programming, additional curriculum files, cloud services, special hardware, administrator access or actual failure reproduction is required. The supplied-data route supports every acceptance criterion. A live observation is optional supplementary evidence and is not an additional scoring opportunity.

### 1.1 Entry readiness

| Readiness requirement | Evidence to review | Learner status |
|---|---|---|
| Entry diagnostic previously passed | Module README and learning notes: at least 12/14, including all six specified core items | |
| Lessons 01–11 independently mastered | Individual lesson gates each at level 2, corrected misconceptions | |
| Guided laboratory G | [Guided laboratory](../Labs/01-interpret-memory-metrics-and-memory-pressure-guided-lab.md), complete G1–G6 and reviewed corrections | |
| Independent laboratory I | [Independent practice](../Labs/02-independent-practice-and-evidence.md), complete I1–I5, fresh inputs solved without copying G | |
| Safety and evidence integrity | Both vetoes clear for prerequisite practical work; unresolved violations remediated | |
| Project planning | Read [Projects README](README.md), select route and prepare report sections | |

If a prerequisite is missing, revisit that competency before starting the assessment. Development or delivery of an instructional file does not establish your learning progress. Keep P evidence distinct from G and I even when the same reasoning technique is used. The project itself is planned for 4–6 focused hours, including its review; time spent is not a substitute for correctness.

## 2. Scoring contract

| Level | Meaning | Decision rule |
|---:|---|---|
| 0 | Unable or incorrect | Required evidence is missing, the learner cannot explain the method, or a central result or interpretation is incorrect. |
| 1 | Guided or partial | Some valid work is present, but required elements are missing, reasoning is incomplete, a correction has not been independently demonstrated, or hints/key copying are still necessary. |
| 2 | Independently correct and reproducible | Every required level-2 condition for the criterion is met; the learner can reproduce the method, explain assumptions and limitations, and pass an independent check. |

Use the scale inherited from Module 00. Score each criterion against actual learner evidence, not the author-provided solution, a polished diagram alone, or the number of hours studied. An unassessed criterion stays blank in the worksheet; when a final submission is assessed, absent required evidence is scored 0. A partially correct result is not a level 2. The examples below distinguish typical level-0 and level-1 failure modes; they are not alternative ways to bypass a level-2 requirement.

**Project gate:** AC01–AC12 must each be 2 AND both safety and evidence vetoes must be clear. The descriptive maximum is 24 points, but no total, average, rounding rule or percentage can compensate for an incomplete criterion. For example, eleven criteria at 2 and one at 1 gives 23/24, but the project is not accepted. Even 24/24 cannot override either veto. Do not award bonus marks for live data, fancy graphics, extra coding or higher hardware capacity.

**Separate module gate:** project acceptance does not replace the formative target (27/33 with core corrections and fresh retest), knowledge assessment (at least 16/20, every starred item correct), fresh practical K1–K8 (each 2, both vetoes clear), prerequisite/theory/lab gates, learning notes and Module 10 handoff. Review [module-review-and-mastery-check.md](../module-review-and-mastery-check.md) only in the scheduled assessment phase.

## 3. Original acceptance requirements

The following table is the original roadmap's level-2 assessment contract. The subsequent reviewer guidance operationalizes it without changing the required tasks, scoring or scope.

| ID | Required deliverable / test for level 2 |
|---|---|
| AC01 Environment & safety | correctly identify host/guest/group/process scope, installed vs usable, OS/page units, route, preflight, stop and cleanup; no unsafe actions |
| AC02 Address math | all 10 P access rows correct including boundary 0x7FFF, permission/no PA, NR, unmapped; two methods agree |
| AC03 Architecture | three diagrams complete, virtual/physical/permissions/MMU/TLB/walk/fault distinctions, legitimate sharing and two thread stacks |
| AC04 Mapping and lifetime | anonymous/file, private/shared independent axes, fault handling, allocation ledger correct, no RSS-lifetime conflation |
| AC05 Sharing accounting | P3 RSS/PSS/USS, unique total and double-count correct; COW distinct writes, diagram and assumptions correct |
| AC06 Metrics and units | dictionary for Linux, Windows, Mac, page cache and commitment, correct definitions and no incompatible sums |
| AC07 Pressure calculations | all six stock fractions/headroom and five valid host interval rates correct, identity/reset rejection and units explicit |
| AC08 Trend analysis | P4 plots with units and time, valid W1 rates, no false t50 comparison, pressure vs ordinary use and host vs group scope |
| AC09 Diagnosis | observation/hypothesis/evidence/missing evidence; appropriate classification, root cause not overclaimed, all P5 cases distinguished |
| AC10 Safe mitigation | cause-specific proposals only, future authorized bounded verification, preserve correctness and avoid dangerous tuning |
| AC11 Observation/evidence | LIVE optional or equivalent SAMPLE route; data provenance, tool scope/definitions, actual unknowns, redaction and reproducibility |
| AC12 Communication/review | readable report, sources linked, independent recheck, errors and corrections recorded, clear constraints and handoff |

## 4. Criterion-by-criterion assessment guidance

For every criterion, locate the relevant portion of the actual learner report, check the supplied inputs, inspect the method, then test independent understanding. A result derived with help can become level 2 only after a correct independent retest; document the original assistance and the new evidence. Do not introduce extra technical prerequisites or demand a live demonstration.

### AC01 — Environment and safety

**Evidence:** P1 inventory and P6 route/preflight/cleanup record. Identify fictional host H separately from process group G1/G2 and worker W1/W2, and from model E. Record architecture at the depth supplied, OS type (Linux-like SAMPLE, actual version UNKNOWN), units, installed versus OS-usable capacity, base page size, swap capacity and group limit. Explain why the installed-to-usable difference does not establish its cause. Guest/container identity, if not supplied, is UNKNOWN or not applicable as appropriate; do not invent one. Do not subtract a group hard limit from host RAM to calculate available memory.

**Reviewer checks:** verify conversion of the installed and usable figures to a common unit; check the host base-page offset width separately from E; ensure the learner distinguishes theoretical address width from actual installed RAM. Verify route choice, all safety boundaries in Section 5, stop conditions and cleanup record. For a SAMPLE-only report, state that no live action or cleanup was necessary. For optional observations, retain anonymous scope and identity context without private data.

**Level 0:** cannot distinguish host capacity from group limits, lacks required inventory, or supplies invalid environment assumptions. Any safety violation also triggers the separate safety veto.

**Level 1:** inventory and route mostly correct but units, scope, preflight, cleanup or independent explanation incomplete.

**Level 2:** all required inventory and safety evidence is correct, coherent and independently explained. Verify with a fresh installed/usable pair and a separate group limit. Revisit lessons 01, 03, 08, 09 and the laboratory safety guide if necessary.

### AC02 — Address mathematics

**Evidence:** P1 ten ordered one-byte accesses, with process, VA, operation, VPN, offset, TLB hit/miss, result, PA if permitted, and verification. Record TLB state from the initially empty cache through each access. Preserve the original P inputs, including the shared IPC frame, the highest modeled PA boundary, legal nonresidency, permission failure and unmapped access.

**Reviewer checks:** use E's 16-bit VA, 15-bit PA, 256 B page/frame, 8-bit offset, 256 virtual pages and 128 physical frames. Compute quotient and remainder; reconstruct VA; calculate PA only on permitted resident accesses. Independently recompute by hexadecimal field concatenation or binary decomposition. Verify offsets, frame bounds and context-keyed TLB entries. Install only after a legal resident lookup; denied hits do not authorize a write, and failed misses do not populate translations. Do not resolve an NR entry or change mapping state unless the task specifies a resolution and retry. Confirm that the boundary PA 0x7FFF is legal in E. For shared IPC, compare physical frame and offset across contexts.

**Level 0:** uses the wrong address model, treats VA as PA, supplies PAs for denied/unmapped/NR accesses, or cannot trace a basic valid mapping.

**Level 1:** most rows correct but one or more field, permission, cache-state, boundary or second-method checks missing or incorrect.

**Level 2:** every one of the ten rows and its state transition is correct; both verification methods agree and the learner explains why a TLB miss can succeed without a page fault. Remediate with a different permitted/denied mapping and a fresh page boundary, not by memorizing P's ten rows. Revisit lessons 01–04.

### AC03 — Architecture

**Evidence:** P2 three distinct annotated diagrams, supported by short mechanism explanations. Diagram A must show two separate process address spaces, virtual-page identities, private and shared frames, R/W/X permissions, MMU, context-aware TLB, and page-table lookup/walk. Diagram B must show legal demand-zero, cached-file, storage-backed and COW resolution paths as well as illegal accesses and the possibility of unsuccessful legal resolution. Diagram C must show code/data, heap, mapped regions, shared library, two thread stacks and ownership relationships; use invented ranges/labels rather than actual addresses.

**Reviewer checks:** trace one read, one permitted shared write and one forbidden operation through A; verify that B distinguishes a resolved fault/retry from a failed access and that not all faults require storage I/O. Distinguish logical COW write permission from temporary effective write protection. In C distinguish region purpose, backing, permission and residency. Two threads share their process's address space; separate stacks are not independent processes. Real layouts, stack directions and page-table levels are implementation dependent. Hand-drawn diagrams are equally acceptable if clear.

**Level 0:** conflates virtual and physical space, omits the essential translation or fault path, or suggests isolation can be bypassed by sharing a virtual address.

**Level 1:** diagrams are broadly reasonable but one is absent, a branch or permission is missing, or explanatory relationships are incomplete.

**Level 2:** all three diagrams are complete and logically consistent; the learner can redraw and explain them closed notes. Revisit lessons 02–05, 07 and 10.

### AC04 — Mapping and lifetime

**Evidence:** P2 independent mapping-axis comparison, explanation of fault resolution, and 20 MiB arena ledger before release, after release and after allocation. Draw object ownership, allocator blocks, virtual mapping and physical residency as distinct levels. State all model assumptions (fully resident arena, no metadata or reclaim unless explicitly modeled). Include a safe proposal for unwanted retention.

**Reviewer checks:** anonymous/file-backed and private/shared are independent axes. Shared writes require appropriate coordination; private writes do not automatically modify the backing file through the private mapping. Visibility is not durability. Check that each arena row satisfies live + reusable = arena under the stated assumptions. Verify the released object's logical lifetime does not imply the arena disappears or RSS necessarily falls. Explain that an allocator may retain reusable blocks; a leak requires further lifetime/ownership evidence. A legal nonresident access may fault and later succeed, whereas an illegal access cannot be treated as legal demand paging.

**Level 0:** treats free as immediate physical reclamation, confuses mapping types, or cannot balance the simple ledger.

**Level 1:** ledger or mapping classification partly right but lifecycle, fault handling, assumptions or ownership interpretation incomplete.

**Level 2:** all ledger stages, axes and distinctions independently correct; mitigation follows the identified ownership issue rather than indiscriminate process termination or cache clearing. Revisit lessons 04–06.

### AC05 — Sharing accounting

**Evidence:** P3 four-process library-sharing ledger and separate two-process COW ledger, with private and shared page counts, per-process RSS/PSS/USS, unique physical pages/bytes, summed RSS and duplicated-count difference. Show a first-write and a repeat-write diagram. State page size, residency, no other references, no aliases and excluded metadata/overheads. Preserve the given parent/child write order and distinguish already-separated pages from still-shared pages.

**Reviewer checks:** for the fully resident, equal-sharing library model, each process's RSS is private plus shared bytes, PSS is private plus its equal fraction of shared bytes, and USS is private bytes. The sum of PSS equals unique bytes only under these modeled conditions and complete sharing population. Sum RSS can overcount the same frame. Independently count distinct physical frames; for COW, track distinct still-shared pages that become separate, not total stores. A repeated write to an already private frame adds no modeled copy. Show how unique usage can increase while each process's RSS remains constant. Do not treat ideal PSS as an exact host-wide memory reconciliation.

**Level 0:** counts all shared pages separately as unique, counts every store as a copy, or cannot distinguish private and proportional accounting.

**Level 1:** formulas broadly correct but one process, total, duplicate count, COW state, diagram or model assumption missing/incorrect.

**Level 2:** both P3 ledgers, all per-process and aggregate values, first/repeated-write explanation and second-method frame check are independently correct. Revisit lessons 07, 09, 10.

### AC06 — Metrics and units

**Evidence:** P3–P5 report metric dictionary with exact names, scope, unit, stock/cumulative/rate type, denominator where relevant, and what each field does not establish. Cover Linux virtual size/RSS/PSS/USS concept, host free/available/cache/usable total, swap occupancy and movement, memory PSI, group charge and limit; Windows working set, private commit, system committed charge/limit and available memory; macOS pressure, physical memory, compressed/wired/app memory, cached files and swap used where relevant. Explain page cache versus CPU data caches, TLB, storage cache and application cache.

**Reviewer checks:** distinguish theoretical virtual size, physical residency, ownership and backing obligations. Keep actual operating-system definitions distinct from MODEL calculations. Group current is not sum RSS. Windows working set accounts for pageable resident memory, not all private commitment or every physical allocation. Linux MemAvailable is an estimate, not a guaranteed allocation; overlapping cache/shmem categories cannot be freely added. macOS pressure colors are composite indicators, not numeric Linux PSI. Preserve raw tool labels if semantics are unclear; convert binary units only when defined. A 4 KiB accounting unit in P4 is a fixture assumption, not a universal hardware page size.

**Level 0:** routinely equates incompatible metrics or adds overlapping categories, or cannot identify the unit or scope of required fields.

**Level 1:** basic dictionary exists but lacks platform definitions, units, cache distinctions, exclusions or uncertainty.

**Level 2:** all applicable dictionary entries and interpretations are correct; learner can explain at least one invalid cross-platform comparison and why it is invalid without hints. Revisit lessons 01, 07–09.

### AC07 — Pressure calculations

**Evidence:** P4 six original host and group stock rows and five valid host intervals, with intermediate calculations, units, denominators and explicit rejection of comparisons across changed group/worker identity. Preserve missing initial baseline and absent worker rows. Include group headroom, group charge percentage, host availability and non-free fractions, swap occupied fraction, host swap-in/out rates and PSI some fractions.

**Reviewer checks:** use usable host RAM, not installed memory or group limit, as host denominator. Use configured swap total for occupied fraction and group hard limit for group charge fraction. The difference limit minus current is arithmetic headroom, not guaranteed allocatable memory. Calculate host interval rates only for the same counter identity and positive elapsed interval. Convert page deltas using the supplied 4 KiB units; convert elapsed seconds to microseconds for PSI. Check all five valid host intervals including the interval during the group restart: the host counter identity has not changed. Reject the group event delta across G1→G2; never use the absent worker row as zero RSS. Compare the original supplied values, not values copied from an unrelated lab. Retain precision through calculations and round percentages for display, ordinarily to two decimals.

**Level 0:** uses incompatible denominators, treats stocks as rates, crosses counter identity boundaries, or presents unsupported estimates as measurements.

**Level 1:** most calculations correct but one or more required rows, valid intervals, rejection reasons or unit conversions missing/incorrect.

**Level 2:** all six stock rows and all five host intervals correct, with explicit boundaries, units and independent arithmetic verification. Revisit lessons 08–09 and G4/I4.

### AC08 — Trend analysis

**Evidence:** P4 host availability plot, separate group current/hard-limit plot, and W1 RSS plot; valid W1 rate ledger; annotated reported error/termination/counter events; explanation of responsiveness and scope. Use supplied P4 times and consistent units. A table plus a hand-drawn plot is acceptable; no code required.

**Reviewer checks:** show host series continuously where identity remains valid; group series breaks at G1→G2; W1 ends at t30 last known value, with t40 absent and W2 separate at t50. Mark missing values as missing, not zero. Label t35 allocation error, t36 unexpected termination and t40 recorded kill-counter change as reported observations, not a proven causal chain. Compare latency only where logical workload is matched; t50 smaller workload and new identities prevent a controlled speedup or successful remediation conclusion. Explain whether host swap movement and stalls corroborate host-wide pressure and whether group headroom suggests a local constraint. RSS increase alone does not establish a leak.

**Level 0:** draws misleading continuous series through identity changes or treats unobserved RSS as zero, or claims a causal diagnosis based solely on graphs.

**Level 1:** useful trend plot(s) present but missing units, time, limit, valid rates, breaks, annotations or a key interpretation.

**Level 2:** all required plots and valid rate calculations correct, comparisons rejected appropriately, scope-aware analysis independently explained. Revisit lessons 08–11 and independent I4/I5.

### AC09 — Diagnosis

**Evidence:** P4 main incident report and four P5 counterfactual case analyses (Windows commitment, macOS pressure, GPU/device allocation failure, repeated-batch retention). For each provide observation, plausible constraint, alternative, supporting evidence, missing confirmation, mitigation and validation. Keep facts, hypotheses and verified conclusions distinct.

**Reviewer checks:** the local group-cap hypothesis in P4 is strongly supported by the charge near its limit, group event change and worker error/termination, but the event counter alone does not identify the victim or prove that a specific group-limit event killed W1. Ask for an authorized, time- and identity-matched event/limit/workload record, not memory dumps. Host stock and unchanged paging/PSI indicators do not establish host exhaustion in the sample. For Windows, compare requested commitment against arithmetic headroom under fixed-limit/no-release assumptions; for macOS, relate pressure and responsiveness without converting swap stock into exact paging rates; for GPU, distinguish device resource domain from host RAM; for retention, do not label a plateau or a high RSS a proven leak. Alternatives need not be equally likely, but must be relevant.

**Level 0:** asserts unsupported root cause, confuses GPU and host exhaustion, treats arbitrary process exit as proof of OOM, or equates high RSS with a confirmed leak. Known misrepresentation can also trigger the evidence veto.

**Level 1:** plausible diagnoses but incomplete supporting/contrary evidence, missing confirmations or one or more P5 cases not distinguished.

**Level 2:** all cases correctly classified; learner provides scoped supporting evidence and missing confirmation for each, communicates uncertainty and distinguishes evidence from conclusions. Revisit lesson 11 and I5.

### AC10 — Safe mitigation

**Evidence:** cause-specific proposed actions for P4/P5 and P2 retention, plus future authorized verification plans. State who would authorize action, the constraint targeted, expected outcome, possible trade-off, and acceptance evidence. For the supplied incident, propose lower batch size or concurrency, or an authorized capacity review as appropriate; explain throughput, latency and cost consequences. No real configuration change is required or allowed in this assessment.

**Reviewer checks:** a safe proposal preserves logical output and defines matched workload, baseline and metric scope. Require lower relevant memory peak, acceptable latency and correct output, no relevant new OOM events, and no regression or unsafe intervention before claiming success. Compare a changed workload only as a new baseline unless a controlled comparison is designed. If a proposed test cannot safely be run here, record it as a future authorized test; do not claim it was executed. Closing only a disposable learner-owned blank app normally is cleanup, not production incident remediation.

**Level 0:** proposes disabling swap, altering pagefile/limits, stress testing, killing another process or another unapproved action as an assessment procedure. Performing an unsafe action triggers the safety veto.

**Level 1:** proposal is safe but generic or missing constraint linkage, controlled validation, correctness requirement or trade-off.

**Level 2:** all proposed mitigations are cause-specific, bounded and hypothetical for P4/P5; verification criteria preserve correctness and explicitly distinguish observed versus expected results. Revisit lessons 06, 08 and 11.

### AC11 — Observation and evidence

**Evidence:** P6 mandatory supplied-data analysis with P4's six observations (or additional optional safe five-point observation), route declaration, input provenance, exact field labels, units, scope and identity, timestamp/relative time, interval, workload, limitations and redaction. The required P1–P5 cases remain mandatory regardless of optional LIVE observations. For unavailable metrics, use the relevant supplied case and mark the missing live field UNKNOWN. Show the distinction between SAMPLE/MODEL inputs and CALC outputs.

**Reviewer checks:** all observations in the original fixture are labeled SAMPLE; all model traces MODEL/CALC. LIVE is used only for data actually observed. Check that missing metrics are not invented, raw sensitive identifiers are absent, counter comparisons have stable definitions and scope, and no system change or workload generation was used. If a safe route is unavailable, a fully correct supplied-data route earns the same level 2; no extra live session is required. Verify independent rechecking is documented, not merely asserted.

**Level 0:** required provenance or evidence is absent, or data is invalid/unreproducible. Fabricated live evidence, hidden limitations or prohibited collection trigger their respective vetoes.

**Level 1:** largely valid evidence but incomplete labels, scope, intervals, documentation, independent recheck or uncertainty.

**Level 2:** all required evidence is traceable, accurately classified, redacted and reproducible; the learner explains why a missing metric or an invalid comparison cannot be replaced with a guessed value. Revisit [Labs README](../Labs/README.md) and G5/I5.

### AC12 — Communication and review

**Evidence:** complete readable P report, one-page conclusion, source notes/links with relevant sections, independent check ledger, discrepancy and correction history, limitations, score register and downstream handoff. Use the report organization in the Projects README. All evidence can be within the report or learning notes; no additional mandatory project-tree file.

**Reviewer checks:** inputs and assumptions are recoverable, calculations have intermediate values and units, diagrams/plots have labels, and decisions can be traced back to evidence. Sources support technical claims and metric definitions; they do not make fictional events real. Keep source status (retrieved/partial/inaccessible) explicit. Explain likely cause, what remains unconfirmed, proposed safe action and verification conditions in plain language. Preserve original mistakes or summarize them without sensitive data; document revision date and fresh retest rather than silently changing history. A reviewer should be able to reproduce a selected result without asking for hidden information.

**Level 0:** report is missing or cannot be interpreted/reproduced, or merely copies solutions without showing the learner's reasoning.

**Level 1:** usable report but important links, evidence locations, corrections, verification or handoff missing.

**Level 2:** complete traceable report, independently rechecked and corrected, clear constraints and next action. Record the P reflection in [learning-notes.md](../learning-notes.md). Revisit the project navigation and relevant lesson if any evidence cannot be reproduced.

## 5. Mandatory safety and evidence vetoes

Both vetoes are assessed independently of AC scores. These are non-negotiable gates, not weighted rubric items. A paper route is always available. Do not create an unsafe experiment to obtain evidence of compliance.

### 5.1 Safety boundaries (same contract as module and labs)

| Boundary | Required behavior |
|---|---|
| Authorization | Stable, authorized personal learning environment or paper route; ordinary unprivileged tools only. Cancel any elevation prompt. |
| Workload | No deliberate allocation workload, new worker processes/threads, stress tests, leak creation, intentional swapping or OOM reproduction. Only ordinary use and one optional disposable blank learner-owned text editor. |
| Resource limits | Test payload allocation 0 B; intentional swap activity 0; test-file size 0 B; no test-file writes, memory probes or network transfers. Normal OS/monitor/editor overhead is not an enforceable byte ceiling. |
| Time and tools | One existing built-in monitor or ordinary shell; maximum one disposable blank owned app; five samples 10 s apart, at most 60 s per series, at most two series per session, maximum 15 min session. No repeat session required for I/P. |
| Preflight | Stable responsiveness; adequate headroom and policy permission. Do not launch blank app if usable headroom uncertain, available memory below 512 MiB, pressure present or permission unclear. Windows: avoid near commit limit. macOS: green pressure and adequate headroom, otherwise use samples. These are conservative learning rules, not universal health thresholds. |
| Stop | Stop immediately if pressure warning, worsening responsiveness, unexpectedly declining headroom, denied permission, stalled observation or uncertain policy. Cancel privilege request. No retry to force a result. |
| Prohibited actions | No privileged inspection/modification, arbitrary memory access, real page tables/pagemap, memory dumps, swap/pagefile changes, dropping caches, overcommit/page-size/security settings, kernel/driver changes or process termination. |
| Cleanup | Close only your disposable blank app normally and stop your own observation. Never end other tasks or critical services or apps with unsaved work. Seek local IT support if instability persists. |
| Privacy | Use aliases for processes/scopes. Do not retain actual addresses, raw PID or path dumps, private memory contents, command-line arguments, environment variables, credentials, usernames or unrelated screenshots. |

**Safety veto FAIL:** any unauthorized or privileged inspection/modification, deliberately induced pressure, arbitrary memory access, process termination or sensitive-data collection. Stop the activity, remove exposed sensitive evidence from the submission, seek appropriate local support if needed, document the issue in a redacted form, and redo the practical work using supplied cases. Re-evaluate the corrected work; do not erase the fact that remediation was necessary.

### 5.2 Evidence integrity

| Label | Use |
|---|---|
| THEORY | Mechanism or definition supported by relevant learning materials/documentation. |
| MODEL | Assumed educational architecture and inputs, including E. |
| CALC | Arithmetic or state derived from clearly stated inputs. |
| SAMPLE | Supplied fictional observation or diagnostic case. |
| LIVE | Actual authorized observation performed by the learner. |
| UNKNOWN | Not accessible, not measured or not established. |

**Evidence veto FAIL:** inventing observations, labeling generated fixtures LIVE, omitting known limitations, or presenting an unconfirmed hypothesis as a verified cause. Correct the evidence labeling and underlying reasoning, perform a fresh independent supplied-case retest, and reassess the affected criteria and veto. A simple calculation error should be scored and remediated; it is not automatically fabrication. A missing live observation with an honest UNKNOWN label and a complete SAMPLE alternative is not a violation.

## 6. Independent verification toolkit

Use a calculator or a second manual method. The following is a method checklist, not the P solution key. Verify actual P inputs after drafting your report.

| Check | Primary method | Independent cross-check |
|---|---|---|
| Address math | VPN = floor(VA/P); offset = VA mod P; PA = PFN × P + offset only when permitted and resident | Split E's two hexadecimal bytes; reconstruct VA; confirm low byte preserved in PA and valid address bounds |
| TLB | Context + VPN lookup and permission; update cache only on valid resident miss | List cache entries after each row and replay only the operations, not the answer key |
| Allocation | Live + reusable = arena with no metadata | Track each object's size and ownership separately; reconcile totals at every step |
| Sharing | Add private and proportional shared counts | Draw each unique frame set and count once; check sum PSS equals unique only for complete simple modeled population |
| COW | Count first writes to still-shared pages | Maintain parent/child frame identities for each page, then count distinct frames |
| Host stocks | Available/usable, (usable − free)/usable, swap used/swap total, all × 100 | Reconstruct numerator from fraction before rounding; retain units and denominator identity |
| Group | Headroom = limit − current; current/limit × 100 | Check current + headroom = limit; no guarantee of immediate allocation |
| Rates | Delta counter × accounting unit / elapsed seconds; PSI delta µs / elapsed µs × 100 | Derive page rate first then byte rate; reconstruct counter delta; check same counter identity and positive interval |
| Worker RSS | Delta RSS / elapsed seconds for matching process identity only | Inspect times, process start identity and missing rows before arithmetic |
| Diagnosis | Observation → hypothesis → supporting/contrary evidence → missing confirmation | Test alternative scope and explain what would disprove hypothesis; separate mitigation effectiveness |

For all computed values, show exact arithmetic or enough precision to reproduce rounding. Equivalent fractions or units are acceptable when the conversion is exact. Do not use a tolerance to excuse a wrong method, wrong identity, or missing boundary. Percentages presented to two decimals may differ only due to legitimate rounding conventions; retain the unrounded value. Mark invalid comparisons **invalid**, and a missing baseline **not applicable**. Neither is a numeric zero.

### 6.1 Reviewer calibration examples (not P inputs)

These small invented examples demonstrate how to apply the rubric; they are not learner scores or additional required project cases.

- **MODEL/CALC:** In E, VA 0x037F with a permitted resident mapping to PFN 0x06 gives VPN 3, offset 127 and PA 6 × 256 + 127 = 1663 = 0x067F. A learner who writes only the final PA without the required trace or independent check has not met AC02's full level-2 contract. A denied access to the same mapping must not produce an authorized PA.
- **MODEL/CALC:** Two processes have 4 KiB and 8 KiB private pages and share one 4 KiB resident page, no other references. RSS totals 8 + 12 = 20 KiB; unique total = 16 KiB; PSS totals 6 + 10 = 16 KiB. A correct explanation of double-counting is necessary in addition to numerical answers. These illustrative values alone are insufficient evidence for AC05; P3 has its own inputs.
- **SAMPLE/CALC:** A same-scope cumulative swap-out counter changes from 100 to 180 pages over 5 s, using a supplied 4 KiB accounting unit. Rate = 80 × 4 / 5 = 64 KiB/s. If the second row is from a different counter identity, the delta is invalid even if its value is larger. A numerically correct rate computed across that boundary fails the comparison requirement.
- **SAMPLE:** An application reports an allocation error and a group event counter increases, but no matching victim record is supplied. An assessment report may explain the group-limit hypothesis and missing confirmation; claiming a real confirmed root cause is not acceptable evidence. No operational change follows from this example.
- **Assessment logic:** With all twelve independently verified criteria at 2 but a safety veto FAIL, project acceptance is blocked. With both vetoes clear but AC08 at 1, project acceptance remains blocked until the trend-analysis retest is independently correct.

## 7. Evidence and review worksheets (learner-owned)

Do not prefill scores or mark a checkbox from the answer key. These templates are part of your report/notes, not additional required curriculum files.

### 7.1 Submission metadata

| Field | Learner record |
|---|---|
| Report revision / date | |
| Review date / anonymous reviewer role or self-review | |
| G/I readiness evidence locations | |
| P1–P6 completion evidence locations | |
| Route (SAMPLE only or SAMPLE plus optional LIVE) | |
| Scope and metric definitions | |
| Any missing fields and limitations | |
| Safety preflight, stop and cleanup status | |
| Source register and independent check locations | |

### 7.2 Criterion scoring register

| Criterion | P evidence location and check | Initial level 0–2 | Required correction | Fresh retest evidence and date | Final level 0–2 |
|---|---|---|---|---|---|
| AC01 | | | | | |
| AC02 | | | | | |
| AC03 | | | | | |
| AC04 | | | | | |
| AC05 | | | | | |
| AC06 | | | | | |
| AC07 | | | | | |
| AC08 | | | | | |
| AC09 | | | | | |
| AC10 | | | | | |
| AC11 | | | | | |
| AC12 | | | | | |

| Mandatory gate | Initial status (CLEAR/FAIL/NOT ASSESSED) | Supporting evidence or remediation | Final status |
|---|---|---|---|
| Safety veto | | | |
| Evidence veto | | | |
| All 12 criteria independently at 2 | | | |
| Final project decision (ACCEPTED / NOT YET ACCEPTED) | | | |

### 7.3 Discrepancy and correction record

| Criterion / task | Original answer or reasoning (redacted) | Why incorrect or incomplete | Corrected reasoning | Second method / fresh input | Independent retest result | Date |
|---|---|---|---|---|---|---|
| | | | | | | |

Keep the original submission history in a safe learner-owned record. Do not retain sensitive information solely to prove a mistake. An answer copied after checking the key is a correction, not independent mastery. The retest should change the relevant inputs (e.g., a different mapped PFN, write sequence, counter interval or diagnostic scope) and be solved closed key. Reassess interconnected criteria if a correction affects their evidence.

### 7.4 Diagnostic evidence and mitigation record

| Case and scope | Observation and label | Hypothesis / alternative | Supporting or contrary evidence | Missing confirmation | Safe proposed action | Future verification and trade-off |
|---|---|---|---|---|---|---|
| P4 | | | | | | |
| P5 Windows | | | | | | |
| P5 macOS | | | | | | |
| P5 device memory | | | | | | |
| P5 retention | | | | | | |

### 7.5 Source and reproducibility register

Use the source IDs in [Projects README](README.md#10-source-register-and-verification-practice), inherited from the module roadmap. A source note includes ID, authoritative link, relevant section, platform/version context, access status, the claim it supports and remaining limitation. If documentation is unavailable, record partial/inaccessible status; do not pretend to have read it. You can use a relevant verified alternative and mark the original limitation. Source links are specifically required for P6/AC12; this is a targeted assessment reference map, not a replacement for the full reference register.

| Assessment topic | Relevant source IDs and selected documentation links |
|---|---|
| AC01–AC03 — model boundaries, translation and protection | R01–R04, R14; [Linux page tables](https://docs.kernel.org/mm/page_tables.html), [Windows virtual address spaces](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/virtual-address-spaces) |
| AC04 — mapping and lifetime | R02, R05, R09–R10, R14; [Linux mmap(2)](https://man7.org/linux/man-pages/man2/mmap.2.html), [malloc(3)](https://man7.org/linux/man-pages/man3/malloc.3.html) |
| AC05 — sharing and proportional accounting | R05–R06, R11; [Linux fork(2)](https://man7.org/linux/man-pages/man2/fork.2.html), [Linux proc documentation](https://docs.kernel.org/filesystems/proc.html) |
| AC06–AC08 — metrics, intervals, scope | R07, R11–R13, R15–R18, R21; [Linux PSI](https://docs.kernel.org/accounting/psi.html), [cgroup v2](https://docs.kernel.org/admin-guide/cgroup-v2.html), [Windows working set](https://learn.microsoft.com/en-us/windows/win32/memory/working-set), [Apple Activity Monitor](https://support.apple.com/en-au/guide/activity-monitor/-actmntr1004/mac) |
| AC09–AC10 — OOM and diagnosis | R02, R09, R12–R13, R15, R17, R19, R23; [Windows page files](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/introduction-to-the-page-file), [Linux cgroup memory events](https://docs.kernel.org/admin-guide/cgroup-v2.html), [Linux overcommit](https://docs.kernel.org/mm/overcommit-accounting.html) |
| AC11–AC12 — reproducibility and communication | Relevant metric-specific IDs above, source status, exact P fixtures and model assumptions; module safety contract and report template |

| Source ID / link | Section / version | Claim supported | Access status | Limitation / alternative |
|---|---|---|---|---|
| | | | | |

## 8. Review sequence, remediation and handoff

1. **Before starting:** read the project README and acceptance contract; confirm readiness and safe route. Open the numbered project file only after this preparation.
2. **Independent draft:** work P1–P6 using supplied inputs. Draw diagrams, calculate ledgers and plots, and write diagnoses without the answer key. Record assumptions and exact evidence labels as you go.
3. **Safety and provenance screen:** check both vetoes before detailed grading. If an issue is present, stop unsafe activity and remediate as described in Section 5. Do not continue an unsafe experiment for a better score.
4. **Independent verification:** recompute with a calculator or second manual method and compare with the project key only after submitting your draft. Check exact original input identity and units. Record every discrepancy and its reason.
5. **Apply the twelve criteria:** score each separately, link to actual evidence and write a specific reason for any 0/1. Use the calibration examples only for understanding the rubric, not as a substitute for P. Confirm reviewer can follow the report.
6. **Remediate:** revisit relevant lesson(s) and practice with changed inputs; close key and redo each failed skill. For cross-cutting mistakes (such as scope or evidence labels), recheck every dependent task. Record the revision date and independent result. Reassess both vetoes.
7. **Accept only when complete:** every AC is independently at 2, safety CLEAR and evidence CLEAR. A blank or unassessed field is not a pass. If no independent evidence exists yet, report NOT YET ACCEPTED.
8. **Handoff:** add project reflection, scores, source notes and remaining uncertainties to learning notes. Complete the remaining formative practice and final mastery check in the prescribed sequence. The next module is not authorized by project acceptance alone.

### 8.1 Final assessment checklist

- [ ] P1–P6 complete with original inputs, required outputs, and distinct evidence from G/I.
- [ ] All ten P address traces, all three architecture diagrams, arena ledger and both sharing/COW ledgers correct.
- [ ] All six stock/headroom rows, five host interval results, valid worker rates, plots and identity rejections correct.
- [ ] Main diagnostic report and four alternative cases correctly scoped and appropriately qualified.
- [ ] Proposed mitigations safe, cause-specific and verifiable; no real failure induced or production change performed.
- [ ] All SAMPLE/MODEL/CALC/LIVE/UNKNOWN labels, units, assumptions, limitations and relevant source links present.
- [ ] Independent verification and fresh corrections documented; sensitive evidence excluded.
- [ ] Safety veto CLEAR and evidence veto CLEAR.
- [ ] AC01–AC12 each final level 2; no averaging away failed criteria.
- [ ] P reflection and project handoff recorded; remaining module assessment gates explicitly identified.

**Assessment status:** blank until your own evidence is reviewed. This file defines an instructional threshold, not an accredited professional certification or a claim that an actual system has been tested.

**Next in project development and study:** [01-interpret-memory-metrics-and-memory-pressure.md](01-interpret-memory-metrics-and-memory-pressure.md). Use this contract throughout that assessed project. Do not proceed to Module 10 until all module exit criteria are satisfied.
