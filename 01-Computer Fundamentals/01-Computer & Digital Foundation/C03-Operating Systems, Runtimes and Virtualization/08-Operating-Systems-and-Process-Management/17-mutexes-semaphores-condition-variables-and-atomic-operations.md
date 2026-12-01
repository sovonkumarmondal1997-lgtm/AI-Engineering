# 17 — Mutexes, Semaphores, Condition Variables and Atomic Operations

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `08-Operating-Systems-and-Process-Management/`  
**File:** `17-mutexes-semaphores-condition-variables-and-atomic-operations.md`  
**Lesson:** L17 — Synchronization primitives and correctness invariants  
**Version:** 1.0 — instructional-design baseline  
**Module outcome:** O08; supports O05, O06 and O10.

## 1. Introduction and purpose

Consider a model-serving application that receives requests from several clients. It has two available worker slots, a queue of pending requests, and a shared counter recording completed requests. Several threads may operate on these resources concurrently. They must avoid exceeding capacity, corrupting the queue, losing counter updates, or reading a result that has not yet been published. These are different coordination problems. A single kind of synchronization primitive is not automatically the best answer to every one of them.

In L11, two threads each read, incremented and wrote the same counter. Some legal paper interleavings lost an update. You also traced a circular dependency between two exclusive locks. In L12, shared memory allowed separate processes to communicate but did not by itself coordinate publication or consumption of data. This lesson develops a small vocabulary of synchronization mechanisms that helps engineers reason about those cases. The goal is to select a mechanism based on a precise guarantee, define a protection protocol and test the resulting invariant, rather than merely surround arbitrary code with locks.

At this stage, all synchronization operations are conceptual. You will use cards, tokens and state ledgers. Do not implement native synchronization APIs, reproduce an actual data race, force contention, or execute a deadlock. No special permissions, software installations or system modifications are necessary.

### 1.1 Learning objectives

By the end of this lesson, independently:

1. Distinguish mutual exclusion, counting permits, predicate-based waiting and indivisible operations.
2. Explain mutex ownership and the extent of the critical section required to preserve an invariant.
3. Trace a counting semaphore with capacity two and capacity three, including a blocked acquisition, release and subsequent successful acquisition; verify permit conservation at every step.
4. Distinguish a binary semaphore protocol from an owner-tracking mutex and explain why initial value one does not necessarily impose maximum one.
5. Explain why a condition-variable wait releases its associated lock and reacquires it before successful return, and why the predicate must be rechecked.
6. Demonstrate the difference between one atomic read-modify-write and a multi-operation logical race using the inventory example.
7. Select appropriate primitives for four fresh coordination problems and describe limitations of each.
8. Relate contention, waiting, wakeups and correctness to scheduling, worker pools and data pipelines without claiming a universal performance or fairness guarantee.

### 1.2 Scope and depth

| Depth | Competency |
|---|---|
| M — Master independently | Primitive selection; mutex ownership; semaphore conservation and capacity; condition predicate and wait/recheck protocol; atomic increment versus multi-operation race; correct paper traces |
| I — Introductory awareness | Contended blocking and wakeup; binary semaphore protocol; priority inversion, convoy effects; fairness and implementation variability |
| D — Defer implementation | Native APIs, memory-ordering rules and barriers, futex internals, lock-free algorithms, distributed locks, language memory models, performance tuning and formal verification |

Evidence vocabulary: FACT is documented behavior in the named interface and scope; MODEL is a simplified conceptual execution; SAMPLE is fictional input or observation; CALC is a derived result; OBS is a real authorized observation; UNKNOWN is unestablished information; DESIGN is a proposed engineering or learning choice. The token exercises below are MODEL/CALC, never measured evidence of operating system behavior.

## 2. Prerequisites and foundational recall

| Prerequisite | What to recall |
|---|---|
| Modules 04–05 | CPU load/operate/store, registers, virtual addresses, shared backing |
| L03–04 | Protection domains, OS interfaces, kernel entry versus execution switch |
| L07 | Shared process resources and per-thread execution context |
| L08–10 | Ready/running/blocked, preemption, fairness, interleaving and parallel execution |
| L11 | Lost updates, shared mutable state, critical sections, circular wait and lock order |
| L12 | Shared memory and explicit coordination; bounded pipe buffer versus predicate |
| L16 | Multiple execution identities and inherited resource references; fork restrictions awareness |

Entry diagnostic: Can two threads access the same heap object? Does a private stack automatically have separate process-level protection? Can concurrency occur on one logical CPU? Can a blocked thread be ready to execute immediately? Why did the two increments in L11 produce one in some traces? What does a consistent lock order prevent? Does mapping a shared region make its contents safe to consume without coordination?

Expected recall: yes; no; yes; not until the blocking condition is resolved; the read and write operations were interleaved so both used the same old value; a cycle of acquisition dependencies under the stated ordered-lock model; no. If any distinction is unclear, revisit [L07](07-threads-and-process-resource-sharing.md), [L08](08-process-states-scheduling-and-context-switches.md), [L11](11-race-conditions-locks-and-deadlock-intuition.md) and [L12](12-interprocess-communication-pipes-shared-memory-and-sockets.md) before advancing.

