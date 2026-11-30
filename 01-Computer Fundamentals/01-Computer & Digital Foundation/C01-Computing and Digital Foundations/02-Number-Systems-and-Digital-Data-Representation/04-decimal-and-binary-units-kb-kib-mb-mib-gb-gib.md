# 04 — Decimal and Binary Units: kB, KiB, MB, MiB, GB and GiB

**Version:** 1.0 | **Level:** Complete beginner | **Depth:** M — independent mastery

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `02-Number-Systems-and-Digital-Data-Representation/`  
**File:** `04-decimal-and-binary-units-kb-kib-mb-mib-gb-gib.md`

**Previous lesson:** [03 — Bits, Nibbles, Bytes and Machine Words](03-bits-nibbles-bytes-and-machine-words.md). Start this lesson after demonstrating the required width and storage calculations. Use [learning-notes.md](learning-notes.md), especially Sections 4, 5.4 and 6.2, for your own calculations and evidence. All examples below are illustrative or supplied synthetic inputs; none describes a measurement of your machine.

## 1. Introduction — why two systems of units exist

Imagine two engineers discussing the size of a dataset. One says it is 1 GB; another says it is approximately 0.93 GiB. They may be describing exactly the same number of bytes. The numbers differ because the units differ, just as the same distance can be expressed in metres or kilometres.

A byte count is often a large number. Writing 1,000,000,000 bytes repeatedly is inconvenient. A **prefix** is a short label that specifies a multiplication factor. By attaching the prefix giga to byte, we obtain gigabyte, a unit equal to one billion bytes. A different prefix, gibi, specifies a power-of-two factor instead.

Computers represent digital information using bits. Many computational quantities naturally involve powers of two, but human communication, commercial capacity reporting and many transfer rates use powers of ten. These two conventions are both useful. They are not interchangeable.

This lesson teaches a reliable method for converting sizes and rates, comparing capacity requirements, and interpreting system labels without guessing. The key engineering habit is to normalize quantities into an exact common unit before comparing them.

## 2. Learning objectives and scope

After this lesson, you should be able to independently:

- Explain the difference between a bit, a byte, a numerical quantity and its unit.
- Define kilo, mega, giga, kibi, mebi and gibi and write their symbols with the correct capitalization.
- Derive the exact factors from powers of 1000 and 1024 (or powers of ten and two).
- Convert between bytes and each of the six target units, and between the decimal and binary unit families.
- Convert ideal raw bit rates to equivalent byte rates and state the assumptions.
- Compare storage or memory capacities using exact bytes, and distinguish nominal capacity from actual available space.
- Recognize ambiguous labels, use documented factors or actual byte counts, and report unknowns rather than inventing precision.
- Verify calculations through inverse conversion or a second independent method and document the result.

### Depth boundaries

| Depth | Coverage |
|---|---|
| M — master now | Exact unit factors and symbols, powers, conversions, raw rates, capacity comparisons, rounding, ambiguous labels and evidence. |
| I — introductory context | Nominal versus usable storage, memory and tensor size examples, actual throughput versus theoretical rates, billing definitions. |
| D — defer | Filesystem allocation internals, memory addressing, caches, GPU allocation mechanisms, network protocol overhead measurement, benchmarking and provider-specific billing implementation. |

The lowercase strings in the filename are preserved exactly as specified by the curriculum. Within instructional content, use technically precise unit symbols. No coding, administrator access, paid cloud service or network experiment is required.

## 3. Prerequisites and readiness check

Recall the previous lesson: a byte contains eight bits in the modern computing conventions studied here. For raw whole-byte data, multiply bytes by eight to obtain bits; divide bits by eight to obtain bytes. If separately allocating a field that is not a multiple of eight bits, the minimum whole-byte allocation may require rounding up. That allocation rule is different from changing a unit.

You also need multiplication, division, positive integer powers, and basic decimal arithmetic. No knowledge of logarithms, calculus or computer programming is required.

Attempt these questions on paper before checking the answers.

| Question | Your answer |
|---|---|
| What is 10^3? | |
| What is 2^10? (Use successive doubling if necessary.) | |
| What is 1000 × 1000? | |
| What is 1024 × 1024? | |
| How many bits are in 12 bytes? | |
| How many whole bytes contain exactly 72 bits? | |
| What is 1500 ÷ 1000? | |
| If a field is 13 bits wide and stored alone in whole bytes, what is its minimum allocation? | |

**Readiness answers:** 1000; 1024; 1,000,000; 1,048,576; 96 bit; 9 B; 1.5; 2 B (with three positions outside the field). If a calculation is unfamiliar, redo it using smaller operands from lessons 01–03 and the arithmetic refresher in `00-Stage-0-Overview/`. Record the attempt in your learning notes. Do not infer that previous modules are complete merely because their files exist.

## 4. Fundamental terminology and notation

### 4.1 Quantities, values and units

`4 KiB` contains two pieces of information:

- `4`: the numerical value (how many units).
- `KiB`: the unit (which size each unit represents).

A value without its unit is incomplete for an engineering size or rate. Four bytes and four gibibytes are not the same quantity. Conversely, 1 KiB and 1024 B are equal quantities despite the different displayed numbers.

