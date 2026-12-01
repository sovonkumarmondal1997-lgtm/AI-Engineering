# 06 — Polling, Interrupts and Interrupt-Handling Intuition

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `07-Motherboard-Buses-Devices-and-System-Boot/`  
**Instructional version:** 1.0  
**Learning mode:** theory, paper-based event modeling, independent calculations and mastery verification.

[Module orientation](README.md) · [Learning notebook](learning-notes.md) · [Previous lesson: device controllers and MMIO](05-device-controllers-and-memory-mapped-io.md)

## 1. Introduction: how does software know that a device has finished?

Suppose a program asks a storage device to retrieve data. The CPU (central processing unit) can submit the request quickly, but the device may require additional time to obtain the data. The CPU cannot conclude that a result is ready merely because the request was submitted. It needs a reliable way to find out whether the controller has completed the operation. The same problem arises when a network interface receives a packet, a USB (Universal Serial Bus) host controller finishes a transfer or an accelerator completes a command.

There are two important approaches. **Polling** means repeatedly checking whether a condition has become true. **Interrupt-driven I/O** (input/output) means the device or another event source requests processor attention through a platform notification mechanism. Both can lead software to the same result. They differ primarily in how the software discovers the event and how CPU time and latency are affected.

A useful analogy is checking a parcel delivery tracker periodically versus receiving a delivery notification. Neither action transports the parcel. Both communicate information about its status. The analogy is limited: a computer interrupt has specific hardware and operating-system responsibilities, and the status source may require ordering, synchronization and acknowledgement. A notification is neither the payload itself nor universal proof of successful completion.

This lesson builds on the fictional EduIO-v1 controller from lesson 05. You will trace its status, compare two notification strategies with explicit timing assumptions, understand the role of the operating system (OS), and recognize the trade-offs engineers make when designing systems with many device events. You will not generate, configure or intercept real interrupts.

## 2. Prerequisites and learning objectives

| Prerequisite | Required recall | Entry check |
|---|---|---|
| Module 00 | Safety, evidence and mastery | Why can a paper model not be labeled an observation of hardware? |
| Module 02 | Bits, binary, hexadecimal and units | Convert binary 10 to decimal; how many microseconds are in 1 ms? |
| Module 03 | Registers, state and signals | Distinguish a stored status bit from a transient signal. |
| Module 04 | CPU execution, clocks and time | Explain why time spent checking a device consumes CPU resources. |
| Modules 05–06 | RAM, storage, data availability versus persistence | Is a completed read into RAM proof of a durable storage write? |
| Lesson 02 | Request, response and completion | Is accepting a request the same as finishing its operation? |
| Lesson 04 | USB host-managed transfers | Does a USB interrupt transfer necessarily directly signal a CPU? |
| Lesson 05 | MMIO (memory-mapped I/O), EduIO register map | Decode STATUS values 0, 2 and 1; what does ACK change? |

Attempt the entry checks before reading the following explanation. The expected responses are: paper evidence is synthetic or calculated, not OBS; binary 10 is 2 and 1 ms is 1,000 µs; registers retain defined state while signals communicate indications; checking requires CPU work; data in RAM is not proof of persistent storage; request acceptance and completion may differ; USB interrupt transfers are host-scheduled; STATUS 0 means idle/acknowledged, 2 means busy, 1 means done, and ACK clears DONE and the pending event without clearing payload bytes. Remediate any uncertain prerequisite before continuing.

By the end, independently:

1. Explain polling, periodic polling, busy waiting, interrupts and the distinction between notification and data movement.
2. Draw complete polling and interrupt-driven device workflows, including submission, completion, result validation and acknowledgement.
3. Interpret the EduIO-v1 status bits and pending-event flag in both modes without changing the controller contract.
4. Derive detection delay, check count, total CPU checking/handling work and simple utilization estimates with consistent units.
5. Explain interrupt routing, vectors, message-signaled interrupts, masking, coalescing and deferred work at an introductory level.
6. Compare notification strategies for sparse and frequent events, stating assumptions and limitations rather than universal rankings.
7. Identify a delayed or missing notification and explain why a timeout/error-handling policy is necessary, without performing a hardware experiment.

| Depth | Current scope |
|---|---|
| M — master now | Both event traces, timing and CPU work calculations, acknowledgement, appropriate use cases, safety and evidence integrity |
| I — introductory | Interrupt controller, vector, MSI/MSI-X, masking, shared interrupts, coalescing, deferred work and hybrid notification |
| D — deferred | Handler implementation, actual register operations, interrupt affinity/priority, scheduling algorithms, exact latency analysis, kernel programming and device-specific recovery |

## 3. Safety, evidence and notation

All actions in this file are **paper-only**. Use a notebook or text diagram; no software installation, hardware access, privileged operation or device experiment is required. Do not issue actual MMIO reads/writes, generate interrupts, alter IRQ settings, install drivers or kernel modules, configure affinity, modify firmware, boot order, security keys, Secure Boot or TPM, access physical memory, change power/cooling settings, disassemble equipment, stress hardware or deliberately create device failures. Do not reboot for this exercise. No unfamiliar devices or electrical measurements. A timeout or lost event is only a fictional scenario; do not try to reproduce it on a real system.

Optional observations elsewhere in this module must use approved existing tools in ordinary user mode: at most one inventory pass per tool and one repeat to confirm a non-sensitive field, under two minutes per attempt and under 15 minutes overall. Stop at a permission error, abnormal heat, smell, noise, instability, security warning or unexpected prompt; do not attempt repairs. Follow device owner/IT guidance. Do not record full machine reports or sensitive identifiers, paths, network details, recovery keys or proprietary settings. Paper alternatives have equal assessment value here. Keep notes small (suggested total under 5 MiB).

| Label | Meaning |
|---|---|
| SYN | Supplied synthetic fixture or example |
| CALC | Result derived under stated assumptions |
| VENDOR | Genuine published specification for a named product |
| OBS | Actual learner observation |
| UNKNOWN | Not reported, unsupported or unverified |
| DOC | Documentation-supported mechanism |

All controller values, timings and event rates in examples are SYN; derived answers are CALC. Neither a paper calculation nor a reference model is evidence of actual hardware latency. If a real device characteristic is not known, label it UNKNOWN. The learner's notes must distinguish predicted results, documented mechanisms and actual observations. No learner score is prefilled.

Time is represented by `t` measured from a stated origin. `s` is second, `ms` is millisecond and `µs` is microsecond; 1 s = 1,000 ms = 1,000,000 µs; 1 ms = 1,000 µs. `ns` is nanosecond; 1 µs = 1,000 ns. CPU work time is time spent executing the defined task, not necessarily elapsed wall time. Unless a synthetic model explicitly stipulates continuous execution, time consumed by the CPU and time passed on a clock are different quantities. Arrows indicate the named direction of a request, event or data movement, not a guarantee of separate physical wires.

