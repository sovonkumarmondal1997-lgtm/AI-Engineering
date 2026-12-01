# Guided laboratory — Map memory hierarchy and predict locality

**File:** `Labs/01-map-memory-hierarchy-and-predict-locality-guided-lab.md`  
**Module:** `05-Memory-Architecture-and-Hierarchy/`  
**Version:** 1.0 — instructional baseline  
**Activity:** Guided laboratory G (score 1 at most)  
**Estimated study time:** Two focused sessions of approximately 1–2 hours each, adaptable to your pace. No timed grading.

Read [Labs/README.md](README.md) before beginning. Use the [module README](../README.md) for the learning sequence and the [learning-notes workbook](../learning-notes.md) for your evidence records. This laboratory is an exercise in evidence-backed engineering reasoning, not a benchmark, a configuration guide, or a completed learner report.

## 1. Purpose and learning objectives

A workstation has several memory resources that serve different purposes. A large RAM capacity does not tell you how many bytes can be transferred per second, and neither capacity nor peak bandwidth tells you whether a particular cache access will hit. A performance explanation requires knowing the memory hierarchy, the relevant address stream and the rules of the resource being studied.

In Part A you will make a source-labeled architecture map of a representative machine and calculate capacity and ideal memory bandwidth. In Part B you will predict a short sequence of cache requests, execute it independently of that prediction in a controlled model, and reconcile the records. The important habit is to establish an assumption before making a claim and compare evidence before accepting it.

By the end of this guided activity you should be able to:

- Locate and describe registers, private and shared caches, the memory controller, DRAM and storage; distinguish instruction and data paths and volatility.
- Interpret installed, usable and available capacity; recognize uncertainty in cache sharing, active memory channels, effective transfer rate, NUMA and ECC.
- Calculate exact byte quantities, line boundaries, address decomposition, theoretical bandwidth and simple modeled AMAT.
- Describe spatial reuse, temporal reuse, placement conflict and why locality alone does not determine a hit.
- Complete two separate cold operational runs with direct-mapped and two-way configurations at equal data capacity, and use the fully associative reference for miss classification.
- Preserve prediction, observation, reference result and remediation as distinct evidence; state what the model cannot establish about a real CPU.

### Session plan

| Session | Task | Evidence to retain before progressing |
|---|---|---|
| 1 | Admission; inventory or S0; architecture drawing; capacity and bandwidth calculations | Environment record, hierarchy map, source-labeled specification and calculation worksheet |
| 2 | Fixture G predictions; cold D and A execution; comparison; summary and correction | Separate prediction and operational logs, reference comparison, discrepancy record, short report |

If either session takes longer, stop at a completed record boundary and continue later. Never substitute the answer key for unfinished practical execution.

## 2. Prerequisites and readiness check

Complete lessons 01–13 at least at guided level and the laboratory admission and safety diagnostic in [Labs/README.md](README.md). Revisit [memory hierarchy](../02-registers-cache-ram-and-secondary-storage-hierarchy.md), [RAM and channels](../05-ram-capacity-memory-channels-and-bandwidth.md), [cache lines and locality](../06-cache-lines-and-spatial-temporal-locality.md), [hits and misses](../07-l1-l2-l3-cache-and-cache-hits-misses.md), [mapping and LRU](../08-cache-mapping-associativity-and-eviction-intuition.md) and [latency and bandwidth](../10-memory-latency-versus-bandwidth.md) when necessary. Lessons 03–04, 09 and 11–13 inform the architecture and limitations; they do not change the read-only model.

Before opening the fixture key, answer these short questions in your own words. They are a refresher, not a new assessment threshold.

| Check | Question |
|---|---|
| R1 | How many bytes can a 9-bit unsigned byte-addressed memory identify? What is its last address? |
| R2 | What is the difference between 1 GB and 1 GiB? |
| R3 | What is the difference between a DIMM and a channel? |
| R4 | Given a 4 B line, which block and offset contain byte address 45? |
| R5 | Why is a matching tag in an invalid entry not a hit? |
| R6 | What changes in an exact LRU cache on a hit? |
| R7 | Why can a real system report only usable memory or an unknown speed? |
| R8 | A command asks for administrator privileges. What is the safe next action? |

**Readiness feedback (not the G answer key):** R1: 512 B, last address 511. R2: 10^9 B versus 2^30 B. R3: module versus controller transfer path, not necessarily one-to-one. R4: block 11, offset 1. R5: invalid means the cached identity/data cannot satisfy the request. R6: promote the block to most recently used; do not fill or evict. R7: reserved regions, environment abstraction, unavailable firmware fields or unsupported reporting may explain incomplete values. R8: cancel elevation; use the supplied model or permitted paper route. If unsure, revise the concept and try a different example before proceeding.

## 3. Environment, safety and evidence admission

### 3.1 Required resources and route selection

Use paper, pencil, calculator or manual arithmetic, four small cards (or an editable plain-text grid) and a learner-owned notebook or evidence folder. An ordinary permitted browser is optional. A local spreadsheet may assist arithmetic, without macros. No program-writing prerequisites, installation, dedicated server or paid cloud service is required. The two parts have independent route choices: you may use S0 with a browser simulation, or authorized host inventory with paper simulation, or S0 and paper together.

| Activity | Permitted route | Fallback |
|---|---|---|
| Part A inventory | A personally owned or explicitly authorized machine, minimal read-only inspection | Supplied S0 |
| Part A calculation | Paper, calculator or simple spreadsheet | Manual arithmetic |
| Part B operational model | Route A: documented byte-addressed browser simulator | Route B: actual paper-card execution |
| Evidence | Redacted local records, paper or typed logs | Paper binder; no upload required |

### 3.2 Safety contract

Do not elevate privileges, bypass managed-device or network restrictions, install tools to overcome a restriction, change BIOS/UEFI, timings, voltages, overclocking, memory modules, firmware, affinity or NUMA policy. Do not disable ECC or inject faults. Do not read arbitrary physical memory, inspect other processes, collect memory dumps, stress RAM, exhaust resources or benchmark a production host. Never treat the synthetic addresses below as addresses to dereference on a real machine. Use the twelve listed synthetic reads only; a short preflight is bounded to three requests, and each additional run resets the same four-slot model. No long-running loops or real memory allocations are needed. Stop immediately if the host becomes unstable or a command fails for permissions. Seek normal authorized support only if required; use S0 or paper instead of repeatedly probing a restricted system.

Record only nonidentifying values relevant to the exercise. Remove serial numbers, asset tags, service tags, network addresses, usernames, machine names, private paths and confidential identifiers. Do not share a full system dump, even if it contains the desired cache fields. A cropped image can support a claim if safe, but a transcribed minimal table is sufficient. If redaction cannot preserve the required claim, use S0 rather than sharing sensitive material.

### 3.3 Start an evidence record

