# 07 — Testing Time, Randomness and Concurrency

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `20-Advanced-Testing-and-Test-Architecture/`  
**Subcategory:** `SC03-CLI-Time-Randomness-and-Concurrency-Testing/`  
**Lesson:** 20.07 | **Category position:** 59/69 | **Module position:** 07/17  
**Level:** Intermediate to advanced verification, with a concurrency prerequisite bridge  
**Suggested study effort:** 6–9 hours, including independent practice and review; use additional time if the readiness diagnostic exposes gaps. **Core runtime:** Python 3.13; pytest 9.0.2 teaching baseline.

## 1. Purpose, prerequisites and learning outcomes

### 1.1 Why this lesson exists

Suppose an inference client retries a temporary failure, a data pipeline samples a subset of records for inspection, and two workers reserve a limited number of execution slots. Each component may work in a demo and fail in an automated test. A deadline depends on a clock; sampling depends on a generator's state; shared resources depend on execution interleavings. These are inputs even when they do not appear in the public function's argument list. If the inputs are hidden, a test can give a different answer on the next run or accidentally pass without exercising a defect.

M20.05 established how to investigate flaky tests and state contamination. M20.06 established how to verify the actual process boundary. This lesson develops the design techniques needed to control time and random inputs, exercise selected concurrency schedules, verify cleanup and distinguish a real behavioral failure from a testing-harness failure. It is not a second course on concurrency implementation. M19 remains the owner of threading, multiprocessing, asynchronous design, scheduling theory and advanced synchronization. Later modules own fuzzing, Hypothesis, contract tests, runtime matrices and comprehensive CI architecture.

The practical problem is therefore not simply "make the test deterministic." It is: **make relevant inputs controllable, retain real behavior at the boundary being verified, and construct an independent oracle for that behavior.** Determinism helps reproduce evidence; it does not guarantee correct evidence.

### 1.2 Prerequisite map and readiness check

| Prior curriculum | Required capability | Check before continuing |
|---|---|---|
| Computer Fundamentals; processes, memory and terminal | Distinguish process, thread, shared memory, local command and exit status | Explain why two threads can see the same object, while separate processes normally have separate address spaces. |
| M04, M06, M11, M16 | Functions, callable parameters, exceptions, contracts, dependency direction | Write a function that accepts a callback and a separate test that injects a known result. Explain `try/finally`. |
| M09.02/.03/.07/.09 | pytest, independent assertions, parametrization, dependency substitution, fixture isolation | Write two independent boundary cases and a narrow `pytest.raises` case. |
| M14 — time, datetime, randomness | Aware datetimes, seconds and nanoseconds, monotonic measurement, local `random.Random` instance | Convert 150 milliseconds into seconds and nanoseconds. Explain why a PRNG has state. |
| M18.09 | Bounded retries, timeouts, backoff, jitter, idempotency | Hand-calculate attempts and delay schedule; distinguish retryable from permanent errors. |
| M19 | Threads, locks, events and introductory asynchronous tasks | Explain a read-modify-write operation and why an unsynchronized check followed by an update can race. |
| M20.01–06 | Coverage vs correctness, mutation thinking, fixture design, flakiness, process verification | Explain why a timeout in a test does not imply a worker has stopped. |

**Prerequisite bridge:** If M19 is not yet mastered, read §§6, 8 and 9 before the relevant labs. They introduce just enough `ThreadPoolExecutor`, `Event`, `Barrier`, `Lock`, coroutine, task and cancellation behavior to complete the required activities. Do not skip missing foundational knowledge; return to M19 for advanced mechanisms. A prerequisite is demonstrated by the learner, not established by the existence of a file.

### 1.3 Outcomes

After completing this lesson independently, you should be able to:

1. Identify time, random state, scheduling, external I/O and environment as hidden inputs.
2. Select wall time for absolute instants and monotonic time for elapsed budgets; test boundaries exactly with injected values.
3. Design deterministic retry tests that verify attempts, delays, deadline equality, late results, and failure classifications without sleeping.
4. Create a reproducible PRNG instance and a scripted random dependency; explain why a seed is not a correctness oracle or scheduler control.
5. Build a controlled two-worker experiment with explicit synchronization, detect a shared-state violation and assert a meaningful conservation invariant.
6. Distinguish a timed-out wait from completed cleanup; surface worker exceptions in the controlling test and coordinate cooperative cancellation.
7. Design a bounded task-level test and explain its difference from a thread test.
8. Produce a reproducible evidence packet, diagnose deliberate defects, defend residual risks and make a changed implementation/test without AI.

**Learning sequence:** Read §§2–4 → implement the time and RNG labs (§5) → study the concurrency bridge (§6) → run thread and task labs (§§7–9) → deliberately break behavior (§10) → assess and transfer (§§11–17). Read the contract before opening the implementation. Predict first, run second, explain discrepancies third.

## 2. First principles: what makes behavior nondeterministic?

A deterministic computation produces the same result for the same complete inputs and initial state. A test can look deterministic while depending on an uncontrolled clock, implicit random generator, directory enumeration, task ordering or service response. A nondeterministic application is not necessarily wrong; a correct scheduler, sampler or concurrent service may legitimately produce different valid results. A flaky test has inconsistent outcomes under nominally unchanged test conditions. Some flaky symptoms expose actual races; others are caused by overly precise tests of unspecified behavior.

| Hidden input | Mechanism | Example | Useful control |
|---|---|---|---|
| Wall clock | System time, timezone, calendar | Token expired at midnight | Inject aware UTC instant; include local-calendar boundary cases when relevant |
| Elapsed time | Duration clock and scheduler | Request budget used up | Inject monotonic clock and sleeper; separate real-time integration |
| PRNG | Stateful algorithm consumes draws | Sampling, jitter | Per-test local instance; scripted draw for exact assertions |
| Task interleaving | Scheduler, waits, shared state | Two workers see one remaining slot | Coordinate checkpoints, assert invariant |
| External I/O | Service latency, failures, resource state | Retry dependency returns timeout | Scripted stub/fake; separate local integration tests |
| Runtime environment | OS, interpreter, hash seed, tzdata, load | Unstable output order | Explicit runtime, stable input/order when required; record versions |

A useful mental model is:

```text
             explicit input + initial state
                          |
                          v
                     application
                /         |         \
           clock         RNG         scheduler / external I/O
                \         |         /
                          v
                   observable behavior
                          |
                 independent oracle
                          |
                    pass / fail / evidence
```

A **test double** represents a dependency in a controlled way. A stub supplies known responses; a fake implements a small useful state model; a spy records calls. In this lesson the fake clock records elapsed time and requested sleeps; a scripted callback returns known values; a real `Lock`, `Event` and `Barrier` are retained where synchronization itself is the subject of testing. Mocking the lock or the entire operation under test would eliminate the behavior we need to verify.

A **controlled schedule** is a partial ordering deliberately enforced at selected checkpoints. For example, both workers must finish reading a value before either is allowed to write. This is not a simulator of all OS scheduling. A **safety invariant** must hold at the specified observation points (e.g., no more slots granted than available). A **liveness requirement** concerns progress (e.g., a cooperative worker eventually completes or cancels). A watchdog provides bounded observation of progress, not a mathematical proof of eventual completion under arbitrary resource constraints.

### 2.1 What to stabilize and what not to stabilize

Start from the requirement. If reports must be sorted by record ID, canonicalize that order and assert it. If concurrent workers may complete in any order, assert membership, multiplicity, totals and absence of lost work rather than a specific winner. If a timestamp is part of a public audit contract, do not remove it from all snapshots: inject a known timestamp and verify it. If a retry delay is intentionally random, check a scripted lower bound, upper bound and distribution-independent constraints; use a separate statistically designed evaluation only if distribution quality is a requirement.

Keep the meaningful result observable. Avoid patches to entire standard-library modules, a fake that simply returns whatever the test expects without modeling state, arbitrary sleeps to schedule other threads, or repeated reruns that discard failures. Use the simplest boundary that still tests the behavior. A deterministic test with the wrong oracle is just as misleading as a flaky one.

## 3. Time-dependent software and clock selection

### 3.1 Wall time versus elapsed time

Wall-clock time answers "when did this occur?" It represents an instant associated with calendar time. For example, `datetime.now(UTC)` returns an aware UTC datetime. `time.time()` provides epoch seconds. The system wall clock may be stepped or adjusted; the local calendar can have timezone transitions and ambiguous repeated hours. An absolute expiry, a scheduled report date or an audit timestamp is normally a wall-time concern.

A monotonic clock answers "how much time has passed?" It does not go backward as a result of wall-clock updates. Its origin is not a meaningful calendar instant; compare readings from the same relevant clock domain, not a monotonic number with an epoch timestamp. Use it for durations, timeouts and retry budgets. OS clock implementation, actual resolution, rate adjustment and suspend/resume semantics can differ; do not interpret monotonic time as an exactly calibrated physical clock or persist an arbitrary monotonic deadline as a portable expiry across restarts.

| API | Unit / semantics | Good use | Wrong use |
|---|---|---|---|
| `datetime.now(UTC)` | Aware UTC datetime | Absolute expiry, audit instant | Measuring a robust elapsed retry budget |
| `time.time()` / `time.time_ns()` | Epoch seconds / integer ns | Epoch timestamp when needed | Deadline arithmetic immune to wall adjustments |
| `time.monotonic()` / `time.monotonic_ns()` | Seconds / integer ns, arbitrary origin | Deadline and elapsed duration | Formatting a user-visible date |
| `time.perf_counter()` | High-resolution duration counter | Measurement and benchmarking | Epoch conversion |
| `time.process_time()` | Process CPU time; excludes time sleeping | CPU usage investigation | I/O deadline |

Python 3.13 CPython uses the same clock for `perf_counter` and `monotonic`; use the API that communicates the intended purpose. `_ns` variants avoid floating-point conversion losses but do not guarantee nanosecond hardware resolution. Use `time.get_clock_info('monotonic')` to examine the runtime's implementation, resolution, monotonic property and adjustability. These describe the available clock; they do not prove scheduler precision. Example conversion: 1 second = 1,000 ms = 1,000,000,000 ns. Therefore 150 ms = 0.15 seconds = 150,000,000 ns. Never add a millisecond amount directly to a nanosecond timestamp.

Consider two events at monotonic 10 s and 12 s. During the interval the wall clock is corrected backwards by one hour. The elapsed monotonic interval remains two seconds, whereas subtracting wall timestamps could report -3,598 seconds. Conversely, a monotonic timeout cannot determine that a UTC expiry time has arrived. Each clock is useful in its own domain.

### 3.2 Absolute expiry and timezone contracts

Define a boundary before writing a test: in this lab an object expires **at** the expiry instant. Let `E` be expiry and `N` be current time. Expired iff `N >= E` as absolute instants. At one microsecond before E the result is false; at E it is true; one microsecond after E it is true. A naive datetime has no unambiguous UTC offset. This lab rejects naive datetimes rather than guessing their timezone. Convert aware datetimes to UTC before comparison; for real local-calendar policies also specify a timezone identifier, daylight-saving fold/gap policy, valid timestamp range and timezone database version. Attaching `tzinfo` with `replace()` does not perform a timezone conversion. `astimezone()` converts an instant. Do not silently resolve ambiguous input at a trust boundary.

For a cache with a TTL lasting 30 seconds while this process is alive, a monotonic expiration may be appropriate. For a persisted token with an absolute expiry consumed by another system, a documented wall-clock policy and handling clock skew are needed. A fake local UTC clock does not validate remote issuer trust or authorization. Security-sensitive time checks must be designed and reviewed separately.

### 3.3 Deadline, timeout and waiting budget

A timeout is a limit on some wait. A deadline is an absolute end point on a chosen clock. If an operation involves three attempts, passing a fresh two-second timeout to each attempt may consume more than two seconds overall. The total budget includes work, backoff, scheduling and relevant overhead. Use one absolute deadline `D = start + budget`, and compute `remaining = D - now` before each operation. Stop at zero or below according to the policy. For a real blocking dependency, pass a remaining budget to the actual I/O API; some libraries split connection/read timeouts and may not honor a whole-operation deadline by themselves. A wrapper can reject a late return but cannot forcibly interrupt arbitrary blocking code in the same thread.

