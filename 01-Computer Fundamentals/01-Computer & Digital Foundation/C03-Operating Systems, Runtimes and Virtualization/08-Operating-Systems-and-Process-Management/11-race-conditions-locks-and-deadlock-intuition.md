# 11 — Race Conditions, Locks, and Deadlock Intuition

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `08-Operating-Systems-and-Process-Management/`  
**File:** `11-race-conditions-locks-and-deadlock-intuition.md`  
**Lesson:** L11 — Shared mutable state, synchronization and progress failures  
**Version:** 1.0 — reviewed instructional-design baseline  
**Module outcome:** O05; supports O08 and O10.

## 1. Introduction and purpose

Suppose two people independently read the number of available seats on a shared board. Both see one available seat, both promise it to a customer, and both update the board to zero. The final number appears reasonable, yet two customers have been promised the same seat. The problem is not that either person cannot subtract. The problem is that each acted on information that another person could change before the operation was complete.

Computer systems face similar problems when threads or cooperating processes access shared resources. The order in which their individual operations take place can affect correctness. **Race conditions** arise when correctness depends on an unsafe ordering or timing of events. **Locks** help enforce rules around shared resources, but combining locks incorrectly can create **deadlock**, in which participants cannot continue because of unresolved waiting dependencies.

In L07 you learned that threads in a process can share its heap and other resources. In L08–09 you learned how execution can be interrupted, delayed and resumed. L10 distinguished concurrent interleaving from simultaneous execution. Now you will reason about correctness, not just completion time. A single logical CPU can produce a harmful interleaving; parallel CPU execution is not required for a race condition.

### 1.1 Learning objectives

After completing this lesson, independently demonstrate that you can:

1. Explain shared mutable state, invariants, race conditions, data races, critical sections and mutual exclusion.
2. Decompose a conceptual increment into read, local increment and write steps, and trace two actors' private temporaries and shared state.
3. Explain why locking only the final write fails, and how an agreed mutex covering the entire update or a suitable atomic read-modify-write can protect a single counter.
4. Enumerate all 20 order-preserving interleavings of two three-step operations and verify their final counter values.
5. Draw resource-allocation and wait-for graphs, identify all four necessary conditions for the classic reusable-resource deadlock model and break a cycle by consistent lock ordering.
6. Distinguish ordinary contention, deadlock, starvation, livelock and race conditions from evidence rather than CPU utilization alone.
7. Explain trade-offs of synchronization granularity and the limitations of atomic operations, and connect these concepts to engineering work.

### 1.2 Depth and safety boundaries

| Depth | Competency |
|---|---|
| M — Master independently | Lost-update trace, protected invariant, whole critical section, lock ownership and ordering, wait cycle, four necessary conditions, failure distinctions |
| I — Introductory awareness | Atomicity, language-dependent data race semantics, avoidance versus prevention, contention and fairness limitations |
| D — Defer implementation | Native threading APIs and synchronization implementation (L17 introduction and later programming), language memory ordering, lock-free algorithms, distributed locking, formal verification, production debugging |

Paper, pencil and optional calculator are sufficient. Do not execute a real race or deliberately create a deadlock. No code, new software, administrator rights, process-control commands, debugger attachment, scheduling changes or workload stress are required. All traces in this lesson are MODEL; all supplied case inputs are SAMPLE; computed results are CALC, not measurements.

## 2. Prerequisites and recall

| Prerequisite | Recall |
|---|---|
| Module 00 | Safety veto, 0–2 scale, evidence provenance and independent retesting |
| Module 02 | Integer arithmetic, counting, order and simple multiplication/division |
| Module 04 | Registers and conceptual load/operate/store execution |
| Module 05 | Address spaces, shared data, memory hierarchy and locality |
| L03, L07 | Process isolation, deliberately shared memory, thread-specific execution state |
| L08–09 | Ready/running/blocked, dispatch and preemption; scheduling does not guarantee a particular order |
| L10 | Interleaving versus simultaneous execution; resource contention and dependencies |

**Closed-notes recall:** (1) Can two threads of one process access its shared heap? (2) Does each thread have its own logical execution state? (3) Can operations from two threads interleave on a single CPU? (4) Does a blocked thread merely wait for a CPU? (5) Does a process switch necessarily occur on each kernel entry? (6) Does adding a second hardware context automatically make shared updates correct?

**Recall key:** (1) Yes, subject to the program's memory and access rules. (2) Yes, including program counter and registers. (3) Yes. (4) No; it awaits an event. (5) No. (6) No; correctness still needs coordination. Correct all six independently. Revisit [07-threads-and-process-resource-sharing.md](07-threads-and-process-resource-sharing.md), [08-process-states-scheduling-and-context-switches.md](08-process-states-scheduling-and-context-switches.md) and [10-concurrency-versus-parallelism.md](10-concurrency-versus-parallelism.md) if needed.

