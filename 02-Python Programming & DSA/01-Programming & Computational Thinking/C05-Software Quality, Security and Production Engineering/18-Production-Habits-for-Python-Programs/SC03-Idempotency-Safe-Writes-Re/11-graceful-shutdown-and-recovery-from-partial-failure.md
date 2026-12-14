# Graceful Shutdown and Recovery from Partial Failure

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C05-Software Quality, Security and Production Engineering  
**Module:** 18-Production-Habits-for-Python-Programs  
**Subcategory:** SC03-Idempotency-Safe-Writes-Retries-and-Recovery  
**Lesson:** 18.11 — scheduled file 09/18; category position 43/69 in the supplied generation schedule.  
**Baseline:** Python 3.13, standard library, pytest; single-owner private local workspace.  
**Level:** Foundation to intermediate, with production-oriented failure reasoning.

---

## 1. Purpose and learning outcomes

Imagine an inventory import job that must record three receipts. It has recorded the first receipt when an operator asks the application to stop for maintenance. The operator wants the program to release resources, preserve completed work and stop within an agreed budget. Tomorrow the same input will be processed again. What should the application do with the remaining two receipts? What if it had already inserted the second receipt but not committed it? What if all receipts were committed but the summary file had not been published? These are three different recovery situations. Closing a program politely is not enough to solve them.

Lessons 18.04, 18.05 and 18.09 gave you stable operation identity, safe publication and bounded retries. This lesson joins those concepts to resource ownership and persistent progress. You will design a synchronous Python batch job that can stop accepting new work, either finish or roll back an in-flight transaction, close owned resources, and restart using verified durable state. You will investigate both cooperative interruptions and abrupt child-process termination. You will not use real inventory, live servers, real credentials or production processes.

By the end you should be able to:

- Distinguish normal completion, requested shutdown, failure, forced termination and an unresponsive process.
- Explain Python's signal delivery model, the default `KeyboardInterrupt` behavior, and why a signal handler should do minimal work.
- Choose safe work-unit boundaries, define the drain policy and identify the owner of each resource.
- Explain why cleanup, rollback, checkpointing, idempotency, durability and recovery solve different problems.
- Design a checkpoint that advances atomically with its business effect, and verify the checkpoint against persistent records before restart.
- Define a cooperative shutdown budget using a monotonic clock, explain what is and is not bounded, and handle expiry without assuming rollback of committed effects.
- Verify exact persisted effects, process exit status, report integrity and recovery through isolated tests and fault injection.
- Diagnose an incomplete or ambiguous outcome without deleting authoritative state or repeating side effects blindly.

**Scope:** one process at a time, one local SQLite database, one derived report. This is an educational reliability specimen, not a general production service, HA system, concurrent worker queue or disaster-recovery guarantee. Asynchronous task cancellation and worker coordination belong to M19; distributed recovery, orchestration and deployment lifecycle belong to later engineering disciplines.

## 2. Prerequisites and study procedure

| Prerequisite | Readiness question | Remediation if unsure |
|---|---|---|
| Computer Fundamentals — OS processes, memory, filesystem, signals | What survives when a process loses all its memory? | Review process lifecycle and storage; use a disposable script. |
| M06 exceptions and resource cleanup; M12 context managers | When does `finally` run? Who closes a handle? | Trace a `try/finally` and `with` using a synthetic file. |
| M07 CLI and structured data; M14 time and SQLite | What differs between a database commit and file write? | Revisit transactions, monotonic time, stdout/stderr. |
| M09 tests and debugging; M17 secure coding | How can a test prove that an invalid operation made no persistent change? | Use `tmp_path`, explicit exceptions, a real local DB and independent expected rows. |
| M18.01/.03/.12 and .02/.10 | When should resources be initialized? What may a terminal diagnostic reveal? | Review startup and exit contracts, fixed event names and low-cardinality metrics. |
| M18.04 idempotency, .05 safe writes, .09 bounded retries | Why is an uncertain response not evidence of failure before commit? | Trace commit, publication and late-response failures separately. |
| M19 preview only | Why is a blocking function not necessarily interruptible? | Understand cooperative stop versus preemption; no async prerequisite here. |

**Readiness drill:** on paper, write three receipt quantities `(4, 7, 2)` and predict the stored rows if the first receipt commits, the second inserts then rolls back, and a new process resumes. The correct final total is 13, with three unique effects. If your reasoning depends on an in-memory counter surviving a restart, revisit M18.04 before coding.

**Study sequence:** read Sections 3–6, draw the state machine yourself, predict the fault table, implement and run Sections 7–8, investigate one failure using Section 9, then solve the independent exercises and project without a generated solution. Estimate 3–5 hours for the guided material and 2–4 hours for independent practice, depending on prerequisite mastery. The estimate is a learning plan, not an operational time guarantee.

## 3. Application termination from first principles

### 3.1 Vocabulary and responsibilities

| Term | Meaning in this lesson |
|---|---|
| Shutdown | Transition from accepting work to a terminal process state. |
| Graceful shutdown | A cooperative procedure that stops admission, settles work at defined boundaries, releases resources and reports the outcome. It may still end with incomplete business work. |
| Cancellation request | A request to stop scheduling/continuing work. It does not prove that an existing operation has been undone. |
| Drain | Allow selected already-admitted work to finish, within a policy. |
| Work unit | Smallest independently recoverable business operation; one receipt transaction here. |
| Checkpoint | Persisted representation of verified progress; here the next uncommitted sequence index. |
| Partial failure | Some components or steps succeeded while others did not; e.g. committed DB plus missing report. |
| Recovery | Reconcile durable evidence, decide what remains, resume or repair without corrupting state. |
| Forced termination | Execution stops without the application necessarily reaching its cleanup logic. |
| Resource ownership | Responsibility to release a resource or arrange transfer of that responsibility. |
| Shutdown budget | Time allowance for stopping; distinguish a cooperative application target from an externally enforced deadline. |

A graceful stop is a *procedure*, not an exit code. A program can gracefully stop with unfinished work and report non-success; a program can also exit with 0 and still leave an incorrect database. Correctness must be verified independently of the termination mechanism.

### 3.2 Normal and abnormal paths

| Trigger | Typical Python-level behavior | Recovery implications |
|---|---|---|
| Normal return / `sys.exit()` | Normal unwinding, assuming no later failure. `sys.exit` raises `SystemExit`. | Confirm all work and publication complete before returning success. |
| Ordinary uncaught exception | Unwinding executes active cleanup blocks; process usually ends nonzero if exception reaches top. | Roll back active transaction; earlier commits remain. |
| Ctrl+C / default `SIGINT` handler | Commonly raises `KeyboardInterrupt` in the main Python thread. | May interrupt at inconvenient points; catch at a deliberate boundary, reconcile. |
| Handled `SIGTERM` or `SIGINT` | Application may set a stop flag and continue until safe boundary. | Stop admitting work; do not confuse signal receipt with immediate exit. |
| Unhandled `SIGTERM` on POSIX | Default action is termination; Python cleanup need not run. | Restart from durable evidence, not a presumed final callback. |
| POSIX `SIGKILL` | No handler can intercept it. | No reliance on `finally`, `atexit`, flush or shutdown callbacks. |
| `os._exit()` | Immediate process exit without Python's usual shutdown actions. | Useful in an isolated child lab for testing abrupt exit, not a normal cleanup strategy. |
| OS crash, power loss, storage failure | Process may not execute any further instructions. | Depends on storage guarantees, journaling, synchronization, backups and recovery policy. |

Some failures are not process termination: a timeout, lost acknowledgment, or disk-write error can leave a program alive but uncertain about an effect. In all cases separate the trigger, actual durable state, and reported outcome. The OS normally reclaims process handles on exit; that is not equivalent to application-level commit, flushing user-space buffers or cleanup of named temporary files. An external service, spawned worker or reserved resource may have a lifecycle independent of the exiting process.

### 3.3 Shutdown state machine

```text
STARTING --invalid config--> REJECTED
    |
    v
RUNNING --stop requested--> STOP REQUESTED
    |                             |
    | all work committed          v
    |                      SETTLE IN-FLIGHT UNIT
    |                        /                \
    |                 finish+commit       rollback
    |                        \                /
    |                         v              v
    |                    RECONCILE CHECKPOINT
    |                             |
    v                             v
PUBLISH DERIVED RESULT        RELEASE RESOURCES
    |                             |
    v                             v
COMPLETE (0)             STOPPED / INCOMPLETE (1)

Fault at any stage --> failure boundary --> reconcile on restart
Forced termination --> no assumed cleanup --> reconcile on restart
```

The diagram is conceptual: our implementation closes the database after reconciliation before publishing, and a stop during publication may retain the previous report. Publication itself can succeed just before interruption. The durable state, not this diagram or a log message, decides the next action. An invalid startup request returns 2; ordinary operational failure returns 1. These are this application's conventions, not universal process-status laws.

### 3.4 Why `finally`, destructors and `atexit` are insufficient

Use explicit scope to own resources. `with` invokes the context manager's exit method when control leaves the body through ordinary execution or exception unwinding. `try/finally` executes the `finally` block during ordinary unwinding. Neither is a storage transaction by itself; code in cleanup can also fail, block or be interrupted. Do not return from `finally` because it can override an earlier return or exception. `__del__` depends on object lifecycle and is unsuitable as the sole mechanism for critical cleanup. `atexit` is useful for optional normal-exit tasks, but not for forced termination or fatal interpreter failures; do not use it to commit all receipts at process exit.

One important Python distinction: `KeyboardInterrupt` and `SystemExit` inherit from `BaseException`, not `Exception`. A normal `except Exception` intentionally avoids intercepting them. A narrow resource/transaction wrapper can catch `BaseException` to attempt rollback and immediately re-raise; it must not silently swallow interruption or convert it into a retry. If rollback itself fails, the result is not known safe; preserve exception context and escalate. The CLI boundary may explicitly catch `KeyboardInterrupt` to report incomplete work after cleanup unwinds. The following lab does both, for different reasons.

## 4. Signal handling, cooperative stop and resource ownership

### 4.1 Signal delivery in Python

A signal is an OS-level notification delivered to a process, not an ordinary function call from your main loop. A terminal interrupt and an operator's termination request are common sources. CPython does not execute your Python handler directly inside the low-level C signal handler: notification is recorded and a Python-level handler runs later in the main thread of the main interpreter. Only that main thread may install handlers. A long-running native operation can delay delivery at the Python level. If a handler raises an exception, ordinary main-thread code may observe it at a surprising point. A caught signal therefore does not imply that the current database call, network operation or computation has returned.