## 4. The device-completion problem

### 4.1 Separate the control path, data path and notification path

A driver is software that manages the device interface on behalf of the OS. A controller is hardware logic that performs operations using that interface. A single request can produce several distinct activities: software submits metadata or a command; hardware performs work; a result becomes available; software discovers the result; software validates and handles it; the device's completion state is acknowledged as required. These activities need not be instantaneous or occur on one processor core.

```text
Control:       application -> OS/driver -> controller (submit request)
Device work:   controller <-> device / authorized memory (payload movement)
Notification:  driver checks status OR controller requests CPU attention
Handling:      CPU/OS/driver validates result -> process or defer -> acknowledge
Application:   result made available under OS/driver contract
```

The notification path is the focus of this lesson. Lesson 07 covers the payload transfer through direct memory access (DMA). It is possible to poll for a DMA completion, or to receive an interrupt about it. DMA describes how data moves; polling and interrupts describe ways of discovering events. They are not mutually exclusive alternatives to DMA.

A real controller may expose status registers, completion queues or a combination of interfaces. A status bit can indicate busy, done, error or some other device-defined condition. The driver must interpret it according to the relevant device contract; no universal register address, bit numbering or acknowledgement behavior exists.

### 4.2 Event vocabulary

| Term | Meaning at this level | Distinction |
|---|---|---|
| Submission | Software requests work | Not completion |
| Completion | Device reaches the defined completion state | May be success or error on real devices |
| Visibility | Completion can be observed through the defined interface | May require synchronization in real systems |
| Detection | Software discovers the event | Can occur later than completion |
| IRQ | Interrupt request, a notification signal or message | Not the transferred payload |
| Handler | Software associated with servicing an interrupt | Not the controller hardware |
| Acknowledgement | A defined action that services or clears event state | Not necessarily a new transfer |
| Deferred work | Additional processing scheduled beyond initial handling | Not necessarily finished at notification time |
| Timeout | Defined limit on waiting for a result | Not proof that hardware is broken |

For this lesson, a successful completion and visibility occur simultaneously in the synthetic controller. In real systems, the status visibility, ordering and buffer ownership rules must be established before a result is used. A notification can be delayed by routing, masking or scheduling; a device may report multiple completions in one notification, and some events may report errors rather than data availability.

## 5. Polling: the CPU checks for a condition

### 5.1 Mechanism

Polling asks the device interface whether the operation is complete. If not, the driver checks again at a later opportunity. This may mean a tight loop or a periodic scheduled check. A tight loop spends CPU time repeatedly examining state; it may also generate substantial traffic to the device. A periodic strategy can leave the CPU available for other work or an idle state between checks, though scheduling and wake-up overhead are possible. Do not equate every polling method with continuous spinning.

The following is a conceptual flow, not executable pseudocode or a hardware access procedure:

```text
             [Submit request]
                     |
             [Check completion state] <---+
                     |                     |
              Is result ready? -- No --> [Wait/check again]
                     |
                    Yes
                     |
            [Validate / handle result]
                     |
            [Acknowledge as defined]
                     |
               [Continue work]
```

In the EduIO model, a STATUS read is explicitly side-effect free. A poll before completion returns BUSY, and a poll after completion returns DONE until ACK. That does not authorize polling arbitrary real registers: a real read might consume data, clear a bit or have other effects. In a real system, a timeout or defined bounded wait prevents indefinite waiting. The driver's error path is not specified by EduIO; our paper traces end at the successful ACK or mark the hypothetical timeout as unresolved.

### 5.2 Types of polling

| Method | Behavior | Cost/latency implications |
|---|---|---|
| Busy polling | Repeated checks without a long sleep | May discover quickly; can occupy substantial CPU capacity |
| Periodic polling | Checks on scheduled intervals | Lower check frequency; event may wait until next check |
| Bounded polling | Checks within a defined budget or time limit | Prevents endless waiting; recovery still depends on the contract |
| Adaptive/hybrid polling | Changes strategy with workload or after an event | Can balance overhead and latency; adds policy complexity |

The period between polls is not the CPU cost of each poll. A 1 ms schedule with 20 µs of checking per interval leaves time between checks in this simplified accounting. A continuous busy-wait loop may instead consume almost a full CPU context even if each individual read is inexpensive. Actual cost also depends on memory/interconnect behavior, scheduling and implementation. The examples specify check work explicitly rather than infer it from the period.

## 6. Interrupt-driven I/O: the device requests attention

### 6.1 Functional mechanism

An interrupt is a way for a source to request processor attention to an event. An IRQ may be represented by an electrical signaling mechanism or a message; the platform routes it to an appropriate CPU execution context. The OS associates the event with software that can service it. In this description, the CPU can execute unrelated work or remain idle while the device performs an operation. It does not have to continuously check that device.

```text
 CPU/driver             Controller/device       Platform IRQ machinery
     |  submit request ------>|                          |
     |                        | performs device work     |
     | other work / idle      |                          |
     |                        | completion -> event ---->|
     |<----------------------- routed notification ------|
     | handler validates status/result                    |
     |  ACK when appropriate ->|                          |
     | resume / schedule deferred or other work          |
```

The drawing is a logical interaction, not a universal physical or timing diagram. Hardware and OS behavior determines when the processor takes an interrupt and how its execution context is preserved. The relevant interrupt handler can identify whether the event belongs to its device, inspect the required state, handle urgent work and arrange follow-up processing. After handling, the CPU may resume interrupted execution, enter another kernel path or run other work according to OS policy. It is not necessary for all cores to stop when one context services a device event.

### 6.2 Interrupt controller, vector and routing

An interrupt controller is platform logic that receives or represents interrupt requests and supports routing and delivery. A vector is an architecture/OS-defined identifier used in dispatching an interrupt to appropriate handling logic. At this level, think of a vector as an event-dispatch label, not a RAM address or a device's physical connector. The architecture may use additional identifiers and translation. Some platforms have several interrupt-controller components, and delivery can be mediated by virtualization or interrupt remapping; implementation details are deferred.

Routing determines the CPU context eligible to receive the request. Masking can temporarily prevent or defer delivery according to the platform and source. A pending event may be retained while masked, but that depends on the mechanism. Do not assume that every masked event is lost or that all events are automatically replayed. Shared interrupt mechanisms may require software to identify the contributing device; a message-based mechanism can use separately assigned vectors. The exact priorities and timing are outside this lesson.

### 6.3 Line-based and message-signaled interrupts

A traditional device interrupt can be associated with a physical signal, or a logical line mechanism. An edge-triggered mechanism responds to a transition; a level-triggered mechanism represents an asserted condition. A level-associated source may need to be cleared before notification stops. These are introductory intuitions; real acknowledgement and controller operations are not interchangeable.

