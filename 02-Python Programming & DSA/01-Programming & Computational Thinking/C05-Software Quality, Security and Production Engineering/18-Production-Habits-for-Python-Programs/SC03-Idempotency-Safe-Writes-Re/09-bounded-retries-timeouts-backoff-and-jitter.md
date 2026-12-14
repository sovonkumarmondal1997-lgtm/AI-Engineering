# Bounded Retries, Timeouts, Backoff and Jitter

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C05-Software Quality, Security and Production Engineering  
**Module:** 18-Production-Habits-for-Python-Programs  
**Subcategory:** SC03-Idempotency-Safe-Writes-Retries-and-Recovery  
**Lesson:** 18.09 — scheduled file 08/18; category position 42/69 in the supplied schedule.  
**Baseline:** Python 3.13, standard library, pytest, isolated offline workspace.  
**Level:** Foundation to intermediate, with production-oriented design reasoning.

---

## 1. Purpose and learning outcomes

Imagine a Python batch program that retrieves an inventory summary before publishing a report. The report service is temporarily overloaded. A single failed request need not mean the entire job must fail, but sending the same request continuously can worsen the overload. If instead the request commits a receipt, a lost response creates an additional problem: the receipt might already exist. A retry could duplicate it. The reliable solution is not to keep trying until something works; it is to decide whether another attempt is safe, how much time and capacity the application can spend, and what to do when the attempt budget is exhausted.

In Lesson 18.04, you learned to make a local operation safe to repeat by persisting its identity and effect transactionally. Lesson 18.05 distinguished an atomic publication from its durability and showed why a replacement error may leave an uncertain state. This lesson adds a **bounded retry policy** around an eligible operation. It also connects the configuration, failure contracts and observability concepts in SC01–02 to operational decisions.

After completing this lesson, you should independently be able to:

- Classify a failure as transient, permanent or unknown, separately from whether the operation is safe to replay.
- Explain connect, read, write, pool and operation timeouts; implement a total elapsed-time deadline using a monotonic clock.
- Calculate fixed delays, capped exponential delays, full jitter, total attempt and elapsed-time budgets, and retry amplification.
- Respect a server's retry hint without waiting beyond the caller's budget or retrying earlier than requested.
- Implement a small synchronous retry wrapper with explicit policy validation, bounded attempts, decreasing operation allowances, cancellation checks and meaningful terminal failures.
- Verify exact attempt counts, wait schedules, deadline boundaries, exception propagation and replay safety using deterministic test doubles.
- Recognize the limits of synchronous cancellation, timeout settings, retry safety, resource budgets and local test evidence.
- Design a retry strategy that exposes useful operational evidence and supports a safe escalation or recovery procedure.

**Scope:** One synchronous Python retry controller, a synthetic local dependency, and conceptual HTTP integration. No real network requests, cloud services, credentials, SDK configuration or distributed infrastructure are required. Async cancellation, distributed retry quotas, circuit-breaker platforms, orchestration and fleet-wide recovery belong to later modules and disciplines. This is a learning component, not a hardened enterprise client.

## 2. Prerequisites and study procedure

| Knowledge | Why needed | Readiness check |
|---|---|---|
| Computer Fundamentals: processes, clocks, scheduling, networks | Understand waiting and dependency failures | Explain why a socket wait and CPU calculation are different. |
| M06 exceptions and resource cleanup | Preserve failures and release resources | Explain `raise ... from exc`, `finally`, and why `KeyboardInterrupt` is not an ordinary `Exception`. |
| M07 CLI and M18.03 exit contracts | Expose terminal failure correctly | Distinguish stdout results from stderr diagnostics. |
| M09 tests, fixtures, parametrization | Verify schedule and failure paths | Write an exception assertion that cannot pass because setup failed. |
| M10 dataclasses; M11 typing; M16 dependency boundaries | Separate a policy from a dependency | Explain why a callable can be passed as a parameter. |
| M14 clocks and HTTP clients | Interpret elapsed time and phase timeouts | Explain why subtracting wall-clock timestamps can be unreliable. |
| M17 input validation, SSRF and secret protection | Normalize dependency errors safely | Explain why an untrusted header is not an instruction to execute. |
| 18.01/03/12, 18.02/10 | Validate policy and observe outcomes | Define a bounded numeric setting and one safe event schema. |
| 18.04/05 | Determine replay safety and uncertain effects | Explain why a lost acknowledgement or failed replacement cannot be assumed to mean no effect. |

If you cannot answer a readiness question, revise the owning lesson before proceeding. You need introductory HTTP knowledge; you do not need to deploy a server. Work in this order: classify cases by hand, calculate the schedules, run the guided demo, trace the wrapper, execute the tests, introduce a controlled defect, solve the independent exercises, then defend a new policy without AI assistance.

## 3. Failure taxonomy and replay decisions

### 3.1 Fundamental vocabulary

An **attempt** is one invocation of a dependency operation. A **retry** is a later attempt for the same logical operation following a failure. Four maximum attempts means one initial attempt plus at most three retries; a successful first attempt consumes no retry. A **transient** failure may disappear without changing the request, configuration or code. A **permanent** failure (relative to the current request and configuration) needs a corrective change before a new attempt can be meaningful. An **unknown** failure has insufficient evidence to classify. The word permanent does not mean a condition lasts forever; it means repeating the same work immediately is not the right remedy.

A **retryable failure** is an error that an explicit dependency contract classifies as potentially recoverable through a later attempt. A **replay-safe operation** can be attempted again under the relevant conditions without unacceptable effects. These are independent decisions. A network timeout can be transient while a payment creation request is unsafe to replay. A read-only request may be replay-safe while an invalid credential makes its failure non-retryable.

### 3.2 Use two gates, not one

```text
Failure observed
       |
       v
Is failure explicitly retry-eligible? ---- no ---> propagate / investigate
       | yes
       v
Is replay safe for this operation? ------- no ---> reconcile / escalate
       | yes
       v
Is caller still active, with capacity,
attempts and elapsed time remaining? ----- no ---> terminal outcome
       | yes
       v
Wait according to policy, then recheck all start conditions
       |
       v
Attempt again with same logical identity and reduced time allowance
```

| Observed condition | Possible classification | Appropriate first decision |
|---|---|---|
| Dependency explicitly reports temporary overload | Transient candidate | Retry a safe operation within quota and deadline. |
| Connection/read timeout | Transient candidate, effect may be uncertain | Check operation semantics; distinguish pre-effect evidence from missing response. |
| Service quota exhausted for this billing period | Not automatically transient | Defer or fix quota rather than repeatedly consume capacity. |
| Invalid input, malformed schema | Permanent for this request | Correct data; do not retry. |
| Authentication/authorization failure | Permanent until authorized remediation | Stop; refresh credentials only via a separately defined contract. |
| TLS certificate verification fails | Security/configuration issue | Diagnose; never disable certificate checks to make retries succeed. |
| Missing mandatory configuration, incompatible protocol | Permanent | Fail startup or correct dependency. |
| Database lock contention | Potentially transient | Roll back/release resources first; retry only a replay-safe transaction with bounded wait. |
| Disk full or destination permission error | Usually needs operational action | Stop writing; preserve prior state and address capacity/access. |
| Unclassified exception or programming bug | Unknown / defect | Propagate to error boundary; investigate. |

Do not build a generic list of all exceptions to retry. A `TimeoutError` may come from a different internal layer; a broad `except Exception` hides type errors, invalid assumptions and programming defects. Normalize a small, explicit set of failures at the dependency adapter. Preserve useful restricted diagnostic causes while returning only safe error codes at the public boundary.

### 3.3 Why a lost response matters

```text
Client sends logical receipt job J -----> Service
                                         stores receipt + marker J
Client waits <-------------------------- response lost
Client timeout
```

Three states may look identical to the client: the request was never processed; processing is still in progress; processing completed but the response was lost. The client alone cannot distinguish them by observing a timeout. If a replay of J finds the same persisted identity and equivalent payload and returns the prior result without a second effect, retrying J may be appropriate. If the service has no such contract, querying authoritative status or escalating for reconciliation is safer than issuing a new creation request.

Use the same operation key and same intended payload throughout retries. Never generate a fresh idempotency key after an ambiguous failure. An execution/run ID can change for a new job execution, while the durable business operation ID must remain stable for the same intent. An idempotency key is not magic: server-side atomicity, request binding, retention, tenant/authorization scope and reconciliation are necessary. Lesson 18.04 demonstrated a local solution; its guarantees do not automatically apply to an external service or to file publication.

A GET-like retrieval is normally read-only according to its documented semantics; repeated retrieval can still cost money, change logs or encounter changing data. HTTP defines PUT, DELETE and safe methods as idempotent in intended effect, not necessarily identical response bytes or absence of all secondary effects. POST is not generally safe to replay solely because the client supplies a header. For any mutating API, check its own documented contract. Never infer replay safety from the method name alone when the actual behavior differs.

### 3.4 Practice: classify before coding

Predict the decision in each situation: (a) read-only report returns 503; (b) new receipt request times out with no deduplication; (c) known receipt key is reused with a changed amount; (d) model endpoint returns a credential error; (e) derived file replacement reports an ambiguous outcome. Write failure category, replay safety, missing evidence, and next action. Do not implement retry code until you can justify these decisions independently.

## 4. Timeouts, clocks and elapsed-time deadlines

### 4.1 Timeouts are contracts at specific boundaries

A timeout is a configured limit on waiting for a particular operation or phase. It is not proof that the dependency stopped working. A deadline is an absolute point on the relevant clock beyond which the caller no longer accepts further work or timely results. A **time budget** is the duration available before that deadline.

Consider a client acquiring a pooled connection, connecting, sending a request, waiting for data chunks and parsing the result:

| Timeout kind | Resource or phase bounded | What it does not establish |
|---|---|---|
| Pool acquisition | Waiting for an available connection | A limit on the eventual whole request. |
| Connection | Establishing a connection under the client's contract | Completion of request processing. Exact DNS/TLS coverage depends on library and platform. |
| Write | Sending data or chunks | Whether the receiver applied the request. |
| Read | Waiting for data, often each incoming chunk | Total streaming time; many chunks can each arrive within the limit. |
| Whole operation | End-to-end attempt, if the adapter actually implements it | Cancellation or rollback of work already submitted to another process. |
| Overall deadline | All attempts, local overhead and waits inside a retry controller | A forced stop of synchronous code that ignores its timeout. |

For example, an HTTPX `Timeout` supports distinct connect, read, write and pool limits. Setting all to two seconds is **not** a guarantee that a complete request takes at most two seconds; repeated chunk waits and multiple phases can extend total time. A streaming response also needs a byte limit, parsing budget and proper closure. This lesson uses a synthetic dependency with a whole-attempt allowance. A real adapter must implement or document that allowance separately; do not pass an allowance to a library's phase timeout and claim equivalent behavior.

### 4.2 Choose the correct clock

Use `time.monotonic()` to determine elapsed time and remaining budget. Its reference point is not a calendar timestamp; differences between readings are meaningful, and updates to the system wall clock do not move it backwards. `time.time()` or an aware UTC `datetime` is suitable for event timestamps and interpreting a server's HTTP-date; it is not the elapsed retry clock. A timezone-aware date avoids confusing local time with UTC. A monotonic deadline should not be persisted and reused after an arbitrary restart or compared to values from a different machine. Sleep can overshoot due to scheduling; the controller must recheck the clock after a wait. Platform-specific suspend behavior also needs review for long-running systems.

Define at controller entry:

```text
start = monotonic()
D = start + total_budget_s
R(t) = D - monotonic()
allowance = min(per_attempt_limit_s, R(t))
```

If remaining time is below a configured minimum useful attempt budget, stop instead of starting another almost-certain failure. After choosing a wait `w`, require `R - w >= minimum_attempt_budget`; do not spend all remaining time sleeping. Check again immediately before each attempt. In our lab, a result at or after `D` is considered late; an attempt returning after its allowance but before `D` violates the adapter contract. Neither case is automatically retried. Real policy can choose a different late-result rule, but must explicitly account for effects and communicate its choice.

### 4.3 Worked deadline calculation

Let total budget = 5 s, per-attempt limit = 2 s, minimum useful attempt = 0.25 s. A virtual clock starts at 100.00 s, so `D = 105.00`.

| Stage | Clock (s) | Remaining (s) | Decision |
|---|---:|---:|---|
| Start attempt 1 | 100.00 | 5.00 | Pass allowance 2.00. |
| Transient failure after 1.50 s | 101.50 | 3.50 | Delay 0.50 s is affordable. |
| Start attempt 2 | 102.00 | 3.00 | Pass allowance 2.00. |
| Transient failure after 1.75 s | 103.75 | 1.25 | Delay 1.00 s leaves 0.25 s. |
| Start attempt 3 | 104.75 | 0.25 | Pass allowance 0.25. |
| Success after 0.125 s | 104.875 | 0.125 | Accept result. |

If the second wait overshoots by 0.125 s, only 0.125 s remains and no third attempt is launched. If attempt 3 takes 0.25 s exactly, result reaches the deadline and is late under this policy. The numbers are constructed examples, not measured HTTP latencies.

### 4.4 Hard versus cooperative bounds

A synchronous Python function can block in native I/O or ignore the passed timeout. Our wrapper cannot regain control before the function returns. A separate worker thread with `future.result(timeout=...)` may stop waiting but not stop the running worker. A process can sometimes be terminated by a supervisor, yet external effects may still occur and cleanup may be incomplete. Async cancellation has its own cooperative semantics and is taught later. Never claim a hard wall-clock guarantee from a `while` loop with `time.monotonic()` alone. Set actual dependency timeouts, release owned resources in `finally` or context managers, and design independent reconciliation for side effects.

## 5. Delay strategies, jitter and retry budgets

### 5.1 Fixed delay and exponential backoff

Backoff is the delay between attempts. Fixed delay uses a constant `b`. Capped exponential backoff doubles a base delay after each eligible failure until a ceiling `c`. Index `k=0` means the wait after failure of attempt 1, not after attempt 0. Define:

```text
fixed:       w_k = b
exponential: u_k = min(c, b * 2^k)
full jitter: w_k is a uniform random draw from [0, u_k]
```

Let `max_attempts = 6`, `b = 0.5 s`, `c = 2 s`.

| Failed attempt | k | b × 2^k (s) | Capped delay (s) | Example full-jitter sample (s) |
|---:|---:|---:|---:|---:|
| 1 | 0 | 0.5 | 0.5 | 0.25 |
| 2 | 1 | 1 | 1 | 0.75 |
| 3 | 2 | 2 | 2 | 0.5 |
| 4 | 3 | 4 | 2 | 1.5 |
| 5 | 4 | 8 | 2 | 1 |
| 6 | — | — | No wait | No wait |

Fixed total sleep = `5 × 0.5 = 2.5 s`. Capped exponential total = `0.5 + 1 + 2 + 2 + 2 = 7.5 s`. Example jitter total = `0.25 + 0.75 + 0.5 + 1.5 + 1 = 4 s`. The expected sum of all five draws, if all five waits occur without truncation or server hints, is `0.25 + 0.5 + 1 + 1 + 1 = 3.75 s`. This follows from the midpoint mean of a uniform distribution. In real workloads, early success, hints and budget termination change this expectation. Full jitter permits zero delay; the attempt limit still prevents an infinite immediate loop. An equal-jitter alternative uses `u_k/2 + U(0,u_k/2)`, giving a positive minimum, larger mean and a different spread. Do not assume one algorithm is universally optimal.

Without an overall deadline, six attempts each lasting up to 2 seconds and capped backoff could consume `6 × 2 + 7.5 = 19.5 s` plus overhead, assuming the operations obey their allowances and ignoring hints. A total budget of 8 s reduces how many attempts can fit; it does not increase the attempt count. Sleep itself is not free: a waiting thread, request context or task may still occupy capacity.

### 5.2 Why jitter helps

If 1,000 clients encounter the same overload and each waits exactly 1 second, most can return near the same time. This repeated synchronization can create bursts. Increasing the fixed delay changes the gap but may preserve the burst. Randomized delay disperses some of those requests across a window:

```text
No jitter:   failure at t=0       many retries at t=1        many at t=3
             ||||||               ||||||                     ||||||
Full jitter: failure at t=0    | |  | ||  |     |  |  |  |     |  |
```

Jitter is a statistical mitigation, not guaranteed smoothing. Independent samples matter; giving all processes the same fixed random seed can recreate alignment. A seeded or injected generator is excellent for deterministic tests but should not be deliberately synchronized across production workers. Cryptographic randomness is not required for ordinary jitter; jitter is not an authentication mechanism. Full jitter cannot solve persistent overload; use concurrency limits, retry quotas, admission control and escalation as appropriate.

### 5.3 Retry amplification and resource consumption

Imagine three layers: an application tries a logical request three times, its SDK tries each of those three times, and a downstream component tries each SDK request three times. Worst-case downstream calls = `3 × 3 × 3 = 27` per logical request, not nine. For 100 such logical requests the upper bound becomes 2,700 downstream calls; the count assumes all layers exhaust their attempts. If each layer specifies "3 retries" rather than "3 attempts", the upper bound is `4^3 = 64`. Re-read provider and SDK semantics.

A retry budget can mean a per-operation maximum count/time (our implementation), or a shared allowance across many operations (later platform design). For illustration, 1,000 new requests/minute with a shared budget of at most 100 extra attempts/minute permits at most 1,100 calls/minute at that layer, ignoring prior-window carryover. A token bucket would need a well-defined refill, burst size, concurrency and accounting contract; our wrapper does not implement that. Prefer a single retry owner for a dependency; inspect SDK, HTTP transport, caller, proxy, scheduler and message consumer behavior to avoid stacked policies. If a dependency remains unhealthy, escalating or temporarily refusing work may be better than retrying.

Engineering selection is driven by latency requirements, operation cost, dependency capacity, failure evidence, provider hints and idempotency, not a default number copied from a tutorial. A user-facing request and a durable background job can have different budgets. A job may be durably rescheduled after its current budget expires; that is a new authorized execution of the same logical operation, not an unbounded sleep loop or a license to bypass a retry budget.

### 5.4 HTTP Retry-After and safe delay composition

`Retry-After` may represent a nonnegative number of seconds or an HTTP-date. It commonly appears with 503 and may accompany 429. The lab chooses `max(local_delay, server_hint)` as a conservative minimum wait. For local delay 0.5 s and hint 3 s, wait at least 3 s if enough budget remains. The local backoff cap is not a cap on the server's requested minimum. If the remaining budget is 2 s, stop/defer rather than clipping the hint to 2 s and retrying early. If a hint dominates every client's local jitter, extra bounded spreading *above* the minimum may be useful, subject to the total deadline.

An HTTP-date must be interpreted relative to an aware wall clock and then converted to a duration; wait on the monotonic budget. A past date produces zero additional wait under this lab policy. Clock skew can make a date-based delay inaccurate. The synthetic adapter accepts the canonical IMF-fixdate form and ASCII integer seconds; it intentionally rejects legacy HTTP-date forms (which general HTTP recipients are expected to accept), malformed, oversized or non-ASCII values. This is a fail-closed teaching subset, not a complete HTTP implementation. A real client's header parser also needs duplicate-field handling, upstream header-size limits, protocol validation and clock-skew policy. Never parse a hint by evaluating arbitrary text. Do not log raw headers or give an untrusted dependency unrestricted control over application waiting.