## 3. Fundamental concepts and internal working

### 3.1 Shared state and invariants

A resource is something an execution unit uses: data, a file, a queue, an object or a limited service slot. **Shared state** is information that multiple participants can access. **Mutable** means it can change. Shared immutable data can often be read concurrently without coordinating updates, but publication and lifetime must still be correct under the applicable model. Separate process address spaces do not automatically share variables; threads typically share their process's address space, and processes may communicate or map explicitly shared resources.

An **invariant** is a condition the system must preserve at the relevant observation boundaries. Examples:

| Resource | Example invariant |
|---|---|
| Counter | After all successful increments finish, final value = initial value + number of increments |
| Inventory | No more units are reserved than are available; count stays nonnegative |
| Work queue | A job is not assigned to two workers unless the protocol explicitly permits duplicates |
| Account ledger | A completed transfer has matching debit and credit entries under the modeled transaction rules |

The invariant states what correctness means; a lock is a mechanism for enforcing a particular protocol. A lock is not itself the invariant. Intermediate values may temporarily violate a boundary invariant inside a protected operation if other participants cannot observe them and the invariant is restored before release.

### 3.2 Race condition versus data race

A **race condition** is an order- or timing-dependent correctness problem. For example, two workers may each check that a job is unassigned before either marks it assigned. Both could proceed if the check and claim are not coordinated. The operations could be individually atomic and the protocol still wrong.

A **data race** is more specific: under a language's concurrency and memory model, conflicting accesses to the same memory location (at least one writes) occur without the required synchronization. Exact definitions depend on the language; for example, C and C++ define data races with formal memory-model rules, and a data race in ordinary non-atomic accesses can cause undefined behavior. This is not a universal rule for every language or runtime. Do not predict the result of actual racy native code from a paper trace. Memory ordering, visibility and language-specific guarantees are deferred.

| Situation | Reasoning |
|---|---|
| Two reads of already safely published, unchanged data | No conflicting write in the stated interval |
| Two unsynchronized updates of the same non-atomic variable | Potential data race under applicable language rules; also an order-dependent correctness risk |
| Two atomic checks followed by separate atomic updates | No data race on those correctly used atomic variables, but a multi-operation race condition may remain |
| A task waits for a held lock that is eventually released | Ordinary contention, not by itself deadlock |

### 3.3 Execution steps and interleaving

A human-readable statement such as `X = X + 1` need not be one indivisible operation. In a conceptual load/operate/store model, an actor reads a shared value, computes using private execution state, and stores a result. In real programs a compiler may emit different instructions, combine operations or reorder them subject to the language model; an instruction count alone does not establish an atomicity guarantee. An atomic operation provides a specified indivisibility guarantee for participating accesses under its contract, not for arbitrary nearby code.

```text
Process P (conceptual, shared address space)
             [shared variable X]
              ^             ^
          read/write     read/write
              |             |
     Thread A: local a   Thread B: local b
     own execution       own execution
         context             context
             \             /
              OS dispatch / interleaving
```

The local temporaries are separate in the model; the shared value is common. The OS scheduler can switch between runnable actors at a permitted point. On multiple contexts operations can also overlap. It is the program's synchronization protocol, not an assumed scheduling order, that must protect correctness.

### 3.4 Critical section and mutual exclusion

A **critical section** is a region of execution that must obey a shared-state protection rule. For an exclusive counter update, it contains the whole read–increment–write sequence. **Mutual exclusion** ensures at most one participant holds the relevant exclusive lock at a time. A mutex is one common mechanism with acquisition and release rules (typically ownership by the acquiring thread for a mutex API; exact behavior depends on the type and platform). The lock must be shared by all relevant actors, not separately instantiated per actor. Readers of protected state also need to follow the appropriate protocol where required.

```text
           attempt acquire agreed lock L
                       |
             +---------+---------+
             |                   |
          available            held
             |                   |
      acquire / own L        wait or retry
             |                   |
      [critical section]         |
      read / compute / write     |
             |                   |
      restore invariant          |
             |                   |
      release L  --------> eligible contender
```

This is an educational control-flow diagram, not a particular mutex implementation. A waiting contender may block or use another allowed acquisition strategy, depending on its API. When it becomes eligible, the scheduler must still dispatch it; notification alone does not guarantee immediate acquisition or fairness. A lock must be released correctly on all paths under the chosen API, including error handling. A failure while holding a lock can require special recovery; robust mutexes, exception-safe ownership and APIs are later topics.

## 4. Mathematical foundations and notation

| Symbol | Meaning |
|---|---|
| X | Shared integer counter |
| X0 | Initial shared value |
| a, b | Private temporary values of actors A and B |
| r, i, w | Read, increment local temporary, write back |
| L, M, N | Exclusive locks (not memory values) |
| n | Number of completed increments |
| `—` | Not yet initialized or not applicable, not zero |
| `A → M` | Task A requests lock M in a resource-allocation graph |
| `M → B` | Lock M is owned by task B |