| Term or symbol | Meaning |
|---|---|
| bit | One binary digit or one bit of a stated representation. |
| B | Byte; 8 bit in the conventions used here. |
| Prefix | A defined multiplier attached to a unit name or symbol. |
| SI | International System of Units; its prefixes specify powers of ten. |
| IEC | International Electrotechnical Commission; binary multiples use distinct prefixes such as Ki, Mi and Gi. |
| s | Second. |
| `/s` | Per second, indicating a rate rather than a total amount. |
| `^` | Exponentiation in this document, e.g. `2^10`; not a programming operator. |
| `×`, `÷` | Multiplication and division. |
| `=` | Exact equality under the stated assumptions. |
| `≈` | Approximate equality; rounding or estimation has occurred. |

Use a space between a numerical value and its unit symbol: `12 MB`, not `12MB`, in explanatory writing. Compact labels in tools may omit spaces. The unit symbol itself is not pluralized: `1 B`, `8 B`.

### 4.2 Bits are not bytes

The uppercase `B` denotes byte. In this lesson use `bit` for bit, including `kbit/s` and `Mbit/s`, to avoid visual confusion. Lowercase `b` is commonly used for bit in labels such as Mbps; check the source's convention. A lowercase `k` is the decimal prefix kilo, while uppercase `M` and `G` represent mega and giga. The binary symbols are `Ki`, `Mi` and `Gi`.

```text
8 bit  = 1 B
8 kbit = 1 kB      (both use decimal kilo)
8 Kibit = 1 KiB   (both use binary kibi)
```

These equalities express units, not the actual performance of any device. `MB` is a size; `MB/s` is a rate. `Mbit/s` is a different rate unit from `MB/s`.

## 5. Mathematical foundations — powers and multiplication factors

A power is repeated multiplication. For example, `1000^2 = 1000 × 1000`. Lesson 01 introduced positional weights based on powers. Here we use powers to build unit factors rather than evaluate individual numeral digits.

### 5.1 Decimal multiples

The decimal family grows by a factor of 1000 at each step. Since `1000 = 10^3`:

```text
1000^1 = 10^3 = 1,000
1000^2 = 10^6 = 1,000,000
1000^3 = 10^9 = 1,000,000,000
```

- Kilo (k): one thousand.
- Mega (M): one million.
- Giga (G): one billion.

These factors are exact. The fact that a number represents computer storage does not change the meaning of an SI prefix.

### 5.2 Binary multiples

The binary family grows by a factor of 1024 at each step. Recall `2^8 = 256`, `2^9 = 512`, and `2^10 = 1024`. Because `1024 = 2^10`:

```text
1024^1 = 2^10 = 1,024
1024^2 = 2^20 = 1,048,576
1024^3 = 2^30 = 1,073,741,824
```

To derive the middle factor manually, multiply `1024 × (1000 + 24)`:

`1,024,000 + 24,576 = 1,048,576`.

To derive the third factor, multiply that result by 1024:

`1,048,576 × 1000 + 1,048,576 × 24 = 1,048,576,000 + 25,165,824 = 1,073,741,824`.

The names kibi, mebi and gibi specify these binary factors. They are not SI prefixes, although their names are related to kilo, mega and giga. They remove the ambiguity created when the same decimal prefix was historically used for both families.

## 6. The exact unit table

| Decimal unit | Name | Exact bytes | Binary unit | Name | Exact bytes |
|---|---|---:|---|---|---:|
| 1 kB | kilobyte | 1,000 | 1 KiB | kibibyte | 1,024 |
| 1 MB | megabyte | 1,000,000 | 1 MiB | mebibyte | 1,048,576 |
| 1 GB | gigabyte | 1,000,000,000 | 1 GiB | gibibyte | 1,073,741,824 |

These are the six units you must master. The same prefix factors can be applied to bit as well as byte, provided you retain the base unit and symbol explicitly.

```text
Decimal family
B ---×1000---> kB ---×1000---> MB ---×1000---> GB
        size of one successive unit increases

Binary family
B ---×1024---> KiB ---×1024---> MiB ---×1024---> GiB
        size of one successive unit increases
```

The arrows describe how the **size of one unit** grows; when converting the numerical value of a fixed quantity to a larger unit, divide rather than multiply.

| Exact relationship | Meaning |
|---|---|
| 1 MB = 1000 kB | Decimal family only. |
| 1 GB = 1000 MB | Decimal family only. |
| 1 MiB = 1024 KiB | Binary family only. |
| 1 GiB = 1024 MiB | Binary family only. |

Never use a factor of 1024 to convert MB to kB under the precise decimal convention. Never use 1000 to convert MiB to KiB. A cross-family conversion has neither of those simple adjacent-unit rules in general; convert via bytes.

## 7. General conversion procedure — use bytes as a common unit

Let `x` be a numerical value in a source byte-based unit, `Fs` its exact factor in bytes per source unit, and `Fd` the exact factor in bytes per destination unit. Let `C` be the quantity in bytes and `y` the destination numerical value.

```text
C = x × Fs
y = C ÷ Fd
```

Together: `y = x × Fs ÷ Fd`.

