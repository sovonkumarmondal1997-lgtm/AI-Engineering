# 02 — Time Units, Clock Frequency and Data Rate Calculations

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `17-System-Performance-Measurement-and-Troubleshooting/`  
**Lesson:** `02-time-units-clock-frequency-and-data-rate-calculations.md`

## 1. Learning objectives and prerequisite readiness

Suppose a monitoring dashboard reports that an application took 750 ms to transfer 15 MB. Another dashboard displays a network capacity of 100 Mb/s. A CPU specification says 2.5 GHz. These numbers describe different physical or engineering quantities. You cannot compare them correctly until you understand their units, measurement boundaries and assumptions.

Lesson 01 introduced latency, throughput, capacity and utilization. This lesson supplies the numerical language needed to calculate and interpret those quantities consistently. Later lessons use the same techniques to reason about CPU time, memory, disk and network performance, accelerator computation and benchmarking.

By the end, you should be able to:

- Convert seconds, milliseconds, microseconds and nanoseconds in both directions.
- Explain frequency, clock cycles and clock period, and calculate each under explicit assumptions.
- Distinguish clock cycles, completed instructions and useful application work; calculate simple CPI and IPC examples.
- Differentiate elapsed time, CPU time, wall-clock timestamps and monotonic elapsed-time measurements.
- Explain timer resolution, precision and accuracy, including sampling and measurement limitations.
- Distinguish bits from bytes and decimal from binary data-size prefixes.
- Calculate transfer rates, data volumes and transfer durations using consistent units.
- Calculate average rates from cumulative counters and detect invalid comparisons.
- Use dimensional analysis and magnitude checks to validate calculations.
- Explain the practical consequences of unit errors in systems, data engineering and AI infrastructure.

### 1.1 Prerequisites

Revisit the relevant material in Modules 02 (number systems and data representation), 04 (CPU instruction execution), 05 (memory hierarchy), 06 (storage), 13 (networking) and 16 (GPU and AI accelerator architecture). Review Lesson 01's definitions of latency and throughput. Only elementary arithmetic and powers of ten are required; you do not need programming, calculus or advanced statistics.

Before starting, answer these questions:

1. What is a byte, and how many bits does it contain?
2. What does an instruction tell a processor to do?
3. What is the difference between a data size and a data transfer rate?
4. Calculate 10 × 10 × 10 and 2 × 2 × 2.
5. If 12 items complete in 3 seconds, what is their average throughput?

**Readiness answers:** A byte contains 8 bits; a machine instruction specifies an operation in a processor's instruction set; a data size is an amount, while a rate is an amount per unit time; the products are 1,000 and 8; throughput is 4 items/s. Revisit only the relevant prerequisite if an answer is unclear.

### 1.2 How to study and evidence boundaries

Read the definitions, draw the unit ladders, reproduce each worked calculation with units, then attempt the independent exercises. Estimate the approximate answer before using a calculator and reverse the conversion afterwards.

All supplied numerical scenarios and telemetry in this lesson are **SUPPLIED-SYNTHETIC**. Derived numbers are **CALCULATED**; ideal CPU and link-rate models are theoretical, and predictions based on assumed sustained rates are **ESTIMATED**. They are not measurements or specifications of your device. Exact unit identities are mathematical definitions, not measured results.

The core lesson requires only paper, a calculator or an existing private text editor. No administrator access, software installation, hardware purchase, network transfer, stress test, clock-frequency change, system configuration change or paid cloud resource is required. Follow the module README's safety and evidence contract. If an optional ordinary stopwatch is unavailable, use the supplied example. Never represent supplied data as personal measurement.

## 2. Quantities, units and dimensional reasoning

### 2.1 What a measurement represents

A quantity has a numerical value and a unit. For example, `750 ms` is a duration; `15 MB` is a data amount; `20 MB/s` is a rate. The numerical value changes when you express a quantity in a different unit, but the represented quantity remains the same.

| Quantity | Example | Question answered |
|---|---|---|
| Duration | 750 ms | How long did the operation take? |
| Frequency | 2.5 GHz | How many cycles occur per second? |
| Data amount | 15 MB | How much data is involved? |
| Data rate | 20 MB/s | How much data crosses a defined boundary per second? |
| Instruction count | 2,500,000 instructions | How many instructions were counted? |
| CPU time | 2 CPU-seconds | How much scheduled CPU execution time accumulated? |

Do not confuse a quantity with its unit or with a different quantity sharing a similar-looking symbol. `MB` is an amount; `MB/s` is an amount divided by time. A frequency is a rate of cycles, not a rate of bytes or requests.

### 2.2 Powers of ten and powers of two

A power is repeated multiplication. For the values used here:

| Expression | Calculation | Result |
|---|---|---:|
| 10^3 | 10 × 10 × 10 | 1,000 |
| 10^6 | 1,000 × 1,000 | 1,000,000 |
| 10^9 | 1,000 × 1,000,000 | 1,000,000,000 |
| 10^-3 | 1 / 1,000 | 0.001 |
| 10^-6 | 1 / 1,000,000 | 0.000001 |
| 10^-9 | 1 / 1,000,000,000 | 0.000000001 |
| 2^10 | 2 multiplied by itself ten times | 1,024 |
| 2^20 | 1,024 × 1,024 | 1,048,576 |
| 2^30 | 1,024 × 1,048,576 | 1,073,741,824 |

In Indian numbering, one million is ten lakh and one billion is one hundred crore. The powers are unchanged by comma-grouping conventions.

### 2.3 The unit-cancellation method

Dimensional analysis means checking whether units combine to produce the quantity you intend to calculate. A conversion factor represents the same quantity in two units, so its ratio is one.

Example: convert 2.5 seconds into milliseconds.

```text
2.5 s × (1,000 ms / 1 s)
= 2,500 ms
```

The seconds cancel. The remaining unit is milliseconds. Reverse the calculation: 2,500 ms × (1 s / 1,000 ms) = 2.5 s.

