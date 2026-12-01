# 01 — HDD Platters, Seek Time and Rotational Latency

**Version:** 1.0 — reviewed instructional baseline  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `06-Storage-Devices-and-Data-Persistence/`  
**Depth:** Core: mechanism, units, mechanical delay, modeled performance and evidence. Awareness: recording technology and firmware behavior.  
**Learning route:** Paper/calculator; optional permitted read-only specification inspection. No physical experiment or I/O workload is required for this lesson.

## 1. Why learn HDD architecture?

A hard disk drive (HDD) is a secondary storage device that retains information as magnetic patterns on rotating surfaces. It provides a way to keep files, programs, datasets and other bytes when ordinary working memory loses power. It does not execute instructions like a CPU, and it does not provide ordinary byte-addressed working memory like RAM. It supplies persistent block storage through a controller and a communication interface. Persistence means that recorded information can remain without continuous power; it is not a promise that every acknowledged write survived a crash, or that a device will never fail.

Imagine a team that keeps a large collection of training examples on a disk. One application reads an entire collection in order. Another repeatedly requests tiny pieces scattered throughout the collection. They may request the same number of bytes, yet the drive can spend very different amounts of time positioning its heads. An engineer who only compares capacity or RPM misses this effect. In this lesson you will learn to trace an access from a host request to the medium, split the delay into components, compute an educational estimate, and explain why that estimate is not a benchmark.

### 1.1 Learning outcomes

After completing this lesson, independently:

- Draw the controller, platter, spindle, actuator, arm, head, track and sector; explain which component moves and which stores data.
- Explain the difference between magnetic encoding, a host-visible logical block and a physical recording location.
- Separate seek, rotational wait and transfer from queue wait and other overheads, using a correctly labeled timeline.
- Convert RPM into revolutions per second, full rotation period and mean rotational delay under a uniform-angle assumption.
- Calculate transfer time from a payload and an assumed rate, combine the modeled components, and infer a serial completion rate under explicit assumptions.
- Explain why contiguous and scattered requests can differ, and why cache, controller, recording method and workload matter.
- Interpret the supplied capacity-specific HDD specification without calling it a measurement, and discuss CMR and SMR at introductory depth.

## 2. Prerequisites, notation and safe learning boundaries

Review [module orientation](README.md) and open [your learning journal](learning-notes.md). Recall Module 01 (hardware, operating systems, secondary storage), Module 02 (bits, bytes and units) and Module 05 (memory hierarchy, locality, latency and bandwidth). No electromagnetic theory, programming, disassembly or storage administration is necessary.

| Prerequisite question | Your answer before checking |
|---|---|
| What does ordinary RAM need to retain its contents? | |
| How many bytes are in 4 KiB? | |
| How many milliseconds are in a second? | |
| How many seconds are in a minute? | |
| What is the difference between an amount of data and a rate? | |
| Can a read be served by a RAM cache instead of the device? | |

**Recall check (after attempting):** ordinary RAM needs power; 4 KiB = 4096 B; 1000 ms = 1 s; 60 s = 1 min; bytes are an amount while B/s measures bytes per time; cached data may avoid a device request. If any explanation is incomplete, revisit the relevant earlier lesson before proceeding.

| Symbol or unit | Definition |
|---|---|
| b, B | bit, byte; 1 B = 8 b |
| kB, MB, GB, TB | decimal powers of 1000 bytes |
| KiB, MiB, GiB | binary powers of 1024 bytes |
| s, ms, µs | second; 1 ms = 0.001 s; 1 µs = 0.000001 s |
| r | spindle speed in revolutions per minute (RPM) |
| P | period of one complete revolution |
| f | revolutions per second |
| S | payload size in bytes in this lesson (not necessarily the logical sector size) |
| v | assumed payload transfer rate in B/s |
| T_seek, T_rot, T_xfer | seek, residual rotational wait and transfer durations |
| T_model | sum of those three durations in the simplified service model |
| N, T, R | completed request count, elapsed interval in seconds, completion rate in requests/s |
| LBA | logical block address; an index, not contents or a physical coordinate |

To avoid ambiguity, this lesson uses S for payload only; in Topic 04 the symbol S denotes the logical block size in bytes. Always follow the local definition. MB/s means 1,000,000 bytes per second; MiB/s means 1,048,576 bytes per second. Never substitute one for the other just because a tool displays an abbreviated unit.