The first step removes the source prefix; the second step applies the destination prefix. This is valid for byte-based units with correctly defined factors. For bit-based sizes or rates, first account for the eight-bit-per-byte relationship as needed.

```text
Original quantity  ---> exact bytes ---> destination quantity
   x source unit       x × Fs B         (x × Fs) / Fd destination unit
```

### 7.1 Unit cancellation

For 4 KiB to kB:

`4 KiB × (1024 B / KiB) × (1 kB / 1000 B)`

The KiB units cancel first; the B units then cancel, leaving kB. This technique is called dimensional consistency: the final unit must match what the question asks. You do not need advanced mathematics to use it. Write the units alongside each multiplication or division.

### 7.2 The engineering workflow

1. Copy the input exactly, including the unit and whether the value is measured, nominal or supplied.
2. Check the symbol and identify its documented factor. If ambiguous, do not silently choose one.
3. Convert to exact bytes using multiplication. If input is a rounded display, this is only the conversion of that displayed value, not an exact measurement of the underlying byte count.
4. Divide by the destination unit factor.
5. Retain the exact fraction if the decimal expansion is not convenient. Round only for final display and mark the approximation.
6. Verify by reversing the conversion or using a second method, such as the adjacent-unit relationship.
7. Compare exact byte counts before rounding when checking capacity limits.

For a larger destination unit, the numerical value should decrease for a positive quantity; for a smaller unit it should increase. This sanity check catches many multiply/divide mistakes.

## 8. Worked examples — exact size conversions

### 8.1 Bytes to decimal and binary units

Convert 1536 B to KiB and kB.

- KiB: `1536 B ÷ (1024 B/KiB) = 1.5 KiB`.
- kB: `1536 B ÷ (1000 B/kB) = 1.536 kB`.
- Verification: `1.5 × 1024 = 1536`; `1.536 × 1000 = 1536`.

Both destination values are exact. No bytes have been added or removed. The displayed numbers differ only because their unit sizes differ.

### 8.2 Binary to decimal: 4 KiB to kB

1. `1 KiB = 1024 B`.
2. `4 KiB = 4 × 1024 B = 4096 B`.
3. `1 kB = 1000 B`.
4. `4096 ÷ 1000 = 4.096 kB`.
5. Check by multiplying `4.096 × 1000 = 4096 B`, then dividing `4096 ÷ 1024 = 4 KiB`.

**Answer:** `4 KiB = 4096 B = 4.096 kB`.

### 8.3 Decimal to binary: 2 MB to MiB

Convert first to bytes: `2 × 1,000,000 = 2,000,000 B`.

Divide by the MiB factor: `2,000,000 / 1,048,576 MiB ≈ 1.90735 MiB`.

The exact fraction is the unrounded result. Check that it is less than 2 MiB, since 1 MiB is larger than 1 MB. Inverse conversion from the exact fraction returns exactly 2,000,000 B. Inverse conversion from the rounded display can differ slightly; that is a rounding effect, not evidence of missing bytes.

### 8.4 Within one family: 16 MiB to B and KiB

`16 × 1,048,576 = 16,777,216 B`.

Since `1 MiB = 1024 KiB`, `16 × 1024 = 16,384 KiB`.

Check: `16,384 × 1024 = 16,777,216 B`.

### 8.5 Decimal family: 3 GB to MB and kB

`3 GB = 3 × 1,000,000,000 B = 3,000,000,000 B`.

- `3,000,000,000 ÷ 1,000,000 = 3000 MB`.
- `3,000,000,000 ÷ 1000 = 3,000,000 kB`.

Independent check: multiply 3 by 1000 once to obtain MB and twice to obtain kB.

### 8.6 Binary family: 0.5 GiB to MiB and B

Half of a GiB is `1,073,741,824 ÷ 2 = 536,870,912 B`.

`536,870,912 ÷ 1,048,576 = 512 MiB`.

Check using the within-family relation: `0.5 × 1024 = 512 MiB`.

### 8.7 A fractional display versus a byte count

`0.1 KiB = 0.1 × 1024 B = 102.4 B` as a mathematical unit conversion. A stored whole-byte file cannot contain exactly 102.4 bytes. The displayed quantity could be rounded, or it could be an idealized estimate. Do not report 102.4 as an observed file length. If an allocation must hold at least that much in whole bytes, the minimum under the stated no-overhead assumption is 103 B. If the display is rounded and the actual byte count is unknown, even that inference about the original file is not justified. Distinguish rounding for presentation from rounding up for a minimum allocation.

## 9. Comparing capacity — why the difference grows

### 9.1 Pairwise comparison

| Pair | Decimal bytes | Binary bytes | Difference in bytes |
|---|---:|---:|---:|
| 1 kB vs 1 KiB | 1,000 | 1,024 | 24 |
| 1 MB vs 1 MiB | 1,000,000 | 1,048,576 | 48,576 |
| 1 GB vs 1 GiB | 1,000,000,000 | 1,073,741,824 | 73,741,824 |

Each binary unit is larger than its corresponding decimal unit. The difference increases because the factor ratio `1024/1000 = 1.024` is applied repeatedly. The exact ratios are `1.024`, `1.048576` and `1.073741824` respectively.

