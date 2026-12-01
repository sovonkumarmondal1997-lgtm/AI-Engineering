# Formative Practice Questions — Operating System Memory Management

**Module:** 09 — Operating System Memory Management  
**Stage:** Stage 0 — Computer & Digital Foundation; C03 — Operating Systems, Runtimes and Virtualization  
**File:** `practice-questions.md`  
**Assessment type:** Formative, independent, closed notes, calculator permitted  
**Required question set:** F01–F33 (three questions per theoretical lesson)

## 1. Purpose and learning contract

This file helps you discover gaps before the module exit assessment. It tests whether you can reason from the assumptions of a model, perform calculations with units, explain architectural mechanisms, and interpret evidence without making unsupported diagnoses. It is not the final knowledge or practical examination. Do not treat a correct answer read from the key as independent mastery.

Use this practice set progressively after each numbered lesson and again after the assessed project. If you are following the development sequence, all eleven theoretical lessons, guided and independent laboratories, and project instructional materials precede this file. Their delivery does not establish that you have completed them. Consult the [module README](README.md) for the overall sequence and [learning notes](learning-notes.md) for the reasoning log. Before a full-module attempt, confirm readiness in the parent module and review your own learning gaps; perform the closed-notes attempt separately from that review.

### 1.1 Outcomes

You should be able to distinguish addresses and stored data; compute capacity and address translation; explain protection, demand paging, and memory-region purposes; distinguish object lifetime, allocation and residency; calculate shared memory and copy-on-write consumption; interpret memory stocks and interval rates; and classify allocation failures using scope-specific evidence. You should also know when a measurement cannot answer the question asked.

### 1.2 Materials and safe boundaries

Use paper, a calculator, and optionally an ordinary document editor for your own written answers. No programming, installation, live benchmark, system inspection, administrative access or specialized hardware is needed. Every input below is an educational MODEL or SAMPLE, not a real process address or observation. Your arithmetic is CALC; mechanisms explained in words are THEORY. UNKNOWN means a fact is absent or not verified, not zero. Do not mark supplied inputs or answer keys LIVE.

Do not generate memory pressure, allocate buffers to test the numbers, induce OOM, disable swap/pagefiles, drop caches, change configuration, inspect actual page tables or process memory, access private mappings, or terminate processes. Do not include real addresses, PIDs, paths, credentials, memory contents, or other confidential information in your report. No live route is required or rewarded here. If your device is unstable, stop practical activity and seek appropriate support.

### 1.3 Attempt procedure

1. Select a completed lesson block or all eleven blocks. Record date and whether this is a first attempt or a retest. Close the lessons, notes, prior lab/project answers, and Sections 4–6 of this file until you have recorded your own answers.
2. For every question, identify what is given, what is asked, and any model assumptions. Draw a small diagram when a relationship needs explanation. Show formulas, intermediate values, units, and the conclusion for calculations. For conceptual questions explain the mechanism and at least the requested qualification or exception.
3. Independently check your answers before opening the key: reverse a calculation, balance a ledger, compare a frame set or reason from permissions. Record the method and any discrepancy. A correct final number without reasoning is only partial evidence.
4. After completing the attempt, compare against the original key and expanded solutions in Section 4. Record your initial score before making corrections. Diagnose the precise error (assumption, unit, arithmetic, scope, mechanism, evidence, or safety).
5. Reopen the corresponding lesson. Explain the correction in your own words; then close the material and solve the associated fresh question in Section 5 without the key. If you still need guidance, use another changed-input fixture and record the retest honestly.
6. Record corrected independent evidence in the tracker. Keep first-attempt and remediated results separate. Use spaced recall the next day and one week later; recall mechanisms, not answer strings.

Suggested pacing: tackle three questions after each lesson, then complete a full closed-notes review. This is a study aid, not a new deadline or additional compulsory duration beyond the roadmap's study plan.

### 1.4 Question-to-lesson map

| Questions | Lesson to revisit | Core evidence |
|---|---|---|
| F01–F03 | [01-physical-versus-virtual-addresses.md](01-physical-versus-virtual-addresses.md) | Address count, addressable unit, theoretical versus usable range |
| F04–F06 | [02-process-address-spaces-and-isolation.md](02-process-address-spaces-and-isolation.md) | Process-specific mapping, R/W/X, thread address space |
| F07–F09 | [03-pages-page-tables-mmu-and-tlb.md](03-pages-page-tables-mmu-and-tlb.md) | VPN/offset/PFN, translation, TLB protection |
| F10–F12 | [04-page-faults-demand-paging-and-memory-mapping.md](04-page-faults-demand-paging-and-memory-mapping.md) | Legal faults, mapping axes, resident subset |
| F13–F15 | [05-stack-heap-code-and-data-segments-conceptual.md](05-stack-heap-code-and-data-segments-conceptual.md) | Region purpose, half-open intervals, implementation variation |
| F16–F18 | [06-allocation-deallocation-and-object-lifetime-intuition.md](06-allocation-deallocation-and-object-lifetime-intuition.md) | Allocation ledger, lifetime, retention versus leak |
| F19–F21 | [07-shared-libraries-and-shared-memory-mappings.md](07-shared-libraries-and-shared-memory-mappings.md) | Shared physical frames, IPC, synchronization and accounting |
| F22–F24 | [08-swap-pagefile-and-memory-pressure.md](08-swap-pagefile-and-memory-pressure.md) | Occupancy versus activity, interval rate, PSI scope |
| F25–F27 | [09-resident-memory-virtual-memory-and-page-cache.md](09-resident-memory-virtual-memory-and-page-cache.md) | RSS/PSS/USS, availability, commitment and metric semantics |
| F28–F30 | [10-copy-on-write-and-memory-sharing-awareness.md](10-copy-on-write-and-memory-sharing-awareness.md) | Distinct COW writes, physical versus logical sharing |
| F31–F33 | [11-out-of-memory-failures-and-safe-diagnosis.md](11-out-of-memory-failures-and-safe-diagnosis.md) | Scoped OOM, headroom, device-domain diagnosis and safety |