**Safety:** study diagrams and supplied manufacturer information on paper. Do not open a drive, unplug a cable, run a stress test, initiate a SMART self-test, access a raw device, alter a partition, disable a cache, change firmware or use administrator privileges. Do not investigate a disk reporting errors, heat or unusual noise by generating more I/O. If details are inaccessible, use the supplied record and label unknowns. See [laboratory safety](Labs/README.md) before any permitted practical activity. Track P (paper) is equally valid; Track O adds observations only in the later designated activities after full admission. No test file is created here.

## 3. Magnetic storage and internal components

### 3.1 What actually retains the data?

The circular rigid platter substrate carries a thin magnetic recording layer. In a simplified description, writing changes magnetic configurations in very small regions, and reading detects their magnetic signals. The digital bit stream is represented through recording codes and decoded by electronics. It is not necessary to imagine a separate visible magnet or a painted `0` or `1` for each host bit. Physical encoding includes more than the user bytes, such as information needed to locate and check recorded data. We are interested in the mapping from a requested block to the data returned, not the materials science of individual grains.

A drive can use one or several platters. Each usable recording surface has an associated read/write head in the usual single-actuator architecture. The platter stack rotates on a common spindle, while an actuator moves the head assembly. Modern heads operate extremely close to the surface under controlled conditions; this is not a classroom experiment with an exposed disk. A collision, contamination or vibration can harm operation. The external enclosure and internal mechanics should never be disturbed for this module.

### 3.2 Components and their distinct roles

| Component | Function | What it does not mean |
|---|---|---|
| Platter | Rigid rotating recording surface carrier | Not the CPU or volatile RAM |
| Magnetic surface | Retains encoded recorded information | Not the host's file directory |
| Spindle and motor | Rotate the platter stack | RPM is not a request rate |
| Actuator | Positions the head assembly | Does not rotate the platter |
| Arm | Mechanically supports and positions a head | Does not identify an LBA itself |
| Read/write head | Senses or alters magnetic recording | Not a file parser |
| Track | Approximately circular recorded path | Not a partition or file |
| Sector | Portion of a recorded track organization | Not automatically the application's request size |
| Controller and firmware | Interpret commands, manage position, encoding, errors, mapping and scheduling | Not a filesystem or application |
| Interface | Communicates commands, data and status with the host | Its maximum link rate is not media performance |
| Cache/buffer | May hold temporary data or commands | Not an independent backup |

### 3.3 Original architecture diagram

The following roadmap diagram shows the control relationship and the two mechanical positioning dimensions. The block request does not contain literal motor coordinates; the controller works out the internal target. The vertical arrow refers to the head being positioned at a recording surface, not to a physical head being pressed onto the platter.

```text
Host block request --> HDD controller --> actuator (radial motion)
                                              |
                                      read/write head
                                              v
                         +--------------------------------+
                         | rotating magnetic surface      |  spindle
                         | tracks (concentric paths)      |     O
                         +--------------------------------+
                 radial movement = seek; rotation = angular wait
                 after target arrives under head = data transfer
```

A second sketch isolates geometry (not to scale):

```text
              angular motion of platter
                     ↻
            .-----------------.
          /    outer track      \
         /   .-----------.       \
        |   / middle track\       |   pivot / actuator
        |  |   .-----.     | [H]-------o
        |  |   |  O  |     |       |   arm
        |  |   '-----'     |       |
         \  '-------------'       /
          '----------------------'
             O = spindle; H = head (conceptual)
             circular paths = tracks
             head moves across track radii; platter rotates
```

A sector lies along a track. The sketch below unwraps one hypothetical track into an easy-to-read row; the actual track is circular and continues from the last sector around to the first.

```text
One illustrative track, unwrapped (not an actual disk layout)
[sector 0][sector 1][sector 2][sector 3][sector 4][sector 5]
     ^                                         |
     +-----------------------------------------+
                   next revolution
```

Historically, a cylinder described tracks at the same nominal radius across surfaces; cylinder/head/sector (CHS) was a coordinate-like way to describe a disk. Modern ordinary host block commands use a logical address space instead. Do not try to infer a cylinder, exact track, head motion or angular location from a modern LBA. The controller may map around defects, use zones or reorganize data. A file offset is yet another address: it is relative to a file and resolved by software before reaching storage. Topic 04 formalizes this distinction.

### 3.4 Internal data path and control path