For this synchronous lab, define a handler with `(signum, frame)` parameters and set only a Boolean stop request. `signum` identifies the signal; `frame` is the current stack frame or `None`; we do not inspect it. `signal.signal` installs a handler for an available signal; `signal.getsignal` reads the previous one. Restore previous handlers on ordinary exit, because the process may be hosting other code. Do not set them at import time or assume the library owns all process-wide signal policy. Avoid blocking I/O, database operations, lock acquisition, logging or complicated cleanup in the handler. A handler that asks the same locked system to stop can deadlock it. Repeated signals in our design simply keep the request true; they do not extend the budget or force another cleanup path.

A Boolean flag is sufficient for this single-main-thread specimen. In a multi-threaded worker system, define admission and cancellation using appropriate synchronization outside the signal handler; a flag alone is not an atomic work-admission protocol. Do not run long work on the handler stack. Asynchronous cancellation is a separate design problem; later M19 introduces task cancellation and `finally` semantics for coroutines.

### 4.2 Platform and supervisor contracts

On POSIX systems, `SIGINT` and `SIGTERM` can commonly be handled by Python; `SIGKILL` cannot. The tests use a child sending a signal to itself, not an unrelated process. Windows supports a restricted subset of Python signal interfaces and its process termination API differs; console control events and service shutdown notifications are not interchangeable with a Unix `kill` command. `Popen.terminate()` uses `SIGTERM` on POSIX but terminates via Windows process APIs on Windows; do not assume the Python handler runs in both environments. In subprocess results a negative return code on POSIX indicates signal termination; a shell may translate this to a positive convention such as 128 plus the signal number. A requested stop handled by our CLI instead returns 1 when incomplete. No Windows service integration is attempted here. A supervisor can choose to send a graceful signal and later forcibly terminate; a real deployment needs to validate its actual lifecycle and grace period. Never send termination signals to a PID from an unverified source.

### 4.3 Resource ownership and safe cleanup

| Resource | Owner and acquisition | Normal release | On abrupt exit |
|---|---|---|---|
| SQLite connection | `run_batch`, after configuration validation | `contextlib.closing` calls `.close()` | OS/SQLite recovery may release locks and recover; committed data must be read again. |
| Active transaction | `transaction` wrapper | Explicit SQL `COMMIT` or `ROLLBACK` | SQLite's transaction recovery mechanism, under its documented storage assumptions. |
| Staged report handle | `publish`, unique temporary file in private root | `with` closes the file | OS reclaims handle; staged pathname can remain. |
| Staged report pathname | `publish` until successful replacement | Remove the specific staged path on ordinary failure/stop | May remain; identify orphan during recovery; never delete database journal files. |
| Installed signal handlers | CLI process main thread | Restore prior handlers in a context manager | Process terminates; restoration unnecessary for the dead process. |
| Logical batch identity | Authoritative manifest stored in DB | Retained for safe restart | Retained if storage is healthy; do not expire blindly. |

Acquisition and release order matters: acquire, work, settle transaction, close DB, stage report, replace, then report completion. `with sqlite3.connect(...) as db` alone does not close the connection; SQLite connection context management concerns transaction behavior. Here `closing` handles connection lifetime, a separate context manager handles explicit SQL transactions. The code uses `autocommit=True` (Python 3.12+) with `BEGIN IMMEDIATE`, `COMMIT` and `ROLLBACK` SQL statements; do not substitute Python's `db.commit()` and `db.rollback()` in this mode. The context manager handles faults raised in its body and during commit; it does not convert a failed rollback into a claim of success. If `BEGIN` fails because the DB is busy, the body never runs.

## 5. Shutdown budgets and work admission

### 5.1 Choose the policy before writing the loop

A stop can arrive before initialization, at a boundary, during an effect, during commit, during report publication or after the final result. Define responses for each:

- At a boundary: stop admitting new business units.
- Inside an admitted transaction: finish if the observed budget permits, otherwise roll back before commit. If a stop is observed before the effect, roll back without inserting it.
- During commit: do not assume preemption. When the operation returns, reconcile and record whether the time target was exceeded. A committed receipt cannot be undone by merely rolling back a subsequent transaction.
- Before publication: if a stop has been observed, do not start or replace the report. A stop after replacement cannot unpublish a committed file. If a signal arrives between the final flag check and the effect, that effect may still occur; the protocol is cooperative, not a race-free cancellation barrier.
- On restart: the same logical batch can resume from a verified prefix; never reset the checkpoint on a stop.

A graceful shutdown is not always to finish the entire job. With thousands of remaining units that could take hours, choose a small independently recoverable transaction instead. There is no benefit to accepting more work after a stop simply because the remaining time budget looks large. A graceful stop also need not wait until the budget is exhausted: stop as soon as the safe boundary is reached.

### 5.2 Monotonic deadline and worked calculations

Use a monotonic clock for elapsed durations; wall-clock time can change due to clock correction. Wall-clock UTC is useful for logs, not for measuring a process-local drain budget. In our design `request()` sets only a flag and `observe()` begins the timer at the first application observation of that flag, not at the OS signal delivery time. This is intentional; the external supervisor's timer can begin earlier. Define:

```text
observed_stop_at = first monotonic reading when stop flag is observed
shutdown_deadline = observed_stop_at + budget_seconds
remaining = max(0, shutdown_deadline - monotonic_now)
expired when monotonic_now >= shutdown_deadline
```

Example: clock reads 100.0 at observation and budget is 2.0 s. The deadline is 102.0. After the effect, assume 100.6; after writing the checkpoint, 101.4. Remaining = 102.0 - 101.4 = 0.6 s. If commit returns at 101.8, the transaction finished before the target. A next boundary check at 101.9 sees the request and stops. If checkpoint validation instead reaches 102.0, remaining = 0 and rollback is chosen before commit. If commit began at 101.9 and returned at 102.4, the target was exceeded by 0.4 s; if commit succeeded the effect remains. Mark the budget miss separately from the business state. The code does not try to retroactively cancel a committed receipt.

A supervisor may give a 5 s grace period. Illustrative budgeting: allow up to 0.5 s for observation delay, reserve 1.0 s for closing resources and diagnostics, and aim for a 2.0 s drain. That leaves 1.5 s contingency, under these assumed durations. None is a measured worst-case bound; an OS stall, busy filesystem, native extension, or uncooperative library may consume more. Real deadlines must be chosen from measured latency distributions and an escalation policy. `sqlite3.connect(timeout=0.1)` limits waiting on certain DB locks; it is not a total transaction timeout. The lab still performs final reconciliation and closing after a stop, so it checks expiry after those steps instead of asserting that all cleanup always fits.

### 5.3 Admission, retry and shutdown interplay

```text
retry controller -> check stop + remaining allowance -> attempt
                                                    -> safe boundary
                                              no new retry after stop
```

Lesson 18.09 bounds retries by attempts, elapsed time and safe replay. Add the stop check before retrying; never start another attempt simply to satisfy a retry count. Release resources between attempts, propagate cancellation or interrupt, and reconcile uncertain effects before resuming. If the retry layer waits for a server hint longer than the shutdown budget, do not sleep through it; durable deferral may be appropriate in a larger system. In this lab there are no automatic retries or real sleeps. A failed DB operation reports failure; the operator decides when to rerun after reconciliation. Do not spin in a loop on a lock, permanent error or corrupt checkpoint.

## 6. Persistent progress and partial failure recovery

### 6.1 Why a checkpoint must match the effect

A checkpoint is often described as 'the last processed item'. Be precise about whether it refers to the last completed index or the next item to process. Our checkpoint is `next_index`, starting at 0. After committing the item with index 0, set it to 1 in the same transaction. The invariant for rows `r[0:n]` is that the table `effects` contains exactly `(index, quantity)` for each index less than `n`, in ascending order, with no additional effects. `0 <= n <= len(rows)` must hold. A separate singleton manifest contains version, job identity and ordered input values. Changing the order or quantity changes the logical intent; reject a different manifest rather than resuming an unrelated job. In a real system the manifest may be an immutable versioned reference plus a digest; the small lab stores the actual bounded canonical JSON to make the comparison transparent.

Two wrong designs:

| Implementation | Crash window | Consequence on restart |
|---|---|---|
| Insert receipt and commit; then update checkpoint separately | Crash after receipt before checkpoint | Checkpoint lags; naive replay duplicates effect. |
| Advance checkpoint and commit; then insert receipt separately | Crash after checkpoint before receipt | Checkpoint leads; naive replay skips missing effect. |

The local solution is one transaction for both changes, with a unique sequence primary key. The checkpoint is not a magic guarantee: on startup we also compare the exact prefix, including values, and reject contradictions. A uniqueness constraint prevents two rows with the same sequence, but cannot prove a receipt's quantity is correct. We test both. In this simple job the authoritative store also provides the information needed to reconstruct the report. The file is not used to decide which receipts to process.

### 6.2 Worked state trace

Input `(4, 7, 2)` has 3 units. These are the independent expected states:

| Event | Persistent `next_index` | Persisted receipts `(seq, quantity)` | Total | Report action |
|---|---:|---|---:|---|
| Initial | 0 | `[]` | 0 | None |
| Commit 0 | 1 | `[(0,4)]` | 4 | None |
| Insert 1, fail before commit | 1 | `[(0,4)]` | 4 | None |
| Restart, commit 1 | 2 | `[(0,4),(1,7)]` | 11 | None |
| Commit 2 | 3 | `[(0,4),(1,7),(2,2)]` | 13 | Not yet published |
| Publish report | 3 | Same three rows | 13 | `{"count":3,"total":13}` |
| Repeat completed job | 3 | Same three rows | 13 | Regenerate deterministic report |

The sum 4 + 7 + 2 = 13 is calculated before running the tests; the oracle is not copied from the production loop. The restart processes only indices from `n` onward. Commit plus file replacement are two distinct operations; there is a window where the DB is complete but the file is old/missing. A restart can close that window by reconstructing the derived file without redoing the receipts. This is not atomic multi-resource commit. A consumer needing a current report must check completion/version through an appropriate external contract, not merely file existence. A real publisher might use generation identifiers or a manifest pointer to coordinate readers; that is outside this lab.

### 6.3 Failure classification and recovery decision table