## 6. Design a small retry controller

### 6.1 Architecture and ownership

```text
Validated policy (SC01)          Stable job identity / replay contract (18.04)
          |                                   |
          +--------------+--------------------+
                         v
                 retry controller
                 /    |      |   \
           clock     wait   RNG  cancellation flag
                         |
               bounded operation(allowance_s)
                         |
                 dependency adapter
          [normalize errors, close owned resources]
                         |
             synthetic dependency / real client later
                         |
             result OR terminal failure -> CLI / caller
```

The controller owns attempt counting, waiting and deadline decisions. The adapter owns request semantics, actual timeouts, mapping provider-specific failures and releasing per-attempt resources. The caller owns validation, logical identity, safe replay authorization, business result validation and escalation. The adapter must not contain another retry loop without explicit shared accounting. It must not hold a database transaction, a connection slot or a lock while the controller waits. The controller's injected clock, wait, random sampler and cancellation callback are trusted internal dependencies, not user-supplied code or agent tools.

### 6.2 Behavioral contract for the guided lab

| ID | Requirement / independent oracle |
|---|---|
| R01 | Validated immutable policy; integer attempts 1–20, positive durations at most 3,600 s, base ≤ cap, minimum ≤ both attempt and total budget. Reject booleans, NaN, infinity and malformed values. |
| R02 | Success returns the adapter's result, including falsey values. Only explicitly normalized `RetryableFailure` is caught; permanent and unexpected errors propagate. |
| R03 | Default replay safety is NEVER. READ_ONLY or IDEMPOTENT is an explicit trusted caller assertion backed by the actual operation contract. |
| R04 | Total attempts ≤ max attempts; no sleep after success, terminal failure, cancellation or final failed attempt. |
| R05 | Start only if remaining ≥ minimum; pass min(attempt limit, remaining); late or overrunning results are terminal; recheck after wait. |
| R06 | Fixed, capped exponential and full jitter schedules, all in seconds; server hints are a floor, never silently shortened; stop if insufficient remaining budget. |
| R07 | Cooperative cancellation before attempts, after returned operations and before/during wait. `KeyboardInterrupt` and `SystemExit` are not swallowed. |
| R08 | Terminal `RetryStopped` exposes reason and attempts, chains last normalized transient error when present; no automatic raw traceback in demo. |
| R09 | Synthetic HTTP response policy: status 200 success; 429/502/503/504 transient candidates; all others stop. Retry hint parser is bounded and fail-closed. |
| R10 | Offline scripted adapter and fake time, deterministic tests; no network, real secret or production side effect. |

Preconditions: the caller provides a valid policy, a monotonic clock, reliable cancellation state and an operation that accepts a positive time allowance. `wait(seconds)` waits at least that duration unless it signals cancellation by returning `True`. A returned success is accepted only before the total deadline and without exceeding the per-attempt allowance (exact equality allowed for the latter unless the total deadline is reached). Ordinary permanent or unexpected exceptions are propagated as they arrive; they are not reclassified as deadline failures. A cancellation or late result is not a statement that a business effect was rolled back. The error reason describes the controller decision, not the authoritative external state.

The policy's numeric upper bounds are instructional constraints, not standards. The retry hint may be much larger than the local cap, but an unaffordable hint stops the controller without a wait. Full jitter draws must stay within the computed interval. The `assert` in the wrapper checks an internal control-flow invariant only; policy validation remains explicit even with optimized Python execution.

## 7. Guided lab — bounded offline report fetch

### 7.1 Setup, purpose and safety

**Difficulty:** intermediate. Implement the policy and a deterministic fake report service. Input is a scripted response sequence (status and optional retry hint), not actual URLs or credentials. Output is a synthetic JSON summary and safe diagnostic evidence. The demo returns 0 on success and 1 on known operational failure. Policy configuration is constructed from trusted constants; integrating configuration from environment/TOML and mapping invalid startup to exit 2 is an independent exercise using SC01.

Create a new private scratch directory outside the curriculum tree. The following files are temporary learner artifacts, not additional curriculum entries:

```text
retry-lab/
    retry_policy.py
    demo_retry.py
    test_retry_policy.py
```

Use an existing reviewed Python 3.13 virtual environment with pytest (the development baseline is pytest 9.0.2). If you need an environment, use M08's reviewed dependency setup; select the interpreter explicitly, review the package source and lock before installation. Record `python --version` and `python -m pytest --version`. No HTTP package is required. No network calls, real credentials, file mutations, database changes or real sleeps are needed in the demo. Keep the lab bounded; do not reproduce overload by attacking a server or launching many clients.

### 7.2 Complete implementation: `retry_policy.py`

Copy the following code exactly before making variations. Predict the order of decisions before executing.


```python
"""Bounded synchronous retries for a trusted adapter; no network I/O."""
from collections.abc import Callable
from dataclasses import dataclass
from datetime import datetime, timezone
from email.utils import format_datetime, parsedate_to_datetime
from enum import Enum
import random
from threading import Event
from time import monotonic
from typing import TypeVar

T = TypeVar("T")


class ReplaySafety(Enum):
    NEVER = "never"
    READ_ONLY = "read_only"
    IDEMPOTENT = "idempotent"


class TransientReason(Enum):
    TIMEOUT = "timeout"
    THROTTLED = "throttled"
    UNAVAILABLE = "unavailable"


class PermanentFailure(Exception):
    """Adapter reported a failure not eligible for automatic retry."""


class RetryableFailure(Exception):
    """A normalized transient failure; not proof that no effect occurred."""

    def __init__(self, reason: TransientReason, retry_after_s: float = 0.0):
        if not isinstance(reason, TransientReason):
            raise ValueError("invalid transient reason")
        if (type(retry_after_s) not in (int, float)
                or not 0 <= retry_after_s <= 1e128):
            raise ValueError("invalid retry hint")
        self.reason = reason
        self.retry_after_s = float(retry_after_s)
        super().__init__(reason.value)


class RetryStopped(Exception):
    """Stable reason and attempt count for a terminal wrapper decision."""

    def __init__(self, reason: str, attempts: int):
        self.reason = reason
        self.attempts = attempts
        super().__init__(f"{reason}; attempts={attempts}")


@dataclass(frozen=True)
class RetryPolicy:
    max_attempts: int = 4       # includes first call
    total_s: float = 8.0
    attempt_s: float = 2.0
    base_s: float = 0.5
    cap_s: float = 2.0
    min_attempt_s: float = 0.125
    strategy: str = "full_jitter"

    def __post_init__(self) -> None:
        if type(self.max_attempts) is not int or not 1 <= self.max_attempts <= 20:
            raise ValueError("invalid max_attempts")
        for name in ("total_s", "attempt_s", "base_s", "cap_s", "min_attempt_s"):
            value = getattr(self, name)
            if type(value) not in (int, float) or not 0 < value <= 3600:
                raise ValueError(f"invalid {name}")
        if not self.min_attempt_s <= min(self.attempt_s, self.total_s):
            raise ValueError("invalid minimum attempt budget")
        if self.base_s > self.cap_s:
            raise ValueError("base exceeds cap")
        if self.strategy not in ("fixed", "exponential", "full_jitter"):
            raise ValueError("invalid strategy")

    def delay(self, failure_number: int,
              draw: Callable[[float, float], float]) -> float:
        if type(failure_number) is not int or not 1 <= failure_number < self.max_attempts:
            raise ValueError("invalid failure_number")
        if self.strategy == "fixed":
            return self.base_s
        ceiling = min(self.cap_s, self.base_s * 2 ** (failure_number - 1))
        if self.strategy == "exponential":
            return ceiling
        sampled = draw(0.0, ceiling)
        if type(sampled) not in (int, float) or not 0 <= sampled <= ceiling:
            raise ValueError("invalid jitter sample")
        return float(sampled)


def run_with_retry(
    operation: Callable[[float], T],
    policy: RetryPolicy,
    *,
    safety: ReplaySafety = ReplaySafety.NEVER,
    clock: Callable[[], float] = monotonic,
    wait: Callable[[float], bool] | None = None,
    cancelled: Callable[[], bool] = lambda: False,
    draw: Callable[[float, float], float] = random.uniform,
) -> T:
    """Operation must honor supplied budget and finish/raise with resources released.

    wait(seconds) must wait at least that duration unless it returns True for
    cancellation. clock must be monotonic; adapters and hooks are trusted code.
    This function cannot preempt an uncooperative synchronous operation.
    """
    if not isinstance(safety, ReplaySafety):
        raise ValueError("invalid replay safety")
    if wait is None:
        wait = Event().wait
    deadline = clock() + policy.total_s
    attempts = 0
    last: RetryableFailure | None = None

    def stop(reason: str) -> None:
        raise RetryStopped(reason, attempts) from last

    while attempts < policy.max_attempts:
        if cancelled():
            stop("cancelled")
        started = clock()
        remaining = deadline - started
        if remaining < policy.min_attempt_s:
            stop("deadline")
        allowance = min(policy.attempt_s, remaining)
        attempts += 1
        try:
            result = operation(allowance)
        except RetryableFailure as exc:
            last = exc
        else:
            # A late result is not timely success. It may still represent an effect.
            finished = clock()
            if cancelled():
                stop("cancelled")
            if finished >= deadline:
                stop("deadline")
            if finished - started > allowance:
                stop("adapter_overrun")
            return result

        # Only the explicit transient exception enters this branch.
        finished = clock()
        if cancelled():
            stop("cancelled")
        if finished >= deadline:
            stop("deadline")
        if finished - started > allowance:
            stop("adapter_overrun")
        if safety is ReplaySafety.NEVER:
            stop("unsafe_to_retry")
        if attempts >= policy.max_attempts:
            stop("attempt_limit")
        assert last is not None  # internal control-flow invariant, not input validation
        local_delay = policy.delay(attempts, draw)
        delay = max(local_delay, last.retry_after_s)
        # Re-read time after computing the delay. Never shorten a server hint.
        if cancelled():
            stop("cancelled")
        if deadline - clock() - delay < policy.min_attempt_s:
            stop("deadline")
        if wait(delay):
            stop("cancelled")
        # Loop rechecks cancellation and time after a possibly overshooting wait.

    raise RuntimeError("unreachable retry state")


def parse_retry_after(value: str | None, now: datetime) -> float:
    """Lab subset: nonnegative ASCII integer or canonical IMF-fixdate.

    Older HTTP date formats are deliberately unsupported; malformed or unsupported
    hints stop automatic retry rather than risk an early retry.
    """
    if value is None:
        return 0.0
    if (type(value) is not str or len(value) > 128
            or not value.isascii() or "\r" in value or "\n" in value):
        raise PermanentFailure("invalid_retry_after")
    value = value.strip(" \t")
    if value.isdigit():
        return float(int(value))
    if now.utcoffset() is None:
        raise ValueError("aware datetime required")
    try:
        target = parsedate_to_datetime(value)
        if target.utcoffset() is None:
            raise ValueError("missing zone")
        target = target.astimezone(timezone.utc)
        if format_datetime(target, usegmt=True) != value:
            raise ValueError("unsupported date format")
        return max(0.0, (target - now).total_seconds())
    except (ValueError, TypeError, OverflowError):
        raise PermanentFailure("invalid_retry_after") from None


def check_status(status: int, retry_after: str | None, now: datetime) -> None:
    """Synthetic report API contract, not a universal HTTP status policy."""
    if type(status) is not int or not 100 <= status <= 599:
        raise PermanentFailure("invalid_status")
    if status == 200:
        return
    if status in (429, 502, 503, 504):
        hint = parse_retry_after(retry_after, now)
        reason = (TransientReason.THROTTLED if status == 429
                  else TransientReason.UNAVAILABLE)
        raise RetryableFailure(reason, hint)
    raise PermanentFailure("nonretryable_status")
```