## 2. Model and notation contract

Read these assumptions as part of the question paper, not as additional questions. Use the stated independent model for each problem. Do not apply model E's page size to questions that explicitly use 4 KiB pages or MiB-sized arenas.

- B = byte, KiB = 1024 B, MiB = 1024 KiB, GiB = 1024 MiB. Decimal GB is different. `0x` denotes hexadecimal. When a problem labels an addressable unit of 2 B, the address label is the unit index, not a byte offset.
- **MODEL E:** byte-addressed, 16-bit VA (0x0000–0xFFFF; 64 KiB), 15-bit PA (0x0000–0x7FFF; 32 KiB modeled RAM), 256 B pages/frames, 256 VPNs and 128 PFNs. Single-level abstract table. All accesses are one byte, user-mode. Unspecified VPNs are unmapped. R/W/X denote logical permission. A denied, nonresident or unmapped access has no usable PA at that step. No aliases within a process, huge pages, ASLR, kernel mappings or dirty/accessed accounting unless specified.
- The model's TLB is keyed by process identity and VPN, populated only after a permitted resident lookup, with no eviction unless stated; a cached translation does not bypass permissions. Invalidate affected entries before reuse after mapping changes. A TLB miss can be resolved without a page fault. Actual architectures differ.
- For the demand-zero calculation F10, assume initially nonresident private pages, ordinary first-write materialization, no other access, readahead, reclaim, sharing or accounting metadata. The three written pages each obtain a distinct resident frame. For F16 assume the arena is fully resident throughout and there is no metadata, fragmentation preventing the stated reuse, mapping release or reclaim. "Free" in that ledger is reusable allocator capacity, not system free RAM.
- For sharing calculations F19, F26 and F28, assume all listed pages are resident, each process maps its stated shared pages once, no additional mappings, outside sharers, metadata, eviction or deduplication. F28 means two processes sharing six logically private COW pages initially; no other references and no extra frame on repeated writes to an already private page. A first write to a still-shared page separates it into two frames. All page-count calculations are confined to these model pages, not total system RAM.
- For interval questions F22–F24 assume a positive, known interval in the same scope and boot, unchanged counter semantics and no reset. F31 assumes a valid increase in a group OOM kill counter; it does not identify the victim or the exact trigger. F32 assumes fixed commit limit and no concurrent releases or growth during the requested additional commitment. Device allocation errors are not assumed to originate from host RAM.

These clarifications make the supplied questions unambiguous without changing their original wording. Do not assume these simplifications hold for real systems.

## 3. Original formative questions — first attempt

Complete the following original 33 questions before reading Section 4. For each question write your answer in your own notes or on paper. Use the question ID to link it to the tracker in Section 7.

| ID | Question |
|---|---|
| F01 | In a 24-bit byte-addressable model, calculate theoretical coverage and max address. Does it prove installed RAM? |
| F02 | A 16-bit address labels a 2-byte unit. Compute coverage, count of addresses and last address. |
| F03 | A 64-bit CPU has restricted implemented VA width. Why can't usable process space be inferred as 2^64 B? |
| F04 | Two processes use VA 0x1234, different frames. Can ordinary private writes affect each other? Explain exceptions. |
| F05 | Classify R/W/X on a genuinely R/X region and on an unmapped page in E. |
| F06 | Why can two threads use same heap but separate stacks? |
| F07 | For 4 KiB pages and 32-bit toy VA, how many offset and VPN bits? How many pages? |
| F08 | E VA 0xABCD, VPN 0xAB maps to PFN 0x7F with RW. Find PA for R; is X allowed? |
| F09 | Empty TLB, resident allowed read twice; what lookup results? What if a cached read-only entry receives W? |
| F10 | Demand-zero mapping of 8 pages of 4 KiB. Write one byte on each of 3 distinct pages, no reclaim. Virtual extent and resident bytes? |
| F11 | Classify legal nonresident cached file read, legal uncached file read, forbidden write. Does every fault require disk? |
| F12 | Can a file-backed mapping be private? Does mapping 2 GiB immediately consume 2 GiB RAM? |
| F13 | Identify code, initialized global, zero-init global, dynamic record, return-state area and shared library region. |
| F14 | Region [0x2000,0x2A00) has how many bytes/pages in E? Is endpoint included? |
| F15 | Why not assume all function locals are on stack or every heap is contiguous? |
| F16 | Arena 16 MiB resident, live 6+4 MiB; release 6, allocate 3 from reuse. Compute live/free ledger. |
| F17 | Why does dropping a reference not necessarily free an object or lower RSS? |
| F18 | Repeated workload RSS rises then plateaus. Does that prove leak? What else to verify? |
| F19 | Two processes each 5 MiB private and share 6 MiB library. Per RSS, sum, unique? |
| F20 | Why can two virtual addresses identify one shared IPC byte, and what synchronization is needed? |
| F21 | Why is shared library read-only code different from shared writable variables? |
| F22 | Swap 4096 MiB, used 1024 MiB, swap counters unchanged in interval. Occupancy and activity? |
| F23 | Linux-like 4 KiB accounting, pswpout +900 pages over 15 s. Rate KiB/s? |
| F24 | PSI some total +3,000,000 µs in 20 s. Interpret; is it RAM used %? |
| F25 | Total 8192 MiB, free 128, available 3072. Compute available fraction/non-free fraction. |
| F26 | A/B share 10 MiB; private 4 and 8 MiB, all resident. RSS/PSS/USS per process, unique? |
| F27 | Windows working set 1 GiB and private commit 3 GiB; can they be added? Explain Mac pressure vs Linux available. |
| F28 | 6 shared COW pages, 4 KiB each. Child writes indices 0,1,1; new copies, unique and PSS each? |
| F29 | Why can COW increase physical memory while both processes report unchanged RSS? |
| F30 | Contrast a private COW write and shared writable mapping. |
| F31 | Host available 4 GiB, group cap 1 GiB approached, group oom_kill rises. What is likely scope, what evidence missing? |
| F32 | Windows commit 15.75/16 GiB, additional 512 MiB request, physical available 2 GiB. Calculate headroom and likely constraint. |
| F33 | Device allocation failure while host has headroom. Why not deliberately exhaust RAM or disable swap? Give safe next step. |