| Observed failure | What may be persisted? | Safe next action |
|---|---|---|
| Invalid manifest before opening DB | No new lab resources | Correct input; no replay needed. |
| Transaction exception before commit | Earlier prefix only if rollback succeeded | Verify prefix; resume uncommitted unit. |
| Commit error or lost acknowledgment | Outcome possibly ambiguous | Reopen/reconcile; do not rely on local variable or error text. |
| Stop observed at boundary | Verified prefix | Resume same manifest with a fresh stop controller. |
| Failure after successful commit | Longer prefix | Do not repeat already committed unit. |
| Crash during temporary report write | Old report or none; staged path may remain | Inspect authoritative DB; regenerate; clean only known inactive staging artifacts. |
| Error after `os.replace` | Report may already be current | Compare report content and DB; regenerate if safe. |
| Checkpoint/effect mismatch | State violates contract | Quarantine; investigate/restore approved backup; do not auto-reset. |
| Disk I/O or DB integrity failure | Unknown | Stop; obtain authorized recovery review; preserve original files. |

SQLite uses journaling and transactions to support atomic updates and recovery subject to storage and filesystem assumptions. Do not manually remove SQLite's journal, WAL or shared-memory files to 'fix' a failed transaction. Opening the DB through SQLite can perform recovery. A successful local process-kill test is not evidence of power-loss tolerance on every filesystem or hardware stack. Retain backups and test restoration separately.

### 6.4 Cost and bounded resources

For N input receipts (1–100 here), there are at most N business transactions in a first successful run, plus small initialization and reconciliation transactions. Each committed row is stored once. Manifest serialization, prefix comparison and final aggregation take linear work and space in the input length for this bounded example (integer values are small; DB index operations and storage synchronization costs are additional). Restart reads the existing prefix and processes the suffix, not all receipts; worst-case recovery can still inspect O(N) rows. Each transaction performs fixed statements, though SQLite internal index and I/O costs are not constant across database sizes. The manifest and report are small; the lab caps the rows rather than streaming them. A huge production job should choose bounded chunks, versioned external manifests, and a different verification strategy. Large transactions amortize commit cost but increase rollback work, lock duration and drain latency. Small transactions reduce the amount in flight but increase commit overhead. Measure before choosing a chunk size; do not fabricate latency numbers.

## 7. Guided coding lab — recoverable receipt batch and report

### 7.1 Lab contract and setup

**Goal:** build a local synchronous job with explicit progress, safe stop and restart. Difficulty: intermediate. Use Python 3.13 and pytest in your existing approved isolated environment. No network access, credentials, production database, system-wide changes, or real business records. Create a fresh scratch directory that you alone control, never point the program at your existing project data or a shared writable path. The directory must exist; no hostile symlinks or concurrent application owners are permitted. Use a new directory for each independent input manifest. The CLI intentionally uses a fixed synthetic batch; the Python function accepts a validated tuple of quantities. Fault hooks are internal trusted testing interfaces, not a user-facing CLI option. Never accept arbitrary hook code from outside.

Suggested local exercise layout (not additional official curriculum files):

```text
shutdown-lab/
  shutdown_job.py
  test_shutdown_job.py
  workspace/          # newly created, private; data generated locally
```

Record `python --version`, `python -c "import sqlite3; print(sqlite3.sqlite_version)"`, and `python -m pytest --version`. If pytest is missing, use the approved isolated environment and vetted dependency lock from M08; don't install an unknown package merely to run the lab. `python -m pytest` uses the active interpreter. Commands below assume the current directory is the lab. Create `workspace` with your shell's directory creation command and confirm it is empty before first use. Keep it out of source control. No package installation is necessary for the application itself.

| Contract ID | Requirement |
|---|---|
| C1 | A tuple of 1–100 integers in 1–100; no booleans; invalid input fails before DB open. |
| C2 | One exact manifest per workspace, `next_index` and exact prefix match; mismatch refuses progress. |
| C3 | Each effect and its next checkpoint commit atomically; no duplicate sequence. |
| C4 | Stop flag prevents admission when observed; finish or roll back admitted work per cooperative budget. |
| C5 | Closing and ordinary cleanup occur; DB is closed before report staging; interrupted staged file is not published. |
| C6 | Report is derived only after verified complete prefix, writes complete content, flushes/fsyncs and replaces in the same directory. No parent-directory fsync in this specimen; no claim of crash-durable file publication. |
| C7 | A stopped run or operational failure exits 1; invalid configuration exits 2; complete report with no observed budget miss exits 0. |
| C8 | Repeated runs with the same manifest produce the exact persistent receipts and report content; changed intent is refused. |

**Outputs:** normal stdout is one JSON summary, e.g. `{"budget_exceeded": false, "committed": 3, "outcome": "complete", "published": true}`. Stopped runs can also output a summary, with `published` referring to this invocation, not the existence of an earlier report. Errors caught at the CLI boundary emit fixed diagnostics on stderr, not raw DB exceptions or input. Unexpected defects outside the specified catches may propagate; don't enable raw tracebacks in sensitive environments. The file is `report.json`, expected `{"count": 3, "total": 13}` plus newline. Success refers to the application-level contract and observed budget checks, not a guarantee of power-loss durability or timely interpreter exit after output. A failed stdout write can occur after effects and publication; reconcile rather than rerun blindly.

### 7.2 Complete implementation: `shutdown_job.py`

Copy this complete code block into that file. Read the comments, predict what each fault stage does, then execute. The context managers and stop controller are kept small so you can trace them line by line.

```python
"""Single-owner local recovery lab. No external services."""
from __future__ import annotations

import argparse
from collections.abc import Callable, Iterator
from contextlib import closing, contextmanager
from dataclasses import asdict, dataclass
import json
import math
import os
from pathlib import Path
import signal
import sqlite3
import sys
import tempfile
import time

Hook = Callable[[str], None]
Clock = Callable[[], float]
DEFAULT_ROWS = (4, 7, 2)
MAX_ROWS = 100


class StateError(Exception):
    """Stored data disagrees with the expected job contract."""


class StopBeforeCommit(Exception):
    """The current transaction must be rolled back."""


def no_hook(stage: str) -> None:
    pass


class StopController:
    def __init__(self, budget_s: float = 2.0, clock: Clock = time.monotonic):
        if (type(budget_s) not in (int, float)
                or not 0 <= budget_s <= 30 or not math.isfinite(budget_s)):
            raise ValueError("invalid shutdown budget")
        self.budget_s = budget_s
        self.clock = clock
        self.requested = False
        self.deadline: float | None = None

    def request(self) -> None:
        # The signal handler calls only this flag-setting operation.
        self.requested = True

    def observe(self) -> bool:
        if self.requested and self.deadline is None:
            self.deadline = self.clock() + self.budget_s
        return self.requested

    def expired(self) -> bool:
        self.observe()
        return self.deadline is not None and self.clock() >= self.deadline


@contextmanager
def signal_handlers(stop: StopController) -> Iterator[None]:
    """Install in the main thread; restore on ordinary unwinding."""
    previous = {}

    def handler(signum, frame):
        stop.request()

    try:
        for sig in (signal.SIGINT, signal.SIGTERM):
            old = signal.getsignal(sig)
            # A non-Python handler may not be restorable through signal.signal.
            if old is None:
                raise RuntimeError("unsupported previous signal handler")
            signal.signal(sig, handler)
            previous[sig] = old
        yield
    finally:
        for sig, old in reversed(list(previous.items())):
            signal.signal(sig, old)


@contextmanager
def transaction(db: sqlite3.Connection) -> Iterator[None]:
    # autocommit=True: use SQL transaction commands, not db.commit().
    db.execute("BEGIN IMMEDIATE")
    try:
        yield
        db.execute("COMMIT")
    except BaseException:
        # Includes KeyboardInterrupt. Rollback failure is itself serious;
        # Python preserves the preceding exception as context.
        if db.in_transaction:
            db.execute("ROLLBACK")
        raise


def manifest_for(rows: tuple[int, ...]) -> str:
    if type(rows) is not tuple or not 1 <= len(rows) <= MAX_ROWS:
        raise ValueError("invalid batch size or type")
    if any(type(n) is not int or not 1 <= n <= 100 for n in rows):
        raise ValueError("invalid receipt quantity")
    return json.dumps({"version": 1, "job": "receipt-batch", "rows": rows},
                      separators=(",", ":"))


def initialize(db: sqlite3.Connection, manifest: str) -> None:
    with transaction(db):
        db.execute("CREATE TABLE IF NOT EXISTS batch ("
                   "singleton INTEGER PRIMARY KEY CHECK(singleton=1), "
                   "manifest TEXT NOT NULL, next_index INTEGER NOT NULL "
                   "CHECK(next_index >= 0))")
        db.execute("CREATE TABLE IF NOT EXISTS effects ("
                   "seq INTEGER PRIMARY KEY CHECK(seq >= 0), "
                   "quantity INTEGER NOT NULL CHECK(quantity BETWEEN 1 AND 100))")
        db.execute("INSERT INTO batch VALUES (1, ?, 0) "
                   "ON CONFLICT(singleton) DO NOTHING", (manifest,))


def reconcile(db: sqlite3.Connection, manifest: str, rows: tuple[int, ...]) -> int:
    # One coherent snapshot. This lab has a single exclusive application owner.
    with transaction(db):
        saved = db.execute("SELECT manifest, next_index FROM batch "
                           "WHERE singleton=1").fetchone()
        if saved is None or saved[0] != manifest:
            raise StateError("manifest mismatch")
        n = saved[1]
        if type(n) is not int or not 0 <= n <= len(rows):
            raise StateError("invalid checkpoint")
        effects = db.execute("SELECT seq, quantity FROM effects ORDER BY seq "
                             "LIMIT ?", (MAX_ROWS + 1,)).fetchall()
        if effects != list(enumerate(rows[:n])):
            raise StateError("checkpoint/effect mismatch")
    return n


def commit_one(db: sqlite3.Connection, n: int, quantity: int,
               stop: StopController, hook: Hook) -> None:
    with transaction(db):
        if stop.observe():
            raise StopBeforeCommit  # no new work if already observed
        db.execute("INSERT INTO effects VALUES (?, ?)", (n, quantity))
        hook("after_effect")
        stop.observe()  # start the budget here if a request arrived
        changed = db.execute("UPDATE batch SET next_index=? "
                             "WHERE singleton=1 AND next_index=?", (n + 1, n))
        if changed.rowcount != 1:
            raise StateError("stale checkpoint")
        hook("after_checkpoint")
        if stop.expired():
            raise StopBeforeCommit  # rollback both writes
        # With time left, finish the unit; COMMIT itself is not preemptible.


def publish(root: Path, rows: tuple[int, ...], stop: StopController,
            hook: Hook) -> bool:
    """Derived report only; a stop before replacement keeps the old file."""
    data = (json.dumps({"count": len(rows), "total": sum(rows)},
                       sort_keys=True) + "\n").encode("utf-8")
    if stop.observe():
        return False
    staged: Path | None = None
    try:
        with tempfile.NamedTemporaryFile(mode="wb", dir=root,
                                         prefix=".report-", suffix=".tmp",
                                         delete=False) as stream:
            staged = Path(stream.name)
            if stream.write(data) != len(data):
                raise OSError("short write")
            stream.flush()
            os.fsync(stream.fileno())
        hook("before_replace")
        if stop.observe():
            return False
        os.replace(staged, root / "report.json")
        staged = None
        hook("after_replace")
        return True
    finally:
        if staged is not None:
            staged.unlink(missing_ok=True)


@dataclass(frozen=True)
class RunResult:
    outcome: str
    committed: int
    published: bool
    budget_exceeded: bool

    @property
    def exit_code(self) -> int:
        return 0 if self.outcome == "complete" and not self.budget_exceeded else 1


def run_batch(root: Path, rows: tuple[int, ...], stop: StopController,
              hook: Hook = no_hook) -> RunResult:
    manifest = manifest_for(rows)  # validate before opening resources
    if not root.is_dir():
        raise ValueError("private workspace required")
    # Directory must be exclusively controlled by the learner. No hostile paths.
    with closing(sqlite3.connect(root / "job.sqlite3", timeout=0.1,
                                 autocommit=True)) as db:
        initialize(db, manifest)
        n = reconcile(db, manifest, rows)
        while n < len(rows) and not stop.observe():
            try:
                commit_one(db, n, rows[n], stop, hook)
            except StopBeforeCommit:
                break
            n += 1  # update only after successful commit
            hook("after_commit")
        # Confirm persisted prefix before declaring a terminal outcome.
        n = reconcile(db, manifest, rows)
    # The database connection is closed before derived publication.
    published = n == len(rows) and publish(root, rows, stop, hook)
    return RunResult("complete" if published else "stopped", n, published,
                     stop.expired())


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(description="Local synthetic receipt batch")
    parser.add_argument("workspace", type=Path)
    args = parser.parse_args(argv)
    stop = StopController()
    try:
        with signal_handlers(stop):
            result = run_batch(args.workspace, DEFAULT_ROWS, stop)
            print(json.dumps(asdict(result), sort_keys=True), flush=True)
            return result.exit_code
    except KeyboardInterrupt:
        print("interrupted; reconcile persistent state", file=sys.stderr)
        return 1
    except ValueError:
        print("invalid configuration", file=sys.stderr)
        return 2
    except (StateError, sqlite3.Error, OSError, RuntimeError):
        print("operational failure; reconcile persistent state", file=sys.stderr)
        return 1


if __name__ == "__main__":
    raise SystemExit(main())

```