### 7.3 Walk through the code

`ReplaySafety` names the caller's explicit authorization to repeat the operation. The enum avoids accidental truthiness (the string `"never"` is truthy). `TransientReason` prevents a provider's arbitrary text from becoming a public error label. The normalized exception carries a bounded numeric retry hint; it does not prove the operation did not take effect. `PermanentFailure` is the synthetic adapter's terminal classification. `RetryStopped` is a controller-level failure and contains the decision and count; chaining preserves the last normalized cause for restricted diagnosis. When the controller stops after a later operation returns late, a chained error may describe the earlier observed transient failure, not the later operation's outcome.

The frozen dataclass uses `__post_init__` to reject invalid configuration before invocation. Type annotations help readers and checkers but do not validate runtime data, hence the explicit checks. `bool` is a subclass of `int`, so exact type checks prevent accidental acceptance of `True` as an attempt count or time. The finite range comparisons reject infinities and NaNs. The exponent cannot grow without bound because the failure index is constrained by a maximum of 20 attempts. The default draw uses Python's pseudo-random generator; inject a deterministic draw for testing. The default waiter is a private `Event.wait`, which blocks for the interval; a caller wanting interruptible waits should pass `wait=stop_event.wait` and `cancelled=stop_event.is_set` from the same event. The wrapper cannot atomically synchronize a cancellation signal with an arbitrary operation invocation; the adapter must cooperate during work.

The deadline is calculated once before the loop. Each iteration rechecks cancellation and remaining time before counting a call. `try` covers only the adapter operation. The `except RetryableFailure` block is narrow so that a defect in another component does not enter automatic retry. The `else` branch checks timing and cancellation before returning a result; returning `0`, an empty dictionary or `None` can be legitimate if the caller's result contract allows it. We do not use truthiness to detect success. The failure branch first checks time and cancellation; then authorization, attempt count, delay and remaining budget. Delay computation itself consumes elapsed time, so the clock is reread before waiting. After the wait, the next iteration checks time again. There is no sleep after the final attempt.

`parse_retry_after` is deliberately separated from the loop. The HTTP-date conversion uses a wall-clock instant; the resulting duration is compared against the monotonic deadline. Length limits and ASCII checks bound parsing work. The canonical date round-trip rejects ambiguous/unsupported formats. Extremely large integer hints are safely represented as floating seconds for this bounded policy; since the controller budget is at most one hour, they cannot cause an enormous sleep. The adapter expects one normalized header value, not a raw HTTP message. It never echoes that value. `check_status` is a fictional report service's error policy, not a universal provider rule: 500 is not retryable in this lab even though some real dependencies document selected 500 errors as transient.

### 7.4 Complete demo: `demo_retry.py`


```python
"""Offline demonstration: one synthetic 503 then success."""
from datetime import datetime, timezone
import json
import sys

from retry_policy import (
    PermanentFailure, ReplaySafety, RetryPolicy, RetryStopped,
    check_status, run_with_retry,
)


class FakeTime:
    def __init__(self):
        self.now = 0.0
        self.sleeps = []

    def clock(self):
        return self.now

    def wait(self, seconds):
        self.sleeps.append(seconds)
        self.now += seconds
        return False


def main() -> int:
    timer = FakeTime()
    policy = RetryPolicy()
    responses = iter([(503, "1"), (200, None)])
    attempts = 0
    now = datetime(2026, 1, 1, tzinfo=timezone.utc)

    def fetch(allowance: float) -> dict[str, int]:
        nonlocal attempts
        attempts += 1
        # Simulate bounded processing. No socket, no disk, no real sleep.
        timer.now += min(0.25, allowance)
        status, hint = next(responses)
        check_status(status, hint, now)
        return {"accepted_rows": 3}

    try:
        result = run_with_retry(fetch, policy, safety=ReplaySafety.READ_ONLY,
                                clock=timer.clock, wait=timer.wait,
                                draw=lambda low, high: high / 2)
    except RetryStopped as exc:
        print(f"retry_stopped reason={exc.reason} attempts={exc.attempts}", file=sys.stderr)
        return 1
    except PermanentFailure:
        print("report_unavailable", file=sys.stderr)
        return 1
    print(json.dumps(result, sort_keys=True))
    print(f"attempts={attempts} waits={timer.sleeps} simulated_elapsed_s={timer.now}",
          file=sys.stderr)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Run from the scratch directory:

```bash
python demo_retry.py
```

Expected stdout (business result):

```text
{"accepted_rows": 3}
```

Expected stderr (diagnostic):

```text
attempts=2 waits=[1.0] simulated_elapsed_s=1.5
```

The streams may be displayed in a different order by a terminal; inspect separately when required. Expected process status: 0. The elapsed number is virtual, not a benchmark.

| Event | Fake clock (s) | Explanation |
|---|---:|---|
| Enter retry wrapper | 0 | Deadline = 8 s; allowance = 2 s. |
| Attempt 1 returns 503 | 0.25 | Normalized unavailable failure with hint 1 s. |
| Draw local delay | 0.25 | Upper bound 0.5; injected midpoint gives 0.25. |
| Wait max(0.25, 1) | 1.25 | Fake wait advances clock by 1.0, no real sleep. |
| Attempt 2 returns 200 | 1.50 | Still within both budgets. |
| Return summary | 1.50 | No extra wait; stdout and stderr separate. |

Guided changes, one at a time, in a disposable copy of the demo: replace 503 with 401 and predict one attempt with no successful result; replace `"1"` with `"100"` and predict a deadline stop; keep 503 but remove the explicit replay authorization and predict `unsafe_to_retry`. Restore the original code before running the test suite. Do not make the iterator longer simply to hide a policy defect; an unexpected third invocation should reveal a problem.

## 8. Automated tests and independent verification

### 8.1 Test design before execution

Build expected values from the written contract, not by calling the implementation to compute its own oracle. Use exact binary-friendly fractions (0.125, 0.25, 0.5) where testing exact boundaries; for arbitrary floats use appropriate tolerances without hiding policy violations. The fake clock advances only when the scripted operation or fake wait advances it. The fake sampler returns a specified endpoint or midpoint, and the script records received allowances. This avoids flaky tests based on real sleep duration, scheduling or random outcomes. Test cancellation with an event set at a controlled point rather than competing real threads.

Test the public behavior, including absence of a later call. A test asserting only `pytest.raises` could pass after the wrapper already performed duplicate work; assert call counts, sleep lists, status, terminal reason and exact effect where appropriate. The synthetic receiver in the tests holds one in-memory effect keyed by operation ID. It is not persistent deduplication or proof of transactional correctness; Lesson 18.04 owns that requirement. No test should touch a real endpoint or use a real key. Resource release is tested by an adapter-owned fake resource list, not a mock that replaces the controller under test.

### 8.2 Complete test file: `test_retry_policy.py`


```python
from dataclasses import replace
from datetime import datetime, timezone
import subprocess
import sys
from threading import Event

import pytest

from demo_retry import FakeTime
from retry_policy import (
    PermanentFailure, ReplaySafety, RetryPolicy, RetryStopped, RetryableFailure,
    TransientReason, check_status, parse_retry_after, run_with_retry,
)

NOW = datetime(2026, 1, 1, tzinfo=timezone.utc)


def transient(hint=0):
    return RetryableFailure(TransientReason.TIMEOUT, hint)


class Script:
    """A real callable with scripted outcomes and observed attempt budgets."""
    def __init__(self, timer, steps):
        self.timer = timer
        self.steps = iter(steps)
        self.budgets = []

    def __call__(self, budget):
        self.budgets.append(budget)
        duration, outcome = next(self.steps)
        self.timer.now += duration
        if isinstance(outcome, BaseException):
            raise outcome
        return outcome