**Stop here until your answers and independent checks are recorded.**

## 4. Original answer key and worked reasoning

The compact key below is the roadmap's original expected reasoning. The detailed explanations following it clarify assumptions, intermediate steps, units and interpretation. All calculations are CALC derived from MODEL/SAMPLE inputs. No answers are observed system results.

| ID | Expected reasoning |
|---|---|
| F01 | 2^24 B=16 MiB; max 0xFFFFFF; modeled coverage only. |
| F02 | 65536 addresses, 131072 B=128 KiB, last label 0xFFFF. |
| F03 | Implemented VA bits, canonical ranges, OS reservations/limits differ from register size. |
| F04 | Private frames distinct; authorized shared mappings may alias. |
| F05 | R/X permits read and execute only; unmapped none in E. |
| F06 | Threads share address space; per-thread execution context/stack. |
| F07 | 12 offset,20 VPN; 2^20 pages. |
| F08 | PA 0x7FCD; execute denied. |
| F09 | First M then H if retained; cached R-only W denied, no PA. |
| F10 | 32 KiB mapped, 12 KiB resident under assumptions. |
| F11 | Normal fault with cache may need no I/O; uncached may require storage; forbidden access cannot succeed unless a legal mechanism resolves it. |
| F12 | Yes; private mapped file supported; no immediate full residency implied. |
| F13 | Code/text, initialized data, BSS intuition, dynamic allocation, stack/registers, mapped library. |
| F14 | 0xA00=2560 B=10 E pages, end excluded. |
| F15 | ABI/compiler/runtime/allocator-specific; locals may be registers/optimized, multiple allocator arenas. |
| F16 | 10/6→4/12→7/9 MiB, resident modeled 16. |
| F17 | Other references/GC timing/allocator retention or remaining objects; residency distinct. |
| F18 | No; same workload and object/lifetime evidence required, cache/pool may plateau. |
| F19 | 11 each, sum22, unique=5+5+6=16 MiB. |
| F20 | Mappings to same backing, appropriate permissions; producer/consumer lock/protocol. |
| F21 | Shareable code backing distinct from private or explicitly shared data; no automatic shared variables. |
| F22 | 25%, zero observed interval activity in these counters. |
| F23 | 900/15×4=240 KiB/s. |
| F24 | 3e6/20e6=15% elapsed some-stall time, not RAM use. |
| F25 | 37.5% available, 98.4375% non-free. |
| F26 | A RSS14/PSS9/USS4; B RSS18/PSS13/USS8; unique22 MiB. |
| F27 | No: categories overlap/differ; Mac pressure composite vs Linux availability estimate. |
| F28 | 2 new copies, 8 pages=32 KiB unique; RSS24 each, PSS16 each, USS8 each. |
| F29 | Both had all mapped pages resident, now formerly shared copies counted separately physically. |
| F30 | Private write creates/uses private backing; shared writable updates common backing subject to coordination. |
| F31 | Group-local limit plausible, recorded kill in scope; need matching worker/time/event and actual limit error. |
| F32 | 0.25 GiB=256 MiB <512 MiB; commit headroom plausible bottleneck. |
| F33 | Distinct device resource; inspect supplied error/device allocation context, defer GPU diagnostics. No induced pressure/config changes. |

### 4.1 Expanded solutions

#### F01 — Worked reasoning

There are 24 independent address bits, so the number of labels is `2^24 = 16,777,216`. Each labels 1 B. Coverage is `16,777,216 / 1,048,576 = 16 MiB`. Labels start at zero; the greatest label is `2^24 − 1 = 16,777,215 = 0xFFFFFF` (six hex digits). Verify by adding one to the last label. This is a theoretical model, not installed RAM, a guarantee of mapped memory, or usable per-process capacity.

#### F02 — Worked reasoning

`2^16 = 65,536` labels; each represents a 2 B unit. Capacity is `65,536 × 2 = 131,072 B = 128 KiB`. Last unit label `65,535 = 0xFFFF`. The final unit starts at byte offset 131,070 and ends at 131,071 if the first unit begins at byte offset zero. Do not confuse the unit index with the final byte offset.

#### F03 — Worked reasoning

A 64-bit register or pointer width does not require all 64 virtual-address bits to be independently implemented. Architectures may restrict valid address encodings; the OS may further reserve ranges and impose per-process limits. A hypothetical full byte-addressed 64-bit range is `2^64 B = 16 EiB`, but the implementable, permitted and currently mapped user space are separate quantities. Physical address width and installed RAM are also distinct.