PCI Express supports Message Signaled Interrupts (MSI) and MSI-X, a more flexible extended mechanism. Instead of requiring a dedicated external interrupt wire per event, the device communicates a configured interrupt request using a special memory-write transaction routed by the system. This transaction is a notification, not a normal application buffer write. MSI-X provides facilities for more flexible vector assignment and individual masking. The actual count of supported and allocated vectors depends on the device and platform. Do not attempt to configure vectors or inspect privileged IRQ settings.

The USB interrupt transfer type from lesson 04 is a different abstraction. A host schedules the endpoint's transfer opportunities. A USB host controller may separately notify the CPU about its work. Thus USB endpoint transfer classification, PCIe MSI, hardware interrupt delivery and OS handler execution refer to different layers.

### 6.4 Acknowledgement, deferral and coalescing

Acknowledgement is device- and platform-dependent. Clearing the device's completion condition and signaling end-of-interrupt (EOI) to an interrupt controller may be distinct operations. A CPU can accept an interrupt while the device still reports work. A device may maintain several completion entries that must be serviced in order to clear its event condition. Do not infer a universal sequence of clearing, masking, unmasking and EOI. EduIO uses just one ACK command to clear its own DONE and pending flags; no platform EOI is modeled.

A handler often performs a small immediate part of the work and arranges later processing (for example through a threaded handler or other deferred mechanism). The deferred portion may be scheduled later and may have different execution constraints. Time of initial notification is not the time of full data processing or application readiness. This matters when comparing CPU costs: a fair comparison includes the same category of work in both paths.

Coalescing means combining or delaying event notifications so that a CPU can service multiple completed operations in one handling episode, subject to device and software policy. This can reduce notification rate and amortize fixed overhead, but the first completed item in a group may wait longer. A group can include multiple events, and a handler can also run and find no relevant completion (for example on a shared or stale notification, depending on the implementation). One interrupt does not universally equal one I/O operation.

### 6.5 Compare both mechanisms

```text
Polling                    Interrupt-driven completion
CPU start                  CPU start + notification configured
CPU read STATUS             CPU runs other work / may sleep
CPU read STATUS ...         device completes transfer
CPU sees DONE               IRQ event -> interrupt controller -> CPU/OS
CPU process + ACK           handler checks DONE, process/defer, ACK
```

The important difference is whether software repeatedly asks for the condition or receives an event that prompts checking. In both cases, software must understand the completion contract and handle the result. In EduIO, neither repeated STATUS checks nor the IRQ notification itself copies payload bytes. The controller performs the copy at the stipulated completion event. Both modes eventually reach the same final buffer if the identical request completes successfully and the result is acknowledged.

## 7. Shared EduIO-v1 model and fixture G

This is the exact controller from lesson 05, not new hardware. Only full aligned 32-bit register transactions are defined in the fictional 16-bit byte-addressable CPU physical space. RAM spans 0x0000–0x7FFF; MMIO resource spans 0x8000–0x800F. The addresses are paper labels, never access instructions. The same 16 source bytes are read-only: `10 20 30 40 50 60 70 80 90 A0 B0 C0 D0 E0 F0 01` (hexadecimal). Every destination buffer starts at zero in each fresh fixture.

| Register | Offset | Address | Model semantics |
|---|---:|---|---|
| STATUS | +0x0 | 0x8000 | read only: bit 0 DONE; bit 1 BUSY; other bits zero; reads have no side effects in this model |
| DEST | +0x4 | 0x8004 | read/write: RAM destination base, aligned to four bytes; must be entirely inside modeled RAM |
| LEN | +0x8 | 0x8008 | read/write: transfer length in bytes; allowed values 4, 8, 12, 16 |
| CMD | +0xC | 0x800C | write-only: 1=START; 2=ACK; others invalid |

The controller begins idle (STATUS=0), DEST/LEN unset and no pending event. Configuration precedes START; START is allowed only with valid parameters, while idle and with no pending DONE. START sets STATUS=2 (BUSY=1, DONE=0); the stipulated completion copies LEN bytes into RAM, sets STATUS=1 (BUSY=0, DONE=1) and raises one pending IRQ only if interrupt mode is enabled. ACK when DONE clears both DONE and the pending event without changing payload. No second transfer occurs. No arbitrary configuration changes while active, invalid commands or new registers are needed. The notification mode is specified by the fixture, not by an invented interrupt-enable register.

| Phase | STATUS (decimal) | BUSY | DONE | Pending in polling | Pending in IRQ mode | Buffer state |
|---|---:|---:|---:|---|---|---|
| Reset / valid setup | 0 | 0 | 0 | no | no | zero initially |
| START / active | 2 | 1 | 0 | no | no | zero, not ready |
| Completion | 1 | 0 | 1 | no | yes | copied data, ready in model |
| STATUS read after completion | 1 | 0 | 1 | no | yes | unchanged |
| ACK | 0 | 0 | 0 | no | no | retained |

Notice that a pending interrupt flag is a state of the model, not proof that the CPU has already run a handler. In IRQ mode, the flag becomes true at completion and stays true until ACK; in polling mode it is always false. The STATUS read checks DONE without acknowledging it. After ACK the status value is the same as before START, but the RAM payload has changed. The initial and acknowledged states therefore have the same STATUS but different histories.

### 7.1 Fixture G inputs and assumptions

The guided fixture G provides DEST=0x0100 and LEN=8, so the inclusive end is 0x0100+8−1=0x0107. The address 0x0100=256 is four-byte aligned (256 mod 4=0), LEN is permitted, and the entire interval lies in RAM. The eight bytes written at completion are `10 20 30 40 50 60 70 80`. This data movement and source integrity do not depend on the notification strategy. The simplified model makes data visible at completion; it does not simulate partial transfers or hardware cache ordering.

| Parameter | Polling route (SYN) | Interrupt route (SYN) |
|---|---|---|
| START time | 0 ms | 0 ms |
| Device completion time | 3.4 ms | 3.4 ms |
| Completion visibility | Immediate at completion in model | Immediate at completion in model |
| Check/notification schedule | Poll at 0, 1, 2, 3, 4 ms | Handler notification begins at 3.45 ms |
| CPU work | 20 µs per check | 30 µs for defined handling work |
| ACK | At 4.1 ms (supplied) | By 3.48 ms in simplified model |
| Common setup/result processing | Excluded from notification-cost comparison | Excluded from notification-cost comparison |

The first poll at t=0 is after START at the same modeled timestamp; ordering is explicit. Poll timestamps represent the observation/check-start times used by the roadmap. At t=4 ms the driver begins the check that sees DONE. The interrupt handler's notification start is used as its detection time; the handler confirms DONE as part of its work. We compare detection/notification time, not end-to-end processing. Do not infer total request latency from the isolated CPU cost figures. Actual device completion time is an input, not derived from poll count, data size or interrupt handling.