Copy this template to your own workspace or to workbook sections 2.2, 6.1, 7, 9 and 11. Leave actual results blank until you have obtained them. These labels are personal evidence labels, not additional files in the curriculum tree.

| Field | Learner entry |
|---|---|
| Record ID, date and time | ___ |
| Machine environment: physical / VM / WSL / container / synthetic | ___ |
| Authorization and admission diagnostic | ___ |
| Inventory source and observation date or S0 version | ___ |
| Operational route A or B, tool/version/access date if known | ___ |
| Constraints or fallback reason | ___ |
| Evidence location and redaction check | ___ |

Use evidence classes consistently: **synthetic input** (S0 and M), **predicted** (your pre-run calculations), **reference-model output** (the key or computed reference), **simulator observation** (actual browser or genuine paper-card run), **hardware observation** (authorized OS-visible inventory), **vendor-reported** (exact documented hardware specifications), **measured** (an actual instrumented result with defined method; not required here), and **unknown/not available** (with reason). A value calculated from S0 remains synthetic-derived; a printed expected result is not evidence of execution. Do not label a browser or card run as a physical cache measurement.

## 4. Part A — safe inventory and specification interpretation

### Step A1 — identify the environment and record provenance

Decide whether to use a real inventory or the supplied S0. It is acceptable to start with S0 even if a computer is available. If a redacted prior inventory is still applicable, reuse it with its original observation date and a note explaining why it still applies. A VM, WSL environment or container can expose properties that are not the physical host configuration; label the environment explicitly. Do not guess a processor model or a missing capacity.

Create the following table, adding rows for separate cache instances, units and sources as needed. Preserve the displayed unit before converting. Scope matters: a per-core value and a system aggregate are different quantities.

| Level or characteristic | Value and unit | Scope | Evidence class | Source/version/date | Uncertainty |
|---|---|---|---|---|---|
| CPU and hardware threads | ___ | ___ | ___ | ___ | ___ |
| Registers | ___ | ___ | ___ | ___ | ___ |
| L1I and L1D (separate if known) | ___ | ___ | ___ | ___ | ___ |
| L2 | ___ | ___ | ___ | ___ | ___ |
| L3 (optional) | ___ | ___ | ___ | ___ | ___ |
| Cache-line size | ___ | ___ | ___ | ___ | ___ |
| Installed RAM | ___ | ___ | ___ | ___ | ___ |
| Usable RAM | ___ | ___ | ___ | ___ | ___ |
| Available RAM (time-dependent) | ___ | ___ | ___ | ___ | ___ |
| Memory technology, rated and configured rates | ___ | ___ | ___ | ___ | ___ |
| Active channels and payload width | ___ | ___ | ___ | ___ | ___ |
| NUMA | ___ | ___ | ___ | ___ | ___ |
| ECC | ___ | ___ | ___ | ___ | ___ |
| Secondary storage | ___ | ___ | ___ | ___ | ___ |

### Step A2 — optional read-only inventory (only your applicable OS)

Each instruction below is a read-only query. No OS-specific query is mandatory. Review what it exposes before execution, run it only in an authorized normal account, and copy just the pertinent fields. If you use S0, skip these instructions and proceed to A3.

**Windows.** If permitted, open Task Manager → Performance → CPU and Memory. Record the reported cache sizes, core/thread information, memory total and speed with the displayed labels. If PowerShell CIM is already available, the following narrow queries request only the listed properties:

```powershell
Get-CimInstance Win32_Processor | Select-Object Name, L2CacheSize, L3CacheSize, NumberOfCores, NumberOfLogicalProcessors
Get-CimInstance Win32_PhysicalMemory | Select-Object Capacity, Speed, ConfiguredClockSpeed, DataWidth, TotalWidth
```

Processor cache properties are reported with documentation-specific kilobyte units; they do not on their own establish per-core sharing. Module Capacity is in bytes; DataWidth and TotalWidth are bits. ConfiguredClockSpeed is documented in MHz, with zero meaning unknown. Preserve the property name and raw value; do not mechanically treat it as effective MT/s or double it without an established reporting convention. Even a width difference does not establish enabled end-to-end ECC. Neither two module rows nor two slots establishes two active independent channels. Use the exact platform documentation to resolve ambiguity, or retain unknown. A missing property is not evidence that a cache does not exist. If access fails, stop; do not request elevation.

**Linux.** Use these existing tools if permitted; their output describes the OS-visible environment. The first command reports cache information; the second reports memory quantities in bytes. The last two are optional narrow read-only queries.

```sh
lscpu --caches
free -b
# Optional: selected usable/available memory fields
 grep -E '^(MemTotal|MemAvailable):' /proc/meminfo
# Optional: one cache's reported line size; index0 is not necessarily L1D
cat /sys/devices/system/cpu/cpu0/cache/index0/coherency_line_size
```

If `--caches` is unsupported, `lscpu --help` can establish the supported options, and plain `lscpu` may expose relevant model or NUMA information. Copy only relevant fields. When present, `ONE-SIZE` and `ALL-SIZE` describe a single instance and an aggregate respectively; check the installed tool's column interpretation. The memory row's total from `free -b` is usable RAM, not proof of installed DIMM capacity. Available memory is an estimate of memory that can be used without swapping; it is not the same as free. The `kB` unit used for ordinary memory sizes in `/proc/meminfo` conventionally means 1024 bytes. The cache sysfs path may not exist or may refer to a different cache type. Record only the stated scope; a guest's topology is not necessarily its host's. Do not install missing packages or probe restricted fields.

**macOS.** In the built-in Terminal, use each existing query individually if allowed:

```sh
sysctl -n hw.memsize
sysctl -n hw.cachelinesize
sysctl -n hw.l1dcachesize
sysctl -n hw.l2cachesize
sysctl -n hw.l3cachesize
```

These named hardware properties describe memory and cache sizes in bytes where available. Some keys can be absent or describe a particular performance level in heterogeneous CPUs; do not assume they describe all cores or all cache sharing. `man sysctl` gives local usage information. No write options (including `sysctl -w`) are permitted. If a key returns an error or unknown result, note that fact and use S0 if necessary. Generic cache size and RAM fields do not establish active memory channels, configured transfer rate or system ECC status.

**Vendor-reported route.** If a detailed property is absent, use only a specification for the exact processor/system model and applicable revision when available. Record the source title, property, version/revision and access date. A vendor's supported maximum rate or maximum number of channels does not establish that the installed memory is operating in that configuration. Where the evidence is incomplete, no actual peak bandwidth can be justified; compute S0 separately. No purchase, component removal or hardware change is necessary.

### Step A3 — supplied synthetic specification S0 (not an actual product)