```text
Application requests file bytes
           |
    operating system / filesystem / possible RAM cache
           |
    block command (logical address, length, operation)
           |
    storage interface <--> HDD controller / possible buffer
                              |                   ^
                          positioning         decoded data
                              v                   |
                         actuator + head <--> magnetic surface
```

The arrows indicate logical relationships, not a literal bus layout. The host passes a request to the storage stack when necessary. A cache hit may satisfy it before a disk command is sent. A device controller can accept a command, schedule it, translate the requested addresses, position the head, track the rotation, read the recorded signal, decode and check it, and transfer the data to the host. Some errors can be corrected or retried; other errors may be reported. When writing, data moves in the other direction through the controller, which encodes the data and coordinates the write head. A completed write can have temporary buffering behind its completion boundary. Detailed crash-safe persistence is Topic 09; never equate a successful return with confirmed durability.

## 4. How an HDD services a read

### 4.1 The three physical delays

Suppose the platter is already rotating at steady speed, the requested data is not cached and the controller begins servicing one request. The first requirement is radial positioning: select and move to the correct track and settle sufficiently to read. This is **seek time**. Short and long seeks differ; a mean seek is not a universal fixed cost. Next the platter may have to rotate until the target passes the positioned head. This residual angular waiting time is **rotational latency**. Finally the requested bytes are read and transferred: **transfer time**. The platter can rotate during a seek, so count only the remaining angular wait after positioning, not a separate full turn automatically.

```text
Request accepted                                            data returned
    |---possible queue---|---seek---|---rotation wait---|---transfer---|
    |<-------------------- response boundary (illustrative) ---------->|
                         |<--- simplified three-component service --->|
```

The timeline separates a conceptual wait before service from the service itself. Real implementation steps may overlap. Spin-up, controller processing, software overhead, retries, cache behavior and return transport may also affect actual elapsed time. We assume they are excluded in the numerical model, unless a problem explicitly adds them.

| Term | Question it answers | Typical reason it changes |
|---|---|---|
| Seek | How long to position and settle over the target track? | Distance, current head position, servo behavior |
| Rotational wait | How long until the desired recorded area reaches the head? | Angular position, RPM, scheduling |
| Transfer | How long to move the requested payload at an assumed rate? | Payload size, media rate, track location |
| Queue wait | How long before the request is serviced? | Other work, arrival pattern, scheduling |
| Other overhead | What else occurs within the chosen observation boundary? | Stack processing, retries, cache and interface |

A cache hit might avoid all three media delays but still incur cache or software costs. The model is not a law that all application reads must spend a positive seek and half a rotation. A stream reading contiguous data may already have its next target near the head. Do not add a full independent positioning cost to every byte.

### 4.2 Seek, rotation and transfer intuition

Think of a record rotating under a pickup (an analogy, not a physical implementation). Moving the pickup inward/outward changes the radius; waiting for a point on the circle changes the angular position. Neither action reads the entire requested block by itself. After the head is over the target and the relevant region begins passing, reading requires additional time. The drive electronics coordinate these actions. In a simple constant-speed model, the residual angle lies between zero and nearly 360 degrees. The motor's RPM determines the conversion from that angle to time, not the actuator's speed.

## 5. Mathematical foundations: period and rotational latency

### 5.1 Derive the formulas

Let r > 0 be the number of revolutions in one minute at constant spindle speed. Divide by 60 seconds per minute to obtain `f = r/60` revolutions/s. For one revolution, invert the rate: `P = 1/f = 60/r` seconds. Multiply by 1000 ms/s for `P_ms = 60000/r` milliseconds. Units cancel: 60 s/min divided by r rev/min leaves seconds/revolution. A stopped or accelerating drive is outside this steady-speed model; do not divide by zero.

If the residual target angle at the end of seek is θ degrees in [0, 360), the rotational wait is `T_rot = (θ/360) × P`. Here θ is the angular distance in the direction of rotation until the target arrives, not a signed shortest angle. At 0 degrees, ideal residual wait is zero; at 180 degrees, half a period; just below 360 degrees, nearly one period. The platter does not reverse to take the shorter route.