## 8. Mathematical foundations: time, delay and CPU work

### 8.1 Unit conversion and event timestamps

To subtract two times, express both in the same unit. For example, 3.4 ms = 3,400 µs and 3.45 ms = 3,450 µs. The difference is 50 µs = 0.05 ms. Comparing 30 µs to 0.6 ms without converting can produce a factor-of-1,000 mistake.

Let `t_start` be operation start, `t_c` the time completion becomes visible under our assumptions, and `t_d` the first qualifying detection/notification time. All timestamps have a common origin. Detection delay is

$$
D=t_d-t_c.
$$

The delay must be nonnegative when the notification refers to the same completed operation. If a trace appears to observe this completion before it exists, inspect event ordering, timestamp definitions and evidence scope; do not simply accept the negative value. The elapsed time from submission to detection is `t_d − t_start`, not `D`. Handler CPU work may occur after detection, and full application-visible completion may occur later still.

### 8.2 Poll count and first visible completion

Consider an ideal scheduled polling sequence at `t_0`, `t_0+T`, `t_0+2T`, ... where `T>0` is the period. Assume the check starts at its listed time, completion is immediately visible, and completion is ordered before the check at equal timestamps. For `t_c ≥ t_0`, the first poll index `k` (starting at zero) is the smallest nonnegative integer for which `t_0+kT ≥ t_c`. The ceiling function, written `ceil(x)`, rounds x upward to the nearest integer, leaving integers unchanged.

$$
k=\left\lceil\frac{t_c-t_0}{T}\right\rceil,\qquad t_d=t_0+kT,\qquad N=k+1.
$$

`N` is the number of checks including the initial and successful checks. If completion precedes the first scheduled poll, the first poll may detect it immediately; the simple formula above assumes it does not precede `t_0`. If the list is finite and ends before completion, there is no successful detection in that window. Never round to the nearest poll or count only the unsuccessful checks. Use the explicit schedule for irregular polls. At coincident timestamps, the ordering rule matters: a check before completion at that instant may observe BUSY and need another check.

Under the periodic, immediate-visibility and completion-before-tied-check assumptions, `0 ≤ D < T` for `t_c ≥ t_0`. For a uniformly distributed event phase within a polling interval, ideal mean delay is T/2. Intuitively, the remaining time to the next check is uniformly spread from near zero to near T, and its midpoint is T/2. This is not a statement about all devices or workloads. Phase-correlated events, delayed scheduling, cost of reads or non-immediate visibility can change the distribution. An exact-boundary event ordered after a poll can wait a full additional period.

### 8.3 CPU notification cost

Let `c_p` denote CPU work per polling check, measured in µs/check. If N checks have the same cost and do not overlap on one CPU context, total CPU checking work is

$$
C_p=N\times c_p.
$$

Let `c_h` denote the specified handler CPU work per notification. For one notification, `C_i = c_h`. These are work quantities, not necessarily detection delays or wall-clock durations. If the handler runs without preemption and the only counted work is the specified handler duration, its end time is start plus duration, but this requires an extra assumption. Do not assign ACK or full service-completion timestamps when they are not supplied or derivable from explicit assumptions.

For an ideal periodic strategy that remains active indefinitely with period T and constant work cost c per check, compare cost and period in the same units: the work fraction of one CPU is c/T, provided checks are schedulable and no other costs are included. At a 1 ms period and 20 µs/check, the long-run ideal fraction is 20/1,000=0.02, or 2%. This is not the same as 100 µs of check work divided by a particular finite transaction's elapsed time; choose the appropriate interval and state it. It also does not model busy waiting between checks.

### 8.4 CPU work for a stream of events

Let λ (lambda) be the number of notifications per second, and c the CPU seconds consumed per notification. Their product is CPU seconds of work per elapsed second. Relative to one fully available CPU context, the simplified work fraction is

$$
U=\lambda c,\qquad \text{percentage}=100U.
$$

This assumes additive work, a steady rate over the comparison window, and no uncounted processing, scheduling or overlap. A result greater than one CPU-second per second is not physically feasible on one CPU context with the assumed constant cost: the ideal demand exceeds its capacity. Queueing, dropped work or a different execution arrangement may follow; the arithmetic does not establish which. For multiple cores or logical contexts, report the denominator and shared-resource limitations; a hardware thread is not necessarily equivalent to an independent core. Do not assume ideal linear scaling.

## 9. Worked timing example — fixture G (SYN / CALC)

### 9.1 Polling route

The controller starts at t=0 ms. Completion becomes visible at 3.4 ms. Check at t=0,1,2,3,4 ms. The first four checks occur before completion, so each returns STATUS=2; the fifth occurs after completion and returns STATUS=1. The pending flag stays false because interrupt mode is disabled.

```text
Time (ms)    Device state / event        Poll / software event
0            START -> BUSY               read 2 (after START)
1            BUSY                        read 2
2            BUSY                        read 2
3            BUSY                        read 2
3.4          completion -> DONE          not yet detected
4            DONE                        read 1; detection begins
4.1          ACK -> idle                 supplied ACK timestamp
Detection delay: 3.4 ms -> 4 ms = 0.6 ms.
```

The timeline is schematic, not to scale; the delay is from 3.4 to 4 ms. The exact step table below governs interpretation.

| Step | Abstract event | STATUS | IRQ pending | buffer (first 8 B) |
|---|---|---|---|---|
| 0 | Reset, idle | 0 | no | 00 00 00 00 00 00 00 00 |
| 1 | CPU config DEST/LEN | 0 | no | unchanged |
| 2 | CPU START | 2 | no | unchanged |
| 3 | CPU polls at 0,1,2,3 ms | 2 | no | unchanged |
| 4 | Device completes at 3.4 ms | 1 | no | 10 20 30 40 50 60 70 80 |
| 5 | CPU polls at 4 ms | 1 | no | same, now ready for use under model |
| 6 | CPU ACK at 4.1 ms | 0 | no | same |

First identify `t_d = 4 ms`. The detection delay is 4 − 3.4 = 0.6 ms = 600 µs. Check count is five, not four, because t=0 counts and the successful check counts. Using the formula, k=ceil(3.4/1)=4 and N=4+1=5. CPU checking work is 5 × 20 µs = 100 µs = 0.1 ms. The ACK timestamp is stipulated at 4.1 ms. It is not obtained by adding the sum of all CPU checks to the final poll. Several checks occurred earlier. The supplied time between detection and ACK is 0.1 ms, but that is not independently derived from the CPU cost model.

### 9.2 Interrupt route

