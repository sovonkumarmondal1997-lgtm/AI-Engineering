# 04 — SRAM, DRAM and Memory Refresh

**Module:** `05-Memory-Architecture-and-Hierarchy/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Version:** 1.0 — instructional baseline  
**Depth:** Core conceptual cell operation, refresh, comparison and simple availability mathematics; introductory DRAM bank commands.

Read the [module README](README.md), complete [lesson 03](03-volatile-versus-nonvolatile-memory.md), and use the [learning-notes workbook](learning-notes.md). This lesson uses ordinary powered CMOS SRAM and conventional capacitor-based DRAM as representative technologies. Every numerical configuration and timing below is synthetic, unless explicitly identified as a definition or mathematical identity. No actual circuit, hardware timing measurement or system modification is necessary.

## 1. Introduction — two ways of keeping a bit

A computer must retain billions of bits while it runs. Some bits must be accessible very close to the processor; others must fit economically into a much larger working memory. One storage technology cannot simultaneously minimize access delay, area, energy and cost for every workload. A typical processor therefore uses different technologies at different levels.

**SRAM** stands for static random-access memory. Its ordinary bit cell uses an electronic feedback circuit that remains in one of two stable states as long as suitable power is supplied. **DRAM** stands for dynamic random-access memory. Its ordinary bit cell represents a bit using charge on a tiny capacitor. That charge gradually leaks, so the contents must periodically be restored even if software never asks for them.

Both are normally volatile. The word *static* means SRAM does not require periodic DRAM-style refresh to hold an unchanged bit while powered. It does not mean SRAM retains data after power is removed. The word *dynamic* concerns charge restoration, not dynamic allocation by a program. Both support address-based access; random access does not promise identical latency for every address or every prior access history.

The engineering problem is a trade-off: powered feedback provides a convenient fast storage element, but generally requires more cell circuitry; charge storage is compact, but the small signal must be detected and restored and the cells maintained by refresh. A memory hierarchy uses these complementary strengths.

## 2. Learning objectives and boundaries

After this lesson, independently:

- Define SRAM, DRAM, bit cell, inverter, access transistor, word line, bit line, capacitor, sense amplifier, row buffer, precharge and refresh.
- Reconstruct a conceptual common 6T SRAM cell and a conceptual conventional 1T1C DRAM cell, labeling storage elements, selection controls and data paths.
- Explain both stable feedback states, SRAM hold/read/write, DRAM charge-based hold, sensing, restoration and writing.
- Explain why DRAM needs scheduled refresh even when applications perform no reads, and why normal row sensing and restoration are not a substitute for a complete refresh schedule.
- Explain row activation, sensing/restoration, column selection, transfer and precharge in a representative DRAM bank.
- Compare SRAM and DRAM density, latency, cost, energy and retention with implementation-dependent qualifications.
- Calculate refresh-unavailable and non-refresh-available fractions under a stated nonoverlap model, including two fresh mastery problems.
- Connect ordinary SRAM to CPU caches and DRAM to main memory without claiming a universal implementation.

| Depth | Treatment |
|---|---|
| Core | Feedback and capacitor storage; read, write, hold and refresh; density and latency trade-offs; simple unavailable-time calculations. |
| Introductory | Arrays, differential sensing, row buffers, activation, precharge, bank overlap, controller coordination and self-refresh. |
| Deferred | Device physics, capacitance/voltage equations, transistor sizing, timing registers, semiconductor fabrication, JEDEC electrical and timing requirements, DRAM scheduling policies, ECC codes, cache mapping and GPU memory technology. |

The controller and module interfaces will be studied in lessons 05 and 12. Cache line behavior and mapping belong to lessons 06–09. Quantitative access-time and bandwidth models belong to lesson 10; error correction belongs to lesson 13. We do not configure memory or prescribe refresh intervals.

## 3. Prerequisite diagnostic and mathematical refresher

From modules 02 and 03, recall binary digits, bytes, powers of two, a transistor as a controlled switch, the NOT operation and a state-holding circuit. From module 04, recall that a load obtains a value from memory and a register supplies instruction operands. From lessons 01–03, recall that an address is a label, cache and RAM have different roles, and volatile technology is not persistent storage.

Attempt first, then check the expected reasoning.

| Diagnostic | Expected reasoning |
|---|---|
| What is NOT 0? NOT 1? | 1 and 0 respectively. |
| Can two memory locations store identical bits? | Yes; distinct addresses can contain the same value. |
| Does ordinary DRAM retain reliable data indefinitely without power? | No; it is volatile. |
| How many bits in 8 B? | 8 × 8 = 64 bits. |
| What is 6/200 as a percentage? | 0.03 × 100% = 3%. |
| Is a cache a backup of the contents of an SSD? | No; its role is to accelerate access to selected working data. |

A nanosecond (ns) is 10⁻⁹ seconds; a microsecond (µs) is 10⁻⁶ seconds, or 1,000 ns. A cycle is one period of a stated clock, not a fixed number of seconds unless its period is known. Percent means per hundred. To calculate a time fraction, express numerator and denominator in the same units. The denominator must be positive. For example, 25 ns of 1 µs means 25/1,000 = 0.025 = 2.5%, not 25/1.

If you cannot explain a diagnostic, review the related topic and use different input before continuing. Do not infer a completed diagnostic from reading the key.

## 4. From a bit to a memory array

A bit is a logical value, 0 or 1. A physical cell encodes that logical value in a distinguishable physical state. A memory array groups cells into rows and columns with selection circuitry. The cell is not itself the entire RAM module: address decoding, data lines, sense circuits, write drivers and control logic are also required.

| Term | Meaning in this lesson |
|---|---|
| Transistor | Controlled electronic device; for this conceptual model, an access switch or part of a logic circuit. |
| Inverter (INV) | Logic element producing the complement of its input. |
| Bit cell | Circuit or physical element storing one logical bit in our representative examples. |
| Word line (WL) | Row selection signal controlling access transistors. |
| Bit line (BL) | Data/sensing connection to selected cells. |
| Complementary bit line (BL_bar) | Partner of BL in a common differential SRAM arrangement. |
| Decoder | Logic selecting a row or column from address-related inputs. |
| Sense amplifier | Circuit resolving a small electrical difference into a reliable logical state; in conventional DRAM it also helps restore selected cells. |
| Write driver | Circuit driving data onto appropriate lines to change selected state. |
| Capacitor | Element storing separated electrical charge. |
| Bank | A subdivision of DRAM with row-selection and row-buffer resources, subject to implementation-specific sharing. |
| Row buffer | Sense-amplifier structures holding an activated row for column accesses. |
| Precharge | Prepare bit lines for sensing; in a DRAM bank, closing an open row and returning bit lines to the ready state after restoration/timing requirements are met. |
| Refresh | Scheduled restoration of DRAM contents before leakage makes the state unreliable. |

A toy 4-row by 8-column array illustrates selection:

```text
                    Column / data paths
                 c0 c1 c2 c3 c4 c5 c6 c7