## 3. Synchronization fundamentals

### 3.1 The problem is a shared-state protocol

Synchronization coordinates execution units and access to resources. A **primitive** provides a particular low-level operation or guarantee; a **protocol** specifies how participants use it; an **invariant** is a property that must hold at the relevant observation or operation boundaries. For example, a worker pool with two permits must not admit a third active holder. A queue removal must not proceed if the queue is empty. A shared counter must reflect all committed increments. A primitive does not know the business meaning of a request, the correctness of a counter, or which data needs protection. Those responsibilities remain with the application design.

Distinguish safety (nothing forbidden occurs, such as two owners of one ordinary mutex) from progress (useful work eventually advances under the stated assumptions). Mutual exclusion can preserve safety while a deadlock destroys progress. Fairness is a separate policy property; it concerns how competing requests are served. A safe lock is not necessarily fair or free of starvation. A finite example does not establish correctness for arbitrary execution histories.

### 3.2 Primitive comparison (core reference)

| Primitive | Core purpose | Key rule in model | What it does not ensure |
|---|---|---|---|
| Mutex | mutual exclusion | one owner; owner unlocks per POSIX normal usage | deadlock freedom, fairness, correct protected invariant |
| Counting semaphore | limit concurrent access / represent available permits | acquire decrements when positive; release increments | ownership in mutex sense, absence of misuse |
| Binary semaphore | 0/1 permit under protocol | block at 0; release according to protocol | automatic owner tracking or mutex equivalence |
| Condition variable | wait until shared predicate may become true | check predicate under associated mutex, wait releases/reacquires, recheck in loop | stored event count, guaranteed predicate after wakeup |
| Atomic operation | indivisible operation under specified model | one specified read-modify-write commits as a unit | atomic whole multi-operation workflow, ordering beyond API guarantees |

This table describes ordinary successful operations in the declared teaching models. Real APIs may also report interruption, timeout, failure, robust-mutex recovery or other conditions. These must be handled under the applicable contract in later programming modules. In particular, an operation that did not successfully acquire a permit is not a holder. Do not use a table of idealized semantics as an implementation specification.

### 3.3 Where synchronization fits in the execution system

```text
Process P (shared address space)
  Thread A ---- request primitive ----+
  Thread B ---- request primitive ----+--> shared coordination state
  Thread C ---- request primitive ----+    (lock / permits / predicate protocol)
                                               |
                                permitted action or waiting
                                               |
                              runtime / OS blocking and wakeup
                                               |
                                      scheduler / CPU contexts
```

An implementation can use an atomic fast path to handle uncontended operations, and an OS or runtime waiting mechanism when the resource is unavailable. A blocked thread is not necessarily consuming a logical CPU. A wakeup may make a thread eligible to run, but the scheduler determines when it executes; a woken waiter may need to compete for a lock. Some implementations spin briefly or use different waiting paths. The drawing does not prescribe exactly when a system call or context switch occurs. In particular, not every lock acquisition crosses the kernel boundary, and not every wakeup causes an immediate context switch.

The examples concern cooperating threads sharing access to the same objects. Some synchronization objects can coordinate processes when their storage and configuration explicitly support that scope; others cannot. Do not assume an ordinary in-process mutex controls independent processes or machines. A process-local primitive is not a distributed lock or a substitute for a database transaction.

## 4. Mutexes — exclusive ownership

### 4.1 What a mutex does

A mutual-exclusion lock (mutex) is a synchronization object that allows one owner at a time in the ordinary nonrecursive ownership model. A participant acquires the mutex before entering the relevant critical section, performs the protected operation, then releases it. A participant that cannot acquire it may wait. Successful acquisition permits entry under the protocol; it is not a universal permission to modify arbitrary memory. The protected state is defined by the application, not inferred by the mutex.

For a normal POSIX mutex, the thread that successfully locks it owns it and must follow the owner-unlock contract. Wrong-owner unlock and repeated acquisition by the same thread have type-dependent behavior; for an ordinary non-robust normal POSIX mutex, wrong-owner unlock is undefined behavior and relocking can deadlock. Error-checking, recursive and robust variants have different contracts. We do not exercise those cases. A timeout or unsuccessful acquisition must not be treated as successful ownership. Do not confuse ownership of a lock with OS account ownership or process-control authority.

```text
UNOWNED -- A successfully acquires --> OWNED BY A
                                     |  A performs protected operation
 B requests while owned -> waits      |
                                     +-- A releases --> UNOWNED
                                                           |
                                           B may acquire when permitted
```

The release is not necessarily an immediate handoff to B. Another eligible participant could acquire first, or B could remain delayed by scheduling. A mutex by itself does not guarantee FIFO service.

### 4.2 Worked example: lock the full read–increment–write sequence (MODEL)

Start with shared X=0. A and B must each add one. The required postcondition is X=2 after both increments complete. L11 showed that separate read, increment and write steps can interleave, even on one CPU. Define the critical section as the whole read–increment–write operation. Both threads must use the same mutex M for every conflicting access under this protocol.

