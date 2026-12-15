# Race conditions, locks, deadlocks and thread safety

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C06-Concurrency, Parallelism and Performance Engineering/`  
**Module:** `19-Concurrency-Parallelism-and-Asynchronous-Python/`  
**Subcategory:** `SC03-Synchronization-Queues-and-Backpressure/`  
**Topic:** 19.05 · Scheduled position 07/37 (07/21 within module)  
**Baseline:** CPython 3.13; version notes include 3.14.  
**Study budget:** 5–7 hours, including independent exercises; adjust after the prerequisite check.

## 1. Purpose and learning outcomes

A concurrent program can finish every job and still produce an incorrect answer. Imagine two API requests arriving together, each trying to reserve the last available model-serving slot. If both read the same available capacity before either records the reservation, both may report success. The problem is not the speed of the requests; it is the missing coordination contract.

This lesson teaches how to preserve application state under multiple threads, how to reason about which actor owns which resource, and how to distinguish correctness failures from progress failures. It follows the vocabulary, workload selection, GIL and thread-executor lessons. It prepares you for producer–consumer designs in File 06, asynchronous coordination later in Module 19, and deterministic concurrency testing in Module 20.

By the end you should be able to:

- Draw an interleaving that violates an invariant even on one CPU core with the GIL enabled.
- Identify shared mutable state and the complete critical section protecting it.
- Use a lock, reentrant lock, event, condition, semaphore and barrier for their appropriate contracts.
- Reproduce a lost update reliably, repair it, and test the repair without relying on scheduling luck.
- Draw a wait-for graph, explain the four classical deadlock conditions, and enforce consistent resource acquisition order.
- Separate deadlock, starvation, livelock and ordinary waiting; diagnose a controlled stall using stack evidence.
- Implement and defend a small thread-safe stateful component, including invalid input, failure and resource cleanup.
- Evaluate contention and resource trade-offs without confusing a correctness test with performance evidence.

Work in this order: theory → predict → execute → trace → modify without assistance → test negative cases → explain your decision. Do not advance merely because all sample scripts run.

## 2. Prerequisites and readiness

Review Computer Fundamentals (processes, threads, scheduling, virtual memory, CPU cores); C01 (functions, control flow and state modelling); C03 Modules 10 and 13 (mutability, object references and encapsulation); C02 Module 06 (exceptions and cleanup); C05 Module 09 (assertions and tests). Reuse File 19.03's manual threads, `ThreadPoolExecutor`, future result retrieval and bounded submission. File 19.14 explains why the GIL is not an application lock. Module 20's advanced concurrency testing comes later; basic deterministic tests suffice here.

Before running code, answer these without AI:

| Check | Expected reasoning |
|---|---|
| Two variables refer to the same list; one appends. What can the other observe? | The same mutable object, not an independent copy. |
| Can two threads interleave on one logical CPU? | Yes; overlap does not require simultaneous Python computation. |
| What does `future.result()` do if a worker raises? | It raises the stored failure when retrieved. |
| What happens when an exception leaves a `with` block? | The context's exit method runs; propagation depends on its contract. |
| Does a caller timeout terminate a running thread? | No. |

If you cannot explain one, revisit its owning lesson, write a minimal example and repeat the check. This is not a formal mastery certificate.

## 3. Shared state from first principles

### 3.1 Ownership, mutability and concurrency

State is information that changes during execution: balances, a cache, a count of jobs, a queue of requests. An object is mutable if operations can alter its observable contents. Threads of a process can refer to the same objects even though each has its own execution stack. A local name does not imply a private object; `local = shared_list` aliases the list. A thread-local variable or private immutable result can reduce sharing, but a reference stored inside that variable can still point to shared mutable data.

```text
Process address space
  shared objects: ledger, configuration, cache
         ^                ^
         |                |
  Thread A stack     Thread B stack
  local name x       local name y
  (both can point to the same ledger)
```

Processes normally have separate virtual address spaces. A `threading.Lock` coordinates threads of the same process, not independent workers on different machines or separate processes. File 19.04/16 covers process isolation; interprocess primitives must be appropriate to the process context. Database transactions and distributed coordination have different guarantees and are taught in their owning disciplines.

A data race is commonly used for conflicting unsynchronized accesses to the same memory location (at least one write) under a given memory model. A race condition is a broader logical error whose outcome depends on timing or ordering. A check-then-act error can occur even if each individual operation is internally protected. Do not assume a low-level language memory model is automatically Python's specification.

### 3.2 Contracts and invariants

A contract describes valid input, promised outcomes and restrictions. An invariant is a property that must hold at specified observable boundaries. For a two-account ledger with no external deposits, balances must remain nonnegative and their sum must be constant. For an admission limiter, active jobs must never exceed capacity. If every accepted job gets a unique ID, the ID generation and recording must be coordinated.

A critical section is the sequence of operations that must not interleave with other conflicting operations. It may span multiple objects, not just one variable. Protect the *whole invariant*, including relevant reads and updates. A read-only query may also need protection: reading two values separately can combine incompatible versions. Use one consistent protocol for every access; locking writers while leaving invariant-sensitive readers unprotected is incomplete.

### 3.3 The lost-update problem

Suppose `counter = 0` and two workers each perform an increment. Conceptually an increment reads the old value, calculates a new one, and writes it. This is an abstract decomposition, not a promise about bytecode or precisely where preemption occurs.

```text
Time ->        t1          t2          t3          t4
Thread A       read 0                  write 1
Thread B                   read 0                  write 1
Shared count   0           0           1           1
Expected: 2; final: 1 (one increment lost)
```

An alternate ordering (A reads/writes, then B reads/writes) produces 2. The program is wrong because its outcome is not guaranteed for all permitted schedules. Both workers can report success. Printing their names, adding sleeps or running the program a thousand times without seeing a failure cannot prove safety.

Check-then-act example: A checks that one slot remains, B performs the same check, and both reserve. A safe `try_reserve` operation checks and updates within one critical section. If the check fails, it returns a defined rejection rather than corrupting capacity. A separate `can_reserve()` method returning true is only a snapshot, not a reservation.

### 3.4 Atomicity, visibility and ordering

Atomicity means an operation is indivisible with respect to relevant observers under its specified contract. Mutual exclusion means only one participant at a time enters a protected region. Visibility means updates become available to other participants according to the synchronization protocol; ordering means certain actions must occur before others can proceed. These are related but not interchangeable. A lock can serialize a multi-operation transaction in memory for cooperating threads; it does not make it durable across a process crash.

CPython's conventional GIL serializes execution of Python code within an interpreter in the usual case; it does not serialize an entire domain operation. Blocking calls, native extensions and scheduling can allow other threads to run between relevant operations. Some built-in operations are internally protected, including in free-threaded builds, but internal container integrity is not the same as an application invariant. Do not derive a portable atomicity guarantee from one source line, disassembly, or one observed runtime behavior. Free-threading does not eliminate synchronization requirements.

A useful design rule: publish data by acquiring the appropriate lock, updating it, and releasing it; readers acquire the same lock before accessing it. For a one-time readiness signal, publish data before signaling and use the agreed synchronization protocol to receive it; mutable data that continues changing needs ongoing protection. Do not invent a formal universal Python memory model from hardware cache behavior. At the OS/runtime level blocking synchronization may park a thread and wake a waiter; exact spin/park behavior, memory barriers, fairness and scheduling depend on implementation and platform. Never use a busy loop reading an unsynchronized flag as your default coordination scheme.

## 4. Lock mechanics and appropriate scope

Think of a lock as a gate with one permit. The gate controls access only if all relevant callers use it. It does not magically attach itself to an object. A simple lock is created unlocked; acquiring changes its state, and releasing makes it available again. A thread that cannot acquire may wait; no FIFO order or fairness guarantee should be assumed.

| Python API | Contract and usage |
|---|---|
| `threading.Lock()` | Primitive non-reentrant mutual exclusion. A second acquisition while already locked cannot proceed until release. |
| `lock.acquire()` | Wait for acquisition; returns success. Default wait can be unbounded. |
| `lock.acquire(blocking=False)` | Try immediately; false means not acquired. Do not release on failure. |
| `lock.acquire(timeout=0.2)` | Bounded acquisition attempt, in seconds; false on timeout. Do not combine nonblocking mode with a timeout. |
| `lock.release()` | Releases a held primitive lock; releasing an unlocked lock raises `RuntimeError`. Although another thread can release a primitive lock, use disciplined ownership rather than forcing another worker's lock open. |
| `lock.locked()` | Snapshot of lock state, not an atomic permission to access the guarded data. |
| `with lock:` | Acquire at entry and release at exit, including normal exceptions. It uses the default blocking acquisition. |

For a timed acquisition use this pattern (illustrative fragment; `lock` and `operation` are supplied by the surrounding component):

```text
if not lock.acquire(timeout=remaining_budget):
    raise TimeoutError(...)