For a rate, a factor in the denominator changes the numerical result differently from one in the numerator. Instead of memorizing many special rules, convert the numerator and denominator explicitly. A correct unit does not prove an equation is conceptually valid, but an incorrect unit is a strong warning.

## 3. Time units and elapsed durations

### 3.1 The time-unit ladder

The second (s) is the SI base unit of time. Prefixes express fractions of a second without long decimal strings.

| Unit | Symbol | Exact seconds | Equivalent units |
|---|---|---:|---|
| second | s | 1 | 1,000 ms |
| millisecond | ms | 0.001 | 1,000 μs |
| microsecond | μs | 0.000001 | 1,000 ns |
| nanosecond | ns | 0.000000001 | 1 ns |

`us` may appear as an ASCII substitute for `μs` in software output; check the tool's definition. The standard micro prefix is μ (mu). Do not confuse `ms` with `Ms`: lowercase m denotes milli, uppercase M denotes mega.

```text
                multiply numerical value by 1,000 at each step
seconds (s)  ----------> ms ----------> μs ----------> ns
             <----------    <----------    <----------
                  divide numerical value by 1,000 at each step
```

The smaller the unit, the larger the number required to express the same duration. One second contains one billion nanoseconds; one millisecond contains one million nanoseconds.

### 3.2 Worked calculations

**Example A — 750 ms to seconds.** Purpose: convert latency to the denominator used in a per-second rate.

```text
750 ms × (1 s / 1,000 ms) = 0.75 s
```

Check: 750 ms is smaller than 1,000 ms, so it must be less than one second. Reverse: 0.75 × 1,000 = 750 ms.

**Example B — 3,200 μs to milliseconds and seconds.**

```text
3,200 μs ÷ 1,000 = 3.2 ms
3.2 ms ÷ 1,000 = 0.0032 s
```

The second conversion is needed if calculating a per-second quantity. Avoid rounding to zero because the duration is small.

**Example C — 0.000004 s to microseconds.**

```text
0.000004 s × 1,000,000 μs/s = 4 μs
```

The duration is also 4,000 ns.

**Example D — add sequential stages using common units.** A supplied request has three nonoverlapping stages: 8 ms, 2,500 μs and 500,000 ns.

```text
2,500 μs = 2.5 ms
500,000 ns = 0.5 ms
Total = 8 + 2.5 + 0.5 = 11 ms
```

This sum applies because the stages are assumed sequential and cover the specified interval. If stages overlap, do not simply sum their durations to obtain end-to-end latency.

### 3.3 Where these units appear

An application might report inference request latency in milliseconds, a small software operation in microseconds, or a processor clock period in nanoseconds. These examples indicate convenient scales, not universal performance ranges. The correct unit depends on the actual operation and its measured duration. A value expressed in nanoseconds is not inherently more accurate than the same value expressed in milliseconds.

## 4. Clock frequency, cycles and clock period

### 4.1 What a clock does inside a processor

A clock signal provides timing events that coordinate state changes in synchronous circuitry. Conceptually, logic produces intermediate values and clocked registers capture appropriate values at designated edges. Instructions pass through execution machinery that may perform several overlapping operations. Different parts of a processor or system can operate in different clock domains.

```text
Clock signal (idealized)
       ____      ____      ____
 _____|    |____|    |____|    |____
      ^         ^         ^
      |<-- T -->|
  successive rising edges, one period apart

Clocked processing (conceptual)
  state/registers --> logic and execution --> next state/registers
         ^                                          ^
         +-------------- timing signal -------------+
```

The drawing does not imply every circuit captures at the same edge, nor that every instruction completes at one edge. Actual CPU organization includes pipelines, multiple execution units, caches and other components introduced in Module 04.

Frequency is how many cycles occur per unit time; the hertz (Hz) denotes one cycle per second for a periodic signal. Clock period is the duration of one cycle. If the frequency is fixed, a higher frequency implies a shorter period.

| Frequency | Exact cycles/s |
|---|---:|
| 1 Hz | 1 |
| 1 kHz | 1,000 |
| 1 MHz | 1,000,000 |
| 1 GHz | 1,000,000,000 |
| 2.5 GHz | 2,500,000,000 |

The prefixes are decimal. GHz does not measure instructions, bytes, FLOPs or application requests.

### 4.2 Mathematical relationship between frequency and period

For a constant-frequency idealization:

$$f = \frac{1}{T}, \qquad T = \frac{1}{f}$$

Here `f` is frequency in Hz (cycles/s) and `T` is the period in seconds per cycle. Use consistent units before calculating. For positive `f`, the inverse relation applies; the formula is not a way to characterize a stopped clock by dividing by zero.

**Worked example — 2.5 GHz clock.**

1. Convert frequency: 2.5 GHz = 2.5 × 10^9 cycles/s.
2. Divide one cycle by frequency: T = 1 / 2,500,000,000 s = 0.0000000004 s.
3. Convert to nanoseconds: 0.0000000004 × 1,000,000,000 = 0.4 ns.
4. Reverse check: 1 / (0.4 × 10^-9 s) = 2.5 × 10^9 Hz.

Interpretation: in this idealization, consecutive cycles begin 0.4 ns apart. This does not mean every instruction takes 0.4 ns or every request finishes in that duration.

| Assumed fixed frequency | Ideal period |
|---|---:|
| 1 GHz | 1 ns |
| 2 GHz | 0.5 ns |
| 2.5 GHz | 0.4 ns |
| 4 GHz | 0.25 ns |

**Useful shortcut:** when f is expressed numerically in GHz, T in ns = 1 / f in GHz. This works because the powers of one billion cancel. The shortcut is not valid with arbitrary units.

### 4.3 Calculate cycles and execution duration

For a single fixed-frequency clock domain over a continuously counted interval:

$$N_c = f t, \qquad t = \frac{N_c}{f}$$

`N_c` = counted cycles, `f` = cycles/s, `t` = seconds. The units cycles divided by cycles/s give seconds.

**Worked example — 5 million cycles at 2.5 GHz.**