For example, 1 GiB is larger than 1 GB by 73,741,824 B. If you express that difference as a percentage **relative to 1 GB**, divide by the decimal reference quantity and multiply by 100: `(73,741,824 / 1,000,000,000) × 100 ≈ 7.37%`. The percentage relative to 1 GiB is different because the denominator changes. The exact byte comparison is sufficient for this lesson; percentages are optional explanatory context, not a new prerequisite.

### 9.2 Required comparison: 2 GB versus 2 GiB

`2 GB = 2 × 1,000,000,000 = 2,000,000,000 B`.

`2 GiB = 2 × 1,073,741,824 = 2,147,483,648 B`.

Subtract the smaller quantity from the larger: `2,147,483,648 − 2,000,000,000 = 147,483,648 B`.

Thus 2 GiB is larger by exactly 147,483,648 B. Check the difference by doubling the difference for the one-unit pair.

### 9.3 Does exactly 1 GB satisfy a 1 GiB requirement?

Assume both quantities refer to the same resource and the same capacity definition, with no additional overhead or reserved space.

```text
Available:  1,000,000,000 B
Required:   1,073,741,824 B
Shortfall:     73,741,824 B
```

The requirement is not met. If the quantities refer to different resource types (for example disk space versus RAM), converting the units alone does not make them comparable.

### 9.4 Converting 1 GB to GiB

`1 GB = 1,000,000,000 B`.

`1,000,000,000 / 1,073,741,824 GiB ≈ 0.9313 GiB`.

One gigabyte has not become smaller in physical capacity; only its numerical value in a different unit changed. Never compare the two displayed numbers without first understanding the units.

### 9.5 Nominal device capacity: 500 GB

A device advertised with exactly 500 GB nominal capacity represents `500 × 1,000,000,000 = 500,000,000,000 B` under the decimal definition.

Convert: `500,000,000,000 / 1,073,741,824 GiB ≈ 465.66 GiB`.

```text
Same nominal quantity, two unit conventions
500 GB  <---- 500,000,000,000 B ---->  approximately 465.66 GiB
```

This is a unit-conversion example, not a prediction of your disk's usable space. A storage tool may report total logical capacity, partition capacity, free space, available space, or another quantity. Filesystem metadata, reserved capacity, partitions, existing data and device design can affect those figures. Do not infer a hardware fault, data loss or an exact free-space amount from the conversion alone. If a tool labels a binary-derived quantity as GB, verify its convention rather than assuming the label is standardized.

## 10. Rates — from bit/s to byte/s

A size is an amount of data. A rate is an amount transferred or processed per unit of time. `80 Mbit/s` means 80 million bits per second under the decimal prefix convention. It is not 80 MB/s.

If the bit rate and byte rate describe the same raw stream, and one byte is eight bits, the unit relationship is:

`Rate in B/s = rate in bit/s ÷ 8`.

For matching decimal prefixes: `Rate in MB/s = rate in Mbit/s ÷ 8`.

For matching binary prefixes: `Rate in MiB/s = rate in Mibit/s ÷ 8`.

For mixed prefixes, convert to bit/s, then B/s, then divide by the destination factor. This procedure is a unit equivalence, not a measurement of usable throughput.

### 10.1 Required example: 80 Mbit/s

1. Convert: `80 × 1,000,000 = 80,000,000 bit/s`.
2. Divide by eight: `80,000,000 ÷ 8 = 10,000,000 B/s`.
3. Divide by 1,000,000: `10 MB/s`.
4. Verify: `10 × 1,000,000 × 8 = 80,000,000 bit/s`.

**Answer:** 10 MB/s ideal raw-rate equivalent. Actual application throughput can be lower because of protocol overhead, processing, contention, and other limitations. The conversion neither measures nor guarantees application performance.

### 10.2 Required practice example: 24 Mbit/s

`24 × 1,000,000 = 24,000,000 bit/s`.

`24,000,000 ÷ 8 = 3,000,000 B/s = 3 MB/s`.

Check: `3 × 8 = 24`, because both rate prefixes are decimal mega.

### 10.3 Mixed-prefix rate: 64 Mbit/s to MiB/s

`64 Mbit/s = 64,000,000 bit/s = 8,000,000 B/s`.

`8,000,000 / 1,048,576 MiB/s ≈ 7.62939 MiB/s`.

The shortcut `64 ÷ 8 = 8` yields MB/s, not MiB/s. Use the exact factors to distinguish them.

### 10.4 Introductory sizing: ideal transfer duration

When the raw data amount and the sustained byte rate are both known, an idealized duration can be computed as `duration = size in B ÷ rate in B/s`. For example, a hypothetical 30 MB payload at a sustained 10 MB/s payload rate would take `30,000,000 ÷ 10,000,000 = 3 s` to transfer, ignoring setup and other delays. If 10 MB/s is only the equivalent raw line rate rather than a measured or assumed payload rate, the three seconds are an idealized lower bound under that rate limit, not a promised download time. Network behavior and benchmarking belong to later modules.

## 11. Ambiguous labels, evidence and precision

### 11.1 How to handle KB, MB and GB in real tools

