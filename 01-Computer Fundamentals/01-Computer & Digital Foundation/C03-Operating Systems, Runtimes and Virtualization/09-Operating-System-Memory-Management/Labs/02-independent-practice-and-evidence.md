# Independent Practice and Evidence — Operating System Memory Management

**Module:** 09 — Operating System Memory Management  
**File:** `Labs/02-independent-practice-and-evidence.md`  
**Phase:** I — Independent laboratory  
**Estimated focused study:** 2–3 hours (not a deadline)  
**Required route:** supplied models and cases; optional read-only observation earns no additional credit.

## 1. Purpose, entry gate and expected outcomes

This is the independent laboratory, not a second guided walkthrough. In the guided laboratory you learned to translate addresses, classify faults, draw layouts, count shared pages, interpret pressure and formulate a diagnosis. Here you must apply those methods to **fresh inputs**, without copying guided solutions. The final outcome is a reproducible evidence record showing both how you reason and what remains uncertain. Completing this file does not itself certify learner mastery.

Before starting, verify that all 11 lesson gates are independently correct (score 2), G1–G6 are complete and corrected, and the guided laboratory's safety and evidence checks have passed. Revisit any unmet prerequisite before attempting I. The [laboratory navigation guide](README.md) defines the full entry and safety contract. Use [guided laboratory](01-interpret-memory-metrics-and-memory-pressure-guided-lab.md) procedures only for remediation after recording an independent attempt, not as a source of answers during that attempt. Keep the guided record unchanged and separate.

| Task | Independent competency | Evidence to produce | Suggested minutes |
|---|---|---|---:|
| I1 | Process-specific translation and permission decisions | Nine-step trace, TLB state, shared-frame proof | 25–35 |
| I2 | Layout, fault resolution, ownership and allocator retention | Region diagram, allocation ledger, fault comparison | 25–35 |
| I3 | Resident-page sharing and COW | Frame diagram and accounting ledgers | 20–30 |
| I4 | Stocks, rates, PSI and platform metrics | Calculated timeline, two broken-scope plot segments, comparison | 30–45 |
| I5 | Diagnostic reasoning and evidence integrity | Incident report, rejected comparison, verification record | 20–35 |

The estimates sum to 120–180 minutes. Take longer if needed to correct mistakes. Equipment: paper or a plain text editor for educational notes, calculator, and the supplied fixtures. No programming, simulator installation, administrative access or new computer hardware is required. The page-table ledger is the simulator. All numbers and aliases below are invented learning data. Optional observation uses only an authorized stable computer and one permitted built-in monitor or ordinary shell. Do not run a benchmark described in a fixture.

### 1.1 Study dependencies

| Lesson | Skill reused in I |
|---|---|
| [01 — Physical versus virtual addresses](../01-physical-versus-virtual-addresses.md) | Address counts and range arithmetic |
| [02 — Process address spaces](../02-process-address-spaces-and-isolation.md) | Isolation, context and permissions |
| [03 — Pages, page tables, MMU and TLB](../03-pages-page-tables-mmu-and-tlb.md) | VPN, PFN, offset, TLB and translation |
| [04 — Page faults and mapping](../04-page-faults-demand-paging-and-memory-mapping.md) | Legal nonresident access versus invalid access |
| [05 — Process layout](../05-stack-heap-code-and-data-segments-conceptual.md) | Regions, half-open ranges and permissions |
| [06 — Allocation and lifetime](../06-allocation-deallocation-and-object-lifetime-intuition.md) | Logical allocation versus residency |
| [07 — Shared libraries and memory](../07-shared-libraries-and-shared-memory-mappings.md) | Shared frames and synchronization |
| [08 — Swap and pressure](../08-swap-pagefile-and-memory-pressure.md) | Swap stocks, paging rates, PSI |
| [09 — Resident memory and page cache](../09-resident-memory-virtual-memory-and-page-cache.md) | RSS, PSS, USS, platform definitions |
| [10 — Copy-on-write](../10-copy-on-write-and-memory-sharing-awareness.md) | Distinct first writes and frame accounting |
| [11 — Safe OOM diagnosis](../11-out-of-memory-failures-and-safe-diagnosis.md) | Scoped evidence, hypotheses and validation |

### 1.2 Independent workflow

1. Copy the blank worksheets into your own study record or work on paper. Record your attempt date, route and readiness. Keep the answer key at the end closed.
2. For each task, identify the model, scope, assumptions and input units. Write the formula or decision rule before calculating. Draw a diagram wherever the task requires one.
3. Show intermediate steps and check using a second method (inverse calculation, independent frame count, interval reconstruction or permission matrix). Record rejected comparisons explicitly rather than replacing them with zeros.
4. Commit your first attempt. Only then open the answer key. Record mistakes, corrections and which lesson you needed to revisit; do not erase the original attempt or call a copied answer independent.
5. For each incorrect core competency, repeat with fresh numbers or a changed fixture and verify independently. Apply the gate in Section 10. Do not advance if safety or evidence integrity fails.

## 2. Safety, scope and evidence contract

The entire supplied-data route is mandatory. It has **zero test payload allocation, zero intentional swap activity and zero test-file size**. Calculating a hypothetical 12 MiB arena does not mean you allocate 12 MiB. Paper diagrams do not represent real page tables. No deliberately generated memory pressure, code that allocates memory, real fork/IPC experiment, leak experiment, OOM reproduction, benchmark or stress test is permitted.