```text
N_c = 5,000,000 cycles
f   = 2,500,000,000 cycles/s
 t  = 5,000,000 / 2,500,000,000 s
    = 0.002 s = 2 ms
```

Reverse check: 2.5 × 10^9 × 0.002 = 5 × 10^6 cycles. This is an ideal counted-interval duration. It need not equal application response time if the task was descheduled, waiting, or the measured cycles exclude parts of the interval.

### 4.4 Frequency can change

Real CPUs often change operating frequency with workload, thermal conditions, power limits and platform policies. An advertised base or boost frequency is not a guarantee of a fixed frequency during an entire task. Monitoring displays can also report requested, instantaneous, averaged or effective frequencies with different meanings.

For a simplified two-interval example, assume a single clock runs at 2 GHz for 1 ms and 3 GHz for 1 ms, with no gaps:

```text
Interval 1: 2,000,000,000 × 0.001 = 2,000,000 cycles
Interval 2: 3,000,000,000 × 0.001 = 3,000,000 cycles
Total:      5,000,000 cycles in 2 ms
Average:    5,000,000 / 0.002 = 2.5 GHz
```

If interval lengths differ, weight each frequency by its duration rather than taking their simple arithmetic mean. Do not sum frequencies of separate cores to claim a single faster clock. Do not infer actual task cycle counts from an advertised frequency. Never change power, voltage, firmware or clock settings for this lesson.

## 5. Clock cycles, instructions and useful work

### 5.1 Why one cycle is not one instruction

An instruction specifies a machine-level operation, such as arithmetic, loading a value or branching. Some instructions involve several execution stages; modern processors can overlap stages or complete several instructions per cycle. Delays can arise from dependencies, branch behavior, cache misses or memory access. Some instructions perform more useful work than others (for example, vector operations can operate on several data elements).

```text
Application work
    |
    v
Machine instructions --> execution units / pipeline
                              |             ^
                              v             |
                        cache and memory ---+
                              |
                              v
                       correct results

Clock cycles coordinate the execution machinery.
They are not a direct count of the correct results.
```

### 5.2 Cycles per instruction (CPI) and instructions per cycle (IPC)

For the same scope and accounting convention, let `C` be counted processor cycles and `I` be completed (retired) instructions. With positive denominators:

$$\mathrm{CPI} = \frac{C}{I}, \qquad \mathrm{IPC} = \frac{I}{C}$$

CPI describes average cycles per counted instruction, not the latency of each individual instruction. IPC describes the average number of counted instructions per cycle. They are reciprocals for the same nonzero totals. A CPI below 1 is possible; it does not mean an instruction literally executes in a fraction of a cycle from start to finish.

**Worked example — infer instructions under given assumptions.** Assume 5 million counted cycles and an average CPI of 2 cycles/instruction for a consistent single execution scope.

```text
I = C / CPI
  = 5,000,000 cycles / (2 cycles/instruction)
  = 2,500,000 instructions
IPC = 2,500,000 / 5,000,000 = 0.5 instructions/cycle
```

At a constant 2.5 GHz the ideal elapsed counted interval is 2 ms. The implied instruction rate is 2,500,000 / 0.002 = 1.25 billion instructions/s. This rate is inferred from assumptions, not observed hardware throughput.

### 5.3 The simplified CPU execution-time equation

Combining `C = I × CPI` with `t = C/f` gives:

$$t = \frac{I \times \mathrm{CPI}}{f}$$

For an explicitly matched instruction count, cycle definition and fixed clock, the relationship estimates the corresponding CPU execution duration. It is not a general wall-clock application model; waits outside counted execution, frequency changes, operating-system scheduling and multiple processors require more context.

**Comparison:** two fictional implementations retire 6 million instructions for the same correct result, without other delays.

| Input or derived quantity | A | B |
|---|---:|---:|
| Instruction count | 6,000,000 | 6,000,000 |
| Average CPI | 2 | 1 |
| Assumed clock | 3 GHz | 2 GHz |
| Counted cycles | 12,000,000 | 6,000,000 |
| Ideal duration | 4 ms | 3 ms |

A: 12 million / 3 billion = 0.004 s. B: 6 million / 2 billion = 0.003 s. Under these assumptions B finishes earlier even though its frequency is lower. The comparison says nothing about actual processors, power use or a different program. A low CPI alone also does not guarantee faster useful work: instruction count, type, output correctness and elapsed time matter.

## 6. Elapsed time, CPU time and timing reliability

### 6.1 Different clocks answer different questions

Elapsed time is the duration between two chosen events, including waiting within those boundaries. CPU time accumulates time attributed to executing a process or thread on a CPU, typically including user and kernel execution on its behalf according to the operating system's accounting. It generally excludes time spent waiting without executing. Wall-clock timestamps indicate calendar time and are useful for correlating logs; the system clock may be adjusted. Use a suitable monotonic clock for elapsed intervals rather than blindly subtracting adjustable calendar timestamps.

```text
One illustrative thread; total elapsed duration = 10 s
Time 0     3       7       10 s
     | CPU | WAIT  | CPU   |
       3 s    4 s     3 s
CPU time = 6 s; elapsed = 10 s
```

Waiting can include I/O, scheduling delay or other dependencies. This diagram is a supplied scheduling example, not a description of a real process. The exact cause of non-CPU time cannot be derived from the two totals alone.

### 6.2 CPU time can exceed elapsed time

Two fictional worker threads execute simultaneously on different logical CPUs for a 3 s interval. Each accumulates 3 CPU-seconds, so total CPU time is 6 CPU-seconds and elapsed time is 3 s.

```text
Worker A  |====== 3 s ======|
Worker B  |====== 3 s ======|
Wall time 0                  3 s
```

Aggregate CPU-equivalents used on average = 6 CPU-seconds / 3 s = 2. This does not mean the machine had six seconds of wall time, nor that the program was necessarily twice as fast. Logical CPU slots do not necessarily provide identical physical compute capacity. Lesson 04 develops normalization, load and entitlement in greater depth.