These are the stipulated values for the guided laboratory, not specifications of your own machine and not measurements. Use S0 directly if the real-host route is unavailable. If you chose real inventory but relevant values are missing, retain that record and create a separate S0 map and calculation. Never blend the two cases into one machine. In particular S0 has 256 KiB of private L2 per core, not the illustrative L2 size in lesson 02.

| Characteristic | Assumed value | Scope |
|---|---|---|
| CPU | 4 cores; 1 hardware thread per core | Example only |
| Registers | General-purpose integer register file; size not specified | Per core |
| L1I, L1D | 32 KiB each | Private per core |
| L2 | 256 KiB | Private per core |
| L3 | 8 MiB | Shared among 4 cores |
| Cache line | 64 B | All three levels in this fictional example |
| Installed RAM | 2 × 8 GiB DDR4-3200 | 16 GiB; two active 64-bit payload channels by stipulation |
| Usable RAM | Not provided | Unknown |
| NUMA | One visible node by stipulation | Model only |
| ECC | Not specified | Unknown; do not infer |
| Secondary storage | 512 GB SSD (decimal) | Persistent capacity distinct from RAM |

Available RAM and register counts, precise cache associativities, cache and DRAM latencies, achieved bandwidth, and actual controller placement are not supplied either. The one visible NUMA node is a property of this fictional system, not evidence of perfectly uniform physical latency. The specified SSD capacity is not a guarantee of free filesystem space or durability. These distinctions are part of the inventory exercise.

## 5. Part A — draw and explain the hierarchy

### Step A4 — build your diagram before checking the reference

On a blank page draw a core with a register file, instruction fetch and execution/data paths. Draw L1I and L1D separately if the specification supports it. Label L2 sharing and L3 as optional in general (present and shared in S0). For S0 draw four cores with private caches, one shared L3, a memory controller and the two stipulated DRAM channels. Below DRAM draw a distinct storage path marked software/OS/I/O, not an ordinary continuation of cache miss lookup. A different architecture can use a different topology; mark unknown links and avoid guessing.

Use one of two scopes: either draw all four cores, or draw a representative core and explicitly annotate the other three identical instances. Label each private cache per core and each shared resource once. Mark registers, ordinary SRAM caches and ordinary DRAM as volatile. Mark SSD media as nonvolatile; storage-device buffers need not be persistent. Explain why DRAM requires refresh, while ordinary SRAM cache does not require periodic DRAM-style refresh. Avoid claims about actual clock cycles.

Show the following three paths in your own drawing or a companion caption:

1. A normal cacheable data load hits L1D and returns the requested bytes to a register. Its lower memory levels need not serve that demand.
2. A normal cacheable data load misses L1D and may be supplied from L2, optional L3 or DRAM; a miss may cause a cache-line fill. An instruction fetch is a separate path when instruction and data caches are split.
3. Data present only in a file can be staged through software/OS storage I/O into memory (DMA may participate). The processor does not routinely fetch a cache line straight from SSD after a DRAM miss. A register-to-register arithmetic instruction such as RV32I `add x7,x5,x9` need not issue a data load; instruction fetch is separate.

State at least three engineering trade-offs: more cache versus hardware area/power, more memory capacity versus cost, and persistent storage versus volatile access behavior, for example. Qualitative hierarchy tendencies are not exact latency rankings across arbitrary architectures. Neither cache nor RAM constitutes a backup. Write-back can retain modified data above DRAM, and coherence coordinates shared copies; the actual cache exercise below does not model either writes or multiple requesters.

### Step A5 — capacity and bandwidth worksheet

Keep installed capacity, cache data capacity and persistent storage separate. Use `1 KiB = 2^10 B`, `1 MiB = 2^20 B`, `1 GiB = 2^30 B`, `1 GB = 10^9 B`. For a known equal-size private cache level, multiply by the number of instances; count each shared cache instance once. Do not infer a per-core accessible capacity by dividing or multiplying a shared resource without the architecture's sharing rules.

For an explicitly configured rate `r` in MT/s, payload width `w` bits per transfer per path, and `c` equal active independent paths:

```text
payload bytes per transfer = w / 8
Bpeak = r × 10^6 × (w/8) × c       B/s
Bpeak in GB/s = r × (w/8) × c / 1000
```

MT/s already counts transfers; do not double the result for DDR. Additional ECC check bits do not count as user payload. If rates/widths differ, sum ideal rates path by path. Use a fully supported actual configuration or S0. Label every result as theoretical, not measured, and do not add independent read and write maxima for the same shared paths.

Complete the following before checking Section 10.1. Write intermediate arithmetic rather than only final values.

| Calculation | Your expression | Your value and unit |
|---|---|---|
| S0 L1I aggregate | ___ | ___ |
| S0 L1D aggregate | ___ | ___ |
| S0 L2 aggregate | ___ | ___ |
| S0 L3 total | ___ | ___ |
| S0 installed RAM, GiB and B | ___ | ___ |
| Payload bytes per channel per transfer | ___ | ___ |
| S0 per-channel theoretical peak | ___ | ___ |
| S0 aggregate theoretical peak in GB/s | ___ | ___ |
| S0 SSD capacity in B | ___ | ___ |
| M addressable bytes and last address (separate teaching model) | ___ | ___ |

Explain why neither S0's 64 B cache lines nor its memory capacity defines the dimensions of the toy cache used next. Also explain why the actual achieved bandwidth may be smaller than a calculated peak (refresh, scheduling, contention, traffic pattern or other bottlenecks). The result is a ceiling under the stated idealization, not an application transfer-time promise.

**Part A checkpoint:** confirm that the inventory has source and scope, your map separates storage from RAM, your calculations use explicit units, and unknown information remains unknown. Keep your first attempt even if later corrected.

## 6. Part B — fixture G and canonical model M

### Step B1 — lock the inputs and assumptions

The prescribed workload is exactly these **decimal byte addresses** in this order:

```text
0, 1, 2, 3, 4, 0, 16, 0, 16, 5, 20, 4
```

Twelve single-byte reads, including repeats. Do not sort, deduplicate, insert stores or change the radix. All addresses fit the specified range. Make no assumption about values stored at those addresses: the model tracks identity and residency, not data contents. Treat the names of configurations as D, A and F; do not confuse configuration A with operational browser route A.

| Parameter | Canonical M |
|---|---|
| Address width | 9-bit unsigned byte addresses 0–511 inclusive |
| Backing memory | 512 B; 128 blocks of 4 B each |
| Cache data capacity C | 16 B, excluding tag/valid/replacement metadata |
| Line size L | 4 B |
| Lines | 4 total |
| Request | One byte, one read per step |
| Initial state | Every way invalid; H = 0, M = 0 |
| Replacement | Exact LRU; invalid first, otherwise least recently accessed valid way in selected set |
| On hit | Use existing line; promote to MRU |
| Excluded | Writes, prefetch, coherence, other requesters, timing, background traffic |