row decoder  r0  [ ][ ][ ][ ][ ][ ][ ][ ]
             r1  [ ][ ][ ][ ][ ][ ][ ][ ] <-- select row 1
             r2  [ ][ ][ ][ ][ ][ ][ ][ ]
             r3  [ ][ ][ ][ ][ ][ ][ ][ ]
                 |  |  |  |  |  |  |  |
                 sensing / writing circuitry
```

Each bracket represents one bit cell. If this toy design exposes one entire row as an addressable unit, it has four 8-bit units: 4 × 8 = 32 bits = 4 B, with two row-address bits. This is an explicitly assumed array interface, not a claim that a DRAM bank is a CPU byte-addressable array with exactly one row per byte. Real devices use complex internal mappings, multiplexed selection and burst transfers. Lesson 01's address labels describe an interface, not the physical wiring of this array.

## 5. SRAM — static random-access memory

### 5.1 Powered feedback

An inverter maps input 0 to output 1 and input 1 to output 0. Connect two inverters so that the output of each becomes the input of the other. Name their two internal nodes Q and Q_bar. The relationships are `Q = NOT Q_bar` and `Q_bar = NOT Q` when the circuit has settled. There are two complementary stable logical states:

| Q | Q_bar | First relationship | Second relationship | Stable logical state? |
|---:|---:|---|---|---|
| 0 | 0 | Not satisfied | Not satisfied | No |
| 0 | 1 | Satisfied | Satisfied | Yes |
| 1 | 0 | Satisfied | Satisfied | Yes |
| 1 | 1 | Not satisfied | Not satisfied | No |

The pair is **bistable**: it has two stable states. The feedback reinforces the selected state while the circuit is powered. This truth table describes ideal settled logic; it does not simulate analog switching, noise margins, metastability or power-up state.

### 5.2 Common six-transistor cell (6T)

A common CMOS SRAM bit cell uses two inverters of two transistors each, plus two access transistors. Total = 2 × 2 + 2 = 6 transistors per bit cell. Other cell topologies exist; 6T is the teaching model, not a universal design.

```text
             Common 6T SRAM bit cell (logical connectivity)

               +--------[ INV: Q -> Q_bar ]--------+
               |                                   v
 BL --[A1]---- Q                                   Q_bar ----[A2]-- BL_bar
               ^                                   |
               +--------[ INV: Q_bar -> Q ]--------+

          WL controls gate of A1 and gate of A2
          Each INV has power and ground connections (not drawn).
          A1/A2 = access transistors; BL/BL_bar = complementary data lines.
```

Trace the upper inverter from Q to Q_bar and the lower inverter back from Q_bar to Q. These are cross-coupled, not two independent registers. Each access transistor connects a different internal node to a different data line; a common word line selects both access devices. The diagram omits transistor symbols, supply wiring, sense amplifiers, precharge and write-driver circuitry. It is a logical connectivity diagram, not a fabrication schematic.

### 5.3 Hold, read and write

**Hold:** The word line is inactive, so the two access transistors isolate the nodes from the bit lines. The powered feedback maintains Q and Q_bar. There is no need to periodically read and rewrite each bit solely to replace leaked capacitor charge as in conventional DRAM. SRAM still consumes leakage power and has finite electrical operating margins.

**Read:** In a conventional differential arrangement, peripheral circuitry prepares the bit lines, selects a row using WL, and allows the stored cell state to develop a small difference between BL and BL_bar. A sense amplifier interprets that difference. Then the access is ended. Under valid operating conditions the cell retains its original logical state. A real design must ensure that the read does not disturb the state beyond its margins. The external read result need not wait for the bit lines to reach full logical voltage swings.

**Write:** Write drivers establish suitable complementary values on the two bit lines. Asserting WL couples those lines to Q and Q_bar. The drivers force the latch into the desired stable state; after the word line is deasserted, the feedback holds the new state. We do not calculate driving strength, pulse width or voltage.

| Operation | Access transistors | Peripheral action | Logical result |
|---|---|---|---|
| Hold | Off | No selected-cell transfer | Previous bit retained while powered |
| Read | On during selection | Prepare lines and sense difference | Previous bit returned; cell remains logically unchanged |
| Write 0 | On during selection | Drive line pair for Q=0 | Q=0, Q_bar=1 after successful write |
| Write 1 | On during selection | Drive line pair for Q=1 | Q=1, Q_bar=0 after successful write |

This is a representative cell protocol. An actual SRAM array can have different read ports and sensing arrangements; a cache controller and CPU interface hide these electrical details.

## 6. DRAM — dynamic random-access memory

### 6.1 Charge storage and access switch

A capacitor can hold electrical charge. In an ordinary DRAM cell, the stored physical state is interpreted as a logical bit. In this lesson, a well-charged capacitor denotes 1 and a low-charge state denotes 0; real encoding polarity can vary. A typical cell has one access transistor and one capacitor, abbreviated **1T1C**. The word line selects the transistor, and the bit line connects the cell to shared sensing and writing circuitry.

```text
                     Conventional DRAM 1T1C cell

 WL (row select) ---- controls gate of access switch
                                |
                                v
 BL (bit line) ------------[ access T ]------o storage node
       |                                      |
       |                                     --- capacitor
       |                                     ---
       |                                      |
 [sense / restore / write]                reference plate
       |
 [column selection / data path]