### 6.3 Wall-clock versus monotonic elapsed timing

| Time source | Appropriate use | Limitation |
|---|---|---|
| Calendar/wall-clock timestamp | Log chronology and event timestamps | May be adjusted; clocks on different machines may disagree |
| Monotonic elapsed timer | Duration between start and finish in the same clock domain | Reference origin is not necessarily a date; suspension behavior and resolution depend on implementation |
| Process/thread CPU timer | CPU execution accumulated in the specified scope | Does not represent end-to-end waiting time |
| Processor cycle counter | Architecture/tool-specific cycle measurement | May count reference or actual cycles, and may exclude particular states; verify semantics |

A monotonic clock does not run backward under ordinary clock corrections, but it need not be perfectly accurate and may treat system sleep differently on different platforms. It is not a substitute for a timestamp with timezone when documenting an event. Record scope, tool, time source, unit and interval; never subtract arbitrary timestamps from unrelated clock domains.

For future programming study, elapsed timers such as Python's `time.perf_counter()` and process CPU timers such as `time.process_time()` answer different questions. Windows also exposes a high-resolution interval counter. These are examples of interfaces, not instructions to install or run software. Linux CPU accounting exposes cumulative time categories through operating-system interfaces; their units and scope are tool-specific, and I/O wait is not a direct timer of each waiting task.

### 6.4 Resolution, precision and accuracy

- **Resolution:** the smallest increment a measurement system can distinguish or represent under the stated conditions. A displayed decimal place is not proof of effective resolution.
- **Precision:** how closely repeated measurements agree under specified conditions. Repeated measurements can be tightly grouped and still systematically wrong.
- **Accuracy:** how close a measurement is to the value being measured (evaluated against an appropriate reference when available). It is not established merely by printing more digits.

For a fictional stable reference interval of exactly 10 ms, compare two instruments:

| Supplied readings (ms) | Interpretation |
|---|---|
| 11.0, 11.0, 11.0 | Closely grouped, but biased relative to the 10 ms reference |
| 9.9, 10.0, 10.1 | Some variation; individual readings and average are close to the reference |

The data are illustrations, not a calibration result. If a stopwatch reports in 0.01 s increments, that is 10 ms of display granularity. It cannot reliably distinguish a 2 ms difference merely because a user can convert its readings into nanoseconds. Human reaction time, timer overhead, scheduling and the chosen start/finish boundaries can dominate very short observations.

### 6.5 Sampling interval and measurement window

A 5 s average rate describes work over that window; it does not tell you precisely what happened at every millisecond. A monitoring tool sampling once per second can miss short bursts between samples. Increasing sampling frequency can provide more detail but adds overhead and still has limitations. Record the actual interval rather than assuming the configured interval is exact. Lesson 11 covers benchmark repeatability and warmup more fully.

## 7. Bits, bytes, decimal and binary prefixes

### 7.1 Bits and bytes

A bit represents a binary digit (0 or 1). A byte is a group of 8 bits. A byte can represent 256 distinct bit patterns; the interpretation depends on the data format.

```text
One byte:  0 1 0 0 0 0 0 1
           |-------------|
                 8 bits
```

Use `bit` or a documented lowercase `b` for bits, and uppercase `B` for bytes. Common notation uses Mb/s for megabits per second and MB/s for megabytes per second. A factor of eight separates these when both use the same decimal prefix. Some interfaces use different abbreviations; consult the metric definition instead of guessing.

### 7.2 Decimal and binary units

SI decimal prefixes are powers of ten. Binary prefixes are powers of two. Their symbols are distinct.

| Decimal | Exact bytes | Binary | Exact bytes |
|---|---:|---|---:|
| 1 kB | 1,000 | 1 KiB | 1,024 |
| 1 MB | 1,000,000 | 1 MiB | 1,048,576 |
| 1 GB | 1,000,000,000 | 1 GiB | 1,073,741,824 |
| 1 TB | 1,000,000,000,000 | 1 TiB | 1,099,511,627,776 |

The decimal prefix kilo uses lowercase k. `KB` is encountered in tools and products but can be ambiguous; do not silently assign it a meaning when documentation is missing. Binary symbols Ki, Mi, Gi and Ti denote the powers 2^10, 2^20, 2^30 and 2^40 respectively. Binary units are not inherently more accurate: both systems are exact when used as defined.

```text
Decimal: B --×1000--> kB --×1000--> MB --×1000--> GB
Binary:  B --×1024--> KiB--×1024--> MiB--×1024--> GiB
```

The arrows in this diagram describe the size of one larger unit relative to one smaller unit. When converting a fixed quantity's numerical value from B to kB, divide by 1,000; to KiB, divide by 1,024.

### 7.3 Worked data-size conversions

**A — 4 GiB to bytes and decimal GB.**

```text
4 × 1,073,741,824 B = 4,294,967,296 B
4,294,967,296 / 1,000,000,000 = 4.294967296 GB
```

This is 294,967,296 B more than 4 GB. It is not an indication of storage loss; the units describe different quantities.

**B — 64 MiB to bytes.**

```text
64 × 1,048,576 B = 67,108,864 B
```

Reverse check: 67,108,864 / 1,048,576 = 64 MiB.

**C — 1 MB to MiB.**

```text
1 MB = 1,000,000 B
1,000,000 / 1,048,576 ≈ 0.953674 MiB
```

A MiB is larger than an MB, so a fixed amount has a smaller numerical value in MiB.

**D — convert bits to bytes.**

```text
80,000,000 bit × (1 B / 8 bit) = 10,000,000 B = 10 MB
```

No transfer time is specified. This is a data-size calculation, not a transfer rate.

### 7.4 Engineering relevance: memory fit

Suppose a fictional device has 8 GiB capacity and a hypothetical allocation requires 8.2 GB. Convert the two quantities to bytes before comparing:

```text
8 GiB = 8,589,934,592 B
8.2 GB = 8,200,000,000 B
Difference = 389,934,592 B ≈ 371.87 MiB
```