`time.sleep(x)` asks the current thread to wait; it is not proof that another worker has reached a checkpoint and may oversleep. In unit tests of retry policy, replace both the clock and the sleeper with related controlled dependencies. If the fake sleep records an argument but time never advances, a deadline loop may appear to have unlimited time. If only the wall clock is frozen and the function uses a monotonic clock, the tested budget may remain real. If only a monotonic clock is frozen and a loop waits for elapsed time without ticking it, the loop may never reach its deadline. Keep the real watchdog clock independent of any fake domain clock.

### 3.4 Retry mathematics and contractual choices

This lesson's lab is a read-only, cooperative operation, not a universal retry library. It receives a monotonic nanosecond clock, a sleeper expressed in integer milliseconds and a delay chooser. The operation reports classified `TransientError` only for a retryable failure. Other exceptions propagate. Start and completion must be strictly before the deadline; at equality reject. If a selected delay would consume all remaining time, reject rather than sleeping to the deadline. Attempt count includes the first call. When a transient failure occurs before the deadline on the last attempt, propagate it; if the deadline has already expired, deadline failure takes precedence. A permanently failed read propagates immediately; the lab does not remap such errors to deadline errors.

Cap for retry after attempt `i` (i starts at 1):

```text
cap_ms(i) = min(100 * 2**(i - 1), 400)
0 <= selected_delay_ms <= cap_ms(i)
```

These are small instructional parameters. A full-jitter uniform integer chooser can use `rng.randrange(cap_ms + 1)`; tests can instead choose a scripted value such as 0 or the cap. The cap does not authorize waiting that long if the deadline is closer. The operation must be bounded/cooperative: the wrapper's post-check does not undo side effects or stop a hung dependency. For writes, idempotency and reconciliation are prerequisites before retrying (M18.04/.09). Do not use the lab as a production HTTP client.

**Worked trace:** budget 500 ms; first two attempts fail after 10 ms and 20 ms, third returns after 30 ms; delay chooser selects caps. Assume clock starts at 0.

| Attempt | Start | Finish | Outcome | Selected sleep | Next start |
|---:|---:|---:|---|---:|---:|
| 1 | 0 ms | 10 ms | TransientError | 100 ms | 110 ms |
| 2 | 110 ms | 130 ms | TransientError | 200 ms | 330 ms |
| 3 | 330 ms | 360 ms | Success | none | — |

At completion, 140 ms remain. Independently calculate the expected call timestamps in ns: `[0, 110_000_000, 330_000_000]`. Even if the wall clock moves backwards and then forwards, these elapsed values should not change. If budget is 100 ms, no work has elapsed and delay is 100 ms, the chosen strict policy rejects without sleeping. If a read returns at exactly 100 ms, it is late. If a sleeper overshoots and leaves no time, do not start another attempt. With zero delay and frozen elapsed time, the attempt cap still terminates the loop. These are testable contracts rather than timing guesses.

## 4. Randomness, reproducible data and dependency control

### 4.1 How pseudo-random state works

A pseudo-random number generator (PRNG) has internal state, a deterministic state-transition algorithm and output transformation. Seeding selects an initial state. Each draw consumes state and can change the next output. Python's ordinary `random` module exposes a shared default generator; `random.Random(seed)` creates a distinct instance. The default generator uses Mersenne Twister, appropriate for many simulations but not cryptographic secrets. Other RNGs, such as those in numerical libraries, have separate state and seed APIs. Setting one Python seed is not a global determinism switch.

```text
seed 42 -> state S0 -> draw -> state S1 -> draw -> state S2 ...
                       |                    |
                     value 1              value 2
```

One extra draw changes the rest of the sequence. Calling global `random.seed(42)` in every test changes state for other tests and may change application behavior. Prefer independent local generators and pass their methods as dependencies. Record seed, generator type, library/runtime versions, input data and draw order if you need replay. Python documents a compatibility guarantee for `Random.random()` with a compatible seeder, not every higher-level sampling algorithm across releases. Do not depend on exact `randrange` or `shuffle` sequences across arbitrary Python versions unless that is part of a pinned contract.

### 4.2 Seed versus an independent oracle

A seeded replay shows two executions with the same controlled state and data can agree. It does not prove the selected ID is correct, that a distribution is uniform, or that every input is represented. Two identical broken implementations can agree. Use a scripted draw to check the mapping independently: for input IDs `["c", "a", "b"]`, if the contract requires sorted lexicographic order, indices 0, 1 and 2 should yield `a`, `b`, `c`. Assert the random dependency receives length 3, the original list is unchanged and a duplicate is rejected before drawing. Then separately check seeded repeatability and output membership.

`rng.randrange(n)` returns an integer in `[0, n)`. For the inclusive jitter range `[0, cap]`, pass `cap + 1`. A common off-by-one bug is selecting from `[0, cap)` when cap must be selectable. Another is assuming a mocked chooser can return arbitrary invalid data; if the interface crosses a plugin boundary, validate results or define a strict trusted collaborator contract. The lab validates index and delay type (`bool` is deliberately excluded despite being an `int` subclass), range and size.

### 4.3 Deterministic data, security and concurrency

Record fixture data or generate it using a reproducible recipe. A stable seed with unordered inputs may still produce different choices. If order is part of the requirement, stabilize it intentionally; do not sort outputs that are contractually ordered by arrival. Python hash randomization can affect set iteration across processes; `PYTHONHASHSEED` is independent from `random.seed` and is a process startup setting. Do not disable security-related hash randomization in production just to make a test green.

In multithreaded code, even a thread-safe shared PRNG does not guarantee that a specific worker gets a specific draw. Assignment depends on interleaving. For per-worker deterministic workloads, create a generator for each stable worker identifier before scheduling and record how its seed was derived. Do not use built-in `hash(worker_id)` as a persistent seed mapping. If independence of random streams matters scientifically, use a suitable library's documented stream-splitting mechanism; distinct seeds alone do not establish statistical independence.

Use `secrets` or a reviewed cryptographic generator for credentials, tokens and nonces. Test token format, size, uniqueness policy with suitable assumptions, and error handling using controlled test-only inputs; never replace production secure randomness with a predictable seed. Do not log real random state if it represents sensitive entropy, credentials or proprietary data. This lab samples harmless labels, not users or credentials.

## 5. Guided laboratories A and B — deterministic time and randomness

### 5.1 Safe lab setup and file layout

**Difficulty:** intermediate. **Purpose:** implement two deterministic seams, preserve independently calculated behavior, and verify time boundaries, retry classifications and random selection. **Tools:** Python 3.13, standard library, pytest 9.0.2. Use a new user-owned disposable directory outside the curriculum repository or a dedicated temporary workspace. All IDs, error messages and timestamps are synthetic; do not change the OS clock, install system-wide dependencies, connect to an API, or paste secrets into the environment. The files below are created by the learner for practice, not new curriculum tree entries.

```text
m20-time-rng-lab/                 # disposable local workspace
├── temporal.py
├── sampling.py
├── quota.py                     # added in §7
├── run_guarded.py                # create before running any lab tests
├── pytest.ini
└── tests/
    ├── test_time.py
    ├── test_sampling.py
    ├── test_threads.py          # added in §7
    └── test_tasks.py            # added in §9
```

Create and activate an isolated environment as taught in M08. For example on POSIX: `python3.13 -m venv .venv` followed by `source .venv/bin/activate`; on Windows: `py -3.13 -m venv .venv`, then use `.venv\Scripts\python.exe` explicitly or activate according to your shell policy. Use an approved package index or vetted wheelhouse. Install `pytest==9.0.2` using `python -m pip install pytest==9.0.2` only after reviewing the package and its transitive dependencies. This direct pin alone is not a complete lockfile; record the installed versions and use the project's approved lock/hashes where available. No optional plugin is needed. If network/package setup is unavailable, record a blocker rather than switching to unreviewed sources.

Run `python --version`, `python -m pytest --version`, `python -m pip check` in the intended environment. Run `python -m pip freeze` locally for dependency evidence; do not publish private package URLs or credentials. `python -m pytest --disable-plugin-autoload --collect-only -q` shows actual test IDs using the intended interpreter. The explicit plugin-autoload flag requires a supported pytest version (used here with 9.0.2); built-in pytest fixtures still work. Run from the lab root to ensure the intended source modules resolve. Do not point tests at an unrelated checkout.

Create the following configuration and runner. The runner is the preferred command for all labs, particularly concurrent work. It invokes only a fixed local suite with a finite child timeout, leaves real OS timing in place and does not retry a failure. It inherits necessary ordinary process environment except pytest/Python path overrides; **this is not a security sandbox or complete environment sanitization**. Use a clean lab environment without secrets, third-party hooks or unauthorized tools. The lab's children do not spawn descendants. A watchdog timeout stops and reaps the direct child through `subprocess.run`; process creation can exceed its timeout and no process-tree cleanup or hard real-time guarantee is implied. Standard streams are inherited instead of accumulating arbitrary child output in memory. For hostile or uncooperative code, use appropriately isolated external execution and supervision, not this educational wrapper.

**File: `pytest.ini`**

```ini
[pytest]
testpaths = tests
addopts = --strict-markers
filterwarnings = error::pytest.PytestUnhandledThreadExceptionWarning
```

**File: `run_guarded.py`**

```python
"""Execute only the fixed, local lab suite in a bounded child process."""
import os
from pathlib import Path
import subprocess
import sys


def main() -> int:
    root = Path(__file__).resolve().parent
    env = {key: value for key, value in os.environ.items()
           if not key.startswith("PYTEST_") and key not in {"PYTHONPATH", "PYTHONHOME"}}
    try:
        result = subprocess.run(
            [sys.executable, "-m", "pytest", "--disable-plugin-autoload", "-q", "tests"],
            cwd=root, env=env, stdin=subprocess.DEVNULL, timeout=30, check=False,
        )
    except subprocess.TimeoutExpired:
        print("lab child exceeded watchdog; investigate, do not retry blindly", file=sys.stderr)
        return 124
    return result.returncode if result.returncode >= 0 else 1


if __name__ == "__main__":
    raise SystemExit(main())
```

`filterwarnings` treats pytest's unhandled-thread exception warning as an error in this lab. That is a fallback, not an alternative to collecting every successful worker's `Future`. The runner returns the child's nonnegative exit code, maps negative signal status to failure 1, and reports 124 for a watchdog timeout (lab convention). It neither masks a no-tests-collected status nor treats retries as success. `--disable-plugin-autoload` controls third-party entry-point loading, not all possible sources of Python execution; trusted local code and config still matter.

### 5.2 Lab A — time contracts and retry policy

**Requirements and inputs:** receive aware `datetime` objects for absolute expiry; receive a trusted zero-argument `read()` callable, a monotonic ns callable, a milliseconds sleeper and a delay chooser. Validate integer budget 1..60,000 ms and integer attempts 1..5; bool excluded. The scripted operation returns a string or raises an exception. Only transient errors are retried. Use §3.4's exact equality, backoff and exception contract. A fake clock advances elapsed time only when explicitly told to; its wall instant can jump independently. This separation is intentional and is not a full physical-clock simulator. No external I/O or real sleeps are needed for the time-policy tests.

**File: `temporal.py`**

```python
from collections.abc import Callable
from datetime import UTC, datetime

NS_PER_MS = 1_000_000


def is_expired(expires_at: datetime, *, now: Callable[[], datetime]) -> bool:
    current = now()
    for value in (expires_at, current):
        if value.tzinfo is None or value.utcoffset() is None:
            raise ValueError("aware datetime required")
    return current.astimezone(UTC) >= expires_at.astimezone(UTC)


class TransientError(Exception):
    """Only this explicitly classified failure is retryable in the lab."""


class DeadlineExceeded(TimeoutError):
    pass


def read_with_retry(
    read: Callable[[], str],
    *,
    clock_ns: Callable[[], int],
    sleep_ms: Callable[[int], None],
    choose_delay: Callable[[int], int],
    budget_ms: int,
    max_attempts: int = 3,
) -> str:
    """Retry a bounded, read-only, cooperative operation; reject late results."""
    if type(budget_ms) is not int or not 1 <= budget_ms <= 60_000:
        raise ValueError("budget_ms outside 1..60000")
    if type(max_attempts) is not int or not 1 <= max_attempts <= 5:
        raise ValueError("max_attempts outside 1..5")
    deadline = clock_ns() + budget_ms * NS_PER_MS
    for attempt in range(1, max_attempts + 1):
        if clock_ns() >= deadline:
            raise DeadlineExceeded("no time for attempt")
        try:
            result = read()
        except TransientError as exc:
            if clock_ns() >= deadline:
                raise DeadlineExceeded("read consumed budget") from exc
            if attempt == max_attempts:
                raise
            cap_ms = min(100 * 2 ** (attempt - 1), 400)
            delay_ms = choose_delay(cap_ms)
            if type(delay_ms) is not int or not 0 <= delay_ms <= cap_ms:
                raise ValueError("invalid delay")
            if delay_ms * NS_PER_MS >= deadline - clock_ns():
                raise DeadlineExceeded("no time for retry delay") from exc
            sleep_ms(delay_ms)
        else:
            if clock_ns() >= deadline:
                raise DeadlineExceeded("late read result")
            return result
    raise RuntimeError("unreachable after valid attempt count")
```