### 7.3 Walkthrough: trace the runtime, not just the output

1. The CLI parses a directory path, installs temporary process-wide handlers and calls `run_batch`. The `StopController` starts with a false flag and no deadline. No handler is installed at import time. The handlers are restored when the `with` exits normally or through Python unwinding.
2. `manifest_for` enforces an exact tuple and integer contract. In Python `bool` subclasses `int`; the exact-type check rejects it intentionally. A zero, out-of-range or noninteger receipt is not valid. JSON stores order and identity; it is not used as executable configuration.
3. `closing` ensures the DB resource is owned by `run_batch`. `initialize` creates the schema and only inserts the manifest if a batch row is absent. It never resets an existing checkpoint on restart. `BEGIN IMMEDIATE` requests a write transaction; if the DB is busy, it may fail rather than waiting indefinitely. No unit is admitted before the manifest and prefix have been reconciled. Initialization/reconciliation are still allowed even if a stop has already been requested, so that the function can report the actual committed count. This is a small local setup/inspection policy, not permission to continue business work.
4. `reconcile` reads the checkpoint and ordered effects within one transaction and compares them with the intended prefix. A corrupted, missing, extra or changed effect rejects the job instead of guessing how to correct it. This is logical consistency verification, not a comprehensive DB integrity check or protection from a malicious administrator.
5. The outer `while` checks both remaining units and the stop flag. `commit_one` rechecks the flag after beginning its transaction. The extra check matters because waiting for the transaction can create a gap between admission decisions. There is still a small race between checking and executing; a signal arriving there is treated as an in-flight request and handled at subsequent safe points.
6. The effect is inserted with a bound SQL parameter tuple; the checkpoint update is guarded by its expected old value. A `rowcount` other than one indicates stale or inconsistent state. In this single-owner design it is a reason to stop, not a reason to retry automatically. Both writes are enclosed in one transaction. The `after_effect` and `after_checkpoint` hooks permit tests to inject a fault between changes and immediately before commit.
7. If `stop.expired()` is true before commit, the private control-flow exception triggers rollback of both writes. If it is false, the transaction context exits and issues `COMMIT`. The caller increments `n` only after that returns, and then calls the `after_commit` hook outside the transaction. A fault in that hook cannot roll back the completed unit. A later restart must trust persisted state rather than the local variable that was lost.
8. Reconcile again, then close the DB before publication. If the committed prefix is incomplete, short-circuit evaluation skips the publisher. If the prefix is complete but a stop is observed, `publish` returns false. Otherwise it stages complete encoded bytes in a random-named file, flushes and synchronizes its contents and closes the file before replacing `report.json`. `staged = None` transfers ownership of the new name to the published result. The `finally` removes the specific temporary path on ordinary failure. If unlink fails, propagate the cleanup failure and preserve exception context rather than reporting success.
9. `RunResult` separates committed count, publication and observed budget miss. The frozen dataclass prevents ordinary field reassignment. This is not a business-state store; the object exists only in memory. If the result was never printed, query the DB and report instead of inferring that no effect occurred. A signal delivered after all boundary checks, during stdout or during final interpreter shutdown, may not be included in the result. The cooperative budget is not a supervisor deadline or total process-lifetime measurement.

### 7.4 Execute the normal and recovery paths

From your lab directory, after creating the empty private workspace:

```sh
python shutdown_job.py workspace
python shutdown_job.py workspace
```

Expected stdout for each invocation:

```json
{"budget_exceeded": false, "committed": 3, "outcome": "complete", "published": true}
```

Expected `workspace/report.json`:

```json
{"count": 3, "total": 13}
```

Capture the exit status immediately after each invocation: `echo $?` (Bash), `$LASTEXITCODE` (PowerShell), or `echo %ERRORLEVEL%` (cmd.exe). Expected status is 0. The repeated run verifies the prefix and publishes the same derived contents; it should not execute a fourth receipt. Do not use an always-successful shell fallback or a command that hides the original exit status. Inspect SQLite state using the tests below; do not edit the authoritative DB to simulate normal restart. For deterministic stop, crash and resume demonstrations use the isolated test cases instead of trying to press Ctrl+C at the right microsecond. Do not signal the test runner or your terminal session. Use `tmp_path` and only child processes created by the test itself. On an OS without the relevant signals, skip the POSIX-specific tests and record the limitation.

## 8. Automated tests and independent verification

### 8.1 Design tests from requirements

Define the expected rows and file bytes before looking at the implementation. Test the stored state through a separately opened DB connection, not just `RunResult`. A green test that only checks return status would miss a prematurely advanced checkpoint. We check both state and externally visible behavior. Use real SQLite, temporary paths and child processes for integration; use an injected clock and hook only to control timing and failure boundaries. Do not mock away the `INSERT`, `UPDATE` or `COMMIT` under test. The `monkeypatch` cases replace an external failure boundary to simulate specific faults; they complement, not substitute for, the successful real publication.

| Risk | Independent oracle | Method |
|---|---|---|
| Stop flag ignored | Exactly one committed unit, not three; old report unchanged | Inject stop at three distinct boundaries. |
| Budget expiry ignored | No new effect, checkpoint remains 0 at expired boundary | Fake monotonic clock (1.99, 2.00, 2.01 s). |
| Checkpoint advanced early | Prefix and checkpoint disagree | Raise before commit; inspect separate connection. |
| Committed unit repeated | Row identities and quantities differ or hook invoked | Resume from durable state. |
| Failure after report publication | New file can exist despite failure | Inject post-replace exception, reconcile. |
| Cleanup bypass | Named staging file may remain | Abrupt child exit before replacement; verify old report and orphan. |
| Forced process death | Process status differs from handled signal; no presumed callback | Child sends itself signal; read DB in parent. |
| False success or secret leakage | Nonzero status, fixed diagnostic, no raw input | Subprocess on conflicting manifest. |

### 8.2 Complete test file: `test_shutdown_job.py`

The following tests operate only on synthetic fixtures in pytest temporary directories. The abrupt-exit and signal demonstrations target only the child running the fixed test code. They do not require root, network access or any system configuration changes. The parent uses bounded subprocess waits and captures small outputs. Do not replace the child's PID with an arbitrary one or execute these on production data.