If target angle is uniformly distributed and independent of the ending position, all residual fractions of a revolution are equally likely. Pair waits at fractions x and (1−x): their mean is 1/2. Equivalently, the center of the uniform interval from 0 to P is P/2. Therefore the mean rotational wait is `30000/r` ms. No calculus is required. This is a population/model average, not the wait for each request, not the maximum, and not necessarily applicable to a scheduled workload or sequential stream. A 12-sector toy track with equally likely discrete waits 0 through 11 sector intervals would have an average of 5.5 intervals; that is a different discretized model, not a contradiction to the continuous uniform-angle assumption.

### 5.2 Required worked examples

**7200 RPM:**

1. `7200 / 60 = 120` revolutions/s.
2. `1 / 120 = 0.008333333... s` per revolution.
3. `0.008333333... × 1000 = 8.333333... ms` per revolution.
4. Mean `8.333333... / 2 = 4.166666... ms ≈ 4.1667 ms`.

**5400 RPM:**

1. `5400/60 = 90` revolutions/s.
2. `P = 1/90 s = 11.111111... ms`.
3. Mean rotation `P/2 = 5.555555... ms ≈ 5.5556 ms`.

| Synthetic spindle speed (RPM) | Revolutions/s | Full period (ms) | Mean rotation (ms) |
|---:|---:|---:|---:|
| 5400 | 90 | 11.1111 | 5.5556 |
| 6000 | 100 | 10.0000 | 5.0000 |
| 7200 | 120 | 8.3333 | 4.1667 |
| 10000 | 166.6667 | 6.0000 | 3.0000 |

Increasing RPM reduces full period and uniform-angle mean wait in inverse proportion. Increasing 5400 to 7200 is a factor of 4/3; the rotational component is multiplied by 3/4 (25% reduction). It does not reduce seek time or total latency by that same fraction unless additional assumptions hold.

**Angular example:** at 7200 RPM, a target 90 degrees ahead at the end of seek has ideal wait `8.333333... × 90/360 = 2.083333... ms`. A target 270 degrees ahead waits `6.25 ms`. Both are possible at the same RPM. A request scheduled deliberately for a nearby sector may not have uniform residual angle.

## 6. Transfer time and the simplified service model

### 6.1 From rate to time

Given S bytes and an assumed constant payload transfer rate v B/s, `T_xfer = S/v` seconds. The rate must describe the intended boundary and workload, and be greater than zero. For a media model use an assumed media payload rate, not the raw link signaling rate. Convert units first. When S is 4 KiB and v is 160 MB/s:

- S = `4 × 1024 = 4096 B`.
- v = `160 × 1,000,000 = 160,000,000 B/s`.
- `T_xfer = 4096/160000000 = 0.0000256 s`.
- In milliseconds this is `0.0256 ms`; in microseconds it is `25.6 µs`.

A data-transfer rate can vary with track location, encoding overhead, error recovery and interface constraints. Outer tracks can contain more user data per revolution than inner tracks under zoned recording, so equal RPM does not imply equal transfer rate throughout the address space. The constant rate is a simplifying assumption.

### 6.2 Required synthetic 4 KiB read

Use the roadmap's values as synthetic input (S), not a manufacturer's claim: one uncached 4 KiB read, 7200 RPM, mean seek 8 ms, uniformly distributed residual target angle, media payload rate 160 MB/s, no queueing or other delays. Assume a serial stream, one outstanding request at a time, each next request begins immediately after the previous completes, and the modeled mean is representative of that stream.

`T_model = T_seek + mean(T_rot) + T_xfer`

| Component | Calculation | Duration (ms) |
|---|---|---:|
| Mean seek | supplied assumption | 8 |
| Mean rotation | 30000/7200 | 4.166666... |
| Transfer | 4096/160000000 × 1000 | 0.0256 |
| Total | sum, round at end | 12.192266... |

The displayed result is `12.1923 ms`. The mean is not a single measured latency and does not specify p95 or p99. Under the serial no-idle assumptions the completion-rate estimate is the reciprocal of mean service time: `R ≈ 1000/12.192266... ≈ 82.0 requests/s`. The factor 1000 converts ms to seconds. This does not assert a physical disk's maximum IOPS. An actual workload can have different seeking, caching, merging, reordering, queues or parallel streams. A reciprocal of a latency including wait is not generally a device capacity under concurrency. Topic 07 will formalize boundaries and queues.

Optional derived rate at the same modeled boundary: `82.019... × 4096 ≈ 335,951 B/s ≈ 0.336 MB/s`. Use unrounded values in subsequent calculations. The media transfers bytes at 160 MB/s during the assumed transfer phase, but the whole request spends most of its time waiting. Distinguish these rates rather than calling one of them incorrect.