`kB` is the precise decimal kilobyte symbol. `KB` is common but is not the correctly capitalized SI-prefixed symbol for kilobyte. In existing tools, an informal `KB` label can refer to either 1000 B or 1024 B (or even another documented convention). Similarly, some historical or platform-specific displays use MB or GB for binary-derived quantities despite the standard decimal meaning.

Do not silently redefine a standard unit because of a historical display. Distinguish **the standard meaning** from **the source's actual documented convention**.

Suppose a fictional inventory entry reads `512 KB` and provides no other information.

| Conditional interpretation | Calculation | Result |
|---|---|---:|
| Source means decimal kilobytes | 512 × 1000 | 512,000 B |
| Source means binary kibibytes | 512 × 1024 | 524,288 B |

Difference: `524,288 − 512,000 = 12,288 B`.

Neither interpretation can be confirmed from the label alone. Report both as conditional possibilities, or record the actual quantity as unknown. Check an exact byte field or the documentation for that specific tool. If the label was rounded, the exact byte count may still not be recoverable without a raw byte count. A standard factor is not proof that a particular application uses it.

### 11.2 Evidence classes

| Class | Example |
|---|---|
| Supplied | A lesson gives a hypothetical 500 GB nominal device. |
| Derived | You calculate about 465.66 GiB from the supplied nominal capacity. |
| Observed | You read a byte count from your own authorized local inventory or file-properties screen and record the exact display. |
| Unknown | The source gives only an ambiguous label and no documentation or raw byte count. |

Expected results in this lesson are not observations. Do not claim to have measured capacity, rate or free space unless you actually did so. If a real observation is unavailable, a supplied example can support the mathematical exercise, but not a claim of live inspection.

### 11.3 Rounding and capacity decisions

Suppose a requirement is exactly 1,000,001 B and a resource provides exactly 1,000,000 B. Both may display as `1.00 MB` to two decimal places. However, the requirement exceeds capacity by one byte. A rounded display is useful for human communication, not for exact admission decisions.

Use exact integer byte counts for comparisons when known. Keep exact fractions or full precision for intermediate calculations; label final approximations. If only a rounded figure is known, acknowledge the uncertainty and obtain a more precise count before certifying a close capacity decision.

## 12. Real-world engineering applications and trade-offs

The formulas are simple, but their correct use affects technical decisions throughout the curriculum.

### 12.1 Data engineering — raw dataset sizing

A hypothetical table contains 1,000,000 fixed-length records of exactly 16 B each, without headers, compression or indexing. The raw representation is `1,000,000 × 16 = 16,000,000 B = 16 MB`. In binary units it is `16,000,000 / 1,048,576 MiB ≈ 15.25879 MiB`. An actual dataset may have metadata, indexes, variable-length fields, compression and additional copies. This calculation provides a raw-size baseline only.

### 12.2 DevOps and backend engineering — capacity budgets

A hypothetical service requires 256 MiB of a specified memory resource. The exact requirement is `256 × 1,048,576 = 268,435,456 B`. A limit of 256 MB is exactly 256,000,000 B and is short by 12,435,456 B. This is a mathematical comparison under identical resource definitions; it does not assert how a particular container platform parses configuration suffixes. Later DevOps lessons will teach those implementation-specific rules.

### 12.3 Machine learning and AI infrastructure — raw element storage

A hypothetical dense tensor contains 1,048,576 elements, each represented in exactly 32 bits. Each element needs `32 ÷ 8 = 4 B`; the raw elements occupy `1,048,576 × 4 = 4,194,304 B = 4 MiB = 4.194304 MB`.

This follows directly from lesson 03. It does not require understanding how a tensor's numerical values are encoded yet. Actual GPU or CPU memory usage can include other tensors, alignment, allocator reservations, runtime state and temporary workspaces. Do not infer that a model or application fits a GPU from raw weight bytes alone. Floating-point representation is taught in lessons 08–09; AI memory and performance engineering come later.

### 12.4 Cost and commercial reporting

If a fictional supplier defines a charge of ₹2 per decimal GB of storage for a given period, exactly 2 GB would cost ₹4 under a simple linear model with no additional charges. The same data could be displayed as approximately 1.86265 GiB. Multiplying that displayed GiB number by a price stated per GB would mix units. Always read the billing definition, period, rounding rule and measured quantity. This is an illustrative example, not a real tariff or cloud pricing estimate.

| Discipline | Why the lesson matters | Boundary |
|---|---|---|
| Software engineering | File lengths, buffer sizes and explicit size contracts. | Language-specific types and allocation later. |
| Data engineering | Raw dataset and pipeline capacity estimates. | Compression and distributed storage later. |
| DevOps / SRE | Resource limits, logs, storage and rate metrics. | Actual runtime measurement and platform configuration later. |
| ML / deep learning | Numerical element sizes and raw tensor storage. | Numerical stability and representation details later. |
| AI infrastructure | Capacity planning and transfer-rate interpretation. | GPU memory layout, networking and cost optimization later. |

**Trade-offs:** Decimal prefixes are familiar for commercial capacity and many rate specifications. Binary prefixes are convenient for power-of-two allocations and precise communication of such quantities. Both can describe the same amount. Converting through bytes adds a calculation but reduces ambiguity and sizing mistakes. Neither unit family by itself improves hardware speed or increases storage.

## 13. Guided practical activity — a capacity comparison sheet