| Step | Event | Owner M | Local A | Local B | X |
|---|---|---|---:|---:|---:|
| 0 | Initial | None | — | — | 0 |
| 1 | A acquires M | A | — | — | 0 |
| 2 | A reads X | A | 0 | — | 0 |
| 3 | B attempts M and waits | A | 0 | — | 0 |
| 4 | A increments temporary | A | 1 | — | 0 |
| 5 | A writes X | A | 1 | — | 1 |
| 6 | A releases M | None | 1 | — | 1 |
| 7 | B acquires M | B | 1 | — | 1 |
| 8 | B reads X | B | 1 | 1 | 1 |
| 9 | B increments temporary | B | 1 | 2 | 1 |
| 10 | B writes X | B | 1 | 2 | 2 |
| 11 | B releases M | None | 1 | 2 | 2 |

Verify at every row that at most one owner exists and only the owner performs the protected operation. At completion, X equals the initial value plus two committed increments. Reversing the complete order B then A also produces 2 in this model. This is independent of the duration of either critical section, provided both operations complete successfully and all conflicting accesses obey the protocol.

### 4.3 Why the boundary matters

If both threads read X=0 outside M and then acquire M only for the final write, they can each write 1 in separate, mutually exclusive write sections. The final X=1 still loses an update. Locking the assignment alone does not protect the dependency between reading the value and updating it. This also explains why a counting semaphore with two permits cannot substitute for a mutex protecting this single counter: A and B may both obtain a permit and execute the read–increment–write sequence concurrently. Capacity control is not exclusive ownership.

The invariant can extend beyond one variable. A queue's item count and linked storage must agree at relevant boundaries. A model-cache index and its stored object must be updated consistently. Choose a protection boundary that includes every operation needed to preserve the invariant. Keep critical work short when practical, but never shorten it in a way that breaks correctness. Do not perform unbounded waiting while holding a lock that another participant needs to satisfy the waited-for condition.

## 5. Semaphores — permits and bounded capacity

### 5.1 Counting semaphore semantics

A counting semaphore represents available units of permission. In a successful acquire operation, a positive count is reduced by one. If the count is zero, a blocking acquisition can wait; nonblocking or timed APIs can instead report failure, depending on their contract. A release increases the count when successful and may enable a waiter to proceed. A permit does not have the same built-in owner relationship as an ordinary mutex. A producer-consumer signaling protocol may deliberately arrange for different participants to post and wait. In a worker-slot protocol, however, each admitted holder is required to return exactly the permit it obtained after finishing its protected activity.

On POSIX-style interfaces, an initial count of one does not automatically cap future releases at one. A platform may have a maximum representable semaphore value, or an interface may support an explicit bound. The initial value and maximum allowed value are distinct concepts. Our capacity invariant is a consequence of the stated application protocol and initial condition, not a universal semaphore guarantee. A permit is permission to enter a logical capacity-limited region; it does not allocate a physical CPU, GPU, memory block or particular worker on its own.

### 5.2 Mathematical contract (MODEL)

Define K as the fixed initial number of permits; F as free permits; H as the number of admitted holders that have not released; Q as the number of pending acquisition attempts in the paper ledger. K is a positive integer. A successful acquisition uses one free permit and a successful release returns one. The protocol assumes each worker holds at most one permit, no extra posts, no duplicate releases, and no cancellation or failure unless explicitly modeled. Waiting attempts do not hold a permit.

$$F+H=K,\qquad 0\le F\le K,\qquad 0\le H\le K.$$

For a successful acquisition, $F'=F-1$ and $H'=H+1$. For a valid release, $F'=F+1$ and $H'=H-1$. For a blocked attempt at zero, F and H remain unchanged, though Q can increase. Therefore the sum is preserved by each permitted transition. Base case: F=K and H=0. If each step obeys the contract, induction gives the invariant for all such steps. This is a proof about the simplified ledger, not about an arbitrary real program with bugs or failures.

Q is not subtracted from F: pending requests do not own resources. Some implementations combine release and transfer without exposing a stable intermediate free count. We separate events to make the calculation explicit. We choose which waiter obtains the next permit in each paper scenario; this is not a promise about the real API's scheduling or fairness.

### 5.3 Original worked counting semaphore — K=2

A and B acquire permits. C requests one when none remain and waits. A releases its permit; C subsequently obtains one. B releases and C releases. The complete trace is:

| Step | Event | Free F | Held H | Active holders | Pending | F+H |
|---|---|---:|---:|---|---|---:|
| 0 | Initialize | 2 | 0 | — | — | 2 |
| 1 | A acquires | 1 | 1 | A | — | 2 |
| 2 | B acquires | 0 | 2 | A, B | — | 2 |
| 3 | C attempts and waits | 0 | 2 | A, B | C | 2 |
| 4 | A releases | 1 | 1 | B | C | 2 |
| 5 | C obtains permit | 0 | 2 | B, C | — | 2 |
| 6 | B releases | 1 | 1 | C | — | 2 |
| 7 | C releases | 2 | 0 | — | — | 2 |