#### F04 — Worked reasoning

No, not for those distinct private frames. The context of A determines A's physical mapping; B resolves the same VA using B's mapping. A store to its permitted private frame does not modify B's different frame. Deliberately shared IPC or shared file mappings can refer to common backing, and a COW mapping can initially share a frame but separates on a relevant private write. A mapping's sharing semantics, not equality of its VA, determine visibility.

#### F05 — Worked reasoning

For an R/X region: R allowed, W denied, X allowed, assuming it is resident and valid. For an unmapped E page all three operations fail; it has no valid mapping. No PA is usable for the denied/unmapped operation. If an R/X page is nonresident, legal R or X may fault and need resolution before access. A genuine read-only restriction is not a logically writable COW mapping.

#### F06 — Worked reasoning

Threads in the same process use the same virtual address space and can access common heap allocations with appropriate permissions. Each thread normally has its own stack and saved execution state. Stack ownership is a convention within that process, not an automatic hardware isolation boundary against sibling threads; synchronization is required for shared mutable data.

#### F07 — Worked reasoning

`4 KiB = 4096 B = 2^12 B`. Offset requires 12 bits (0–4095). A 32-bit VA leaves `32 − 12 = 20` VPN bits. There are `2^20 = 1,048,576` possible virtual pages. Cross-check: `1,048,576 × 4096 = 2^32 B = 4 GiB`. This is a separate teaching model, not E or a guarantee of a real process's usable VA.

#### F08 — Worked reasoning

E's 256 B page size splits `0xABCD` into VPN `0xAB` and offset `0xCD = 205`. PFN `0x7F = 127`. Read is permitted by RW. `PA = 127 × 256 + 205 = 32,717 = 0x7FCD`. This is within 0–32,767; low byte is unchanged. Verify reverse division of PA by 256 gives quotient 127 and remainder 205. Execute is denied because X is absent; do not report a PA for the denied instruction fetch.

#### F09 — Worked reasoning

The first resident permitted read misses in an empty TLB, checks the page table and installs a valid translation. The second hits if retained and still valid. On a cached R-only entry, W is denied even though lookup hits. There is no usable PA for that store. TLB miss ≠ page fault; the resident permitted lookup completes normally.

#### F10 — Worked reasoning

Virtual extent `8 × 4 KiB = 32 KiB`. Three different written pages each become resident under the stated demand-zero assumptions: `3 × 4 KiB = 12 KiB`. The remaining five pages account for 20 KiB of virtual extent without resident frames in this model. Touching a second byte of an already resident page would not add another page. Real zero-page, allocator, readahead and accounting behavior can differ.

#### F11 — Worked reasoning

A legal nonresident file read with data already in page cache can be resolved by establishing a mapping to the cached page, without a storage read. If the data is uncached and must be fetched from storage, resolution may require I/O. A genuinely prohibited write cannot succeed as requested; do not allocate a page to bypass permissions. A logically permitted COW write can instead trigger a resolvable protection-related fault. A fault is an exception requiring handling, not automatically a crash or disk access.

#### F12 — Worked reasoning

Yes. File backing and private/shared semantics are independent axes. A private file mapping can initially read file-backed pages; changes through the private mapping do not become shared writes to that file. Mapping 2 GiB describes virtual extent; residency depends on accesses, page-cache state, policies and other activity. It need not occupy 2 GiB immediately. Do not infer exact current RAM consumption from the mapped size.

#### F13 — Worked reasoning

Typical conceptual labels: instruction bytes → code/text; initialized writable global → initialized data; zero-initialized global → zero-init/BSS intuition; dynamically allocated record → allocator-managed region; function return state → stack frame and/or registers; shared library → executable/data mappings for a dependency. Code often RX, constant data often R, writable data and stack often RW. These are purposes, not a universal executable layout or ABI rule.

#### F14 — Worked reasoning

The half-open interval includes `0x2000` and excludes `0x2A00`. `0x2A00 − 0x2000 = 0x0A00 = 2560 B`. With E pages of 256 B, `2560 / 256 = 10` pages (VPN 0x20 through 0x29). Verify by counting 10 VPN labels; last included byte is 0x29FF. Do not add one to an exclusive endpoint.

#### F15 — Worked reasoning

Storage location depends on compiler, ABI, runtime and optimizations. A function-local value may be in registers, optimized away, or refer to a dynamically allocated object. Multiple allocation arenas or memory mappings can service dynamic storage. The heap need not form one contiguous growing interval, and neither storage kind is intrinsically always faster.

#### F16 — Worked reasoning

Initial live `6 + 4 = 10 MiB`, reusable `16 − 10 = 6 MiB`. Release 6: live `4`, reusable `12`. Allocate 3: live `4 + 3 = 7`, reusable `12 − 3 = 9`. Verify every state sums to 16 MiB. In the fully resident no-release model, arena residency remains 16 MiB despite changed logical use. Actual process RSS includes other memory and may change for unrelated reasons.

#### F17 — Worked reasoning

Removing one reference may leave other references, so the object can remain live. Automatic cleanup timing depends on the runtime; even after object reclamation, the allocator can retain reusable blocks and pages can stay mapped or contain other live objects. Object lifetime, allocator ownership and OS physical residency are separate. No universal immediate RSS reduction follows.

#### F18 — Worked reasoning

