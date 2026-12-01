# 09 — Preemptive Scheduling, Priorities and Fairness

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `08-Operating-Systems-and-Process-Management/`  
**File:** `09-preemptive-scheduling-priorities-and-fairness.md`  
**Lesson:** L09 — CPU scheduling policy and quantitative trade-offs  
**Version:** 1.0 — reviewed instructional-design baseline  
**Module outcome:** O04; supports O03, O05, O07 and O10.

## 1. Introduction and purpose

Imagine that a long calculation, a short document-editing task and a background data-processing worker all need CPU time. Each has work that could execute now. On one logical CPU, only one of these native execution units can be executing at a given instant in our simplified model. Which should run first? Should a running calculation keep the CPU until it finishes, or should it give a newly ready task a chance sooner?

An operating system needs a **scheduling policy** to make these decisions. L08 explained states and context switches; L09 explains how different decisions affect waiting, responsiveness, completion and resource use. Changing the order of work can improve one metric while worsening another. It cannot create more CPU capacity.

A familiar analogy is a single service counter. People arrive at different times, each needs a certain amount of service, and the clerk chooses who to serve next. A first-come policy is easy to understand. A time-sharing policy allows each waiting person a short turn. A priority policy selects a more urgent person first. In an OS, the analogy is imperfect: work may block on I/O, tasks can be interrupted, context switches cost resources, and real CPUs have more than one execution context.

### 1.1 Learning objectives

After this lesson you should independently be able to:

1. Explain why scheduling is required and distinguish policy from dispatch, context switching and preemption.
2. Distinguish preemptive, non-preemptive and cooperative execution.
3. Construct First-Come, First-Served (FCFS), Round Robin (RR), non-preemptive priority (NP), and preemptive priority (PP) timelines under explicit assumptions.
4. Calculate first start, completion, turnaround, ready waiting, first-dispatch response, throughput and busy/idle fractions with units.
5. Maintain a ready queue and remaining-burst ledger; verify arrivals, tie rules, time slices, conservation and completion.
6. Explain how quantum, priority, overhead, starvation and fairness affect workloads.
7. Compare textbook scheduling with real Linux and Windows behavior without changing system settings or claiming simulated results are measurements.
8. Solve fresh fixture S1 independently and record reproducible evidence.

### 1.2 Depth and boundaries

| Depth | Competency |
|---|---|
| M — Master independently | FCFS, RR, both priority models, metrics, queue order, idle time, conservation, responsiveness/fairness trade-offs |
| I — Introductory awareness | Weighted fairness, scheduler evolution, overhead and locality, multicore eligibility, aging and starvation |
| D — Defer implementation | Real-time policy configuration, kernel internals, scheduling classes in depth, EEVDF implementation, formal proofs, affinity tuning and production benchmarking |

No programming or shell commands are required. The schedules are educational MODELS; they are not traces of the scheduler on your computer. Do not modify a real scheduler to reproduce them.

## 2. Prerequisites and foundational recall

Before studying L09, confirm actual mastery of L08 and the relevant earlier modules. Reading a file does not establish mastery.

| Prerequisite | Recall now |
|---|---|
| Module 00 | Evidence labels, 0–2 mastery scale, safety and remediation |
| Module 02 | Units, integer arithmetic, fractions and percentages |
| Module 04 | CPU cores, logical contexts, registers, program counter and instruction execution |
| Module 07 | Interrupts, device completion, clock intuition |
| L03–04 | Privilege changes, kernel entry and I/O waiting |
| L05–07 | PID/TID identity, processes versus native threads, shared resources |
| L08 | Ready, running, blocked, exited; context switch and state conservation |

Recall without notes: (a) Can a ready task execute immediately if the only CPU is busy? (b) Does blocked mean merely waiting its turn? (c) Is a kernel entry necessarily a context switch? (d) Convert 250 ms to seconds. (e) How many native threads may execute at once in a simple two-context model? (f) If a job runs 4 ms in a 10 ms lifetime with 3 ms blocked, how long is its ready wait?

**Recall key:** (a) not until selected and a context is available; (b) no, it awaits an event; (c) no; (d) 0.25 s; (e) at most two in the model; (f) 10 − 4 − 3 = 3 ms. Correct all six independently before continuing. Revisit L08 rather than treating blocked time as CPU-queue waiting.

## 3. Scheduling fundamentals and internal mechanism

### 3.1 What the scheduler selects

A program is a representation of computation; a process is a managed execution environment; a thread is an execution stream. Real general-purpose OS schedulers commonly select native threads or equivalent kernel scheduling entities. Throughout the paper exercises, a **job** represents one such schedulable unit with one CPU burst. A job label is not an actual PID, executable name, or an entire multithreaded process. All jobs are independent unless stated otherwise.

The ready set consists of eligible work. A ready queue is an ordered representation in a particular policy, not a claim that every kernel uses a literal FIFO list. A blocked unit is excluded until its required event occurs. A running unit occupies a logical context. The scheduler decides among eligible work; the dispatcher carries out the decision, including restoring context as needed. A hardware timer or another event can allow the kernel to regain control; the occurrence of an event does not itself prove that a different thread was selected.

```text
arrival / event completion
          |
          v
     READY set or queue -- policy selects --> dispatch --> RUNNING on CPU
          ^                                                 |    |
          |------------- preempt / yield -------------------+    |
          |                                                      | wait for event
          +---------------- event completion <-- BLOCKED <-----+
                                        RUNNING -- finish --> EXITED
```

This is a functional state model from L08. Event completion establishes eligibility, not instant execution. There is no I/O blocking in the main L09 fixtures; the blocked branch reminds you where the model stops.

### 3.2 Policy, mechanism and time slice

| Concept | Meaning | Example |
|---|---|---|
| Scheduling policy | Rule for choosing eligible work | Choose earliest arrival or highest modeled priority |
| Scheduling mechanism | Means of implementing decisions | Save/restore registers, dispatch, interrupt handling |
| Preemption | Involuntary interruption of a running eligible unit to allow another to run | A higher-priority job arrives |
| Yield | Voluntary surrender of execution in an applicable scheduling domain | A cooperative task returns control |
| Quantum / time slice | Maximum allotted CPU execution duration per turn in this RR model | q = 2 ms |
| Context switch | Transfer between execution contexts | A stops executing and B starts |

In **non-preemptive** paper scheduling, a selected job retains the CPU until its burst completes. In an actual cooperative domain, a unit may also yield, block, or return; an uncooperative CPU-bound unit can delay peers in that domain. A runtime's cooperative tasks may still be hosted on a preemptively scheduled OS thread. In **preemptive** scheduling, a running unit can be interrupted before completion and returned to the ready set. A time slice is one way to prompt reconsideration. If only A is eligible when its quantum expires, the next slice can also belong to A; this is not a switch to a different job.