Walk through the code:

- `Callable[[], datetime]` means a callable that accepts no arguments and returns a datetime. It is invoked inside `is_expired`, rather than evaluating `datetime.now()` at import or function definition. The annotations document trusted collaborator contracts, not runtime validation of arbitrary untrusted objects. The function checks awareness and compares UTC instants.
- `Callable[[], int]` supplies a monotonic integer reading in ns. `sleep_ms` accepts an integer milliseconds delay. The delay chooser accepts the current cap. All are injected as keyword-only arguments; calls make dependencies explicit. `NS_PER_MS` avoids unit confusion. `type(x) is int` intentionally excludes bool and integer subclasses for this lab's configuration/draw policy.
- A single deadline is captured. Each iteration checks it before read and after read success or transient failure. The `except` handles only the designated transient error; `else` runs only after a successful read. Exception chaining (`raise ... from exc`) preserves cause when a transient read exhausts budget. If an attempt is last, bare `raise` rethrows the current transient exception. No retry is taken after an invalid delay or permanent error.
- The cap grows but cannot exceed 400 ms. The selected delay must leave strictly positive remaining budget. If the fake or real sleeper overshoots, the next pre-read check prevents another operation. The final `RuntimeError` is defensive against impossible loop fallthrough under the stated positive-attempt contract; it is not an expected normal result.

For real code, compose dependencies at the edge of the program: `time.monotonic_ns`, `lambda ms: time.sleep(ms / 1000)`, `lambda cap: rng.randrange(cap + 1)` with a separately owned non-security PRNG, and `lambda: datetime.now(UTC)` for wall time. Do not use `clock=datetime.now(UTC)` as a default callable — it evaluates now instead of calling later. A default `clock=time.monotonic_ns` stores a function reference when defined; later monkeypatching the module attribute will not replace that stored reference. Explicit dependency arguments avoid this surprise. Real `read` must honor its own I/O bound; the adapter is not supplied because this lab does not contact any live service.

**File: `tests/test_time.py`**

```python
from datetime import UTC, datetime, timedelta, timezone

import pytest

from temporal import DeadlineExceeded, TransientError, is_expired, read_with_retry

BASE = datetime(2030, 1, 1, tzinfo=UTC)


class FakeClock:
    def __init__(self):
        self.wall = BASE
        self.ns = 0
        self.sleeps = []

    def now(self):
        return self.wall

    def monotonic_ns(self):
        return self.ns

    def advance_ms(self, ms):
        if ms < 0:
            raise ValueError("monotonic cannot go backward")
        self.ns += ms * 1_000_000

    def sleep_ms(self, ms):
        self.sleeps.append(ms)
        self.advance_ms(ms)


@pytest.mark.parametrize("offset, expected", [(-1, False), (0, True), (1, True)])
def test_expiry_boundary(offset, expected):
    now = BASE + timedelta(microseconds=offset)
    assert is_expired(BASE, now=lambda: now) is expected


def test_equivalent_offset():
    local = BASE.astimezone(timezone(timedelta(hours=5, minutes=30)))
    assert is_expired(local, now=lambda: BASE) is True


@pytest.mark.parametrize("bad_expiry", [True, False])
def test_reject_naive(bad_expiry):
    naive = BASE.replace(tzinfo=None)
    expiry, current = (naive, BASE) if bad_expiry else (BASE, naive)
    with pytest.raises(ValueError, match="aware datetime"):
        is_expired(expiry, now=lambda: current)


def run_script(outcomes, *, budget=500, attempts=3, choose=None, clock=None):
    """One outcome = (elapsed ms, result or exception, wall adjustment seconds)."""
    clock = FakeClock() if clock is None else clock
    caps, calls = [], []
    script = iter(outcomes)

    def read():
        calls.append(clock.monotonic_ns())
        elapsed, outcome, wall_jump = next(script)
        clock.advance_ms(elapsed)
        clock.wall += timedelta(seconds=wall_jump)
        if isinstance(outcome, Exception):
            raise outcome
        return outcome

    def draw(cap):
        caps.append(cap)
        return cap if choose is None else choose(cap)

    def execute():
        return read_with_retry(
            read, clock_ns=clock.monotonic_ns, sleep_ms=clock.sleep_ms,
            choose_delay=draw, budget_ms=budget, max_attempts=attempts,
        )

    return execute, clock, calls, caps


def test_retry_success_and_wall_jump():
    run, clock, calls, caps = run_script([
        (10, TransientError("first"), -3600),
        (20, TransientError("second"), 7200),
        (30, "ok", 0),
    ])
    assert run() == "ok"
    assert calls == [0, 110_000_000, 330_000_000]
    assert caps == [100, 200]
    assert clock.sleeps == [100, 200]
    assert clock.ns == 360_000_000
    assert clock.wall == BASE + timedelta(hours=1)


def test_retry_immediate_success():
    run, clock, calls, caps = run_script([(0, "ok", 0)])
    assert run() == "ok"
    assert calls == [0] and caps == [] and clock.sleeps == []


def test_retry_permanent_failure():
    run, clock, calls, caps = run_script([(0, ValueError("bad record"), 0)])
    with pytest.raises(ValueError, match="bad record"):
        run()
    assert len(calls) == 1 and caps == [] and clock.sleeps == []


def test_retry_attempt_cap_with_zero_jitter():
    run, clock, calls, caps = run_script(
        [(0, TransientError("still unavailable"), 0)] * 3,
        choose=lambda cap: 0,
    )
    with pytest.raises(TransientError, match="still unavailable"):
        run()
    assert calls == [0, 0, 0] and caps == [100, 200]
    assert clock.sleeps == [0, 0]


@pytest.mark.parametrize("elapsed", [100, 101])
def test_retry_late_success(elapsed):
    run, clock, calls, caps = run_script([(elapsed, "late", 0)], budget=100)
    with pytest.raises(DeadlineExceeded, match="late read"):
        run()
    assert len(calls) == 1 and caps == [] and clock.sleeps == []


def test_retry_one_ms_before_deadline():
    run, _, _, _ = run_script([(99, "ok", 0)], budget=100)
    assert run() == "ok"


def test_retry_delay_equal_remaining():
    run, clock, calls, caps = run_script([(0, TransientError("first"), 0)], budget=100)
    with pytest.raises(DeadlineExceeded, match="retry delay") as info:
        run()
    assert isinstance(info.value.__cause__, TransientError)
    assert len(calls) == 1 and caps == [100] and clock.sleeps == []


def test_retry_read_consumed_budget():
    run, clock, calls, caps = run_script([(100, TransientError("slow"), 0)], budget=100)
    with pytest.raises(DeadlineExceeded, match="consumed budget"):
        run()
    assert len(calls) == 1 and caps == [] and clock.sleeps == []


def test_retry_oversleep_prevents_next_read():
    clock = FakeClock()
    original_sleep = clock.sleep_ms

    def oversleep(ms):
        original_sleep(ms)
        clock.advance_ms(50)

    clock.sleep_ms = oversleep
    run, clock, calls, caps = run_script(
        [(0, TransientError("first"), 0)], budget=150, clock=clock,
    )
    with pytest.raises(DeadlineExceeded, match="no time for attempt"):
        run()
    assert len(calls) == 1 and caps == [100] and clock.sleeps == [100]


@pytest.mark.parametrize("delay", [-1, 101, True, 1.0])
def test_retry_invalid_delay(delay):
    run, clock, calls, caps = run_script(
        [(0, TransientError("first"), 0)], choose=lambda cap: delay,
    )
    with pytest.raises(ValueError, match="invalid delay"):
        run()
    assert len(calls) == 1 and caps == [100] and clock.sleeps == []


@pytest.mark.parametrize("budget, attempts", [(0, 3), (True, 3), (60_001, 3), (500, 0), (500, 6)])
def test_retry_invalid_policy(budget, attempts):
    run, clock, calls, caps = run_script([], budget=budget, attempts=attempts)
    with pytest.raises(ValueError):
        run()
    assert calls == [] and caps == [] and clock.sleeps == []


def test_retry_backoff_cap():
    run, clock, calls, caps = run_script(
        [(0, TransientError("temporary"), 0)] * 4 + [(0, "ok", 0)],
        budget=2000, attempts=5,
    )
    assert run() == "ok"
    assert caps == [100, 200, 400, 400]
    assert clock.sleeps == caps
    assert calls == [0, 100_000_000, 300_000_000, 700_000_000, 1_100_000_000]


def test_seeded_jitter_replays_schedule():
    import random

    def campaign():
        rng = random.Random(42)
        run, clock, calls, caps = run_script(
            [(0, TransientError("temporary"), 0)] * 2 + [(0, "ok", 0)],
            choose=lambda cap: rng.randrange(cap + 1),
        )
        assert run() == "ok"
        assert caps == [100, 200]
        assert all(0 <= delay <= cap for delay, cap in zip(clock.sleeps, caps))
        return clock.sleeps, calls

    assert campaign() == campaign()
```

### 5.3 Lab A — trace the test harness and verify behavior

`FakeClock` is instantiated for each script and deliberately owns its own state. `advance_ms` enforces nonnegative elapsed movement; `sleep_ms` records the request and advances elapsed time. `run_script` constructs a fresh iterator over predefined outcomes; every read records its start timestamp, advances the fake clock, adjusts wall time by a prescribed jump, and then either returns or raises. `choose_delay` records each cap and returns the cap or a caller-provided script. The `execute` closure invokes the real implementation with these dependencies. A surprise extra read exhausts the script rather than fabricating a result, and call-count assertions provide more direct diagnosis.

The test's expected start times and final value were derived from §3.4, not calculated with the production algorithm. Normal success verifies no sleeper or random draw occurs; failure cases verify exception and absence of extra calls. The zero-jitter case tests termination independent of elapsed advance; the budget tests exercise exact equality, +1 ms, -1 ms, oversleep and classified errors. The seeded jitter test is a replay check, not a distribution proof; the exact cap and delay tests provide independent behavioral checks.

**Execute** `python -m pytest --disable-plugin-autoload -q tests/test_time.py` (no concurrent lab code runs here), or use `python run_guarded.py` once the available files are created. Expected at this stage: 27 collected cases pass. Read parametrized IDs rather than relying only on totals. If the `expiry_boundary` test fails at equality, compare the specification `>=` with the implementation; if `retry_late_success` fails, inspect post-read deadline; if an unexpected `StopIteration` appears, check the intended number of calls and why the code exceeded it. Do not fix the test by lengthening the script without understanding the contract. If the environment fails collection, fix interpreter/import issues before changing code.

**Acceptance A:** expiry just before/at/after and aware-equivalent offsets; reject naive values; successful retry trace exactly as calculated; permanent error propagates; maximum attempts stops zero jitter; deadline equality and late results rejected; invalid policies/delays prevent extra effects; cap enforced; oversleep prevents next call. Preserve test logs and the hand-computed trace. No real wall time or sleeps are used for the policy cases.

### 5.4 Lab B — stable random record selection

**Difficulty:** intermediate. **Purpose:** separate record mapping from randomness. **Input:** sequence of 1..1,000 unique nonempty exact strings, each at most 64 characters. The typed interface expects a sequence of IDs, not raw text; the lab rejects bare string and representative invalid inputs, but is not a generic parser for hostile objects. **Output:** chosen ID from the lexicographically sorted sequence. Do not mutate input. The chooser receives the number of records and must return an exact integer within bounds. Duplicates are invalid. A draw must not occur for rejected data. This models a small local QA sampling helper, not cryptographic selection or privacy-preserving statistics.

**File: `sampling.py`**