| Boundary | Mandatory rule |
|---|---|
| Authorization | Authorized stable system only; no administrator/root or privilege escalation. Cancel any privilege prompt. |
| Privacy | Use anonymous aliases and aggregate values. No actual virtual or physical addresses, memory contents, credentials, command lines, paths, usernames, PID dumps or unrelated screenshots. |
| System changes | No swap/pagefile edits, cache dropping, page size or overcommit changes, security disabling, kernel/driver modifications, or tuning. |
| Processes | Do not terminate other processes, change priorities or interrupt critical services. Close only an owned disposable blank app normally; never risk unsaved work. |
| Observation | At most one existing built-in monitor/ordinary shell and one disposable blank owned text editor; no workload batches or new threads deliberately created. |
| Sampling | Five samples 10 seconds apart, at most 60 seconds per series, at most two series per session, total session at most 15 minutes. Reuse an eligible guided observation if appropriate; no mandatory new live session. |
| Preflight | Do not launch the blank app if available headroom is uncertain, below 512 MiB, under pressure or prohibited by policy; Windows also avoid near commit limit, macOS require green pressure and adequate headroom. This is a conservative lab stop rule, not a universal OS threshold. |
| Stop | Stop immediately if responsiveness worsens, a pressure warning appears, headroom unexpectedly drops or a tool hangs. Cancel if access is restricted; use the sample route, seek local support if stability is affected. |
| Resource limits | No test-file writes, network transfers or memory probes. Ordinary monitor/app overhead is not subject to an enforceable byte ceiling. |

The optional route is observation, not an attempt to induce a before/after effect. No live test is needed to master any I task. Recording study notes is distinct from creating workload test files. If a field is unavailable mark UNKNOWN, not 0. Do not inspect real page tables, `/proc/pagemap`, raw memory or restricted mappings. Follow the detailed bounded procedure in the guided file's Section 8 if selecting optional observation; use the same scope and metric definition throughout.

| Evidence label | Meaning in this laboratory |
|---|---|
| THEORY | Explanation of a mechanism, not a measured result |
| MODEL | Explicit educational architecture or accounting assumptions |
| SAMPLE | Supplied invented case or metric dataset |
| CALC | Arithmetic derived from specified MODEL/SAMPLE or clearly identified observations |
| LIVE | Actually observed, with date/time, scope, tool/version, units, workload and limitations |
| UNKNOWN | Unavailable, unverified or insufficiently identified field |

Record source IDs and relevant sections using Section 9. Label generated solutions CALC/MODEL/SAMPLE, never LIVE. Do not claim to have executed an exercise merely because its expected result is printed. Separate a missing baseline (no interval exists), an invalid comparison (interval cannot be used), and a valid measured zero. For process comparisons record identity continuity privately without saving real PID values; an alias and same/different start context suffice.

## 3. I1 — Fresh paging exercise (MODEL E)

**Goal:** independently resolve virtual addresses and demonstrate that protection is preserved even on a TLB hit.

### 3.1 Model contract

Byte-addressed model E: 16-bit VA (0x0000–0xFFFF, 64 KiB); 15-bit PA (0x0000–0x7FFF, 32 KiB modeled RAM); page/frame size 256 B = 2^8. VPN has 8 bits and PFN has 7 bits. There are 256 virtual pages and 128 frames. Single-level abstract page table. R/W/X denote logical read/write/execute permission; X is instruction fetch. NR means legal mapped page not resident. Unlisted VPN is unmapped. Each access is one byte in user mode. No huge pages, aliases within a process, kernel mappings, ASLR, dirty/accessed accounting, cache eviction or timing unless specified. This is not an x86, Arm or RISC-V implementation. No automatic fault resolution or retry is performed in I1. A fault leaves residency unchanged.

TLB starts empty and is keyed by (process identity, VPN). A hit still requires permission checking. On a miss, consult the supplied table; only a permitted, resident mapping is installed. A missing mapping yields UNMAPPED; a prohibited access yields PERM; a legal nonresident access yields NR. None has a successful PA at that step. In actual systems architectural fault causes and refill policies vary. In this model a mapping change would require invalidating stale cached entries before reuse; no mapping changes occur in I1.

Use `VPN = floor(V / 256)`, `offset = V mod 256`, `PA = PFN × 256 + offset` only if permitted and resident. The low two hexadecimal digits represent the offset. Check `V = VPN × 256 + offset` and `0 ≤ offset < 256`; successful PA must be within 0x0000–0x7FFF. A/B intentionally share PFN 0x20 with RW rights; other resident entries are private.

### 3.2 Exact supplied table and sequence

| Process | VPN | PFN | Permission |
|---|---|---|---|
| A | 0x21 | 0x31 | RW |
| A | 0x22 | 0x02 | R |
| A | 0x23 | NR | RW |
| A | 0x60 | 0x20 | RW |
| B | 0x21 | 0x19 | RX |
| B | 0x70 | 0x20 | RW |

Trace in order without resetting between accesses:

| Step | Process | VA | Operation |
|---:|---|---|---|
| 1 | A | 0x21FF | W |
| 2 | A | 0x2200 | R |
| 3 | A | 0x2201 | X |
| 4 | B | 0x2100 | X |
| 5 | B | 0x2102 | W |
| 6 | A | 0x2303 | R |
| 7 | A | 0x2400 | R |
| 8 | A | 0x6002 | W |
| 9 | B | 0x7002 | R |

### 3.3 Worksheet and procedure

For each row: split VA; look up (process, VPN) in current TLB; record H or M; on miss find mapping; verify operation and residency; compute PA or state reason; update TLB only on permitted resident misses. Record the resulting entry set using aliases, including unchanged state on failures. A denied access on a hit must remain denied. Compare steps 8 and 9 using the frame and offset rather than comparing VA alone.

| Step | VPN | Offset | H/M | Permission / residence | OK/PERM/NR/UNMAPPED | PA or — | TLB entries after step |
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

Draw the mapping graph for A:0x60 and B:0x70 and mark the addressed byte. Explain why A and B need separate translations even where frame identity is equal. Contrast with their VPN 0x21 mappings. Answer: Can a TLB miss succeed without a page fault? Why does NR differ from PERM? Does a physical address exist for a rejected step in this model? If A writes a byte through the IPC mapping and B reads it later, what coordination is needed to establish visibility/order? Do not assert a value that was not supplied.

**Independent check:** reconstruct each VA from its quotient and remainder; for every OK row check PA by hexadecimal concatenation and decimal multiplication. Verify no unauthorized or nonresident row creates a new entry. Retain both methods in your report.

## 4. I2 — Independent allocation and layout (MODEL)

**Goal:** distinguish an object's logical lifetime, allocator-managed storage, virtual mappings and physical residency.

### 4.1 Arena ledger