try:
    perform_small_state_change()
finally:
    lock.release()
```

A timeout constrains a wait, not the entire computation. For an end-to-end deadline, calculate an absolute `time.monotonic()` deadline and recompute remaining time before each acquisition; if any acquisition fails, unwind all previously acquired resources. The protected work and cleanup must also fit the budget. A timeout does not kill another worker or undo a partial mutation. Do not catch timeout and then proceed as if you own the lock.

### 4.1 Reentrant locks

`threading.RLock()` tracks the owning thread and recursion depth. The owning thread may acquire again; it must release the matching number of times. Another thread must wait until the outermost acquisition is released. Only the owner may release it. For example a public method that holds a lock calls another method using that same lock. A primitive lock would block on the nested acquisition; an RLock permits that particular nesting. Prefer a simple non-reentrant lock and a private helper whose contract requires the caller to hold the lock when nesting is unnecessary. An RLock does not solve cycles between two locks or protect invariants if readers bypass it.

### 4.2 Minimize the critical section, not the invariant

```text
validate and compute independent input (outside lock)
   -> acquire lock
      -> inspect current shared state
      -> check invariant and update all related state
      -> create immutable snapshot
   -> release lock
   -> perform logging, external I/O or expensive computation
```

An expensive computation outside the lock may use a stale snapshot. If committing its result depends on that snapshot still being current, re-check a version or predicate under lock before commit. Do not move an essential read outside simply to shorten the hold. Avoid callbacks, remote calls, synchronous waits on other futures and `await` while holding a thread lock. A regular thread lock acquired on an event-loop thread may block that loop; async primitives are introduced later. Context managers release locks but cannot automatically reverse partially completed application writes. Design failure-aware commits and explicit recovery policies.

## 5. Choosing synchronization primitives

The question to ask is what needs to be coordinated: exclusive access, a permit count, readiness, a changing predicate, or a phase boundary?

| Primitive | Mental model | Good example | Failure to avoid |
|---|---|---|---|
| `Lock` | One gate | Update shared counter | Holding around remote I/O |
| `RLock` | Re-enterable gate for owner | Necessary nested locked methods | Using it to hide lock-order cycles |
| `Semaphore(n)` | n available permits | Limit simultaneous operations | Treating it as request rate or queue bound |
| `BoundedSemaphore(n)` | Permit count cannot exceed initial value | Catch accidental excess release | Releasing on failed acquire |
| `Event` | Persistent set/clear flag | Signal readiness or cooperative stop | Treating each `set()` as a queued message |
| `Condition` | Predicate and associated lock | Wait for protected state to satisfy condition | Testing once instead of rechecking |
| `Barrier(n)` | Rendezvous for fixed parties | Reproducible test phase | Missing participant with no timeout |

A semaphore is not automatically a mutex for data shared by its multiple permit holders. Use a separate lock for shared counters if needed. `Event.wait(timeout)` returns a boolean; a flag may be set before a waiter arrives, and the waiter can then proceed. Clearing it is a deliberate protocol decision; repeated sets are not counted. A `Condition` associates waiting with the state lock: waiting temporarily releases it and reacquires it before returning; notification alone does not release it. Use a predicate in `wait_for` or recheck in a loop. A wakeup is not permission to ignore the current state. Keep predicates short, side-effect-free and evaluated under the associated lock. `Barrier.wait` may raise `BrokenBarrierError` after a timeout, abort or reset; treat a broken barrier as a failed phase, not as successful synchronization. Construct a new barrier for the next independent trial rather than resetting while actors are unknown.

### 5.1 Version boundaries

| Capability | Baseline / caution |
|---|---|
| `Lock` | Class in 3.13+; older Python exposed a factory. |
| `Lock.acquire` signal interruption | POSIX support is implementation-dependent; Windows support added in 3.14. |
| `RLock.locked()`, `Condition.locked()` | Added in 3.14; not used in baseline scripts. |
| Free-threading | Optional in 3.13/3.14; test actual runtime state and dependencies. No assumption that the GIL provides transaction safety. |
| `faulthandler` | Stack availability depends on runtime/platform/build; newer free-threaded configurations have restrictions on some all-thread dumps. Do not assume diagnostic parity. |

Use portable high-level APIs, not private lock internals. The laboratories target conventional CPython 3.13. Cross-build/platform verification is your responsibility if deploying elsewhere.

## 6. Lab setup and evidence contract

Use a separate disposable directory, not the curriculum tree. The following five Python files are complete scripts; save each under its shown name. Standard library only; no credentials, external requests, administrator access, real financial data, live services or unrelated processes. Use a terminal and a supported CPython 3.13 installation. On Windows use PowerShell and `python` or `py -3.13` as appropriate. On Linux/macOS use your verified interpreter. Run `python --version` and `python -c "import sys, sysconfig; print(sys.implementation.name, sysconfig.get_config_var('Py_GIL_DISABLED'), sys._is_gil_enabled())"` on CPython 3.13+.

Each lab has at most three pool workers, fixed finite submissions, finite loops and bounded synchronization waits where testing coordination. The ledger's ordinary lock context uses blocking acquisition because it relies on a proven global lock order and short finite work; an outer process watchdog is still mandatory for the exercises, especially after edits. No script intentionally creates a permanent deadlock. Run each in its own process; never attach diagnostic tools to a process you do not own. Do not run multiple labs simultaneously. Use the following portable watchdog command pattern, replacing the filename only with one of the five trusted local lab scripts:

```bash
python -c "import subprocess, sys; subprocess.run([sys.executable, 'race_lab.py'], timeout=20, check=True)"
```

This command stops a child that exceeds the outer limit (process creation and cleanup can add delay). It is not a thread cancellation API. The test script launches one additional diagnostic subprocess with its own 10-second timeout; no script launches uncontrolled descendants. If a timeout occurs, stop, inspect the error and check for surviving owned processes before retrying. Do not repeatedly increase deadlines until a test passes. Use `python -m py_compile race_lab.py primitives_lab.py ordered_ledger.py stall_diagnostic.py test_sync.py` to check syntax after saving all files. Do not run tests with `-O` if using additional assertions.

Record actual interpreter version/build/GIL status, OS, CPU availability/quota if known, commands, expected and actual results, exit code, changed code and explanation. Example outputs below are expected patterns, not guarantees of wall-clock performance. File-specific execution evidence is kept separately. The objective is correctness and bounded teardown, not speedup.

## 7. Lab A — Reproduce and repair a lost update

**Difficulty:** beginner → intermediate. **Prerequisites:** Sections 3–4; File 19.03. **Problem:** two workers each increment once. No input from outside the script. Contract: the faulty controlled trial must return 1 and the repaired trial must return 2, regardless of which thread reaches the barrier first. Two workers, two submissions, no file or network I/O. Future failures must propagate. The barrier has a timeout; do not place the rendezvous inside the protected counter region.

Save as `race_lab.py`:

```python
from concurrent.futures import ThreadPoolExecutor
from threading import Barrier, Lock