def invoke(script, timer, policy=RetryPolicy(), **overrides):
    options = dict(safety=ReplaySafety.READ_ONLY, clock=timer.clock,
                   wait=timer.wait, draw=lambda low, high: high / 2)
    options.update(overrides)
    return run_with_retry(script, policy, **options)


@pytest.mark.parametrize("changes", [
    {"max_attempts": True}, {"max_attempts": 0}, {"max_attempts": 21},
    {"max_attempts": 2.5}, {"total_s": float("nan")},
    {"attempt_s": float("inf")}, {"base_s": 0}, {"cap_s": -1},
    {"total_s": 3601}, {"attempt_s": "2"}, {"base_s": True},
    {"base_s": 3, "cap_s": 2}, {"min_attempt_s": 3},
    {"total_s": 0.0625}, {"strategy": "anything"},
])
def test_policy_rejects_invalid_values(changes):
    with pytest.raises(ValueError):
        replace(RetryPolicy(), **changes)


@pytest.mark.parametrize("strategy,expected", [
    ("fixed", [0.5, 0.5, 0.5, 0.5]),
    ("exponential", [0.5, 1.0, 2.0, 2.0]),
    ("full_jitter", [0.25, 0.5, 1.0, 1.0]),
])
def test_delay_schedule(strategy, expected):
    p = RetryPolicy(max_attempts=5, strategy=strategy)
    assert [p.delay(i, lambda a, b: b / 2) for i in range(1, 5)] == expected


@pytest.mark.parametrize("sample", [-0.01, 0.51, float("nan"), True])
def test_bad_jitter_sample(sample):
    with pytest.raises(ValueError, match="jitter"):
        RetryPolicy().delay(1, lambda a, b: sample)


@pytest.mark.parametrize("index", [0, 4, True])
def test_bad_failure_number(index):
    with pytest.raises(ValueError):
        RetryPolicy().delay(index, lambda a, b: a)


def test_first_success_no_sleep():
    t = FakeTime()
    op = Script(t, [(0.25, "ok")])
    assert invoke(op, t) == "ok"
    assert op.budgets == [2.0] and t.sleeps == []


def test_transient_then_success():
    t = FakeTime()
    op = Script(t, [(0.25, transient()), (0.25, transient()), (0.25, "ok")])
    assert invoke(op, t) == "ok"
    assert op.budgets == [2.0, 2.0, 2.0]
    assert t.sleeps == [0.25, 0.5]
    assert t.now == 1.5


@pytest.mark.parametrize("error", [PermanentFailure("bad request"), ValueError("bug"),
                                    TimeoutError("unclassified"), KeyboardInterrupt(),
                                    SystemExit(7)])
def test_unclassified_failures_propagate_without_retry(error):
    t = FakeTime()
    op = Script(t, [(0, error)])
    with pytest.raises(type(error)) as caught:
        invoke(op, t)
    assert caught.value is error
    assert op.budgets == [2.0] and t.sleeps == []


def test_default_denies_replay_even_after_transient():
    t = FakeTime()
    failure = transient()
    op = Script(t, [(0, failure)])
    with pytest.raises(RetryStopped) as caught:
        run_with_retry(op, RetryPolicy(), clock=t.clock, wait=t.wait)
    assert caught.value.reason == "unsafe_to_retry"
    assert caught.value.attempts == 1 and caught.value.__cause__ is failure
    assert len(op.budgets) == 1 and not t.sleeps


def test_invalid_safety_no_attempt():
    t = FakeTime()
    op = Script(t, [])
    with pytest.raises(ValueError, match="replay safety"):
        invoke(op, t, safety="read_only")
    assert not op.budgets


def test_exhaustion_preserves_last_cause():
    t = FakeTime()
    failures = [transient() for _ in range(4)]
    op = Script(t, [(0, e) for e in failures])
    with pytest.raises(RetryStopped) as caught:
        invoke(op, t)
    assert (caught.value.reason, caught.value.attempts) == ("attempt_limit", 4)
    assert caught.value.__cause__ is failures[-1]
    assert t.sleeps == [0.25, 0.5, 1.0] and len(op.budgets) == 4


def test_one_attempt_has_no_wait():
    t = FakeTime()
    op = Script(t, [(0, transient())])
    with pytest.raises(RetryStopped, match="attempt_limit"):
        invoke(op, t, RetryPolicy(max_attempts=1))
    assert len(op.budgets) == 1 and t.sleeps == []


def test_remaining_budget_shrinks():
    t = FakeTime()
    op = Script(t, [(1.5, transient()), (0.25, "ok")])
    assert invoke(op, t, RetryPolicy(total_s=3.0)) == "ok"
    assert op.budgets == [2.0, 1.25] and t.sleeps == [0.25]


def test_hint_exceeding_budget_does_not_sleep_or_retry():
    t = FakeTime()
    failure = transient(100)
    op = Script(t, [(0.25, failure)])
    with pytest.raises(RetryStopped, match="deadline") as caught:
        invoke(op, t)
    assert caught.value.__cause__ is failure
    assert len(op.budgets) == 1 and not t.sleeps


def test_hint_larger_than_local_cap_is_not_shortened():
    t = FakeTime()
    op = Script(t, [(0.25, transient(3)), (0.25, "ok")])
    assert invoke(op, t) == "ok"
    assert t.sleeps == [3.0] and t.now == 3.5


def test_local_delay_larger_than_hint():
    t = FakeTime()
    op = Script(t, [(0, transient(0.125)), (0, "ok")])
    assert invoke(op, t) == "ok"
    assert t.sleeps == [0.25]


def test_budget_exactly_allows_minimum():
    t = FakeTime()
    op = Script(t, [(0.625, transient()), (0.0625, "ok")])
    p = RetryPolicy(total_s=1.0)
    assert invoke(op, t, p) == "ok"
    assert op.budgets == [1.0, 0.125]


def test_budget_below_minimum_rejects_retry():
    t = FakeTime()
    op = Script(t, [(0.75, transient())])
    with pytest.raises(RetryStopped, match="deadline"):
        invoke(op, t, RetryPolicy(total_s=1.0))
    assert len(op.budgets) == 1 and not t.sleeps


def test_oversleep_prevents_next_attempt():
    t = FakeTime()
    op = Script(t, [(0, transient())])
    def oversleep(seconds):
        t.wait(seconds + 8)
        return False
    with pytest.raises(RetryStopped, match="deadline"):
        invoke(op, t, wait=oversleep)
    assert len(op.budgets) == 1


@pytest.mark.parametrize("outcome", ["late", transient()])
def test_adapter_overrun_is_terminal(outcome):
    t = FakeTime()
    op = Script(t, [(2.25, outcome)])
    with pytest.raises(RetryStopped, match="adapter_overrun"):
        invoke(op, t)
    assert len(op.budgets) == 1 and not t.sleeps


@pytest.mark.parametrize("outcome", ["late", transient()])
def test_exact_deadline_is_terminal(outcome):
    t = FakeTime()
    op = Script(t, [(2, outcome)])
    with pytest.raises(RetryStopped, match="deadline"):
        invoke(op, t, RetryPolicy(total_s=2))
    assert len(op.budgets) == 1 and not t.sleeps


def test_pre_cancel_avoids_call():
    t = FakeTime()
    op = Script(t, [])
    stop = Event()
    stop.set()
    with pytest.raises(RetryStopped, match="cancelled") as caught:
        invoke(op, t, cancelled=stop.is_set, wait=stop.wait)
    assert caught.value.attempts == 0 and not op.budgets


def test_cancel_during_wait():
    t = FakeTime()
    op = Script(t, [(0, transient())])
    def interrupted(seconds):
        t.now += seconds / 2
        return True
    with pytest.raises(RetryStopped, match="cancelled"):
        invoke(op, t, wait=interrupted)
    assert len(op.budgets) == 1 and t.now == 0.125


def test_cancel_after_call_discard_result_without_replay():
    t = FakeTime()
    stop = Event()
    calls = []
    def operation(budget):
        calls.append(budget)
        stop.set()
        return "effect may have happened"
    with pytest.raises(RetryStopped, match="cancelled"):
        invoke(operation, t, cancelled=stop.is_set, wait=stop.wait,
               safety=ReplaySafety.IDEMPOTENT)
    assert calls == [2.0]


def test_zero_jitter_still_checks_cancellation_and_attempt_count():
    t = FakeTime()
    op = Script(t, [(0, transient()), (0, "ok")])
    assert invoke(op, t, draw=lambda a, b: a) == "ok"
    assert t.sleeps == [0.0] and len(op.budgets) == 2


@pytest.mark.parametrize("value,expected", [
    (None, 0), ("0", 0), (" 12\t", 12), ("0007", 7),
    ("Thu, 01 Jan 2026 00:00:03 GMT", 3),
    ("Wed, 31 Dec 2025 23:59:59 GMT", 0),
    ("9" * 128, 1e128),
])
def test_retry_after_valid(value, expected):
    assert parse_retry_after(value, NOW) == expected


@pytest.mark.parametrize("value", ["", "-1", "1.5", "nan", "١", "1\r\n2",
                                   "9" * 129, "Thu, 32 Jan 2026 00:00:00 GMT",
                                   "Thu Jan  1 00:00:03 2026", "FAKE_SECRET_SENTINEL"])
def test_invalid_retry_after_is_safe_terminal(value):
    with pytest.raises(PermanentFailure, match="^invalid_retry_after$") as caught:
        parse_retry_after(value, NOW)
    assert "FAKE_SECRET_SENTINEL" not in str(caught.value)


@pytest.mark.parametrize("status", [429, 502, 503, 504])
def test_retryable_status_contract(status):
    with pytest.raises(RetryableFailure) as caught:
        check_status(status, "2", NOW)
    expected = TransientReason.THROTTLED if status == 429 else TransientReason.UNAVAILABLE
    assert caught.value.reason is expected and caught.value.retry_after_s == 2