Assumptions: two actors, each with three indivisible *model* steps in program order `r → i → w`; a single shared integer; exact arithmetic without overflow; no other actor, exception, cancellation, hidden update or memory reordering; both eventually complete. This is a sequentially consistent paper model, meaning we analyze a single total order of steps consistent with each actor's program order. It is not executable language code or a hardware memory-ordering guarantee.

The intended result is `Xfinal = X0 + n`. For two successful increments, `Xexpected = X0 + 2`. Define lost increments for these fixtures as `Xexpected − Xobserved_model`. The number is a model calculation, not a measured application failure rate. The model's word "observed" means read from the simulated ledger, not live OBS evidence.

## 5. Worked example — original roadmap lost-update trace

Start with X=0. Each actor intends to increment X once. Follow all six steps, keeping local values distinct from the shared value.

| Step | Actor | Action | Local A | Local B | X |
|---|---|---|---:|---:|---:|
| 0 | — | initial | — | — | 0 |
| 1 | A | read | 0 | — | 0 |
| 2 | B | read | 0 | 0 | 0 |
| 3 | A | increment | 1 | 0 | 0 |
| 4 | B | increment | 1 | 1 | 0 |
| 5 | A | write | 1 | 1 | 1 |
| 6 | B | write | 1 | 1 | 1 |

At step 1 A copies X into a. B reads the same value at step 2 before A writes. Steps 3 and 4 modify only the private temporaries. Step 5 writes 1 into X. Step 6 writes B's stale-derived value 1, not 2. Thus `Xexpected = 0 + 2 = 2`, `Xfinal = 1`, and the model loses `2 − 1 = 1` increment. Neither local addition is wrong. The overall shared update violates its invariant.

```text
Actor A: read 0 ---- increment 1 ---- write 1
Actor B:      read 0 ---- increment 1 ---- write 1
Shared X: 0 -------------------------- 1 ------ 1
          direction of model steps ----------------->
```

The lines convey ordering, not exact elapsed durations. The table is authoritative for individual steps. Preemption between read and write can permit this outcome even if a CPU executes only one actor at a time.

### 5.1 Correct whole-update locking

Use the same lock L for both updates. A acquires it, completes all three steps, restores the counter invariant for its completed update and releases it. B then acquires L, reads the newer value and completes its own update. In this successful trace no other shared update can occur between an owner's read and write.

| Step | Actor | Action | Owner of L after step | a | b | X |
|---|---|---|---|---:|---:|---:|
| 0 | — | initialize | free | — | — | 0 |
| 1 | A | acquire | A | — | — | 0 |
| 2 | A | read | A | 0 | — | 0 |
| 3 | B | request; wait | A | 0 | — | 0 |
| 4 | A | increment | A | 1 | — | 0 |
| 5 | A | write | A | 1 | — | 1 |
| 6 | A | release | free | 1 | — | 1 |
| 7 | B | acquire | B | 1 | — | 1 |
| 8 | B | read | B | 1 | 1 | 1 |
| 9 | B | increment | B | 1 | 2 | 1 |
| 10 | B | write | B | 1 | 2 | 2 |
| 11 | B | release | free | 1 | 2 | 2 |

The release-to-acquire interval is a logical ordering; it does not claim a real OS must schedule B next. If B acquires first instead, the serialized order reverses but the same two increments produce 2 under the assumptions.

### 5.2 Why a write-only lock fails

Suppose both reads and local increments happen outside L. Only writes acquire L. Each write is now exclusive, but both actors may already hold stale value 1. A acquires, writes 1, releases; B acquires, writes 1, releases. X remains 1. The two writes did not occur simultaneously; the **read-to-write dependency** was not protected. In an actual language, unprotected reads may themselves violate the synchronization rules; the paper example demonstrates failure even with orderly model accesses.

### 5.3 Atomic read-modify-write awareness

An appropriate atomic increment combines the read, addition and update under an indivisible operation contract. Two successful increments of the same properly accessed atomic counter give 2 in this simple no-overflow model. This does not mean all atomic operations are lock-free or all multi-step workflows become safe.

Consider one available reservation. A reads 1 using an atomic load, B reads 1 using an atomic load, both decide to reserve, then each atomically subtracts 1. X becomes −1. Each load or subtraction could be individually atomic while the combined check-and-reserve protocol is wrong. A coordinated conditional reservation, such as an appropriate transaction or mutually exclusive check-and-update, would be needed. Implementation and memory-ordering guarantees are deferred to L17 and later programming topics.

## 6. Enumerating all order-preserving interleavings

We have six positions. Choose three positions for A's steps, leaving the other three for B. The first A means A reads, the second A means A increments its local value, the third A means A writes. The same rule applies to B. This ensures no actor writes before it has computed its value.