Start a fresh fixture with the same initial state and parameters. No continuous polling is required in this route; the CPU may execute other work or sleep. At t=3.4 ms the controller completes, copies the same eight bytes, sets DONE and raises one pending interrupt. Notification handling begins at t=3.45 ms, when the model counts detection. The handler validates the DONE condition and result as defined; it ACKs by t=3.48 ms. Its specified handling work is 30 µs excluding common setup/result work for the comparison. The model simplifies the ordering; no extra notification or second transfer occurs.

```text
Time (ms)   0                   3.4       3.45      3.48
            |                    |          |          |
Device:     START --- BUSY ----- DONE ---------------- ACK by
IRQ:        no pending           pending --- handled -- cleared
CPU:        other work / idle               handler work
                                 |<-50 µs-->|<-30 µs->|
```

| Step | Abstract event | STATUS | IRQ pending | Buffer (first 8 B) |
|---|---|---:|---|---|
| 0 | Reset, idle | 0 | no | 00 00 00 00 00 00 00 00 |
| 1 | CPU config DEST/LEN | 0 | no | unchanged |
| 2 | CPU START | 2 | no | unchanged |
| 3 | CPU may do other work or sleep | 2 | no | unchanged |
| 4 | Device completes at 3.4 ms | 1 | yes | 10 20 30 40 50 60 70 80 |
| 5 | Notification/handler at 3.45 ms, checks DONE | 1 | yes | same, ready under model |
| 6 | ACK by 3.48 ms | 0 | no | same |

Detection delay is 3.45 − 3.4 = 0.05 ms = 50 µs. The stipulated handler CPU cost is 30 µs = 0.03 ms. In this simplified fixture the notification start plus 0.03 ms equals 3.48 ms, consistent with the supplied ACK boundary. This is not a general rule for real IRQ acknowledgement. In particular, common result processing is not quantified; do not add or subtract unspecified work to claim a real end-to-end duration.

### 9.3 Compare the results fairly

| Quantity | Polling | Interrupt |
|---|---:|---:|
| Device completion | 3.4 ms | 3.4 ms |
| Detection/notification begins | 4 ms | 3.45 ms |
| Detection delay | 0.6 ms (600 µs) | 0.05 ms (50 µs) |
| CPU notification work | 100 µs | 30 µs |
| ACK timing | 4.1 ms supplied | by 3.48 ms supplied |
| Payload | 10 20 30 40 50 60 70 80 | 10 20 30 40 50 60 70 80 |
| Final STATUS / pending | 0 / no | 0 / no |

CPU work difference is 100−30=70 µs; relative to polling, the modeled reduction is 70/100 ×100%=70%. Detection delay difference is 600−50=550 µs; ratio of the delays is 600/50=12. These comparisons apply only to this synthetic event with its specified costs, interval and routing. They do not mean the storage device was twelve times faster; the device completion time is identical. They do not mean every interrupt mechanism saves 70% of CPU time. The measured quantity has a deliberately narrow boundary.

Independent verification: convert all values to integer microseconds (completion 3,400, checks 0/1,000/2,000/3,000/4,000, notification 3,450, supplied ACK 4,100 and 3,480). Find the first check not earlier than 3,400. Subtract timestamps, then independently sum five costs of 20. Compare the status and payload tables; no check or IRQ before completion is allowed to report this operation's DONE. Source bytes never change, and ACK does not copy or zero the buffer.

## 10. Worked independent variation — case I and additional cases

### 10.1 Case I: longer poll interval and different handler cost

Predict before reading the solution. The independent lab later uses a fictional SoC platform with the same EduIO contract. Here only its notification example is examined. DEST=0x0200, LEN=12, completion t=6.1 ms, polls at 0,2,4,6,8 ms costing 15 µs each. Interrupt acceptance t=6.2 ms, handler work 40 µs. Common setup/processing excluded. ACK follows confirmation in each route; exact ACK time is **not specified**. Calculate interval, detection delays, check count and work cost, and draw both traces.

| Event | Time | Polling status / pending | IRQ route state |
|---|---|---|---|
| START, initial poll if polling | 0 ms | 2 / no | 2 / no |
| Polls | 2,4,6 ms | 2 / no | 2 / no; no polling stipulated |
| Completion | 6.1 ms | 1 / no | 1 / yes |
| Notification acceptance | 6.2 ms | 1 / no (not yet detected) | handler verifies DONE; pending yes |
| Successful poll | 8 ms | 1 / no at check | earlier handler has started; later state depends on ACK |
| ACK (separate in each route) | After confirmation, exact time unknown | 0 / no | 0 / no |

This table compares separate runs; do not interpret the final row as simultaneous across routes. The IRQ route at 8 ms is not given an exact state because its ACK timestamp is unspecified. Buffer interval is 0x0200–0x020B; twelve copied bytes are `10 20 30 40 50 60 70 80 90 A0 B0 C0`. The first successful poll occurs at 8 ms; delay 8−6.1=1.9 ms=1,900 µs. There are 5 checks; work 5×15=75 µs. IRQ delay 6.2−6.1=0.1 ms=100 µs; work 40 µs. If one adds 40 µs to 6.2 ms one obtains 6.24 ms, but this is only a conditional uninterrupted-work end-time illustration, **not the supplied ACK time or a claim that all handler work has finished by then**. Record ACK after confirmation with timestamp UNKNOWN.

### 10.2 Boundary and finite-schedule cases

Suppose a new periodic model checks at 0,1,2,3 ms, with completion at exactly 2 ms, and the event is ordered before the poll at the tied timestamp. Polls at 0 and 1 return BUSY; poll 2 returns DONE. N=3, D=0. If the tied check is ordered before completion instead, it returns BUSY, and poll 3 detects DONE. N=4, D=1 ms. The event time did not change; only the ordering did. A finite schedule ending at 1 ms cannot detect completion at 2 ms; delay is UNKNOWN in that observed window, not zero or negative. These cases explain why the time origin and ordering convention are necessary.

For a schedule with nonuniform gaps at 0,0.5,1.7,4.0 ms and completion at 1.8 ms, enumerate checks instead of forcing a periodic formula. First qualifying check is at 4.0 ms, N=4, D=2.2 ms. If costs are respectively 10,12,8,15 µs, total check work is 45 µs, not N times an arbitrary average unless that average is correctly defined. All values are paper calculations, not scheduler guarantees.

### 10.3 Frequent event stream

Assume 10,000 notifications per second, each requiring 30 µs CPU handler work, and one CPU context for accounting. Convert 30 µs to 30/1,000,000 = 0.000030 s. Product: 10,000 × 0.000030 = 0.3 CPU seconds per elapsed second, or 30% of one CPU context under ideal additive assumptions. This does not count payload handling, other work or scheduling costs. If the rate were 40,000/s at the same cost, demand would be 1.2 CPU seconds/s = 120% of one CPU context. The assumption that it all executes on that context at the stated rate would be infeasible.