```text
K = 2 tokens
Initial:       [free] [free]
A acquires:    [ A  ] [free]
B acquires:    [ A  ] [ B  ]      C waits, no token
A releases:    [free] [ B  ]      C still pending in ledger
C acquires:    [ C  ] [ B  ]
B releases:    [ C  ] [free]
C releases:    [free] [free]
```

CALC: three successful acquisitions and three matching releases; peak active holders = 2; final F=2 and H=0. No holder is counted twice and C never runs the capacity-limited region before receiving its permit. The model says nothing about how long a worker actually executes on a CPU. A holder can be blocked on unrelated I/O while still occupying a slot.

### 5.4 Failure analysis: leak and overrelease

| Fault | Example with K=2 | Consequence in capacity protocol |
|---|---|---|
| Permit leak | A and B acquire; A returns, B finishes without returning | F=1 even though no worker remains active; one usable permit is lost |
| Duplicate release | All permits returned, then A posts again | If interface accepts the post, F=3; effective admission exceeds design cap |
| Work before successful acquire | C enters while F=0 and A/B hold permits | Three active workers violate capacity two |
| Release after failed acquire | C receives a failure but releases anyway | Unmatched post can create a false permit |

When discussing a leak, distinguish H as outstanding acquired-but-not-returned permits from actual useful active work. A finished worker with an unreleased permit still contributes one outstanding obligation to the ledger even though it is no longer doing useful work. Algebraic conservation can remain true while usable capacity is lost; the application lifecycle contract is also necessary. A protocol needs a reliable release/cleanup path and correct ownership records for logical resources. Do not assume termination automatically restores arbitrary semaphore permits. Overrelease may be rejected by a bounded interface, but that does not remove the underlying protocol error.

### 5.5 Binary semaphore versus mutex

A binary semaphore is a permit protocol or interface with two states, zero and one. With one token, cooperating participants can use it for a capacity-one region, or arrange a notification-like handoff between different participants according to the design. A mutex instead models an exclusive owner and a matching owner release. Even if a binary semaphore is used to obtain exclusion, its ownership, error and scheduling contracts may differ. Do not claim interchangeability merely because both admit at most one holder in a specific use.

## 6. Condition variables — wait for a state predicate

### 6.1 Predicate, notification and ownership

A predicate is a Boolean expression about shared state, such as `queue is not empty`, `result is published` or `shutdown requested`. A condition variable coordinates waiting for a possible change in such a predicate. The predicate is application data; the condition variable does not itself store the queue, determine whether the state is valid, or retain a general count of notifications.

In the ordinary POSIX condition-wait protocol, the caller already holds the associated mutex. The wait releases that mutex and enters the wait in a coordinated atomic sense relative to another participant acquiring it and notifying. On successful return the caller again holds the mutex. This closes the specific check-to-wait gap when participants follow the same protected-predicate protocol. It does not mean the entire application becomes atomic. For the successful-return model below we exclude cancellation, timeout and robust-lock error paths; those require API-specific treatment later.

A notification indicates that a waiter may have reason to recheck. A waiter can return even if no useful predicate change remains, either because of a spurious wakeup or because another eligible consumer already used the available item. The waiter must re-evaluate the predicate while holding the associated lock. A notify operation is not a transfer of mutex ownership. For a chosen monitor protocol, producers update the predicate under M and notify; the precise placement of notification relative to unlocking is API- and protocol-dependent. Our example notifies while holding M.

### 6.2 Original condition-variable trace (MODEL)

Assume a queue initially empty, one consumer C, one producer P and ordinary mutex M. The only predicate is `queue not empty`.

| Event | M owner | Queue | Consumer status |
|---|---|---|---|
| C acquires and checks | C | empty | Predicate false |
| C waits | None | empty | Waiting; M released |
| P acquires | P | empty | Waiting |
| P appends item 42 | P | [42] | Waiting |
| P notifies | P | [42] | Eligible to progress toward return, not owner |
| P unlocks | None | [42] | Must acquire M before returning |
| C reacquires | C | [42] | Rechecks, predicate true |
| C removes item | C | empty | Obtained 42 |
| C unlocks | None | empty | Processing outside lock as appropriate |

The wait action is not a simple sleep while holding M. That would prevent the producer from acquiring M to update the queue. Nor is it an arbitrary unlock followed by a separate wait with a vulnerable gap between them. Use the defined coordinated wait operation in the conceptual protocol.

```text
PAPER PSEUDOCODE — not executable code
Consumer: acquire M
          while queue_empty:
              wait(M)  [associated condition; release and reacquire M]
          remove one item from queue
          release M
Producer: acquire M
          append item to queue
          notify eligible waiter(s)
          release M
```

The loop is a predicate check, not a busy-wait loop. When false, the conceptual wait blocks. When true, the consumer proceeds without waiting. If the item was published before the consumer arrived, the protected predicate already evaluates true and the consumer need not have observed the earlier notification. No separate stored notification is necessary for that case.

### 6.3 Two consumers, one item — why `while` matters

Now C1 and C2 both wait on an empty queue. P appends one item and wakes both in the declared example. P unlocks. C2 reacquires first, checks, removes the only item and unlocks. C1 later reacquires. The queue is empty again. C1 must wait again; it cannot remove a nonexistent second item. The same recheck is needed for a spurious wakeup even if there is no competing consumer.