@pytest.mark.parametrize("status", [301, 400, 401, 403, 404, 409, 422, 500, True])
def test_nonretryable_status_contract(status):
    with pytest.raises(PermanentFailure):
        check_status(status, None, NOW)


def test_success_status():
    assert check_status(200, None, NOW) is None


@pytest.mark.parametrize("hint", [-1, float("nan"), float("inf"), True, "2"])
def test_invalid_normalized_hint(hint):
    with pytest.raises(ValueError):
        transient(hint)


def test_idempotent_replay_does_not_repeat_effect():
    # Local fake receiver; no durable transaction or network is claimed.
    t = FakeTime()
    effects = {}
    calls = []
    key = "job-001"
    def apply(budget):
        calls.append(key)
        if key not in effects:
            effects[key] = 5
            raise transient()  # response lost after effect
        return effects[key]
    assert invoke(apply, t, safety=ReplaySafety.IDEMPOTENT) == 5
    assert calls == [key, key] and effects == {key: 5}


@pytest.mark.parametrize("flags", [[], ["-O"]])
def test_demo_subprocess(flags):
    result = subprocess.run([sys.executable, *flags, "demo_retry.py"],
                            capture_output=True, text=True, timeout=5, check=False)
    assert result.returncode == 0
    assert result.stdout == '{"accepted_rows": 3}\n'
    assert result.stderr == "attempts=2 waits=[1.0] simulated_elapsed_s=1.5\n"


def test_cancel_after_transient_prevents_wait():
    t = FakeTime()
    stop = Event()
    def operation(budget):
        stop.set()
        raise transient()
    with pytest.raises(RetryStopped, match="cancelled") as caught:
        invoke(operation, t, cancelled=stop.is_set)
    assert caught.value.attempts == 1 and not t.sleeps


def test_clock_rechecked_after_jitter_draw():
    t = FakeTime()
    op = Script(t, [(0, transient())])
    def slow_draw(a, b):
        t.now += 8
        return a
    with pytest.raises(RetryStopped, match="deadline"):
        invoke(op, t, draw=slow_draw)
    assert len(op.budgets) == 1 and not t.sleeps


def test_default_hooks_no_external_wait():
    assert run_with_retry(lambda budget: 7, RetryPolicy()) == 7


def test_operation_releases_owned_resource_before_retry():
    t = FakeTime()
    held = []
    calls = 0
    def operation(budget):
        nonlocal calls
        calls += 1
        held.append("resource")
        try:
            if calls == 1:
                raise transient()
            return 5
        finally:
            held.pop()
    def check_wait(seconds):
        assert not held
        return t.wait(seconds)
    assert invoke(operation, t, wait=check_wait) == 5
    assert not held and calls == 2


@pytest.mark.parametrize("value", [0, None, {}])
def test_falsey_success_is_not_retried(value):
    t = FakeTime()
    op = Script(t, [(0, value)])
    assert invoke(op, t) == value
    assert len(op.budgets) == 1 and not t.sleeps


def test_cancel_flag_rechecked_after_wait():
    t = FakeTime()
    stop = Event()
    op = Script(t, [(0, transient())])
    def wait_then_cancel(seconds):
        t.wait(seconds)
        stop.set()
        return False
    with pytest.raises(RetryStopped, match="cancelled"):
        invoke(op, t, wait=wait_then_cancel, cancelled=stop.is_set)
    assert len(op.budgets) == 1


def test_date_needs_aware_clock():
    with pytest.raises(ValueError, match="aware datetime"):
        parse_retry_after("Thu, 01 Jan 2026 00:00:03 GMT", datetime(2026, 1, 1))


def test_invalid_normalized_reason():
    with pytest.raises(ValueError, match="transient reason"):
        RetryableFailure("FAKE_SECRET_SENTINEL")