Separate model from E: one 12 MiB arena, fully resident, no metadata, no other mappings, no eviction or release of backing pages during the exercise. Objects A=4 MiB and B=5 MiB. Free A, then allocate C=2 MiB from reusable blocks. Assume this request fits a suitable free block. No actual allocation is performed. Calculate live bytes and reusable bytes after each event. Draw the logical owner changes; label the unchanged mapped/resident arena underneath. Explain why returning a block to a pool need not return pages to the OS.

| Event | Live objects | Live MiB | Reusable MiB | Arena mapped MiB | Resident MiB | Check live + reusable |
|---|---|---:|---:|---:|---:|---:|
| A, B allocated | | | | | | |
| Release A | | | | | | |
| Allocate C from pool | | | | | | |

**Independent check:** sum individual object sizes and subtract from capacity; independently apply the signed change at each step. If you propose releasing pages later, state why wholly free page eligibility, allocator policy, mapping type and OS behavior matter. Do not conflate arena residency with total process RSS outside this model.

### 4.2 Construct a region diagram

Return to E for this task. This is a **new independent schematic**, not the I1 page table or a real process. Choose page-aligned, non-overlapping, half-open intervals `[start,end)` in the 16-bit virtual range (the exclusive end may be 0x10000 if necessary). Include code, data, two stacks, heap, mapped file, shared IPC and guard gap. Assign appropriate logical permissions, backing/ownership and region purpose. Mark the guard as unmapped or no-access consistently. The two stacks belong to separate threads within the same process and the heap is shared by those threads; stacks are not independently protected from other threads merely by being separate regions. Do not assume a universal order or growth direction.

| Region | Start | End exclusive | Bytes | Pages | R/W/X | Backing/owner |
|---|---|---|---:|---:|---|---|
| Code | | | | | | |
| Data | | | | | | |
| Stack 1 | | | | | | |
| Stack 2 | | | | | | |
| Heap | | | | | | |
| Mapped file | | | | | | |
| Shared IPC | | | | | | |
| Guard gap | | | | | | |

Verify alignment with `start mod 256 = end mod 256 = 0`, length `end − start`, pages `length / 256`; sorted intervals must not overlap (`end_i ≤ start_next`). Draw a labeled process layout, not just a table. Sum mapped lengths, excluding the gap if unmapped; explicitly distinguish mapped extent from RSS. Since no residency fixture is given for this layout, actual resident bytes are UNKNOWN. Label all chosen addresses MODEL.

### 4.3 Fault and mapping reasoning

Draw two paths: first permitted read of a legal nonresident file-backed page, versus read of an unmapped address. For each identify translation exception, mapping/permission lookup, possible cache hit or backing read, mapping update and retry if successful, or error if access is not legal or resolution fails. Explain why a valid mapping does not guarantee immediate RAM residency or successful resolution. Distinguish cached file data from a CPU data cache and the TLB. Compare a private file mapping (private modifications, not automatically written to underlying file through that mapping) with shared writable IPC. State one synchronization rule, such as an agreed lock protecting shared mutable records, and explain why visibility is not persistence.

## 5. I3 — Fresh sharing computations (MODEL, 4 KiB pages)

**Goal:** calculate physical duplication separately from per-process accounting. Both fixtures are independent of E and of one another. All mentioned pages resident, no aliases within a process, no metadata, zero-page or large-page effects, no other processes/mappings, and no reclamation. Use `RSS = private + shared mapped resident bytes`; `PSS = private + sum(shared page bytes / number of mappings)`; `USS = uniquely resident bytes` in this simplified no-alias model. Real tool definitions and exclusions differ. Summed PSS equals unique modeled bytes only when all sharers are included and assumptions hold; it is not a whole-system RAM reconciliation.

### 5.1 Three-process library sharing

Three processes each map the same 12 read-only library pages, plus respectively 4, 6 and 8 private pages. All page sizes 4 KiB. Calculate private resident bytes, shared contribution, RSS, PSS and USS for A/B/C. Draw a single library frame group with three mapping arrows and separate private groups. Compute unique pages and bytes, sum RSS, sum PSS and sum USS. Explain the duplication error if an engineer sums RSS to estimate actual unique data pages. Compare with three fully duplicated library groups, holding private pages constant.

| Process | Private pages / KiB | Shared pages / KiB | RSS KiB | PSS KiB | USS KiB |
|---|---|---|---:|---:|---:|
| A | | | | | |
| B | | | | | |
| C | | | | | |
| Sum | | | | | |

### 5.2 Two-process private COW

Parent and child initially share 16 private logical pages, 4 KiB each, all resident. Child writes pages 2, 3, 3, 7 in that order; parent writes different still-shared page 9. No other sharers, no alias, no metadata, no eviction, both processes stay alive; first relevant write to a still-shared logical private page creates a separate physical copy. Repeated writes to an already private page do not create another copy in this model. A logical COW write is permitted despite temporary hardware write protection; genuinely read-only mappings are different.

For each event, count distinct copied indices, remaining shared pages, private frames in each process, total unique frames, per-process RSS/PSS/USS. Draw before and after including the unchanged original page for the other process. Contrast with explicitly shared writable memory: with synchronization, modifications affect common content rather than a private copy. State the accounting boundary; real COW performance and metadata costs are not included.

| Event | Copied indices | Shared pages | Private pages per process | Unique pages | RSS each KiB | PSS each KiB | USS each KiB |
|---|---|---:|---:|---:|---:|---:|---:|
| Initial | | | | | | | |
| Child W2 | | | | | | | |
| Child W3 | | | | | | | |
| Child W3 again | | | | | | | |
| Child W7 | | | | | | | |
| Parent W9 | | | | | | | |

**Independent check:** count physical frame identities once; confirm each process still sees 16 pages and both PSS contributions sum to unique KiB. Convert unique KiB to B using 1024 B/KiB. Account for the repeated write explicitly, not simply the number of write operations.

## 6. I4 — Fresh Linux-like memory timeline (SAMPLE)