def counter_trial(protected: bool) -> int:
    value = 0
    lock = Lock()
    rendezvous = Barrier(2, timeout=3)

    def increment() -> None:
        nonlocal value
        if protected:
            rendezvous.wait()  # outside the critical section
            with lock:
                previous = value
                value = previous + 1
        else:
            previous = value
            rendezvous.wait()  # both reads must precede either write
            value = previous + 1

    with ThreadPoolExecutor(max_workers=2) as pool:
        futures = [pool.submit(increment) for _ in range(2)]
        for future in futures:
            future.result(timeout=5)
    return value


def main() -> None:
    print('unprotected:', counter_trial(False))
    print('protected:', counter_trial(True))


if __name__ == '__main__':
    main()
```

Run using the watchdog command in §6. Expected output:

```text
unprotected: 1
protected: 2
```

Walk through the faulty branch: both calls save the same initial value in their separate local `previous` variables. The barrier enforces that both reads occur before either write. On return both write 1. This is a deliberately constructed logical race, not a claim that arbitrary `counter += 1` necessarily fails in this runtime. In the protected branch both threads pass the rendezvous before trying the lock. One reads and writes while holding it, the other then reads the new value and writes 2. Execution order remains unspecified but the result is invariant.

```text
Thread A: rendezvous -> acquire -> read 0 -> write 1 -> release
Thread B: rendezvous -> wait ------------------------> acquire -> read 1 -> write 2 -> release
```

The diagram is one possible ordering, not a promise about A winning. If a participant fails before the rendezvous, the waiting participant eventually raises; inspect `Future.result()` rather than ignoring it. The lock is local to each trial, and both workers are joined by the executor context. A future timeout alone would not guarantee teardown; §6 supplies the outer watchdog.

**Guided modification:** change initial count to 10, predict 11 and 12, verify with a new assertion. Restore it, then independently generalize to exactly three workers and three barrier parties. Keep input capped, and check expected 1 and 3. If you mismatch worker count and parties, predict a broken barrier; do not create an indefinite wait. **Acceptance:** original and modified outcomes agree with your timeline, futures observed, no worker remains after the scope. Record the failing and fixed code and why the GIL is irrelevant to the forced ordering. Hint: changing just the barrier count without worker capacity can prevent all parties from arriving.

## 8. Lab B — Practice RLock, semaphore, event and condition

**Difficulty:** intermediate. **Prerequisites:** §5 and Lab A. **Problem:** demonstrate necessary reentrant acquisition, a two-permit region with three finite jobs, and a consumer waiting for published state. Fixed synthetic input; outputs 7, peak 2, and `ready`. No fairness requirement. The semaphore permits are acquired before changing the counter and released in `finally`; guard protects count and peak. The event gate prevents the first two entrants leaving before peak is observed. The condition protects a one-item list, not a general queue. Maximum three workers. All waits on events and conditions have finite timeouts. No external I/O or resource leaks expected; verify worker futures and pool exit.

Save as `primitives_lab.py`:

```python
from concurrent.futures import ThreadPoolExecutor
from threading import BoundedSemaphore, Condition, Event, Lock, RLock


def reentrant_trial() -> int:
    lock = RLock()

    def inner() -> int:
        with lock:
            return 7

    with lock:
        return inner()


def semaphore_trial() -> int:
    permits = BoundedSemaphore(2)
    guard = Lock()
    full = Event()
    release = Event()
    active = peak = 0

    def worker() -> None:
        nonlocal active, peak
        if not permits.acquire(timeout=5):
            raise TimeoutError('permit unavailable')
        try:
            with guard:
                active += 1
                peak = max(peak, active)
                if active == 2:
                    full.set()
            try:
                if not release.wait(5):
                    raise TimeoutError('release not signalled')
            finally:
                with guard:
                    active -= 1
        finally:
            permits.release()

    with ThreadPoolExecutor(max_workers=3) as pool:
        futures = [pool.submit(worker) for _ in range(3)]
        try:
            if not full.wait(3):
                raise TimeoutError('two workers never entered')
        finally:
            release.set()
        for future in futures:
            future.result(timeout=6)
    if active != 0:
        raise RuntimeError('unbalanced active count')
    return peak


def condition_trial() -> str:
    condition = Condition()
    waiting = Event()
    state: list[str] = []

    def consumer() -> str:
        with condition:
            waiting.set()
            if not condition.wait_for(lambda: bool(state), timeout=3):
                raise TimeoutError('state not available')
            return state[0]

    with ThreadPoolExecutor(max_workers=1) as pool:
        future = pool.submit(consumer)
        if not waiting.wait(3):
            raise TimeoutError('consumer not ready')
        with condition:
            state.append('ready')
            condition.notify_all()
        return future.result(timeout=5)


def main() -> None:
    print('nested result:', reentrant_trial())
    print('peak permit holders:', semaphore_trial())
    print('condition result:', condition_trial())


if __name__ == '__main__':
    main()