The count is a combination, because the chosen three positions determine the order-preserving schedule. Derive it by counting ordered choices: there are 6 choices for the first selected position, 5 for the second, 4 for the third. Each unordered set is counted `3 × 2 × 1 = 6` times. Therefore:

`C(6,3) = (6 × 5 × 4)/(3 × 2 × 1) = 120/6 = 20`.

This is foundational counting only; general combinatorics is deferred. The table uses the original X0=0 model, no locks. Cover the results and generate the sequences yourself before consulting the reference.

| No. | Actor order | Final X | Classification |
|---:|---|---:|---|
| 1 | `AAABBB` | 2 | Correct |
| 2 | `AABABB` | 1 | Lost update |
| 3 | `AABBAB` | 1 | Lost update |
| 4 | `AABBBA` | 1 | Lost update |
| 5 | `ABAABB` | 1 | Lost update |
| 6 | `ABABAB` | 1 | Lost update |
| 7 | `ABABBA` | 1 | Lost update |
| 8 | `ABBAAB` | 1 | Lost update |
| 9 | `ABBABA` | 1 | Lost update |
| 10 | `ABBBAA` | 1 | Lost update |
| 11 | `BAAABB` | 1 | Lost update |
| 12 | `BAABAB` | 1 | Lost update |
| 13 | `BAABBA` | 1 | Lost update |
| 14 | `BABAAB` | 1 | Lost update |
| 15 | `BABABA` | 1 | Lost update |
| 16 | `BABBAA` | 1 | Lost update |
| 17 | `BBAAAB` | 1 | Lost update |
| 18 | `BBAABA` | 1 | Lost update |
| 19 | `BBABAA` | 1 | Lost update |
| 20 | `BBBAAA` | 2 | Correct |

Only `AAABBB` and `BBBAAA` serialize the entire updates. All other legal interleavings allow the second reader to read the initial value before the first writer completes, so the two writes store X0+1. Each actor still completes all three steps. Count check: 18 lost-update schedules + 2 correct schedules = 20. Repeating with X0=10 gives 18 cases ending in 11 and two ending in 12. Do not count invalid orders in which an actor executes its own write before its read.

The fraction `18/20 = 0.9 = 90%` describes the proportion of the enumerated model schedules with a lost update. It would be a probability only under an additional assumption of a uniformly chosen sequence. Real schedulers, timing, compiler transformations and hardware do not generally satisfy that assumption; it is not a measured race probability.

**Independent verification method:** draw six boxes, put three A tokens in ascending combinations of positions, fill remaining boxes with B, and replay each row with a shared X card and separate a/b cards. As a second check, ask whether one complete sequence occurs before the first read of the other. Do not merely count table rows without checking outcomes. A single valid counterexample suffices to disprove correctness for this model; a passing trace does not prove all possible interleavings are correct.

## 7. Deadlock intuition and internal mechanisms

### 7.1 Two-lock deadlock

A lock can prevent a harmful interleaving, but acquiring more than one exclusive lock introduces dependencies. In the classic model, A owns L and requests M. B owns M and requests L. Both must acquire the requested lock before they can finish and release their held lock. There is no outside release, cancellation or recovery in this example.

| Event | L owner | M owner | A state | B state |
|---|---|---|---|---|
| Start | free | free | ready | ready |
| A acquires L | A | free | may progress | ready |
| B acquires M | A | B | may progress | may progress |
| A requests M | A | B | blocked on M | may progress |
| B requests L | A | B | blocked on M | blocked on L |

```text
Resource-allocation graph (single-instance exclusive locks)

          requests          owns
     A --------------> M ---------> B
     ^                               |
     | owns                          | requests
     |                               v
     +--------------- L <------------+

Cycle: A → M → B → L → A
Task → lock = request; lock → task = ownership.
```

The corresponding wait-for graph collapses resources into task dependencies: `A → B → A`, where each arrow means the first task waits for a resource held by the second. In this fixed, single-instance, no-recovery model the cycle identifies deadlock. In more general resource-allocation models with multiple interchangeable instances, a cycle is not automatically sufficient proof. A snapshot may also be incomplete or stale. Do not use this simple graph as a universal production detector.

### 7.2 Four necessary conditions (classic reusable-resource model)

| Condition | Meaning | In the two-lock example |
|---|---|---|
| Mutual exclusion | A resource cannot simultaneously be held by multiple competing actors | L and M are exclusive |
| Hold and wait | A task holds at least one resource while waiting for another | A holds L while awaiting M; B holds M while awaiting L |
| No preemption | Held resources cannot simply be forcibly taken away under the modeled resource protocol | Each owner releases only when allowed by its own protocol |
| Circular wait | A closed chain of resource dependencies exists | A waits for B; B waits for A |