### 6.3 Required contiguous payload example

With the same assumed transfer rate, a 160 MB contiguous payload takes `160,000,000 / 160,000,000 = 1 s` for transfer alone. Positioning may add time. If this simplified example pays the same 8 ms seek and 4.166666... ms mean rotational wait once, its estimated total is `1.012166666... s`. The average over that interval is about `158.08 MB/s`. Do not claim a real drive reads a continuous 160 MB extent with no additional positioning, head switches, track crossings or overhead. This is an amortization model: one shared positioning cost is spread across many bytes.

### 6.4 Same payload, different order: a paper model

Compare sixteen 4 KiB requests (total 64 KiB) at 7200 RPM and 160 MB/s, with 8 ms mean seek. Model A assumes every request pays independent positioning; Model B assumes the data is physically contiguous, no intervening work, and one positioning cost for the entire payload. Both models omit command overhead and additional positioning.

| Quantity | A: sixteen independent positions | B: one shared position |
|---|---:|---:|
| Payload | 65,536 B | 65,536 B |
| Positioning | 16 × (8 + 30000/7200) ms | 8 + 30000/7200 ms |
| Transfer | 0.4096 ms | 0.4096 ms |
| Total | 195.076266... ms | 12.576266... ms |

The difference demonstrates why amortization can matter. It is not a measured sequential/random performance ratio and Model B is an idealization even if the file offsets appear sequential. Request size, address order, data layout, caching and firmware can affect the physical operations. Topic 06 will compare traces rigorously.

## 7. Recording technologies and controller behavior

### 7.1 Conventional and shingled magnetic recording (awareness)

Conventional magnetic recording (CMR) uses recording tracks arranged to avoid intentional overlap between adjacent written tracks in the relevant direction. Shingled magnetic recording (SMR) places successive tracks closer so a newly recorded track overlaps part of the earlier track, leaving a readable strip. This can increase density. Rewriting a previously recorded region may affect neighboring recorded regions; managing valid data and rewriting larger regions can add work. The following cross-track schematic is a teaching abstraction, not a physical scale drawing.

```text
CMR: write track A   [AAAAAAAA]
     write track B             [BBBBBBBB]
     write track C                       [CCCCCCCC]
     distinct recording bands (conceptual)

SMR: write track A   [AAAAAAAA]
     write track B        [BBBBBBBB]
     write track C             [CCCCCCCC]
     each new region overlaps part of the prior region
     |---- cross-track direction ----->|
```

Drives may manage these constraints internally or require host cooperation depending on their design and interface. A conventional-looking block interface does not establish that the physical layout is CMR. Small random updates, repeated overwrites, caching and internal data movement may make sustained write performance differ from burst performance. Reads do not have the same overlapping-write constraint. CMR also has seek, rotation and other performance limits. RPM is not a recording technology identifier. Do not infer specific cache behavior, rewrite costs, endurance or reliability from the recording label alone.

### 7.2 Controller, cache and scheduling

Firmware is the device's internal control software. It coordinates head positioning, data encoding/decoding, command handling and some error recovery. Logical-to-physical mapping permits a drive to avoid defective locations or handle device-specific layouts without exposing precise geometry to a program. Queued requests may be reordered within applicable command rules to reduce motion; that may improve throughput while changing the delay of particular requests. Read-ahead and caching may reduce physical accesses. Write buffering can change when an operation is acknowledged; data durability still requires the correct storage contract. Do not assume every controller implements identical policies or that changing them is a safe learning activity.

## 8. Specification interpretation: manufacturer data versus calculations

Use the supplied M-H row, Seagate BarraCuda **ST2000DMZ08**, from the roadmap's DS17.1-2501US, page 3, 2 TB column. It is a capacity-specific educational record, not a recommendation, an inventory of your computer or a measured workload.

| Field | Manufacturer-reported record (M) | Interpretation |
|---|---|---|
| Advertised capacity | 2 TB decimal | Nominal bytes, not available filesystem capacity |
| Form factor / medium | 3.5-inch HDD | Physical form and magnetic storage medium |
| Interface | SATA 6 Gb/s | Link capability, not payload rate from media |
| Sector format | 512e | 512-byte logical emulation over 4096-byte physical sectors |
| Spindle speed | 7200 RPM | Use period formula to derive ideal rotational delay |
| Maximum sustained OD read | 220 MB/s | Maximum outer-diameter read figure, not every location or workload |
| Recording method | SMR | Shingled recording; does not follow from RPM |
| Random-read IOPS / mean seek | Not provided in this teaching record | U; do not fill with the synthetic model |