```

Expected:

```text
nested result: 7
peak permit holders: 2
condition result: ready
```

In the reentrant example, outer and inner `with` statements balance two acquisitions by one owner. In the semaphore experiment, the main thread releases the gate even on failure. The first two participants can overlap inside the permitted region, but only one modifies the instrumentation counter at a time. A third cannot enter before a permit becomes available. The `active` counter is decremented before release; peak reflects the counted region, not every instant between permit acquisition and release. It does not measure CPU cores or requests/second. In the condition example the consumer holds the condition lock while establishing readiness, then releases it in `wait_for`; publisher updates the state and notifies under the same lock. The consumer reacquires and checks the predicate before reading. The notification is not itself the data.

**Guided modification:** set permit capacity to 1 and adjust the readiness predicate `active == 1`; expected peak 1. Change publisher value and predicted output. Add a separate negative case: never publish, require `wait_for` to return false after a short finite timeout and observe the future error. Do not replace the RLock with a primitive lock in this runnable nested example unless using a bounded nonblocking acquisition; reason about that self-deadlock on paper instead. **Acceptance:** peak respects configured capacity and returns to zero, failure does not silently succeed, all workers exit. Hint: check the acquisition return value before releasing a permit.

## 9. Progress failures: deadlock, starvation and livelock

A safe program preserves correctness; a live program makes required progress. These properties are different. A program can avoid data corruption yet wait forever. A conventional deadlock involves participants unable to advance because each waits for an action that another blocked participant must perform. Other unrelated workers may still run.

Consider a transfer from account 0 to 1 while a second transfer goes from 1 to 0. If each worker locks its source then its destination, they may each acquire one lock and wait on the other.

```text
A holds L0, needs L1 (held by B)
B holds L1, needs L0 (held by A)

Wait-for graph: A ---> B ---> A
Resource allocation graph: A -> L1 -> B -> L0 -> A
```

In the wait-for graph an arrow means waits for. In the allocation graph worker→resource means requested, resource→worker means held. For this two-exclusive-lock model a persistent cycle under the assumptions implies deadlock; a cycle in a general multi-instance resource graph is not automatically sufficient. A thread waiting for its own non-reentrant lock can form a self-cycle. A thread pool can deadlock when all workers wait for dependent work queued to the same saturated pool; a mutex is not required.

The four classical necessary conditions in the resource model:

| Condition | Meaning in the transfer example | How a design can break it |
|---|---|---|
| Mutual exclusion | Each lock is held by at most one actor | Remove sharing where possible; use immutable snapshots |
| Hold and wait | A holds one lock while waiting for another | Acquire needed resources through a different coordinated protocol or release and retry with bounds |
| No preemption | Held resources are not safely taken away | Use cooperative release or rollback protocols where valid; never force-unlock another thread's state |
| Circular wait | Each actor needs the next actor's resource | Enforce a global acquisition order |

These are necessary conditions in the classical model, not a checklist that proves every particular execution is already deadlocked. Prevention changes the design so a condition cannot hold; avoidance checks resource allocations for safety given a model; detection finds evidence of a cycle or stalled progress and recovery restores service or abandons work according to its contract. Do not confuse prevention with a timeout that merely reveals waiting.

### 9.1 Lock-ordering proof

Assign immutable ranks to resources, L0 < L1. Every operation that needs both acquires L0 then L1, even a transfer in the reverse business direction. Release in reverse order. If a thread holds a lock and waits for another, the requested rank is strictly greater than the held rank. A circular chain would require ranks to increase strictly and eventually return to the original rank, a contradiction. This eliminates circular wait involving only these correctly ordered distinct locks. It does not prove absence of all deadlocks, fairness or responsiveness. Include every other lock and callback in the relevant resource graph; do not mix different ranking systems. For dynamic resource sets, use stable unique keys and deduplicate before acquiring; lifetime and registry management need their own contract.

### 9.2 Classify the symptom

| Failure | Progress pattern | Example | Response |
|---|---|---|---|
| Race condition | May finish with wrong answer | Lost increment | Protect invariant, deterministic reproduction |
| Deadlock | Affected participants cannot proceed | A holds L0, B holds L1, each waits for the other | Order resources, remove cycle, bounded recovery |
| Starvation | Other work progresses but one participant repeatedly loses access | An unlucky waiter never gets the lock | Short holds, explicit fair admission if required; measure per-job waiting |
| Livelock | Participants change state repeatedly, but goal is not reached | Both back off and retry in lockstep forever | Bounded retry budget, asymmetric decisions or jitter where appropriate |
| Ordinary delay | Work waits but completion remains possible | Another worker finishes a finite critical section | Observe progress, latency and budget before diagnosing failure |

Neither a lock nor semaphore promises a fair FIFO waiting order. Retry loops without a limit can turn a deadlock workaround into livelock. A timeout, stack snapshot or slow request alone cannot distinguish these cases; combine evidence about owners, waiting dependencies and repeated progress observations. Avoid replacing waits with aggressive spinning; that burns CPU and can worsen starvation. Never restart stateful work blindly: determine whether side effects were committed, whether retry is safe, and what rollback/reconciliation is required.

## 10. Lab C — A thread-safe ledger and a bounded circular-wait probe

**Difficulty:** intermediate → advanced foundations. **Prerequisites:** Labs A/B and §9. **Problem:** two accounts must exchange units without negative balances or creating/destroying units. Concurrent transfers in opposite directions must use the same acquisition order. This is an in-memory teaching model, not a financial transaction system. No persistence, remote services or currency semantics. Inputs: initial tuple of two exact integers in 0..10000; account IDs 0 or 1, distinct; amount exact integer in 1..1000. `bool` is deliberately rejected as an integer. Outputs: `True` on acceptance, `False` on insufficient funds, `ValueError` on invalid input; `snapshot()` returns a pair of values, never a reference to internal mutable state. Maximum total balance 20000; an individual balance may exceed 10000 *after* transfers. Account identities and locks never change. Every mutation and consistent read follows the same order. At most two workers and 200 transfer attempts in the demonstration. The circular-wait probe uses nonblocking second acquisitions and finite barriers, not an actual deadlock.

Save as `ordered_ledger.py`:

```python
from concurrent.futures import ThreadPoolExecutor
from threading import Barrier, Lock


class TwoAccountLedger:
    """In-memory teaching component; account IDs are 0 and 1."""

    def __init__(self, initial: tuple[int, int]) -> None:
        if (type(initial) is not tuple or len(initial) != 2
                or any(type(v) is not int or not 0 <= v <= 10_000
                       for v in initial)):
            raise ValueError('expected two integer balances in 0..10000')
        self._balances = list(initial)
        self._locks = (Lock(), Lock())

    def transfer(self, source: int, dest: int, amount: int) -> bool:
        if (type(source) is not int or type(dest) is not int
                or {source, dest} != {0, 1}):
            raise ValueError('distinct account IDs 0 and 1 required')
        if type(amount) is not int or not 1 <= amount <= 1000:
            raise ValueError('amount must be integer in 1..1000')
        low, high = sorted((source, dest))
        with self._locks[low], self._locks[high]:
            if self._balances[source] < amount:
                return False
            # Compute both values before committing the pair.
            debit = self._balances[source] - amount
            credit = self._balances[dest] + amount
            self._balances[source] = debit
            self._balances[dest] = credit
            return True

    def snapshot(self) -> tuple[int, int]:
        with self._locks[0], self._locks[1]:
            return (self._balances[0], self._balances[1])