No. An increase followed by a plateau may reflect warm-up, caches, pools or allocator retention. Compare the same process identity, workload, units and time intervals after warm-up; investigate live object counts, ownership and whether retained objects remain useful. Rising RSS alone is neither proof of a leak nor proof of its absence. In this module use supplied data only; propose future authorized profiling rather than induce a leak.

#### F19 — Worked reasoning

Each process has `5 + 6 = 11 MiB` RSS; summed RSS `22 MiB`. Unique resident bytes `5 + 5 + 6 = 16 MiB`. Sum RSS counts the same 6 MiB library twice. Overcount `22 − 16 = 6 MiB`. Verify by listing two distinct private sets and one common set. Ignore all memory outside the listed model.

#### F20 — Worked reasoning

Separate VAs can translate to the same physical frame and same byte offset under an intentional shared mapping; process-specific translation and permissions still apply. Coordinate mutable accesses with an agreed protocol, for example a shared mutex around a read-modify-write counter or producer/consumer ownership handoff. A shared writable mapping does not automatically make updates atomic, ordered or durable.

#### F21 — Worked reasoning

Shareable read-only executable pages can be reused by multiple processes without their private data becoming shared. Writable library or application data can be process-private, initially COW, or explicitly shared according to mapping semantics. Shared writable variables require authorization and synchronization. Using the same library or the same VA alone proves neither writable sharing nor equal residency.

#### F22 — Worked reasoning

Occupancy `1024 / 4096 × 100 = 25%`. Unchanged valid cumulative swap-in/out counters give zero recorded movement in this interval. Occupancy is a stock; movement is a rate. Past paging may leave swap occupied, and other pressure mechanisms may still operate. These fields alone do not prove either current harmful pressure or guaranteed system health.

#### F23 — Worked reasoning

The increase is 900 pages over 15 s. Rate `900 / 15 = 60 pages/s`. At 4 KiB/page, `60 × 4 = 240 KiB/s` swap-out. Reverse check: `240 KiB/s × 15 s / 4 KiB/page = 900 pages`. It is gross recorded outflow, not net swap occupancy change, disk bandwidth for every operation, or a count of all major faults.

#### F24 — Worked reasoning

20 s = 20,000,000 µs. `3,000,000 / 20,000,000 × 100 = 15%`. In the same measured scope, at least some tasks experienced memory-related stalls during 15% of the elapsed interval, as counted by PSI some. This is a time fraction, not percent RAM used or a sum of process stall times. A missing baseline, reset or scope change invalidates this calculation.

#### F25 — Worked reasoning

Available fraction `3072 / 8192 × 100 = 37.5%`. Non-free memory `8192 − 128 = 8064 MiB`; non-free fraction `8064 / 8192 × 100 = 98.4375%`. Free fraction `128 / 8192 × 100 = 1.5625%` complements non-free. Available estimates headroom including reclaimable resources and is not the complement of non-free. Neither is a universal used-memory formula.

#### F26 — Worked reasoning

Shared part `10 MiB / 2 = 5 MiB` allocated proportionally to each in this model. A: RSS `4 + 10 = 14`, PSS `4 + 5 = 9`, USS `4` MiB. B: RSS `8 + 10 = 18`, PSS `8 + 5 = 13`, USS `8` MiB. Unique `4 + 8 + 10 = 22 MiB`. Verify `9 + 13 = 22`, summed RSS `32` overcounts 10. PSS equals unique here only because all sharers are included and assumptions hold.

#### F27 — Worked reasoning

Do not add 1 GiB working set to 3 GiB private commit. Working set describes accounted resident pageable memory and may include shared pages; private commit represents private committed storage obligations, not necessarily resident bytes. The same private pages may contribute to both, and their exact overlap is unspecified. macOS pressure combines several signals; Linux MemAvailable estimates usable headroom. They are not equivalent or directly convertible.

#### F28 — Worked reasoning

Initial six pages at 4 KiB yield 24 KiB unique. Writes to indices 0 and 1 create two copies; repeating 1 adds none. Unique `6 + 2 = 8` frames, `8 × 4 = 32 KiB`. Four shared pages = 16 KiB; two exclusive pages per process = 8 KiB. Each RSS `6 × 4 = 24 KiB`; PSS `8 + 16/2 = 16 KiB`; USS 8 KiB. Sum PSS = 32 KiB, confirming the model ledger.

#### F29 — Worked reasoning

Both processes already count every mapped resident page in RSS. A first relevant private write replaces the writer's mapping with a separate frame while the other process retains the original; each still maps the same number of resident pages. The union of frames grows, sharing falls, and PSS/USS change even though RSS stays constant in this model. Metadata and eviction are excluded.

#### F30 — Worked reasoning

A private COW mapping preserves private-write semantics: a relevant write creates or reuses exclusive backing, so another process retains its own value. Explicit shared writable memory updates common backing, visible to authorized participants under the applicable synchronization protocol. Hardware may temporarily restrict writes for COW even when the logical mapping permits them. Do not confuse that with a permanently forbidden write.

#### F31 — Worked reasoning

Host available memory is 4 GiB while a 1 GiB group cap is approached and a valid group OOM kill counter increases. A group-local constraint is a strong candidate, not a confirmed root cause. The counter records OOM kills of processes in the relevant accounting scope (possibly hierarchical); it does not itself identify the victim or prove the group's own hard cap triggered it. Correlate exact worker/start identity, timestamp, authorized error/event and configured limit; consider alternatives. Propose a smaller bounded workload or approved capacity review later, not live intervention.

#### F32 — Worked reasoning