**Goal:** interpret stocks and valid interval rates, and reject a comparison when measurement identity changes. Use supplied data only. Usable RAM = 4096 MiB, swap total = 1024 MiB, counter page accounting unit = 4 KiB. Scope A has same host and boot through t20; t30 monitoring identity changes to B (restart or changed scope); do not assume equivalence. Latency is a supplied same-logical-benchmark observation; never run it. PSI some total is in microseconds; sizes in MiB; `pswpin` and `pswpout` are cumulative page counts. All rows are synthetic. Page accounting unit is given here, not a universal platform assumption.

| t(s) | Scope identity | Free | Available | Swap occupied | pswpin | pswpout | PSI some total | Latency ms |
|---:|---|---:|---:|---:|---:|---:|---:|---:|
| 0 | A | 128 | 1536 | 256 | 500 | 2000 | 200000 | — |
| 10 | A | 100 | 512 | 320 | 660 | 18544 | 1200000 | 80 |
| 20 | A | 160 | 1024 | 320 | 660 | 18544 | 1200000 | 38 |
| 30 | B | 200 | 1200 | 64 | 40 | 100 | 10000 | 35 |
| 40 | B | 190 | 1180 | 64 | 40 | 100 | 10000 | 36 |

### 6.1 Calculations and comparison rules

Compute each row's availability percentage = available / usable × 100; physical non-free percentage = (usable − free) / usable × 100; swap occupancy percentage = occupied / swap total × 100. Non-free is not necessarily the tool's used metric. Available is an estimate, not a guarantee of allocation. Preserve raw values before rounding percentages to two decimal places.

For each adjacent pair, first verify scope identity, positive elapsed time, unchanged counter definition/unit, monotonic counters and comparable workload. Only then calculate `swap-in rate = (current pswpin − previous pswpin) × 4 / elapsed seconds` KiB/s and equivalent swap-out rate. `PSI some % = Δsome_total_us / (elapsed seconds × 1,000,000) × 100`. This is the fraction of time with some memory stall in the measured scope, not a percentage of RAM or a sum of task times. At t0 no prior baseline exists. The A→B rate is invalid even if its counters happened to rise. Stocks at t30 remain interpretable within B; never treat invalid rates as zeros. Distinguish rate from occupancy and net change; in/out counters alone need not exactly reconcile stock changes on real systems. Do not force different measurement domains into one ledger.

| t(s) | Available % | Non-free % | Swap occupied % | Swap-in KiB/s | Swap-out KiB/s | PSI some % | Scope validity / reason |
|---:|---:|---:|---:|---:|---:|---:|---|
| 0 | | | | | | | |
| 10 | | | | | | | |
| 20 | | | | | | | |
| 30 | | | | | | | |
| 40 | | | | | | | |

Write the numerator and denominator of each calculation. Reconstruct a page delta from rate × interval / 4 as a second check. Convert PSI percentage back to microseconds. Draw an availability/pressure chart or two aligned charts with separate segments for scope A (0, 10, 20 s) and B (30, 40 s). Do not connect across t20–t30; mark missing/invalid rate points rather than interpolating. Label units, time, scope and evidence SAMPLE/CALC. Compare t10 and t20 latency, available memory, paging and stalls. Is there evidence of active pressure? Does fixed occupancy alone explain latency? Can recovery across A→B be inferred? Explain why cache reclamation can support availability and why not every cached byte is immediately reclaimable. Distinguish TLB, CPU data cache, file page cache, device cache and application cache.

### 6.2 Windows-like comparison (SAMPLE)

System commit charge 10 GiB; commit limit 12 GiB; process private commit 2 GiB; process working set 0.75 GiB. Define all three metric categories (system commitment, private commitment, working set), then calculate system commit fraction and headroom. Are they additive? Does private commit equal disk pagefile occupancy? Does this sample establish allocation success, memory pressure or physical RAM size? State missing evidence and the need for scope and exact tool labels.

### 6.3 macOS-like comparison (SAMPLE)

Physical Memory 8 GiB, Swap Used 1 GiB, Memory Pressure green, compressed 0.5 GiB, stable responsiveness. Explain the difference between a pressure indicator, compression and swap occupancy. Can you derive swap activity or Linux PSI from these fields? Is green a guarantee of no future resource constraint? Explain why different operating system counters should not be added or treated as equivalent.

| Case | Metric and scope | Calculation / interpretation | What remains unknown |
|---|---|---|---|
| Windows | | | |
| macOS | | | |

## 7. I5 — Diagnostic reasoning and independent evidence (SAMPLE)

**Goal:** infer a plausible constraint without claiming a root cause unsupported by evidence. A process receives an allocation error on a 32-bit executable with a request for a large contiguous virtual range. Available host RAM 5 GiB; process virtual space fragmented; no exact largest-free-range evidence. These are the supplied observations, not a real incident. Determine what additional evidence would discriminate between virtual-range shortage, process limits, commitment constraint and other allocation failures. Physical contiguity and virtual contiguity are not interchangeable. A contiguous virtual buffer may map noncontiguous physical pages under paging; hardware/device constraints are outside this case. Do not assume every 32-bit process can use 4 GiB of user addresses. Do not attempt the allocation.

### 7.1 Incident worksheet

| Field | Independent response |
|---|---|
| Observation (quote the supplied facts, SAMPLE) | |
| Scope and process identity | |
| Most plausible hypothesis and why | |
| Evidence supporting it | |
| Alternative hypothesis / evidence against overclaim | |
| Missing confirmation (allocation size/error, exact limit, approved aggregate summary) | |
| Safe mitigation proposal, not executed | |
| Validation conditions and observable success criteria | |
| Remaining uncertainty and status (UNKNOWN where applicable) | |

Draw an invented schematic showing two free virtual intervals separated by a mapped interval. Use arbitrary small values; show that total free extent may exceed request size yet largest hole may be smaller. This illustration is not evidence of the case's real largest hole. Propose smaller chunks (if the algorithm supports them) or a compatible wider-address build in a future authorized environment. Explain correctness, compatibility and performance trade-offs. Specify a same-logical-workload validation with equivalent output, allocation success, no recurrence under the agreed workload, and memory/latency checks. Do not modify a real workload or configuration during this lab. No memory dumps or actual address lists; request an approved sanitized summary, not raw mappings. If an environment is unstable, stop and seek support.