A 2 TB marketed capacity means `2 × 10^12 B`; dividing by `2^30 B/GiB` gives approximately `1862.645 GiB`. The derived result is D based on M, not filesystem free space. The exact addressable block count must come from the specific device interface, not from rounded capacity marketing. SATA 6 Gb/s and 220 MB/s describe different things; the coded-link ceiling will be derived in Topic 03. Do not divide raw Gb/s directly by a decimal MB/s rate and call the ratio utilization. Never replace the 160 MB/s and 8 ms educational assumptions from Section 6 with this model's read number and an imagined seek time. A manufacturer figure may be defined by particular testing conditions, and data rates can vary by environment and workload.

### 8.1 Read a specification like an engineer

First identify the model, capacity and revision. Next copy the precise metric wording and units. Distinguish a maximum from a mean, a rate from a latency, and an interface from media. Then list unknowns. Derive only quantities the available inputs support. Finally state the limits: you cannot infer random-read IOPS, physical location, current health or guaranteed durability from this row. Where the supplied record does not expose a detail, label U rather than assuming zero. Keep source details in the learning journal. A later lab compares this record with two SSDs.

## 9. Engineering applications and trade-offs

| Scenario | Likely concern | Appropriate reasoning |
|---|---|---|
| Cold dataset archive | Capacity, cost per byte, retention and recovery | HDD may suit infrequent large transfers; plan independent copies |
| Training dataset scan | Sustained read throughput, data preparation and locality | Larger contiguous batches may amortize positioning; measure pipeline boundaries later |
| Indexed lookup | Small noncontiguous requests, response time and tail behavior | Mechanical delays may dominate; consider working set and cache before deciding |
| Checkpoint storage | Write behavior, recovery, space and retention | Sequential output may be favorable but durability and restore require separate checks |
| Concurrent data ingestion | Queueing, mixed access and write consistency | Interface, media, firmware and workload compete; no rate guarantee |

An HDD may provide attractive bulk capacity, but current price per byte and total operating cost need model-specific evidence. A mechanically rotating drive is sensitive to operating conditions and vibration; respect manufacturer conditions and stop signals. More capacity alone does not increase service rate; higher RPM does not ensure better results for every workload. Storage and backup roles are distinct. A high advertised rate cannot make a missing checkpoint recoverable. A training pipeline could use HDD for archives, faster active storage for latency-sensitive reads and a separately recoverable backup; this is a conceptual placement example, not a purchase or production deployment plan.

In later modules, motherboard buses and controllers (07) explain the hardware path, operating systems explain queued requests and caching, filesystems explain file allocation, and system performance measurement (17) explains how to isolate storage bottlenecks. In data engineering, locality and batch layout can change ingestion costs. In ML and MLOps, dataset staging and checkpoint retention can affect utilization and recovery. In AI infrastructure, storage selection involves capacity, service latency, throughput, failure domains and cost; measure the actual workload boundary before claiming improvement. Defer physical interfaces, filesystem implementation, firmware, RAID configuration, benchmark methodology and durability APIs to their respective topics.

## 10. Guided paper activity: predict, calculate, verify, record

Use only paper or a calculator. No drive is touched. Record a dated entry in the learning journal. Inputs are S; calculations are D; the provided specification row is M; actual physical measurement remains U if not performed. Keep original attempts and corrections separately.

1. Draw the platter, spindle, actuator/arm, head, track and sector, and controller. Narrate the request and data flow. Mark two arrows showing radial positioning and angular movement. Draw a separate timeline for queue, seek, rotation and transfer.
2. Recompute 7200 and 5400 RPM examples using both `60/r` seconds and `60000/r` ms. Multiply your period in seconds by the revolutions per second to check that it represents one revolution.
3. For mean seek 9 ms at 5400 RPM, predict positioning time before transfer. Work the sum `9 + 30000/5400 = 14.555555... ms`, about 14.5556 ms. No transfer size is given; do not report a full access time.
4. Recompute the 4 KiB synthetic case from raw units and compare the two reciprocal-rate expressions `1/T_model_seconds` and `1000/T_model_ms`. Record the difference if you rounded early.
5. Inspect the supplied M-H record; derive rotation and nominal GiB, mark unknown seek and IOPS. Explain why none of the calculations is a physical performance observation.
6. Predict which of two equal-byte workloads may spend more time positioning under an uncached mechanical model. Then provide a counterexample involving cache or layout that would defeat a universal prediction.