```

The gate control is separate from the data path. A reference plate is not a second stored bit. Sense and write circuits are peripheral, typically shared across cells in an array rather than duplicated in every bit cell. The drawing does not specify actual voltages, transistor polarity or capacitor geometry.

### 6.2 Hold and leakage

With the access transistor off, the capacitor is nominally isolated. Real isolation is imperfect: charge can leak and the distinguishable electrical state can degrade. Keeping the chip powered is necessary but not sufficient for reliable indefinite retention without restoration. Temperature and device characteristics affect retention behavior. Refresh must occur while the bit can still be reliably sensed; it cannot be assumed to reconstruct information after it has already been lost.

### 6.3 Read, sense and restore

A conventional DRAM read begins with bit lines prepared for sensing. Row selection connects cell capacitors to bit lines. Charge sharing creates a small change relative to a prepared reference. The sense amplifier detects and amplifies the difference and drives the bit line to restore the cell's intended charge state while it remains connected. Charge sharing disturbs the original capacitor state; the sense-and-restore operation is therefore fundamental to reliable reading. A complete successful logical read does not intentionally erase the data.

```text
Before selection:       isolated cell + prepared bit line
Activate selected row:  cell connected to bit line
Sense:                  small electrical difference resolved
Restore:                amplified state drives connected cell
Transfer:               selected column(s) exchange logical data
Close when needed:      disconnect row and precharge bit lines
```

Sensing and restoring overlap in real circuits; the steps describe causal functions, not exact serial timing. Column data may become available before full restoration is complete, subject to device timing constraints. No user instruction is needed to rewrite each bit after a normal DRAM read.

### 6.4 Write

When a row is active, the selected column path and write circuitry impose the intended logical state on the corresponding sense/bit-line path, changing the connected capacitor state. The device must allow sufficient write recovery before closing the row. The new charge state is then held until future accesses or maintenance restoration. A write changes the logical value; refresh should preserve it. Neither operation makes ordinary DRAM nonvolatile.

### 6.5 Read versus refresh versus write

| Operation | Purpose | Logical effect in a successful operation | External data transfer required? |
|---|---|---|---|
| Ordinary read | Obtain data requested by a memory client | Returns current logical value; restores selected state as part of access | Yes, to requesting interface |
| Ordinary write | Replace selected data | Sets requested new logical value | Yes, supplied write data |
| Refresh | Maintain data retention | Preserves intended existing value | No user payload transfer required |
| Hold between accesses | Keep bit temporarily isolated | Intended bit remains readable for a limited retention window | No |

An ordinary row activation also restores that row; it does not ensure all other rows are restored before their deadlines. A controller/device refresh mechanism must cover required cells even during an idle workload. Refresh is not cache flushing, disk saving, backup or error correction. It is maintenance of volatile physical state.

## 7. From a DRAM cell to a bank access

A row contains many cells that share selection. A bank includes selection logic, storage arrays and sensing resources. A row buffer consists of sensing structures associated with an activated row; it is not a second persistent copy or a CPU cache line. Many DRAM designs can retain an open row for additional column requests, avoiding a new activation of that row on every request. The exact organization and scheduling depend on the device and controller.

```text
           memory controller (conceptual command/data interface)
                     |                       ^
                     v                       |
           +----------------------------------------+
           | DRAM bank                              |
row select |  row 0 [cells......................]   |
    ------>|  row 1 [cells......................]   |
           |  row 2 [cells......................]   |
           |        | bit lines |                    |
           |  [sense amplifiers / active row buffer] |
           |                    |                    |
           |             column selection -----------+ --> data path
           +----------------------------------------+