Here **no preemption of resources** is not the same as non-preemptive CPU scheduling. The OS may preempt a thread's CPU execution while its mutex remains owned. Neither more CPU cores nor changing CPU priority alone breaks a fixed resource cycle. Removing a necessary condition prevents this form of deadlock, not every possible failure to make progress.

### 7.3 Consistent lock ordering

Assign an agreed total order `L < M` meaning acquire L before M whenever both are needed. It is a protocol ordering, not an OS scheduling priority. Each actor follows it, and releases locks after its protected work (commonly in reverse order). An actor may need only M, but must not then request L while holding M.

| Event | L owner | M owner | Reason |
|---|---|---|---|
| A acquires L | A | free | first lock |
| B requests L | A | free | B waits without owning M |
| A acquires M | A | A | higher-order lock free |
| A finishes, releases M then L | free | free | A restores invariant and releases |
| B acquires L then M | B | B | B can progress when dispatched |
| B finishes, releases M then L | free | free | both complete |

Why this prevents a cycle involving these ordered locks: every nested request must go from a lower-ranked held lock to a higher-ranked requested lock. A circular chain would require a rank to be strictly greater than itself after following all edges, which is impossible. This is a reasoning argument under the specified ordering protocol, not a guarantee of fairness, freedom from other resource dependencies, or correct cleanup. If one participant violates the order, the guarantee no longer follows.

### 7.4 Prevention, avoidance, detection and recovery (awareness)

Prevention designs a protocol that excludes a necessary condition; consistent ordering prevents circular wait for the covered locks. Avoidance considers whether granting a resource request could make future completion impossible under declared resource requirements; more advanced algorithms require additional information and are deferred. Detection identifies an existing deadlock from sufficient dependency evidence, then recovery needs an authorized, application-specific plan, such as a transaction rollback where supported. A timeout only shows that an operation did not finish by a deadline; it is not proof of deadlock. Abandoning locks or blindly retrying a partially completed operation can violate invariants or cause livelock. No forced process termination, timeout configuration, production recovery actions or live lock experiments are part of this lesson.

## 8. Distinguishing concurrency failures

| Pattern | Progress and correctness | Example | Evidence to seek |
|---|---|---|---|
| Race condition | Work can finish with an incorrect result depending on ordering | Lost update | Step trace and invariant violation |
| Data race | Language-specific conflicting access without required synchronization | Unsynchronized non-atomic read/write under C-like model | Language/API contract and access/synchronization analysis |
| Ordinary contention | One task waits while owner is able to finish and release | A holds L briefly; B waits | Owner and release path, subsequent progress |
| Deadlock | Participants cannot proceed under fixed unresolved dependencies | A holds L and awaits M; B holds M and awaits L | Complete dependency cycle and no release path in this model |
| Starvation | One task repeatedly misses service while others continue | Repeated acquisition favors other contenders | Per-task waits and repeated service of others |
| Livelock | Participants keep changing state but useful progress is absent | Both repeatedly withdraw and retry in step | Repeated retries without completed work |

Deadlock can occur with low CPU use because participants are blocked. Livelock can consume substantial CPU, or not, depending on retry behavior. Starvation requires evidence of a persistent service deficit, not one delayed operation. A high CPU percentage, slow response or two runnable tasks alone cannot diagnose any of these failures. A finite trace can illustrate patterns, but cannot establish indefinite starvation or livelock without additional model assumptions or evidence.

## 9. Guided practical activity — paper only

### 9.1 Materials, preparation and safety

Use six paper slips labeled A:r, A:i, A:w, B:r, B:i, B:w; a shared counter card; two local cards; and three lock cards L, M, N. Keep all original data and corrections in [learning-notes.md](learning-notes.md). The activity uses no native concurrency, command or system settings. If no materials are available, write the ledger in a text editor or on paper. A paper cycle is the expected end of a model exercise, not a reason to operate on a live process.

### 9.2 Lost-update and corrected trace from X=10

1. Set X=10, temporaries uninitialized. Place A:r, B:r, A:i, B:i, A:w, B:w. Predict the outcome before moving cards.
2. On each step update only the relevant local or shared card. Record step, actor, action, a, b and X. Compare with the expected two increments.
3. Reset X=10. Place L with A, move its three steps consecutively, return L, pass L to B, then complete B's three steps. Record ownership as well as values.
4. Reset again and repeat the write-only lock variant. Explain why exclusive writes alone cannot repair the stale reads.
5. Independently enumerate the 20 sequences of §6 for X=10. Count outputs and compare to the earlier characterization. Record only CALC/MODEL, not OBS.

Check after attempt: unprotected ordering yields 11; whole-update locking yields 12; write-only locking can yield 11. All 20 model orders yield either 11 (18 cases) or 12 (2 cases). Use different starting values on retest. A successful trace does not prove arbitrary language-level code thread-safe.

### 9.3 Three-task wait-for graph