Commit headroom `16 − 15.75 = 0.25 GiB = 256 MiB`. Additional requested commitment 512 MiB exceeds this by 256 MiB under fixed-limit assumptions. Charge fraction `15.75 / 16 × 100 = 98.4375%`. Physical available 2 GiB is a different quantity, not extra commit headroom to add. Commit pressure is plausible; verify the actual error, contemporaneous limit and releases/growth before concluding.

#### F33 — Worked reasoning

A device allocator can fail despite adequate host RAM; device capacity and host memory are different resource domains, although unified-memory platforms may share physical resources. Inspect the supplied authorized error, device identity and allocation context; defer accelerator-specific details to the GPU module. Do not deliberately exhaust RAM or disable swap to test a hypothesis. A later authorized bounded smaller allocation/workload may be proposed, with correct output and matched scope/metrics as verification; no actual success is claimed.

## 5. Fresh remediation bank — close Section 4 before using

These author-added variants are not replacement questions or an extra final examination. Use the variant matching an incorrect or partial F item; use another changed input if you have already seen its answer. A variant tests the same competency with changed values or circumstances. Keep the original 33-question denominator. Do not count a memorized answer as an independent correction. All examples are MODEL/SAMPLE and follow Section 2 unless stated otherwise.

| Retest | Fresh question |
|---|---|
| R01 (F01) | 20 independent byte-address bits: coverage, number of labels, greatest label; does that prove installed RAM? |
| R02 (F02) | A 12-bit label addresses a 4 B unit. Find coverage, count, last unit label and last byte offset. |
| R03 (F03) | A 64-bit CPU implements a hypothetical 48 independent VA bits. Compute theoretical coverage and explain why it is not the allowed user range. |
| R04 (F04) | A and B map the same VA to different resident RW frames. A writes a byte. Explain B’s result and how a deliberately shared mapping differs. |
| R05 (F05) | An E resident region is R only. Classify R/W/X and compare with an unmapped VPN. |
| R06 (F06) | Two threads append to a common dynamic buffer while calling different functions. Explain their heap and stack relationship and one race risk. |
| R07 (F07) | A separate 24-bit byte-addressed model has 1 KiB pages. Find offset bits, VPN bits and page count. |
| R08 (F08) | In E, VA 0x34EF maps VPN 0x34 to PFN 0x06 with RX. Find PA for X and classify W. |
| R09 (F09) | Empty E TLB; read a valid resident RW VPN, write the same VPN, then execute it. Explain lookup and result assuming no eviction. |
| R10 (F10) | 10 initially nonresident demand-zero 4 KiB pages; write to four distinct pages and repeat a write to one of them, no reclaim. Extent and residency? |
| R11 (F11) | Classify first legal demand-zero write, legal file read with data already cached, and genuinely prohibited store. Must any of these read storage? |
| R12 (F12) | A file is mapped privately over 512 MiB, but only two 4 KiB pages are resident in the region. Calculate region residency and explain whether private writes update the file. |
| R13 (F13) | Classify machine instructions, initialized mutable global, zero-init static array, runtime-created buffer, function return information and dependency mapping. |
| R14 (F14) | In E compute bytes and pages in [0x4100,0x4700), last included byte and endpoint membership. |
| R15 (F15) | A compiler keeps a local integer in a register; a runtime allocates objects in two disjoint arenas. Which common layout assumptions are disproved? |
| R16 (F16) | A 20 MiB fully resident arena holds live objects 7 and 5 MiB. Free the 5 MiB object and allocate 2 MiB from reuse. Ledger? |
| R17 (F17) | Two references point to one object. Remove one reference; later the object is reclaimed but its block remains pooled. Explain why RSS may not decrease. |
| R18 (F18) | Same worker shows RSS 200→320→320 MiB over three identical batches. Does this prove a leak or no leak? What would distinguish retention? |
| R19 (F19) | Two processes each have 7 MiB private and share exactly 3 MiB resident code. Each RSS, sum, unique and overcount? |
| R20 (F20) | E process A uses 0x3105 and B uses 0x4105, both map their VPN to PFN 0x18 RW. Find PA and explain synchronization. |
| R21 (F21) | A worker shares library text with another worker but increments a private library counter. Does code sharing imply counter sharing? |
| R22 (F22) | Swap capacity 2048 MiB, occupied 768 MiB, valid in/out counters unchanged across 10 s. Occupancy and current recorded activity? |
| R23 (F23) | pswpin increases 480 pages in 12 s, 4 KiB accounting unit. Calculate swap-in KiB/s. |
| R24 (F24) | Memory PSI some total rises 750,000 µs in 5 s in one scope. Fraction? What if the scope changed? |
| R25 (F25) | Usable 4096 MiB, free 256 MiB, available 1536 MiB. Available and non-free percentages? |
| R26 (F26) | A and B share 12 MiB resident pages; private sizes 6 and 2 MiB. RSS/PSS/USS each and unique? |
| R27 (F27) | Windows working set 0.5 GiB, private commit 2 GiB. Explain why they cannot be added. Can a green macOS pressure graph be translated to Linux MemAvailable in MiB? |
| R28 (F28) | Two processes initially share 10 private-logical 4 KiB COW pages. Child writes 2,2,7,8; find new copies, shared and unique frames and RSS/PSS/USS each. |
| R29 (F29) | Both COW participants each map five resident 4 KiB pages. One separates a shared page. Explain before/after RSS and physical union. |
| R30 (F30) | Process A writes to a logically writable COW page; then consider a different explicitly shared writable page. What does B see in each case? |
| R31 (F31) | Host available 6 GiB, group limit 2048 MiB, current 2030 MiB, valid group oom_kill delta +1. Compute headroom and state evidence needed to link failure to group cap. |
| R32 (F32) | Windows commit charge 9.5/10 GiB, new request 768 MiB, physical available 1.5 GiB; fixed limit/no releases. Headroom and conclusion? |
| R33 (F33) | Supplied GPU allocation error while 5 GiB host RAM is available. Give a bounded diagnostic proposal and two prohibited actions. |