| Configuration | Sets S | Ways W | Tag bits | Index bits | Offset bits | Required here |
|---|---:|---:|---:|---:|---:|---|
| D — direct mapped | 4 | 1 | 5 | 2 | 2 | Prediction and operational run |
| A — two-way | 2 | 2 | 6 | 1 | 2 | Prediction and operational run |
| F — fully associative | 1 | 4 | 7 | 0 | 2 | Reference reasoning for miss classification; operational run optional |

```text
D: [ tag 8:4 ][ index 3:2 ][ offset 1:0 ]
A: [ tag 8:3 ][ index 2   ][ offset 1:0 ]
F: [ tag 8:2 ]             [ offset 1:0 ]

D                   A                    F
set 0 [V=0]         set 0 [V=0][V=0]     set 0 [V=0][V=0][V=0][V=0]
set 1 [V=0]         set 1 [V=0][V=0]
set 2 [V=0]
set 3 [V=0]
```

Every configuration has `S × W × L = 16 B` of data. The empty-state sketch uses physical slots to count ways; the trace ledgers use logical recency lists (MRU→LRU), not fixed way numbering. `[ ]` denotes no valid residents. Reset before each run. Never carry residents or counters over from D to A.

### Step B2 — calculate addresses and predict locality

For address `a`, use:

```text
b = floor(a/L)       o = a mod L
start = b×L         last = b×L + L−1
i = b mod S          t = floor(b/S)
a = (t×S+i)×L+o
```

Calculate each block's inclusive byte interval, mark equal block numbers in the ordered sequence and separately circle exact address repeats. Describe where neighboring addresses remain in one block, where they cross a boundary and where repeated addresses might compete for an eligible set. Adjacent addresses do not always share a block; repeated addresses do not always hit. Predict from the declared cache state rather than from a general locality label.

For a refresher not taken from G, address 45 (`0x2D`, nine-bit `000101101`) has block 11, offset 1, interval 44–47. In D, set 3 and tag 2 reconstruct `(2×4+3)×4+1=45`; in A, set 1 and tag 5; in F, set 0 and tag 11. This example establishes the calculation method only. It does not reveal a G transition. Confirm the bit-field split in the three diagrams above.

### Step B3 — write separate pre-run prediction ledgers

Prepare a dated prediction for D and another for A. For F use a reference prediction on the same sequence if not doing the optional operational run. For each step, derive the fields before inspecting resident blocks. A valid matching tag within the selected set is a hit. On hit, move that block to the front of the selected set's recency list without a fill. On miss, if there is an invalid way, use it and record no victim; otherwise remove the least recently accessed block in the selected set, record its **block ID**, and insert the new block as MRU. No other set changes. Invalid entries are never part of the recency order. Use `—` for no victim, not 0 (block 0 is a real block). All twelve transitions must be recorded even when the state does not change.

Record first-reference misses as compulsory. For a later target miss, compare the same step in a separately cold fully associative LRU trace on G: if F misses, classify it as capacity under the module's convention; if F hits, classify it as conflict. The first-reference check comes first. F is a reference for classification even if you do not execute its operational run. Do not classify by spacing, by tag value, or by the number of ways alone.

Use this blank worksheet separately for each prediction and for each actual run. A full ledger is required; a final count cannot distinguish which step was wrong. In the `all sets` column, keep set order 0,1,2,3 for D; 0,1 for A; 0 for F. In each set list valid block IDs MRU→LRU. Also record the selected set before the operation.

| Record header | Your entry |
|---|---|
| G, configuration, prediction or operational run | ___ |
| Date/time and evidence ID | ___ |
| Ordered decimal inputs, n/C/L/S/W | ___ |
| Read width, exact LRU and exclusions | ___ |
| All invalid and zero counters confirmed | ___ |
| Tool/version/access date or paper route | ___ |
| Evidence class and limitations | ___ |

| Step | Address | b | o | i | t | Selected set before | H/M | Victim | All sets after | Running H | Running M |
|---:|---:|---:|---:|---:|---:|---|---|---|---|---:|---:|
| 1 | 0 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 2 | 1 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 3 | 2 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 4 | 3 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 5 | 4 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 6 | 0 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 7 | 16 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 8 | 0 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 9 | 16 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 10 | 5 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 11 | 20 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 12 | 4 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

After the predictions are written, date them and put them aside. Do not consult them or the reference tables during execution. The operational run should enact transitions using the configured simulator or cards, not reconstruct the prediction as if it were observed.

## 7. Part B — execute the operational model

### Step B4 — choose an approved route and verify preflight

Use browser route A if it is permitted and compatible. Otherwise use paper route B. Both are valid; a blocked GUI is not a reason to postpone the lab. Complete the orientation's three-request preflight if not already done. Keep its record separate from G. It checks arithmetic, placement and counting, but not all LRU behavior; never include its hits or misses in the fixture's statistics.

### Route A — University of Michigan byte-addressed simulator