| Record field | Learner entry |
|---|---|
| Date / attempt ID | |
| Diagram or evidence alias | |
| Inputs and units (S/M) | |
| First calculation (D) | |
| Independent check method | |
| Corrections and reason | |
| Physical observation (O or U) | |
| Remaining question / next retry | |

## 11. Independent practice (attempt before opening answers)

| ID | Question |
|---|---|
| H01 | At 10000 RPM, mean seek 5 ms, 16 KiB uncached read at 200 MB/s: find full turn, mean rotation, transfer and total service. |
| H02 | At 6000 RPM, target residual angle 270°, find rotational wait; compare to uniform mean. |
| H03 | At 5400 RPM, mean seek 6 ms, 8 KiB at 128 MB/s: calculate mean service and serial no-idle rate. |
| H04 | At 7200 RPM, target already under positioned head; 4096 B at 160 MB/s, seek zero: what is modeled service and why is this not a prediction of repeated IOPS? |
| H05 | Compare 160 MB and 160 MiB transferred at 160 MB/s, ignoring positioning. |
| H06 | Two synthetic drives A and B: A 7200 RPM, 10 ms mean seek; B 5400 RPM, 5 ms mean seek. Same transfer time 0.1 ms. Which has lower modeled mean? |
| H07 | A 4 KiB read returns from RAM in an illustrative 0.1 ms. Does it prove that the media has that latency? Explain. |
| H08 | Sketch CMR and SMR. Why can an earlier track update require more work in SMR? Can you identify it from 7200 RPM alone? |
| H09 | A vendor lists SATA 6 Gb/s and a maximum OD read of 220 MB/s. Explain why neither value predicts random-read IOPS. |
| H10 | Draw the host/file offset, logical block, controller and magnetic recording layers. Explain why adjacent LBAs do not guarantee exact neighboring physical sectors. |

### 11.1 Worked answer key (open only after an attempt)

- H01: `60000/10000 = 6 ms`; mean 3 ms; `16384/200000000 ×1000 = 0.08192 ms`; total `5+3+0.08192 = 8.08192 ms`. The inputs are synthetic, the results derived. No queue or other delay is included.
- H02: full turn 10 ms; residual wait `270/360 ×10 = 7.5 ms`; uniform mean 5 ms. The specific angle need not equal the mean.
- H03: mean rotation `30000/5400 = 5.555555... ms`; `8192/128000000 ×1000 = 0.064 ms`; total `11.619555... ms`; reciprocal `1000/11.619555... ≈ 86.06 requests/s` under the serial assumptions.
- H04: rotational wait 0, seek 0, transfer 0.0256 ms. This is one idealized location and rate, not an independent random stream or a measured result; subsequent requests can involve other delays and different positions.
- H05: decimal 160 MB takes 1 s; 160 MiB = 167,772,160 B; divide by 160,000,000 B/s = 1.048576 s. Same unit number is not the same payload.
- H06: A `10+30000/7200+0.1 ≈ 14.2667 ms`; B `5+30000/5400+0.1 ≈ 10.6556 ms`. B's shorter assumed seek outweighs its slower rotation; no general ranking follows.
- H07: no. A cache can return data without the medium; the application observation boundary includes software and cache behavior. No claim of media service time is justified.
- H08: show distinct CMR tracks and intentionally overlapping SMR writes. Rewriting can affect subsequent valid regions; firmware or host management may move/rewrite data. RPM and recording technology are separate.
- H09: one is a raw link signaling capability, the other a maximum sustained outer-diameter read statistic. Random IOPS require workload, request size, positioning and other service characteristics; neither figure supplies them.
- H10: file offset resolved by software to logical storage requests; controller maps the logical request to the medium. Remapping, recording layout and controller behavior mean logical order is not a literal physical coordinate.

## 12. Common misconceptions and diagnostic repair