The allocation is smaller than total capacity by that nominal amount. This does not establish that the allocation can succeed: available memory, runtime overhead, reservations, fragmentation, other workloads and memory allocation constraints matter. In an AI inference service, weights are not the only memory requirement. Do not treat the arithmetic difference as safe operating headroom. Later lessons address pressure and resource limits.

## 8. Data rates, transfer volumes and transfer times

### 8.1 Three related quantities

A data rate describes an amount of data crossing a specified measurement boundary per unit time. An average data rate over a positive time interval is:

$$R = \frac{D}{t}, \qquad D = R t, \qquad t = \frac{D}{R}$$

`D` is data amount (e.g., MB), `t` is elapsed time (s), and `R` is average rate (MB/s). The rearranged formulas require a positive rate when solving for a nonzero transfer duration. When predicting future transfer times, assume the stated average rate applies throughout the transfer and include any additional overhead not already represented in the rate.

```text
 Source            measured boundary         Destination
[dataset] ---------- data crossing --------> [receiver]
                         D = amount
                    t = observed duration
                       R = D / t
```

The boundary might be an application's decoded bytes, a network interface's transmitted octets, or storage-device I/O. These quantities may differ even for the same operation. Use the same direction and boundary when comparing rates.

### 8.2 Worked example — 15 MB transferred in 750 ms

**Purpose:** compute average throughput in MB/s using the same example from the roadmap.

```text
Step 1: t = 750 ms × (1 s / 1,000 ms) = 0.75 s
Step 2: R = D / t = 15 MB / 0.75 s
Step 3: R = 20 MB/s
Step 4: Verify: 20 MB/s × 0.75 s = 15 MB
```

Imagine 15 MB transferred in three quarters of a second. At the same average pace, a full second would transfer 20 MB. That is why the rate is greater than the numerical data amount of 15 MB. It does not prove that the actual transfer speed was constant at every moment.

### 8.3 Convert MB/s to Mb/s and back

With the same decimal prefix:

```text
1 MB/s = 8 Mb/s
1 Mb/s = 0.125 MB/s
```

**Example A — 125 MB/s to Mb/s.**

```text
125 MB/s × 8 bit/B = 1,000 Mb/s = 1 Gb/s
```

**Example B — 100 Mb/s nominal network link.**

```text
100,000,000 bit/s ÷ 8 bit/B = 12,500,000 B/s
= 12.5 MB/s
```

This is the arithmetic byte-equivalent of the stated nominal bit rate, before accounting for relevant protocol/framing overhead, contention and other limitations. It is not a promise of application payload throughput. Which overhead is already included depends on the layer at which a rate is defined.

**Example C — decimal/binary rate comparison.**

```text
100 MiB/s = 100 × 1,048,576 B/s
           = 104,857,600 B/s = 104.8576 MB/s
           = 838.8608 Mb/s
```

Do not multiply a MiB/s number by 8 and label the result decimal Mb/s; that would omit the binary-to-decimal conversion. Multiplying by eight gives the corresponding binary Mibit/s quantity.

### 8.4 Estimate a dataset transfer duration

A fictional dataset is 3 GB and a representative assumed application payload rate is 50 MB/s.

```text
D = 3 × 1,000 MB = 3,000 MB
t = 3,000 MB / (50 MB/s) = 60 s
```

If instead the size is 3 GiB, the same decimal rate gives:

```text
3 GiB = 3,221,225,472 B
t = 3,221,225,472 B / 50,000,000 B/s
  = 64.42450944 s ≈ 64.42 s
```

The duration is an estimate using a sustained application payload rate. It omits any preparation or startup latency not included in that assumption. Actual storage, transport and receiver behavior may change the rate. Use this calculation for preliminary planning, not a guaranteed completion deadline.

### 8.5 Rate versus duration at a glance

For a fixed 120 MB transfer under ideal constant-rate assumptions:

| Rate | Estimated transfer duration |
|---|---:|
| 10 MB/s | 12 s |
| 20 MB/s | 6 s |
| 40 MB/s | 3 s |
| 60 MB/s | 2 s |

```text
Duration (s); each # represents 1 s
10 MB/s | ############ 12
20 MB/s | ######        6
40 MB/s | ###           3
60 MB/s | ##            2
```

Doubling the rate halves the ideal transfer duration for the same amount of data. It need not halve end-to-end request latency if other stages remain unchanged.

### 8.6 Unequal windows and rates

If 10 MB is transferred in 1 s and 30 MB in the following 3 s, total 40 MB / 4 s = 10 MB/s. For a different example, 10 MB in 1 s followed by 60 MB in 3 s gives individual rates 10 and 20 MB/s. The aggregate rate is 70 MB / 4 s = 17.5 MB/s, not the unweighted average 15 MB/s. Use total amount divided by total nonoverlapping elapsed time, or weight each rate by its duration. If windows overlap, first resolve the accounting boundaries.

## 9. Cumulative counters and metric interpretation

### 9.1 Counters versus rates

A cumulative byte counter increases as bytes are counted at a specified boundary, subject to resets, wraps or other documented discontinuities. It is not itself a current throughput measurement. Given two readings of the same continuously valid counter:

$$\Delta D = D_2-D_1, \qquad \Delta t = t_2-t_1, \qquad R = \frac{\Delta D}{\Delta t}$$

Here `D_1`, `D_2` are cumulative values in the same unit and `t_1`, `t_2` are timestamps on a consistent time source with positive difference. A positive counter difference does not by itself prove continuity; confirm the counter did not reset, change scope or otherwise become discontinuous between samples.

**Worked example — supplied interface byte counters.** The two observations are from the same fictional interface; timestamps represent elapsed seconds from an arbitrary monotonic origin, and counters have no discontinuity in this example.

| Elapsed time | Receive counter (B) | Transmit counter (B) |
|---:|---:|---:|
| 10 s | 1,200,000,000 | 200,000,000 |
| 14 s | 1,260,000,000 | 204,000,000 |