Preemption is a mechanism, not a complete policy. RR describes a queue discipline and quantum. Priority selection describes preference; you must also specify whether it can interrupt the current job. Non-preemptive priority and preemptive priority are separate models.

### 3.3 Why scheduling objectives compete

A user interface can benefit from a short delay before starting work; a batch job may care more about completion time; an inference service must consider end-to-end latency, resource availability, isolation and useful throughput. These objectives differ. Scheduling can move waiting time from one job to another. More dispatch decisions can increase overhead. A high utilization number can coexist with missed deadlines and long queues. In this lesson, quantify the trade-offs instead of assuming one policy is universally best.

## 4. Mathematical contract and verification rules

### 4.1 Model assumptions (mandatory for all fixtures unless stated)

- One logical CPU; no simultaneous execution of two jobs on that context.
- Time starts at t = 0. All ordinary fixtures use integer milliseconds (ms); the overhead example uses exact decimal milliseconds.
- Each job has a nonnegative arrival time and a positive, finite CPU burst. No I/O, synchronization delay or voluntary yield. A completed job cannot run again.
- Zero context-switch and dispatch cost unless a separate overhead variant explicitly changes it.
- Work-conserving selection: when an eligible job is ready and no separate overhead is modeled, the CPU does not idle.
- FCFS: earliest arrival first, ties in listed input order. Priority: lower numeric p means higher priority **in this model only**, ties in listed input order; PP re-evaluates on arrivals and completions. An equal-priority arrival alone need not switch the running job unless the declared input-order tie rule changes the winner.
- RR: q = 2 ms unless explicitly stated. FIFO ready queue. New arrivals enter by arrival time and input order. At the end of a slice, admit arrivals through that boundary before requeuing the unfinished running job. Completed jobs are not requeued.
- Intervals are half-open: `[a,b)` includes a and excludes b. Adjacent intervals share an endpoint, not overlapping execution.

These are DESIGN assumptions. All fixture inputs are SAMPLE and their timelines are MODEL; arithmetic derived from them is CALC. None is OBS.

### 4.2 Symbols and units

Subscript i identifies a particular job. A job named B is not the variable B denoting its CPU burst; use column headings or subscripts to avoid confusion. S means first start, not every restart. C means final completion, not the first slice end.

| Symbol | Meaning | Unit |
|---|---|---|
| A | Arrival time (becomes eligible) | ms |
| B | Required CPU burst (total useful CPU work) | ms |
| S | First dispatch/start time | ms |
| C | Completion timestamp | ms |
| T | Turnaround: elapsed lifetime from arrival to completion | ms |
| W | Total time ready but not executing | ms |
| R | Response: delay until first execution, not first user-visible response | ms |
| p | Modeled priority number | dimensionless |
| q | RR time quantum | ms |
| n | Number of completed jobs in the chosen window | jobs |
| H | Window duration, end − start | ms |
| U | Useful CPU execution time in the window | ms |
| I | Idle time in the window | ms |
| O | Explicitly modeled CPU overhead | ms |

1000 ms = 1 s. Convert jobs/ms to jobs/s by multiplying by 1000. Rates are not durations. Round percentages and reported means to two decimal places only after using exact values for checks.

### 4.3 Derive the equations before using them

For a no-block, zero-cost job, its lifetime contains only execution and ready waiting. Thus:

```text
T = C − A
R = S − A
T = B + W
W = T − B
0 ≤ R ≤ W ≤ T
```

The first wait is part of the total wait; a preempted job may wait again. For a non-preemptive single burst, R = W. If blocked time D is explicitly included as in L08, the partition becomes T = B + W + D under its zero-cost assumptions, and W = T − B − D. If overhead is modeled separately, state whether it is time spent ready or a separate lifetime category before applying a formula. Do not subtract an overhead interval twice.

For n completed jobs, mean W = sum of individual W / n; mean R = sum of individual R / n; mean T is computed similarly. A mean can hide long waits for particular jobs. For a chosen window [start,end), H = end − start, and throughput = n/H. In these fixtures the window is t=0 to final completion, so initial idle time counts. In a zero-cost single-context trace:

```text
H = U + I
U = sum of all completed CPU bursts (when window covers all jobs)
Busy fraction = U / H
Busy percentage = 100 × U / H
Throughput = n / H jobs/ms
```

With explicit CPU-active overhead, H = U + I + O. Useful fraction U/H differs from active fraction (U+O)/H. CPU utilization reported by an actual OS follows its own accounting rules; these formulas are for our defined model, not a monitor's universal definition.

### 4.4 How to audit a schedule

1. Write arrival, burst and priority inputs before drawing.
2. Admit only arrived jobs. If none are eligible, advance to the next arrival and record idle.
3. At every dispatch choose according to the declared policy, including ties. For RR use the head of the queue, not the shortest remaining job.
4. Subtract the interval length from remaining burst; it cannot become negative.
5. Mark completion exactly when remaining work reaches zero; record first start only once.
6. Independently sum execution intervals for each job, then calculate S, C, T, W, R. Sum ready intervals separately as a cross-check.
7. Check nonoverlapping intervals, no early starts, no work after completion, no avoidable idle and H = U+I (+O if applicable).
8. Interpret the metric differences; do not conclude real kernel behavior from a paper schedule.

## 5. First-Come, First-Served (FCFS)

FCFS uses arrival order. The earliest eligible job starts and, in the single-burst model, runs to completion. Imagine a line at a service counter in which customers cannot be interrupted after service begins. New jobs join the tail, and an empty queue allows idle time until an arrival.

```text
arrivals --> [oldest ready | next | newest ready] --> CPU --> completion
```

The policy is easy to simulate. It does not require predicting remaining bursts or choosing a quantum. Its main limitation is that short jobs arriving behind a long burst can suffer large initial waits (the convoy effect intuition). FIFO order fairness is not the same as equal response times or equal CPU shares in short windows. A task receiving an entire long turn can delay many others, even when the CPU is continuously busy. FCFS in this lesson is non-preemptive; do not equate it with all policies named FIFO in real OSs.

## 6. Round Robin (RR)

RR alternates among ready jobs through a finite time quantum. Take the head of the queue, execute for min(q, remaining burst), then finish it or place the unfinished job at the tail. When another ready job exists, a quantum expiration creates an opportunity to switch. Arrivals during the slice are appended in chronological order; arrivals exactly at the end precede the returning unfinished job in our declared convention.