```python
from contextlib import closing
import json
import os
from pathlib import Path
import signal
import sqlite3
import subprocess
import sys

import pytest
import shutdown_job as job

ROWS = (4, 7, 2)
SCRIPT = Path(job.__file__).resolve()


class FakeClock:
    now = 0.0

    def __call__(self):
        return self.now


def state(root):
    with closing(sqlite3.connect(root / "job.sqlite3")) as db:
        n = db.execute("SELECT next_index FROM batch").fetchone()[0]
        effects = db.execute("SELECT seq, quantity FROM effects ORDER BY seq").fetchall()
    return n, effects


def assert_prefix(root, n):
    assert state(root) == (n, list(enumerate(ROWS[:n])))


def report(root):
    return root / "report.json"


def cli(root, optimized=False):
    args = [sys.executable] + (["-O"] if optimized else [])
    return subprocess.run(args + [str(SCRIPT), str(root)], capture_output=True,
                          text=True, timeout=10, check=False)


@pytest.mark.parametrize("budget", [-1, 31, True, float("nan"), float("inf"), "2"])
def test_invalid_budget(budget):
    with pytest.raises(ValueError):
        job.StopController(budget)


@pytest.mark.parametrize("rows", [(), (True,), (0,), (101,), (1.5,), [1], (1,) * 101])
def test_invalid_manifest_before_open(tmp_path, rows):
    with pytest.raises(ValueError):
        job.run_batch(tmp_path, rows, job.StopController())
    assert list(tmp_path.iterdir()) == []


def test_normal_and_repeated_run(tmp_path):
    for _ in range(2):
        got = job.run_batch(tmp_path, ROWS, job.StopController())
        assert got == job.RunResult("complete", 3, True, False)
        assert got.exit_code == 0
        assert_prefix(tmp_path, 3)
        assert json.loads(report(tmp_path).read_text()) == {"count": 3, "total": 13}


def test_preexisting_stop(tmp_path):
    stop = job.StopController()
    stop.request()
    result = job.run_batch(tmp_path, ROWS, stop)
    assert result == job.RunResult("stopped", 0, False, False)
    assert result.exit_code == 1
    assert_prefix(tmp_path, 0)
    assert not report(tmp_path).exists()


@pytest.mark.parametrize("stage", ["after_effect", "after_checkpoint", "after_commit"])
def test_graceful_stop_and_resume(tmp_path, stage):
    stop = job.StopController(clock=FakeClock())
    report(tmp_path).write_bytes(b"old complete report\n")

    def hook(current):
        if current == stage:
            stop.request()

    result = job.run_batch(tmp_path, ROWS, stop, hook)
    assert result == job.RunResult("stopped", 1, False, False)
    assert_prefix(tmp_path, 1)
    assert report(tmp_path).read_bytes() == b"old complete report\n"
    assert job.run_batch(tmp_path, ROWS, job.StopController()).exit_code == 0
    assert_prefix(tmp_path, 3)
    assert json.loads(report(tmp_path).read_text()) == {"count": 3, "total": 13}


def test_zero_budget_rolls_back_inflight(tmp_path):
    stop = job.StopController(0, FakeClock())
    result = job.run_batch(tmp_path, ROWS, stop,
                           lambda stage: stop.request() if stage == "after_effect" else None)
    assert result == job.RunResult("stopped", 0, False, True)
    assert_prefix(tmp_path, 0)


@pytest.mark.parametrize("elapsed,expected", [(1.99, 1), (2.0, 0), (2.01, 0)])
def test_drain_budget_boundary(tmp_path, elapsed, expected):
    clock = FakeClock()
    stop = job.StopController(2, clock)

    def hook(stage):
        if stage == "after_effect":
            stop.request()
        if stage == "after_checkpoint":
            clock.now = elapsed

    result = job.run_batch(tmp_path, ROWS, stop, hook)
    assert result.committed == expected
    assert result.budget_exceeded is (elapsed >= 2)
    assert_prefix(tmp_path, expected)


def test_repeated_stop_does_not_extend_deadline():
    clock = FakeClock()
    stop = job.StopController(2, clock)
    stop.request()
    assert stop.observe() and stop.deadline == 2
    clock.now = 1
    stop.request()
    assert not stop.expired() and stop.deadline == 2
    clock.now = 2
    assert stop.expired()


def test_late_observation_not_signal_delivery_time():
    clock = FakeClock()
    stop = job.StopController(2, clock)
    stop.request()
    clock.now = 5
    assert stop.observe() and stop.deadline == 7


@pytest.mark.parametrize("stage,committed", [("after_effect", 0), ("after_checkpoint", 0), ("after_commit", 1)])
@pytest.mark.parametrize("error", [OSError, KeyboardInterrupt])
def test_fault_and_restart(tmp_path, stage, committed, error):
    def hook(current):
        if stage == current:
            raise error("synthetic fault")

    with pytest.raises(error):
        job.run_batch(tmp_path, ROWS, job.StopController(), hook)
    assert_prefix(tmp_path, committed)
    assert not report(tmp_path).exists()
    assert job.run_batch(tmp_path, ROWS, job.StopController()).exit_code == 0
    assert_prefix(tmp_path, 3)


def test_postcommit_budget_miss_is_not_rollback(tmp_path):
    clock = FakeClock()
    stop = job.StopController(1, clock)

    def hook(stage):
        if stage == "after_effect":
            stop.request()
        if stage == "after_commit":
            clock.now = 2

    result = job.run_batch(tmp_path, ROWS, stop, hook)
    assert result == job.RunResult("stopped", 1, False, True)
    assert_prefix(tmp_path, 1)


def test_changed_manifest_rejected(tmp_path):
    job.run_batch(tmp_path, ROWS, job.StopController())
    with pytest.raises(job.StateError, match="manifest mismatch"):
        job.run_batch(tmp_path, (4, 7, 3), job.StopController())
    assert_prefix(tmp_path, 3)
    assert json.loads(report(tmp_path).read_text())["total"] == 13


@pytest.mark.parametrize("sql", ["DELETE FROM effects WHERE seq=1",
                                  "UPDATE effects SET quantity=9 WHERE seq=1",
                                  "UPDATE batch SET next_index=99",
                                  "UPDATE batch SET next_index=1"])
def test_inconsistent_state_refused(tmp_path, sql):
    job.run_batch(tmp_path, ROWS, job.StopController())
    with closing(sqlite3.connect(tmp_path / "job.sqlite3", autocommit=True)) as db:
        db.execute(sql)  # fixed local corruption fixtures, not user-supplied SQL
    before = state(tmp_path)
    old_report = report(tmp_path).read_bytes()
    with pytest.raises(job.StateError):
        job.run_batch(tmp_path, ROWS, job.StopController())
    assert state(tmp_path) == before
    assert report(tmp_path).read_bytes() == old_report


def test_stop_before_publication(tmp_path):
    stop = job.StopController(clock=FakeClock())
    report(tmp_path).write_bytes(b"old")
    result = job.run_batch(tmp_path, ROWS, stop,
                           lambda stage: stop.request() if stage == "before_replace" else None)
    assert result == job.RunResult("stopped", 3, False, False)
    assert_prefix(tmp_path, 3)
    assert report(tmp_path).read_bytes() == b"old"
    assert not list(tmp_path.glob(".report-*.tmp"))
    assert job.run_batch(tmp_path, ROWS, job.StopController()).exit_code == 0
    assert json.loads(report(tmp_path).read_text())["total"] == 13


@pytest.mark.parametrize("stage,published", [("before_replace", False), ("after_replace", True)])
def test_publication_failure_recovery(tmp_path, stage, published):
    report(tmp_path).write_bytes(b"old")

    def hook(current):
        if stage == current:
            raise OSError("synthetic")

    with pytest.raises(OSError):
        job.run_batch(tmp_path, ROWS, job.StopController(), hook)
    assert_prefix(tmp_path, 3)
    assert (report(tmp_path).read_bytes() != b"old") is published
    assert not list(tmp_path.glob(".report-*.tmp"))
    assert job.run_batch(tmp_path, ROWS, job.StopController()).exit_code == 0
    assert_prefix(tmp_path, 3)
    assert json.loads(report(tmp_path).read_text())["total"] == 13


def test_replace_error_retains_old_report(tmp_path, monkeypatch):
    report(tmp_path).write_bytes(b"old")

    def fail_replace(*args):
        raise OSError("synthetic replacement failure")

    monkeypatch.setattr(job.os, "replace", fail_replace)
    with pytest.raises(OSError):
        job.run_batch(tmp_path, ROWS, job.StopController())
    assert_prefix(tmp_path, 3)
    assert report(tmp_path).read_bytes() == b"old"
    assert not list(tmp_path.glob(".report-*.tmp"))


def test_stop_after_replace_does_not_undo_publication(tmp_path):
    stop = job.StopController(clock=FakeClock())
    result = job.run_batch(tmp_path, ROWS, stop,
                           lambda stage: stop.request() if stage == "after_replace" else None)
    assert result == job.RunResult("complete", 3, True, False)
    assert_prefix(tmp_path, 3)


def test_connection_closed_before_publication(tmp_path, monkeypatch):
    connect = sqlite3.connect
    opened = []

    def track(*args, **kwargs):
        db = connect(*args, **kwargs)
        opened.append(db)
        return db

    monkeypatch.setattr(job.sqlite3, "connect", track)

    def hook(stage):
        if stage == "before_replace":
            assert len(opened) == 1
            with pytest.raises(sqlite3.ProgrammingError):
                opened[0].execute("SELECT 1")

    assert job.run_batch(tmp_path, ROWS, job.StopController(), hook).exit_code == 0


@pytest.mark.parametrize("optimized", [False, True])
def test_cli_contract(tmp_path, optimized):
    completed = cli(tmp_path, optimized)
    assert completed.returncode == 0 and completed.stderr == ""
    assert json.loads(completed.stdout) == {"outcome": "complete", "committed": 3,
                                           "published": True, "budget_exceeded": False}
    invalid = cli(tmp_path / "missing", optimized)
    assert invalid.returncode == 2 and invalid.stdout == ""
    assert "invalid configuration" in invalid.stderr
    assert not (tmp_path / "missing").exists()


def test_cli_error_sanitized(tmp_path):
    job.run_batch(tmp_path, (9,), job.StopController())
    completed = cli(tmp_path)
    assert completed.returncode == 1 and completed.stdout == ""
    assert completed.stderr == "operational failure; reconcile persistent state\n"


def child(root, program, *args):
    # Fixed local program strings; no shell, bounded parent wait.
    return subprocess.run([sys.executable, "-c", program, str(root), *args],
                          cwd=SCRIPT.parent, capture_output=True, text=True,
                          timeout=10, check=False)


@pytest.mark.skipif(os.name != "posix", reason="POSIX signal behavior")
@pytest.mark.parametrize("sig", ["SIGINT", "SIGTERM"])
def test_real_signal_in_child(tmp_path, sig):
    result = child(tmp_path, '''
import json, signal, sys
from dataclasses import asdict
from pathlib import Path
import shutdown_job as j
s = j.StopController()
def hook(stage):
    if stage == "after_effect":
        signal.raise_signal(getattr(signal, sys.argv[2]))
with j.signal_handlers(s):
    r = j.run_batch(Path(sys.argv[1]), j.DEFAULT_ROWS, s, hook)
print(json.dumps(asdict(r)))
raise SystemExit(r.exit_code)
''', sig)
    assert result.returncode == 1 and result.stderr == ""
    assert json.loads(result.stdout)["committed"] == 1
    assert_prefix(tmp_path, 1)
    assert cli(tmp_path).returncode == 0
    assert_prefix(tmp_path, 3)


def test_handlers_restored_on_exception():
    old = [signal.getsignal(s) for s in (signal.SIGINT, signal.SIGTERM)]
    with pytest.raises(RuntimeError):
        with job.signal_handlers(job.StopController()):
            raise RuntimeError("synthetic")
    assert [signal.getsignal(s) for s in (signal.SIGINT, signal.SIGTERM)] == old


@pytest.mark.parametrize("stage,n", [("after_effect", 0), ("after_checkpoint", 0),
                                      ("after_commit", 1), ("before_replace", 3)])
def test_abrupt_exit_and_restart(tmp_path, stage, n):
    report(tmp_path).write_bytes(b"old")
    result = child(tmp_path, '''
import os, sys
from pathlib import Path
import shutdown_job as j
def hook(stage):
    if stage == sys.argv[2]:
        os._exit(77)
j.run_batch(Path(sys.argv[1]), j.DEFAULT_ROWS, j.StopController(), hook)
''', stage)
    assert result.returncode == 77
    assert_prefix(tmp_path, n)
    assert report(tmp_path).read_bytes() == b"old"
    orphans = list(tmp_path.glob(".report-*.tmp"))
    assert len(orphans) == (1 if stage == "before_replace" else 0)
    assert cli(tmp_path).returncode == 0
    assert_prefix(tmp_path, 3)
    assert json.loads(report(tmp_path).read_text())["total"] == 13
    for orphan in orphans:  # identified before recovery in this private lab
        orphan.unlink()


@pytest.mark.skipif(os.name != "posix", reason="POSIX SIGKILL")
def test_sigkill_child_before_commit(tmp_path):
    result = child(tmp_path, '''
import os, signal, sys
from pathlib import Path
import shutdown_job as j
def hook(stage):
    if stage == "after_effect":
        os.kill(os.getpid(), signal.SIGKILL)
s = j.StopController()
with j.signal_handlers(s):
    j.run_batch(Path(sys.argv[1]), j.DEFAULT_ROWS, s, hook)
''')
    assert result.returncode == -signal.SIGKILL
    assert_prefix(tmp_path, 0)
    assert cli(tmp_path).returncode == 0
    assert_prefix(tmp_path, 3)


def test_stop_after_last_commit_requires_publication(tmp_path):
    stop = job.StopController(clock=FakeClock())
    commits = 0

    def hook(stage):
        nonlocal commits
        if stage == "after_commit":
            commits += 1
            if commits == 3:
                stop.request()

    assert job.run_batch(tmp_path, ROWS, stop, hook) == job.RunResult("stopped", 3, False, False)
    assert_prefix(tmp_path, 3)
    assert not report(tmp_path).exists()

    def no_new_effect(stage):
        if stage == "after_effect":
            pytest.fail("recovery repeated a committed effect")

    assert job.run_batch(tmp_path, ROWS, job.StopController(), no_new_effect).exit_code == 0
    assert_prefix(tmp_path, 3)


def test_busy_database_no_new_effect(tmp_path):
    stop = job.StopController()
    stop.request()
    job.run_batch(tmp_path, ROWS, stop)
    with closing(sqlite3.connect(tmp_path / "job.sqlite3", autocommit=True)) as owner:
        owner.execute("BEGIN IMMEDIATE")
        try:
            with pytest.raises(sqlite3.OperationalError):
                job.run_batch(tmp_path, ROWS, job.StopController())
        finally:
            owner.execute("ROLLBACK")
    assert_prefix(tmp_path, 0)
    assert job.run_batch(tmp_path, ROWS, job.StopController()).exit_code == 0
    assert_prefix(tmp_path, 3)

```