Open the [EECS 370 Cache Simulator](https://vhosts.eecs.umich.edu/370simulators/cache/simulator.html) using a permitted ordinary browser with JavaScript and network access. Read the instructions, configuration and memory help. It documents a 512 B byte-addressable memory, nine-bit address fields, a load syntax and LRU. The page's exact client selector values, supported minimum browser versions and runtime behavior have not been independently established for every environment. If required controls or states are absent, do not change M or substitute a differently addressed tool; use route B. No installation or login is needed for the paper route. The alternative word-addressed simulator is not interchangeable with this one.

1. Set Block Size (B) to 4, # Sets to 4, and # Blocks/Set to 1. Choose the custom/equivalent configuration when supported. Verify the visible actual settings and capacity calculation `4×4×1 = 16 B`. Select or confirm the documented LRU behavior.
2. Enter the exact instruction text below. These are addresses inside the educational simulator only. They are not assembly instructions to execute on your own machine.

```text
ld 0
ld 1
ld 2
ld 3
ld 4
ld 0
ld 16
ld 0
ld 16
ld 5
ld 20
ld 4
```

3. Use Verify to check the input. Before the first Step, confirm that the cache is cold, every line invalid and both counters zero. If not, reset/reload according to the tool's help and recheck configuration and inputs. A button name alone is not evidence of a reset.
4. Use Step once per instruction, not continuous execution. Record the address split, whether the access hit or missed, the selected set and observed membership. Where the tool represents information by color, interpret it using its documented legend, the recorded states and running counters, not your own color assumptions. Record each row before advancing. If recency or a field is not directly displayed, derive it from the observed request and state history and label it as derived. Do not present a prediction as a displayed value. Valid membership and replacement matter, not the arbitrary choice of which invalid physical way is filled.
5. At the end of D record final counts and final state. Save a minimal redacted log and configuration evidence (a screenshot is optional, not sufficient on its own). Confirm exactly 12 requests were counted. If a field is missing, state why; if required states, counts or recency cannot be established from what is displayed, use route B for the required run.
6. Start fresh for A: set 4 B block size, 2 sets and 2 blocks/set. Confirm equal data capacity, re-enter G, Verify, confirm cold state and zero counters, and repeat steps 4–5. Optionally repeat for F (1 set, 4 blocks/set). Do not transfer cache state between configurations.

If the simulator fails to verify the decimal syntax, counts more than one request per step, uses words rather than bytes, cannot produce the configuration or differs from the exact LRU model, record the first divergent row and switch to route B. Preserve the incomplete browser record and its limitations; do not alter the reference answer merely to agree with a screenshot. Ripes is an optional later visualization with different model conventions and is not the oracle for this fixture.

### Route B — actual independent paper-card execution

Paper-card simulation is an operational educational model: you physically move block-ID tokens (or enact changes one at a time in a separate editable grid) and record the results as they happen. It is not a copy of the expected table. You do not need 512 physical cards: four resident slots and a small block-ID lookup chart are sufficient.

Prepare a backing-block chart by listing the 128 intervals `0–3`, `4–7`, and so on up to `508–511`, or by drawing just the intervals needed to find the current address using integer division. Use four small erasable cards representing cache lines. Mark the configuration and `MRU → LRU` above each set row. Empty places are invalid; never give an invalid place a resident block ID. Keep a separate operational ledger, distinct from the prediction.

```text
D: set 0 [empty]    set 1 [empty]    set 2 [empty]    set 3 [empty]
A: set 0 [empty][empty]   set 1 [empty][empty]     (MRU at left)
F: set 0 [empty][empty][empty][empty]             (MRU at left)
```

For each of the twelve addresses, in the prescribed order:

1. Find its block by locating the byte within its interval on the chart (or perform a fresh quotient/remainder calculation). Locate its allowed set using the set index. Record the requested fields and pre-state.
2. Compare the incoming block token with valid resident cards in that set only. If the block is already there, increment H and move the matching card to MRU; no new card or eviction is allowed.
3. Otherwise increment M. If an empty place exists, insert the new block at MRU and keep unused places invalid. If the set is full, remove its LRU card, write the removed block ID into the victim column, and insert the new block at MRU. Do not remove a card from another set, and do not mistake physical way number for recency.
4. Write all sets' after-states and running counts. Verify the target block is now resident in its selected set. Do not erase previous rows. Continue only with the resulting actual state, not with the reference answer.
5. Finish the full D run. Reset all four cards, counters and the ledger for A, then repeat. F is optional as an actual run; if performed, reset again. Retain dates and route details. A genuine typed record of a paper run is acceptable if labeled as such; it is still a model observation, not a hardware observation.

You can calculate addresses using a spreadsheet, but independently enact the resident state updates. A spreadsheet containing only filled-in expected results is not operational evidence. In a paper run do not inspect your earlier prediction until the operational ledger is complete. If you discover a genuine mistake, preserve the original attempt; a corrected run starts cold, not at an artificially repaired intermediate state.

## 8. Part B — calculate metrics and reason about locality

### Step B5 — summarize your recorded runs

Use `N=H+M`. For this fixture `N=12` requests per completed run. Every request is one byte, so requested bytes (with repeats) are `N` bytes. Each miss fills one 4 B line in M; modeled fill traffic is `4×M` bytes, not actual memory-controller or bus traffic. Clean eviction produces no modeled outgoing write; model W is excluded. Compute hits, misses, valid eviction count, hit and miss rates and fill traffic. Retain fractions until final display.

| Configuration and evidence class | H | M | N | H/N | M/N | Valid evictions | Fill bytes | Final state/evidence ID |
|---|---:|---:|---:|---|---|---:|---:|---|
| D prediction | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| D operational | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| A prediction | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| A operational | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| F reference prediction or actual run (label separately) | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

### Step B6 — optional timing interpretation within the guided report

To connect lesson 10 to the trace, use the following chosen synthetic fixed costs: hit lookup `h = 2 ns` and additional miss penalty `p = 40 ns`, the same costs for both organizations. This is a timing worksheet, not part of model M's simulation; real associative hardware might have different hit costs. The serial fixed-cost average for N > 0 is `AMAT = h + (M/N)×p`. An individual hit takes h and an individual miss takes h+p. Cross-check by weighting the two path durations or summing the per-request costs and dividing by N. No timing is read from the browser or measured while moving cards. Keep the fraction exact before rounding; an empty sample has undefined rates and mean. The timing assumptions supplement the roadmap and do not introduce a new acceptance threshold.

| Calculation | Your exact fraction | Rounded value with units |
|---|---|---|
| D synthetic AMAT | ___ | ___ |
| A synthetic AMAT | ___ | ___ |
| Optional F synthetic AMAT | ___ | ___ |

### Step B7 — write the explanation before consulting the key

Explain which requests exhibit spatial reuse and which repeat the exact address. Identify the set and tag for the competing blocks in D, whether a second way can retain them in A, and which replacement is needed on each actual miss. Count unique blocks and distinct requested byte addresses separately. Explain whether an observed reduction in line fills follows from more data capacity or from more flexible placement. Use the equal-capacity F reference to classify nonfirst misses. A larger degree of associativity can reduce conflicts on this trace without guaranteeing improvement on every workload, nor faster real CPU execution. Discuss why a real CPU's line size, cache levels, prefetching, coherence, workload and timing would affect actual results.

Connect the finding to one downstream engineering problem. For example, a contiguous array traversal can reuse neighboring data in a line; repeated computation on a small working set can reuse recently resident blocks; strided access or competing hot blocks can cause extra data movement. In a data-processing or AI inference workload, such effects may influence bandwidth and latency, but a small byte-read trace cannot establish token throughput, GPU performance or application speedup. Identify a real metric that would need later controlled measurement rather than claiming it was measured here.

## 9. Reconciliation procedure — preserve evidence before revealing answers

Do not open Section 10 (including its folded key), or the roadmap Section 5.4, until you have dated your independent predictions and completed both operational runs. If you have already seen the key, still complete the guided execution honestly; mark the prior exposure and do not claim independent score 2.

1. Compare your predictions against your actual logs step by step. Check address/radix, block and offset, set and tag, selected set before, H/M, victim, recency order, every unchanged set and running counts. The earliest differing row matters more than the final count.
2. Record the first disagreement, not just the eventual correction. Determine whether the calculation, model configuration, tool interpretation, initial state, or operational update is wrong. Distinguish differing physical empty-way allocation from an actual logical-state difference.
3. Only after saving these records, open Section 10 and compare with the reference output. A match with the key is not proof of operational execution. If both your prediction and execution share the same error, the independent reference can help locate it.
4. Correct the reasoning or choose the compatible paper route if the tool is the problem. Repeat the affected complete fixture from cold. Preserve the old record, new record and evidence of the correction. Do not repair old observations retroactively. If a rerun remains inconsistent, the guided completion gate remains pending.

| Run ID / config | First differing row and field | Expected/predicted | Actual recorded | Cause or hypothesis | Correction | Cold retest ID and result |
|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ |

If the first run agrees throughout, record `no discrepancy found` with the actual evidence IDs and date, rather than inventing a mistake. A potential error discussed for learning is an explicitly hypothetical error, not an actual observation.

| Symptom | Check first | Safe correction |
|---|---|---|
| First request hits | Cold state, valid bits, counter reset | Reset all ways and counters; start again |
| A decimal address maps unexpectedly | Input radix or byte/word address units | Recheck documented syntax and model M |
| Too many or too few valid slots | Line size, sets and ways | Recalculate S×W×L = 16 B |
| Valid tag agrees but wrong block | Selected set and reconstruction | Include index as well as tag |
| Victim on first fill | Invalid entries confused with valid ones | Use invalid first; record no victim |
| Reuse incorrectly misses or hits | State before request, matching block identity | Recalculate and reproduce from cold |
| Two-way victim appears wrong | LRU promotion on every hit | Update recency; distinguish FIFO |
| State looks different but residents match | Physical way placement vs logical MRU order | Compare membership, recency and victims |
| H+M is not 12 | Duplicate/missing step, carried counters | Restart and record exactly one row per request |
| Unavailable property or restricted tool | Environment admission | Mark unknown or use S0/paper |

## 10. Reference checks — only after predictions and actual runs

<details>
<summary>Open the S0 worked answer and fixture G reference ledgers only after completing your own attempts.</summary>

### 10.1 Part A — reference architecture and arithmetic

The following is the S0 conceptual map, not a photographed or measured machine. A different valid drawing can convey the same architecture and evidence. Each core's register file and L1/L2 cache instances are private in this synthetic case; register capacity is unknown. L3 is present in S0 but optional in general.

```text
Four cores (one thread/core), each with private volatile resources:
  Core 0                Core 1                Core 2                Core 3
  registers             registers             registers             registers
  L1I / L1D             L1I / L1D             L1I / L1D             L1I / L1D
  32 / 32 KiB           32 / 32 KiB           32 / 32 KiB           32 / 32 KiB
  L2 256 KiB            L2 256 KiB            L2 256 KiB            L2 256 KiB
        |                     |                     |                     |
        +---------------------+----------+----------+---------------------+
                                         |
                              L3 8 MiB (one shared instance)
                                         |
                              Memory controller (conceptual)
                                 /                    \
               64-bit payload channel 0     64-bit payload channel 1
                   DRAM 8 GiB                    DRAM 8 GiB
                      \                              /
                       installed volatile RAM 16 GiB
                                      |
                  software / OS / I/O transfers (DMA possible)
                                      |
                          SSD media 512 GB (nonvolatile)
```

Within each core the instruction-fetch path accesses L1I and the cacheable data-load path uses L1D; register operands are not themselves memory requests. Lines in the drawing represent conceptual relationships, not guaranteed physical buses. The storage path is mediated by I/O, not the path of every ordinary cache miss.

| Property | Worked calculation | Result |
|---|---|---|
| L1I aggregate | 4 × 32 KiB | 128 KiB = 131,072 B |
| L1D aggregate | 4 × 32 KiB | 128 KiB = 131,072 B |
| L2 aggregate | 4 × 256 KiB | 1,024 KiB = 1 MiB = 1,048,576 B |
| L3 shared once | 1 × 8 MiB | 8 MiB = 8,388,608 B |
| Installed RAM | 2 × 8 × 2^30 B | 16 GiB = 17,179,869,184 B |
| Payload width per path | 64 bits / 8 bits per byte | 8 B/transfer |
| Theoretical peak per channel | 3,200 × 10^6 × 8 B/s | 25.6 GB/s |
| Aggregate peak | 25.6 × 2 GB/s | 51.2 GB/s |
| SSD media capacity | 512 × 10^9 B | 512,000,000,000 B |
| Model M address space | 2^9 byte locations | 512 B, addresses 0–511 |

The 51.2 GB/s uses stipulated active paths, not the number of modules alone. In binary rate units it is about 47.68 GiB/s. Aggregate L1 or L2 values do not mean one core can use all private cache instances as its own cache. Adding L1I, L1D, L2, L3, RAM and SSD would not yield an installed RAM capacity: these are distinct resources, with possible duplicate cached data. Usable/available memory, ECC, register sizes and achieved speed remain unknown. S0's 64 B line size is a synthetic workstation property; M's 4 B line makes the hand experiment small. Neither M's 512 B backing capacity nor its 9-bit address width describes S0's physical address width.

### 10.2 Part B — address and locality reference

The ledger outputs below are **reference-model outputs**. They are not evidence of your execution, an external simulator run or actual hardware behavior. All states list valid block IDs in MRU→LRU order. `—` means no valid victim; `[ ]` means no valid residents. All four initial D sets, both A sets and the F set are empty. Each row begins from the immediately preceding row's after-state.

| Step | Decimal a | Hex a | Block b | Offset o | Inclusive interval |
|---:|---:|---|---:|---:|---|
| 1 | 0 | `0x00` | 0 | 0 | 0–3 |
| 2 | 1 | `0x01` | 0 | 1 | 0–3 |
| 3 | 2 | `0x02` | 0 | 2 | 0–3 |
| 4 | 3 | `0x03` | 0 | 3 | 0–3 |
| 5 | 4 | `0x04` | 1 | 0 | 4–7 |
| 6 | 0 | `0x00` | 0 | 0 | 0–3 |
| 7 | 16 | `0x10` | 4 | 0 | 16–19 |
| 8 | 0 | `0x00` | 0 | 0 | 0–3 |
| 9 | 16 | `0x10` | 4 | 0 | 16–19 |
| 10 | 5 | `0x05` | 1 | 1 | 4–7 |
| 11 | 20 | `0x14` | 5 | 0 | 20–23 |
| 12 | 4 | `0x04` | 1 | 0 | 4–7 |

### 10.3 Configuration D — full reference transition ledger

4 set(s), 1 way(s) each. Required independent operational log for this guided exercise.

| Step | a | b | o | i | t | Selected set before | H/M | Victim | All sets after (set order) | H | M |
|---:|---:|---:|---:|---:|---:|---|---|---|---|---:|---:|
| 1 | 0 | 0 | 0 | 0 | 0 | [ ] | M | — | 0: [0]; 1: [ ]; 2: [ ]; 3: [ ] | 0 | 1 |
| 2 | 1 | 0 | 1 | 0 | 0 | [0] | H | — | 0: [0]; 1: [ ]; 2: [ ]; 3: [ ] | 1 | 1 |
| 3 | 2 | 0 | 2 | 0 | 0 | [0] | H | — | 0: [0]; 1: [ ]; 2: [ ]; 3: [ ] | 2 | 1 |
| 4 | 3 | 0 | 3 | 0 | 0 | [0] | H | — | 0: [0]; 1: [ ]; 2: [ ]; 3: [ ] | 3 | 1 |
| 5 | 4 | 1 | 0 | 1 | 0 | [ ] | M | — | 0: [0]; 1: [1]; 2: [ ]; 3: [ ] | 3 | 2 |
| 6 | 0 | 0 | 0 | 0 | 0 | [0] | H | — | 0: [0]; 1: [1]; 2: [ ]; 3: [ ] | 4 | 2 |
| 7 | 16 | 4 | 0 | 0 | 1 | [0] | M | 0 | 0: [4]; 1: [1]; 2: [ ]; 3: [ ] | 4 | 3 |
| 8 | 0 | 0 | 0 | 0 | 0 | [4] | M | 4 | 0: [0]; 1: [1]; 2: [ ]; 3: [ ] | 4 | 4 |
| 9 | 16 | 4 | 0 | 0 | 1 | [0] | M | 0 | 0: [4]; 1: [1]; 2: [ ]; 3: [ ] | 4 | 5 |
| 10 | 5 | 1 | 1 | 1 | 0 | [1] | H | — | 0: [4]; 1: [1]; 2: [ ]; 3: [ ] | 5 | 5 |
| 11 | 20 | 5 | 0 | 1 | 1 | [1] | M | 1 | 0: [4]; 1: [5]; 2: [ ]; 3: [ ] | 5 | 6 |
| 12 | 4 | 1 | 0 | 1 | 0 | [5] | M | 5 | 0: [4]; 1: [1]; 2: [ ]; 3: [ ] | 5 | 7 |

### 10.4 Configuration A — full reference transition ledger

2 set(s), 2 way(s) each. Required independent operational log for this guided exercise.

| Step | a | b | o | i | t | Selected set before | H/M | Victim | All sets after (set order) | H | M |
|---:|---:|---:|---:|---:|---:|---|---|---|---|---:|---:|
| 1 | 0 | 0 | 0 | 0 | 0 | [ ] | M | — | 0: [0]; 1: [ ] | 0 | 1 |
| 2 | 1 | 0 | 1 | 0 | 0 | [0] | H | — | 0: [0]; 1: [ ] | 1 | 1 |
| 3 | 2 | 0 | 2 | 0 | 0 | [0] | H | — | 0: [0]; 1: [ ] | 2 | 1 |
| 4 | 3 | 0 | 3 | 0 | 0 | [0] | H | — | 0: [0]; 1: [ ] | 3 | 1 |
| 5 | 4 | 1 | 0 | 1 | 0 | [ ] | M | — | 0: [0]; 1: [1] | 3 | 2 |
| 6 | 0 | 0 | 0 | 0 | 0 | [0] | H | — | 0: [0]; 1: [1] | 4 | 2 |
| 7 | 16 | 4 | 0 | 0 | 2 | [0] | M | — | 0: [4, 0]; 1: [1] | 4 | 3 |
| 8 | 0 | 0 | 0 | 0 | 0 | [4, 0] | H | — | 0: [0, 4]; 1: [1] | 5 | 3 |
| 9 | 16 | 4 | 0 | 0 | 2 | [0, 4] | H | — | 0: [4, 0]; 1: [1] | 6 | 3 |
| 10 | 5 | 1 | 1 | 1 | 0 | [1] | H | — | 0: [4, 0]; 1: [1] | 7 | 3 |
| 11 | 20 | 5 | 0 | 1 | 2 | [1] | M | — | 0: [4, 0]; 1: [5, 1] | 7 | 4 |
| 12 | 4 | 1 | 0 | 1 | 0 | [5, 1] | H | — | 0: [4, 0]; 1: [1, 5] | 8 | 4 |

### 10.5 Configuration F — full reference transition ledger

1 set(s), 4 way(s) each. Optional operational comparison; the reference is used for miss classification.

| Step | a | b | o | i | t | Selected set before | H/M | Victim | All sets after (set order) | H | M |
|---:|---:|---:|---:|---:|---:|---|---|---|---|---:|---:|
| 1 | 0 | 0 | 0 | 0 | 0 | [ ] | M | — | 0: [0] | 0 | 1 |
| 2 | 1 | 0 | 1 | 0 | 0 | [0] | H | — | 0: [0] | 1 | 1 |
| 3 | 2 | 0 | 2 | 0 | 0 | [0] | H | — | 0: [0] | 2 | 1 |
| 4 | 3 | 0 | 3 | 0 | 0 | [0] | H | — | 0: [0] | 3 | 1 |
| 5 | 4 | 1 | 0 | 0 | 1 | [0] | M | — | 0: [1, 0] | 3 | 2 |
| 6 | 0 | 0 | 0 | 0 | 0 | [1, 0] | H | — | 0: [0, 1] | 4 | 2 |
| 7 | 16 | 4 | 0 | 0 | 4 | [0, 1] | M | — | 0: [4, 0, 1] | 4 | 3 |
| 8 | 0 | 0 | 0 | 0 | 0 | [4, 0, 1] | H | — | 0: [0, 4, 1] | 5 | 3 |
| 9 | 16 | 4 | 0 | 0 | 4 | [0, 4, 1] | H | — | 0: [4, 0, 1] | 6 | 3 |
| 10 | 5 | 1 | 1 | 0 | 1 | [4, 0, 1] | H | — | 0: [1, 4, 0] | 7 | 3 |
| 11 | 20 | 5 | 0 | 0 | 5 | [1, 4, 0] | M | — | 0: [5, 1, 4, 0] | 7 | 4 |
| 12 | 4 | 1 | 0 | 0 | 1 | [5, 1, 4, 0] | H | — | 0: [1, 5, 4, 0] | 8 | 4 |

### 10.6 Reference metrics and interpretation

| Config | H | M | N | Hit rate | Miss rate | Valid evictions | Fill bytes |
|---|---:|---:|---:|---|---|---:|---:|
| D | 5 | 7 | 12 | 5/12 ≈ 41.67% | 7/12 ≈ 58.33% | 5 | 28 B |
| A | 8 | 4 | 12 | 8/12 ≈ 66.67% | 4/12 ≈ 33.33% | 0 | 16 B |
| F | 8 | 4 | 12 | 8/12 ≈ 66.67% | 4/12 ≈ 33.33% | 0 | 16 B |

For D, steps 1,5,7,11 are first references to blocks 0,1,4,5, hence compulsory. D misses again at steps 8,9,12; each is a hit in F and therefore a conflict miss under the prescribed convention. A and F miss only at the four first references. No capacity misses occur here: the four unique blocks fit the fully associative four-line reference and it never evicts. D has five valid evictions (steps 7, 8, 9, 11 and 12). A and F have none. This distinguishes first-reference misses from valid evictions: a compulsory miss can evict another valid block if its selected set is full.

Steps 1–4 visit addresses 0–3 within block 0. After its first fill, the next three reads hit in all configurations. Step 5 visits address 4 across the block boundary, so a neighboring byte may miss. Step 6 repeats address 0 and hits. Blocks 0 and 4 map to D set 0 with different tags (0 and 1); steps 7–9 replace each other in D, whereas A set 0 holds both with tags 0 and 2. Step 10 reads address 5 within previously referenced block 1, which remains resident. Block 5 at step 11 competes with block 1 in D set 1 (tags 1 and 0), and step 12 re-references block 1; A set 1 retains both blocks with tags 2 and 0. The four unique blocks are 0,1,4,5. There are eight distinct requested byte addresses (0,1,2,3,4,5,16,20), but 12 requested bytes counting repeats. Distinct blocks and distinct bytes are different quantities.

The hit count increases from 5 to 8: a difference of three hits, or 25 percentage points. Fill traffic decreases from 28 B to 16 B, a 12 B reduction (12/28 ≈ 42.86% relative to D). This improvement comes from placement flexibility at identical data capacity. It is not a measured bandwidth or speedup. With other traces or hardware, greater associativity need not reduce misses or reduce hit latency.

Using the chosen synthetic `h=2 ns` and additional `p=40 ns`:

```text
D: AMAT = 2 + 40×7/12 = 76/3 ns ≈ 25.33 ns
   independent sum: (5×2 + 7×42)/12 = 304/12 ns
A: AMAT = 2 + 40×4/12 = 46/3 ns ≈ 15.33 ns
   independent sum: (8×2 + 4×42)/12 = 184/12 ns
F: same count and timing assumptions as A, hence 46/3 ns
```

These are conditional, serial fixed-cost means, not measurements of an actual processor or of browser execution. The fixed equal lookup cost is an instructional simplification. A real system may overlap requests and have different cost per lookup or penalty.

</details>

## 11. Report and guided completion

Prepare a brief engineering report in your learner-owned workspace. State the purpose, environment, source of each inventory item, assumptions and configuration, map and calculation results, separate pre-run predictions and actual operational records, row-level comparison, locality explanation, discrepancy and retest outcome, at least one limitation and the source list actually used. Use the full ledgers as supporting evidence, not just screenshots or the answer table. A source list may consist of S0, the module and documentation used on the selected route; do not claim to have consulted documents you did not read. Include dates and the tool version/access date when known.

| Required deliverable | Acceptance condition | Your evidence ID/status |
|---|---|---|
| Environment and safety record | Authorized or synthetic route; no prohibited operations; privacy preserved | ___ |
| Inventory/assumption table | Values, units, scope, evidence class, source/date, unknowns | ___ |
| Hierarchy map | Correct levels and paths; volatile/persistent labels; L3 optional in general; storage boundary | ___ |
| Capacity/bandwidth worksheet | Correct S0 arithmetic or fully supported actual calculation; S0 separately if unknown | ___ |
| Manual prediction D and A | All 12 rows each, pre-state and after-state, H/M, victims, recency | ___ |
| Operational run D and A | Separately cold, exact configuration, all 24 required transitions logged and verified | ___ |
| F reference reasoning | Same trace and capacity for classification; actual F run optional for G | ___ |
| Summary and interpretation | Counts, rates, fill traffic and locality explanation agree with ledgers | ___ |
| Discrepancy/retest log | First divergence, correction, cold retest or explicit no-discrepancy record | ___ |
| Report/source list | Traceable, safely labeled evidence and clear limitations | ___ |

Check arithmetic and state invariants: every address reconstructs; each valid block maps to its set; occupancy never exceeds ways; no duplicate resident block; on hit there is no victim or fill; on miss victim only if full; all other sets unchanged; H+M equals the step count; final rates sum to one before rounding. These checks are necessary but not sufficient: compare the actual sequence and reference row by row. A record may have correct totals but wrong intermediate states.

**Completion rule:** accurate hierarchy and arithmetic, all D and A hit/miss decisions and state transitions verified, no unresolved configuration errors, correct evidence labeling, both safety and evidence-integrity conditions satisfied. The guided lab is complete only when those conditions are documented. Score 0 means an assessed attempt is incorrect, unable to perform or lacks necessary evidence; score 1 means guided/partial performance (a completed guided lab establishes at most 1); score 2 requires independent correctness, explanation and reproducible verification and cannot be awarded solely for G. Not assessed is distinct from 0. Do not average marks or compensate for a safety or evidence-integrity failure with mathematical success. If a gate fails, record the gap and safe corrective retest; keep completion pending until satisfied. The project and final assessment have their own separate acceptance gates.

### 11.1 Small transfer check (before independent lab)

Without the G key, use a new tiny example (not I): explain how a four-line cache could hold a repeated four-block working set and still suffer placement conflicts. Draw two blocks that would compete in a single selected set, and explain how an invalid way differs from a valid eviction. In your own words explain why two modules do not prove two active channels and why an S0 calculation does not prove your machine's peak. Record any uncertainty and revisit the corresponding lesson; this is guided preparation and not a substitute for the independent lab. Do not preview the next fixture or its key.

## 12. Necessary operational documentation and next step

The [laboratory orientation](README.md) lists the permitted tool roles and known limitations. For the optional tools, use the relevant documentation below to interpret fields and verify compatibility. Record the references you personally use in the report. These are operational learning resources, not a requirement to browse every link or to install any tool.

| Resource | Use in this lab |
|---|---|
| [University of Michigan EECS 370 Cache Simulator](https://vhosts.eecs.umich.edu/370simulators/cache/simulator.html) | Browser input syntax, byte-addressing, cache configuration, counters and LRU help |
| [Microsoft Win32_Processor](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-processor) and [Win32_PhysicalMemory](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-physicalmemory) | Interpret the selected CIM fields, units and missing values |
| [Linux lscpu](https://man7.org/linux/man-pages/man1/lscpu.1.html), [free](https://man7.org/linux/man-pages/man1/free.1.html), [proc_meminfo](https://man7.org/linux/man-pages/man5/proc_meminfo.5.html) | Interpret OS-visible topology, usable and available memory |
| [Apple determining system capabilities](https://developer.apple.com/documentation/kernel/1387446-sysctlbyname/determining_system_capabilities) | Interpret hardware size and performance-level properties; local `man sysctl` for usage |

Enter the result in workbook Section 11 and keep your original and corrected evidence. Once the guided lab has met its completion conditions, proceed to `Labs/02-independent-practice-and-evidence.md` when delivered. That file requires fresh independent reasoning, separate operational D/A/F runs and independently verified evidence. Do not use the guided key as evidence of independent mastery. No project or final mastery task is completed by reading this file alone.