```

In a simplified single-bank model, begin with no row open (precharged):

1. **Activate:** select a row, connect its cells to the prepared bit lines.
2. **Sense and restore:** detect charge-dependent signals, amplify and restore selected cells. The sense amplifiers represent the open row.
3. **Column transfer:** select part of the active row for a read or write; multiple accesses to that row may be possible while it remains open.
4. **Precharge when needed:** finish required restoration/write recovery, close the row and prepare bit lines for a later activation.
5. **Refresh as required:** the device/controller arranges periodic restoration independently of application access demand. The applicable refresh operation and idle-bank requirements depend on the device.

This sequence is not an actual JEDEC command script. No delay values, row-address bit layout, clock configuration or timing-setting recommendation is implied. A real device may overlap operations across banks and channels, use different refresh modes, and enforce additional timing constraints. Self-refresh is a supported low-power mode in some DRAM devices in which internal logic maintains refresh; suitable power is still necessary.

### Worked conceptual access sequence

Assume one fictional bank, initially closed. Each request targets a single row/column pair. Keep the active row open after each read; close it only when the next request needs a different row. Ignore refresh and all parallelism in this short trace. The row/column numbers below are abstract labels, not physical addresses. R = read transfer, A = activation including sensing/restoration, P = precharge.

| Request | Row | Column | Open row before | Necessary model actions | Open row after |
|---:|---:|---:|---|---|---|
| 1 | 0 | 1 | None | A, R | 0 |
| 2 | 0 | 3 | 0 | R | 0 |
| 3 | 2 | 0 | 0 | P, A, R | 2 |
| 4 | 2 | 2 | 2 | R | 2 |
| 5 | 0 | 0 | 2 | P, A, R | 0 |

Totals: 3 activations, 2 precharges, 5 read transfers. No final close is included. Requests 2 and 4 reuse the already open row. Verify by counting row changes (two), adding the first activation (one), and counting the requests (five). This illustrates why history can change DRAM access cost, not why a CPU cache must hit. A different row-closing policy changes the counts. CPU cache lines, bank mapping, memory timing and actual performance are not modeled here.

## 8. Refresh-availability mathematics

Refresh uses time and hardware resources. In a toy single-resource model, suppose that during each observation interval the resource cannot do non-refresh work for a specified portion of time. We can compute the fraction theoretically available for other work. This is not a reliability uptime metric, refresh specification, achieved bandwidth or average request latency.

Let:

- `T` = total observation interval, in ns, seconds or cycles.
- `r` = total time within that interval during which the specified resource is unavailable for non-refresh work due to refresh, in the same unit.
- `A` = fraction of that interval available for non-refresh work, under the assumption that the remaining time is otherwise available.

Conditions: `T > 0`, `0 ≤ r ≤ T`. If the unavailable periods overlap, count the union of blocked time for the specified resource, not their sum. For the introductory examples they do not overlap. A fraction is dimensionless.

```text
Unavailable time fraction = r / T
Available time            = T - r
Availability fraction A   = (T - r) / T = 1 - r / T
Unavailable percentage    = 100 × r / T
Available percentage      = 100 × A
```

### 8.1 Original roadmap example: 4 ns of 100 ns

Suppose the toy bank is unavailable for 4 ns in each 100 ns interval. All other time is otherwise available.

1. Use the same unit: both values are in ns.
2. Divide 4 by 100: 0.04.
3. Multiply by 100 to obtain 4% unavailable.
4. Subtract: 100 ns − 4 ns = 96 ns available.
5. Divide 96 by 100: 0.96 = 96% available.
6. Check: 4 + 96 = 100 and 4% + 96% = 100%.

```text
Toy interval [0,100) ns (not to scale)
0     4                                             100
|#####|...............................................|
  4 ns unavailable             96 ns otherwise available
```

This example is exactly the roadmap's synthetic calculation, not a timing for any physical DRAM bank. It does not prescribe refresh every 100 ns or say a real bank spends exactly 4% of its time refreshing.

### 8.2 Original practice: 6 of 200 cycles

The toy controller is unavailable for 6 of 200 cycles. Assume equal-duration cycles and no overlap. Unavailable fraction = 6/200 = 3/100 = 0.03 = 3%. Available cycles = 200 − 6 = 194; 194/200 = 97/100 = 97%. Check by adding percentages. We cannot convert 194 cycles to ns without a stated clock period.

### 8.3 Mixed units and boundaries

Suppose 75 ns within 2 µs is unavailable. Convert 2 µs to 2,000 ns. The unavailable fraction is 75/2,000 = 3/80 = 0.0375 = 3.75%; available time = 1,925 ns; availability = 96.25%. Inverse check: 2,000 × 0.0375 = 75 ns.

| T | r | Available time | Unavailable | Available |
|---:|---:|---:|---:|---:|
| 100 ns | 4 ns | 96 ns | 4% | 96% |
| 200 cycles | 6 cycles | 194 cycles | 3% | 97% |
| 2,000 ns | 75 ns | 1,925 ns | 3.75% | 96.25% |
| 50 cycles | 0 cycles | 50 cycles | 0% | 100% |
| 50 cycles | 50 cycles | 0 cycles | 100% | 0% |

Zero unavailable time in an observation window does not establish that a physical DRAM never needs refresh. Zero available time means the modeled resource cannot do non-refresh work during that window, not that data is necessarily lost. Reject `T = 0` or `r > T`: an invalid denominator or inconsistent model cannot yield a meaningful percentage.

### 8.4 Why availability is not measured performance

Suppose two fictional independent banks each have one 10-cycle blocked interval within a 100-cycle window. Bank A is blocked in cycles [0,10), bank B in [10,20). Each bank is individually 90% available. At least one bank is available throughout the window, but both banks are simultaneously available for only 80 cycles. If instead both are blocked in [0,10), each is still 90% available, and both are available for 90 cycles, but neither is available for 10 cycles. These are different workload opportunities even with identical per-bank ratios. The example assumes independence and ignores shared buses, scheduling constraints and queuing. It does not imply a real device implements either policy.

One can count 180 available bank-cycles across two banks in either example (2 × 90), out of 200 bank-cycles. That 90% resource-time ratio does not establish 90% of peak bandwidth. A request targeting a busy bank may wait even when another bank is idle. Other requests may be limited by transfers, row conflicts or other shared resources. Lesson 10 treats access time and transfer rates separately.

## 9. Density, cost, latency and energy trade-offs

The common 6T SRAM and 1T1C DRAM cells help explain different engineering objectives. A smaller cell usually permits more bits in a comparable area, but transistor count is not a direct measure of silicon area. DRAM capacitors require special fabrication and peripheral circuits. Memory chips also have decoders, sense circuits, interconnect, control, repair resources and packaging. A transistor count does not predict yield, price or chip size.

Consider only the storage-cell devices for 256 logical bits. The common SRAM model uses 256 × 6 = 1,536 transistors. The conventional DRAM model uses 256 transistors and 256 capacitors. Both arrays represent 256 bits = 32 B of raw payload. The ratio of the two transistor counts is 6:1, but it is **not** an area, power, cost or speed ratio. The count excludes every peripheral device and all redundancy. Verify the count by multiplying the number of rows and columns in an assumed 16-by-16 array, then applying the devices per cell.

| Dimension | Ordinary SRAM (representative 6T) | Ordinary DRAM (representative 1T1C) |
|---|---|---|
| Storage principle | Powered bistable feedback | Charge-dependent state with periodic restoration |
| Retention while powered | No periodic DRAM-style refresh required | Refresh required before state degrades |
| Retention without power | Volatile | Volatile |
| Cell density | Generally lower because of larger cell circuitry | Generally higher for conventional memory arrays |
| Cost per stored bit | Typically higher | Typically lower for large working memories |
| Access latency | Generally low in small on-chip arrays | Often greater; row activation, sensing and interface contribute |
| Maintenance and access energy | Leakage and switching, even when no refresh operation exists | Leakage, activation, restoration, refresh and transfers |
| Typical role | CPU cache data and metadata arrays | Main memory and other high-capacity volatile memory |
| Important qualification | Size, ports, process and layout matter | Generation, temperature, controller, access history and workload matter |

Do not assume one technology always consumes less power than the other. A tiny SRAM cache and a very large DRAM population are not comparable simply by total power. A fair comparison specifies capacity, fabrication, activity, supply conditions, access width, interface, measurement interval and objective. Similarly, a large SRAM array can have substantial delay, and an open DRAM row may supply successive column transfers efficiently. No fixed latency is assigned to either technology here.

Why not build all RAM from SRAM? Its ordinary cell circuitry generally makes very large capacity expensive in area and cost. Why not use ordinary DRAM for every close cache? Charge sensing, restoration, access constraints and timing can conflict with the latency goals of close CPU caches. Why not eliminate refresh to improve performance? Doing so violates the retention requirement; it risks corrupting data. A correct engineer treats data integrity as a hard constraint and uses supported controller/device behavior rather than sacrificing correctness.

## 10. How these technologies cooperate in a computer

Recall the conceptual hierarchy from lesson 02. A CPU instruction may already have its operands in registers. For a normal cacheable load, nearby cache circuitry checks whether the requested data is available. In many designs that nearby cache is implemented with SRAM. When the relevant caches cannot supply data from resident ordinary main memory, the memory controller coordinates a DRAM request. Its result can be used to fill a cache and supply the CPU. Storage I/O is a separate software/device path when nonresident or file data must be brought into accessible memory.

```text
 CPU execution / registers
             |
     normal cacheable access
             v
  nearby cache (often SRAM) ---- hit ----> return requested data
             |
      relevant caches miss
             v
      memory controller <---- refresh coordination (conceptual)
             |
        DRAM bank(s)
             |
        data response
             +---------------------------> cache fill / CPU response

 SSD/HDD persistent media: separate OS/I/O path, not a DRAM cell tier.