As a separate synthetic batching example, suppose 10,000 completions per second are grouped into exactly 10 completions per notification, and each notification has 30 µs fixed overhead plus 2 µs per completion. Without grouping, fixed work=10,000×30 µs=300,000 µs/s and variable work=10,000×2 µs=20,000 µs/s, combined 32% of one context. With groups of ten, notification rate=1,000/s; fixed work=30,000 µs/s plus the same 20,000 µs/s variable work, combined 5%. This is an ideal average-cost model, not a guarantee that real interrupts can batch this way. The first event in a batch may wait for others or a timer; latency is not derivable from group size alone. A timeout or event arrivals can yield partial batches. Batching here represents general devices, not extra EduIO-v1 queue functionality.

## 11. Engineering trade-offs and real-world relevance

| Decision dimension | Polling | Interrupt-driven | Hybrid or batching |
|---|---|---|---|
| Sparse events | Many checks may find nothing | CPU can avoid repeated checks | May switch to events while idle |
| Sustained frequent events | Can amortize work if results accumulate; busy polling uses dedicated CPU | High IRQ frequency may incur substantial overhead | Can handle groups after notification |
| Detection latency | Depends on check spacing, scheduling and visibility | Depends on routing, masking, scheduling and device policy | Can trade extra waiting for throughput |
| CPU cost | Depends on checks, waiting and polling strategy | Depends on notification rate, handling and deferred work | Depends on mode changes and batch size |
| Power / energy | Busy loops may prevent idle; periodic checks can be cheaper | May permit idle, but wakeups have costs | Policy balances work and idle opportunities |
| Complexity | Basic loop intuitive; correct timing/error handling still needed | Requires event routing and lifecycle coordination | More tuning and state management |

These are qualitative engineering considerations, not measured results. A high-throughput network application may dedicate a CPU context to busy polling if the workload and latency target justify the resource cost. Event-driven processing can save checking for infrequent storage completions. Linux's NAPI (New API networking mechanism) illustrates a hybrid: an event can cause polling to be scheduled to service available work, with interrupt mitigation coordinated by the driver. The actual configuration and behavior are implementation-specific. Do not try to change NAPI, IRQ affinity or device settings. No universal conclusion that one method is faster or cheaper follows from these examples.

For AI infrastructure, accelerator command queues, network receive paths and storage reads can all involve completion handling. Training systems can become limited by input pipelines rather than arithmetic throughput. A service may show high CPU usage because of completion processing or polling, but utilization alone does not prove its cause. Consider workload, measured notification rate, CPU time, memory/interconnect traffic, latency distribution, error indicators and software configuration with comparable measurement boundaries. Detailed performance measurement belongs to later modules. A GPU command submitted asynchronously by a host application is not necessarily implemented using a particular IRQ mechanism. Synchronous and asynchronous APIs describe when control returns to the caller and how results are exposed, not the underlying device notification implementation. An asynchronous API can be backed by polling, interrupt handling or a combination.

A robust design must consider failure and progress: a completion may be delayed, an interrupt may be masked or not delivered, or a device may report an error. Software must follow the defined recovery policy rather than wait forever or blindly repeat commands. A timeout means the specified progress condition was not met by a deadline; it is not proof that the device is broken. Never ACK a BUSY EduIO controller, and never issue START while BUSY or DONE is pending. Real error handling requires device-specific state and safe recovery protocols, which are out of scope.

```text
Synthetic failure-analysis scenario (paper only)
START -> controller BUSY -> completion condition occurs
                           -> DONE, pending event (IRQ mode)
                           -> notification not observed by modeled deadline
                           -> software records unresolved notification
                              and follows defined status/recovery policy
No invented reset, no duplicate START, no fabricated successful ACK.
```

Masking does not imply lost notification in every architecture. A masked source may keep pending state and deliver later. A missed handler notification can coexist with a completed device operation, or the operation itself may not have completed. Different evidence supports different diagnoses. For EduIO the pending event is stipulated to persist until valid ACK, but the hypothetical delivery failure is outside its successful fixture timing; do not add a new controller failure-state register. In a real system the handler may need to distinguish error from success, validate ownership and avoid reading a buffer prematurely. Those policies cannot be inferred from the toy model.

## 12. Guided paper-based activities

Use only the existing learning notebook, a calculator if desired, and blank paper or text diagrams. Allocate about 20–30 minutes for the activities and additional time for independent questions. These are learning suggestions, not measured time or an enforced limit. All examples are SYN/CALC. No need to open a device utility. Record first attempts before revealing keys.

### Activity A — Draw the two complete workflows

Copy no diagram at first. Draw CPU/driver, controller, device work, RAM buffer, interrupt controller and handler as separate roles. In one drawing use repeated checks; in the other use a pending event and routed notification. Label START, completion, detection, validation/processing and ACK. Show which arrows are data, which are control, and which carry event information. Label any assumed routing as illustrative. Compare your drawing to sections 5–7. A correct diagram has no CPU copy loop implied by checking, no interrupt before completion for the successful fixture, and no ACK before DONE. Use different arrows or annotations to identify shared versus different work.

### Activity B — Independently trace fixture G

Create two separate paper records, reset initial state for each and hide the worked key. Include DEST/LEN values, valid interval, STATUS at each poll or handler, pending flag, exact payload and acknowledgement. Mark completion at 3.4 ms even when software does not detect it then. Derive detection time, delay and CPU work in µs, and compare to the supplied ACK boundary. Verify payload and source remain unchanged after ACK. Compare to section 9 only after prediction. Correct any row and explain its first divergence, not just the final answer.

| Time or sequence | Event | STATUS before / after | IRQ pending | Buffer state / readiness | Evidence label |
|---|---|---|---|---|---|
| ___ | Reset | ___ | ___ | ___ | ___ |
| ___ | Configure / START | ___ | ___ | ___ | ___ |
| ___ | Active period | ___ | ___ | ___ | ___ |
| ___ | Completion | ___ | ___ | ___ | ___ |
| ___ | Detection / check | ___ | ___ | ___ | ___ |
| ___ | ACK | ___ | ___ | ___ | ___ |

Expand the active period into individual check rows for polling. In the IRQ trace, a handler read is part of the stipulated work; do not invent extra pre-completion polls. Label all rows with the appropriate synthetic or derived classification.

### Activity C — Timing sensitivity and stream accounting