**Stop before Section 6.** Complete only the selected fresh problems without looking at their solutions. Record whether you solved each independently.

## 6. Fresh remediation answer key

These are compact checks, not substitute reasoning. Show intermediate steps and a second check as in Section 4 before claiming level 2.

| Retest | Expected reasoning and result |
|---|---|
| R01 | 2^20 = 1,048,576 labels; 1 MiB; max 0xFFFFF. Theoretical only. |
| R02 | 4096 labels; 16,384 B = 16 KiB; last label 0xFFF; last byte offset 16,383 = 0x3FFF. |
| R03 | 2^48 B = 256 TiB under the hypothetical full label assumption; OS and architecture rules restrict usable ranges. No RAM guarantee. |
| R04 | B private byte unchanged by A’s write. If both have authorized shared writable backing at the same offset, coordinated writes can be visible. |
| R05 | R allowed, W/X denied; unmapped all fail, no usable PA on failure. |
| R06 | Common process address space, typically individual stacks and execution state; unsynchronized buffer mutation can race; use an agreed synchronization protocol. |
| R07 | 10 offset, 14 VPN; 16,384 pages; ×1024 B = 16 MiB. |
| R08 | Offset 0xEF = 239; PA 6×256+239=1775=0x06EF; W denied, no PA for W. |
| R09 | Miss and allowed/install; hit and allowed; hit but X denied. Not every miss faults. |
| R10 | 40 KiB virtual; 16 KiB resident; repeat adds no page. |
| R11 | Demand-zero and cached read can resolve without storage read; forbidden store cannot complete; no storage read is inherently required for these cases. |
| R12 | 8 KiB resident in the model; 512 MiB mapped; private changes are not propagated to file as shared writes. |
| R13 | Code/text; initialized data; BSS intuition; allocator-managed storage; stack/registers; mapped library, subject to actual implementation. |
| R14 | 0x600=1536 B=6 pages; last 0x46FF; 0x4700 excluded. |
| R15 | Not every local lives on stack, and heap/dynamic storage need not be one contiguous range; layout depends on implementation. |
| R16 | Live/reusable 12/8 → 7/13 → 9/11 MiB; arena remains 20 MiB. |
| R17 | Other reference initially keeps object alive; later block reuse is not necessarily OS release; retained resident arena can keep RSS high. |
| R18 | Neither; compare matched post-warmup workload and lifetime/ownership evidence, retained object counts and intended cache bounds. |
| R19 | 10 MiB each; sum 20; unique 17; overcount 3 MiB. |
| R20 | Both PA 0x1805 for permitted accesses; shared backing and same offset; use shared synchronization/protocol around mutable accesses. |
| R21 | No; text backing differs from private mutable data. Explicit shared mapping needed for common mutable state; coordination required. |
| R22 | 37.5%; zero observed transfer activity by these counters, not a guarantee of no pressure. |
| R23 | 480/12=40 pages/s; ×4=160 KiB/s; gross rate. |
| R24 | 750,000/5,000,000×100=15%; elapsed some-stall time, not RAM usage; scope change invalidates delta. |
| R25 | 37.5% available, (4096−256)/4096=93.75% non-free; not complementary. |
| R26 | A 18/12/6; B 14/8/2 MiB; unique 20 MiB; sum RSS 32, sum PSS 20. |
| R27 | Different possibly overlapping accounting; no addition. No conversion from composite pressure to numeric availability without additional data. |
| R28 | 3 copies; 7 shared; 13 unique=52 KiB; RSS 40, PSS 26, USS 12 KiB each. |
| R29 | Each RSS stays 20 KiB; unique increases from 20 to 24 KiB; one new frame, remaining four shared. |
| R30 | COW keeps B’s private value unchanged; shared writes may be observed under agreed synchronization. Denied logical permission cannot be bypassed. |
| R31 | 18 MiB arithmetic headroom at sample; local-limit hypothesis plausible; match victim/time/authorized event and limit/error; counter alone not exact cause. |
| R32 | 0.5 GiB=512 MiB, short by 256 MiB; commitment plausible constraint, verify contemporaneous error/limit. |
| R33 | Inspect authorized device allocation context/error and scope; later approved smaller workload if appropriate. No deliberate memory exhaustion or swap changes; no real experiment here. |

## 7. Scoring, error correction and readiness gate

### 7.1 Per-item rubric

| Level | Meaning | How to record it |
|---:|---|---|
| 0 | Unable or incorrect | Missing answer, wrong mechanism, wrong result or unsupported conclusion. |
| 1 | Guided or partial | Correct only with hints/key, incomplete reasoning, missing units/assumptions or unverified arithmetic. |
| 2 | Independently correct and reproducible | All required parts correct, justified with assumptions, intermediate steps and units where relevant; independently checked. |

For the 27/33 criterion, count only questions demonstrated at level 2, not the sum of 0–2 scores. First-attempt readiness and corrected readiness are distinct. A remediated item counts once for its original F ID after independently correct evidence on a fresh equivalent item. The maximum count is 33, never 66. Record first attempt before opening the answer key. Do not inflate counts using repeated attempts or count the extra variants as extra marks.