def opposing_transfers() -> tuple[tuple[int, int], int]:
    ledger = TwoAccountLedger((1000, 1000))
    ready = Barrier(2, timeout=3)

    def worker(source: int) -> int:
        ready.wait()  # never rendezvous while holding a ledger lock
        accepted = 0
        for _ in range(100):
            accepted += ledger.transfer(source, 1 - source, 1)
        return accepted

    with ThreadPoolExecutor(max_workers=2) as pool:
        futures = [pool.submit(worker, i) for i in (0, 1)]
        accepted = sum(f.result(timeout=5) for f in futures)
    return ledger.snapshot(), accepted


def circular_wait_probe() -> tuple[bool, bool]:
    """Model a cycle without ever blocking on a second lock."""
    locks = (Lock(), Lock())
    both_held = Barrier(2, timeout=3)
    both_checked = Barrier(2, timeout=3)

    def worker(index: int) -> bool:
        with locks[index]:
            both_held.wait()
            acquired = locks[1 - index].acquire(blocking=False)
            try:
                both_checked.wait()  # first locks still held by both
                return acquired
            finally:
                if acquired:
                    locks[1 - index].release()

    with ThreadPoolExecutor(max_workers=2) as pool:
        futures = [pool.submit(worker, i) for i in (0, 1)]
        return (futures[0].result(timeout=7), futures[1].result(timeout=7))


if __name__ == '__main__':
    print('second-lock probes:', circular_wait_probe())
    print('ordered transfers:', opposing_transfers())
```

Expected:

```text
second-lock probes: (False, False)
ordered transfers: ((1000, 1000), 200)
```

### 10.1 Trace the implementation

1. Constructor validates input and creates two fixed locks. Its mutable list is private by convention; clients must not mutate `_balances` or `_locks`.
2. `transfer` validates independent arguments before acquiring locks. Sort the account IDs, not the direction of the transfer. Both calls `(0,1,1)` and `(1,0,1)` acquire lock 0 before lock 1.
3. While both are held, check available funds and calculate both values. Rejection changes neither balance. Successful commit updates both before releasing either lock. Snapshot holds both locks and returns an immutable tuple, so it cannot observe the pair halfway through a normal successful update.
4. Both opposing workers can execute at most 100 transfers each. Initial balances 1000 cover even the worst order of 100 outgoing units before any incoming units. Therefore all 200 transfers are accepted and net flow is zero. This arithmetic is independent of actual scheduling order.
5. `circular_wait_probe` deliberately holds different first locks. The first barrier establishes that both are held, and the second barrier prevents release until both nonblocking probes finish. Both probes return false. The barriers have timeouts and the contexts unwind on failure. This is a narrowly controlled exception to the normal rule against waiting while holding locks: here it demonstrates a potential cycle without a blocking second acquisition. Never copy this barrier arrangement into real transaction code. No actual permanent deadlock is executed.

### 10.2 Correctness argument and limitations

Precondition: valid arguments and private state owned by the component. Invariant: total units = initial sum and both balances are nonnegative. If funds are insufficient, no mutation happens. If amount x is accepted, new balances are a−x and b+x (or vice versa); sum stays a+b and a−x ≥ 0. Every public operation uses both locks, so an observer cannot see intermediate values in normal operation. For two fixed accounts this is O(1) arithmetic and auxiliary space (integers are bounded); wait time is not bounded by algorithmic complexity. This is a lock-order demonstration, not a performance-optimal ledger: a single lock would be simpler and effectively serialize the same operations. With many accounts, consistent lock ranking can permit independent transfers to overlap, but snapshot consistency, dynamic registry and lifetime management add complexity. A lock is not rollback or durable atomic commit if a fatal error or asynchronous interruption occurs during writes. No production crash consistency, monetary correctness or cross-process protection is claimed.

**Guided modification:** start with `(3,0)` and attempt 4 units; require rejection and unchanged snapshot. Then transfer 3 and expect `(0,3)`. Independently design a single-lock version with exactly the same interface and compare semantic outcomes. Do not weaken the tests or replace the negative scenario with a success. Draw the rank-order proof for both versions. **Acceptance:** invalid input rejected, rejected transaction preserves both balances, every accepted transaction preserves the sum, all futures are observed, no stuck worker within the outer deadline.

## 11. Lab D — Diagnose a controlled stalled worker

**Difficulty:** intermediate. **Prerequisites:** event coordination and failure taxonomy. **Purpose:** use Python stack evidence to distinguish an observed waiting site from a proven deadlock. Run only in its own disposable subprocess (watchdog in §6). One worker waits on an event with a 4-second limit; the main thread enables a one-shot traceback timer, inspects a temporary diagnostic file, then always signals release and cancels the timer. No forced process exit via `faulthandler`, no external process inspection, no deliberate indefinite wait. Expected output includes `waiting_worker` in a captured stack and `worker released and joined`. Thread IDs, absolute paths, stack depths and scheduling are variable. Diagnostic output may expose local paths; use synthetic workloads and sanitize before sharing.

Save as `stall_diagnostic.py`:

```python
import faulthandler
import tempfile
from concurrent.futures import ThreadPoolExecutor
from pathlib import Path
from threading import Event
from time import monotonic, sleep


def capture_stall() -> str:
    ready, release = Event(), Event()

    def waiting_worker() -> None:
        ready.set()
        if not release.wait(4):
            raise TimeoutError('diagnostic gate expired')

    with tempfile.TemporaryDirectory() as folder:
        path = Path(folder) / 'trace.txt'
        with path.open('wb') as output, ThreadPoolExecutor(max_workers=1) as pool:
            future = pool.submit(waiting_worker)
            try:
                if not ready.wait(2):
                    raise TimeoutError('worker never started')
                faulthandler.dump_traceback_later(0.05, file=output)
                deadline = monotonic() + 2
                while monotonic() < deadline:
                    trace = path.read_text(encoding='ascii', errors='replace')
                    if 'waiting_worker' in trace:
                        break
                    sleep(0.01)  # poll diagnostic output, not correctness
                else:
                    raise TimeoutError('expected stack not observed')
            finally:
                faulthandler.cancel_dump_traceback_later()
                release.set()
            future.result(timeout=5)
        return path.read_text(encoding='ascii', errors='replace')


if __name__ == '__main__':
    print(capture_stall())
    print('worker released and joined')