```python
from collections.abc import Callable, Sequence


def select_record(ids: Sequence[str], *, draw_index: Callable[[int], int]) -> str:
    """Select from unique nonempty string IDs in lexicographic order."""
    if not ids or len(ids) > 1000 or isinstance(ids, str):
        raise ValueError("expected 1..1000 record IDs")
    if any(type(item) is not str or not 1 <= len(item) <= 64 for item in ids):
        raise ValueError("invalid record ID")
    if len(set(ids)) != len(ids):
        raise ValueError("duplicate record ID")
    ordered = sorted(ids)
    index = draw_index(len(ordered))
    if type(index) is not int or not 0 <= index < len(ordered):
        raise ValueError("invalid index")
    return ordered[index]
```

**File: `tests/test_sampling.py`**

```python
import random

import pytest

from sampling import select_record


@pytest.mark.parametrize("index, expected", [(0, "a"), (1, "b"), (2, "c")])
def test_known_index(index, expected):
    ids = ["c", "a", "b"]
    calls = []

    def draw(n):
        calls.append(n)
        return index

    assert select_record(ids, draw_index=draw) == expected
    assert calls == [3]
    assert ids == ["c", "a", "b"]


def test_seeded_replay_and_input_order():
    rng1, rng2 = random.Random(42), random.Random(42)
    first = [select_record(["c", "a", "b"], draw_index=rng1.randrange) for _ in range(8)]
    second = [select_record(["a", "b", "c"], draw_index=rng2.randrange) for _ in range(8)]
    assert first == second
    assert set(first) <= {"a", "b", "c"}


def test_local_rng_does_not_consume_global_state():
    before = random.getstate()
    select_record(["a", "b"], draw_index=random.Random(42).randrange)
    assert random.getstate() == before


@pytest.mark.parametrize("ids", [[], ["a", "a"], [""], [True], "abc", ["x"] * 1001])
def test_bad_input_before_draw(ids):
    def unexpected(n):
        pytest.fail("random draw must not occur")

    with pytest.raises(ValueError):
        select_record(ids, draw_index=unexpected)


@pytest.mark.parametrize("bad_index", [-1, 2, True, 0.0])
def test_invalid_draw(bad_index):
    with pytest.raises(ValueError, match="invalid index"):
        select_record(["a", "b"], draw_index=lambda n: bad_index)
```

Trace the first parameterized case by hand. The original input `c,a,b` is validated before any call. Unique IDs become the sorted copy `a,b,c`. `draw(3)` appends 3 to a recording list and returns index 0. The chosen ID is `a`, and the original order remains `c,a,b`. Test the other two values. A deterministic but incorrectly unsorted implementation will fail all three known-index cases. The same-seed replay uses two local generators, not a single generator reused after consuming its state. Reordered input is passed to the second instance; sorting is a specified behavior, not a test-only normalization. `random.getstate()` before and after the local-generator call checks this path doesn't consume the global generator. It does not prove no global state was mutated anywhere else.

**Execute:** `python -m pytest --disable-plugin-autoload -q tests/test_sampling.py`. Expect 15 cases pass. With both labs present, the guarded suite should collect 42 cases. Independently calculate `n=3` and the mapping for indices 0 and 2. As an exploratory prediction, inspect an eight-draw sequence on your pinned interpreter by creating `rng = random.Random(42)` once and calling `rng.randrange(3)` repeatedly; on a different version, a different higher-level sequence is not automatically a correctness defect. Create a second instance to replay from initial state. Never assert every distinct seed gives a distinct sample — collisions are valid.

**Acceptance B:** all three independent index mappings; stable replay with reordered inputs, global PRNG state unchanged, invalid inputs rejected before calling chooser, invalid chooser output rejected, original sequence unchanged. Record data, seed, generator type, versions and draw results. Complexity: validation and duplicate check generally O(n) expected with hashing, sorting O(n log n) comparisons (bounded string lengths); extra memory O(n) for set/sorted list. The chosen 1,000-record limit keeps this lab small and is not a scalability recommendation. Deterministic seed replay does not replace separate statistical tests if fairness or sampling quality is required.

### 5.5 Optional legacy time-freezing tool — use only when it serves the test boundary

Dependency injection is preferred for new application code because it controls a narrow interface without replacing process-wide clocks. A legacy function that directly calls `datetime.now()` may be difficult to refactor immediately. A scoped time-freezing library such as FreezeGun can help with characterization tests. Use an approved, reviewed release in a separate environment. The following optional demonstration targets `freezegun==1.5.5` (the teaching release, not a latest-version recommendation). Install only from the vetted source after dependency review, record the actual package version, and run separately from the core suite. The example is a **documentation-based optional exercise**, not a required dependency or an observed execution result here.

Save as a separate disposable script outside `tests/`, e.g. `freeze_demo.py`:

```python
from datetime import UTC, datetime
from freezegun import freeze_time


def legacy_expired(expiry):
    return datetime.now(UTC) >= expiry


expiry = datetime(2030, 1, 1, 0, 0, 1, tzinfo=UTC)
with freeze_time("2030-01-01 00:00:00+00:00") as frozen:
    assert legacy_expired(expiry) is False
    frozen.tick(1.0)
    assert legacy_expired(expiry) is True
```

Expected: both assertions succeed; exiting the context restores patched time APIs. Run `python freeze_demo.py` only after installation and version verification; capture the actual result. Do not change the machine clock. FreezeGun's documented behavior includes wall-clock APIs and `time.monotonic()`/`perf_counter()`; its `tick` advances frozen time, but the absolute monotonic value is not meaningful. The `real_asyncio=True` option allows an event loop to observe real monotonic progression despite time freezing. That is not equivalent to making all async operations deterministic; do not apply broad freezes to the concurrency labs or assume watchdogs remain independent. Verify exactly which APIs the chosen tool/release patches, including aliases, C-extension calls, default argument values and subprocesses. Default values already evaluated are not retroactively changed. Libraries and native dependencies can observe other clocks. Use isolated processes for broad patching. If you cannot verify a freezing tool, keep the explicit-clock solution; do not install unrelated dependencies to make a demonstration pass.

Scoped `monkeypatch` or `unittest.mock.patch` can also replace a module's own `now()` wrapper in a legacy test. Patch the name the product looks up, not necessarily the definition site. Use a short scope with restoration, and avoid process-global patches in concurrent tests. The explicit seam in `temporal.py` avoids patching altogether.

## 6. Concurrency prerequisite bridge — enough mechanism to design meaningful tests

### 6.1 Process, thread, task and interleaving

A process is an OS-managed execution environment with its own address space; threads within it ordinarily share process memory. A task in `asyncio` is scheduled by an event loop and typically cooperatively suspends at awaits. Threads may interleave without explicit Python awaits. Concurrency means overlapping progress; parallelism means simultaneous execution. Parallel execution is not required for a race: interleaving two read-update operations can be enough. A race condition occurs when correctness depends on relative ordering of operations not adequately constrained by the design. A data race is a narrower concept about unsynchronized conflicting accesses; this lesson emphasizes observable logical races and shared-state contracts rather than a formal language memory model.

In ordinary CPython 3.13 the GIL constrains Python bytecode execution, but it does not turn multiple operations into one indivisible transaction. Code may release the GIL, and the interpreter can switch threads between operations. Python 3.13 also introduced experimental free-threaded builds. Do not rely on incidental atomicity of a particular bytecode sequence or a successful run under one runtime. Correctness must follow from the synchronization and resource ownership contract.

A scheduler selects runnable work; the order of execution is influenced by load, OS decisions and waits. Adding a log message, breakpoint, or tiny sleep can change timing and hide a bug. A seed controls PRNG output; it does not fix scheduling order. An event/barrier controls only the relationship you explicitly express. You can reproduce a selected interleaving without assuming a specific processor, worker speed or sleep duration.

### 6.2 Minimal synchronization vocabulary

| Primitive | Mental model and semantics | How to test safely |
|---|---|---|
| `threading.Lock` | Mutual exclusion; at most one holder of the critical region. Not a fairness guarantee. | Acquire with finite timeout when appropriate; check result; release in `finally` or scoped context. Keep protected work small. |
| `threading.Event` | Shared flag; initially false. `set` marks true and wakes waiters; `clear` resets. `wait(timeout=...)` returns whether the flag is true on completion. | Assert/handle the wait return. One-shot events suit test checkpoints; avoid missed pulses or incorrectly reusing flags. |
| `threading.Barrier(n, timeout=...)` | Rendezvous for n participants. Each waits until the group arrives; on timeout the barrier becomes broken. | Ensure worker count equals parties, wait outside product lock, use abort on failure. |
| `ThreadPoolExecutor` | Runs callables on a pool. `submit` returns a `Future`. | Collect results in controlling test with finite waits; propagate worker exceptions; cooperative stop/release and shutdown. |
| `Future.result(timeout)` | Wait for a result or propagate its exception; timeout if incomplete. | A timed-out wait does not cancel the running call. `cancel()` cannot stop already-running work. |
| `asyncio.Event`, `TaskGroup` | Event-loop coordination and structured task ownership. | Use `asyncio.wait_for` for event waits; cancel/await owned tasks; do not use async primitives for OS threads. |

A **critical section** is the part of a computation that must execute without an incompatible concurrent update. Protect the read/check/update together; protecting only the final assignment does not prevent two stale reads. **Deadlock** means progress is prevented by dependencies such as circular waiting. A lock acquisition timeout or broken barrier can expose a liveness problem; neither proves the root cause without investigation. **Starvation** is indefinite denial of progress to some work; **livelock** is repeated activity without useful progress. These are awareness topics here; comprehensive synchronization protocols and lock ordering belong to M19.

### 6.3 Why arbitrary sleeps are not a synchronization contract

Bad idea: start a worker, sleep for 10 ms and then assume the worker acquired a resource. On a loaded machine the worker may not have started. On a fast machine it may have finished already. A better contract is "worker signals entered, then waits for release; controller observes entered before asserting in-progress state, then signals release even if an assertion fails." A timeout bounds how long to wait for an actual condition; it is not a timing guess for when that condition happens.

When testing progress, separate domain time from real synchronization time. The monotonic clock injected into retry policy should not be used to measure real thread cleanup. Faking that clock globally could freeze the test harness's own timeouts. Do not monkeypatch process-wide environment, working directory or time APIs while other threads are active. Create isolated data and coordinate only owned resources.

## 7. Guided laboratory C — controlled race reproduction and shared-state invariants

### 7.1 Problem, contract and schedule design

**Difficulty:** intermediate to advanced testing. **Prerequisites:** §6; M19 basics or the bridge. **Purpose:** reproduce a logical race on demand, then verify the real synchronized product at the correct boundary. **Resources:** at most two worker threads, small in-memory integers, no external I/O. Start with capacity 0, 1 or 2. Each `reserve()` call grants at most one slot, returning `True` only if it consumes one; otherwise `False` without changing state. The lab accepts integer initial capacities in `[0,1000]`, excluding bool. All successful reads and writes share the same lock. A lock wait exceeding the configured limit raises `TimeoutError`. This is a local instructional quota, not a distributed rate limiter, semaphore, financial ledger or durable allocation system.

Let C be initial capacity, A the number of accepted calls and R remaining. With no releases and no other workers, after both calls complete:

```text
0 <= R <= C
A = min(C, 2)              # under two successful calls
A + R = C                  # conservation invariant
```

These invariants do not name a winner; with C=1, either worker may win, but exactly one must win. A product test that only checks `R == 0` would miss double acceptance. A test that requires worker A to win may fail even when the product is correct. Define the observation after both workers finish; reading state mid-update without synchronization would create a different contract.

**Forced stale-read diagnostic:** both threads read 1, then meet a two-party barrier, then both write 0 based on their stale value. The diagnostic intentionally exhibits wrong behavior (not an acceptable product result).

```text
                worker A             worker B
read             old = 1              old = 1
                   |                     |
                   +------ barrier ------+
                   |                     |
write            remaining = 0        remaining = 0
result           True                 True

Observed: A = 2, R = 0, C = 1 -> A + R != C
```

The barrier is after the read and before the write to force a specific interleaving. A barrier inside an exclusive lock with another participant needing that lock would itself create a circular wait. For the corrected product, put the start barrier *before* the call to `reserve`, and keep the entire read/check/update inside the product lock. This exercises concurrent admission but does not enumerate all interleavings inside arbitrary implementations. The diagnostic is explicitly labeled and separate from the product contract assertions.

**File: `quota.py`**