```text
Both consumers wait; M is free
  P acquires M -> appends 42 -> notifies both -> releases M
    C2 reacquires M -> checks true -> removes 42 -> releases M
      C1 reacquires M -> checks false -> waits again (releases M)
```

| Boundary | Queue count | M owner | Correct decision |
|---|---:|---|---|
| Both waiting | 0 | None | No removal |
| Producer publishes | 1 | P | Notify; then unlock |
| C2 returns from wait | 1 | C2 | Recheck true; remove |
| C2 releases | 0 | None | One successful removal total |
| C1 returns from wait | 0 | C1 | Recheck false; wait again |

Invariant: queue count equals items appended minus items removed, assuming initially empty and no other operations. A correct removal is permitted only when count is positive while M is owned. Notification count does not enter this equation. If C1 used an `if` followed by blind removal after waking, the protocol could attempt to remove from an empty queue. The loop corrects that failure without promising that C1 will eventually receive another item.

### 6.4 State publication and L12 shared memory

The same conceptual pattern applies when a producer publishes result 42 into a shared slot. It writes the result and updates readiness using an appropriate synchronization protocol; the consumer reads only after checking readiness under the protocol. The memory mapping alone does not establish ordering, visibility or completeness. Cross-process use needs a primitive explicitly suitable for shared-memory placement and participating processes. A ready predicate may remain true until consumption or reset; a notification can be ephemeral. Distinguish durable application state from notification, and distinguish this memory-publication concept from disk persistence.

## 7. Atomic operations — indivisible scope, not entire workflow

### 7.1 Definition and limits

An atomic operation is indivisible with respect to the specified observable operation and memory-model contract. A supported atomic read-modify-write can update a single counter as one operation, rather than expose separate unprotected read and write steps. It need not be a single CPU instruction and need not be universally lock-free. Implementations can use hardware support or library coordination. Atomicity of a selected object does not by itself specify ordering of unrelated memory accesses, publish multiple objects, protect a compound invariant, guarantee progress, or certify application success.

For this lesson use a sequential paper order of atomic operations, one successful operation at a time, with exact small integers and no overflow. This is a MODEL, not a declaration that all real atomic APIs use sequentially consistent ordering. Do not infer language-level atomicity from a variable type, expression, a single source-code line, machine-word size, or a particular runtime's current interpreter behavior.

### 7.2 Worked atomic increment

Start X=0. A atomically increments X, then B atomically increments X. The ledger is 0 → 1 → 2. If B precedes A, the final result is also 2. Both successful operations are included exactly once. Under these assumptions the result is initial X plus number of successful increments. The example avoids L11's split read–modify–write lost-update pattern. It does not prove that a workflow updating X and another related variable is atomic.

### 7.3 Original inventory example — separate atomic operations

Shared inventory count starts at 1. Each client reads the count atomically and decides to reserve if it sees a positive value. Each subsequently decrements using a separate atomic operation. No operation itself tears or loses a decrement. Yet the reservation decision and the decrement are not indivisible together.

| Step | Actor | Operation | Observed local value | Shared inventory |
|---|---|---|---:|---:|
| 0 | — | Initial | — | 1 |
| 1 | A | Atomic read | 1 | 1 |
| 2 | B | Atomic read | 1 | 1 |
| 3 | A | Decide to reserve | 1 | 1 |
| 4 | B | Decide to reserve | 1 | 1 |
| 5 | A | Atomic decrement | 1 | 0 |
| 6 | B | Atomic decrement | 1 | −1 |

The business invariant is inventory ≥ 0, with no more reservations than available inventory. Both actors made decisions based on individually valid but now stale observations. Final inventory = 1 − 2 = −1. This is a logical race; it need not be a language-level data race if all conflicting memory accesses use suitable atomic objects and operations. In contrast, the L11 unsynchronized paper lost-update model must not be equated with the behavior of all real language data races.

A correct abstract check-and-reserve operation examines the available count and decrements it only if positive, as a single protected transaction in the model. A lock covering both the check and conditional update can implement this protocol. A suitable atomic conditional read-modify-write may implement the same single-object invariant if the entire decision is expressed by that operation and the correct API contract is used. Do not assume that two unrelated atomic calls provide that combined guarantee. Native compare-and-exchange and memory-order selection are deferred.

| Step | Actor | Protected check and reserve | Shared inventory |
|---|---|---|---:|
| 0 | — | Initial | 1 |
| 1 | A | Positive → reserve one | 0 |
| 2 | B | Zero → reject reservation | 0 |

Reversing A and B preserves the same final inventory and one successful reservation. The winner is not guaranteed. If reserving also changes a separate billing record, cache entry or remote job, this one-counter invariant is not sufficient for end-to-end correctness.

## 8. Primitive selection and trade-offs