### 8.3 Execute, inspect and record

```sh
python -m py_compile shutdown_job.py test_shutdown_job.py
python -m pytest --collect-only -q
python -m pytest -q
python -m pytest -q -k graceful_stop_and_resume
python -m pytest -q -k drain_budget_boundary
python -m pytest -q -k abrupt_exit_and_restart
```

Expected collection: 55 test cases including parametrized cases. On a compatible local POSIX environment all should pass. Explicit POSIX cases may be skipped on other systems; record the actual count and reasons, not an assumed pass. A subprocess timeout is a test failure requiring investigation, not a reason to suppress a test. The test runner's own timeout handling is not proof that the application is bounded. The `state` helper uses a real query on the closed application's DB; its independent expected prefix uses `enumerate` on the fixed input, not the application checkpoint algorithm. The two CLI invocations with optimized Python ensure application validation is not implemented using `assert`. The `assert` in pytest is intended to verify behavior, not protect runtime input.

Select `test_graceful_stop_and_resume[after_effect]` in pytest if using a shell that quotes brackets; otherwise `-k graceful_stop_and_resume` selects all three. Use `pytest -x -vv` to inspect the first failure. If a test fails, record its actual expected/observed state and inspect the exact boundary at which the fault was injected. Never rerun repeatedly hoping a flaky result becomes green. No random delay or real elapsed-time threshold is used for the deterministic budget tests; their clock is a controlled callable. The actual subprocess tests exercise the runtime and filesystem and can still be affected by a slow or unsupported environment. Their 10-second parent timeout is a protective lab limit, not an application performance measurement.

### 8.4 Negative control and unseen verification

In a separate disposable copy of both scripts, change `if stop.expired():` in `commit_one` to `if False:`. Do not modify the test. Run `python -m pytest -q -k zero_budget_rolls_back_inflight`. Expected: the test fails because the modified code commits the first receipt when the declared budget was already exhausted. Inspect the observed count and verify the assertion is the intended oracle. Discard the defective copy, rerun the intact suite, and preserve the failure and success results. Do not commit the negative-control code or weaken a test to accommodate it.

For independent holdout practice, have a reviewer choose a different input tuple with repeated *quantities* (distinct sequence positions remain distinct effects), and a stop/fault point after a later commit. Predict the exact committed prefix, run in a new temporary directory, reopen it with the same manifest and compare every persisted row. This tests the distinction between duplicate value and duplicate identity. Repeat with a changed manifest and require refusal. An exercise is not complete if the only evidence is the supplied green test suite.

## 9. Operational reasoning, troubleshooting and recovery procedure

### 9.1 Recovery runbook for this local lab

**Trigger:** process exited nonzero, a stop was observed, result stdout was lost, report is stale/missing, or a previous child terminated abruptly. **Owner:** the learner operating the private lab. **Prerequisite:** the previous process is no longer executing and there is no other writer or publisher. Do not restart concurrently. Keep the same intended manifest and workspace; do not reset `next_index` or delete `job.sqlite3`.

1. Record the command, run ID if available, exit status, last safe event, version and manifest identity. Separate terminal diagnostic from evidence of committed effects. A return status of 1 does not tell you how many receipts persisted. A negative child return code tells you it was terminated by a signal on POSIX, not that every operation failed.
2. Verify ownership and root path. Preserve all SQLite-related files, including journals, and the current report. If a backup is needed, use a documented SQLite backup procedure or an authorized quiescent snapshot; don't copy a live DB file blindly. Stop and escalate if corruption or disk failure is suspected.
3. Open the same DB through SQLite and run the contract reconciliation. If the checkpoint is within bounds and the exact expected prefix matches, resume only the suffix. If the manifest or prefix disagrees, do not 'repair' by deleting rows or advancing the checkpoint; preserve evidence for diagnosis. An integrity check can assist a DB investigation, but logical contract verification is still required.
4. Rerun `python shutdown_job.py workspace` for the same synthetic manifest after the stop request is cleared (a new process has a fresh controller). If the DB is complete, no new receipt should be inserted. The report is regenerated in the same directory. The tests prove this path even if the last commit was followed by a stop.
5. Verify the exact stored rows and the report content. Only report successful completion if the expected three effects and total 13 agree, no new error is observed, and exit status is 0. Reconcile any existing old report instead of treating file existence as success.
6. If a known orphan staging file remains, confirm the producer is no longer active, path is inside the private workspace, it is a specific lab-created inactive file, and it is not a DB journal. In the test, the parent identifies the exact orphan before recovery and removes only that path afterwards. In a real operational process, use ownership metadata, age, generation and authorization checks. Do not use recursive or wildcard deletion in a recovery procedure. Preserve evidence before removing it.
7. If the job cannot acquire the DB, fails reconciliation, repeatedly misses the shutdown budget or publication remains unavailable, stop rescheduling, record evidence and escalate. Avoid blind retry loops. For an educational workspace, clean it up only after saving sanitized evidence and confirming it contains no needed state. pytest manages its own temporary fixtures; retention varies by configuration.

### 9.2 Systematic investigation table

| Symptom | Hypothesis | Evidence and next action |
|---|---|---|
| Ctrl+C appears ignored | Custom handler requested a stop but current operation has not returned | Inspect whether flag was observed; identify blocking stage. Do not assume Python handler interrupts a native call. |
| Restart duplicates receipts | Effect and checkpoint committed separately or job identity changed | Inspect persisted primary keys, ordered prefix and exact manifest. Write a regression test before changes. |
| Checkpoint is ahead of effects | Bug advanced progress without same transaction or state was manually modified | Reproduce in a disposable fixture; reject current state; review transaction scope and backup. |
| Report remains old after DB complete | Stop or failure before replacement | Inspect persisted rows, staged file and terminal status; safely regenerate without inserting. |
| Report new but command failed | Post-replace or stdout failure | Compare file bytes and DB; distinguish publish effect from acknowledgment. |
| Repeated database lock failures | Another writer, held transaction or unexpected owner | Check process ownership; stop concurrent use; inspect lock and close discipline. Do not remove journal files. |
| Drain exceeds budget | Delay observing flag, commit or cleanup exceeded allowance | Compare monotonic stages and supervisor grace period; bound work units or redesign adapter. |
| Unexpected `KeyboardInterrupt` | Default handler or direct exception occurred at an arbitrary point | Review resource boundaries and re-open persistent state. Do not use catch-all retry. |
| Stale report temp file | Process died before `finally` or cleanup failed | Confirm it is not active; use precise scoped cleanup after recovery. |
| Test only passes on one machine | Platform signal or filesystem semantics, tool version, lock behavior | Record environment; inspect explicit skips; reproduce on target platform before claiming compatibility. |

Debug one defect at a time. First reproduce it in a fresh temporary directory with the exact same manifest, then state the violated invariant, capture expected and observed values, change one component, and rerun focused and full tests. Do not inspect live credentials in logs or debugger frames. A forced exit demonstration is useful only when the parent owns the child and validates its exact effects.

### 9.3 Logs, metrics and operational evidence