```

### 8.3 Execute and interpret the results

```bash
python -m compileall -q retry_policy.py demo_retry.py test_retry_policy.py
python -m pytest --collect-only -q
python -m pytest -q
python -m pytest -q -k "deadline or budget or hint"
```

The full suite is designed to collect 100 test cases with pytest 9.0.2. The expected outcome is all cases passing, including subprocess checks for normal and optimized Python execution. Collection and success are separate evidence: record the actual count, command, exit status and any failures or skips. Subprocess tests are bounded by a five-second timeout; if the local machine cannot start a subprocess, diagnose the environment rather than removing the test. The test suite exercises the actual wrapper; the dependency, time and faults are simulated except for the small local subprocess and default hook checks.

Important cases to reason through:

| Case | Why the oracle matters |
|---|---|
| Exhausted attempts | Verifies four calls and three waits, not just a raised exception. |
| Permanent or unclassified failure | Verifies original exception identity and no second call. |
| Remaining time shrinks | Verifies the adapter receives a smaller allowance, not just deadline check in caller. |
| Budget exactly fits minimum | Verifies inclusive start threshold, contrasted with below-minimum case. |
| Late result/overrun | Shows control returns too late and wrapper refuses timely success; does not assert preemption. |
| Oversleep | Proves next call is prevented even when planned wait fit. |
| Huge server hint | Proves no shortened wait and no extra call. |
| Cancellation before, after and during work/wait | Proves cooperative stop decisions, not rollback of external work. |
| Idempotent synthetic effect | Verifies one effect for two attempts; receiver, not wrapper, supplies safety. |
| Parser sentinel | Verifies public exception message excludes that raw value; other sinks not proven. |
| Resource ownership | Verifies adapter released its fake resource before waiting. |

### 8.4 Negative control — prove a test can fail

In a disposable copy of `retry_policy.py`, change `delay = max(local_delay, last.retry_after_s)` to `delay = min(local_delay, last.retry_after_s)`. Before running anything, predict why this can violate the server's minimum delay. Execute:

```bash
python -m pytest -q -k hint_larger_than_local_cap_is_not_shortened
```

Expected: the targeted test fails because a three-second server hint is shortened to 0.25 seconds. Keep the test unchanged. Restore the original implementation, rerun the targeted test and then the full suite. Retain the red/green evidence and diff. This is a deliberate mutation for learning, not a mutation score or a claim that the tests detect all defects. A useful independent variation changes the deadline condition to permit equality after the last attempt; predict which tests should fail before experimenting.

## 9. Cancellation, escalation and operational reasoning

### 9.1 Stop without inventing the outcome

Cancellation means the caller no longer wants to initiate or accept work. In our synchronous design, the controller can check a flag between attempts, after the operation returns and around waits. An `Event` allows a real waiting thread to wake when a cancellation request is set; a fake wait returning True demonstrates the branch without depending on wall-clock timing. Cancellation does not automatically stop a running operation; it does not roll back committed work. A raised `KeyboardInterrupt` propagates, so the operation itself should manage its resources. Lesson 18.11 expands this into graceful shutdown and safe restart. Do not catch `BaseException` to retry all interruptions or use a blanket loop that ignores shutdown.

| Terminal decision | Meaning | Next operational action |
|---|---|---|
| `unsafe_to_retry` | Transient failure but replay not authorized | Reconcile authoritative state before any replay. |
| `attempt_limit` | No remaining attempts | Return operational failure; investigate dependency or defer durably with policy. |
| `deadline` | No useful time, hint too long or late response | Report deadline exhaustion; reconcile any possible effect. |
| `adapter_overrun` | Adapter exceeded passed attempt allowance | Investigate timeout implementation and capacity; do not keep retrying an uncooperative operation. |
| `cancelled` | Caller requested stop | Stop scheduling; release resources; check durable state. |
| `PermanentFailure` | Adapter says current request is ineligible for retry | Correct configuration, credentials, schema or provider condition. |
| Unexpected exception | Defect or unknown behavior | Propagate to established error boundary; investigate without blind retry. |

A production job should make these decisions visible via its runbook and exit contract. A CLI should never return 0 merely because retries ended. For example use the earlier application-specific 0/1/2 convention: 0 completed; 1 operational failure or incomplete work; 2 invalid startup configuration. Interrupted exit conventions are environment-dependent and require a defined policy. A scheduler may need a durable next-eligible timestamp for deferral; do not reset budgets by indefinitely rescheduling the same job.

### 9.2 Useful telemetry

Reuse 18.02 and 18.10: use fixed event names and safe fields such as logical job ID, run correlation ID, attempt number, normalized reason, selected delay in seconds, remaining budget and terminal outcome. Do not use job/run IDs or raw exception strings as metric labels. A retry counter counts extra attempts; an attempt counter counts all actual invocations; a logical-operation outcome counter counts final outcomes once. Track attempt latency separately from whole-operation latency (including waits), and distinguish cancellation from failure. Do not report a business success if a late result was discarded. Operational telemetry can itself fail; the demo emits bounded diagnostics and does not claim reliable log delivery. In a real system, record a stable terminal reason and reconcile effect state independently of best-effort logs.

Illustrative window: 100 logical operations, 120 attempts, 90 successful final outcomes, 10 failures, none cancelled. Extra attempts = 20; attempts/logical operation = 1.2; final success rate = 90/100 = 90%. Do not compute a final success rate using 120 as the denominator. If 10 failures include cancellations, document whether cancellations count in the denominator or a separate category. If one attempt costs ₹0.40 under an explicitly hypothetical fixed-price contract, 20 extras add ₹8; real LLM cost depends on tokens, caching, provider billing and even ambiguous requests.

### 9.3 Systematic troubleshooting

| Symptom | Hypothesis | Safe evidence and action |
|---|---|---|
| Many attempts beyond configured maximum | Nested SDK retry or count convention mismatch | Compare logical call counts to transport attempts; inspect SDK and scheduler configuration. |
| Long calls despite 2 s attempt allowance | Phase timeout mistaken for deadline or adapter ignores allowance | Trace elapsed time by phase, confirm actual client semantics and resource closure. |
| Frequent synchronized retries | Fixed delay or identical seeds | Inspect bounded timing samples; apply independent jitter and shared budget. |
| Rapid retry despite server hint | Wrong max/min or invalid units | Reproduce with fake clock and 3 s hint; inspect exact waits. |
| Unexpected deadline stop | Time exhausted by earlier calls or waiting | Trace remaining budget before and after each operation; check minimum useful allowance. |
| Duplicate business effects | Fresh key, non-atomic deduplication or unsafe replay | Stop replay; query authoritative records; verify logical identity and contract. |
| Unbounded resource use | Holding resources during wait, hidden SDK calls or growing queue | Reproduce with bounded fake, inspect ownership, limit pending work. |
| Cancellation ignored | Noncooperative operation or unrelated event/wait callback | Verify flag and wait share same event; inspect adapter cancellation contract. |

Debug procedure: record Python and dependency versions, safe input category, configured policy, correlation ID, expected schedule, actual trace, and outcome. Form one hypothesis. Reproduce with the smallest offline script. Compare attempt budget and exact waits to hand calculations. Change one condition, run the failing regression, correct root cause and rerun the complete suite. Never expose real request payloads, tokens or full configuration dumps. Avoid changing both the test oracle and implementation merely to obtain green tests.

## 10. Security, resource management and engineering trade-offs

| Asset / boundary | Risk | Defensive control | Residual risk |
|---|---|---|---|
| Operation identity and persistent effect | Duplicate or conflicting mutation | Trusted replay authorization and durable idempotency from 18.04 | Caller may misclassify or key retention may expire. |
| Dependency response/header | Excessive delay, injection, raw credential leakage | Bounded normalized parser, no raw messages in public diagnostics | Header collection, clock skew and real transport not implemented. |
| Configured retry policy | Huge counts, NaN or misconfigured timeouts | Explicit validation, count and duration caps | Total time cannot preempt synchronous noncooperative code. |
| Local resources | Threads, connections and memory held through backoff | Release per attempt; finite budget; bounded inputs | Aggregate concurrent load not controlled. |
| Cancellation boundary | Work continues after caller stop | Cooperative stop checks and reconciliation | Race around dispatch; remote work may finish. |
| Telemetry | Sensitive or high-cardinality values | Fixed normalized reason, separate ID fields | Other logging/error sinks need their own review. |

The control loop performs at most A operation calls and A−1 waits for maximum attempts A. Ignoring dependency work and sleeping, controller overhead is O(A) time and O(1) auxiliary state for fixed-size policy, counters and latest failure. Exception tracebacks can retain objects (including a previous failure and its frames); do not accumulate exceptions indefinitely. The synthetic test fake deliberately stores O(A) call and wait lists; a production controller need not store each observation in memory. Header parsing is bounded by 128 characters in this lab; upstream transport must bound the header allocation before the parser is called. Time and space of the actual operation depend on its work, resource caps and libraries; do not confuse the loop complexity with a guarantee of whole-system load. Waiting uses elapsed time without necessarily consuming active CPU, but it may retain thread slots and application context.

A real HTTP adapter should use the approved fixed destination, TLS verification, restricted redirects and time/size budgets taught in M17; use a context manager to close responses and connections. Do not add a retry loop around untrusted URLs. If a library already provides a mature retry policy that matches the requirements, favor it over maintaining custom production code. Review its attempt-count conventions, exception classifications, jitter, header handling, cancellation, deadline and interaction with SDK defaults. Our code teaches those mechanisms explicitly; it is not a recommendation to replace every mature client.

### Trade-off table

| Decision | Benefit | Cost / limitation |
|---|---|---|
| Short attempt timeout | Faster release for stuck dependencies | False timeouts and duplicate attempts on slow healthy requests. |
| Longer deadline | More recovery opportunity | Higher latency and capacity retention. |
| More attempts | Improved chance of recovery for rare faults | Amplification, cost, possible repeated effects. |
| Exponential delay + jitter | Spreads pressure over time | Variable latency, zero-delay samples possible. |
| Fail closed on malformed hints | Avoids unsafe early retry | Reduced availability for nonconforming dependencies. |
| Minimum useful attempt duration | Avoids nearly pointless dispatch | Can forgo a fast success under tight budget. |
| Default no replay | Protects unknown effects | Requires callers to explicitly justify retries. |

## 11. Transfer to real engineering work

| Domain | Example | Key design requirement |
|---|---|---|
| Software / backend engineering | Query a read-only inventory endpoint | Bound transport and whole request; do not retry malformed input. |
| Data engineering | Retrieve a source partition, then commit a transform | Retry retrieval independently; use stable partition/run identity for effectful commits. |
| DevOps / SRE | Health-check or dependency readiness job | Bound polling frequency, deadlines and concurrency; surface persistent failure. |
| ML engineering | Fetch a model manifest or feature snapshot | Validate expected version/content, bound reads, avoid repeating costly training. |
| MLOps / AI infrastructure | Deploy or provision a workload | Reconcile operation status and use provider-backed idempotency before replay. |
| Generative AI | Call an LLM inference endpoint | Cost, time and token budgets; distinguish rate throttling from quota exhaustion; duplicate billing possible even if no business mutation. |
| Agentic AI | Execute a tool action after uncertain response | Explicit tool-specific effect/replay policy; never let arbitrary generated arguments authorize retries. |
| Applied AI / solution architecture | Domain-specific batch assessment | Track per-job deadline, stable operation identity, output validation and recovery evidence. |

For an LLM call, retries after partial streaming are not automatically invisible: earlier tokens might already have been shown or billed. Decide whether to discard/restart an output, preserve partial output, or resume only if the provider supports it. An inference request can be nondeterministic and costly without mutating your database. An agent tool action that sends a message or creates a record is effectful, so model-generated retry advice cannot substitute for authorization and durable state. Separate retrieval, model execution and side-effecting tools into explicit dependency contracts; do not wrap the entire agent loop in an indiscriminate retry decorator.

## 12. Independent practical exercises

Complete these without copying a solution from AI. All exercises use Python 3.13, pytest, the private scratch workspace and synthetic fixtures. Create temporary scripts and tests in that workspace only; no changes to earlier curriculum files, network targets, real credentials or production state. For each exercise record input/output contract, positive, boundary and negative cases, commands, actual exit status, observations, limitations and cleanup. Run compilation and `python -m pytest -q`; use reviewed lint/type tools from M08 if installed, otherwise report the missing verification. Preserve failing tests and diffs. Remove only the lab resources you own after saving sanitized evidence. These exercise requirements are intentionally not complete implementations.

### Exercise A — Policy calculator (foundation)

**Purpose:** demonstrate indexing, capping and attempt-versus-retry semantics. Implement a pure function in `schedule.py` that accepts integer max attempts 1–20, base and cap in seconds, and a fixed or exponential strategy. Return the wait schedule for a fully exhausted operation, not a prediction of actual sleep. Reject invalid config before calculating. Expected for attempts=5, base=0.5, cap=2: exponential `[0.5, 1.0, 2.0, 2.0]`; fixed `[0.5, 0.5, 0.5, 0.5]`. For one attempt return an empty list. Do not use real waits.

**Hints:** start with the number of waits; then use a zero-based index; validate exact numeric ranges before exponentiation. **Acceptance:** independently calculate three schedules, test the cap crossing and exact cap, one attempt, maximum attempts, booleans and nonfinite input. Introduce an off-by-one defect and demonstrate a meaningful failing assertion. Explain O(A) output storage versus constant controller state.

### Exercise B — Configuration and retry-hint policy (intermediate)

**Purpose:** connect SC01 to a bounded controller. Create a loader in `settings.py` with default values and optional string overrides supplied as a mapping (no real environment mutation). Document precedence and allowed keys. Map strings to typed fields, explicitly validate missing versus empty values and reject unknown keys. Add a CLI-like function that reports exit 2 on invalid startup, 1 on known operation failure and 0 on success. Treat a synthetic valid Retry-After hint as a minimum; reject unsupported or oversized hints before retrying. Expected: a `"3"` hint and 2 s remaining budget yields zero additional attempts, not a two-second wait.

**Hints:** keep parsing separate from the controller; use `RetryPolicy` as the final validation boundary; test with a mapping supplied by the test. **Acceptance:** six or more independent cases including invalid numeric and bool-like inputs, unknown fields, missing and empty inputs, server hint bigger than cap and larger than deadline, no operation acquisition on invalid configuration, no raw input in public errors. Record a safe configuration summary (policy fields only). Do not use arbitrary environment keys or reveal secrets.

### Exercise C — Ambiguous effect and reconciliation (intermediate)

**Purpose:** distinguish retry eligibility from replay safety. In `fake_receipt.py`, implement an offline in-memory fake dependency with explicit operation key and payload binding. Simulate lost acknowledgement after applying the first effect. Design a status query that distinguishes known completed and unknown states. Default wrapper policy must refuse replay without authorization. After proving the fake receiver's same-key/same-payload contract, repeat using that exact key and assert only one effect. Conflicting payload must fail and leave the original effect unchanged. No real financial data or durable database required.

**Hints:** record key and payload together; choose independent expected effect count; test a deliberately unsafe fresh key variant separately. **Acceptance:** normal success, missing acknowledgement, authorized replay, unauthorized replay, same key changed payload, separate logical keys, cancellation after effect. Explain why an in-memory fake fails to provide crash-safe semantics and how 18.04's transaction addresses the gap. No retry of a real irreversible action.

### Exercise D — Diagnose budget and cancellation faults (intermediate to advanced)

**Purpose:** verify retry behavior independently under adversarial timing. Extend the lab with a new fake wait that overshoots, a fake draw that consumes elapsed time, and a scripted adapter that returns late. Test a new policy (total=4 s, attempt=1 s, base=0.25 s, cap=1 s, min=0.125 s, max=5). Inject cancellation before attempt, during wait and after a transient return; assert exact counts and terminal reasons. Build a case with two callers receiving the same hint, calculate hypothetical jitter windows on paper (do not load test).

**Hints:** compute the deadline once, preserve it, and distinguish planned waits from actual elapsed time. For a meaningful negative control, remove the post-wait budget check in a disposable alternative controller or substitute an always-full allowance; tests should fail on a boundary. **Acceptance:** independently justified timing table; no unbounded loop or actual sleep; at least two tests detect intentionally introduced defects without modified assertions; explain why a noncooperative adapter cannot be preempted. Restore the correct code after the experiment.

## 13. Mini-project — bounded retry adapter for a replayable local batch job

**Goal:** integrate validated startup, safe diagnostics, stable job identity and bounded retry decisions. This is a learner specification, not a delivered production repository. It prepares the later module project `01-idempotent-batch-job-with-runbook.md`. Difficulty: intermediate, after all preceding lessons in this module. Use a private temporary workspace and synthetic receipts; reuse earlier lessons' local SQLite transaction and derived report writer where appropriate, but do not wrap the entire job in a blind retry loop.

Proposed learner-created files: `policy_config.py`, `source_adapter.py`, `job.py`, `test_job.py`, `README.md`, `runbook.md` inside your scratch workspace. Do not add them to the official curriculum tree. Define input fixture: a job ID, immutable payload, synthetic source response sequence, validated policy. Output: JSON job outcome with safe fields, stderr operational diagnostics, explicit process status, authoritative local effect state and optional derived report. For this mini-project, choose either an entirely simulated source and receiver or the already-understood SQLite receipt transaction from 18.04. State your choice and assumptions. Never interact with a real service.

```text
Validated config and job identity
        |
        v