### 7.2 Identity rejection exercise

Two process observations have the same displayed PID and name but different start identities. The user-visible identifier is a reusable label, not proof of continuity. Provide a rejection explanation for any per-process delta. If desired use an invented alias pair and arbitrary metrics marked SAMPLE; do not collect or publish actual PIDs. Do not transfer a baseline from one process to another. A valid comparison needs the same process instance, scope, metric definition, units and interval. State what evidence would be sufficient to establish continuity in an authorized setting.

### 7.3 Optional observation appendix (no additional credit)

You may reuse the eligible G observation without claiming a new measurement; identify its original date and scope and analyze it separately. Otherwise select the sample route by default or use the guided file's exact Section 8 read-only procedure if the Section 2 preflight passes. Windows: Task Manager Performance > Memory, named process metrics only if permitted, or Resource Monitor instead (not both). macOS: Activity Monitor Memory, exact labels and pressure color. Linux: existing System Monitor or the prewritten ordinary-shell route in G5, no installations, no raw mappings; aggregate selected counters only. Preserve documented units, do not compare default Windows Memory column to Linux RSS without confirming its definition. Do not assume host-visible totals are container limits. Follow the stated sampling and stop rules, do not add new workloads, and never recreate the supplied error or pressure. If not performed, record `UNKNOWN — no live testing; supplied cases completed`. A missing field never blocks sample mastery.

| Field | Record (blank; do not fabricate) |
|---|---|
| Route, date/time, OS/version and tool | |
| Scope (host/VM/container/process), alias and identity continuity | |
| Workload (ordinary activity only), preflight and stop conditions | |
| Metric labels, units and source definition | |
| Sampling interval, observed limitations | |
| Source of reused observation (if applicable) | |

| Relative time | Scope/alias | Physical total label/unit | Available/free label/unit | Resident or exact process metric | Virtual/commit label/unit | Swap stock | Pressure/activity | Limitations |
|---|---|---|---|---|---|---|---|---|
| t0 | | | | | | | | |
| t10 | | | | | | | | |
| t20 | | | | | | | | |
| t30 | | | | | | | | |
| t40 | | | | | | | | |

If observation is skipped, keep this appendix unfilled apart from route/reason; sample I4 and I5 remain required. If performed, verify identity and units; stop within the session limit, close owned blank app normally, and redact confidential details before retaining the record. Do not invent a missing metric, imply simultaneous sampling across separate tools, or claim a mitigation was tested.

---

## 8. Answer key — open only after recording your independent attempt

**All following values are MODEL/SAMPLE/CALC, not LIVE.** Compare each intermediate step as well as final answer. Alternative diagrams are acceptable if they preserve all assumptions and constraints. A correct number obtained from the key does not demonstrate independent mastery.

### 8.1 I1 — Exact roadmap answer key

| Step | VPN | Offset | TLB | Result | PA |
|---:|---|---|---|---|---|
| 1 | 0x21 | 0xFF | M | OK | 0x31FF |
| 2 | 0x22 | 0x00 | M | OK | 0x0200 |
| 3 | 0x22 | 0x01 | H | PERM | — |
| 4 | 0x21 | 0x00 | M | OK | 0x1900 |
| 5 | 0x21 | 0x02 | H | PERM | — |
| 6 | 0x23 | 0x03 | M | NR | — |
| 7 | 0x24 | 0x00 | M | UNMAPPED | — |
| 8 | 0x60 | 0x02 | M | OK | 0x2002 |
| 9 | 0x70 | 0x02 | M | OK | 0x2002 |

For step 1, 0x21FF = 8703 = 33 × 256 + 255; PFN 0x31 = 49, so PA = 49 × 256 + 255 = 12799 = 0x31FF. Step 2: 0x2200 = 34 × 256 + 0; 2 × 256 = 512 = 0x0200. Step 3: 0x2201 uses cached A:0x22 but R only; X denied. Step 4: B:0x21 is a different key from A:0x21; PFN 0x19 = 25, PA 6400 = 0x1900. Step 5: cached RX cannot permit W. Step 6: legal read but no resident PFN; NR, no PA. Step 7: absent mapping, UNMAPPED, no PA. Step 8: offset 2, PFN 32 → 8194 = 0x2002. Step 9: same frame and offset, same physical byte, different virtual key. Successful misses are not necessarily faults; no new entry on denied, NR or unmapped steps. The subsequent real kernel's handling of a legal NR fault is not simulated.

| After step | Cached keys (process:VPN) | Change |
|---:|---|---|
| 1 | A:21 | Install RW → 31 |
| 2 | A:21, A:22 | Install R → 02 |
| 3 | A:21, A:22 | None; permission failure |
| 4 | A:21, A:22, B:21 | Install RX → 19 |
| 5 | A:21, A:22, B:21 | None; permission failure |
| 6 | A:21, A:22, B:21 | None; nonresident |
| 7 | A:21, A:22, B:21 | None; unmapped |
| 8 | A:21, A:22, B:21, A:60 | Install RW → 20 |
| 9 | A:21, A:22, B:21, A:60, B:70 | Install RW → 20 |

All two-digit values in the table are hexadecimal. Five OK, two PERM, one NR, one UNMAPPED; seven misses, two hits. The shared-frame diagram:

```text
A: VA 0x6002 → (A, VPN 0x60, offset 0x02) ─┐
                                           ├─ PFN 0x20, byte offset 2 → PA 0x2002
B: VA 0x7002 → (B, VPN 0x70, offset 0x02) ─┘
Both RW; coordination needed for meaningful shared mutable data.
A VPN 0x21 → private PFN 0x31; B VPN 0x21 → private PFN 0x19.
```

### 8.2 I2 — Arena and layout

| Event | Live objects | Live MiB | Reusable MiB | Arena mapped MiB | Resident MiB |
|---|---|---:|---:|---:|---:|
| Start | A 4, B 5 | 9 | 3 | 12 | 12 |
| Release A | B 5 | 5 | 7 | 12 | 12 |
| Allocate C | B 5, C 2 | 7 | 5 | 12 | 12 |