**Purpose:** reproduce exact factors, convert sizes and rates, verify independently and inspect one label without changing your system. Allow a short practice session; repeat as needed rather than rushing.

**Tools:** paper, pencil and ordinary calculator if desired. Use a text editor or your learning-notes record. Optional: an authorized read-only system inventory or a properties screen for a harmless file you own. Do not install tools, alter files or settings, access another person's data, run unknown files, or elevate privileges. Paper-only calculation is sufficient for the numerical lesson.

### Step A — reconstruct the factors

Write the two families from memory. Start at 1 B; multiply the size of a unit successively by 1000 for the decimal family and 1024 for the binary family. Record all six symbols and exact byte factors. Compare with Section 6 after completing your table. If you forget a factor, derive it from the powers rather than guessing.

### Step B — complete the supplied worksheet manually

| Supplied input | Required output | Your exact byte count or rate | Your converted answer | Second check |
|---|---|---|---|---|
| 2 GB and 2 GiB | B, difference, larger quantity | | | |
| 1536 B | KiB | | | |
| 6 MiB | B | | | |
| 24 Mbit/s | ideal MB/s | | | |
| 1 GiB required; 1 GB available | fits? shortfall in B | | | |

For the rate, retain `/s` throughout. For the comparison, write the subtraction before rounding. For 6 MiB, check both `6 × 1,048,576` and `6 × 1024 × 1024`.

**Expected synthetic results — reveal after the attempt:** 2,000,000,000 B versus 2,147,483,648 B, binary quantity larger by 147,483,648 B; 1.5 KiB; 6,291,456 B; ideal 3 MB/s; does not fit, shortfall 73,741,824 B. The worksheet is not complete until you have shown the intermediate steps and independent checks.

### Step C — inspect an existing label safely

1. Locate one unit label from your previous computer inventory in module `01-Computer-Systems-and-Digital-Literacy/`. If no inventory is accessible, use the supplied `512 KB` label in Section 11 instead.
2. Record its exact wording, value, quantity type (capacity, free space, file length, rate or unknown), source and evidence class.
3. If the same authorized interface gives an exact byte count, copy that count separately. Otherwise check the relevant tool's documentation if accessible, without installing software or changing settings.
4. Explain whether the label's convention is clear, ambiguous or undocumented. If two interpretations are possible, calculate both conditionally. If the source may be rounded, do not infer an exact underlying byte count.
5. Record your conclusion, evidence and unresolved limitations. Never treat the supplied example as a live observation.

### Step D — independently verify and record

Use Section 5.4 of `learning-notes.md` and copy the worksheet from Section 6.2. For every calculation record original unit, exact factor, intermediate bytes, output unit and independent check. Write one paragraph in your own words explaining why different displayed numbers can describe the same capacity. If a discrepancy remains unresolved, mark it pending and do not claim mastery.

## 14. Common mistakes and troubleshooting

| Mistake | Why it is wrong | Correction |
|---|---|---|
| Writing 1 MB = 1024 kB | Mixes binary multiplication with decimal names. | 1 MB = 1000 kB; 1 MiB = 1024 KiB. |
| Treating MB and Mb as the same | Confuses bytes and bits. | Declare `MB` versus `Mbit`; factor of eight for matching prefixes. |
| Multiplying when converting B to KiB | A larger unit requires fewer units for the same positive quantity. | Divide by 1024. |
| Using 1024 for every cross-family conversion | Cross-family ratios depend on both exact factors. | Convert through bytes. |
| Rounding intermediate sizes | Can change a close capacity decision. | Compare exact bytes; round only for presentation. |
| Reporting 500 GB as lost capacity because it displays near 465.66 GiB | Same nominal byte count, different unit. | Separate nominal capacity, units and actual available storage. |
| Calling an ambiguous KB label definitely binary | Source convention is unverified. | Inspect documentation/raw byte count or report unknown. |
| Treating 80 Mbit/s as 80 MB/s | Ignores eight bits per byte. | Ideal raw equivalent is 10 MB/s. |
| Treating ideal byte rate as measured throughput | Unit conversion is not a benchmark. | Label the ideal assumption and measure later if required. |
| Treating raw tensor bytes as total GPU memory need | Runtime and other allocations are omitted. | State raw-only scope and reserve detailed sizing for later. |

When a result seems wrong, check source and destination symbols, factors, bit versus byte, multiplication direction, intermediate arithmetic, rounding and resource definitions in that order. Do not adjust an answer simply to match an expected display; explain the discrepancy and solve a fresh case after correction.

## 15. Independent practice exercises

Attempt all questions before opening the answer key. Show unit factors, intermediate values and verification. Use the exact-factor table if needed during formative practice; aim to reproduce it independently for mastery.