Fetch synthetic source with bounded retry (read-only)
        |
        v
Validate data -> apply local idempotent transaction (separate boundary)
        |
        v
Publish derived report (18.05; reconcile uncertain publication separately)
        |
        v
Report outcome + operational evidence; terminal failure -> runbook
```

**Implementation steps:** write contract and test plan first; define explicit retry classification and replay authorization for source fetch; record safe structured events and counts; simulate transient then successful source retrieval; verify permanent failure and budget exhaustion never commit; simulate commit followed by output failure and demonstrate recovery using the same logical job identity rather than repeating business effect; record how cancellation stops new work and where consistency is owned. For derived file replacement failure, inspect authoritative state and regenerate only when appropriate. Do not claim a retry around file writes guarantees durability. Document the runbook's stop conditions and escalation.

| Acceptance ID | Required observation |
|---|---|
| P09-01 | Invalid policy exits with validation failure before dependency invocation. |
| P09-02 | Transient read-only failure then success; exact calls and waits match hand oracle. |
| P09-03 | Nonretryable failure produces no additional call or business effect. |
| P09-04 | Attempt and deadline exhaustion stop without a success status. |
| P09-05 | Cancellation before start or during wait prevents further attempts; late result handled explicitly. |
| P09-06 | Same logical job repeated after simulated lost acknowledgement produces one effect; changed payload rejected. |
| P09-07 | Operational event/metric counts reconcile; no raw credentials or response bodies in public diagnostics. |
| P09-08 | Runbook distinguishes pre-effect failure, ambiguous effect and confirmed effect with failed result publication; no unsafe replay. |
| P09-09 | Clean isolated test execution, independent negative control, exact versions and actual evidence. |

Submit source, tests, sanitized command outputs, hand-calculated schedule, design decision record, test plan, threat/risk summary and runbook. Use earlier shared templates if available. Define resource ownership, bounded fixture size, no live I/O, cleanup of temporary directories/database connections, and recovery of test state. Independent defence: explain which failures are transient, why each retried operation is safe, who owns its deadline and why local verification cannot establish real distributed reliability.

## 14. Knowledge assessment and answer guidance

Attempt these questions independently before reading the guidance. They are conceptual checks, not complete solutions to the independent programming exercises.

| Question | Answer guidance (after attempt) |
|---|---|
| 1. What is a retry versus an attempt? | Initial call counts as an attempt; retries are later calls for the same intent. |
| 2. Can a transient failure be unsafe to retry? | Yes; a lost acknowledgement after a mutation can leave an unknown effect. |
| 3. Is a credential error retryable by default? | No; correct or refresh using a separately authorized contract. |
| 4. Does a connect or read timeout imply remote rollback? | No; client waiting and server effects are different boundaries. |
| 5. Why can a 2 s read timeout allow a 10 s stream? | Per-chunk waiting can reset; no whole-operation deadline follows. |
| 6. Why use monotonic time? | Elapsed differences should not be distorted by calendar-clock adjustments. |
| 7. How many waits for five exhausted attempts? | At most four, if all are eligible and budget remains. |
| 8. Compute capped delays for base 1, cap 3, four attempts. | 1, 2, 3 seconds; total 6 seconds without other constraints. |
| 9. What is full jitter for a 2 s ceiling? | Uniform sample from 0 to 2 s, mean 1 s under ideal sampling. |
| 10. Why might identical random seeds defeat jitter? | Clients could draw matching sequences and synchronize. |
| 11. Why not clip a 10 s server hint to 2 s? | It can retry earlier than requested; stop or defer. |
| 12. How does three attempts at each of three layers amplify? | Worst case 27 downstream attempts per logical request. |
| 13. Why recheck the clock after sleep? | Scheduling can overshoot and erase the remaining budget. |
| 14. Why reject Boolean policy values? | Booleans can behave like integers despite violating the configuration contract. |
| 15. How does the controller preserve the cause? | Terminal decision chains the last observed normalized transient failure; public output stays sanitized. |
| 16. Why not use `except Exception` to retry? | It could mask bugs and nontransient failures. |
| 17. Does cancelling an event stop active synchronous work? | Not necessarily; operation must cooperate. Remote effects may still occur. |
| 18. Why release resources before sleep? | Backoff should not retain scarce locks/connection slots unnecessarily. |
| 19. Why is a fake clock useful? | Precise reproducible elapsed-time oracles without real sleeps or race-prone timing. |
| 20. Can retry success metrics establish business correctness? | No; check the business effect, duplicate prevention and authoritative state separately. |

Score yourself by explanation, not memorized terms: 2 points for a correct mechanism plus limitation or example, 1 for partial explanation, 0 for incorrect or unsafe reasoning. Suggested readiness threshold 32/40 with no unsafe answer on questions 2, 4, 5, 11, 16 or 17. Repeat missed questions after practice. The numerical threshold is instructional; independent implementation and failure evidence are also required.

## 15. AI-assisted coding verification and evidence discipline

When a coding assistant generates a retry decorator, read the whole control flow before running it. Identify exact attempt semantics, exception catch scope, time source, duration units, whether a deadline is recomputed incorrectly after each retry, and whether the wait can outlive the budget. Check replay safety as a separate requirement. Inspect for hidden SDK retries, blanket catch of interrupts, arbitrary code in error handling, unsafe raw request logging, giant sleep, untrusted package installation or tests that mock away the controller itself.

Do not accept a generated claim such as "respects Retry-After" without a negative case whose hint exceeds local cap and one whose hint exceeds total budget. Do not let AI weaken those assertions, delete negative cases, convert unexpected errors to success, mark failures as expected or report a suite that was not collected. Independently compute an unseen timing table, then write and run a test without AI. Ask for review only after your own attempt. Explain every change and why it meets a specific contract. Keep a record of what was generated, what you independently changed, actual test outputs and residual uncertainty. Do not provide secrets, private data or real provider tokens to an assistant for this lab.

## 16. Completion evidence and mastery gate

Prepare a concise evidence packet with the following:

- Python implementation/version, OS, pytest version, dependency lock or environment record, commands and actual exit statuses; disclose anything not installed or executed.
- Hand-computed fixed/exponential/jitter schedules, deadline timeline and amplification calculation, with units and assumptions.
- Full collected/passing test inventory, failure logs for a deliberate mutation, restoration diff and full rerun; distinguish simulated cases from real execution.
- Contract and risk register: which operations may be replayed, who provides idempotency, where timeouts apply, what a terminal failure means, what remains uncertain.
- Independent exercise solutions and mini-project evidence, including no-AI defence and cleanup.

Mark **PASS** only after explaining both retry gates, passing the required tests without weakened or skipped acceptance cases, independently calculating a new policy, implementing a new variation, proving a defect is caught, and correctly explaining cancellation, timeout and idempotency limits. Mark **NEEDS REWORK** when reasoning or implementation fails; **BLOCKED** when required verification cannot be performed. Revisit the owning lesson for gaps. Reading this file or observing a green suite does not establish learner mastery or enterprise readiness.

## 17. Key takeaways and downstream dependencies

Retries are controlled repeated attempts, not a substitute for correct behavior. Classify failures narrowly; authorize replay separately; validate policy before work; bound attempts, elapsed time, individual dependency waiting, resource consumption and aggregate load. Use capped backoff and jitter to reduce synchronized pressure; respect server hints and never shorten them just to fit a budget. Use monotonic time for elapsed decisions, recheck after waits, and treat late or cancelled results as potentially effectful. Preserve the last failure for diagnosis, expose meaningful safe terminal outcomes and reconcile ambiguous work.

The next scheduled file, `11-graceful-shutdown-and-recovery-from-partial-failure.md`, builds on cooperative cancellation, terminal outcomes and resource ownership. Later modules cover asynchronous work, advanced performance and test architecture; later disciplines own distributed quotas, resilience infrastructure and operational orchestration. Continue only after demonstrating this lesson's independent mastery.