```text
ready queue front [B | C | ...] tail
            |                    ^
            v                    | unfinished after slice
           CPU -- min(q,rem) ----+
            |
            +-- remaining=0 --> exit (never requeue)
```

RR does not divide each job into equal total work: a job requiring 5 ms with q=2 may run 2+2+1 ms. A short last slice completes early. A job that has already finished is never put back in the queue. A job with no competitor may execute consecutive slices, with no change in job identity. Under a bounded set of continuously ready equal-priority jobs and a positive quantum, cyclic service gives each a turn. This is not a universal fairness guarantee under changing arrival rates, heterogeneous resource needs or other scheduler classes.

A smaller quantum can reduce the initial delay of other ready jobs but increases opportunities for context switches, dispatch work and locality losses. A very large quantum relative to all remaining bursts gives the same order as FCFS for these finite workloads. Very small quantum does not imply free responsiveness. The best choice depends on real workload measurements and engineering objectives; here we choose q purely as an exercise parameter.

## 7. Priority scheduling

A priority represents a policy's preference among eligible jobs. In the lesson, p=0 outranks p=1, which outranks p=2. A real API may use the opposite direction or separate conventions for different scheduling classes. Do not infer urgency from a number without knowing its meaning.

**Non-preemptive priority (NP):** when the CPU is free, select the ready job with smallest p (ties in input order), then run it to completion. A new higher-priority job must wait for the current burst to finish.

**Preemptive priority (PP):** re-evaluate the eligible set on arrivals and completions. If the winner changes, stop the previous unfinished job and return it to the ready set. Continue its remaining burst when selected again. With the declared tie rule, the lowest input index wins among equal priorities. This is a specific teaching rule, not a universal tie or fairness policy.

```text
ready jobs: A(p=2), B(p=0), C(p=1)
                       |
              select minimum p
                       v
                 B gets CPU
```