On paper, redo the G completion with a 0.5 ms period starting at zero and 20 µs/check. Predict the first qualifying check, N, delay and cost. Then redo it at a 2 ms period. Compare both with the original G path. Separately compute CPU notification work for 5,000 and 20,000 events/s at 30 µs/event. Check by converting to µs per elapsed second. Reference reasoning: 0.5 ms gives first detection 3.5 ms, N=8, delay 0.1 ms and work 160 µs; 2 ms gives first detection 4 ms, N=3, delay 0.6 ms, work 60 µs. At 5,000/s work is 150,000 µs/s = 15%; at 20,000/s it is 600,000 µs/s = 60%. The detection changes do not imply a change in device completion; handler costs remain independent assumptions. A longer poll period did not increase delay in the particular comparison between 1 and 2 ms because both schedules contain 4 ms. Only the distribution/bounds change under the given ideal assumptions.

### Activity D — Failure boundary and strategy selection

Draw the hypothetical delayed-notification case from section 11 without inventing a real interrupt experiment. Place device completion, event pending, missing observed notification and software deadline in order. Explain why an unresolved notification differs from a failed transfer; specify what evidence would distinguish them. Describe why safe driver-defined handling and timeouts matter. For a sparse event stream and a sustained high-rate stream, choose a plausible strategy and justify the CPU/latency/energy trade-off. There is no universal winner; your reasoning should identify relevant constraints. Keep all hypothetical results separate from observations.

## 13. Common misconceptions and corrections

| Misconception | Correct reasoning |
|---|---|
| Polling always means busy waiting | Periodic polling can yield CPU time between checks. |
| An interrupt moves the payload | It notifies; device and data paths are separate. |
| A successful START means DONE | Request submission and device completion differ. |
| A pending IRQ means the handler finished | Pending notification may precede handler execution. |
| Every IRQ is one completed transfer | Shared events, coalescing and queues may alter the mapping. |
| An interrupt stops every core | Delivery targets an appropriate CPU context; other cores need not stop. |
| Every IRQ has a dedicated physical wire | PCIe MSI/MSI-X use message-based notification. |
| USB interrupt transfer is a CPU IRQ | USB transfer classification and CPU notification are different layers. |
| Interrupts always win | Costs and latency depend on workload and policy. |
| Poll count excludes t=0 | Count all actual checks including initial and successful checks. |
| Handler work equals detection latency | Delay to notification and CPU service cost are different. |
| Average periodic delay is always T/2 | Requires uniform phase and ideal timing assumptions. |
| ACK always clears RAM | EduIO ACK clears DONE/pending only; real semantics vary. |
| A masked IRQ always disappears | Pending and delivery behavior are mechanism-dependent. |
| A timeout proves the device failed | It indicates missed progress deadline; cause needs evidence. |
| Asynchronous application API means interrupt-only hardware | API behavior and hardware completion mechanism are distinct. |

## 14. Independent knowledge assessment

Hide sections 15–16 reference reasoning until you finish. Show units, assumptions, diagrams and derivations. Record first attempt and corrections in the learning notebook. Do not rely on memorized values or fabricated observations.

| ID | Question |
|---|---|
| Q01 | Explain polling, periodic polling and busy polling in your own words. Why can their CPU costs differ? |
| Q02 | Draw and explain both event paths, separating payload movement, completion, detection, handling and ACK. |
| Q03 | Explain interrupt controller, vector, handler, MSI/MSI-X and why a USB interrupt transfer is not automatically a CPU IRQ. |
| Q04 | Trace EduIO STATUS and pending flag in both modes from fresh reset to ACK. What is retained in RAM? |
| Q05 | Recalculate fixture G, including each check, detection delays and notification CPU costs. Which timestamps are supplied? |
| Q06 | Recalculate case I with 6.1 ms completion, its 2 ms schedule and costs; include both routes and correct ACK evidence. |
| Q07 | For polls at 0,0.75,1.5,2.25,3 ms and completion at 1.6 ms, find first DONE, N, delay and work at 12 µs/check. IRQ at 1.65 ms, cost 25 µs: compare. |
| Q08 | Define T, k, N, and explain the periodic detection-delay bound and T/2 mean assumptions. At an exact tie, why does ordering matter? |
| Q09 | Compute ideal CPU work fraction for 10,000 notifications/s at 30 µs each. What does a demand of 40,000/s imply under the same model? |
| Q10 | Explain coalescing and deferred work. Calculate work for 4,000 completions/s grouped four per notification at 20 µs fixed cost plus 3 µs/completion. Compare one per notification. |
| Q11 | Draw a fictional delayed/masked event scenario, distinguishing completion and delivery. Explain timeout and safe error handling without inventing real operations. |
| Q12 | Compare sparse and sustained events; give one justified polling use case and one interrupt-driven use case. Does an asynchronous API prove which is used? |

## 15. Reference answers and correction guidance

Q01. Polling checks a condition repeatedly. A periodic schedule leaves gaps in which other work or idle may occur; a tight busy loop may consume almost all of a context and generate frequent traffic. Compare actual checking, waiting and scheduling work, not just interval length. If you treated all polling as spinning, redraw a timeline including the gaps.

Q02. In both routes submit a command, allow the device to complete, validate readiness and process/defer, then ACK under the contract. Polling inserts repeated reads; IRQ mode sends a notification through platform delivery, then handler checks state. Data moves in the separate controller-to-buffer path. A real handler may defer payload work; order and acknowledgement are device-specific. Correct any diagram that shows the interrupt itself transporting payload.

Q03. Interrupt-controller logic supports request delivery/routing; vector identifies a dispatch association; handler is software servicing the event. MSI and MSI-X communicate configured notification by messages rather than requiring a dedicated wire per event; MSI-X supports flexible vector handling. USB interrupt transfers are scheduled endpoint operations; CPU notification about controller work is separate. No real register access is required to demonstrate these distinctions.

Q04. Reset/config STATUS=0, pending no; valid START 2/no; completion 1/no in polling and 1/yes in interrupt mode; STATUS read unchanged; ACK 0/no in both. For G, bytes 10 through 80 as given remain in RAM and source unchanged. No additional copy follows ACK. Pending does not mean the handler already executed.

Q05. G polls at 0,1,2,3,4 ms produce 2,2,2,2,1. N=5, D=4−3.4=0.6 ms=600 µs, C=5×20=100 µs. IRQ D=3.45−3.4=0.05 ms=50 µs, work 30 µs. ACK at 4.1 ms and by 3.48 ms are supplied fixture timing, not inferred from adding all checking work. Device completion unchanged.

Q06. I polls 0,2,4,6,8 ms return 2,2,2,2,1. N=5; D=1.9 ms; cost 75 µs. IRQ delay 0.1 ms, work 40 µs. ACK follows status confirmation but exact time UNKNOWN. Destination 0x0200–0x020B and first 12 source bytes; pending only in IRQ route until ACK. If you inferred 6.24 ms as the ACK, remove that timestamp and state the conditional work calculation separately.