| ID | Question |
|---|---|
| I01 | Derive `1000^2` and `1024^2`; name the corresponding byte units. |
| I02 | Convert 9 kB to B. |
| I03 | Convert 9 KiB to B. |
| I04 | Convert 2500 B to kB. |
| I05 | Convert 2560 B to KiB. |
| I06 | Convert 7 MB to B and kB. |
| I07 | Convert 7 MiB to B and KiB. |
| I08 | Convert 8 KiB to kB via B. |
| I09 | Convert 5 GB to MB and B. |
| I10 | Convert 0.25 GiB to MiB and B. |
| I11 | Compare 100 MB with 100 MiB, using exact B and their difference. |
| I12 | Convert 1 MiB to MB. |
| I13 | Convert 1 GB to GiB; show an exact fraction and round to four decimal places. |
| I14 | Convert an ideal raw 120 Mbit/s to MB/s. |
| I15 | Convert 6 MB/s to Mbit/s (equivalent rate, not a measurement). |
| I16 | Convert an ideal raw 16 Mbit/s to MiB/s; round to five decimal places. |
| I17 | Exactly 10,000,000 B available; 10 MiB required. Does the requirement fit? State shortfall. |
| I18 | A label reads `64 KB` with no documentation. State both common conditional interpretations and what remains unknown. |
| I19 | A hypothetical uncompressed data sheet has 3072 records of 24 B each. Compute its raw B, kB and KiB. |
| I20 | At an assumed sustained payload rate of 4 MB/s, compute the ideal duration for a 12 MB payload; explain why raw network rate alone does not guarantee that duration. |
| I21 | Explain why an exact raw whole-byte file size cannot be 102.4 B and distinguish conversion from allocation. |
| I22 | Explain why nominal storage and currently available storage cannot be equated merely by changing the unit. |

<details>
<summary>Independent practice answer key — open after your attempt</summary>

| ID | Expected answer and check |
|---|---|
| I01 | 1,000,000 B = 1 MB; 1,048,576 B = 1 MiB. Check via multiplication. |
| I02 | 9 × 1000 = 9000 B; divide by 1000 to recover 9 kB. |
| I03 | 9 × 1024 = 9216 B; divide by 1024. |
| I04 | 2500 ÷ 1000 = 2.5 kB; multiply by 1000. |
| I05 | 2560 ÷ 1024 = 2.5 KiB; multiply by 1024. |
| I06 | 7,000,000 B = 7000 kB; check via 7 × 1000 kB. |
| I07 | 7,340,032 B = 7168 KiB; multiply 7168 by 1024. |
| I08 | 8192 B = 8.192 kB; multiply by 1000 then divide by 1024. |
| I09 | 5000 MB = 5,000,000,000 B; verify using 5000 × 1,000,000. |
| I10 | 256 MiB = 268,435,456 B; check via one quarter of the GiB factor. |
| I11 | 100,000,000 B versus 104,857,600 B; MiB quantity larger by 4,857,600 B. |
| I12 | 1,048,576 B = 1.048576 MB; inverse × 1,000,000. |
| I13 | 1,000,000,000 / 1,073,741,824 GiB ≈ 0.9313 GiB; use exact fraction for inverse. |
| I14 | 120,000,000 bit/s ÷ 8 = 15,000,000 B/s = 15 MB/s ideal. |
| I15 | 6,000,000 B/s × 8 = 48,000,000 bit/s = 48 Mbit/s. |
| I16 | 16,000,000 bit/s ÷ 8 = 2,000,000 B/s; divide by 1,048,576 ≈ 1.90735 MiB/s ideal. |
| I17 | 10 MiB = 10,485,760 B; does not fit; shortfall 485,760 B. |
| I18 | If decimal: 64,000 B; if binary: 65,536 B. Actual convention and exact quantity unknown without documentation/byte count; display may be rounded. |
| I19 | 3072 × 24 = 73,728 B = 73.728 kB = 72 KiB; raw only; check 72 × 1024. |
| I20 | 12,000,000 ÷ 4,000,000 = 3 s under stated sustained payload rate; raw rate does not establish actual payload throughput. |
| I21 | A mathematical conversion can produce 102.4 B, but a raw file length counts whole bytes; minimum whole-byte capacity for at least 102.4 B under the assumption is 103 B. Rounded displays do not prove exact file size. |
| I22 | Unit conversion preserves amount; partitions, reserved space, existing data and metadata may change the amount actually available. |

</details>

## 16. Fresh mastery assessment and remediation

This is the lesson-specific completion gate. Work independently on paper without the key or calculator for the initial attempt. Use a second method afterward; a calculator may supplement but not replace manual reasoning. These assessment inputs are separate from the worked and formative examples. If you have already seen the key, use unseen variations before claiming independent mastery.

### 16.1 Symbol and conceptual check

Without looking at the table, write the six complete unit names, exact symbols and factors in bytes. Explain why byte uses `B`, why the binary prefixes contain `i`, and why converting units changes the displayed number rather than the data itself. Explain the difference between a raw rate and observed application throughput. Explain why a nominal disk size does not specify available space.

### 16.2 Six fresh conversion problems

| ID | Required task |
|---|---|
| M1 | Convert 12 KiB to B and kB; show inverse conversion. |
| M2 | Convert 2.5 MB to B and kB; verify via the within-family relationship. |
| M3 | Convert 11 MiB to B and KiB; verify using the alternative multiplication path. |
| M4 | Convert 3584 B to KiB and kB; state which numerical value is larger and why. |
| M5 | Compare exactly 3 GB available with exactly 3 GiB required. Convert both to bytes, decide whether the capacity meets the requirement and calculate the shortfall. |
| M6 | Convert an ideal raw 96 Mbit/s to MB/s and MiB/s. Keep the exact fraction for MiB/s and round the final display to five decimal places. Explain why neither value is measured payload throughput. |