Build on 18.02 and 18.10. In a real application emit bounded events such as `stop_requested`, `unit_committed`, `unit_rolled_back`, `recovery_verified`, `report_published`, `shutdown_budget_missed`. Include a safe logical job identifier and a new execution run identifier, UTC event timestamp, normalized reason, committed count and remaining budget where applicable. Do not record the whole manifest if it contains private business data, untrusted exception strings, API keys, or arbitrary paths. Do not use job/run IDs as high-cardinality metric labels. Counters may count admitted, committed, rolled-back and resumed units; a gauge may represent in-flight work; a histogram may record stop-to-safe-boundary duration. Track a budget-miss counter separately from committed work. A restart resets process-local counters unless the metrics backend handles it; the DB checkpoint is authoritative. Logs are evidence, not transactional state. In the guided lab we keep only one terminal JSON result and fixed error diagnostics to isolate the recovery mechanism; implement structured events in an independent exercise using the previous lessons, not inside the signal handler.

Example (illustrative, not a measured performance result): 20 stop requests, 18 within target and 2 beyond, gives a budget-miss ratio of 2/20 = 10%. If 16 runs had incomplete work and 4 had completed all work, the incomplete ratio is 80%; that is a different quantity and must not be conflated with budget misses. Use a documented time window, denominator and units; no denominator means unknown rather than a guaranteed 0% failure rate.

## 10. Security, architecture and engineering trade-offs

The trust model is deliberately narrow: one local process, learner-controlled directory, fixed synthetic receipt input and internal hooks controlled by the test. Protect the authoritative DB from unauthorized writers and preserve backups. The parameterized values prevent SQL injection through receipt quantities; the fixed test-only SQL used to simulate corruption must not become an untrusted command interface. The CLI directory is supplied by the trusted operator; `is_dir` does not establish containment or ownership, prevent symlink substitution, or protect a world-writable directory. The application does not implement an adversarial path sandbox. In a production system use a dedicated service account, an approved storage location, permission review and trusted immutable input. Never use an attacker-selected path with this lab. Temporary file creation reduces collision risk; it does not make a hostile parent directory safe.

| Decision | Benefit | Cost or limitation |
|---|---|---|
| Finish one admitted unit | Preserve useful work, reduce replay | May exceed target if commit blocks; requires bounded work. |
| Roll back on expired budget before commit | Avoid deliberately committing after deadline | Wasted partial computation; rollback itself can block. |
| Checkpoint each receipt | Small recovery window | More transaction and sync overhead. |
| Batch checkpoint per chunk | Fewer commits | Larger recovery window and longer drain. |
| Store exact manifest | Easy to inspect and compare | Only viable for small non-sensitive input; production needs bounded/versioned reference. |
| Reconcile full prefix twice | Strong local contract evidence | Linear scan; not suitable for unbounded jobs. |
| Atomic replace for report | Readers normally see old/new complete content, under applicable filesystem semantics | Separate from DB commit and power-loss durability; not a concurrent writer solution. |
| Minimal signal handler | Fewer reentrancy risks | Delayed observation; requires cooperative loop. |
| Strictly single-owner workspace | Simpler correctness reasoning | No parallel throughput or distributed lease guarantees. |

**Residual risks:** signal delivery races, native blocking calls, storage errors, failed rollback or cleanup, ambiguous commit result, missing durability after abrupt power loss, stale readers, external side effects, multi-owner access, and corruption beyond our prefix checks. An external supervisor can enforce a time-to-termination policy but cannot guarantee cleanup or business-state consistency. That is why durable transactions, idempotent recovery and tested backup procedures are essential even with graceful shutdown. Do not add `atexit` commits or retry forever to hide residual risk. The sample does not enforce actual memory/CPU quotas or a full process deadline. The small fixture and finite child timeout bound the educational workload, not every OS failure. For external actions such as sending an email, a separate idempotency or reconciliation contract is necessary; a local DB rollback cannot unsend a message. Distributed sagas/outbox, leases and exactly-once semantics remain later topics.

## 11. Transfer to real engineering work

| Discipline | Application | Engineering boundary to respect |
|---|---|---|
| Software/backend | Stop accepting new requests; finish selected requests or roll back DB work | HTTP response completion and DB commit differ. |
| Data engineering | Persist partition/version checkpoints and resume failed ingestion | Don't advance source offsets before durable sink effects; late arrivals require policy. |
| DevOps/SRE/platform | Drain a service during deployment; supervise graceful/forced termination | Observe actual orchestration lifecycle and grace period; external kill bypasses cleanup. |
| Machine learning | Save training progress periodically and resume from a known checkpoint | Model weights alone may not capture optimizer, random state or input cursor; version all necessary state. |
| MLOps | Register an artifact only after it is complete and verified | Registry, object store and metadata transaction may be separate. |
| Generative AI | Stop scheduling new inference or embedding requests; preserve completed results | A client timeout may not cancel remote inference or billing; use provider-supported mechanisms and reconcile. |
| AI agents | Stop launching tool calls; persist workflow step state and approval records | An external side effect may already have occurred; never replay irreversible actions solely because a step was interrupted. |
| AI infrastructure | Drain workers before replacing an instance; release owned resources and preserve work records | GPU memory loss does not itself establish persisted checkpoint validity; fleet coordination and cancellation are later disciplines. |

In each case ask: what is a work unit, what is the authoritative state, what does a successful commit mean, what can be safely replayed, what is the cancellation boundary, and which resources are owned? This pattern is more valuable than memorizing a single signal handler.

## 12. Independent practical exercises

Use the same Python/pytest environment as Section 7. For each exercise create a fresh subdirectory in a private scratch workspace, use small synthetic fixtures only, record the runtime and commands, and do not modify the preceding frozen or candidate curriculum files. Save a test plan, actual output, exit codes, independent expected state, failure reproduction and a short architecture decision. Run `python -m py_compile` and `python -m pytest -q` on your own source and test files; use the approved formatter/linter/type checker if installed and record its version/results. Missing tools or OS support are blockers to those checks, not fabricated passes. The hints below reduce reliance on a complete solution; implement without AI first.

### Exercise A — Stop admission and budget calculator (foundation)

**Purpose/prerequisites:** apply Sections 4–5, M06 cleanup and M14 time. Create `drain.py` and `test_drain.py`. Design a synchronous loop over synthetic units `[1, 2, 3]` that records each admitted unit, and an injected clock controller with configurable finite budget 0–10 seconds. A stop request must be observable without sleeping. Accept an explicit finite script of clock readings for tests, not actual user time. Return a record containing admitted IDs, stop status and budget miss, with no database required. Define behavior for stop before first admission, stop after first, repeated requests, exactly-zero remaining time and no request. Use independently calculated deadline `first_observed + budget` and an inclusive expiry comparison. Reject negative, non-finite, nonnumeric and Boolean budgets. Bound units to three, no network or signals in this exercise. **Hint 1:** separate `request` and `observe`. **Hint 2:** compute the deadline once, not in every loop. **Hint 3:** inject a callable rather than mocking global time. **Acceptance:** no unit after an observed stop, repeated request never extends deadline, 6+ positive/boundary/invalid tests, trace one wrong deadline implementation and show failure. Explain why the calculator is not a hard runtime timeout. Remove only your disposable test fixtures after recording evidence.

### Exercise B — Transactional chunk checkpoint (intermediate)

**Purpose/prerequisites:** Sections 6–8 and M18.04; create `chunk_job.py` and `test_chunk_job.py`. Change the logical work unit to a bounded chunk of two receipts, using `(3, 3, 5, 9, 1)` and a private database. The checkpoint is a next-index prefix; a final chunk of one is valid. Each chunk commits its effects and checkpoint in one SQL transaction. Reuse a stable versioned manifest (not the original lab DB). No real services or concurrent writers. Simulate a fault after the first effect of a chunk; expected checkpoint remains at the previous committed chunk. If the first chunk committed, prefix must be exactly `[(0,3),(1,3)]`; after restart total 21 with five effects. On changed input reject without effects. Test invalid chunk size, empty/oversized tuple, final partial chunk, repeat run, fault before/after commit and stop at chunk boundary. **Hints:** calculate end index using `min(start+size, len(rows))`; use a uniqueness constraint; inspect persisted prefix in a separate connection. **Acceptance:** no duplicate or skipped identities, correct exact prefix and total, resource cleanup and no new report on incomplete data, explicit trade-off comparing chunk size 1 vs 2. Keep fixtures under `tmp_path`; do not migrate or repair an existing DB as part of this exercise.

### Exercise C — Publication and restart reconciliation (intermediate)

**Purpose/prerequisites:** Sections 6, 7, 9 plus M18.05. Create `recover_report.py`, `test_recover_report.py`. Separate a derived report publisher from a durable local effect store. With input `(2, 8)`, independently expect `count=2,total=10`. Define a read-only verification interface that returns `ready`, `incomplete` or `conflict` based on actual state. Only `ready` may publish. Use same-directory staging and close before replace. Seed a known-old synthetic file; test failure before replace, failure after replace, stop with full DB but no new report, orphan identification and restart. Do not clean another process's files. Simulate post-replace error with a local injected hook rather than destabilizing disk or system. **Hints:** file existence is not version evidence; compare exact bytes and DB generation/manifest; keep the result type distinct from persistent state. **Acceptance:** invalid/conflict states never publish; old bytes survive pre-replacement failure; post-replacement error reconciles correctly; no duplicate effects when regenerating; explicit limitations regarding durability and readers. Record failure and full rerun, and clean only the created scratch paths.

### Exercise D — Independent diagnosis and safe operational events (intermediate to advanced)

**Purpose/prerequisites:** Sections 8–10 plus M18.02/.10 and M09. In a disposable copy of your own work, introduce exactly one of these defects: advance the checkpoint in a separate commit; reset deadline on repeated stop; or return 0 when incomplete. Write the independent regression before correction; prove it fails for the intended reason. Then add safe structured events at application boundaries, not in the signal handler. Use a generated run ID distinct from the logical job identity, normalized event names, counter of committed effects and budget misses, no raw input or secret fields. Create `events.py` and its tests. Use a fake clock and bounded fixture, plus a synthetic sentinel in a controlled error case; assert it is absent from tested diagnostics. Simulate event sink failure and state whether it changes the business outcome under your chosen contract. **Hints:** log delivery and durable effect are separate; a green test count is not an oracle. **Acceptance:** demonstrate before/after test evidence, verify exact persisted state, event schema and count reconciliation, no sentinel leakage on tested surfaces, independently defend recovery design and limits. No real credentials, network, signal to unrelated processes or global logging changes.

## 13. Mini-project — Restartable local batch job with shutdown runbook