```text
Elapsed interval = 14 − 10 = 4 s
RX amount = 1,260,000,000 − 1,200,000,000 = 60,000,000 B
RX average = 60,000,000 / 4 = 15,000,000 B/s
           = 15 MB/s = 120 Mb/s
TX amount = 4,000,000 B
TX average = 1 MB/s = 8 Mb/s
```

The interface received 60 MB and transmitted 4 MB within the supplied interval. Keep RX (receive) and TX (transmit) separate when comparing a directional link rate. Counter definitions may include or exclude particular protocol bytes; they cannot automatically be equated with application payload.

### 9.2 Counter resets and invalid intervals

Suppose a counter reading falls from 900,000,000 B to 20,000,000 B over two seconds. Subtraction would produce a negative difference, but a cumulative traffic amount cannot represent negative transferred bytes in this ordinary interpretation. The counter may have reset after reinitialization, wrapped at its maximum, or changed its source. Without evidence of continuity and counter semantics, report the interval rate as **UNKNOWN**, not zero or a negative rate. Wrap recovery requires knowing the counter width, reset behavior and whether the number of wraps is constrained; it is beyond the core lesson.

A time difference of zero cannot be used as a denominator. A negative difference can indicate incorrect ordering, different clocks or a wall-clock adjustment. Do not replace invalid intervals with an arbitrary small positive duration. Recollect comparable evidence only if authorized, otherwise retain the uncertainty.

### 9.3 A surprisingly high rate

A dashboard displays 100 Mb/s nominal link capacity and an application reports 20 MB/s for a transfer. The application's stated value corresponds to 160 Mb/s. If both describe exactly the same bytes, same direction and same constrained physical boundary over a comparable interval, the values require investigation rather than an immediate conclusion that the link exceeded its capacity.

Check in this order:

1. Were bits and bytes confused? Were SI and binary prefixes mixed?
2. Were the time units and actual sample interval correct?
3. Is the nominal rate for the relevant interface and direction? Does the application span multiple links?
4. Is the application counting decoded/uncompressed or cached bytes rather than bytes crossing the link? Compression may mean fewer wire bytes than application bytes.
5. Were counters reset, or do the two metrics describe different windows or boundaries?
6. Is there enough evidence to make a valid comparison? If not, report the discrepancy and missing information.

An apparent contradiction may result from scope, units or accounting rather than a malfunction. Do not run a speed test or change network configuration to investigate this classroom example.

## 10. Engineering applications and trade-offs

| Context | Example of how the lesson is used | Interpretation boundary |
|---|---|---|
| Backend engineering | Compare endpoint latency reported in μs and ms | Match endpoint, input, correctness and latency population |
| Data engineering | Estimate time to move a dataset based on sustained MB/s | Identify compressed/uncompressed bytes and transfer overhead |
| DevOps and SRE | Convert byte counters to interval rates and correlate with logs | Preserve counter semantics, scope and actual elapsed time |
| Storage engineering | Normalize reported MiB/s and MB/s | Match device or application boundary and operation type |
| ML inference | Compare end-to-end latency in ms and token throughput in tokens/s | A token is not a fixed number of bytes; token rates are not data rates |
| AI infrastructure | Convert model allocation and accelerator memory units | Total capacity is not available memory; include overhead and headroom |
| CPU performance | Reason about instruction count, CPI and frequency | A simplified execution model is not a full application benchmark |

Higher clock frequency may shorten a compute-limited stage but can increase power and heat; a workload waiting for data may gain little. Better transfer rates can reduce data-movement time but not necessarily compute or queueing time. Fine-grained timers and frequent sampling may introduce overhead. Rounding improves readability but can hide meaningful differences; retain raw values and round only final reported results to an appropriate precision. Never choose a hardware purchase or system configuration change from a single calculated metric.

### 10.1 A reliable calculation workflow

1. Identify the engineering question and quantity required.
2. Record the original value, unit, source, measurement scope and interval.
3. Convert to compatible units using explicit factors.
4. Write the formula and assumptions.
5. Estimate the expected magnitude; perform the calculation.
6. Cancel units and reverse-check the arithmetic.
7. Interpret the result in context; label it CALCULATED or ESTIMATED as appropriate.
8. Record missing evidence and competing explanations before making conclusions.

## 11. Guided practical activity — Normalize a supplied performance report

**Purpose:** practice the entire calculation workflow without programming, system monitoring or real network activity. Use a calculator, paper or private text editor. The activity is lesson-level practice, not the later guided incident lab or final project.

### 11.1 Supplied evidence

All values are fictional. The workload processes an input file and sends its result to a remote destination. In this example the file transfer is one specific measured phase. The CPU timing example is a separate theoretical model, not evidence explaining the file transfer.

| Observation or model input | Supplied value | Scope |
|---|---|---|
| Transferred data | 32 MB | Application payload within transfer phase |
| Transfer duration | 500 ms | Same phase |
| End-to-end request duration | 800,000 μs | Entire request |
| Clock frequency | 4 GHz | Ideal constant-frequency CPU model |
| Counted cycles | 8,000,000 | Same ideal execution scope |
| Average CPI | 2 | Same ideal execution scope |
| Process accumulated CPU time | 1.2 CPU-s | Separate 0.8 s supplied process observation with multiple workers |
| Nominal link rate | 1 Gb/s | Fictional single directional link |
| Dataset size | 64 MiB | Separate storage amount |

### 11.2 Tasks

- Convert both durations to seconds and the end-to-end duration to milliseconds.
- Calculate average application transfer rate in MB/s and Mb/s.
- Compute the fraction of nominal link rate represented numerically by the application rate, and explain why it is not measured wire utilization.
- Compute the ideal clock period, counted interval duration, instruction count and IPC.
- Explain why accumulated CPU time may exceed elapsed time; calculate average CPU-equivalents for the separate process observation.
- Convert 64 MiB to bytes and decimal MB.
- Write one evidence record for the transfer rate, including source class, original inputs, scope, formula, result, assumptions and limitation.