```python
from threading import Lock


class Quota:
    def __init__(self, capacity: int):
        if type(capacity) is not int or not 0 <= capacity <= 1000:
            raise ValueError("invalid capacity")
        self._remaining = capacity
        self._lock = Lock()

    def reserve(self) -> bool:
        if not self._lock.acquire(timeout=2):
            raise TimeoutError("quota lock not acquired")
        try:
            if self._remaining == 0:
                return False
            self._remaining -= 1
            return True
        finally:
            self._lock.release()

    def remaining(self) -> int:
        if not self._lock.acquire(timeout=2):
            raise TimeoutError("quota lock not acquired")
        try:
            return self._remaining
        finally:
            self._lock.release()
```

### 7.2 Design the worker harness and tests

**File: `tests/test_threads.py`**

```python
from concurrent.futures import ThreadPoolExecutor
from threading import Barrier, BrokenBarrierError, Event
from time import monotonic

import pytest

from quota import Quota

WAIT = 2.0


def collect_both(worker, barrier):
    with ThreadPoolExecutor(max_workers=2) as pool:
        deadline = monotonic() + 2 * WAIT
        try:
            futures = [pool.submit(worker) for _ in range(2)]
            return [f.result(timeout=max(0, deadline - monotonic())) for f in futures]
        finally:
            # Release any participant still waiting if submission/collection fails.
            barrier.abort()


def test_diagnostic_forced_stale_reads():
    # Deliberately unsafe specimen, not a product correctness test.
    remaining = 1
    both_read = Barrier(2, timeout=WAIT)

    def unsafe_reserve():
        nonlocal remaining
        old = remaining
        both_read.wait()
        if old == 0:
            return False
        remaining = old - 1
        return True

    accepted = collect_both(unsafe_reserve, both_read)
    assert accepted == [True, True]
    assert remaining == 0
    assert sum(accepted) + remaining != 1  # Violation observed on purpose.


@pytest.mark.parametrize("capacity", [0, 1, 2])
def test_quota_conservation(capacity):
    quota = Quota(capacity)
    start = Barrier(2, timeout=WAIT)

    def worker():
        start.wait()  # Outside the product lock; no lock/barrier cycle.
        return quota.reserve()

    accepted = collect_both(worker, start)
    assert all(type(result) is bool for result in accepted)
    assert sum(accepted) == min(capacity, 2)
    assert quota.remaining() >= 0
    assert sum(accepted) + quota.remaining() == capacity


@pytest.mark.parametrize("bad", [-1, 1001, True])
def test_quota_invalid_capacity(bad):
    with pytest.raises(ValueError):
        Quota(bad)


@pytest.mark.parametrize("fail", [False, True])
def test_worker_coordination_and_cleanup(fail):
    entered, release, cleaned = Event(), Event(), Event()

    def worker():
        try:
            entered.set()
            if not release.wait(timeout=WAIT):
                raise TimeoutError("release not signaled")
            if fail:
                raise ValueError("worker defect")
            return "done"
        finally:
            cleaned.set()

    with ThreadPoolExecutor(max_workers=1) as pool:
        future = pool.submit(worker)
        try:
            assert entered.wait(timeout=WAIT), "worker did not enter"
            assert not future.done()
            assert not cleaned.is_set()
        finally:
            release.set()
        if fail:
            with pytest.raises(ValueError, match="worker defect"):
                future.result(timeout=WAIT)
        else:
            assert future.result(timeout=WAIT) == "done"
        assert cleaned.is_set()


def test_broken_barrier_releases_waiters():
    barrier = Barrier(2, timeout=WAIT)
    with ThreadPoolExecutor(max_workers=1) as pool:
        future = pool.submit(barrier.wait)
        barrier.abort()  # Works whether the worker is already waiting or not.
        with pytest.raises(BrokenBarrierError):
            future.result(timeout=WAIT)
    assert barrier.broken


def test_future_timeout_does_not_stop_worker():
    entered, release, cleaned = Event(), Event(), Event()

    def worker():
        try:
            entered.set()
            if not release.wait(timeout=WAIT):
                raise TimeoutError("release not signaled")
            return 7
        finally:
            cleaned.set()

    with ThreadPoolExecutor(max_workers=1) as pool:
        future = pool.submit(worker)
        try:
            assert entered.wait(timeout=WAIT)
            with pytest.raises(TimeoutError):
                future.result(timeout=0)
            assert not future.cancel()
            assert not cleaned.is_set()
        finally:
            release.set()
        assert future.result(timeout=WAIT) == 7
    assert cleaned.is_set()
```

Walk through the mechanics before executing:

1. `collect_both` uses two real executor workers. Each gets the same callable and barrier. A deadline on the real `monotonic()` clock bounds the sequence of result waits; it does not bound executor shutdown if a worker refuses to finish. In `finally`, abort the barrier so a participant cannot be stranded if another fails or submission is interrupted. In the successful path both results are obtained. In the failing path the first observed exception fails the test; a production multi-error harness may additionally aggregate secondary errors. Never treat the lack of a second error report as a successful worker.
2. The diagnostic places the barrier at the stale-read checkpoint. Both workers take the branch using `old`, not current shared state. `nonlocal remaining` writes to the enclosing function's variable. They both grant a slot, so the independent invariant is violated. The diagnostic test passes only because the purpose is to observe the intentionally wrong specimen; if this behavior occurs in the actual product, its contract test must fail.
3. `Quota.reserve` uses timed lock acquisition; the Boolean must be checked. `try/finally` releases on both acceptance and rejection. `remaining()` reads under the same lock. The actual product test starts both workers together but asserts permitted results after they finish; it does not assume acquisition order. Capacity 0 checks complete rejection, 1 checks competing requests, 2 checks two grants. Both sum and remaining are checked, including exact Boolean type.
4. Invalid capacities are rejected before concurrent work. The tests use fresh objects and barriers per case; no module-global mutable quota is shared across tests. `WAIT=2.0` is an example watchdog budget, not a performance SLA; a heavily loaded machine may need investigation or a documented environment-specific bound. Do not replace it with unbounded waits.

**Execute:** from lab root, after creating both files, use `python run_guarded.py`. Expect 53 tests pass (42 time/RNG cases + 11 thread cases); the diagnostic observes two grants on the unsafe specimen and the actual quota cases observe conserved totals. Verify collection for the thread tests using `python -m pytest --disable-plugin-autoload --collect-only -q tests/test_threads.py`. Do not execute intentionally defective threaded code directly without the independent child watchdog. The runner can stop a local deadlocked direct child; it is not proof of safe recovery of external state. If a barrier breaks, inspect the party count, worker count and exception path. Do not simply increase the timeout until green.

**Acceptance C:** reproduce the selected violation with two stale reads, then verify the product at capacities 0, 1, 2; reject invalid capacities; no unbounded join or sleep-based ordering; exact worker result collection; post-run state consistent. The timed lock acquisition's contention-expiry branch is a separately testable policy, not fully covered by this successful two-call campaign. A passing contract test cannot prove an unlocked implementation always fails; code review of the lock boundary and controlled interleavings are complementary evidence. Additional stress/controlled schedules or formal reasoning may be needed for stronger assurance.

## 8. Guided laboratory D — thread coordination, exceptions and bounded cleanup

**Purpose:** distinguish completed work, a timed-out observation, an exception and cleanup. **Input:** a synthetic worker gated by a `release` event; choose `fail=True/False` before submitting. **Output:** `"done"` or `ValueError("worker defect")`, plus an observed `cleaned` event on exit. No files, network or shared test global patches. This lab reuses the final three groups of tests in `tests/test_threads.py` above; do not copy a second test module or add duplicate node IDs.

The controller waits for `entered`, proving the worker reached a known checkpoint. The worker cannot legitimately return before release; `future.done()` should be false and `cleaned` unset. The controller signals release in `finally` even if its own assertion fails. Inside the worker, cleanup happens in `finally` whether the call returns or raises. `future.result(timeout=WAIT)` runs in the controlling pytest thread and rethrows worker errors; do not put `pytest.raises` or pytest's mutable internals inside several concurrent worker threads. If a raw `threading.Thread` is necessary, capture results/exceptions in a thread-safe channel, `join(timeout=...)` then check `is_alive()` because join itself returns no success flag. `threading.excepthook` and pytest warnings can supplement observation but are not a substitute for checking the actual work outcome.

### 8.1 Timeout is not cancellation

`test_future_timeout_does_not_stop_worker` deliberately uses `future.result(timeout=0)` *after* the entered event and *before* release. A zero-length observation is appropriate here because the test knows the call is gated. The expected `TimeoutError` tells us the result is not ready; `future.cancel()` returns false because the call is already running. Cleanup remains unset until the release is signaled. The controller then gets the successful value 7 and confirms cleanup. This is much stronger evidence than simply expecting a `TimeoutError` after a random sleep. It does not imply any exact duration for scheduling; an environment stalled beyond the worker's own finite wait would fail and require triage.

`test_broken_barrier_releases_waiters` uses a two-party barrier with one submitted participant and deliberately aborts it. The worker may already be waiting or may arrive after abort; both must see `BrokenBarrierError`. This avoids actually waiting forever to demonstrate deadlock behavior. A real deadlock might be due to lock order, a missing signal, nested executor use or an external dependency; inspect the wait graph before drawing a conclusion.

### 8.2 Cleanup strategy and failure ordering

```text
controller starts worker -> wait(entered, bounded)
                                  |
                         inspect expected state
                                  |
                     finally: signal release
                                  |
                     collect result or exception
                                  |
                       observe cleanup and exit
```

Executor context exit waits for work to finish. `shutdown(wait=False)` does not forcibly terminate a running thread; pending work can be canceled where supported but the running code must cooperate, and Python may wait for executor threads at process exit. In the lab each known worker wait has a finite bound, product lock acquisition is bounded, cleanup releases owned gates and the outer subprocess guards against an unexpected hang. This layering is essential: a `Future.result(timeout=...)` alone cannot prevent a hung test if context-manager teardown waits forever. Do not use daemon threads as a substitute for resource ownership; abrupt shutdown can lose cleanup. Do not hold real credentials, file locks or externally visible state in a deliberately broken lab child. An OS process killed by watchdog may not run its finally blocks, which is why the lab uses disposable resources.

**Acceptance D:** the success and failure paths both signal cleanup; worker exception observed in main test; observation timeout does not cancel running work; barrier abort leads to a reported error rather than a hung wait. If `entered` is not signaled, distinguish setup failure, worker exception before the signal, environment starvation and synchronization defect. Record the actual failing checkpoint, not just the word "timeout." The two-second limits are diagnostic settings; no exact scheduling or performance claim follows.

## 9. Guided laboratory E — minimum async task testing and cancellation

### 9.1 Task bridge

An `async def` function returns a coroutine when called; its body executes when awaited or scheduled. `asyncio.run()` manages a top-level event loop for a normal synchronous entry point. `asyncio.TaskGroup` owns tasks created in its context and awaits completion at exit, cancelling sibling tasks on relevant failures. Exceptions may be reported together using `ExceptionGroup`. A task normally cooperates at await points. `task.cancel()` requests cancellation, which typically raises `CancelledError` in the coroutine at a suspension point. Cleanup belongs in `finally` or scoped context managers, and cancellation should generally propagate; suppressing it can defeat structured concurrency. Tasks must not be confused with OS threads or `concurrent.futures.Future`. `asyncio.Event` isn't thread-safe; its wait has no timeout parameter, so wrap it with `asyncio.wait_for`. This bridge is limited to the task tests here; M19 owns full async design.

`asyncio.wait_for` can cancel the awaited task when the timeout expires, unlike a `concurrent.futures.Future.result(timeout)` observation. It can take longer than the timeout to finish cooperative cancellation, and if code suppresses cancellation or never yields, teardown may fail to progress. It is not a hard process kill. For a unit test with bounded operations, use event-based checkpoints; reserve a real timer for an explicit timeout contract. A test running inside an existing event loop should use an appropriate async test harness, not nest `asyncio.run`. Our synchronous pytest tests need no pytest-asyncio plugin because each calls `asyncio.run` once in a normal worker-free test context.

### 9.2 Practical task contract

**Difficulty:** intermediate bridge. **Problem:** a task enters, waits until released, and records cleanup on successful completion or cooperative cancellation. A separate task deliberately waits for an event that is never set, but only under bounded observation. **Resources:** one event loop, a small number of owned tasks, in-memory events, no sockets or untrusted code. Verify the correct result, cancellation propagation, and cleanup. Do not assert exact wall-clock latency. Use the independent watchdog runner.

**File: `tests/test_tasks.py`**