```

Use the portable outer subprocess command from §6 with this filename. The trace timer is global to the process: scheduling a new timer replaces a previous one. Keep its output file open until the timer has fired or been cancelled. The script polls a diagnostic artifact only, not the condition required for correctness; readiness and release use events. The timer delay is deliberately small for a local demo; no assertion requires exactly 50 ms elapsed. If no expected stack appears by the observation deadline, fail explicitly, release the worker and inspect runtime capabilities. The test checks for the worker function and the joined marker rather than specific thread IDs. One stack capture shows the waiting location, not the reason a real dependency cannot make progress. A normally delayed worker can have a similar stack.

**Guided modification:** change the worker's name or function name and update the observation contract deliberately; verify the output. Independently add an explicit phase label to a local log before each wait, outside any application lock. Capture two observations in separate runs and explain which facts establish a wait and which would be needed to establish a cycle. **Acceptance:** evidence identifies the waiting function, timer cancelled before closing the file, worker exits normally, temporary file removed by context, no sensitive trace retained outside the lab. Do not configure repeated unbounded dumps; output itself is a resource.

## 12. Automated verification

Save as `test_sync.py` next to the other four scripts. Use `unittest` to make the correctness claims independently checkable. The suite observes worker outcomes, forces the lost-update schedule, checks both directions of the ledger, exercises a concurrent reader and tests error handling. It includes a negative control (known incorrect algorithm yields 1); passing that test means the reproduction worked, not that the defective implementation is safe. It also tests a broken barrier, accidental semaphore over-release and lock cleanup after an exception. The diagnostic test runs in a separate process.

```python
import subprocess
import sys
import threading
import unittest
from concurrent.futures import ThreadPoolExecutor
from pathlib import Path

from ordered_ledger import TwoAccountLedger, circular_wait_probe, opposing_transfers
from primitives_lab import condition_trial, reentrant_trial, semaphore_trial
from race_lab import counter_trial


class SyncTests(unittest.TestCase):
    def test_forced_lost_update(self):
        for _ in range(10):
            self.assertEqual(counter_trial(False), 1)

    def test_protected_update(self):
        for _ in range(10):
            self.assertEqual(counter_trial(True), 2)

    def test_rlock(self):
        self.assertEqual(reentrant_trial(), 7)

    def test_permit_limit(self):
        self.assertEqual(semaphore_trial(), 2)

    def test_condition(self):
        self.assertEqual(condition_trial(), 'ready')

    def test_circular_wait_probe(self):
        self.assertEqual(circular_wait_probe(), (False, False))

    def test_ordered_transfer(self):
        self.assertEqual(opposing_transfers(), ((1000, 1000), 200))

    def test_insufficient_and_boundary(self):
        ledger = TwoAccountLedger((3, 0))
        self.assertFalse(ledger.transfer(0, 1, 4))
        self.assertEqual(ledger.snapshot(), (3, 0))
        self.assertTrue(ledger.transfer(0, 1, 3))
        self.assertEqual(ledger.snapshot(), (0, 3))
        self.assertTrue(ledger.transfer(1, 0, 1))

    def test_invalid_input(self):
        for initial in ((-1, 0), (True, 0), (0,), [1, 2], (10001, 0)):
            with self.subTest(initial=initial), self.assertRaises(ValueError):
                TwoAccountLedger(initial)
        ledger = TwoAccountLedger((5, 5))
        for args in ((0, 0, 1), (2, 1, 1), (True, 0, 1), (0, 1, False),
                     (0, 1, 0), (0, 1, 1001), (0, 1, 1.5)):
            with self.subTest(args=args), self.assertRaises(ValueError):
                ledger.transfer(*args)
        self.assertEqual(ledger.snapshot(), (5, 5))

    def test_snapshot_invariant(self):
        ledger = TwoAccountLedger((500, 500))
        ready = threading.Barrier(3, timeout=3)

        def writer(source):
            ready.wait()
            return sum(ledger.transfer(source, 1-source, 1) for _ in range(100))

        def reader():
            ready.wait()
            return [ledger.snapshot() for _ in range(200)]

        with ThreadPoolExecutor(max_workers=3) as pool:
            a, b, c = pool.submit(writer, 0), pool.submit(writer, 1), pool.submit(reader)
            self.assertEqual(a.result(timeout=5), 100)
            self.assertEqual(b.result(timeout=5), 100)
            for balances in c.result(timeout=5):
                self.assertEqual(sum(balances), 1000)
                self.assertGreaterEqual(min(balances), 0)
        self.assertEqual(ledger.snapshot(), (500, 500))

    def test_context_release_on_exception(self):
        lock = threading.Lock()
        with self.assertRaises(ValueError):
            with lock:
                raise ValueError('injected')
        self.assertTrue(lock.acquire(blocking=False))
        lock.release()

    def test_bounded_semaphore_overrelease(self):
        permits = threading.BoundedSemaphore(1)
        with self.assertRaises(ValueError):
            permits.release()

    def test_barrier_timeout(self):
        barrier = threading.Barrier(2, timeout=0.05)
        with self.assertRaises(threading.BrokenBarrierError):
            barrier.wait()
        self.assertTrue(barrier.broken)

    def test_diagnostic_subprocess(self):
        script = Path(__file__).with_name('stall_diagnostic.py')
        run = subprocess.run([sys.executable, str(script)], capture_output=True,
                             text=True, timeout=10, check=True)
        self.assertIn('waiting_worker', run.stdout)
        self.assertIn('worker released and joined', run.stdout)

    def test_owned_threads_joined(self):
        before = set(threading.enumerate())
        counter_trial(True)
        semaphore_trial()
        opposing_transfers()
        after = set(threading.enumerate())
        self.assertFalse(after - before)


if __name__ == '__main__':
    unittest.main(verbosity=2)