Give A lock L, B lock M, C lock N. A requests M, B requests N, C requests L. Draw ownership and request edges separately, then collapse to task edges. Predict whether any task can finish while all release actions depend on the next requested lock.

```text
Resource graph: A → M → B → N → C → L → A
Wait-for graph: A → B → C → A
```

All arrows must follow the declared legend. Under the fixed single-instance model with no cancellation, all three wait for each other. Now reset the simulation and enforce L < M < N. A requests L then M; B requests M then N; C must request L before N (not hold N while requesting L). One legal successful order is A acquires both, finishes and releases; B acquires both, finishes and releases; C acquires both, finishes and releases. Other valid interleavings are possible. Draw one schedule in which a task waits without creating a cycle; for example B owns M and then N while A holds L and waits for M, and C waits for L without owning N. B finishes and releases, A finishes and releases, C proceeds. Confirm no cycle and all requested resources eventually released in that trace; no fairness guarantee is inferred.

### 9.4 Evidence and verification record

| Required field | Learner entry |
|---|---|
| Date, topic and evidence ID | fill |
| Route and assumptions | paper / MODEL; fill initial X, actor order and lock model |
| Prediction | fill before replay |
| Original trace and calculated final X | fill; preserve original |
| Invariant and correct reference outcome | fill |
| Verification method and correction | independent replay / counting / graph; fill |
| Trade-off and uncertainty | fill |
| Safety and cleanup | paper only; no native process activity |
| Mastery score | unassessed until independent attempt |

Use SAMPLE for supplied inputs, CALC for derived numbers, MODEL for assumptions and traces, FACT for documented platform behavior with source/version in the separate notes, UNKNOWN for inaccessible evidence, DESIGN for chosen study rules. OBS is reserved for actual dated observations; moving paper cards does not establish native OS behavior. Live tool competency is not exercised in this lesson.

## 10. Independent practice — attempt before solutions

All examples below assume the same sequentially consistent paper model unless explicitly stated. No commands, code or live lock manipulation are needed.

**Exercise 1 — counter:** X0=20, order `ABB AAB` (ignore spaces). Write a six-step ledger, compare the result with two successful increments, then provide a serialized trace with the same initial value.

**Exercise 2 — incorrect protection:** X0=7. Two actors read before either writes; both increments and final writes occur normally, with the same lock held only during each write. Compute final X and show exactly which operation scope must be protected. Explain why a per-actor private lock is also insufficient.

**Exercise 3 — graph:** A owns L and requests M. B owns M but needs no additional lock and will release it after finishing. Draw the resource and wait-for graph and classify the current wait. Modify only B's request to create a deadlock. Identify the four conditions in the modified scenario.

**Exercise 4 — atomic reservation:** initial available count=1. Two actors each perform an atomic load, decide whether to reserve, then perform an atomic subtraction. Construct an ordering in which both decide to reserve and calculate final count. Describe the intended invariant and one conceptual correction.

**Exercise 5 — failure triage:** classify each scenario: (a) two workers complete a job twice due to an unsafe check/claim; (b) A and B each retain a lock while waiting for the other; (c) one waiting worker is continually bypassed by successful competitors; (d) two workers repeatedly withdraw and retry without committing work; (e) a worker waits 4 ms for an owner that then releases. Explain why CPU utilization cannot decide among these patterns.

### 10.1 Worked solutions

1. `ABBAAB`: A reads 20; B reads 20; B increments to 21; A increments to 21; A writes 21; B writes 21. Expected 22, final 21, one lost increment. `AAABBB` produces 22: A reads 20 and writes 21, B reads 21 and writes 22. The sequence is a model trace, not executable code.
2. Both read 7 and compute 8. The lock serializes writes of 8; expected 9, final 8. Protect the whole read–increment–write with the same lock, including all competing access that must follow the protocol. Two private locks can each be held at the same time and do not mutually exclude the shared update.
3. Resource edges A→M, M→B, L→A. Wait-for edge A→B only; ordinary contention under the stated progress assumption. Adding B→L creates A→M→B→L→A. Both locks exclusive; both hold one and wait; no forced resource release; closed wait cycle. Consistent L-before-M ordering prevents that cycle when followed by both.
4. A reads 1, B reads 1, A subtracts 1 (count 0), B subtracts 1 (count −1). Invariant: at most one reservation from a single available unit and count nonnegative. Protect the entire check-and-update under an agreed protocol, or use a correctly designed conditional atomic or transactional mechanism, not merely individual atomic operations.
5. (a) race condition, not enough evidence to classify a language data race; (b) deadlock in fixed no-release model; (c) starvation under continual-bypass assumption; (d) livelock under continued retries without progress; (e) ordinary contention. CPU utilization does not reveal ownership, dependencies, correctness or long-term progress by itself.

## 11. Engineering trade-offs and downstream relevance

### 11.1 Correctness first, performance second