```python
import asyncio

import pytest

WAIT = 2.0


async def gated_worker(entered, release, cleaned):
    try:
        entered.set()
        await asyncio.wait_for(release.wait(), timeout=WAIT)
        return "done"
    finally:
        cleaned.set()


def test_task_coordination():
    async def scenario():
        entered, release, cleaned = asyncio.Event(), asyncio.Event(), asyncio.Event()
        async with asyncio.TaskGroup() as group:
            task = group.create_task(gated_worker(entered, release, cleaned))
            try:
                await asyncio.wait_for(entered.wait(), timeout=WAIT)
                assert not task.done()
            finally:
                release.set()
        assert task.result() == "done"
        assert cleaned.is_set()

    asyncio.run(scenario())


def test_task_cancellation_cleanup():
    async def scenario():
        entered, release, cleaned = asyncio.Event(), asyncio.Event(), asyncio.Event()
        async with asyncio.TaskGroup() as group:
            task = group.create_task(gated_worker(entered, release, cleaned))
            try:
                await asyncio.wait_for(entered.wait(), timeout=WAIT)
                task.cancel()
                with pytest.raises(asyncio.CancelledError):
                    await task
                assert task.cancelled()
                assert cleaned.is_set()
            finally:
                release.set()

    asyncio.run(scenario())


def test_wait_for_timeout_cleanup():
    async def scenario():
        started, cleaned = asyncio.Event(), asyncio.Event()
        never = asyncio.Event()

        async def work():
            try:
                started.set()
                await never.wait()
            finally:
                cleaned.set()

        async with asyncio.TaskGroup() as group:
            task = group.create_task(work())
            try:
                await asyncio.wait_for(started.wait(), timeout=WAIT)
                with pytest.raises(TimeoutError):
                    await asyncio.wait_for(task, timeout=0.05)
                assert task.cancelled()
                assert cleaned.is_set()
            finally:
                task.cancel()

    asyncio.run(scenario())
```

Read `gated_worker` first. It signals entered and awaits release with a finite wait. Because the entered signal is before the await, the controller knows the `finally` region has been entered. The success test uses `TaskGroup` for task ownership and signals release even if the controller assertion fails. The cancellation test cancels only after entered, awaits the task under `pytest.raises(asyncio.CancelledError)`, checks the task reports cancellation and verifies cleanup. The final test first confirms the deliberately waiting task has started, then invokes `wait_for(task, 0.05)` to exercise actual timeout semantics. It checks that the cancelled task is terminal and the cleanup marker set. This is a real wait for a timeout behavior, not arbitrary sleeping to force task ordering. `TaskGroup` and final cancellation ensure cooperative cleanup. If cancellation is swallowed or an event-loop callback blocks indefinitely, the outer watchdog remains necessary; no guarantee is made for such code.

**Execute:** `python run_guarded.py`. Expected full-suite result: 56 cases pass (27 time, 15 random, 11 thread, 3 task). `python -m pytest --disable-plugin-autoload --collect-only -q` should report 56 collected. The expected tests are not proof that you ran the correct files; inspect node IDs and actual result, record any skips/deselection. The cancellation and timeout experiments demonstrate specific cooperative paths. Do not use arbitrary sleeps to make the started flag eventually become true, and do not add a plugin just to get these tests to run.

**Acceptance E:** release yields exactly `"done"`; cancel after entered raises cancellation and cleanup is observable; actual wait timeout raises `TimeoutError`, cancels the task, and cleanup occurs; no pending owned task remains at normal group exit. For an environment without Python 3.11+ task groups, use the stated 3.13 baseline rather than silently replacing structured ownership; runtime matrices come later.

## 10. Regression-first failure investigation — break one behavior at a time

### 10.1 Controlled negative checks

A green suite is only meaningful if it detects plausible defects. In a disposable copy of the complete lab, run the baseline with `python run_guarded.py` and save the actual output. Then introduce exactly one change below, run the same guarded suite, inspect the named test failure, restore original bytes and run again. Never perform these changes in a production repository. Keep the original requirement and oracle fixed. Do not accept an import error, collection failure or unrelated timeout as proof of detecting the intended defect. These negative controls are manual mutation-style checks, not an automated mutation-testing score.

| Controlled change | Why it is wrong | Expected discriminating evidence |
|---|---|---|
| In `is_expired`, replace `>=` with `>` | Object remains accepted at expiry | `test_expiry_boundary` at offset 0 must fail; before and after are still correct |
| In the retry success `else`, replace deadline `>=` with `>` | Result at exact deadline is accepted | `test_retry_late_success` at 100 ms must fail; 101 ms remains rejected |
| In the delay-budget comparison, replace `>=` with `>` | Sleep consumes all remaining budget instead of rejecting first | `test_retry_delay_equal_remaining` must fail (wrong error path; also violates no-sleep contract) |
| In `select_record`, replace `sorted(ids)` with `list(ids)` | Defined lexicographic mapping lost | `test_known_index` detects changed mapping; same-seed replay may also fail with reordered input |
| In `Quota.reserve`, return `True` for zero remaining | Accept without consuming capacity | `test_quota_conservation` detects acceptance-count and conservation contract violations |
| In `gated_worker` only, replace `cleaned.set()` in `finally` with `pass` | Cleanup witness absent on cancellation | `test_task_cancellation_cleanup` fails, potentially wrapped in `ExceptionGroup` |

The last case is a deliberate mutation of a teaching worker in the test harness, not a production-code mutation. It demonstrates that the harness's cleanup assertion matters. The quota defect is deliberately deterministic; merely removing the lock may not fail on every observed schedule. You already reproduced a chosen stale-read race in §7. Do not claim that lock removal was detected by an experiment you did not perform.

Use a diff before and after each change. If timestamp-based `.pyc` caches complicate fast edit/restore experiments, use fresh copies or clear only disposable lab bytecode caches; never delete unrelated directories. Use the actual installed interpreter and review test collection, run status and failure reason. If you modify files through Git, use a dedicated lab branch and inspect the diff before restoring; do not use destructive reset commands on a real project. When the original is restored, the full 56-case suite should pass; record actual count, failures, errors, skips and timeout separately. A test is not successful merely because a command exited with status 1 during a negative experiment.

### 10.2 A failure investigation walkthrough

**Example:** the exact-deadline case returns a value instead of raising. First write the requirement in plain language: successful completion at the deadline is invalid. Read the parametrized case for 100 ms: fake start 0, budget 100 ms, read advances by 100,000,000 ns. The expected deadline is therefore 100,000,000 ns. At the post-read check, `clock_ns()` equals deadline. Inspect the comparison; strict `>` will incorrectly treat equality as success. Reproduce with the single named test in a nonconcurrent lab copy, correct only the comparison, then rerun all tests. Check the 99 and 101 ms neighbors and no-retry behavior. This is stronger than increasing the timeout or changing expected output to match the code.

**Example:** two accepted reservations for capacity 1. Inspect the result list and remaining count; conservation is violated even if the remaining value looks valid. Ask whether both grants were executed through the same `Quota` instance and lock, whether a test accidentally used two instances, whether `False` is returned at zero, and whether state was read after both futures completed. The unsafe diagnostic shows what a stale read looks like; it does not automatically identify the precise cause in another implementation. Trace the check/update boundary and worker results rather than adding a random sleep. Fix the product or harness according to the first violated contract. Preserve the deterministic negative control and write a targeted regression if a new interleaving is discovered.

## 11. Systematic investigation, reproducibility and remaining risk

### 11.1 Triage algorithm for time/random/concurrency failures

1. **Freeze evidence, not the machine clock.** Record the revision, test ID, failing input, exact command, interpreter/pytest/dependencies, OS and observed exception. Save the original failed attempt even if a subsequent run passes. Record synthetic seed, relevant timezone, delay policy, worker count, event/barrier checkpoint and test-order configuration. Do not log real tokens or user data.
2. **Classify symptom.** Is it an incorrect result, timeout, wrong exception, deadlock symptom, cleanup failure, nondeterministic output or infrastructure/setup failure? A future timeout may mean the worker is still running; a worker exception may be the original cause. Check that the correct test was collected and no skip/deselection changed the evidence.
3. **Reduce the problem.** Reproduce with the smallest explicit input, one or two workers, local fake dependencies and a known order. Replace real I/O with a scripted collaborator only if the boundary being studied is business logic. Keep real synchronization when testing it. Capture actual and expected elapsed units; compare against the right clock domain.
4. **Form a falsifiable hypothesis.** Examples: the code resets the deadline on retry; an extra draw consumes PRNG state; a callback patches the wrong namespace; a barrier waits for a participant that was never submitted; a resource cleanup path is skipped on cancellation. Change one variable to test the hypothesis.
5. **Apply focused correction.** Inject the appropriate dependency, reduce hidden state, correct the contract boundary, fix synchronization or enforce cooperative release. Add a requirement-derived regression. Rerun the isolated case, reversed order if relevant, and the full guarded suite. Do not use reruns or quarantine to silently remove mandatory checks.
6. **Document scope.** Distinguish observed results from expected, infrastructure issues from product failures, and unresolved risks from corrected defects. If a known issue requires temporary quarantine, retain failing evidence, owner, rationale, expiry and remediation; do not report a critical quarantined check as passed. M20.12 will define fuller quality-gate architecture.

### 11.2 Evidence that matters

| Symptom | First observation to collect | Likely incorrect fix | Better investigation |
|---|---|---|---|
| Random test fails only in full suite | Generator state or exact draw index, previous test order | Add a global seed to every test | Isolate generator instances and preserve independent expected mapping |
| Retry sometimes exceeds deadline | Monotonic start/end, attempt count, real I/O timeout | Increase budget | Check absolute deadline, clock units, sleeper, cooperative I/O boundary |
| Expiry differs across machines | Aware/naive datetime, timezone, offset and tzdata | Strip offsets | Specify UTC comparison or local-calendar semantics and test accordingly |
| Thread test hangs | Last reached events, barrier parties, pool size, lock dependencies | Set daemon threads / no timeout | Bound waits, ensure release in finally, use independent watchdog; isolate wait cycle |
| Future timeout but resource remains open | Worker still running? cleanup marker? | `future.cancel()` alone | Cooperative stop/release, collect result/exception, verify completion |
| Task timeout but cleanup missing | Cancel requested vs task terminal, exception group, finally path | Suppress cancellation | Await owned tasks, inspect cleanup and cancellation propagation |
| Different valid completion order | Result membership, counts, invariants | Assert a fixed winner | Assert partial order only when specified, otherwise assert invariant |
| Green after rerun | Original failure trace and differing inputs | Drop first failure | Preserve all attempts, isolate root cause and retain regression |

A bounded test can still fail due to host contention rather than a product defect. A timeout is evidence that progress was not observed under the chosen bound, not automatic proof of deadlock. When suspected hangs occur in real applications, gather safe thread/task stack diagnostics and resource ownership evidence before killing a process where feasible; sensitive locals and stack output must be protected. Do not rely on debug prints for synchronization. In a lab with no external side effects, stopping the disposable direct child is an appropriate last-resort bound. For production systems, termination/restart and recovery require explicit operational policies beyond this lesson.

### 11.3 Limits of repeated testing

If a defect independently occurs with probability p in each representative trial, the probability of observing zero failures in n trials is `(1-p)**n`. For illustration only, p=0.1 and n=10 yield `0.9**10 ≈ 0.3487`, so even under those assumptions ten green trials are possible. Real concurrent tests may have correlated executions, biased scheduling or a bug whose trigger never occurs in the chosen environment; independence and representative sampling cannot simply be assumed. This calculation is a reminder that finite success is incomplete evidence, not an estimated probability of a defect in this lab. Controlled scheduling can intentionally target a known failure condition, while broader repeated/stress/model-based checks explore other conditions. Neither demonstrates all possible schedules unless a separately justified exhaustive finite model is used.

Keep evidence categories distinct:

- **Contract tests**: show a required behavior on selected cases.
- **Deterministic replay**: shows a known input/schedule can be repeated in a defined environment.
- **Controlled race diagnostic**: demonstrates one selected violating interleaving on the unsafe specimen.
- **Code review**: reasons about lock ownership, critical sections and potential paths not exercised.
- **Stress/schedule exploration**: exercises more combinations, but can remain incomplete.

M20.01 measured execution, M20.02 tested sensitivity to selected changes, and M20.05 investigated instability. Use those techniques together rather than equating any single number or successful run with correctness.