| Scenario | Suitable conceptual primitive | Reason and limitation |
|---|---|---|
| Permit at most two model-worker slots | Counting semaphore, K=2 | Limits admitted holders under balanced acquisition/release; does not guarantee throughput or safe shared-cache mutation |
| Protect shared counter with separate read, add and write | Mutex around all three steps | Exclusive ownership protects the compound update if all accesses cooperate |
| Wait for queued work without busy polling | Condition variable plus associated mutex and queue predicate | Allows waiting and rechecking; notification alone is not a stored item or ownership grant |
| Add one to a single independent counter | Supported atomic increment | One atomic update suffices for that isolated invariant; other state may require a larger protocol |

Choice begins by identifying the state, the forbidden event and the scope (one thread group, process or system). Next specify the intended invariant and select the primitive with matching semantics. Then specify successful and failed acquisition paths, release obligations, protection boundaries and wake conditions. Finally test adverse interleavings on paper. Do not replace a correct mechanism solely because another is claimed to be faster.

### 8.1 Contention, priority inversion and convoy effects (I)

Contention occurs when several participants compete for the same resource. An exclusive lock serializes its protected region and can force other participants to wait. For example, a low-priority thread holding a mutex needed by a high-priority thread can delay the latter; intermediate-priority runnable work may further delay the owner in an applicable scheduling model. This is priority inversion. Some implementations provide priority inheritance or other mitigation under specified conditions; it is not universal. A convoy can occur when many participants wait behind a delayed holder and subsequently experience a sequence of waiting and dispatch delays. Neither concept is diagnosed merely by a high CPU percentage.

A broad lock is often easier to reason about but can reduce parallel opportunities; a fine-grained design may increase concurrency at the cost of more ordering rules, complexity and deadlock risks. Waking all waiters may produce unnecessary competition for the same lock when only one item is available; waking one may not suit every predicate or shutdown protocol. Atomics can also contend on shared state and incur cache/coherence costs. A semaphore can reduce overload by limiting admitted work, but a blocked request may still occupy queue memory or client resources. These are design considerations, not universal benchmark results.

### 8.2 Enterprise and AI engineering relevance (DESIGN)

A local inference worker pool may use permits to limit admission to two expensive model executions. A queue mutex protects insertion/removal and any related in-process metadata. A condition variable can let idle workers wait until jobs arrive. An atomic metric can count completed jobs when its contract permits. A job orchestration system must also track retry/idempotency rules, actual output validation, resource cleanup, cancellation and process failure. These local primitives are one component of that design, not a complete production control plane. If workers run across processes or machines, select explicitly suitable IPC, coordination and persistence mechanisms in later disciplines rather than assuming shared in-process state.

## 9. Guided paper-based practical activities

### 9.1 Safety and preparation

Use paper, a pencil and at most three token cards. Draw columns for events, owners, free permits, outstanding holders and waiting actors. This lesson has no live execution route: do not call synchronization APIs, launch concurrent experiments, induce races, create deadlocks, exhaust threads, change priorities or attach a debugger. The previously supplied observational helper can be read conceptually (its event and join coordinate a bounded worker lifetime); do not modify or run it as a synchronization stress test. Model evidence is sufficient for the analytical gate. Actual native implementation competency is not exercised.

### 9.2 Exercise A — K=3, four workers (MODEL)

Take tokens T1, T2 and T3. A, B and C each obtain one; D requests and waits. B releases one; D obtains it. A, C and D then release in that order. Stop after each step and write F, H, the holders, waiting set and F+H before moving another token. D must not become a holder merely because it attempted acquisition. Show the free token between release and subsequent acquire in this paper model.

Expected ledger (use only after tracing):

| Event | F | H | Holders | Waiting | F+H |
|---|---:|---:|---|---|---:|
| Initial | 3 | 0 | — | — | 3 |
| A acquires | 2 | 1 | A | — | 3 |
| B acquires | 1 | 2 | A, B | — | 3 |
| C acquires | 0 | 3 | A, B, C | — | 3 |
| D waits | 0 | 3 | A, B, C | D | 3 |
| B releases | 1 | 2 | A, C | D | 3 |
| D acquires | 0 | 3 | A, C, D | — | 3 |
| A releases | 1 | 2 | C, D | — | 3 |
| C releases | 2 | 1 | D | — | 3 |
| D releases | 3 | 0 | — | — | 3 |

This is also the K=3 semaphore pattern needed by the module's independent laboratory. Four successful acquisitions and four releases; peak H=3. For the later lab and mastery gate, reconstruct it from input without copying this table.

### 9.3 Exercise B — mutex versus two permits

Revisit your L11 lost-update trace starting from X=10. Put a mutex card beside each read, increment and write. Prevent B from entering until A releases. Both increments must complete, producing X=12. Replace the mutex with two permits and demonstrate why two holders can read 10 before either writes 11. The permit invariant remains true but the counter invariant fails. State in your own words why protecting one resource capacity does not automatically protect a different shared-state invariant.

### 9.4 Exercise C — predicate recheck and atomic reservation

Use one item card and two waiting consumer cards. Follow Section 6.3 but choose C1 to consume first. C2 must recheck and wait again. Then remove the competing consumer and simulate a spurious wakeup while the queue remains empty. No removal is allowed. For inventory, repeat the Section 7.3 paper race with count 1 and reverse the order of final decrements. Show final −1 and repair the trace with protected check-and-reserve. Label each event, local observation, shared value, and whether the invariant is preserved.