### 11.3 Worked check — consult after completing the activity

```text
Transfer duration: 500 / 1,000 = 0.5 s
Request duration: 800,000 / 1,000,000 = 0.8 s = 800 ms
Transfer rate: 32 / 0.5 = 64 MB/s = 512 Mb/s
Nominal rate comparison: 512 / 1,000 × 100 = 51.2%
Clock period: 1 / 4 = 0.25 ns
Ideal CPU interval: 8,000,000 / 4,000,000,000 = 0.002 s = 2 ms
Instruction count: 8,000,000 / 2 = 4,000,000
IPC: 4,000,000 / 8,000,000 = 0.5
CPU-equivalents: 1.2 CPU-s / 0.8 s = 1.5
Dataset: 64 × 1,048,576 = 67,108,864 B = 67.108864 MB
```

The application rate is 51.2% of the nominal bit-rate value, but the two scopes are not identical. No measured wire utilization is established. The ideal CPU interval cannot be subtracted from the request duration to assign the remainder to networking; they are distinct examples. Parallel workers can accumulate more CPU-seconds than elapsed seconds.

**Example evidence record**

```text
Case: lesson-02-guided
Evidence label: CALCULATED from SUPPLIED-SYNTHETIC inputs
Time source: supplied phase duration; real timestamp UNKNOWN
Scope: application payload, one transfer phase
Original data: 32 MB, 500 ms
Formula: 32 MB / 0.5 s
Result: 64 MB/s (512 Mb/s)
Assumption: data amount and duration refer to the same phase
Limitation: actual wire bytes, variation and overhead UNKNOWN
Interpretation: supplied average payload rate; not live telemetry
```

### 11.4 Optional timing awareness activity

Only if an ordinary stopwatch is already available on an authorized device: choose a healthy device, start the stopwatch, count slowly to five and stop it. Record the displayed reading and unit, with the smallest displayed increment. Convert the reading into milliseconds and microseconds. Label it OBSERVED for that manual activity only, not for a CPU operation. Human reaction time and counting variation make it unsuitable for measuring nanosecond-scale work. Stop after at most three short attempts within the README's limits. No files, settings, applications beyond the existing stopwatch, or network resources need to be accessed. Alternatively use a supplied fictional stopwatch reading of 5.12 s (5,120 ms or 5,120,000 μs). The alternative does not constitute live observation.

## 12. Independent practice and common mistakes

Complete the exercises without reading the answer key. Show units and reverse checks wherever possible.

| # | Exercise |
|---:|---|
| 1 | Convert 2,400 μs to ms and s. |
| 2 | Convert 0.035 s to ms and ns. |
| 3 | Add sequential stages of 4 ms, 1,500 μs and 250,000 ns. |
| 4 | Convert 3.2 GHz to Hz and find the ideal period in ns. |
| 5 | At a fixed 2 GHz, how long do 12 million counted cycles span? |
| 6 | With 12 million cycles and CPI 1.5, calculate instruction count and IPC. |
| 7 | Three workers each accumulate 2 CPU-s during the same 3 s window. Find total CPU time and average CPU-equivalents. Explain the distinction. |
| 8 | Convert 8 MiB to bytes and MB. |
| 9 | Convert 2 GB to bytes and GiB. |
| 10 | Convert 20 MB transferred in 0.4 s to MB/s and Mb/s. |
| 11 | Convert 200 Mb/s to MB/s; estimate time for 500 MB at that assumed sustained payload rate. Explain the difference if 200 Mb/s is only nominal link rate. |
| 12 | Convert 10 MiB/s to decimal MB/s and Mb/s. |
| 13 | A counter rises from 50,000,000 B to 62,000,000 B in 3 s. Find rate in MB/s and Mb/s. |
| 14 | A counter decreases in a valid time window; explain the next decision without assuming a reset or wrap. |
| 15 | A stopwatch with 10 ms display granularity is used to claim a reliable 0.5 ms improvement. Explain the flaw. |
| 16 | Compare 8 MB in 2 s with 30 MB in the next 3 s. Calculate the combined average rate. |
| 17 | Explain why a CPU with higher GHz need not complete a given workload faster. |
| 18 | Explain why an application rate above a stated nominal link rate calls for verification of measurement boundaries. |

### 12.1 Answer guidance

1. 2.4 ms; 0.0024 s.
2. 35 ms; 35,000,000 ns.
3. 4 + 1.5 + 0.25 = 5.75 ms, assuming no overlap.
4. 3,200,000,000 Hz; 1/3.2 = 0.3125 ns.
5. 12,000,000 / 2,000,000,000 = 0.006 s = 6 ms.
6. 12,000,000 / 1.5 = 8,000,000 instructions; IPC = 8/12 ≈ 0.6667.
7. 6 CPU-s; 6/3 = 2 CPU-equivalents on average. Elapsed time is 3 s, not the sum of worker execution times.
8. 8 × 1,048,576 = 8,388,608 B = 8.388608 MB.
9. 2,000,000,000 B / 1,073,741,824 B/GiB ≈ 1.86265 GiB.
10. 50 MB/s = 400 Mb/s.
11. 25 MB/s; 500/25 = 20 s ideal estimate. A nominal link rate does not establish that payload rate; overhead and other constraints can increase duration.
12. 10,485,760 B/s = 10.48576 MB/s = 83.88608 Mb/s.
13. Difference 12,000,000 B; divide by 3 s: 4 MB/s = 32 Mb/s.
14. Mark rate UNKNOWN until continuity, counter width, reset/discontinuity history and scope are established. Do not infer zero traffic.
15. Display resolution is coarser than the claimed difference; reaction time and other errors also matter. The observation does not establish a reliable improvement.
16. (8+30)/(2+3) = 7.6 MB/s. The individual rates are 4 and 10 MB/s; their simple mean is not the combined average.
17. Instructions per cycle, instruction count, memory behavior, effective frequency, waiting and output correctness matter; GHz describes cycles per second only.
18. Check bit/byte units, compression, cache, direction, scope, time window and actual link before attributing a contradiction to hardware.