```

Run `python -m py_compile race_lab.py primitives_lab.py ordered_ledger.py stall_diagnostic.py test_sync.py` then the watchdog command from §6 with `test_sync.py`. Expected: 15 passing test methods, no failures or errors; time varies by machine. The suite's concurrent snapshot test uses a barrier to align worker starts, but it does not prove a particular snapshot occurs between two commits. It tests 200 returned snapshots under potential overlap. The locked counter's proof and ledger ordering argument are needed in addition to test results. The cleanup check compares `threading.enumerate()` before/after in this isolated test process: it is a narrow Python-thread observation, not proof that every native thread, handle, memory allocation or subprocess resource is released. For comprehensive lifecycle tests follow File 15 and Module 20. The outer watchdog is the last containment boundary, not proof that all internal waits are bounded.

### 12.1 Test design: control a schedule instead of guessing it

- Arrange: construct fresh state and bounded gates; ensure the pool has enough workers for all participants.
- Act: deliberately establish the required ordering using barriers/events; collect all future results. Avoid arbitrary sleep as synchronization.
- Assert: compare state/invariant and explicit outcome counts, not print order or an assumed lock winner.
- Clean up: release test gates in `finally`, let context-managed pools join, cancel diagnostic timers and remove temporary files. On failure, preserve evidence without claiming success.

A test suite cannot enumerate all interleavings. Use proofs, code review, stress tests with bounded workload, and deterministic reproduction together. A passing stress run alone is weak evidence; a deliberately forced race and a failing mutation are much stronger. When modifying the code, add an independent holdout test before asking AI to review. Never delete failure tests, make assertions less specific, fake futures, or hide timeouts to obtain a green test suite.

## 13. Contention, engineering trade-offs and production design

### 13.1 How contention costs arise

Lock contention occurs when work must wait for a lock held by another actor. Uncontended acquisition still has bookkeeping cost; contention may involve scheduling, cache traffic and time spent waiting. A long critical section can serialize unrelated requests and increase tail latency. More workers can worsen the bottleneck. Distinguish time waiting to acquire from time spent holding a lock. Use `perf_counter()` or `monotonic()` for elapsed intervals (not wall-clock calendar time). Track per-operation wait, hold and end-to-end latency with separate counters or per-worker records merged outside the protected region. Measuring inside a lock adds overhead, so disclose instrumentation. Do not treat a wait time as CPU time. Measure representative workloads separately from the diagnostic run.

Worked model (hypothetical, not an experiment): if each operation holds the same exclusive lock for exactly 5 ms, at most 1/0.005 = 200 such operations/s can pass through that region in the ideal saturated model. If four operations all arrive together, with no overhead and no other work, the first finishes at 5 ms, second 10 ms, third 15 ms, fourth 20 ms; mean completion latency = (5+10+15+20)/4 = 12.5 ms. Which worker finishes in which slot is unspecified. Adding eight workers does not raise that lock's theoretical service capacity. Reducing the protected time to 2 ms would raise the theoretical ceiling to 500/s, only if the invariant remains intact and other bottlenecks do not dominate. Do not infer a measured improvement from this arithmetic.

A second example: 100 jobs with 1 ms independent processing and 1 ms under the same lock require at least 100 ms of exclusive hold time; even with ideal overlap, total elapsed time is at least 100 ms (plus other constraints). The sequential ideal is 200 ms; speedup cannot exceed 2× in this model. For finite workload, scheduling and communication costs can reduce it further. This is a simple capacity lower bound, not a universal application of Amdahl's Law.

### 13.2 Design options

| Design | Benefit | Cost / limitation |
|---|---|---|
| One component-wide lock | Easy invariant reasoning, simple ordering | Serializes all protected operations |
| Per-resource locks with fixed order | May allow independent resource pairs to overlap | More complex ownership, lifetime, snapshots and ordering |
| Immutable snapshots | Readers cannot mutate the published value | Creating copies costs time/memory; publication still needs a defined protocol; shallow immutability may hide mutable members |
| Thread-confined state | No cross-thread mutations of owned state | Merge/transfer overhead, task ownership constraints |
| Single-owner + message passing | State transitions centralized; reduced lock sharing | Queue capacity, failure and reply protocol required; next lesson owns queue lifecycle |

Prefer simplest design meeting correctness and service budgets. Do not shard locks without proof that each shard is independent or multi-shard operations preserve cross-shard invariants. Never hold a lock around a slow model invocation solely to increment a counter; take or return a permit separately, use `finally`, and protect the accounting update narrowly. Never expose a mutable backing list through a supposedly thread-safe public property. Do not assume that sharing a client object is safe just because your own code is locked; verify its documented thread-safety contract, or confine it to an owner.

### 13.3 Application cases

| Domain | Shared state / risk | Suitable design and boundary |
|---|---|---|
| Backend software | Concurrent inventory reservations oversell capacity | Atomic check-and-reserve in process; database transaction if multi-process durable state |
| Data engineering | Workers update ingestion counts and checkpoints | Per-worker counters with merge; durable checkpoint protocol belongs to pipeline architecture |
| DevOps/SRE | Worker health state and metric aggregation | Bounded ownership, lock wait metrics and stack capture; avoid sensitive logs |
| ML engineering | Shared feature cache updates or concurrent model loading | Protect cache metadata, avoid expensive computation under lock, revalidate before commit; verify native-library thread safety |
| MLOps / ML platforms | Concurrent deployment state transitions | Local lock only within one controller process; use durable coordination for multiple controllers |
| Generative AI / agents | Tool-call quota, shared session state and request slots | Explicit admission permits, independent session ownership and safe result aggregation; permit is not tokens/minute or requests/minute |
| AI infrastructure | Worker resource bookkeeping and GPU model cache state | Protect admission/reservation invariants; measure actual CPU/GPU resource limits separately; a Python lock does not coordinate GPU kernels |

Production observability: record job ID (synthetic or sanitized), operation name, lock rank, wait duration, hold duration, outcome, worker identity and progress count. Do not emit logs while holding hot locks when avoidable; log systems can themselves take locks and introduce dependency cycles. Check p95/p99 only with adequate representative data, not a handful of trials. Establish a service budget and overload policy with upstream admission bounds; a semaphore limits active holders, not the number of allocated tasks. Avoid unlimited waiting or retries. Do not use process restart as a substitute for resolving uncertain side effects.

## 14. Systematic troubleshooting runbook

Start from the observed contract violation, not a guessed cause.

| Symptom | Evidence to collect | Next action |
|---|---|---|
| Wrong count, negative balance or inconsistent read | Before/after invariant, caller IDs, relevant reads/writes | Reproduce with controlled ordering; find all accesses to state |
| No progress and threads waiting | Stack dumps, lock ranks, owner and waiter relationships | Draw wait-for graph; check cycles, self-acquisition and saturated executor dependencies |
| Some workers never complete, others succeed | Per-worker wait distributions, admission and scheduling records | Evaluate starvation, fairness requirements and long hold times |
| High CPU with little completed work | Retry counts, progress counters, stack evidence | Check spin/retry livelock; cap retries and introduce sensible backoff |
| Slow but advancing | Wait/hold durations, CPU and I/O, completed-job count | Identify bottleneck; do not diagnose deadlock from latency alone |
| Missing participant at a barrier | Future exception, pool capacity, phase count | Abort phase; use a new barrier after cleanup |
| Notification ignored | Predicate, lock owner, notification timing | Use same condition lock and recheck predicate |
| Unexpectedly high semaphore concurrency | Acquire/release pairing, guard instrumentation | Check failed acquisitions, duplicate releases, alternate call paths |

For a real incident, capture only authorized diagnostic information, use deadlines and escalation policy, stop new work before recovery when appropriate, and reconcile accepted/completed/failed/abandoned work. A timeout is evidence that a wait exceeded its budget, not permission to release another worker's lock. If local state may have been partially committed, isolate the component and recover according to the domain contract. Module 18 owns broader recovery patterns, Module 20 owns advanced test methodology and File 15 expands shutdown tests.

## 15. Independent practice and mastery verification

Complete the following after the guided examples. Do not copy a solution from an AI assistant. Use the same disposable environment, bounded workers, finite loops, no external resources, outer subprocess watchdog and evidence record. Hints are progressive; read only as needed. Deliver source, tests, expected/actual outputs, a timeline, a resource-bound note and a short engineering decision record. These exercises are specifications, not executed reference solutions.

### Exercise 1 — Reservation manager (beginner/intermediate)

Implement `try_reserve(n)` and `release(n)` for a capacity of 4 units. Require exact positive integer amounts no greater than capacity; reject invalid inputs before mutation. Define whether over-release raises an error; it must not increase capacity beyond 4. Use two or three workers and at most eight fixed requests. A rejected reservation must not mutate availability. Include simultaneous requests for the final unit, zero/negative/bool input, full capacity, release after a worker exception and a consistent snapshot. Define which caller owns a reservation; a simplistic aggregate counter cannot prove per-client ownership, so either keep it internal or return a reservation token and track at most eight tokens. Use an event/barrier outside the critical region to coordinate contenders. **Acceptance:** 0 ≤ available ≤ 4, sum of active reserved units plus available = 4, no double release, each outcome observed. Hint 1: identify the check-then-act pair. Hint 2: place the check and mutation under the same lock. Hint 3: separate admission count from worker pool size. Explain why a semaphore alone may not enforce token ownership.

### Exercise 2 — Compare single-lock and ordered-lock ledger (intermediate)

Implement a separate single-lock version of the same two-account API. Use the same input limits and integer oracle. Test normal transfer, exact-balance transfer, rejected transfer, invalid amount, opposing transfers and concurrent snapshots. Do not replace the ordered version. Use at most three workers and 200 operations per run. Predict correctness before executing. Optionally measure five alternating repeated runs with identical inputs, worker counts and timing boundaries (including or excluding pool lifecycle consistently); check every output, record raw samples and median/range. No required speedup. **Acceptance:** both implementations meet invariant, no leaked workers, you can explain why per-account locks provide no necessary benefit in this particular two-account implementation. Hint: fewer locks can simplify proof and maintenance.

### Exercise 3 — Three-resource ordering (advanced foundations)

Design a three-account in-memory component with fixed IDs 0,1,2, initial values 100 each and bounded unit transfers. At most three workers, 30 transfers per worker. Acquire resources in stable rank order and only once. For a full snapshot acquire all three in ascending order. Draw a potential cycle for source-first acquisition without executing a blocking cycle. Test a cycle of opposing business transfers, duplicate IDs, insufficient funds and injected failure before mutation. **Acceptance:** total stays 300, no negative balances, consistent snapshot and bounded termination. Explain why rank order does not guarantee fairness or eliminate unrelated callback cycles. Hint: a global order must apply to snapshot code too.

### Exercise 4 — Single-owner cache design (advanced reasoning)

A local AI service maintains a fixed cache of at most 8 synthetic keys, with two callers that may miss the same key. Compare a lock-protected metadata design and a single-owner/message-passing design on paper. Define cache invariants, miss policy, ownership of expensive work, error propagation, entry cap and shutdown boundary. Do not implement unbounded queues or call a real model. If implementing a small lock-based version, use fake computation with at most 16 calls, compute outside the lock and revalidate version before commit; explicitly state whether duplicate work is acceptable. **Acceptance:** explain how stale computations are rejected, how callers avoid blocking while holding metadata lock, and how the next lesson's bounded queue would change the architecture. Hint: protecting cache integrity and avoiding duplicate computation are separate requirements.

### Knowledge assessment (answer without notes first)

1. Draw a valid interleaving that produces a lost update with the GIL enabled. Why is one Python statement not proof of atomicity?
2. Define an invariant for a two-account transfer. Why must the reader use the same synchronization protocol as writers?
3. Explain the difference between `Lock` and `RLock`; what happens if the owner acquires twice?
4. What does failed `acquire(timeout=...)` tell you? What must you not do afterward?
5. Why is `if not lock.locked():` not an adequate guard?
6. How does `Condition.wait_for` differ from an `Event`? What does notification guarantee and not guarantee?
7. Why is a barrier different from a semaphore? What happens if one party fails to arrive?
8. State the four deadlock conditions. Draw a wait-for cycle for two locks and prove the rank-order repair.
9. Distinguish livelock, starvation and a legitimate slow operation. What evidence would differentiate them?
10. How can a saturated thread pool deadlock without a mutex cycle?
11. Compute the ideal saturated capacity of one lock held 4 ms per operation; what limits this interpretation?
12. Explain the result of the nonblocking circular-wait probe. Why is it not evidence that a permanent deadlock was executed?
13. What does a stalled-worker stack tell you? What additional evidence is required to prove a cycle?
14. Why can releasing a lock after an exception still leave invalid business state?
15. How would you test a free-threaded deployment and verify an AI-generated locking patch without relying on its claims?

After answering, check against the relevant sections. For Q11 the arithmetic is 1/0.004 = 250 operations/s under the stated ideal service assumptions. For the reasoning questions, grade yourself on the explicit contract, counterexample, failure mode and limits rather than keyword recall. Have a peer or mentor review your original diagrams and implementation before marking mastery.

### Evidence and gate

- [ ] Explain all five failure/delay categories with original scenarios; answer at least 12 of 15 questions correctly, including Q1, Q2, Q4, Q8 and Q14. This is a proposed lesson threshold, not the module's official completion gate.
- [ ] Run all five files, save commands/actual results and show the deterministic failure and repair.
- [ ] Independently complete Exercises 1 and 2, and at least one of Exercises 3 or 4; explain every synchronization choice and failure policy.
- [ ] Modify a test and an implementation without AI assistance, preserve the original tests, demonstrate a failing negative control and a passing repair.
- [ ] Document platform/version/build, bounded work, cleanup evidence, remaining gaps and an ADR comparing alternatives. Do not mark an unavailable free-threaded runtime as tested.
- [ ] Explain the lock-order proof and independently reproduce it on a three-resource graph. No deliberately uncontrolled deadlocks.

Evidence record (copy into a separate practice log): environment; exact command; script revision/hash; workload and limits; predicted outcome; actual output/exit status; invariant; negative test; worker termination observation; timing methodology if measured; diagnosis and correction; unresolved compatibility; independent change and retest. Keep raw failing evidence. Never equate a generated lesson or a green test suite with learner mastery.

## 16. Summary and curriculum handoff

Synchronization protects a defined invariant, not just a variable. A critical section must include every read and mutation required for that invariant. Locks, permits, events, conditions and barriers solve different coordination problems. Order locks consistently, avoid waiting on dependencies while holding them, and distinguish deadlock from starvation and livelock. Prefer ownership and immutable state where practical. Test controlled schedules and observe outcomes; do not rely on the GIL or sleep timing.

Next: `06-queues-producer-consumer-patterns-and-backpressure.md` in this same subcategory. It develops message passing, bounded work queues and producer–consumer shutdown from the coordination and ownership principles established here. Do not assume a queue is durable or that its capacity bounds all application memory. Later lessons cover async-specific primitives, cancellation, resource-leak testing and performance profiling. Advance only after resolving prerequisite gaps and following curriculum approval requirements.