## 10. Independent practice — attempt before reading solutions

1. A semaphore starts with K=2. A and B acquire; C and D wait; B releases; D acquires; A releases; C acquires; C releases; D releases. Draw a ledger and explain why the selection of D before C is a declared model choice rather than proof of FIFO. What is peak H and final F?
2. K=1, with one holder A. A finishes but fails to return the permit. Show F, outstanding H and actual working holder count. Can B acquire? Explain what a second unmatched release after full cleanup would mean if accepted by the interface.
3. An empty queue has two waiting consumers. A producer publishes two items under M and wakes both. C2 obtains M before C1. Both subsequently remove exactly one item. Draw the state ledger and say what changes if only one item was published. Why must both recheck?
4. Inventory starts at 2. Three actors separately atomically read 2 and each later atomically decrements once. Compute final count. Trace a protected check-and-reserve alternative, including how many requests succeed and fail. Explain why a logically incorrect workflow can use correct atomic operations.
5. A shared counter and a queue length must be changed together to record an accepted request. A proposed solution separately atomically increments each one. Explain why a reader could observe a mismatch even if both increments are individually atomic. Propose a single protection invariant and mechanism; discuss the scope and progress limitations. Explain the difference between a priority inversion and a deadlock in an illustrative waiting case.

### 10.1 Answer guide

1. Free counts: 2, 1, 0, 0, 0, 1, 0, 1, 0, 1, 2. Held counts are 2−F at every step. Pending set grows to {C,D}; D acquires first by the given rule, then C. Peak H=2, final F=2, all four successful acquisitions balanced by releases. No universal queue ordering follows.
2. F=0, outstanding H=1, actual working holders=0. B cannot obtain a permit until a valid return or other explicitly designed recovery occurs. If after full cleanup F=1 and another unmatched post succeeds, F becomes 2; capacity-one protocol is broken. A bounded interface may reject the post. Never attempt this on a real semaphore.
3. Queue count after publication=2; C2 obtains M, checks positive and removes one, count=1; C1 later obtains M, checks positive and removes one, count=0. With only one item, C1 checks false and waits again. A notify does not reserve an item for each waiter.
4. Separate decisions all see 2 and permit three decrements: 2−3=−1. Protected conditional operations permit two successes, 2→1→0, and one rejection at zero. Order determines which two win. All accesses may be atomic while the combined business condition fails.
5. Suppose both initially zero and A updates the counter first; a reader between the operations sees counter=1 and queue length=0. If the intended invariant is equality at observation boundaries, protect the entire paired update and any reader that needs a consistent pair using the same agreed mutex. Exclusion alone does not guarantee progress or correctness of all other state. Priority inversion concerns delay through lower-priority ownership; deadlock requires a permanent blocking dependency in the stated model, not just delay.

## 11. Common mistakes and diagnostic reasoning

| Misconception | Correction |
|---|---|
| A semaphore is always an owner-tracking mutex | Permit accounting and ownership are distinct contracts |
| Initial count one always enforces maximum one | An explicit bound or correct release protocol is needed |
| Waiting requests consume permits | Only successful acquisition consumes a permit in this model |
| F+H=K proves all jobs finished correctly | It proves one conservation property, not output correctness or absence of leaks |
| Locking the write alone protects an update | The check/read and dependent modification must be covered together |
| A woken consumer now owns the lock and the item | It must reacquire and recheck; other consumers may act first |
| A condition variable stores every notification | The shared predicate records relevant state; the condition variable is not a general event counter |
| Atomics make an entire application thread safe | Only the operation and ordering guaranteed by the contract are atomic/synchronized |
| An atomic operation always uses one instruction and is lock-free | Implementation and type/API determine this |
| FIFO, no starvation and immediate execution follow from release | Scheduling, API guarantees and application design determine progress |
| A local mutex prevents races in all separate machines | Its scope must cover the actual participating execution units |
| A good test run rules out a race | A finite observed schedule cannot establish correctness across all legal schedules |

## 12. Independent assessment and mastery gate

### 12.1 Fresh assessment (SAMPLE/MODEL)

Complete without viewing the answer key. Use different actors and arrival order from the guided example. A three-permit pool begins empty of holders. W and Y acquire, then X acquires. Z requests while the pool is full. Y releases, Z obtains the returned permit, then X, W and Z release in that order. All successful operations are complete; no implicit transfers, failures or extra posts. The assessment also includes a queue predicate and inventory operation. Use only paper.