| Mistake | Diagnostic question | Correction |
|---|---|---|
| 7200 RPM = 7200 IOPS | What is rotating and what is completing? | Revolutions/minute and requests/second differ. |
| Mean rotation equals seek | Which movement is radial? | Seek positions the head; rotation brings the target underneath. |
| Always wait one full turn | Where is the target at seek completion? | Count residual angle; uniform mean is half a turn. |
| Add mean rotation to every byte | How many positioning episodes are assumed? | Amortize shared positioning where justified. |
| Treat MB as MiB | What power of 10 or 2 applies? | Convert each quantity into bytes. |
| Add queue wait to the model without stating it | What is the observation boundary? | Identify service versus response; include only explicitly modeled terms. |
| Advertised link equals media throughput | Which boundary is the number defined at? | Link rate is not measured media or application payload rate. |
| Synthetic 8 ms seek belongs to M-H | Where did the input originate? | S and M are distinct evidence. |
| LBA equals physical coordinate | Who maps the block? | Controller mapping hides internal geometry. |
| SMR means a fixed slowdown | Which workload and firmware? | Compare specific conditions, not universal ratios. |
| Persistent means indestructible | What failure and acknowledgement boundary? | Device retention, crash durability and backup differ. |

If any mistake occurs, retain the first reasoning, identify the erroneous unit/layer/assumption, recalculate and try a fresh input. Do not run additional hardware tests to repair a paper error. Revisit after 1–3 days, and again before the module capstone.

## 13. Mastery assessment and completion gate

Close the answer key. A mentor or self-reviewer should assess these four gates independently; no completed score is implied. Score 0 = not demonstrated/incorrect; 1 = guided or incomplete; 2 = independent, correct and explained with units and assumptions. If you saw the practice keys, use the following fresh values or a reviewer-selected variant. Do not treat reading an answer as a score 2.

| Criterion | Required independent evidence | Score 0–2 / pending |
|---|---|---|
| HDD01 | Draw and explain the required mechanism diagram, distinguish host logical addressing and physical location | pending |
| HDD02 | Solve two unseen RPM/transfer problems, showing unit conversions and checks | pending |
| HDD03 | Distinguish all three delay components, queue/overhead and effects of cache/locality | pending |
| HDD04 | Label manufacturer, synthetic, derived and unavailable evidence; explain why the result is not a benchmark | pending |

Fresh arithmetic prompts: (A) 7500 RPM, seek 4 ms, 32 KiB at 160 MB/s; calculate period, mean rotation, transfer and mean service. (B) 9000 RPM, seek 7 ms, 16 KiB at 128 MB/s; calculate the same and serial no-idle rate. Assume uncached, uniform independent residual angle and no other delays. Verify with a calculator after writing all intermediate steps. For A check `8 ms`, `4 ms`, `0.2048 ms`, `8.2048 ms`; for B check `6.666666... ms`, `3.333333... ms`, `0.128 ms`, `10.461333... ms`, about `95.59 requests/s`. If these values have been seen, select new nonzero r, size and rate and derive a new answer, verifying by multiplying the rate and time to recover bytes and multiplying rotation period and revolutions/s to recover one revolution.

All four criteria must reach 2 (8/8) independently, and safety and evidence-integrity vetoes must clear. The score expresses this lesson's mastery, not module completion. Track P is enough; no device needs to be present. If a safety condition is uncertain, continue on paper; never seek privileges to obtain a result. Fill your learning-notes entry with your own diagram, calculation, units, original attempt, correction, source/fixture label, remaining question, revisit date and evidence alias.

## 14. Summary and next lesson

HDDs use magnetic media and mechanical positioning. The spindle turns the platter; the actuator moves the head assembly; the controller coordinates commands and the internal mapping. Seek, rotational wait and payload transfer are distinct modeled service components. At constant RPM the full period is 60000/r ms, and the uniform independent residual-angle mean is half. Payload transfer is bytes divided by bytes per second. Add the three modeled durations only at a consistent boundary and infer a serial completion rate only with the stated no-idle assumptions. Large contiguous transfers can amortize positioning; firmware, cache, workload and recording type complicate real performance. Specifications, synthetic examples and observations are different kinds of evidence.

Next: [02-ssd-nand-flash-pages-blocks-and-endurance.md](02-ssd-nand-flash-pages-blocks-and-endurance.md). The next lesson contrasts electronic NAND access with the HDD's mechanical positioning and introduces program/erase endurance. Continue only after the four independent gates above are satisfied. The next instructional file is a planned curriculum destination until developed.