Locks can serialize critical work. A coarse lock covers many operations and may simplify reasoning, but unrelated work may wait behind it. Fine-grained locks may allow independent work to progress concurrently, but add more ownership rules and potential lock-order conflicts. Neither granularity is inherently best. Keep the protected invariant complete; avoid holding a lock across unrelated slow work when the invariant can safely be preserved otherwise. Do not shorten a critical section by moving an essential read or write outside it merely to improve throughput.

For a simple MODEL, two independent updates each require 2 ms of protected CPU work. If they use the same exclusive lock, those two protected intervals cannot overlap. With no overhead and immediate dispatch, earliest completion of both protected updates is 4 ms from their start. If they truly concern independent resources with separate valid protection protocols and two equivalent contexts, they could complete in 2 ms. If they update the same invariant, the second assumption is invalid; changing locks for speed may break correctness. Ideal ratio `4/2=2×` is not a measured speedup and does not account for lock acquisition, cache traffic, waiting or errors.

| Design choice | Potential benefit | Limitation |
|---|---|---|
| Single shared mutex | Simple mutual exclusion rule | Serialized protected work; possible contention |
| Finer-grained locking | Independent resources can progress concurrently | More complex invariants and order rules |
| Suitable atomic update | Single-object indivisibility | Does not automatically protect multi-object workflow or ensure lock-free execution |
| Process separation | Stronger address-space isolation | Shared external state still needs coordination; IPC overhead |
| Immutable/shared-read-only data | Fewer update conflicts | Publication/lifetime and updates still need correct design |

Contention can create waiting, scheduler work and locality costs; cache coherence and memory ordering details are deferred. No universal overhead or fairness guarantee follows from using a lock. Even a deadlock-free protocol can have starvation or incorrect results. Correctness is assessed against an invariant and a progress requirement, not only elapsed time.

### 11.2 Industry application map (awareness)

| Engineering discipline | Why this lesson matters | Later depth |
|---|---|---|
| Software/backend engineering | Two handlers updating a shared cache or claiming one job | Thread-safe data structures, transactions, idempotency |
| Data engineering | Multiple workers updating pipeline metadata or partition state | Transactional metadata, orchestration, distributed coordination |
| DevOps/SRE/platform | Competing operations modify shared deployment state | Workflow ownership, state reconciliation, failure recovery |
| ML/MLOps | Concurrent dataset preparation or model registry updates | Worker pools, artifact consistency and lifecycle coordination |
| GenAI and agent engineering | Two agents claim the same work or mutate shared tool/session state | Durable execution, deduplication, explicit state and approval protocols |
| AI infrastructure | Concurrent requests update shared model caches or reserve bounded resources | Runtime-specific synchronization, capacity management and profiling |

These are analogies to shared-state invariants, not instructions to use an in-process mutex across machines. Distributed systems can have network delays, separate processes, partial failures and retries; their coordination mechanisms require dedicated treatment. A successful test run with no visible race does not establish production safety. For later debugging, collect the relevant ownership, ordering, state and progress evidence instead of assuming CPU load explains a symptom.

## 12. Common mistakes and misconceptions

| Mistake | Correct reasoning |
|---|---|
| Races require simultaneous CPUs | Single-context interleaving can also violate the invariant |
| An increment is always atomic | Atomicity depends on operation and contract, not source-line appearance |
| Shared state automatically means a data race | Conflicting access and applicable synchronization rules matter |
| Race condition and data race are identical | The former is broader and may arise with correctly used individual atomics |
| Only writes need a lock | Protect the complete dependency/invariant, including relevant reads |
| Each thread can use its own unrelated lock | Competing actors need an agreed common protocol |
| Mutex guarantees fairness or full application correctness | It provides particular guarantees, not every progress or application property |
| CPU preemption releases all owned locks | CPU scheduling and resource ownership are distinct |
| Every wait means deadlock | An owner may be able to release the resource normally |
| Every graph cycle proves deadlock in every model | The fixed single-instance assumptions matter |
| Timeout proves deadlock | Delay has multiple possible causes |
| A lock order solves every failure | It prevents covered circular waits, not starvation, leaks or unrelated dependencies |
| 18/20 predicts real race frequency | It is a count of equally enumerated paper orders, not a measured probability |
| High CPU means race; low CPU means safe | CPU use is not correctness or progress evidence |

## 13. Independent assessment and mastery gate

### 13.1 Closed-notes assessment

Do not consult the worked tables or key until completing the tasks. The roadmap requires fresh independently generated traces at X=10. Use the supplied model assumptions, but generate your own valid actor order; if you already memorized the guided trace, choose a different nonserial order.