1. Define each of mutex, counting semaphore, binary semaphore, condition variable and atomic operation in one sentence; state one limitation of each.
2. Produce all ten boundary rows for the K=3 trace, including holder set, waiting set, F, H and F+H. Identify peak active holders, final permit count and number of successful acquisitions/releases.
3. Explain why a blocked Z does not reduce F below zero and why an unsuccessful acquisition must not be followed by a release.
4. Draw two increments of a counter initially 20 under one agreed owner-tracking mutex. Show the correct final value and why write-only locking or two permits may fail.
5. Explain owner release versus semaphore posting and why a count initialized to one is not necessarily bounded by one.
6. Draw two consumers waiting for an empty queue under M. Producer inserts one item, notifies both, and releases. Consumer B removes the item first. Show the other consumer reacquiring M, checking false and returning to wait. Explain why a notification before a consumer arrives can be harmless when the predicate remains true.
7. Trace inventory initially one, two separate atomic reads and subsequent separate atomic decrements; repair the invariant with protected check-and-reserve. Contrast this with two successful atomic increments of a zero counter.
8. Select a primitive for each fresh case: (a) admit at most three simultaneous embedding requests in a local pool, (b) update two related cache fields together under an invariant, (c) wait for a result-ready predicate protected by a mutex, (d) increment a single independent completed-records counter. Give one limitation per selection.
9. Explain two relevant trade-offs, including at least one progress risk. Explain why seeing a runnable thread or a lock release is not proof of immediate execution.
10. State the assumptions of the paper model, evidence label, and why no live race/deadlock test or unauthorized process action belongs to this lesson.

### 12.2 Assessment answer key — use after independent attempt

| Event | F | H | Holders | Waiting | F+H |
|---|---:|---:|---|---|---:|
| Initial | 3 | 0 | — | — | 3 |
| W acquires | 2 | 1 | W | — | 3 |
| Y acquires | 1 | 2 | W, Y | — | 3 |
| X acquires | 0 | 3 | W, Y, X | — | 3 |
| Z waits | 0 | 3 | W, Y, X | Z | 3 |
| Y releases | 1 | 2 | W, X | Z | 3 |
| Z acquires | 0 | 3 | W, X, Z | — | 3 |
| X releases | 1 | 2 | W, Z | — | 3 |
| W releases | 2 | 1 | Z | — | 3 |
| Z releases | 3 | 0 | — | — | 3 |

Peak H=3; four acquisitions, four releases; final F=3, H=0. An unmatched release can over-admit; a wait consumes no permit until success. Counter with whole-update mutex ends 22; with write-only locking or two concurrent permit holders, both may read 20 and write 21. The consumer that loses the race for the item must wait again; the producer's notification is not a persistent item. Inventory race ends −1; protected check-and-reserve leaves 0 and permits exactly one reservation; two atomic increments end 2. Cases (a) counting semaphore K=3, (b) one mutex covering the full paired invariant and relevant observations, (c) condition variable plus mutex and predicate, (d) supported atomic increment. Limitations respectively: balanced protocol and no guarantee of throughput, deadlock/fairness and cooperative use, wake/recheck and no stored event count, no multi-object guarantee. Trade-offs may include lock serialization, contention, wakeup overhead, leaked permits, priority inversion and lack of guaranteed fairness. All statements must be qualified to the actual primitive and model. Paper traces are MODEL/CALC, not OBS.

### 12.3 Mandatory mastery criteria — every criterion at 2

Scoring: 0 = incorrect or unable; 1 = partially correct or guided; 2 = independently correct with trace and explanation. No average or copied key compensates for a missing mandatory distinction.

| Criterion | Score 2 evidence | Remediation if below 2 |
|---|---|---|
| G1 — mutex ownership and invariant | Correct full-update trace, exclusive ownership, owner release and write-only failure | Revisit L11; redraw at X=30 without solution |
| G2 — semaphore conservation | All K=3 rows correct, F+H=3 at every step, holder/wait distinction, no overrelease | Rebuild with three tokens and changed release order |
| G3 — condition-variable protocol | Explain wait release/reacquire and loop, demonstrate false predicate on wake and late-arriving consumer | Redraw queue trace with competing consumer and spurious wakeup |
| G4 — atomic scope | Correct −1 inventory trace and protected repair, distinguish atomic operation from compound workflow | Change initial inventory and number of actors; recalculate all states |
| G5 — selection and safety | All four fresh primitive choices justified; limitations, no blanket safety/fairness claim, model provenance and no unsafe experiment | Rebuild scenarios with different resources and repeat scope/safety checks |

All token counts, counter outcomes, ownership and predicate distinctions must be independently correct. If a solution was seen prematurely, use fresh actor names/order, choose a different valid K=3 sequence, change counter initial value and queue consumption order, and have the result checked separately. Do not claim mastery merely from reading. Score remains Unassessed until the learner supplies independently produced evidence.

## 13. Learning records and downstream handoff

In [learning-notes.md](learning-notes.md), complete L17 and the required L11 revisit. Record the date, own definitions, original K=2 and fresh K=3 ledgers, invariant proof, mutex trace, condition-variable recheck diagram, atomic logical-race trace, four mechanism selections, independent checks, limitations, source titles/sections studied, evidence labels and actual score/remediation. Write in your own words why notification is not predicate truth and why atomicity of an operation is not atomicity of a whole workflow. The later guided and independent laboratories use these same reasoning patterns. Keep native synchronization implementation deferred.

The next scheduled lesson is [18 — Monolithic, microkernel and modular kernel architecture](18-monolithic-microkernel-and-modular-kernel-architecture.md). It returns to OS service placement and protection boundaries. The file may not yet exist during module development. Advance only when the current mastery gate is satisfied independently or remediation is recorded.