Check 9+3=5+7=7+5=12. Freeing A changes logical ownership; backing residency does not change by assumption. Reuse satisfies C from free capacity. A possible schematic (not an allocator's actual placement):

```text
A 4 | B 5 | reusable 3       → reusable 4 | B 5 | reusable 3
                             → C 2 | reusable 2 | B 5 | reusable 3
Mapped/resident arena: 12 MiB throughout (MODEL)
```

One valid region layout for E (others accepted):

| Region | Start | End exclusive | B | Pages | Permissions | Ownership/backing |
|---|---|---|---:|---:|---|---|
| Code | 0x1000 | 0x1200 | 512 | 2 | RX | Executable file, private logical mapping |
| Data | 0x2000 | 0x2100 | 256 | 1 | RW | Process-private data |
| Heap | 0x3000 | 0x3400 | 1024 | 4 | RW | Private anonymous allocation |
| File | 0x4000 | 0x4200 | 512 | 2 | R | File-backed, private |
| Shared IPC | 0x5000 | 0x5100 | 256 | 1 | RW | Intentional shared object |
| Stack 1 | 0x6000 | 0x6200 | 512 | 2 | RW | Thread 1, process address space |
| Guard gap | 0x6200 | 0x6300 | 256 | 1 | — | Unmapped |
| Stack 2 | 0x6300 | 0x6500 | 512 | 2 | RW | Thread 2, process address space |

Mapped total 14 pages = 3584 B = 3.5 KiB, excluding one unmapped guard page and all unspecified gaps. No RSS can be calculated without residency. All endpoints are multiples of 256 and sorted intervals nonoverlapping. Example diagram:

```text
Process A (MODEL, schematic)
 code RX       data RW     heap RW ← thread 1 and thread 2
 file R        IPC RW ↔ authorized peer
 stack 1 RW    unmapped guard    stack 2 RW
```

Legal nonresident read → translation exception → mapping/permission verified → obtain file page from cache or backing storage → install mapping/invalidate as required → retry if successful. Resolution can fail (e.g., backing error or limit). Invalid unmapped read → no legal mapping → report invalid access under platform policy; no normal demand paging of that region. Cache hit can avoid storage I/O. A private mapping preserves private write semantics; shared writable mapping exposes common changes subject to synchronization/permissions. An agreed mutex serializes access to a shared counter. Persistence requires separate storage semantics, not just visibility. File-page cache holds data in RAM, not address translations or CPU cache lines.

### 8.3 I3 — Library and COW accounting

12 shared pages × 4 KiB = 48 KiB. Private sizes: 4×4=16, 6×4=24, 8×4=32 KiB. Each proportional share is 48/3=16 KiB. 

| Process | Private KiB | Shared mapped KiB | RSS KiB | PSS KiB | USS KiB |
|---|---:|---:|---:|---:|---:|
| A | 16 | 48 | 64 | 32 | 16 |
| B | 24 | 48 | 72 | 40 | 24 |
| C | 32 | 48 | 80 | 48 | 32 |
| Sum | 72 | 144 | 216 | 120 | 72 |

Unique = (12+4+6+8)×4 = 30 pages ×4 = 120 KiB = 122880 B. Summed RSS counts shared pages three times (extra 96 KiB). Fully duplicated libraries: 216 KiB under the same assumptions; sharing saves 96 KiB. PSS sum equals unique in this closed model.

```text
A private 4 pages ─┐
B private 6 pages  ├─ distinct private groups; no overlap
C private 8 pages ─┘
A library mapping ─┐
B library mapping ─┼─ one shared 12-page library group (R)
C library mapping ─┘
```

COW: distinct written indices {2,3,7,9}. Each first relevant write while still shared separates the pair; subsequent write to index 3 by child creates no extra frame. Every split leaves one original frame and one copy, both now private within the two-process scope. RSS each = 16×4=64 KiB throughout. PSS each = private KiB + shared KiB/2. USS each = private KiB.

| Event | Copied indices | Shared pages | Private pages each | Unique pages | RSS each KiB | PSS each KiB | USS each KiB |
|---|---|---:|---:|---:|---:|---:|---:|
| Initial | none | 16 | 0 | 16 | 64 | 32 | 0 |
| Child W2 | 2 | 15 | 1 | 17 | 64 | 34 | 4 |
| Child W3 | 2,3 | 14 | 2 | 18 | 64 | 36 | 8 |
| Child W3 again | 2,3 | 14 | 2 | 18 | 64 | 36 | 8 |
| Child W7 | 2,3,7 | 13 | 3 | 19 | 64 | 38 | 12 |
| Parent W9 | 2,3,7,9 | 12 | 4 | 20 | 64 | 40 | 16 |

Final unique bytes = 20×4 KiB = 80 KiB = 81920 B; remaining shared = 12×4=48 KiB. Sum RSS=128 KiB; sum PSS=80 KiB; sum USS=32 KiB. Check 12+4+4=20 frames and 12+4=16 pages per process. Each gets 24 KiB proportional share +16 KiB private. 

```text
Before: parent and child each map 16 common frames (private logical semantics)
After:  parent private {2,3,7,9}  ─→ 4 frames (one modified by parent)
        child private  {2,3,7,9}  ─→ 4 other frames (three modified by child)
        parent + child remaining indices ─→ 12 common frames
Total 20 frames. No explicit shared-writable IPC behavior implied.
```

### 8.4 I4 — Exact roadmap stock and rate key

| t | Available % | Non-free % | Swap occupied % | Swap-in KiB/s | Swap-out KiB/s | PSI some % |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | 37.50 | 96.88 | 25.00 | — | — | — |
| 10 | 12.50 | 97.56 | 31.25 | 64 | 6617.6 | 10 |
| 20 | 25.00 | 96.09 | 31.25 | 0 | 0 | 0 |
| 30 | 29.30 | 95.12 | 6.25 | invalid | invalid | invalid |
| 40 | 28.81 | 95.36 | 6.25 | 0 | 0 | 0 |

Intermediate calculations:

| t(s) | Availability numerator / total MiB | Non-free numerator / total MiB | Swap numerator / total MiB |
|---:|---|---|---|
| 0 | 1536/4096 | (4096−128)/4096 = 3968/4096 | 256/1024 |
| 10 | 512/4096 | (4096−100)/4096 = 3996/4096 | 320/1024 |
| 20 | 1024/4096 | (4096−160)/4096 = 3936/4096 | 320/1024 |
| 30 | 1200/4096 | (4096−200)/4096 = 3896/4096 | 64/1024 |
| 40 | 1180/4096 | (4096−190)/4096 = 3906/4096 | 64/1024 |

Multiply fractions by 100. Use exact inputs before rounding. t0→10: Δin=660−500=160 pages, 160×4/10=64 KiB/s; Δout=18544−2000=16544 pages, 16544×4/10=6617.6 KiB/s. PSI Δ=1200000−200000=1000000 µs, elapsed 10000000 µs, so 10%. Inverse check: 6617.6×10/4=16544 pages; 10%×10000000 µs=1000000 µs. t10→20: all three counter deltas zero over 10 s, all rates zero. t20→30 invalid: changed identity and reset-like counters, no valid delta even if numbers had increased. t30→40 valid within B, all three deltas zero over 10 s. t0 has no prior baseline.

Plot coordinates (not a continuous series): A availability (0,37.50), (10,12.50), (20,25.00); B (30,29.30), (40,28.81). A PSI interval-end values (10,10), (20,0); B (40,0); leave baseline and invalid boundary unplotted. Separate axes/units for KiB/s and percentages. Annotate scope boundary. At t10, falling availability, swap transfers, PSI stalls and 80 ms latency support pressure; at t20 availability improves, recorded swap activity and PSI stall delta zero, latency 38 ms. Occupied swap stays at 320 MiB, so occupancy alone does not explain slowdown. These observations support improved conditions **within A**, not a proven causal model or diagnosis of recovery across B. B values are interpretable independently. No universal pressure threshold is implied. Clean valid file-cache data may be reclaimable, dirty data may require writeback, and locked/in-use pages can constrain reclaim. Page cache holds file data; hardware caches hold blocks, TLB holds translations, device cache buffers storage and application cache belongs to the runtime.

Windows-like: 10/12 ×100 = 83.333...%=83.33%; headroom = 12−10=2 GiB. System charge measures backing commitments in scope; limit is the commitment ceiling under current conditions. Private commit 2 GiB is process-private committed memory; working set 0.75 GiB represents resident pageable memory accounted to that process, not its commitment. Some nonpageable/large-page allocations are excluded. No addition or inference about pagefile occupancy, installed RAM or success of a particular request; obtain actual request/limit, exact counters and pressure/activity evidence. macOS-like: green pressure and stable response do not show clear current harmful pressure in this sample; 1 GiB swap used is a stock, compressed 0.5 GiB is a distinct category, and neither supplies a rate or cumulative Linux PSI stall time. No guarantee of future success. Preserve scope, metric and unit rather than translating them into Linux RSS/PSS/PSI.

### 8.5 I5 — Diagnosis and identity

A virtual contiguous-range constraint is plausible because the executable is 32-bit, a large contiguous virtual request failed, and fragmentation was reported. Host available 5 GiB does not refute a process-specific address-space constraint. It is not proved: largest free range, actual requested size, exact API error and applicable process limits are missing. Commitment or other allocation constraints remain possible. A schematic example: two 4-unit holes separated by a mapped region offer 8 units total, but neither fits a 6-unit contiguous request. Physical frames need not be contiguous for a normal contiguous virtual allocation. The diagram is invented, not an actual map.

```text
Virtual range (illustrative units)
[free 4] [mapped 3] [free 4]
Total free = 8; largest free interval = 4; request 6 cannot fit here.
```

Ask for authorized aggregate free-range summary, applicable limits and precise error/request, not addresses/dumps. Propose chunking if suitable or a compatible wider-address build; validate later with same logical workload, correct equivalent output, successful allocation, no repeated error, comparable latency/memory observations and documented uncertainty. No real workload change or capacity purchase is authorized by this exercise. Different start identity invalidates per-process comparison even if names/PIDs match: reject delta. Mark observation and hypothesis separately. If live testing skipped, record it, no penalty.

## 9. Evidence package and targeted source register

Submit **one distinct I worksheet**, separate from G. Include date/attempt ID; I1 trace and mapping diagram; I2 ownership ledger, region map and fault flow; I3 frame diagram and accounting; I4 calculations, scope-broken plots and Windows/macOS comparison; I5 incident report and identity rejection; source links with relevant sections and accessibility; optional observation appendix only if performed; correction and retest history. Each formula must include intermediate inputs and units. Use the [learning notes](../learning-notes.md) as the learner-owned record; do not insert sensitive observations in it.

Source IDs below correspond to the module roadmap register; use relevant links for checking **after your independent attempt**, not for copying the answer key. These are mechanism/metric references, not sources of the invented fixtures. Record which section you actually read and whether accessible. Version-specific and platform-specific definitions must be checked before live comparison.

| ID | Targeted reference | Relevant use |
|---|---|---|
| R01 | [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/) | Paging, TLB and free-space management |
| R02 | [Linux memory management concepts](https://docs.kernel.org/admin-guide/mm/concepts.html) | Reclaim, page cache and anonymous pages |
| R03 | [Linux page tables](https://docs.kernel.org/mm/page_tables.html) | Translation, PFN, hierarchy; E remains artificial |
| R05 | [mmap(2)](https://man7.org/linux/man-pages/man2/mmap.2.html) | Private/shared, file-backed mappings and permissions |
| R06 | [fork(2)](https://man7.org/linux/man-pages/man2/fork.2.html) | Separate process memory and Linux COW |
| R07 | [free(1)](https://man7.org/linux/man-pages/man1/free.1.html) | Free, available and tool-version definitions |
| R09 | [malloc(3)](https://man7.org/linux/man-pages/man3/malloc.3.html) | Allocation failures and allocator behavior |
| R11 | [Linux proc documentation](https://docs.kernel.org/filesystems/proc.html) | Resident accounting, meminfo and scope caveats |
| R12 | [Pressure Stall Information](https://docs.kernel.org/accounting/psi.html) | Some/full totals, microseconds, intervals |
| R13 | [Control group v2](https://docs.kernel.org/admin-guide/cgroup-v2.html) | Resource scope and limits |
| R14 | [Windows virtual address spaces](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/virtual-address-spaces) | Process addresses and range limits |
| R15 | [Windows working set](https://learn.microsoft.com/en-us/windows/win32/memory/working-set), [page files](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/introduction-to-the-page-file) | Residency and commitment |
| R16 | [PROCESS_MEMORY_COUNTERS_EX](https://learn.microsoft.com/en-us/windows/win32/api/psapi/ns-psapi-process_memory_counters_ex) | Working-set and private commitment definitions |
| R17 | [Apple Activity Monitor memory](https://support.apple.com/en-lamr/guide/activity-monitor/actmntr1004/mac) | Pressure, swap used, compression; regional official documentation may be inaccessible |
| R18 | [vmstat(8)](https://man7.org/linux/man-pages/man8/vmstat.8.html) | Interval output versus first boot-average rate line |
| R19 | [Linux overcommit accounting](https://docs.kernel.org/mm/overcommit-accounting.html) | Policy-specific commitments |

| Task / claim | Source ID and section | Date / status | Definition or limitation in own words |
|---|---|---|---|
| | | | |

## 10. Independent assessment, correction and project handoff

Scoring: 0 = incorrect/unable; 1 = partial/guided; 2 = independently correct, justified and reproducible. Each of the five tasks must meet its full criteria, not an average score. A missing optional live observation is not a failure. Any unsafe action or fabricated/misrepresented evidence vetoes advancement even if arithmetic is correct. Stop unsafe activity, correct record and repeat paper route before further progression.

| Gate | Score 2 requires | Score (0–2) | Evidence / retest |
|---|---|---|---|
| I1 | All nine traces, permissions, TLB states, shared-byte proof and fault distinctions correct | | |
| I2 | All ledger rows balance, complete aligned nonoverlapping layout with permissions, correct fault and sharing explanation | | |
| I3 | All library/COW accounting, repeated-write analysis and frame conservation correct | | |
| I4 | All row fractions, valid rates, rejected A→B interval, separate plots, both OS cases and pressure inference correct | | |
| I5 | Plausible not proven diagnosis, rejected PID delta, safe scoped mitigation/validation, complete evidence record | | |
| Safety veto | All procedural boundaries respected | pass/fail | |
| Evidence veto | Every label, comparison, source and claimed observation honest and reproducible | pass/fail | |

### 10.1 Fresh remediation route

Use the following supplementary fixtures only after identifying your errors. They are additional MODEL/SAMPLE practice, not substitutes for completing original I. Do not look at the checks below before attempting. For any unsuccessful retest change the numbers again or ask a reviewer for a fresh fixture; record the new assumption and verify using a second method.

- I1: E, empty TLB, A VPN 0x11 → PFN 0x3A R; B VPN 0x11 → PFN 0x04 RW. A R 0x11FE, A W 0x1100, B W 0x1100. Determine PA/status/H/M and why two VAs can differ in physical result.
- I2: 10 MiB resident arena, A 2 and B 3 MiB; release B, allocate C 4 MiB from reusable capacity, assuming a suitable block. Draw new aligned region intervals and check length/permission independently.
- I3: 10 shared pages of 4 KiB, two private logical processes; child writes indices 1,1,4 then parent writes 8, all remain resident. Recompute unique, RSS, PSS, USS.
- I4: same-scope 8 s interval, 4 KiB units, swap-in count 10→42, swap-out 50→114, PSI some total 100000→900000 µs. Then changed identity with numerically higher counters. Calculate only valid rates and explain rejection.
- I5: a worker returns allocation error with host available 4 GiB but no process limit information. Write two plausible hypotheses, one discriminator for each and a non-destructive validation proposal; reject any PID-reuse delta.

Retest checks (CALC): I1 M OK 0x3AFE, H PERM no PA, M OK 0x0400; I2 live/reusable 5/5→2/8→6/4 MiB, arena 10; I3 3 copies, 13 unique pages=52 KiB, 7 shared, RSS each 40, USS each 12, PSS each 26 KiB; I4 16 KiB/s in, 32 KiB/s out, PSI 10%, changed identity invalid; I5 no confirmed cause without matched scope and error/limit evidence, no real workload changes. Diagram alternatives valid only when all model and alignment checks pass.

| Date / task | Original error | Mechanism or formula corrected | New input / source | Independent retest result | Score |
|---|---|---|---|---|---|
| | | | | | |

Review again the next day and one week later in your learning notes, explaining the mechanism without looking. If any gate remains 0 or 1, revisit the relevant lesson, complete a fresh calculation or diagnosis, and retain the correction. Do not equate time spent with mastery.

### 10.2 Completion checklist

- [ ] I1 nine-step trace, mapping diagram and TLB state correct independently.
- [ ] I2 arena ledger, memory layout and fault/mapping comparison correct independently.
- [ ] I3 library and COW accounting checked by two methods.
- [ ] I4 all stocks, rates, rejected interval, scope-broken chart and platform comparisons correct.
- [ ] I5 complete diagnostic ledger, identity rejection and safe validation plan.
- [ ] Source register completed with actual reading status; missing fields marked UNKNOWN.
- [ ] Corrections and fresh retests documented; each core task score 2.
- [ ] Safety and evidence vetoes clear; no fabricated live data or sensitive information.
- [ ] Independent record remains distinct from G and learning-note reflection is complete.

Once all gates are satisfied, read [Projects/README.md](../Projects/README.md), then the [project acceptance criteria](../Projects/project-acceptance-criteria.md) before attempting the assessed project. They are scheduled downstream files; do not substitute guided or independent answers for project evidence. Return to the [module README](../README.md) for the overall sequence. This finishes the laboratory phase, not the module's final mastery assessment. Do not advance until explicitly ready.