The roadmap's minimum formative target is **at least 27 of 33** correct on the first or remediated attempt (approximately 81.82%), with every core misconception corrected and independently retested. The threshold is not permission to ignore the remaining errors: any unresolved core calculation or conceptual distinction prevents progression. All eleven individual lesson gates remain mandatory; the final knowledge/practical and project gates are separate. If unsure whether an error is core, treat it as unresolved and revisit its lesson before the exit assessment. No actual learner scores are prefilled.

### 7.2 Learner-owned question register

Record original and retest scores (0/1/2) and link to the corresponding calculation or explanation in your private learning notes. Use only sanitized data. Leave unattempted items blank, not successful by default.

| ID | Date | Initial level | Error or gap | Correction / evidence location | Fresh retest ID/date | Independent level | Core gap resolved? |
|---|---|---:|---|---|---|---:|---|
| F01 | | | | | | | |
| F02 | | | | | | | |
| F03 | | | | | | | |
| F04 | | | | | | | |
| F05 | | | | | | | |
| F06 | | | | | | | |
| F07 | | | | | | | |
| F08 | | | | | | | |
| F09 | | | | | | | |
| F10 | | | | | | | |
| F11 | | | | | | | |
| F12 | | | | | | | |
| F13 | | | | | | | |
| F14 | | | | | | | |
| F15 | | | | | | | |
| F16 | | | | | | | |
| F17 | | | | | | | |
| F18 | | | | | | | |
| F19 | | | | | | | |
| F20 | | | | | | | |
| F21 | | | | | | | |
| F22 | | | | | | | |
| F23 | | | | | | | |
| F24 | | | | | | | |
| F25 | | | | | | | |
| F26 | | | | | | | |
| F27 | | | | | | | |
| F28 | | | | | | | |
| F29 | | | | | | | |
| F30 | | | | | | | |
| F31 | | | | | | | |
| F32 | | | | | | | |
| F33 | | | | | | | |

### 7.3 Error classification and correction guide

| Error class | Example | Correction / independent check |
|---|---|---|
| Unit or denominator | GB and GiB confused, occupancy divided by RAM | Rewrite units and quantity definition; reverse conversion. |
| Address boundary | Off-by-one endpoint, physical address outside model | Check inclusive/exclusive endpoints, quotient/remainder, address bit width. |
| Permission / residency | Treating TLB hit as write permission | Reconstruct the access path; reject denied or nonresident accesses at that step. |
| Lifetime / scope | Treating allocator free as available RAM | Separate object, block, mapping and frame ledgers. |
| Physical sharing | Adding RSS values as unique RAM | Count distinct frames; compare proportional shares under model assumptions. |
| Counter interpretation | Rate across reset or changed identity | Reject delta; record new baseline, time, units and scope. |
| Unsupported diagnosis | Claiming a leak or exact OOM victim from a snapshot | Separate observations, hypotheses, alternatives and missing corroboration. |
| Unsafe or fabricated evidence | Induced pressure or labeling sample as live | Stop, correct evidence and use paper route; clear safety/evidence vetoes before advancement. |

Example (SAMPLE, not a learner score): an answer to a 2 KiB page problem says offset 12 bits. Correction: 2 KiB = 2048 B = 2^11, so offset width is 11. Fresh retest: for a 32-bit byte-addressed 8 KiB model, calculate offset and VPN widths without looking. Expected check after attempt: 13 and 19 respectively; 2^19 pages. Record your own result separately.

### 7.4 Summary register (blank)

| Readiness item | Learner record |
|---|---|
| Date / attempt | |
| First-attempt independent correct (out of 33) | |
| Corrected independent count (out of 33, unique F IDs) | |
| Core errors corrected and fresh retested? | |
| All lesson gates independently level 2? | |
| Safety veto clear? | |
| Evidence integrity veto clear? | |
| Remaining gaps and exact lesson to revisit | |
| Next-day spaced recall date/result | |
| One-week spaced recall date/result | |
| Formative readiness: pass / remediate / not attempted | |

### 7.5 Safety and evidence vetoes

A numerical score cannot override unsafe behavior or fabricated evidence. If a learner records a fictional fixture as live, hides a known limitation, presents an unverified hypothesis as a confirmed cause, or performs unauthorized inspection, arbitrary memory access, stress testing or system modification, stop the practical activity, remove exposed sensitive data from the submitted work, correct the evidence, seek appropriate support if required, and repeat the safe paper route. The formative assessment itself requires no live evidence. Report any remaining unknown honestly.

## 8. Handoff to final module assessment

When the formative gate is met, transfer your calculations, diagrams, explanations and fresh correction records to [learning-notes.md](learning-notes.md). Confirm that G and I reports are separate and complete ([guided laboratory](Labs/01-interpret-memory-metrics-and-memory-pressure-guided-lab.md), [independent laboratory](Labs/02-independent-practice-and-evidence.md)), and that [the assessed project](Projects/01-interpret-memory-metrics-and-memory-pressure.md) meets all twelve [acceptance criteria](Projects/project-acceptance-criteria.md) independently at level 2 with both vetoes clear. Formative practice is not a substitute for the project or fresh exit assessment.

Next scheduled file: [module-review-and-mastery-check.md](module-review-and-mastery-check.md). The separate exit assessment requires at least 16/20 knowledge items with every starred item correct, K1–K8 fresh practical tasks each at level 2, completed notes/reflections, and all mandatory readiness, safety and evidence gates. Do not advance to Module 10 based on a formative score alone. Use this file again for remediation if instructed by the final assessment. Do not modify the supplied roadmap or earlier instructional reference files to fit your answers.