```

The arrows represent conceptual request and response relationships, not a particular processor's bus topology or timing. Refresh is a device/controller maintenance responsibility; the CPU is not required to run a separate software instruction to restore every memory cell. Cache replacement, coherence and write policies are treated later. DRAM row buffers are not CPU caches, even though both may exploit repeated access patterns.

### Practical engineering scenarios

| Scenario | Relevant reasoning | Do not conclude |
|---|---|---|
| A processor repeatedly uses a small working set | Nearby SRAM-based caches can reduce lower-level requests when data remains resident. | That every request hits, or that the processor has a specific cache size. |
| A large dataset is scanned once | Large DRAM capacity and efficient transfers matter; a small cache cannot retain everything. | That DRAM refresh is the only bottleneck. |
| An inference service serves a model with a large weight footprint | Data capacity, locality and transfer costs may constrain the workload; memory tiers have different roles. | That all model weights fit in CPU cache or that host DRAM equals accelerator memory. |
| A training job requires checkpoints | Ordinary SRAM and DRAM working state is volatile; persistent checkpoint storage is a separate durability concern. | That refresh makes a model checkpoint persistent. |
| A platform team compares memory-equipped servers | Confirm configured capacity, actual workload and platform specifications; distinguish theoretical capability from measurement. | That SRAM versus DRAM alone predicts end-to-end throughput. |

Software engineering uses this reasoning when organizing data and explaining memory access costs. Data engineering uses it when choosing working-set sizes and understanding streaming versus reuse. Backend and distributed systems use it when distinguishing cached working state from durable records. DevOps and MLOps use it when sizing resources and investigating bottlenecks. Machine learning and AI infrastructure use it when reasoning about data movement, model weights and limited fast memory. Later modules develop the architecture-specific measurements and optimizations; the present lesson is a foundation, not a tuning guide.

## 11. Guided practical activity — paper cell models and refresh ledger

**Goal:** Independently reproduce the logic of cell retention and refresh and verify a bounded time calculation. Use only paper, pencil and an ordinary calculator. No programming or live machine inspection is needed. Suggested duration 25–40 minutes, excluding review. All values and events are invented solely for this exercise. Write predictions before reading the expected results.

### 11.1 Part A — two-state SRAM card

Draw two boxes Q and Q_bar, two feedback arrows each containing one inverter, and two access switches controlled by WL. Use BL and BL_bar labels. Make two paper cards labeled 0 and 1. Assume successful read/write under valid powered operating conditions. Start with Q=0, Q_bar=1. Record the returned data only for reads. A power removal terminates the reliable-state model; do not write a new arbitrary known value.

| Step | Event | Q after | Q_bar after | Returned value / uncertainty |
|---:|---|---|---|---|
| 0 | Initial powered state | 0 | 1 | Not a read |
| 1 | Hold | ___ | ___ | ___ |
| 2 | Write 1 | ___ | ___ | ___ |
| 3 | Read | ___ | ___ | ___ |
| 4 | Write 0 | ___ | ___ | ___ |
| 5 | Hold | ___ | ___ | ___ |
| 6 | Conceptual loss of sustaining power | ___ | ___ | ___ |

Verify both inversion equations whenever a valid powered state is present. Explain why an invalid complementary pair would not be an ideal stable state. Do not assume contents become all zero at power loss. Do not power off a real machine to test this.

### 11.2 Part B — DRAM charge-state card

Draw a word line controlling a switch, a bit line, a capacitor and a shared sensing/restoration block. Use four labels rather than voltages: **readable 1**, **readable 0**, **unreliable/unknown**, and **not guaranteed after loss of power**. For this exercise alone assume an isolated cell's readable retention limit is exactly 5 arbitrary ticks after a complete write or restore, exclusive of tick 5. Every complete successful read or refresh of a still-readable cell resets its age to zero. A successful write under power sets the state and resets its age. No overlapping operations, temperature changes or electrical values are modeled. This invented threshold is not a real DRAM retention time.

Initial event at tick 0: write 1. At tick 2, read and restore. At tick 6, refresh. At tick 10, read and restore. At tick 15, attempt to determine the retained bit without assuming success (the limit is reached); stop the trace at that uncertainty. Keep track of age *before* each action. A refresh cannot be assumed to recover an unknown old value. For each event, say whether external payload is exchanged and whether the intended bit is known after the action.

| Tick | Event | Age before | State after | External payload |
|---:|---|---|---|---|
| 0 | Write 1 | Not applicable | ___ | ___ |
| 2 | Read/restore | ___ | ___ | ___ |
| 6 | Refresh | ___ | ___ | ___ |
| 10 | Read/restore | ___ | ___ | ___ |
| 15 | Retention limit reached | ___ | ___ | ___ |

For a fresh comparison, change tick 6 to a refresh at tick 7, keeping the prior read at tick 2. Stop when the retention limit is reached, and explain why continuing with a known value would be fabricated reasoning. This tests the toy assumptions, not real memory reliability.

### 11.3 Part C — blocked-time ledger

Draw a strip of 20 cells numbered 0 through 19. Treat each cell as one equal-duration cycle. Mark [2,5) and [12,14) as unavailable, where an interval includes its start and excludes its end. All remaining cycles are otherwise available. Before looking at the key, count blocked cells directly and calculate the complement. Then independently compute the interval lengths using subtraction. Label the results as derived teaching-model values.

```text
Cycle:    00 01 02 03 04 05 06 07 08 09 10 11 12 13 14 15 16 17 18 19
Blocked:  __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __
```

Fresh comparison: move the second blocked interval to [4,7). Count the union of blocked cells without counting cycle 4 twice. Explain why the simple sum of interval lengths is now wrong for this single resource. This variation is optional extension reasoning within the same availability concept.

### 11.4 Expected results — open after attempting

Part A: hold keeps (0,1); write 1 sets (1,0); read returns 1 and retains (1,0); write 0 sets (0,1); hold keeps (0,1); power loss removes the guarantee of a reliable state, so both entries are unknown/not guaranteed, not necessarily zero. Only step 3 returns a value. Verify that each of the five powered post-event states has Q_bar = NOT Q.

Part B: tick 0 known 1, external write payload 1; tick 2 age 2, readable 1, external read payload 1, age reset; tick 6 age 4, readable 1 after refresh, no external user payload; tick 10 age 4, readable 1, external read payload 1; tick 15 age 5, reliability no longer guaranteed in the toy model, unknown result, no successful read asserted. In the fresh variant, tick 7 is five ticks after tick 2, so stop and mark unknown before claiming successful refresh. At each successful event independently calculate age as current tick minus latest completed restoration/write tick.

Part C: unavailable cycles 2,3,4,12,13 (five). Total 20, available 15, unavailable 25%, available 75%. Interval-length check: (5−2) + (14−12) = 5. In the overlapping variant, [2,5) and [4,7) have union [2,7), length 5, not 6; direct count 2,3,4,5,6, again 75% available. Counting overlaps twice creates a false performance claim.

### 11.5 Evidence to record

Record your cell diagrams, assumptions, predictions, completed tables, arithmetic, second checks, first discrepancy (if any), correction and one fresh variation in `learning-notes.md`. Evidence classes: a diagram and calculation are **derived/predicted**; an actual paper-card manipulation you carried out is a paper-model observation, not a browser simulator run or hardware measurement. If not performed, mark not performed. Do not turn expected results into a fake observation. If a discrepancy remains, record it as unresolved and repeat with fresh inputs after reviewing the relevant section.

## 12. Common mistakes and troubleshooting

| Mistake | Correct reasoning / recovery step |
|---|---|
| Static means permanent. | SRAM is volatile; static describes powered retention without periodic DRAM refresh. |
| DRAM means dynamically allocated software memory. | Dynamic refers to restoring the physical storage state. Allocation is separate. |
| One inverter stores a bit forever. | Common SRAM uses a cross-coupled bistable pair and access transistors; power and operating margins matter. |
| WL carries the stored bit. | WL controls selection; bit lines carry the sensing/write path. |
| SRAM never consumes energy while holding. | Leakage and peripheral power remain; absence of refresh is not zero energy. |
| DRAM charge sharing permanently erases every read bit. | Sense and restore are part of normal successful access. |
| Reading a few rows eliminates the refresh requirement. | Other cells still need scheduled restoration before retention degrades. |
| Refresh reconstructs already lost data. | It preserves readable state, not a guaranteed correction mechanism. |
| Refresh is a disk flush or checkpoint. | It maintains volatile cell contents, not persistence. |
| Precharge always writes the row to disk or clears it. | It prepares the bank/bit lines after the required restoration and closes a row, not a persistent transfer. |
| 6T means SRAM is exactly six times larger or costlier. | Device counts omit geometry and all peripheral circuitry. |
| Every random access has identical delay. | Row state, controller and interface affect latency. |
| Available fraction is measured throughput. | It is a toy resource-time ratio under stated assumptions. |
| Sum overlapping blocked intervals without checking. | Count the union for the specified resource; state the denominator. |
| Use 4 ns and 100 µs as if the units match. | Convert to common units before dividing. |
| Improve performance by reducing refresh manually. | Do not change settings; correctness and supported specifications are mandatory. |
| A temperature-dependent retention issue justifies testing real hardware. | Use supplied data and conceptual reasoning; no heat, voltage or fault injection. |

When a result differs from the expected answer, first check which technology and operation is meant, then the assumptions, time units, interval boundaries and arithmetic. For cell diagrams, trace each arrow and check that WL is a gate control and not a data line. For row traces, check the open row before each request rather than counting every request as an activation. Record the earliest discrepancy and solve a different example independently. Never change actual memory timing, BIOS, refresh, ECC, voltage or clocks as a troubleshooting step in this lesson.

## 13. Independent practice questions

Attempt all questions before reading Section 14. Show calculations and draw labeled diagrams rather than merely writing technology names. The questions are formative, not a substitute for the fresh mastery assessment.

1. Expand SRAM and DRAM and explain the words static and dynamic in this context.
2. Are ordinary SRAM and DRAM volatile? Explain why neither is a durable storage medium by itself.
3. Draw the common 6T SRAM logical cell, label its two inverters, nodes, two access switches, WL and two bit lines; state the device count.
4. Determine whether Q=1, Q_bar=1 is an ideal stable state of the inverter pair. Show the two relationships.
5. Starting at (Q,Q_bar)=(1,0), execute read, write 0, hold, read. Give the two returned values and final state.
6. Draw the conventional DRAM 1T1C cell, label the access switch, storage node, capacitor, reference plate, gate control and sense/restore path.
7. Explain why a DRAM read requires sensing and restoration; contrast it with a successful SRAM read.
8. Explain why idle DRAM needs refresh and why refresh does not guarantee recovery of a previously lost bit.
9. Arrange the conceptual functions activate, sense/restore, column transfer, and precharge for a closed-row access followed by closing the row. Explain why actual timing may overlap.
10. A toy single bank is initially closed. Requests visit rows 1,1,3,3,1 in that order. Under the open-row model in Section 7, count activations, precharges and reads, without final close.
11. A toy bank loses 9 ns of a 150 ns window to refresh, otherwise available. Calculate both percentages and available time.
12. A controller is blocked 18 cycles in a 240-cycle window. Calculate availability and verify by inverse calculation.
13. A 4 µs window includes 320 ns unavailable. Calculate availability and remaining ns.
14. A 32-by-16 toy bit-cell array has what payload in bits and bytes? For common 6T and 1T1C cells, calculate cell device counts; explain why they cannot establish area ratio.
15. In a toy 40-cycle window, blocked intervals [5,15) and [10,20) overlap. Count unavailable time and available percentage for one resource.
16. Two equal-capacity memory proposals use conventional SRAM and DRAM. Explain three trade-offs and why exact power and latency require more information.
17. Explain why a DRAM row buffer is not an L1 cache, and why a cache miss is not automatically a storage read.
18. A classmate proposes disabling refresh or unplugging a computer to verify the lesson. Explain the safe alternative and identify which evidence may be recorded.

## 14. Worked answers and second checks

1. Static random-access memory and dynamic random-access memory. Static refers to ordinary powered feedback without periodic charge restoration; dynamic to periodic restoration of capacitor-based storage. Random access describes address-based selection, not equal latency. Check: neither name implies persistence or software allocation.
2. Both normally require sustaining power. SRAM feedback must be powered; DRAM must be powered and refreshed. Persistent storage uses other retention mechanisms and a defined durability contract. Check by classifying ordinary CPU cache and DDR main memory in lesson 03.
3. Draw the upper inverter from Q to Q_bar, lower from Q_bar to Q; WL controls A1 and A2 separately from data, BL couples to Q and BL_bar to Q_bar when selected. Two transistors per CMOS inverter gives four, plus two access transistors gives six. Check that each node is driven by the opposite inverter and has exactly one access connection in this model.
4. No. NOT 1 = 0, so neither relationship is satisfied with both nodes 1. The two settled complementary pairs are (0,1) and (1,0). Check by evaluating the two equations directly.
5. First read returns 1 and keeps (1,0); write sets (0,1); hold preserves it; final read returns 0. Final pair (0,1). Check with the last successful write and the complementary relation.
6. Draw BL through a WL-controlled access transistor to a storage node, capacitor between node and reference, sense/write circuitry on BL. Check: only the data path connects to the capacitor through the switch; gate control is separate. One access transistor and one capacitor per conventional cell, peripheral circuits excluded.
7. Connecting the cell to a prepared bit line disturbs its small charge state; sensing interprets the signal and restoration replenishes the intended state. A normal valid SRAM read senses a differential signal from a powered latch without requiring a DRAM-style restoration cycle. Check the distinct physical storage mechanisms; both successful logical reads preserve intended data.
8. Leakage continues even with no software traffic. All required cells must receive maintenance restoration before losing reliable state. A refresh of an already unreliable state cannot establish the original bit. Check against the age-limit exercise, keeping its numbers synthetic.
9. Activate the row, sense and restore, select/transfer the requested column, then close/precharge when needed after timing requirements. Sensing, restoration and data availability may overlap; the ordering describes functions, not exact timing. Check by asking why column selection needs an active row and why changing rows requires a prepared bank.
10. A,R; R; P,A,R; R; P,A,R. Three activations, two precharges, five reads. Independent check: two row changes plus the initial activation; one read per request.
11. 9/150 = 3/50 = 0.06 = 6% unavailable; 141 ns available; 141/150 = 94%. Check 141+9=150 and 94+6=100.
12. 18/240 = 3/40 = 7.5% unavailable. Remaining 222 cycles = 92.5%. Inverse check: 240 × 0.925 = 222; 240−222=18.
13. 4 µs = 4,000 ns. 320/4,000=0.08=8% unavailable. Remaining 3,680 ns; 92% available. Inverse check 4,000 × 0.92 = 3,680.
14. 32 × 16 = 512 cells/bits = 64 B. SRAM: 512 × 6 = 3,072 transistors. DRAM: 512 transistors plus 512 capacitors. Check by multiplying the two row/column dimensions and dividing bits by 8; geometric area, cost and energy depend on fabrication and peripheral circuitry, not only counts.
15. Union [5,20) covers 15 cycles; 25 cycles available, 25/40 = 62.5%. Check by adding lengths 10+10−5 overlap = 15. Unavailable is 37.5%.
16. Ordinary SRAM typically uses larger cell circuitry, costs more per bit and suits fast nearby arrays; ordinary DRAM typically offers greater density and lower cost per bit but needs restoration/refresh and has row timing constraints. Exact power/latency depend on size, process, activity, timing, interface and workload. Check by stating a fair same-capacity, same-condition comparison and identifying unknown quantities rather than inventing them.
17. A row buffer holds the activated DRAM row in sensing structures; L1 holds selected memory blocks close to a CPU under cache policies. A miss can be supplied by another cache or DRAM; SSD/HDD access follows separate software/I/O mechanisms. Check by drawing the two locations in the hierarchy.
18. Do not disable refresh, unplug hardware, overclock, stress memory or inject faults. Use the paper model and bounded availability worksheet. Record actual calculations or paper-model observations as such, not hardware evidence. Check against the module safety rules.

## 15. Fresh mastery assessment and remediation

Use a blank page and hide the key below. The roadmap requires reconstructing both diagrams, explaining refresh independently and solving two availability problems. These tasks implement that gate without adding a requirement for hardware experiments.

| ID | Independent task | Required evidence |
|---|---|---|
| M1 | Reconstruct SRAM and DRAM conceptual cells without the diagrams; trace hold, read and write in both. | Correct labels, cross-coupled inverter path, access gate versus data path, sense and restoration, two complementary SRAM states, and volatility. |
| M2 | Explain why a powered idle DRAM must refresh, how row activation and restoration relate to refresh, and why refresh is not persistence. Compare the technologies and give three qualified trade-offs. | Own-word explanation, conceptual bank access path, qualified density/latency/cost or energy comparisons, no universal timing claim. |
| M3 | A toy resource is unavailable for 14 ns in 175 ns. Remaining time is otherwise available; calculate unavailable and available time and percentages. | Units, fraction, complement, inverse or sum check. |
| M4 | In a nonoverlapping 360-cycle window, 27 cycles are unavailable. Compute availability and unavailable percentage; explain what cannot be inferred about actual bandwidth. | Correct exact fractions and percentages, independently checked, scope limitations. |

### Mastery key — only after saving an independent attempt

M1: Two CMOS inverters cross-coupled with two access transistors driven by a common WL, BL/BL_bar to different nodes. Powered stable states (0,1) and (1,0). Valid SRAM read retains state, write changes selected bit. Conventional DRAM capacitor through one WL-controlled transistor to BL, sense/restore path and reference plate. Charge leakage, sense/restore and successful write correctly explained; both normally volatile. Do not require a transistor-level schematic.

M2: Cell leakage continues without external requests; ordinary activation restores selected row, scheduled refresh covers required cells independent of application demand, with implementation-dependent timing. Column transfer and precharge serve normal row access; refresh does not require user payload transfer or make DRAM nonvolatile. Three sound trade-offs with qualifications, such as density, typical access latency and cost per bit, plus energy if chosen. Real device specifications and workload are needed for quantified claims.

M3: 14/175 = 2/25 = 0.08; 8% unavailable. Available 161 ns; 161/175=23/25=92%. Check 175×0.08=14 or 161+14=175.

M4: 27/360=3/40=7.5% unavailable. 333 cycles available; 333/360=37/40=92.5%. Check 360×0.925=333. This is resource-time availability under the stated assumptions, not measured bandwidth or a universal refresh penalty.

Use the inherited 0/1/2 competency scale: 0 absent or incorrect; 1 partial or assisted; 2 independently correct, explained and supported by reproducible evidence. All required components must reach 2; do not average away a missing diagram or a wrong refresh calculation. If a key was consulted early, construct a new independent diagram explanation or choose a new valid pair T,r before calculating expected results. A reviewer can choose unseen cases. Self-assessment should be labeled as such. If M1 or M2 is incomplete, redraw or re-explain without the guide; if M3/M4 is wrong, solve a fresh case using both the fraction and complement methods. Document the original mistake and correction.

| Competency | Score/status | Evidence location | Correction or fresh retest |
|---|---|---|---|
| SRAM diagram and operations | Not assessed | ___ | ___ |
| DRAM diagram and operations | Not assessed | ___ | ___ |
| Refresh and bank access explanation | Not assessed | ___ | ___ |
| Three qualified trade-offs | Not assessed | ___ | ___ |
| M3 availability | Not assessed | ___ | ___ |
| M4 availability and limitations | Not assessed | ___ | ___ |
| Safety and evidence integrity | Not assessed | ___ | ___ |

Safety and honest evidence remain mandatory. No claim of module mastery follows from this lesson alone.

## 16. Summary and next-lesson handoff

- SRAM stores an ordinary bit with powered stable feedback; typical 6T cells have two inverters and two access devices. DRAM stores a bit using charge; typical 1T1C cells have one access transistor and one capacitor.
- Both are normally volatile. DRAM's ordinary row access involves sensing and restoration, and periodic refresh is necessary for retention. Refresh is not saving data to disk or recovering a lost bit.
- Row activation, open-row column access and precharge help explain history-dependent memory latency. Real device organization and timing differ.
- SRAM commonly serves close caches; DRAM commonly provides high-capacity working memory. Density, cost, latency, power and complexity require engineering trade-offs.
- `A = (T-r)/T` applies to a specified toy resource with otherwise available time, common units, positive T and correctly counted blocked time. It does not measure throughput.

Record one independently constructed refresh example, both diagrams, and a misconception with a correction in the learning-notes workbook. Complete the fresh mastery gate before proceeding. The next scheduled lesson is `05-ram-capacity-memory-channels-and-bandwidth.md`, which builds on DRAM's role as main memory and introduces module capacity, channels, effective transfer rates and theoretical payload bandwidth. No further topic is required to complete the present lesson.