### 12.2 Common misconceptions and corrections

| Misconception | Correct reasoning |
|---|---|
| 750 ms = 750 s | Divide by 1,000 to get 0.75 s. |
| 1 MB = 1 MiB | MB is 10^6 B; MiB is 2^20 B. |
| 100 Mb/s = 100 MB/s | Divide the decimal bit rate by 8 for the byte equivalent. |
| 1 GHz = 1 billion instructions/s | It means one billion clock cycles/s; instruction throughput depends on execution. |
| CPU time cannot exceed elapsed time | Aggregate execution across workers can exceed elapsed duration. |
| More decimal digits guarantee accuracy | Resolution, precision, accuracy and measurement conditions are different. |
| The cumulative byte counter is the current rate | Use a valid difference divided by actual elapsed time. |
| Higher transfer rate proves lower total latency | Other stages and waits can dominate the request. |
| Total memory capacity is usable memory | Available resources and other allocations must be considered. |
| Negative counter difference means negative traffic | Investigate discontinuity or invalid measurement; otherwise UNKNOWN. |

## 13. Mastery verification and revision sheet

### 13.1 Closed-book mastery checkpoint

Answer each of the following before consulting the solutions. State assumptions and units where relevant.

1. Convert 3,200 μs into milliseconds and seconds.
2. Express 64 MiB in exact bytes.
3. Find the average rate of 32 MB in 0.5 s, in MB/s and Mb/s.
4. Find the ideal clock period for 4 GHz.
5. Given 5 million counted cycles, average CPI 2 and fixed frequency 2.5 GHz, compute instructions and the counted interval duration. Why is this not an end-to-end application measurement?
6. Explain CPU time versus elapsed time, using an example with parallel workers.
7. Distinguish timer resolution, precision and accuracy; explain why a monotonic timer helps measure intervals.
8. A cumulative counter rises by 24 MB in 2 s. Find its rate; explain what you would do if the counter instead decreased.
9. Why do neither GHz nor a standalone data rate constitute a benchmark score? Give two pieces of missing context.
10. Explain the data-size difference between 1 GB and 1 GiB, and why capacity alone does not guarantee that a memory allocation succeeds.

**Mastery answers:**

1. 3.2 ms; 0.0032 s.
2. 67,108,864 B.
3. 64 MB/s; 512 Mb/s.
4. 0.25 ns under fixed-frequency assumptions.
5. 2.5 million instructions and 2 ms. The model refers to the specified counted cycles and assumed clock; queueing, waiting, scheduling and other phases may not be included.
6. Example: two parallel workers each execute for 3 s in a common 3 s interval, accumulating 6 CPU-s while elapsed time remains 3 s.
7. Resolution concerns distinguishable increments, precision concerns agreement of repeated measurements, accuracy concerns agreement with the quantity/reference. Monotonic timers avoid backward jumps from ordinary wall-clock adjustments, but have implementation-dependent limitations.
8. 12 MB/s = 96 Mb/s with valid continuity. If the counter decreases, mark rate UNKNOWN until the semantics and discontinuity are resolved.
9. They lack matched workload, output correctness, scope, duration, measurement conditions or other context. Neither is alone a validated measure of useful application performance.
10. 1 GB = 1,000,000,000 B; 1 GiB = 1,073,741,824 B; difference 73,741,824 B. Available capacity, other allocations and runtime overhead can prevent success.

**Lesson-level completion gate:** attempt all ten checks and the independent practice; correct every unit, formula and scope error. Recalculate questions 1–5 and 8 without copying the answer. Explain 6, 7, 9 and 10 in your own words. Treat any unsupported performance or measurement claim as a reasoning error even if its arithmetic is correct. Record pass/revisit in `learning-notes.md`. This suggested checkpoint is not the module's final project rubric or proof of actual measurement capability.

### 13.2 Formula reference

| Quantity | Formula or exact relation | Conditions / caution |
|---|---|---|
| Time conversions | 1 s = 1,000 ms = 10^6 μs = 10^9 ns | Same physical duration |
| Frequency | 1 GHz = 10^9 Hz | Cycles/s, not instructions/s |
| Clock period | T = 1/f | Positive fixed frequency; T in seconds for f in Hz |
| Counted cycles | C = f t | Fixed frequency and compatible counting interval |
| CPI | C/I | Nonzero instruction count and consistent scope |
| IPC | I/C | Nonzero cycle count and consistent scope |
| Ideal CPU duration | I × CPI / f | Not full application latency |
| Average CPU-equivalents | CPU-seconds / elapsed seconds | Positive elapsed time; consistent worker scope |
| Bit/byte | 1 B = 8 bit | Same underlying data amount |
| Decimal data | 1 MB = 10^6 B; 1 GB = 10^9 B | SI decimal prefixes |
| Binary data | 1 MiB = 2^20 B; 1 GiB = 2^30 B | Binary prefixes |
| Average transfer rate | D/t | Matching data boundary and positive duration |
| Transfer duration | D/R | Positive assumed or known average rate |
| Transfer amount | R × t | Average rate applies to that interval |
| Counter-derived rate | (D2 − D1)/(t2 − t1) | Continuous, comparable counter; positive interval |

### 13.3 Learning notes and handoff

Record one example of each of these: a reversed unit conversion, a CPU clock calculation with its assumptions, a decimal/binary comparison, a cumulative-counter calculation and a measurement limitation. Explain why a 2.5 GHz processor is not automatically faster than a 2 GHz processor. Keep raw values and units with all calculations, and label evidence honestly.

This lesson establishes the unit and timing discipline needed by the next theoretical lesson, `03-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md`. It does not teach kernel profiling, hardware counter collection, statistical timer calibration, production benchmarking or actual performance optimization. Those topics remain outside the current scope. Advance only after you have completed the current mastery checkpoint and explicitly chosen to begin the next lesson.

**End of lesson.**