## 12. Engineering architecture, resource costs, security and compatibility

### 12.1 Dependency direction and trade-offs

A useful architecture separates domain decisions from effects and coordination. Time and random decisions depend on narrow interfaces; a composition layer supplies real dependencies; the test harness supplies fakes or scripts. A concurrent service's state manager owns synchronization, and tests drive the real public interface. There is no reason to introduce an entire clock framework, plugin system or dependency container if ordinary callables suffice.

```text
production composition                deterministic test composition
   real wall/monotonic clock             fixed instant / fake monotonic clock
   real sleeper                           advancing fake sleeper
   owned PRNG                             scripted draw / local seeded PRNG
   bounded read adapter                   scripted read outcomes
                  \                      /
                   -> policy and selection core <- independent oracle

concurrency integration: controlled worker checkpoints -> real synchronized state
                                                  -> results + invariant + cleanup
```

| Approach | Benefit | Limitation / use boundary |
|---|---|---|
| Inject clock, sleeper, RNG | Fast, precise boundary tests; explicit contracts | Does not verify real OS timeouts, external adapters or actual RNG quality |
| Scoped time freezing | Legacy characterization without immediate refactor | Broad process patches may interfere with other clocks/tasks; version-dependent behavior |
| Seeded fixture | Reproducible exploration and failure replay | Exact seed alone insufficient; sequence algorithms and schedules vary |
| Scripted chooser | Independently test branch and mapping | Does not exercise real distribution |
| Real synchronization + controlled checkpoints | Tests a real shared-state mechanism; reproducible selected schedules | Harness can distort behavior; no complete coverage of interleavings |
| Real-clock integration | Exercises actual timeout/cancellation path | Environment-sensitive; assertions should be contractual and bounded, not exact latency |
| External process watchdog | Independent liveness guard and direct-child cleanup | Killed process may not run cleanup; no descendant/sandbox guarantee |

Resource analysis: the retry loop uses O(A) calls and O(1) extra policy state for A attempts (A<=5); time cost includes collaborator work and sleeps, not just computation. The test fake stores O(A) timestamps/delays to make assertions; avoid collecting unbounded traces in production. The sampler's sort costs O(n log n) comparisons, memory O(n), and bounded strings prevent unbounded lab workloads; the actual hashing/sorting costs depend on length and input. The quota uses constant-size state and O(1) logical work per operation, but lock waiting and scheduling may dominate elapsed latency. Serializing every operation with one lock reduces concurrency; splitting locks can increase complexity and create consistency problems. Measure representative contention before optimizing (M21); do not infer throughput from tiny test runs. Thread count, task count, retry budget, fixture data size and watchdog time are explicit small limits. Time-free unit tests should not be confused with a load or latency benchmark.

### 12.2 Security, safety and trust assumptions

The labs use trusted callables and synthetic data in an owned workspace. Their size and type checks are pedagogical, not comprehensive API authorization, hostile object sandboxing or denial-of-service protection. The read is cooperative and read-only; if it actually writes, a late result could still leave side effects even though the wrapper rejects it. No retry on unknown side effects without an idempotency/recovery plan. For concurrency, no real filesystem ownership, network connection or scarce resource remains in a deliberately faulty worker; a process watchdog cannot guarantee execution of cleanup callbacks after kill. Use least privilege, fixed local commands and approved dependency sources. Do not run untrusted generated plugins, broad system modifications, or live race/fuzz experiments against third-party services. Redact secrets and sensitive business data from evidence; use stable synthetic IDs instead of real identifiers.

Randomness for security is distinct from deterministic test data. Wall-clock manipulation in a test must not change real credentials, TLS validation or audit systems. Do not freeze process time across security-sensitive integration runs merely to force a pass. A production endpoint's absolute expiry and skew rules are separate requirements. In multi-tenant systems, reliable synchronization inside one Python process does not establish cross-process or distributed resource isolation. M17 and later security/platform disciplines own those controls.

### 12.3 Runtime and environment portability checklist

- Python 3.13 is the curriculum baseline; `datetime.UTC` and `asyncio.TaskGroup` are available starting in 3.11, `monotonic_ns` in 3.7. The pytest command/config in this lab target 9.0.2. Record interpreter implementation, platform and actual versions, not just version requirements.
- Clock resolution, scheduler behavior, sleep accuracy, signal delivery and subprocess status can differ across Linux, Windows and macOS. Do not assert an exact physical sleep duration. Timezone database versions and local calendar settings can differ. Use aware UTC and fixed offsets for the core examples.
- The GIL is not a correctness mechanism for compound state transitions. Interpreter variants, free-threaded builds, native library code and multiprocessing change assumptions. The labs do not establish free-threaded or multi-process safety.
- pytest runs its normal tests sequentially; plugins may change execution. Avoid process-wide patches in concurrent work. If later testing with multi-process workers, each worker needs its own fixture ownership, deterministic seed policy and separate resources. Review test inventory and preserve failures; do not treat identical seeds across workers as sufficient exploration.
- `asyncio.run` is intended here for ordinary synchronous tests without an already-running loop; async plugin environments can differ. Do not combine FreezeGun with the core async labs. The optional freeze demonstration requires separate package/runtime verification.
- Static checks: run `python -m compileall -q temporal.py sampling.py quota.py run_guarded.py tests` in the lab and actual automated tests; compile success only means syntax compilation. Apply the approved linting/type-checking commands from M08 in your environment if available. Record results, or mark unavailable tools as unverified. Do not claim fully typed, lint-clean or cross-platform results without running them.

## 13. Real-world engineering applications

The techniques transfer beyond Python exercises, but the assurance target must remain clear. The following examples are application patterns, not claims that these systems were implemented or tested in the lab.

| Discipline | Real engineering problem | Transfer from this lesson | Additional assurance required |
|---|---|---|---|
| Software/backend engineering | Subscription expiry, cache TTL, concurrent seat or slot allocation | Aware expiry; monotonic elapsed budget; conservation invariant | Distributed locks/transactions, clock skew, real storage integration |
| Data engineering | Sampling validation records, retrying transient reads, repeatable pipeline partitions | Stable fixture IDs and seeded local RNG; scripted failure sequence | Schema contracts, representative data, real storage and exactly-once limitations |
| DevOps/SRE/platform | Retry/backoff and bounded orchestration, task shutdown | Fake-clock policy tests, cancellation witness, real watchdog | Runbooks, actual service failure tests, resource supervision, observability and SLOs |
| ML engineering | Reproducible split or sampling, augmentation seed, shared inference queue | Explicit seeds and input ordering; independent invariants and results | Dataset versioning, numerical tolerances, framework/GPU determinism flags, statistical evaluation |
| MLOps | Deadline-limited model artifact retrieval and pipeline retries | Monotonic budget, classified failure and late-result policy | Real registry contracts, artifact provenance, idempotency and operational integration |
| Generative AI / agent engineering | Tool-call retry, request timeout, concurrent agent work budgets | Scripted tool outcome, bounded retry, controlled permit allocation, cleanup on cancel | Provider contracts, token/cost limits, evaluations for stochastic outputs, authorization and prompt-injection defenses |
| AI infrastructure | Concurrent allocation of batch/GPU slots and request budgets | Conservation checks for capacity and selected interleavings | Cross-process/distributed coordination, actual load, scheduling fairness, memory and cost measurement |

For example, setting Python's seed before an LLM API request does not control the provider's sampling state, model revision, remote scheduler or service availability. A deterministic test should mock a tool/client dependency at its contract boundary with known responses, and a separate authorized integration/evaluation should verify the actual provider behavior. For a local ML pipeline, Python RNG, NumPy RNG, framework RNG, hardware kernels and parallel data-loader state may all need their own controls. Do not demand bitwise equality when the specified numerical contract allows tolerances; do not normalize away safety, correctness or data-integrity failures. The present lesson establishes the verification reasoning, not full model determinism or agent-system production readiness.

## 14. Independent coding and engineering exercises — attempt without AI first

Use the same disposable lab environment and watchdog pattern. Each exercise is an independent learner task; no full solutions are provided. Write the requirement and test plan before coding. Start with fixed examples and independent oracles, then design a failure injection and a narrow correction. For each submission, provide source/tests in your learner workspace, exact collection and run commands, observed results, environment, a focused diff, one negative control and an explanation of untested cases. No live services, credentials, uncontrolled subprocesses, broad clock patches or unbounded worker waits. Use reviewed versions; if a prerequisite is missing, remediate it instead of using AI to fill the gap silently.

### Exercise 1 — absolute expiry and elapsed cache TTL

**Difficulty:** intermediate. **Goal:** show why absolute time and elapsed time require separate interfaces. **Prerequisites:** M14 time; §3 and lab A. **Problem:** design a local cache entry with a 250 ms TTL measured from insertion using a monotonic ns clock; separately accept an aware absolute expiry for a persisted synthetic record. Public interface and validation rules must be documented; reject negative/zero TTL if your specification chooses positive-only TTL, and document maximum TTL. Decide exact equality semantics (required here: expired at equality). Return a Boolean and do not mutate the entry during queries. Inputs are synthetic strings and integer timestamps; no external cache.

**Cases to implement:** 249 ms valid, 250 and 251 expired; backward wall-clock jump must not change elapsed TTL; an aware instant with different UTC offset representing the same moment must expire at equality; naive absolute timestamp rejected. Test independent instances and no global clock changes. Add a regression for one boundary defect. **Hints (use progressively):** (1) write two distinct contracts; (2) store insertion reading from the correct clock domain; (3) use a small per-test fake whose wall and elapsed time can move independently. Do not use `sleep` for boundaries. **Acceptance:** both interfaces pass their stated normal/boundary/invalid cases and the deliberately wrong equality test fails; provide proof that a wall jump did not affect monotonic TTL. Explain restart semantics: monotonic entry state is process-lifetime scoped and not portable persisted expiry. Clean up the disposable workspace after retaining sanitized evidence.

### Exercise 2 — randomized retry jitter with a deadline

**Difficulty:** intermediate to advanced. **Goal:** implement and verify a different policy without copying lab A. **Prerequisites:** §3.4, §4 and M18.09. **Problem:** a synthetic read-only operation may retry at most four attempts; initial cap 50 ms, doubles after each retryable failure up to 150 ms. Choose integer delay inclusively between 0 and cap. Use a total 220 ms budget, strict start/completion deadline, explicit transient error, permanent failure propagation. Inject time, delay chooser and sleeper. No real network or long waits. On final transient failure propagate it; do not perform extra sleep. Document time spent by the read itself and what happens on oversleep.

**Cases:** independent hand-calculated cap sequence 50,100,150 (if all retries allowed by budget); zero jitter and all transient failures must stop at four calls; with first failure taking 20 ms and delay 50 ms, next start is 70 ms; exact budget equality rejects; late result cannot be accepted; permanent failure does not draw or sleep; negative, fractional, bool and out-of-range delays rejected; an overshooting sleeper prevents further read. Add a local seeded replay with two instances but also scripted known delay tests. **Hints:** (1) define one deadline and attempt numbering; (2) do not confuse delay with elapsed work; (3) return a spy trace to compare against literal expected start values. **Acceptance:** show correct call count, caps, delays, exception classes and no extra work, and a negative control for resetting deadline or misclassifying permanent errors. State explicitly that fake time tests do not verify real dependency timeout behavior.

### Exercise 3 — stable sampling with replay evidence

**Difficulty:** intermediate. **Goal:** develop independent expected outcomes for deterministic selection without relying only on same-seed equality. **Problem:** accept up to 100 unique synthetic IDs, select two distinct records without replacement from a specified stable order using a caller-provided index chooser. Define invalid input policy (fewer than two, duplicates, invalid index, etc.) and no input mutation. The chooser receives remaining population size, and the second draw must use the reduced population. Output is a two-item tuple in selection order. Do not use this for credential generation or real personal records.

**Cases:** IDs `["d","b","a","c"]`, stable sorted population, scripted draws 1 then 0 should return `(b,a)`; first draw receives 4 and second receives 3; empty/one item/duplicates invalid before draw; negative/out-of-range index invalid; equal seed plus reordered input replays under a pinned environment; input unchanged. Add an order-related deliberate defect and show the exact scripted oracle catches it. **Hints:** (1) keep expected results separate from code; (2) work on a copy, remove only the chosen item; (3) keep the RNG instance per invocation or documented owner, not hidden global state. **Acceptance:** expected mapping, no replacement, correct dependency calls, input validation and reproducibility evidence. Explain why this doesn't establish distribution fairness or cross-version exact replay.