1. Define shared mutable state and invariant. Give a new shared-resource example.
2. Distinguish race condition from language-level data race, including an example involving individually atomic operations.
3. Starting at X=10, produce a six-step lost-update trace with private temporaries and a final value of 11. Verify the order of each actor's steps.
4. Reset to X=10 and produce a correct serialized trace with agreed lock ownership/release and final value 12. Explain why a write-only lock fails using an explicit stale-read trace.
5. Derive the count of 20 legal interleavings and independently classify their possible final X values and counts. Explain the limit of the 90% calculation.
6. Draw resource-allocation and wait-for graphs for A owning L and requesting M, B owning M and requesting L. Label request and ownership arrows and all four conditions. Specify no outside release/cancellation.
7. Explain and draw one successful acquisition ordering after imposing L before M. Distinguish CPU preemption from resource preemption.
8. Identify the three distinct progress-failure patterns deadlock, starvation and livelock, and contrast them with ordinary contention. Explain why CPU measurements alone are insufficient.
9. Explain one coarse-versus-fine-grained locking trade-off and why atomic increment does not solve every multi-step invariant.
10. Record a redacted, reproducible notes entry with assumptions, ledger, independent check, limitation, source/section record, correction if needed and safety status. Confirm no native race/deadlock was created.

### 13.2 Assessment key — consult only after attempt

For task 3 one valid order different from the guided alternating trace is `AABBAB`: A reads 10 and increments to 11; B reads 10 and increments to 11; A writes 11; B writes 11. For task 4, use B then A with one shared lock: B acquires, reads 10, computes 11, writes 11, releases; A acquires, reads 11, computes 12, writes 12, releases. If only writes acquire the lock, the earlier loads can both read 10; then both writes store 11. For task 5 use §6's combinatorial reasoning; 18 orders yield 11 and two yield 12, with no probability claim without an explicit distribution. For tasks 6–7 the cycle is `A → M → B → L → A` and the task graph `A → B → A`; use §7's four conditions and ordered acquisition explanation. For remaining tasks, compare the mechanisms and examples with §§3, 8, 9 and 11, not mere memorized terminology.

### 13.3 Mandatory score-2 criteria

Use 0 = unable/incorrect, 1 = guided/partial, 2 = independent and correct with evidence. Require every gate at score 2, not an average. Safety and evidence-integrity vetoes apply.

| Gate | Required evidence for score 2 | Remediation and fresh retest |
|---|---|---|
| L11-G1 | Explain shared state, invariant, race/data-race distinction; valid X=10 lost-update trace with all temporaries and final 11; correct 20-order reasoning | Replay a new valid order at a different initial X, then return to X=10 independently |
| L11-G2 | Valid serialized X=10 trace with lock ownership, final 12, explanation of whole-update and write-only failure; atomicity limitation | Draw the lock ledger and test alternate actor order; new reservation example |
| L11-G3 | Correct two-lock graph, both arrow types, four conditions, ordered acquisition and three-task cycle explanation | Rebuild using new resource labels; show successful release path |
| L11-G4 | Distinguish deadlock, starvation, livelock and ordinary contention; explain trade-offs and evidence limits | Classify fresh fictional scenarios and justify by progress/dependency evidence |
| L11-G5 | Reproducible redacted notes, correct provenance, independent verification and corrections; no live race, unsafe control or fabricated evidence | Repeat paper route with fresh data; repair evidence or safety issue before advancement |

If the key was seen too early, choose different actor orders and fresh starting X, solve and verify using two methods (manual replay and ordering characterization or peer check), then independently meet the required X=10 gate. Do not advance merely because the lesson is read. Live experimentation is not a prerequisite or substitute for mastery.

## 14. Learning record and downstream handoff

Complete L11 in [learning-notes.md](learning-notes.md): date/topic path, prerequisites, concise definition, one annotated lost-update diagram and calculation, whole-update lock trace, graph with labels, one misconception corrected, trade-offs, uncertainty, deferred depth, source/section record, evidence ID and score. Record the actual reviewed source and section in the separate notes using the roadmap's R01 and R15 register; source verification records remain outside the theoretical lesson. Use the learning notes' error categories (conceptual, arithmetic, unit, identity, assumption, safety, evidence, tool mismatch), with one fresh retest for each failed competency. The known G CPU-counter inconsistency is unrelated to this lesson and no G CPU data are used.

This lesson contributes to O05 and prepares O08. Revisit L11 after [17-mutexes-semaphores-condition-variables-and-atomic-operations.md](17-mutexes-semaphores-condition-variables-and-atomic-operations.md), when the primitive selection and synchronization distinctions will be developed further. Practice and assessment remain separate in [practice-questions.md](practice-questions.md) and [module-review-and-mastery-check.md](module-review-and-mastery-check.md).

**Next scheduled lesson:** [12-interprocess-communication-pipes-shared-memory-and-sockets.md](12-interprocess-communication-pipes-shared-memory-and-sockets.md). Separate processes need explicit communication mechanisms, and shared-memory access needs coordination. Advance only after L11 mastery and explicit instruction.