Q07. First check ≥1.6 is 2.25 ms; k=3, N=4; D=0.65 ms=650 µs. Work=4×12=48 µs. IRQ delay 1.65−1.6=0.05 ms=50 µs; work 25 µs. Same completion time, different detection and checking costs. No ACK time supplied. If an earlier poll is chosen, compare its timestamp to completion using integer µs.

Q08. T is the positive interval, k the zero-based successful-poll index, N=k+1 including t=0 when t0=0. For immediate visible completion at/after t0, on-schedule polling and completion-first ordering at equality, D lies in [0,T). Ideal uniform phase yields T/2. Reversing order at a tie may yield D=T. In a finite schedule with no detection, do not assign a delay.

Q09. 10,000×30/1,000,000=0.3 CPU s/s, or 30% of one context. 40,000×30/1,000,000=1.2, or 120% ideal demand, exceeding one context's capacity. Cannot infer actual throughput, queue behavior or utilization above physical capacity. Include workload scope and additive-cost assumptions.

Q10. Coalescing groups notifications; deferral schedules further processing later. Four thousand completions/s ×3 µs=12,000 µs/s variable cost. Four per notification means 1,000 notifications/s ×20 µs=20,000 µs/s fixed cost, total 32,000 µs/s=3.2% of one context. One per notification gives 80,000+12,000=92,000 µs/s=9.2%. This excludes all other costs and does not establish actual latency. Grouping can delay the first result. No group behavior is added to EduIO.

Q11. A model diagram must show START, completion, pending notification, absent observed delivery by deadline, then unresolved status and driver-defined error-handling policy. Completion may have happened without delivery. Masking need not lose events; mechanism matters. A timeout is a missing progress condition, not proof of failed hardware. No unsafe retry, forced reset, invalid ACK or real IRQ generation. Correct by separating the device state and CPU observation in the timeline.

Q12. Sparse events may favor notification to avoid useless checks. Sustained low-latency receive workloads may justify dedicated busy polling, or hybrid/batched handling to reduce fixed costs. Explicitly discuss CPU availability, detection latency, energy, traffic and workload variation. An asynchronous API does not determine hardware notification strategy. A claim that one method always wins needs correction with a counterexample.

## 16. Mastery and independent retest

Score 0 = unable/incorrect; 1 = with help or incomplete; 2 = independently correct and explained. Pending means not yet evaluated. Each of the following gates must be scored 2, with safety and evidence integrity cleared separately. No averaging away weak competencies. Use first attempts, corrections and fresh transfer evidence; no score is prefilled.

| Gate | Independent requirement | Status |
|---|---|---|
| M1 | Explain polling types, IRQ, handling, notification versus payload, and asynchronous API distinction | Pending |
| M2 | Draw both paths with device completion, routing/check, validation, ACK and correct EduIO state/payload invariants | Pending |
| M3 | Calculate checks, detection delays and CPU work for two fresh timelines, with correct units and ordering assumptions | Pending |
| M4 | Explain coalescing, deferred work, masking, timeout limits and one justified polling use case; compare notification costs fairly | Pending |
| M5 | Independently verify assumptions and calculations, label evidence honestly and obey paper-only safety | Pending |

### Fresh transfer cases (attempt before key)

Use two separate runs per case under EduIO-v1; initial state reset, valid DEST/LEN, same payload in both modes. Draw the timelines and calculate detection delay, check count, CPU work and final status/pending. ACK follows confirmation in each route; exact timestamp unspecified. No notification observed before completion. Assume completion visible immediately and check-start times exact; if equal, completion before check. The cases are independent supplemental SYN fixtures, not replacements for official G or I.

| Case | DEST, LEN | Completion | Poll schedule, cost | IRQ notification begins, cost |
|---|---|---|---|---|
| V1 | 0x0300, 4 B | 2.7 ms | 0,1,2,3 ms; 18 µs/check | 2.76 ms; 35 µs |
| V2 | 0x0404, 16 B | 4.2 ms | 0,1.5,3,4.5 ms; 25 µs/check | 4.32 ms; 45 µs |

For V1, state which strategy costs less in the synthetic comparison. For V2, explain why a 10,000-notification/s stream of 45 µs handlers would have a different resource cost than a single transfer. Explain how the result could change if coalescing or deferred processing were included. Also draw the exact-boundary retest: checks at 0,1,2 ms, completion 1 ms, first with completion before tied poll and then check before completion. Show that the successful check count differs without changing the completion timestamp.

### Fresh-case key — uncover after independent attempt

V1: 0x0300–0x0303; `10 20 30 40`. Poll observations 2,2,2,1; N=4, D=0.3 ms=300 µs, C=72 µs. IRQ delay 0.06 ms=60 µs, handler work 35 µs. In this case IRQ costs 37 µs less and detects 240 µs sooner under the model. STATUS 0→2→1→0; pending set at completion only in IRQ route and cleared by ACK. Payload remains unchanged after ACK. No specific ACK timestamp.

V2: 0x0404–0x0413 (1028+15=1043); all sixteen bytes through `01`. Four polls, first DONE 4.5 ms, delay 0.3 ms=300 µs, checking cost 100 µs; IRQ delay 0.12 ms=120 µs, work 45 µs. State and pending behavior as in V1. Stream cost 10,000×45 µs=450,000 µs/s=45% of a single context under additive assumptions, not actual device utilization. Batching can reduce fixed notification frequency, while deferred work may add processing cost outside the initial handler. No specific ACK timestamp.

Tie retest: if completion is first at 1 ms, checks 0 and 1 observe 2 and 1, count 2 and delay 0. If check at 1 ms occurs first, observations at 0,1,2 are 2,2,1, count 3 and delay 1 ms. No real interrupt generated.

If a gate remains at 0 or 1, return to the specific section: M1 to sections 4–6; M2 to 7 and 9; M3 to 8–10; M4 to 6.4 and 11; M5 to 3 and the evidence worksheets. Make a new case with a valid aligned buffer, a different completion phase and explicit check and notification costs. Independently explain why each original error occurred. Revisit after 1–3 days and before module 19. Use the [learning notebook](learning-notes.md) to record original explanation, diagram, formula, assumptions and units, initial attempt, corrected reasoning, source ID/version/section, evidence type, unknowns, self-score and retest condition. The parent roadmap's source register identifies R08 for IRQ handling and R07 for PCI driver context. No learner observation or grade is implied by a reference answer.

## 17. Downstream handoff

You now have a model of how software learns about device work. In the [next lesson: direct memory access and CPU offload](07-direct-memory-access-dma-and-cpu-offload.md), you will examine where the payload travels, how buffers are prepared and why a completed notification must be interpreted with synchronization and ownership rules. Lesson 08 will connect the driver to discovery and binding. Later OS, networking, reliability and performance modules build on these event and resource-accounting distinctions. For now, do not implement handlers, schedule real interrupts, tune hardware or change system configuration. Complete all five mastery gates before advancing.