This is a preparation exercise for `Projects/01-idempotent-batch-job-with-runbook.md`, not the full module capstone or a new official tree entry. Complete after guided tests and independent exercises. Build a single-owner, offline, synthetic receipt or order-import job in Python 3.13. Use an input manifest of at most 100 bounded records, stable operation IDs, validated startup and a local SQLite store. Define a logical identity and a separate run correlation ID. Store progress and effect in the same transaction. Generate a bounded report after completion; use a known-good older file fixture to show preservation. Implement a cooperative stop controller that either drains one admitted unit or rolls back before commit when its declared budget is exhausted. Use M18.09 only for explicitly safe transient operations if you add a fake dependency; no mandatory real retry loop. Do not depend on callbacks running after forced termination.

Suggested learner-created structure:

```text
restartable-lab/
  config.py
  job.py
  storage.py
  publisher.py
  cli.py
  tests/
    test_contract.py
    test_recovery.py
    test_cli.py
  README.md
  runbook.md
  acceptance-evidence.md
```

**Functional requirements:** explicit input schema, strict bounds and manifest version; single-owner working directory; durable checkpoint/effect consistency; reject changed intent and corrupt state; stop admitting on observation; settle current work according to budget; restart same manifest; derived report from verified complete state; nonzero status if incomplete; safe logs and cleanup. **Nonfunctional requirements:** no real secrets, external services or arbitrary paths; bounded synthetic input and child tests; explicit platform support and residual risks; deterministic timing tests and independently calculated expected rows; never advertise a hard real-time or power-loss guarantee. Keep SQL parameterized, report path fixed under the private root, and error reasons normalized. Choose a small fixture with repeated values and a known total; write its contract and expected sequence table before implementing.

| Acceptance ID | Evidence required |
|---|---|
| A11-01 | Startup invalid-input cases have no DB/report effects; valid manifest identity and version documented. |
| A11-02 | Stop before work, stop during admitted work, stop after commit and budget expiry at exact boundary yield correct persisted prefix and status. |
| A11-03 | Failure between effect and checkpoint/commit preserves atomicity; restart continues only suffix; full final row set and total independently verified. |
| A11-04 | A forced exit in a lab-owned child bypasses normal cleanup; restart reconciles state; platform limitation recorded. No unbounded child wait. |
| A11-05 | Post-commit/pre-publication stop/failure leaves old report; post-publication failure reconciles correctly; no duplicate effects on report regeneration. |
| A11-06 | Manifest mismatch and invalid persisted checkpoint are refused; no silent auto-repair. |
| A11-07 | Safe logs, exit codes, owned resource closure and staging cleanup; document cleanup failure and orphan handling. |
| A11-08 | Runbook describes setup, routine operation, stop, verification, restart, escalation, cleanup and unsupported failure modes. |
| A11-09 | Reproducible command logs, versions, test count, negative control and independent changed-requirement demonstration; note all untested behavior. |

**Implementation sequence:** 1. Handwrite invariants and failure matrix. 2. Implement manifest validation and storage transaction. 3. Verify actual state using tests before adding stop behavior. 4. Implement controller and fake clock. 5. Add safe publisher and CLI outcome contract. 6. Introduce faults at boundary points. 7. Test real subprocess restart where supported. 8. Review safety and code, record evidence and limitations. 9. Write operational runbook and defend design without AI. **Deliverables:** source/test files, requirements table, architecture decision on chunk size and budget, test plan, sanitized execution record and runbook. **Recovery:** use only isolated fixtures; preserve original evidence; if a test fails, reproduce in a fresh fixture, fix root cause and rerun. Do not mark project complete if required acceptance criteria are unmet. This project specification is a learner task, not a claim of implementation or deployment.

## 14. Knowledge assessment and answer guidance

Answer independently before reading the guidance column. Explain a counterexample where relevant. The questions verify conceptual understanding, not the ability to repeat the supplied source.

| # | Question | Expected reasoning / answer guidance |
|---:|---|---|
| 1 | What is graceful shutdown? | Stop admission, settle in-flight work, release resources and report truthfully; not necessarily successful business completion. |
| 2 | How does a stop request differ from cancellation of an effect? | Request changes future behavior; a committed action may be permanent. |
| 3 | Why can `finally` not guarantee persistence? | Forced termination or power loss may bypass it; even normal cleanup can fail; persistence requires appropriate storage contract. |
| 4 | Why not commit business work inside `atexit`? | Not invoked for every termination; state may be inconsistent and cleanup ordering/failure uncertain. |
| 5 | What is default `SIGINT` behavior in Python? | Normally `KeyboardInterrupt`, unless handlers are changed; explicit catch at a boundary is distinct from minimal flag handler. |
| 6 | Where do Python signal handlers execute? | Main Python thread of main interpreter, at later execution point; only main thread installs handlers. |
| 7 | Why not acquire locks or perform I/O in the handler? | Reentrancy/deadlock/blocking risks; defer work to ordinary control flow. |
| 8 | Can Python intercept POSIX `SIGKILL`? | No; rely on persistent state, not callbacks. |
| 9 | What is the difference between a work unit and a checkpoint? | Unit is recoverable business operation; checkpoint records committed progress. |
| 10 | Why update checkpoint and effect in same transaction? | Separate commits permit missing or duplicated effects after crash. |
| 11 | Does a unique key prove the quantity is correct? | No; compare expected content and manifest, not uniqueness alone. |
| 12 | What if the process dies just after commit? | Acknowledgment may be absent; inspect persisted prefix and avoid replaying the committed effect. |
| 13 | Given observation time 20.0 s and budget 2.5 s, when is it expired? | Deadline 22.5 s; at exactly 22.5, remaining zero. |
| 14 | Why can the supervisor's elapsed time exceed the controller measurement? | Observation can lag signal delivery, and cleanup/output/native operations can exceed the target. |
| 15 | Can SQLite's busy timeout be treated as a total shutdown deadline? | No; it concerns lock waiting, not every operation or cleanup. |
| 16 | What survives if all DB effects committed but report publication failed? | Verified DB prefix complete; report may be old/missing; regenerate without redoing effects. |
| 17 | What does `os.replace` not establish? | No multi-resource atomicity, universal crash durability or writer isolation; parent sync/storage guarantees separate. |
| 18 | Why not delete an SQLite journal on restart? | It may be required for recovery; preserve DB-associated state and let SQLite handle its protocol. |
| 19 | How to test a budget deterministically? | Inject fake monotonic clock, observe stop, advance to just below/equal/above deadline; assert actual effect/checkpoint. |
| 20 | Why is a process-kill test not proof of power-loss resilience? | Kernel and storage remain running; different failure assumptions and hardware behaviors; backups and target validation required. |

**Independent oral defence:** draw the transaction boundary and point to each hook. Explain why an exception after commit cannot roll back that receipt; why `published=False` doesn't prove no previous report exists; and how you would change the contract for a job calling an external LLM API. Do not propose a universal retry policy or exactly-once guarantee without provider support. A reviewer should change the input values or stop stage; predict and then verify results without a generated answer.

## 15. AI-assisted coding verification and evidence discipline

AI can help explain signal semantics or review a traceback after your own attempt. It must not replace your understanding of the state machine. Inspect generated diffs and independently derive expected effects before running tests. Look specifically for: `except BaseException` that suppresses interruption, `finally` that commits regardless of errors, use of `db.commit()` in autocommit mode, deletion of a journal, an unbounded wait, unsafe arbitrary process IDs, fake recovery by resetting the checkpoint, broad mocking of DB writes, and removal of tests to get green. Refuse an AI-generated shell command that targets an unknown process or real path. Treat all code and dependencies as untrusted until reviewed. Use fixed local fixture values and do not send private business records to AI. Require the negative-control test and an unseen holdout case without modifying the oracle. Explain every source change, why it is safe, and what remains unverified. Do not report that a project was independently implemented or mastered based only on generated documentation or passing supplied tests.

## 16. Completion evidence and mastery gate

Record actual Python implementation/version, OS and filesystem context, SQLite version, pytest version, installed dependency record, test collection and results (pass/fail/skip), commands, exit statuses and the safe fixture manifest. Preserve independent expected state table, actual prefix results before/after restart, report bytes, fault point, budget calculations, negative-control failure and full-suite rerun. Label expected behavior, simulation and real execution separately. Do not invent a performance improvement, coverage result, scanner pass or OS compatibility result. Use the approved shared completion/test/security templates when available; if a required template is unavailable, record that limitation instead of making up an approval.

Self-assess with these gates:

- [ ] I can explain normal/abnormal termination, `KeyboardInterrupt`, handler delivery and limits without notes.
- [ ] I can design a checkpoint invariant and show why the wrong separate-commit alternatives fail.
- [ ] I can implement a small stop-aware loop with a deterministic clock and prove no new work after observed stop.
- [ ] I can verify atomic effect+checkpoint, failure before commit and persisted outcome after commit using a real local DB.
- [ ] I can demonstrate safe resume, including report regeneration, without losing or duplicating committed effects under the stated model.
- [ ] I can explain the difference between cooperative budget and an externally enforced deadline, and name unverified failure modes.
- [ ] I have executed the appropriate tests, reviewed collection/skips, and saved negative-control and independent exercise evidence.
- [ ] I can diagnose an unseen interruption scenario, defend all code changes without AI, and state when to escalate rather than retry.

If any core gate fails, revisit the relevant section, correct the implementation and repeat the verification. If the target OS/tool is unavailable, mark the check blocked rather than pass. Do not claim learner mastery from file completion alone. The module project later integrates all production habits and requires additional acceptance evidence.

## 17. Key takeaways and downstream dependencies

Graceful shutdown is a cooperative protocol, not a promise that cleanup always runs. Persist checkpoints with effects, verify them against the intended job, stop admitting work at safe boundaries, bound operations where possible, and reconcile durable state after ambiguous failures. Treat temporary artifacts as recoverable, not authoritative. A process can die before reporting success or after a successful commit; restart correctness comes from the storage and identity contract rather than the exit callback. Use the exact same manifest and a fresh controller on resume, and fail closed when state disagrees.

The next scheduled file, `06-profiling-and-measuring-before-optimizing.md`, moves to SC04: measure duration, throughput and bottlenecks before changing chunk sizes or performance-sensitive behavior. Subsequent dependency maintenance and runbook lessons operationalize these practices. Module 19 owns detailed asynchronous cancellation and parallel execution; Module 20 owns advanced fault-testing architectures; subsequent DevOps, SRE and data/ML engineering disciplines own distributed recovery, orchestration and service-level policies. The module project will reuse this lesson's stop/restart, verification and runbook reasoning together with 18.04, 18.05 and 18.09.