Priority can protect latency-sensitive work, but persistent arrivals of higher-priority jobs can indefinitely delay lower-priority eligible work in a strict priority model. This is starvation, distinct from a blocked job awaiting a resource and from deadlock. Aging (gradually improving a waiting job's priority) is one conceptual mitigation; it only guarantees eventual service if the full policy and assumptions support that property. Weighted fairness allocates differing shares according to a policy rather than declaring that all work deserves equal CPU time. These are awareness concepts; do not implement or tune them now.

## 8. Worked fixture S0 — compare four policies

Use this exact input from the module roadmap. First copy the three job cards with arrival, remaining burst and priority. No I/O; q=2 ms; one CPU and zero overhead.

| Job | Arrival A (ms) | Burst B (ms) | Priority p |
|---|---:|---:|---:|
| A | 0 | 5 | 2 |
| B | 1 | 3 | 1 |
| C | 2 | 1 | 0 |


Total CPU work = 5 + 3 + 1 = 9 ms. The first job arrives at 0, so a work-conserving execution with these inputs has no idle gap. Every policy must perform 9 ms of useful CPU work; policy can change the individual start/completion timestamps.

### 8.1 FCFS — step by step

At t=0 only A is eligible. A executes 5 ms; B arrives at 1 and C at 2 and queue in that order. A finishes at 5. B executes its 3 ms and finishes at 8. C executes 1 ms and completes at 9.

```text
0               5        8  9 ms
|       A       |   B    | C|
```

For B: S=5, C=8, A=1, B (burst)=3. T=8−1=7 ms; W=7−3=4 ms; R=5−1=4 ms. B waited continuously from 1 to 5. A waited zero; C waited from 2 to 8, six ms. Notice that the two shorter jobs wait behind A, even though there is no idle CPU time.

**FCFS** — `A[0,5) → B[5,8) → C[8,9)`

| Job | S (ms) | C (ms) | T (ms) | W (ms) | R (ms) |
|---|---:|---:|---:|---:|---:|
| A | 0 | 5 | 5 | 0 | 0 |
| B | 5 | 8 | 7 | 4 | 4 |
| C | 8 | 9 | 7 | 6 | 6 |

Mean turnaround = 19/3 = 6.33 ms; mean wait = 10/3 = 3.33 ms; mean response = 10/3 = 3.33 ms. Busy = 9 ms; idle = 0 ms; elapsed = 9 ms; busy fraction = 100.00%; throughput = 3/9 jobs/ms ≈ 333.33 jobs/s.

### 8.2 RR — build the queue ledger

Do not read only the final bars. At each boundary, list the new arrivals, reduce the current burst, then put the unfinished job at the end. A and C have different burst lengths, so not every slice lasts two milliseconds.

| Execution interval | Running | Remaining after slice (A,B,C) | Arrivals during slice incl. end | Ready queue after admission and requeue |
|---|---|---|---|---|
| [0,2) | A | 3,3,1 | B at 1, C at 2 | B,C,A |
| [2,4) | B | 3,1,1 | None | C,A,B |
| [4,5) | C | 3,1,0 | None | A,B |
| [5,7) | A | 1,1,0 | None | B,A |
| [7,8) | B | 1,0,0 | None | A |
| [8,9) | A | 0,0,0 | None | Empty |

Here the remaining-burst column includes not-yet-arrived work only as a bookkeeping total, never as permission to run it. Initially A enters at 0; B and C cannot execute until arrival. C joins before A at t=2 because of the declared boundary rule.

```text
0     2     4  5     7  8  9 ms
|  A  |  B  | C|  A  | B| A|
```

For A, S=0, C=9, T=9−0=9, W=9−5=4 ms, R=0. Verify by intervals: A is ready but not running on [2,5) and [7,8), so 3+1=4 ms. B first starts at 2, so response is 2−1=1 ms, although its total waiting is 4 ms. C first starts at 4, waits 4−2=2 ms, and completes at 5.

**RR** — `A[0,2) → B[2,4) → C[4,5) → A[5,7) → B[7,8) → A[8,9)`

| Job | S (ms) | C (ms) | T (ms) | W (ms) | R (ms) |
|---|---:|---:|---:|---:|---:|
| A | 0 | 9 | 9 | 4 | 0 |
| B | 2 | 8 | 7 | 4 | 1 |
| C | 4 | 5 | 3 | 2 | 2 |

Mean turnaround = 19/3 = 6.33 ms; mean wait = 10/3 = 3.33 ms; mean response = 3/3 = 1.00 ms. Busy = 9 ms; idle = 0 ms; elapsed = 9 ms; busy fraction = 100.00%; throughput = 3/9 jobs/ms ≈ 333.33 jobs/s.

### 8.3 NP — choose the highest priority at dispatch

At t=0 A is the only arrived job, so run A despite its lower priority. Neither B's arrival at 1 nor C's arrival at 2 interrupts A. At 5 both B and C are ready; choose C because 0 < 1. After C completes at 6, execute B through 9. This choice is not FCFS: C arrived later than B but wins the next priority selection.

**NP** — `A[0,5) → C[5,6) → B[6,9)`

| Job | S (ms) | C (ms) | T (ms) | W (ms) | R (ms) |
|---|---:|---:|---:|---:|---:|
| A | 0 | 5 | 5 | 0 | 0 |
| B | 6 | 9 | 8 | 5 | 5 |
| C | 5 | 6 | 4 | 3 | 3 |

Mean turnaround = 17/3 = 5.67 ms; mean wait = 8/3 = 2.67 ms; mean response = 8/3 = 2.67 ms. Busy = 9 ms; idle = 0 ms; elapsed = 9 ms; busy fraction = 100.00%; throughput = 3/9 jobs/ms ≈ 333.33 jobs/s.

### 8.4 PP — reconsider at each arrival

A starts at 0. At 1 B arrives and outranks A; A has 4 ms remaining, B starts. At 2 C arrives and outranks B; B has 2 ms remaining. C executes from 2 to 3 and completes. B resumes for its final 2 ms from 3 to 5. A resumes for the remaining 4 ms from 5 to 9.

```text
0  1  2  3     5           9 ms
| A| B| C|  B  |     A     |
```

For B: S=1, C=5, T=5−1=4, W=4−3=1, R=0. The ready waiting interval is [2,3); it was not blocked. A waits [1,5), a total of 4 ms. C starts immediately at arrival.

**PP** — `A[0,1) → B[1,2) → C[2,3) → B[3,5) → A[5,9)`

| Job | S (ms) | C (ms) | T (ms) | W (ms) | R (ms) |
|---|---:|---:|---:|---:|---:|
| A | 0 | 9 | 9 | 4 | 0 |
| B | 1 | 5 | 4 | 1 | 0 |
| C | 2 | 3 | 1 | 0 | 0 |

Mean turnaround = 14/3 = 4.67 ms; mean wait = 5/3 = 1.67 ms; mean response = 0/3 = 0.00 ms. Busy = 9 ms; idle = 0 ms; elapsed = 9 ms; busy fraction = 100.00%; throughput = 3/9 jobs/ms ≈ 333.33 jobs/s.

### 8.5 Compare, then explain

| Policy | Mean W (ms) | Mean R (ms) | A completion (ms) | C completion (ms) | Changes between different jobs |
|---|---:|---:|---:|---:|---:|
| FCFS | 3.33 | 3.33 | 5 | 9 | 2 |
| RR | 3.33 | 1.00 | 9 | 5 | 5 |
| NP | 2.67 | 2.67 | 5 | 6 | 2 |
| PP | 1.67 | 0.00 | 9 | 3 | 4 |

The model has identical busy fraction (100%) and throughput (3/9 jobs/ms) across policies. RR gives B and C earlier initial turns than FCFS, but does not lower mean wait in this fixture. A finishes four ms later in RR than in FCFS. PP happens to give the smallest mean wait here, partly because the priority ordering favors the short late job. This is not a general optimality theorem. Changing arrivals, priorities, burst lengths or overhead can change the comparison. All jobs finish in this finite example; it cannot establish absence of starvation under unbounded arrivals.

## 9. Context-switch overhead and useful work

L08 distinguished the cost of saving/restoring context and dispatch from indirect cache/TLB locality effects. TLB means translation lookaside buffer, a cache of address translations. Do not assume a universal real latency or that every quantum boundary changes job identity. Here we deliberately attach a fixed **0.2 ms** penalty only between consecutive different jobs in FCFS S0, not at initial dispatch, final exit or idle boundaries. Order stays A, B, C. This cost is CPU-active overhead, not idle.

```text
A[0,5) -> overhead[5,5.2) -> B[5.2,8.2)
       -> overhead[8.2,8.4) -> C[8.4,9.4)
```

Useful work U=9 ms. Two changes cost 2×0.2=0.4 ms. I=0; H=9+0.4=9.4 ms. Useful fraction=9/9.4×100=95.74468…%, rounded to 95.74%. Modeled CPU-active fraction=(9+0.4)/9.4×100=100%. Throughput=3/9.4 jobs/ms ≈319.15 jobs/s. Although the CPU is active throughout, less of the active time performs the jobs' useful work. The first starts now are 0, 5.2, 8.4, respectively. For C, T=9.4−2=7.4 ms, W=7.4−1=6.4 ms and R=8.4−2=6.4 ms. In this example overhead before a job dispatch counts as part of the time that eligible job is waiting; we do not deduct it again from W.

| Job | S (ms) | C (ms) | T (ms) | W (ms) | R (ms) |
|---|---:|---:|---:|---:|---:|
| A | 0 | 5 | 5 | 0 | 0 |
| B | 5.2 | 8.2 | 7.2 | 4.2 | 4.2 |
| C | 8.4 | 9.4 | 7.4 | 6.4 | 6.4 |

The sum of all waiting times can exceed the CPU overhead because multiple jobs may wait while overhead is performed. If a later exercise inserts overhead into a different policy, reconsider which arrivals occur during overhead; do not simply shift a trace if the changed timestamps can affect scheduling choices. Real switch costs are workload and hardware dependent, and scheduling work can happen for reasons other than switching to a different job.

## 10. Guided practical activity — paper queue simulation

### 10.1 Environment and boundaries

Use a sheet of paper, three job cards, pencil and optional calculator. No code, elevated rights, installation, stress workload or real scheduler configuration is needed. Record the model assumptions and label every input SAMPLE, every computed result CALC and every proposed rule MODEL/DESIGN as appropriate. No live observation is needed; mark live tool competency not exercised. Never change priorities, real-time policy, affinity, resource limits, service configuration or kernel parameters. Do not spawn a workload to test starvation. A paper simulation is not evidence of actual OS measurements.

### 10.2 Repeat the original model with B arriving at 4 ms

The roadmap requires changing only B's arrival. A and C retain their original bursts and priorities. q=2. Draw four schedules and calculate every metric yourself. You must check arrival ordering, not sort jobs alphabetically for FCFS. Insert idle if the ready set becomes empty; this particular variant still starts at 0 and does not run out of work before completion.

| Job | Arrival A (ms) | Burst B (ms) | Priority p |
|---|---:|---:|---:|
| A | 0 | 5 | 2 |
| B | 4 | 3 | 1 |
| C | 2 | 1 | 0 |


Write a ledger with columns: interval, running job, arrivals, remaining burst per job, queue/eligible set after decision, completion event, reason for the next dispatch. Then use the following answers only after an independent attempt.

**FCFS** — `A[0,5) → C[5,6) → B[6,9)`

| Job | S (ms) | C (ms) | T (ms) | W (ms) | R (ms) |
|---|---:|---:|---:|---:|---:|
| A | 0 | 5 | 5 | 0 | 0 |
| B | 6 | 9 | 5 | 2 | 2 |
| C | 5 | 6 | 4 | 3 | 3 |

Mean turnaround = 14/3 = 4.67 ms; mean wait = 5/3 = 1.67 ms; mean response = 5/3 = 1.67 ms. Busy = 9 ms; idle = 0 ms; elapsed = 9 ms; busy fraction = 100.00%; throughput = 3/9 jobs/ms ≈ 333.33 jobs/s.

**RR** — `A[0,2) → C[2,3) → A[3,5) → B[5,7) → A[7,8) → B[8,9)`

| Job | S (ms) | C (ms) | T (ms) | W (ms) | R (ms) |
|---|---:|---:|---:|---:|---:|
| A | 0 | 8 | 8 | 3 | 0 |
| B | 5 | 9 | 5 | 2 | 1 |
| C | 2 | 3 | 1 | 0 | 0 |

Mean turnaround = 14/3 = 4.67 ms; mean wait = 5/3 = 1.67 ms; mean response = 1/3 = 0.33 ms. Busy = 9 ms; idle = 0 ms; elapsed = 9 ms; busy fraction = 100.00%; throughput = 3/9 jobs/ms ≈ 333.33 jobs/s.

**NP** — `A[0,5) → C[5,6) → B[6,9)`

| Job | S (ms) | C (ms) | T (ms) | W (ms) | R (ms) |
|---|---:|---:|---:|---:|---:|
| A | 0 | 5 | 5 | 0 | 0 |
| B | 6 | 9 | 5 | 2 | 2 |
| C | 5 | 6 | 4 | 3 | 3 |

Mean turnaround = 14/3 = 4.67 ms; mean wait = 5/3 = 1.67 ms; mean response = 5/3 = 1.67 ms. Busy = 9 ms; idle = 0 ms; elapsed = 9 ms; busy fraction = 100.00%; throughput = 3/9 jobs/ms ≈ 333.33 jobs/s.

**PP** — `A[0,2) → C[2,3) → A[3,4) → B[4,7) → A[7,9)`

| Job | S (ms) | C (ms) | T (ms) | W (ms) | R (ms) |
|---|---:|---:|---:|---:|---:|
| A | 0 | 9 | 9 | 4 | 0 |
| B | 4 | 7 | 3 | 0 | 0 |
| C | 2 | 3 | 1 | 0 | 0 |

Mean turnaround = 13/3 = 4.33 ms; mean wait = 4/3 = 1.33 ms; mean response = 0/3 = 0.00 ms. Busy = 9 ms; idle = 0 ms; elapsed = 9 ms; busy fraction = 100.00%; throughput = 3/9 jobs/ms ≈ 333.33 jobs/s.

The delayed B arrival can change the RR order because C enters earlier. Compare B's first-dispatch delay to its original S0 response and explain the result from the queue, not from a slogan that RR is always faster. Check S0-B4 PP: B can arrive while A is still incomplete; C has already completed. Priority and arrival time both matter.

## 11. Fairness, starvation and engineering interpretation

### 11.1 A finite window is not a fairness proof

Consider a low-priority L arriving at 0 needing 2 ms, and a high-priority stream H0, H1, H2, …, where each Hk arrives at integer k and needs 1 ms. In strict priority scheduling, H0 runs [0,1), H1 [1,2), H2 [2,3), and so on, assuming zero cost and continuous arrivals. At every next choice a high-priority job is eligible. L stays ready but receives no CPU while this pattern continues. After a finite 5 ms window, L has waited 5 ms and completed zero work. If arrivals stop after H4, L can run next; only the indefinite continuation makes starvation possible indefinitely.

This is a paper argument, not a command sequence. Do not create an actual unbounded workload. Aging may change L's eligibility preference over time; admission control or a service-share guarantee may change the assumptions; none is automatically present in strict priority scheduling. Equal CPU share may be inappropriate for workloads with different deadlines or contractual priorities. A fair policy must state what is being shared, over what window and under what eligibility constraints.

### 11.2 Compare policy objectives

| Policy | Strength in the stated model | Limitation / trade-off |
|---|---|---|
| FCFS | Simple arrival-order service, few interruptions | Long burst can delay short jobs |
| RR | Cyclic access and often improved first-dispatch response | More switches with small slices; mean waiting may rise |
| NP | Priority preference at burst boundaries | High-priority arrivals can wait behind current burst |
| PP | Immediate reconsideration on higher preference arrival | Low-priority work can starve; switching overhead |

Throughput is a rate, response is a delay to first dispatch in this model, and turnaround is complete elapsed lifetime. A scheduling policy can improve a response metric without improving throughput. Real user-facing latency includes execution, queues, network, I/O, other dependencies and runtime effects. Avoid interpreting a scheduler response metric as end-to-end API response time.

### 11.3 Real OS context (awareness)

Linux has distinct scheduling classes and policy interfaces; the fair scheduler has been transitioning from Completely Fair Scheduler (CFS) toward Earliest Eligible Virtual Deadline First (EEVDF) starting with kernel version 6.6. The installed kernel version and configuration matter. Linux also has real-time policies named `SCHED_FIFO` and `SCHED_RR`; they apply priority-class rules, not the global zero-cost FCFS/RR examples here. Linux real-time static priority uses larger numbers for higher priority, unlike our paper p convention. Ordinary scheduling has separate nice/weight semantics; do not conflate them. Windows scheduling is priority-driven, allocating turns among eligible threads at applicable priorities and using dynamic priority behavior. Its numerical priority convention likewise differs from this lesson. These are examples of platform-dependent implementation, not configuration instructions. Detailed internals and real-time guarantees are deferred.

On multicore or SMT (simultaneous multithreading) systems, multiple eligible native threads may execute concurrently on available logical contexts. Resource sharing, dependencies, affinity constraints and actual capacity affect performance. Two SMT contexts are not necessarily twice a physical core's throughput. These single-context schedules cannot be copied to a multicore scheduler without a new model. Native thread scheduling also differs from runtime-level task queues, application job scheduling and GPU execution scheduling. Keep these layers distinct.

## 12. Independent practice — attempt before the key

### 12.1 Exercise 1: concepts and tie cases

Explain in your own words: (a) why priority is not automatically preemptive; (b) how a same-job quantum renewal differs from a context switch; (c) why an event making a job ready does not guarantee immediate execution; (d) when W=T−B is valid; (e) which metric a first-dispatch delay describes. Provide one example of each.

### 12.2 Exercise 2: fixture X

All ordinary assumptions, q=2, including input-order ties. Two jobs arrive at the same time and have equal modeled priority. Solve all four policies, full per-job metrics, mean wait and mean response. Explain why RR and priority need different tie/queue reasoning.

| Job | Arrival A (ms) | Burst B (ms) | Priority p |
|---|---:|---:|---:|
| A | 0 | 4 | 2 |
| B | 1 | 2 | 1 |
| C | 1 | 1 | 1 |


### 12.3 Exercise 3: fixture Y

All ordinary assumptions, q=2. Draw FCFS and RR schedules with initial idle and any later idle. For each, calculate all metrics. Then solve PP and compare the first response of B. Verify the full window starts at 0, not first arrival.

| Job | Arrival A (ms) | Burst B (ms) | Priority p |
|---|---:|---:|---:|
| A | 1 | 3 | 1 |
| B | 2 | 2 | 0 |
| C | 6 | 2 | 0 |


### 12.4 Exercise 4: explicit overhead

Use FCFS S0, changing only the switch cost to 0.5 ms between consecutive different jobs with unchanged order. Compute useful work, total overhead, elapsed, useful percentage and C's T/W/R. State whether overhead is idle under the given assumptions. Do not change priority or measure a real CPU.

### 12.5 Exercise 5: policy selection

A team has a mix of short interactive requests and long CPU-bound batch jobs. Draw a hypothetical single-context sequence, explain two policy trade-offs, define one fairness objective and one condition under which strict priority could starve batch jobs. Explain why a real service needs evidence beyond scheduling metrics. No live system test is required.

### 12.6 Answer key

**Exercise 1:** (a) NP priority chooses at completion; PP may choose on arrival. (b) renewed A→A slice keeps execution identity in the paper model; A→B is a change of task. (c) the CPU may already have eligible work; ready means eligible. (d) the formula is for a complete lifetime partition with only burst and ready waiting; account for blocked time and any separately classified overhead otherwise. (e) R=S−A measures first execution delay, not full application response. Your examples must preserve those distinctions.

**Exercise 2:**

**FCFS** — `A[0,4) → B[4,6) → C[6,7)`

| Job | S (ms) | C (ms) | T (ms) | W (ms) | R (ms) |
|---|---:|---:|---:|---:|---:|
| A | 0 | 4 | 4 | 0 | 0 |
| B | 4 | 6 | 5 | 3 | 3 |
| C | 6 | 7 | 6 | 5 | 5 |

Mean turnaround = 15/3 = 5.00 ms; mean wait = 8/3 = 2.67 ms; mean response = 8/3 = 2.67 ms. Busy = 7 ms; idle = 0 ms; elapsed = 7 ms; busy fraction = 100.00%; throughput = 3/7 jobs/ms ≈ 428.57 jobs/s.

**RR** — `A[0,2) → B[2,4) → C[4,5) → A[5,7)`

| Job | S (ms) | C (ms) | T (ms) | W (ms) | R (ms) |
|---|---:|---:|---:|---:|---:|
| A | 0 | 7 | 7 | 3 | 0 |
| B | 2 | 4 | 3 | 1 | 1 |
| C | 4 | 5 | 4 | 3 | 3 |

Mean turnaround = 14/3 = 4.67 ms; mean wait = 7/3 = 2.33 ms; mean response = 4/3 = 1.33 ms. Busy = 7 ms; idle = 0 ms; elapsed = 7 ms; busy fraction = 100.00%; throughput = 3/7 jobs/ms ≈ 428.57 jobs/s.

**NP** — `A[0,4) → B[4,6) → C[6,7)`

| Job | S (ms) | C (ms) | T (ms) | W (ms) | R (ms) |
|---|---:|---:|---:|---:|---:|
| A | 0 | 4 | 4 | 0 | 0 |
| B | 4 | 6 | 5 | 3 | 3 |
| C | 6 | 7 | 6 | 5 | 5 |

Mean turnaround = 15/3 = 5.00 ms; mean wait = 8/3 = 2.67 ms; mean response = 8/3 = 2.67 ms. Busy = 7 ms; idle = 0 ms; elapsed = 7 ms; busy fraction = 100.00%; throughput = 3/7 jobs/ms ≈ 428.57 jobs/s.

**PP** — `A[0,1) → B[1,3) → C[3,4) → A[4,7)`

| Job | S (ms) | C (ms) | T (ms) | W (ms) | R (ms) |
|---|---:|---:|---:|---:|---:|
| A | 0 | 7 | 7 | 3 | 0 |
| B | 1 | 3 | 2 | 0 | 0 |
| C | 3 | 4 | 3 | 2 | 2 |

Mean turnaround = 12/3 = 4.00 ms; mean wait = 5/3 = 1.67 ms; mean response = 2/3 = 0.67 ms. Busy = 7 ms; idle = 0 ms; elapsed = 7 ms; busy fraction = 100.00%; throughput = 3/7 jobs/ms ≈ 428.57 jobs/s.

**Exercise 3:**

**FCFS** — `Idle[0,1) → A[1,4) → B[4,6) → C[6,8)`

| Job | S (ms) | C (ms) | T (ms) | W (ms) | R (ms) |
|---|---:|---:|---:|---:|---:|
| A | 1 | 4 | 3 | 0 | 0 |
| B | 4 | 6 | 4 | 2 | 2 |
| C | 6 | 8 | 2 | 0 | 0 |

Mean turnaround = 9/3 = 3.00 ms; mean wait = 2/3 = 0.67 ms; mean response = 2/3 = 0.67 ms. Busy = 7 ms; idle = 1 ms; elapsed = 8 ms; busy fraction = 87.50%; throughput = 3/8 jobs/ms ≈ 375.00 jobs/s.

**RR** — `Idle[0,1) → A[1,3) → B[3,5) → A[5,6) → C[6,8)`

| Job | S (ms) | C (ms) | T (ms) | W (ms) | R (ms) |
|---|---:|---:|---:|---:|---:|
| A | 1 | 6 | 5 | 2 | 0 |
| B | 3 | 5 | 3 | 1 | 1 |
| C | 6 | 8 | 2 | 0 | 0 |

Mean turnaround = 10/3 = 3.33 ms; mean wait = 3/3 = 1.00 ms; mean response = 1/3 = 0.33 ms. Busy = 7 ms; idle = 1 ms; elapsed = 8 ms; busy fraction = 87.50%; throughput = 3/8 jobs/ms ≈ 375.00 jobs/s.

**PP** — `Idle[0,1) → A[1,2) → B[2,4) → A[4,6) → C[6,8)`

| Job | S (ms) | C (ms) | T (ms) | W (ms) | R (ms) |
|---|---:|---:|---:|---:|---:|
| A | 1 | 6 | 5 | 2 | 0 |
| B | 2 | 4 | 2 | 0 | 0 |
| C | 6 | 8 | 2 | 0 | 0 |

Mean turnaround = 9/3 = 3.00 ms; mean wait = 2/3 = 0.67 ms; mean response = 0/3 = 0.00 ms. Busy = 7 ms; idle = 1 ms; elapsed = 8 ms; busy fraction = 87.50%; throughput = 3/8 jobs/ms ≈ 375.00 jobs/s.

**Exercise 4:** A[0,5), overhead[5,5.5), B[5.5,8.5), overhead[8.5,9), C[9,10). U=9, O=1, I=0, H=10 ms. Useful fraction=90%; active fraction=100%. C: T=10−2=8, W=8−1=7, R=9−2=7 ms. Overhead is CPU-active by assumption. Verify with the interval ledger before checking the key.

**Exercise 5:** An acceptable answer may prefer a short turn for interactive ready work but recognize added switching cost, or protect urgent tasks using priority while reserving a share for batch work. Strict priority without aging/share guarantees can indefinitely delay low-priority ready work if higher-priority arrivals persist. State an explicit fairness window and a service objective. Real latency, correctness, CPU usage, memory, I/O, capacity and workload distribution are separate evidence requirements. No policy can be chosen universally from this example.

## 13. Common misconceptions and correction

| Misconception | Correction |
|---|---|
| All processes execute together on one CPU | One native execution unit at a time per logical context in the model |
| Ready and blocked are equivalent | Ready work can run if selected; blocked work needs an event |
| Preemption means the process exited | Unfinished preempted work remains eligible and can resume |
| Every time slice produces a context switch | If the same job continues, there is no change of job identity |
| RR is always lower average waiting | RR often improves initial response, but S0 has equal mean W and X may differ |
| First response equals completion | R is first-start delay; T is elapsed lifetime |
| Priority 0 is always highest | Only our declared paper convention; platform rules differ |
| W=T−B always works | Subtract blocked duration and handle overhead classification where applicable |
| 100% busy means no overhead and good performance | CPU-active overhead may reduce useful work; metrics measure different properties |
| Low-priority ready jobs are necessarily deadlocked | They can starve under a preference rule without any circular resource wait |
| A fair schedule always has equal completion times | Fairness depends on the service objective and eligibility |
| Linux runs this global RR policy by default | Real policies and kernel versions differ; paper models are not observations |

## 14. Downstream engineering relevance and scope control

| Discipline | Why this foundation matters | Later depth |
|---|---|---|
| Software / backend engineering | Understand why runnable work waits, why worker count does not equal throughput | Thread pools, queueing, async execution, profiling |
| Data engineering | Batch workloads compete with ingestion and query workers | Orchestration, scheduling policies, throughput/latency measurement |
| DevOps / SRE / platform engineering | Interpret CPU contention versus I/O wait and distinguish load from useful work | SLOs, capacity planning, container resource controls |
| ML / deep learning / MLOps | Data-loading workers and inference requests require CPU coordination | Workload profiling, accelerator input pipelines, deployment resource sizing |
| Generative / agentic AI engineering | Concurrent requests and agent jobs need bounded worker resources and fair admission | Request routing, queue limits, batching, latency and cost governance |
| AI infrastructure engineering | Context switching, CPU availability and workload contention affect resource efficiency | Measured CPU/GPU behavior, scheduling classes, multi-tenant isolation |

A scheduler is one layer of a larger system. Raising priority does not reduce a model's token count, increase GPU memory, remove I/O, or establish a correct AI output. A production engineer chooses evidence-backed capacity and scheduling decisions under actual service constraints. That work belongs in later disciplines. This stage requires reasoning, not modifying a system.

## 15. Independent mastery assessment — fixture S1

Complete this section on a clean page before consulting the answer. The exact S1 data comes from the module roadmap. If you saw the answer in the roadmap earlier, attempt S1 as required practice and then use a fresh variant for independent mastery. q=2 ms. The time window begins at zero.

| Job | Arrival A (ms) | Burst B (ms) | Priority p |
|---|---:|---:|---:|
| A | 0 | 3 | 2 |
| B | 5 | 4 | 0 |
| C | 6 | 2 | 1 |


### 15.1 Assessment tasks

1. Define scheduling, preemption, non-preemptive selection and cooperative execution; distinguish dispatch and context switch.
2. Produce FCFS timeline, first start, completion, turnaround, waiting and response for every S1 job.
3. Produce RR timeline preserving every slice boundary, including A's consecutive slices; show remaining bursts and the queue after every decision.
4. Compute both schedules' mean W/R/T, busy and idle time, elapsed, busy percentage and throughput; show units and conservation.
5. Explain why the consecutive A slices are not two different-job switches. Count actual changes between different jobs without counting an idle boundary as an additional job-to-job switch.
6. Independently solve NP and PP for S1 as reinforcement; explain whether C preempts B given their priorities. This reinforces O04 beyond the minimum FCFS/RR gate.
7. State two trade-offs using FCFS/RR results and the separate 0.2 ms overhead example. Explain one strict priority starvation scenario and possible mitigation.
8. Explain why the S1 RR trace is not an observed Linux or Windows scheduler trace. Identify the modeled priority number convention and its limitation.
9. Explain why ready waiting differs from blocked time and why a first dispatch delay is not service latency.
10. Submit redacted paper evidence and a separate source/section reference in your learning notes. Record live observation as not exercised; do not claim system measurements or change settings.

### 15.2 Reference answers — only after attempt

For S1 the burst sum is 3+4+2=9 ms. After A completes at t=3, no job is eligible until B arrives at 5. Idle is exactly [3,5), and the full elapsed window is 11 ms. In RR, A runs [0,2) and [2,3) because no other work is eligible; it has only one ms remaining after its first slice. B runs [5,7); C arrives at 6, waits until 7 and enters before unfinished B. C finishes at 9; B resumes until 11.

**FCFS** — `A[0,3) → Idle[3,5) → B[5,9) → C[9,11)`

| Job | S (ms) | C (ms) | T (ms) | W (ms) | R (ms) |
|---|---:|---:|---:|---:|---:|
| A | 0 | 3 | 3 | 0 | 0 |
| B | 5 | 9 | 4 | 0 | 0 |
| C | 9 | 11 | 5 | 3 | 3 |

Mean turnaround = 12/3 = 4.00 ms; mean wait = 3/3 = 1.00 ms; mean response = 3/3 = 1.00 ms. Busy = 9 ms; idle = 2 ms; elapsed = 11 ms; busy fraction = 81.82%; throughput = 3/11 jobs/ms ≈ 272.73 jobs/s.

**RR** — `A[0,2) → A[2,3) → Idle[3,5) → B[5,7) → C[7,9) → B[9,11)`

| Job | S (ms) | C (ms) | T (ms) | W (ms) | R (ms) |
|---|---:|---:|---:|---:|---:|
| A | 0 | 3 | 3 | 0 | 0 |
| B | 5 | 11 | 6 | 2 | 0 |
| C | 7 | 9 | 3 | 1 | 1 |

Mean turnaround = 12/3 = 4.00 ms; mean wait = 3/3 = 1.00 ms; mean response = 1/3 = 0.33 ms. Busy = 9 ms; idle = 2 ms; elapsed = 11 ms; busy fraction = 81.82%; throughput = 3/11 jobs/ms ≈ 272.73 jobs/s.

**NP** — `A[0,3) → Idle[3,5) → B[5,9) → C[9,11)`

| Job | S (ms) | C (ms) | T (ms) | W (ms) | R (ms) |
|---|---:|---:|---:|---:|---:|
| A | 0 | 3 | 3 | 0 | 0 |
| B | 5 | 9 | 4 | 0 | 0 |
| C | 9 | 11 | 5 | 3 | 3 |

Mean turnaround = 12/3 = 4.00 ms; mean wait = 3/3 = 1.00 ms; mean response = 3/3 = 1.00 ms. Busy = 9 ms; idle = 2 ms; elapsed = 11 ms; busy fraction = 81.82%; throughput = 3/11 jobs/ms ≈ 272.73 jobs/s.

**PP** — `A[0,3) → Idle[3,5) → B[5,6) → B[6,9) → C[9,11)`

| Job | S (ms) | C (ms) | T (ms) | W (ms) | R (ms) |
|---|---:|---:|---:|---:|---:|
| A | 0 | 3 | 3 | 0 | 0 |
| B | 5 | 9 | 4 | 0 | 0 |
| C | 9 | 11 | 5 | 3 | 3 |

Mean turnaround = 12/3 = 4.00 ms; mean wait = 3/3 = 1.00 ms; mean response = 3/3 = 1.00 ms. Busy = 9 ms; idle = 2 ms; elapsed = 11 ms; busy fraction = 81.82%; throughput = 3/11 jobs/ms ≈ 272.73 jobs/s.

FCFS has one adjacent change between different jobs (B→C); A→idle and idle→B are not adjacent different-job changes by the question's convention. RR has two (B→C and C→B). In actual systems idle dispatch may have implementation overhead; the convention is only a counting rule here. PP keeps B executing when C arrives because B's p=0 outranks C's p=1. RR gives C an earlier first turn (R=1 ms rather than 3), while B finishes later (11 rather than 9); mean W remains the same. A smaller quantum may improve first response but increase switch cost. For other conceptual questions refer to your independent definitions in §§3–4, 9–11; compare against the distinctions rather than copying phrases. All evidence must be explicitly SAMPLE/MODEL/CALC and never labeled OBS unless actually measured in a separately authorized activity.

### 15.3 Score-2 mastery gates

Use the module's 0–2 scale: 0 = unable/incorrect; 1 = partial or guided; 2 = independently correct with reproducible evidence. Every gate must score 2; do not average away a failure. Learner mastery is not established by downloading the file.

| Gate | Required evidence for score 2 | Remediation |
|---|---|---|
| L09-G1 | Explain all four policies, preemption versus policy, and correctly solve S0/B4 or new comparable priority exercises independently | Rebuild cards and compare selection at each event; retest with new priorities |
| L09-G2 | Complete fresh S1 FCFS and RR timelines including idle, slices, every per-job metric and aggregate, check burst and window conservation | Rebuild queue and ready-wait ledger; solve fresh input if answer already seen |
| L09-G3 | Correct fixed-cost S0 calculation, show useful/active fractions, distinguish response, wait and turnaround | Recalculate with 0.5 ms cost and independent interval check |
| L09-G4 | Explain two policy trade-offs, starvation and a qualified mitigation; correctly distinguish paper priority and real Linux/Windows scheduling | Review §§7, 9, 11; use a different finite priority example |
| L09-G5 | Submit independent redacted evidence with assumptions, units, source/section, correction record and no unauthorized settings or fabricated observations | Repeat paper task with new fixture and provenance; safety/evidence violations must be remedied |

If S1's key was seen before attempting it, create a fresh variant by changing the arrival gap and positive bursts while retaining q=2 and all conventions. Verify manually with two ledgers (per-slice queue and per-ms ownership), or have a peer independently verify; record both S1 practice and fresh retest. Do not claim unseen mastery based on a copied answer. Advanced OS implementation and system administration are not required to pass. Do not proceed until all five criteria independently pass.

## 16. Learning record and downstream handoff

Record L09 in [learning-notes.md](learning-notes.md) with date, exact topic path, prerequisite recall, definitions in your own words, one scheduling diagram, queue ledger, all S0/B4 and S1 metrics, an overhead calculation, one misconception and correction, evidence ID, assumptions, independent check, trade-offs and mastery score. Use the roadmap's separate source register (R01, R12, R14) for actual reviewed source and section; research links and validation records belong outside this topic file. Distinguish FACT (documented behavior), MODEL, SAMPLE, CALC, OBS, UNKNOWN and DESIGN. The G fixture's cumulative lifetime CPU-time inconsistency from L06 remains unresolved; no G counters are used in these scheduling fixtures. Keep original records and append corrections instead of hiding a failed attempt. A correct paper schedule does not establish live tool competency.

Passing this lesson contributes to outcome O04; later practical and project acceptance tests still apply. Review [08-process-states-scheduling-and-context-switches.md](08-process-states-scheduling-and-context-switches.md) if state or time accounting is unclear. Consult [README.md](README.md) for prescribed order and safety gates. [practice-questions.md](practice-questions.md) and [module-review-and-mastery-check.md](module-review-and-mastery-check.md) are later assessment references, not replacements for L09's independent gate.

**Next lesson:** [10-concurrency-versus-parallelism.md](10-concurrency-versus-parallelism.md). It builds on the distinction between interleaving and simultaneous execution. Advance only after L09 mastery and explicit instruction.