### Exercise 4 — bounded concurrent admission and cancellation

**Difficulty:** advanced within the lesson's bridge. **Goal:** reason about invariants, checkpoints, failure propagation and resource lifetime. **Prerequisites:** §§6–9; M19 basics or bridge. **Problem:** design a local two-worker job-slot manager starting with capacity 2; each successful grant returns a unique synthetic grant ID and consumes one slot; a valid release restores one slot exactly once. Reject duplicate/unknown release without altering state. Use explicit synchronization and a bounded worker harness; no network, external state or untrusted thread code. Choose a contract for error type and ownership. A sequential test first verifies behavior; a controlled concurrent test exercises two grants, then controlled release. For an async extension (required only after the bridge is understood), write a cooperative task using a gate and ensure its owned grant is released when cancelled after acquisition. Use `asyncio.Event` for the async gate, not a `threading.Event.wait()` inside the loop.

**Cases:** capacity reached, two distinct successful IDs, third rejected, duplicate release rejected, final remaining 2 after both releases; one worker raising after acquisition must release in cleanup; timeout while awaiting a result does not count as release; cancellation after entry leads to cleanup and terminal task. Assert `remaining + active_count == capacity` at synchronized observation points; exact worker order only if specified. **Hints:** (1) write a state-transition table and independently compute invariant; (2) separate lock-protected state from waiting on external events; (3) require all worker outcomes, release gate in finally, use independent watchdog. Do not intentionally create an unbounded deadlock; abort a controlled barrier to test failure handling. **Acceptance:** document lock ownership, finite waits, evidence of result/exception and cleanup, negative control for double release or missing cleanup, no resource leakage in exercised paths; explain untested schedules and cross-process limitations. Do not claim comprehensive deadlock freedom.

## 15. AI-assisted coding verification and module/stage project integration

### 15.1 Independent verification workflow

AI can assist after you have attempted the contract, oracle and minimal implementation. Ask for critique of hidden inputs, mistaken clock domain, unit conversions, retry classifications, missing failure paths, dangerous patches, and worker ownership. Require a diff and the reason for each change; do not accept a claimed test run without actual output. Inspect tests separately from production code. A plausible AI-written test may mock the method under test, rewrite expected values to match an incorrect implementation, freeze the watchdog clock, increase every timeout, ignore a future, silence an exception, use a shared RNG or remove a required test. All can create misleading green evidence.

Use the following review sequence:

1. Before AI assistance, write the expiry equality, selected retry trace, random index mapping and quota invariant independently. Save your original test inventory and requirement table.
2. Review generated code line by line: identify which clock each function uses, units, where calls are evaluated, what happens on exception/equality/oversleep, who owns the generator and locks, and how each worker stops. Check `finally` paths. Reject unbounded waits, broad global patches or unsafe dependency installation.
3. Run tests using the intended interpreter and guarded harness. Preserve failure status, output and expected/actual distinction. Check collection and unexpected skips, xfail, deselection and warning suppressions. Do not accept extra sleeps or reruns as fixes without root-cause evidence.
4. Use the controlled negative checks in §10 and an independently written holdout case not supplied to the generator. If the generated code still passes a deliberately wrong implementation, improve the oracle rather than inflate coverage. Make an independent change to a requirement and defend it without AI.
5. Record what AI changed, which claims were actually verified, which remain unverified, and how you would debug them yourself. Never paste secrets, production traces or private source into unapproved AI tools.

### 15.2 Project transfer

The module's `Projects/01-regression-property-and-failure-test-suite.md` will integrate verification techniques according to actual risk. Reuse the time-policy trace and deterministic fixture architecture; add a scripted transient failure and exact deadline boundary if the project retries reads. Use a local RNG or explicit scripted dependency if selection is relevant. Apply controlled worker interleavings only when the project has real concurrent behavior; do not introduce threads merely to tick a checklist. Keep the watchdog outside fake time. Preserve independently calculated business assertions in addition to snapshots, coverage and mutation results. The project owns full acceptance and later file lessons own fuzzing, properties, contract tests, runtime matrix and CI gates; this topic does not pre-approve those activities.

| Stage-level project | Relevant transfer | Example evidence |
|---|---|---|
| 03-data-quality-and-transformation-pipeline | Reproducible data fixtures / deterministic selection | Fixture version, selected IDs and independent output assertion |
| 04-rule-based-risk-review-engine | Controlled expiry/time windows if required | Aware UTC boundary table and explicit rejection tests |
| 07-concurrent-api-data-collector | Retry deadlines, local simulated responses, worker cleanup | Per-attempt timeline, failure classification, invariant and bounded worker outcome |
| 09-plugin-based-task-execution-engine | Controlled task order and cooperative cleanup | Task ownership, exception propagation, no missing results on supported paths |
| 10-production-python-application | Deterministic configuration and failure-recovery verification | Repeatable commands, versioned evidence, unresolved environment limitations |

These are proposed applications, not modifications to stage projects or guarantees about their actual requirements. Use their approved project specifications when available.

### 15.3 Completion evidence template for this lesson

Record the following in your learner notes (do not commit secrets or uncontrolled log dumps). Use the approved shared evidence template if available; this is a lesson-specific fallback.

```text
Lesson: M20.07
Learner / date / revision:
Python implementation/version, OS, pytest/version and dependencies:
Lab directory and intended test inventory:
Exact commands and exit status (each run, including failures):
Requirement and hand-derived expected values:
Time: clock domain, units, absolute expiry, budget, attempts, delays:
Random: generator type, seed, inputs, order, scripted choices:
Concurrency: worker count, barrier/event checkpoint, expected invariant:
Worker outcome, timeout/cancellation and cleanup evidence:
Expected vs observed result (never substitute expected for actual):
Negative control: original failure, reason, minimal correction, rerun:
Test count, errors, skipped/deselected/xfailed cases:
Static checks / dependency checks / optional tools actually run:
Security and resource limits, isolation and cleanup:
Independent exercise / holdout evidence and own explanation:
AI assistance and verification (if any):
Known limitations, untested schedules/platforms, outstanding blockers:
Learner disposition: NOT ASSESSED / NEEDS REWORK / READY FOR REVIEW
```

## 16. Knowledge assessment and mastery verification

### 16.1 Retrieval and reasoning questions (answer before consulting examples)

1. Define deterministic behavior and flaky tests. Can correct nondeterministic behavior produce different valid outputs? Give a contract example.
2. Distinguish absolute expiry from a process-local TTL. Which clock and units should each use, and why?
3. If wall time moves backward 3,600 seconds while monotonic elapsed time is 2 seconds, why is a wall-time subtraction unreliable for an elapsed timeout?
4. Convert 250 ms into seconds and ns. What error arises from adding the wrong unit directly to `monotonic_ns()`?
5. Why should aware datetimes be converted to UTC for an absolute instant comparison? What are the risks of naive datetimes and timezone fold/gap assumptions?
6. Explain why `clock=datetime.now(UTC)` is not clock injection. How does a stored callable default differ from an evaluated value?
7. Distinguish a per-attempt timeout from an overall deadline. Why might rejecting a late result fail to protect external side effects?
8. Compute the start times in §3.4 for delays 0 and 50 ms instead of 100 and 200 ms. Which assertions should change, and which remain the same?
9. Why must fake sleep advance the fake elapsed clock or be paired with explicit advancement? Why is an attempt cap needed even with a deadline?
10. Which transient and permanent error paths in the lab retry, and what occurs at exact deadline equality?
11. Explain how a PRNG seed and draw order affect output. Why is an exact seeded sequence not a universal cross-version guarantee?
12. Why does checking two identical seeded runs fail to establish the correctness of sorting or selection? Design a scripted oracle.
13. How can two threads consume a shared generator in different orders even if its operations are thread-safe? Why is a seed not scheduler control?
14. Explain why `secrets` is preferable for actual tokens and why deterministic test seeds must not become production credentials.
15. Draw the stale-read interleaving for capacity 1. Why does `remaining == 0` alone fail to detect double acceptance?
16. Compare Event, Barrier and Lock. Why must the start barrier be outside the quota's critical section?
17. What does `Future.result(timeout)` do on timeout or worker exception? Why does a timed-out future not prove cleanup?
18. Distinguish thread future timeout from `asyncio.wait_for` timeout. How does task cancellation relate to `finally`, and why might waiting exceed the nominal limit?
19. Why can executor context exit wait indefinitely despite finite future timeouts? What is the scope and limitation of the separate process watchdog?
20. Given ten successful concurrent tests under one runtime, explain what evidence you actually have, which schedules remain untested, and how you would investigate a failure rather than conceal it.

Answer in your own words, using diagrams, hand calculations and one counterexample where appropriate. Do not simply copy code comments as answers. For Q8, derive the schedule independently before running a modified script. For Q15–19, explain the ownership and wait relationships aloud without AI. The assessment expects reasoning, not memorization of a framework's entire API. Re-read the relevant sections if you cannot justify the answer.

### 16.2 Proposed mastery gates

| Gate | Required learner evidence | Remediation if missing |
|---|---|---|
| G1 — Clock domains | Explain wall vs monotonic; compute units and expiry equality; show naive rejection | Revisit M14 time and §§3, 5 |
| G2 — Time policy | Independent trace matches actual deterministic retry tests; verify permanent, attempt-cap, deadline/oversleep/late-return cases | Revisit M18.09 and fake clock state; write changed trace without copying |
| G3 — Random dependency | Scripted index oracle plus local seed replay, invalid input and no global-state change | Revisit §4, draw-state and fixture isolation |
| G4 — Shared-state reasoning | Unsafe diagnostic observed and explained; correct quota invariant cases, selected schedule and lock boundary defended | Revisit M19 bridge; draw read/update schedule |
| G5 — Bounded worker/task evidence | Worker exception surfaced; result timeout distinguished from cancellation; gate release, broken barrier and task cleanup exercised | Revisit §§8–9; inspect ownership and wait graph |
| G6 — Regression sensitivity | At least three meaningful deliberate defects including one time and one concurrency/cleanup defect; restore originals, full suite green; do not weaken oracle | Revisit M20.02 and §10; examine failure reason, not only exit code |
| G7 — Independent implementation | Complete all four exercises (task extension only after prerequisite bridge); demonstrate a new holdout case and defend changed code without AI | Remediate failed contracts; no copying full solution |
| G8 — Engineering evidence and limitations | Versioned commands/results, test inventory, resource bounds, known untested schedules/platforms, no unsafe operations; explain trade-offs and residual risk | Revisit §11–15; record blocked checks explicitly |

Use all applicable gates, not a numerical average that hides a critical failure. A learner who has only run the supplied tests is not yet demonstrating independent mastery. A successful author example does not establish learner completion. Mark required evidence blocked when prerequisites/tools are unavailable, or needs rework if a mandatory assertion fails; remediate and repeat. The optional time-freezing tool is an awareness exercise and is not a mandatory installed dependency for the core mastery path. Formal module completion belongs to the module completion gate and applicable shared standards; the lesson's proposed gates do not override them.

## 17. Summary and subsequent learning progression

- Treat clocks, random generators, environment and scheduling as explicit inputs where relevant.
- Use wall time for absolute instants; monotonic time for elapsed budgets. Check units and equality, and inject both the time reader and advancing sleeper for policy tests.
- Use local seeded randomness for replay, scripted draws for independent correctness assertions and cryptographic randomness for real security-sensitive values. Record input order and versions; seed does not control scheduling.
- Exercise real synchronization with explicit Event/Barrier checkpoints; keep the critical section coherent, assert meaningful invariants and do not assume a particular winner.
- Collect every relevant worker result; handle timeouts, cooperative release/cancellation and cleanup. A finite wait is not necessarily a finite worker lifetime. Keep an independent real-time process watchdog for local bounded labs.
- Preserve negative evidence and investigate failures. Finite green runs do not establish all interleavings or deadlock freedom. Reuse M20.01–06 verification practices and preserve independent learner judgment.

**Next scheduled lesson:** `../SC04-Fuzzing-Properties-and-Contract-Testing/09-fuzzing-basics.md` — explores input spaces under controlled, bounded conditions and builds on deterministic reproduction, seeds, failure evidence and independent contracts. M20.10 later develops property-based testing with Hypothesis; M20.11 develops contract tests and deterministic fixture data. Do not move on until you have attempted the required practice and documented any blockers.