### 16.3 Fresh ambiguous-label case

A fictional inventory lists `768 KB`, with no documented convention and no raw byte count. Calculate the two common conditional meanings. Explain why neither is confirmed, how you would resolve the ambiguity, and why even a confirmed unit may not recover exact bytes from a rounded display. Record the evidence class as supplied and the actual underlying quantity as unknown. Do not change settings or obtain privileged access.

<details>
<summary>Mastery answer key — open only after submitting or saving your independent attempt</summary>

- Symbol check: use the six exact rows from Section 6; explain bit/byte and prefix distinctions, nominal versus available, and rate assumptions in your own words.
- M1: `12 × 1024 = 12,288 B = 12.288 kB`; inverse `12.288 × 1000 ÷ 1024 = 12 KiB`.
- M2: `2.5 × 1,000,000 = 2,500,000 B = 2500 kB`; alternative `2.5 × 1000 kB`.
- M3: `11 × 1,048,576 = 11,534,336 B = 11,264 KiB`; check `11,264 × 1024`.
- M4: `3584 ÷ 1024 = 3.5 KiB`; `3584 ÷ 1000 = 3.584 kB`. The kB numerical value is larger because its unit is smaller; both denote the same quantity.
- M5: 3,000,000,000 B available; 3,221,225,472 B required. Does not fit; shortfall 221,225,472 B. Check by tripling the one-unit difference.
- M6: `96,000,000 bit/s ÷ 8 = 12,000,000 B/s = 12 MB/s`; exact `12,000,000 / 1,048,576 MiB/s ≈ 11.44409 MiB/s`. Neither is measured throughput; both are equivalent expressions of the stated ideal raw rate.
- Ambiguous case: if decimal, `768 × 1000 = 768,000 B`; if binary, `768 × 1024 = 786,432 B`. Difference 18,432 B. Source convention is unknown; confirm with documentation and actual byte count if available. Rounded labels cannot necessarily establish exact lengths.

</details>

### 16.4 Completion criteria

| Competency | Required evidence for independent score 2 | Initial status |
|---|---|---|
| Exact symbols and factors | All six names/symbols/factors correct; distinguish bit and byte. | Not assessed |
| Six fresh conversions | M1–M6 correct with intermediate steps, units and independent checks; no unresolved errors. | Not assessed |
| Capacity comparison | Exact byte comparison, correct fit decision, no unsupported usable-space claim. | Not assessed |
| Rate interpretation | Correct bit-to-byte calculation and ideal/observed distinction. | Not assessed |
| Ambiguous-label reasoning | Both conditional values, correct unknown status and resolution method. | Not assessed |
| Engineering evidence | Learning-notes entry, calculation trace, boundary or misconception, verification and correction trail. | Not assessed |

Use the inherited 0/1/2 scale: 0 = absent or incorrect demonstration; 1 = partial or guided; 2 = independent, correct, explained and supported by reproducible evidence. Unattempted work is not assessed. All applicable lesson requirements must reach 2; safety and evidence-integrity vetoes must pass separately. A numerical score cannot override either veto. No assessment result is prefilled.

### 16.5 Remediation process

If you miss a factor, reconstruct it from powers. If you mix bit and byte, rewrite the conversion with units cancelling. If you miscompare quantities, convert both to exact bytes and compare again. If you overclaim a label or observed result, revise the evidence classification and record what is actually known. Then solve a **fresh** case with different operands, not merely the original question again. For example, a reviewer can change M1 to another whole number of KiB or M5 to a different positive equal count of GB and GiB. If studying alone, select new inputs before looking up answers and verify by two methods; label the assessment self-assessed. Record every error, correction and retest in the learning-notes error log. Retain any unresolved criterion as pending.

## 17. Summary and next-lesson handoff

- The standard decimal factors are `1000`, `1,000,000`, `1,000,000,000` B for kB, MB and GB.
- The binary factors are `1024`, `1,048,576`, `1,073,741,824` B for KiB, MiB and GiB.
- Convert through exact bytes and keep the original quantity, unit and assumptions explicit.
- Divide a raw bit rate by eight for the corresponding byte rate; only use a prefix shortcut if both sides have the same factor.
- Compare capacities in exact bytes before rounding. Nominal capacity is not necessarily usable space. Ideal rates are not measured application throughput.
- Ambiguous labels require evidence, not assumptions. Use conditional calculations or report unknowns.

Before progressing, complete your entry in `learning-notes.md`, demonstrate the symbol check, all six fresh conversion competencies and the ambiguous-label case, and resolve errors with fresh retests. The completion of the instructional file itself does not imply your mastery of the lesson.

**Next lesson:** `05-unsigned-integers-and-representable-ranges.md`. You will use the powers and bit-width reasoning from lessons 01–03 to determine how many nonnegative integers a fixed-width binary representation can hold, derive minimum and maximum values, and detect out-of-range inputs. Signed representations, binary arithmetic, floating-point formats and advanced capacity engineering remain in their designated later lessons.
