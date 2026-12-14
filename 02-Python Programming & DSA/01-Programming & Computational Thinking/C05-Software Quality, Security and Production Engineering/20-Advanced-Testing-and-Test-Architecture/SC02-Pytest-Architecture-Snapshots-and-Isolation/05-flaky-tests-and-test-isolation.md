# 05 — Flaky Tests and Test Isolation

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `20-Advanced-Testing-and-Test-Architecture/`  
**Subcategory:** `SC02-Pytest-Architecture-Snapshots-and-Isolation/`  
**Position:** 57/69 in category; 05/17 in module (requested schedule)  
**Learning level:** Intermediate Python → advanced testing practice  
**Suggested study time:** 3–4 hours for theory and the guided laboratory; 2–3 hours for independent exercises and assessment. Remediate gaps before advancing.

## 1. Purpose, prerequisites and outcomes

Imagine you maintain a Python batch-processing service. A pull request changes documentation only. Its tests pass locally, fail in CI, and pass when someone presses the rerun button. The next engineer has the same experience. Eventually the team learns to ignore red builds, including a genuine defect that silently drops a customer's record. The problem is not just inconvenience: the test suite is losing its ability to distinguish correct software from defective software.

This lesson develops a repeatable investigation method for unstable test outcomes. You will reproduce a hidden dependency on test order, remove the dependency without weakening assertions, distinguish environmental interference from a product race, and record both successful and failed runs. You will learn how to make tests independent and meaningful, not how to make dashboards green at any cost.

### 1.1 Curriculum relationships

| Prerequisite / dependency | What to reuse |
|---|---|
| M01/M04 — computational thinking and function design | Preconditions, state, pure functions, dependency boundaries, independent expected values. |
| M06/M07 — exceptions, resources, files and CLI | Specific exceptions, context managers, explicit encoding, process status. |
| M08 — modules, environments and Git | Project root, interpreter selection, dependency versions, reviewable changes. |
| M09.02–.04 — pytest and test design | Fixtures, assertions, parametrization, boundary and regression tests. |
| M09.05–.07 — debugging and test doubles | Reproduce a failure, isolate cause, use realistic substitutes for expensive dependencies. |
| M09.09 — temporary files, monkeypatch and isolated tests (direct prerequisite) | Restore altered environment and give each test its own temporary path. |
| M14 — standard-library toolkit | `random`, clocks, filesystem, subprocesses. |
| M17/M18 — safe programming and production habits | Synthetic inputs, safe diagnostics, bounded waits, cleanup, failure classification. |
| M19 — concurrency preview / prerequisite for the thread lab | Threads share memory; locks, worker completion and race conditions. |
| [M20.03](03-pytest-plugins-hooks-and-conftest-architecture.md) (direct prerequisite) | Fixture visibility, lifetime, collection and plugin integrity. |
| [M20.04](04-snapshot-and-golden-file-testing.md) | Preserve meaningful ordering and output contracts; stable fixtures. |

Subsequent lessons own deeper CLI/subprocess testing (20.06), controlled clocks, randomness and concurrency (20.07), fuzzing and properties (20.09–10), fixture contracts (20.11), runtime matrices and CI reporting (20.08 and 20.12). Here we use only the depth necessary to diagnose unstable tests and demonstrate isolation. Distributed isolation, comprehensive CI governance and ML statistical evaluation remain later-discipline concerns.

### 1.2 Readiness check (without AI)

Before the lab, answer these questions and implement one small exercise from memory.

1. If two functions receive the same list object and one appends to it, what does the other observe? Draw the references.
2. What is the difference between `scope="session"` and a function-scoped fixture? If the fixture returns a mutable object, who can modify it?
3. Write a test of a function that accepts zero but rejects a negative number. What is the expected exception type, and why?
4. Explain the difference between the current working directory and a `tmp_path` provided by pytest. What is restored by `monkeypatch` and what is not?
5. Describe how to propagate an exception raised by a worker using `Future.result()` and why `sleep(0.1)` is not a synchronization guarantee.
6. Explain why a local stub does not verify the real service's API compatibility.

If you cannot explain 1–2, revise M04 and M20.03; for 3–4 revisit M09.02–.04 and .09; for 5 review M19; for 6 revisit M09.07 and M16. The initial serial lab can be studied before the concurrency section; do not attempt the latter until you can explain thread ownership and bounded waiting.

### 1.3 Learning outcomes and method

After completing this lesson you should be able to:

- Define deterministic, nondeterministic, intermittent and flaky behavior; explain why repeated success does not prove reliability.
- Separate test defects, product defects and environmental or infrastructure problems using observed evidence.
- Reproduce order dependencies with exact node IDs in fresh processes and inspect fixture scope.
- Remove shared mutable state, global randomness, process-wide configuration leakage, file collisions and uncontrolled time or external dependencies.
- Distinguish a race in test orchestration from a race in the product; design a bounded, observable concurrency experiment.
- Measure first-attempt failures and observed instability with transparent denominators; preserve every attempt rather than rerun until green.
- Use a temporary quarantine with ownership, expiry and visible risk, never as a hidden substitute for a fix.
- Demonstrate an independently justified regression test and defend the residual risk before moving on.

Study in this order: **contract → prediction → controlled reproduction → root-cause evidence → minimal correction → repeated verification → independent variation → assessment**. The deliberate failures in the lab are expected instructional negative controls, not acceptable final states.

## 2. Foundations: what makes a test flaky?

### 2.1 The mental model

A test receives more inputs than those written in its function arguments. Its environment includes previous tests, fixture state, imported modules, process settings, files, time, random-generator state, system load, worker schedules and external systems. Imagine the test as a function of all these inputs:

```text
code revision + specification + explicit test data
                     |
                     v
       test harness + hidden environment
                     |
                     v
       actual behavior compared with oracle
                     |
                     v
              outcome + evidence
```

When the explicitly intended inputs and code are unchanged but outcomes vary, a hidden input or uncontrolled mechanism may be responsible. A flaky test is a test whose result is observed to vary between passing and failing under nominally unchanged conditions. Sometimes the explanation is a deterministic dependency on an unrecorded variable, such as execution order. Sometimes the product really has a race. A flaky symptom does not determine which component is defective.

| Term | Meaning in this lesson |
|---|---|
| Determinism | The same complete relevant inputs and state yield the same observable result for the contract being checked. |
| Nondeterminism | More than one outcome or execution ordering is possible under the described inputs; the contract may allow it. |
| Intermittent failure | A failure seen only on some attempts; it might be caused by a changing workload, environment or hidden state. |
| Flaky test | Pass/fail instability with no intended change to the test and product revision. Establish the comparison conditions explicitly. |
| Test isolation | Control or separation of dependencies so that another test cannot unintentionally change this test's observations. |
| Hermetic test | A test designed to operate with explicitly controlled dependencies and no undeclared reliance on external environment. Hermeticity is stronger than merely using temporary files. |
| Test oracle | Independently justified expected result or property used to decide whether the observed behavior is acceptable. |
| Race condition | Correctness depends on ordering of concurrent operations that is not adequately coordinated. |
| Resource contention | Multiple tasks compete for limited CPU, memory, disk, connections or locks. |
| Quarantine | A temporary, visible separation of an unstable test from a normal gate under an approved risk policy. |

A randomized algorithm can produce different valid results and still have a reliable test. A test of a shuffled list can check that the multiset is unchanged rather than insisting on one specific permutation. A deterministic function can have a flaky test because another test edits its environment. A test that always fails is not flaky by itself; it may be a reproducible regression. A skipped test is not a passing attempt, and a timeout is not automatically a product failure.

### 2.2 Why this matters in engineering

If an engineer cannot trust a failure, they may waste build time, repeatedly inspect harmless changes, ignore failures, or merge unsafe code. Conversely, dismissing an intermittent product failure as "just the test" may hide data corruption, duplicate requests or missing authorization checks. Reliable automated feedback lets teams review changes confidently, reproduce incidents and spend compute on meaningful verification.

Think of two independent questions:

1. **Test reliability:** Does the test provide stable and interpretable evidence when its relevant inputs are controlled?
2. **Test effectiveness:** Does the test detect a meaningful defect? Recall coverage and mutation testing from 20.01–02.

A test that always asserts `True` is stable but useless. A test that catches a genuine race only on rare schedules is valuable but hard to reproduce. Fix the cause and strengthen the oracle; do not trade away detection in exchange for stability.

## 3. Root causes and how they work

### 3.1 Shared state and order dependence

Python variables can refer to the same mutable object. If a fixture hands out one object for the entire test session, an append in test A may change what test B sees. Module globals, singleton registries, `functools.cache`, class attributes, mutable default arguments and nested mutable objects copied only shallowly can create the same coupling. Consider:

```text
session fixture --> Ledger object --> [25]
          |                          ^
          +--> test A adds 25 -------+
          +--> test B expects [] ----> sees [25], fails
```

In reverse order B checks the empty state first, then A adds an entry. Both can pass. Nothing probabilistic is required. The variable is test order. A fresh process recreates imported module state, but it does not undo persistent files, database changes, network side effects or state in shared services. Process isolation and application isolation are not interchangeable.

Function scope normally gives each test its own fixture lifetime. It does not guarantee a new object if the fixture returns the same global value. Likewise a fresh outer list does not isolate nested dictionaries that are still shared. Prefer constructing data from an immutable template or a factory. Use deep copies only when the data model permits them; sockets, locks and database handles should have explicit ownership instead of being copied.

### 3.2 Time and scheduling

A test starts a background worker, sleeps for 50 milliseconds and asserts that the worker has finished. On an idle machine the worker may complete quickly. Under CPU contention it may still be waiting for a turn. Increasing the sleep only changes the opportunity for failure. It also makes every successful test slower.

Use an event or another synchronization primitive representing the actual condition, with a bounded wait. For time-dependent business rules, inject the clock or the current time as a value and test the exact boundary. Wall-clock time may change when the OS adjusts it; monotonic clocks are appropriate for elapsed-time deadlines. Do not interpret monotonic values as calendar timestamps. Distinguish a timeout's product semantics (e.g., an operation must return a timeout error) from a test watchdog intended to keep the suite from hanging.

A performance test has different requirements from a functional test. If the contract actually includes latency, use a representative workload, environment and explicit measurement methodology from M18/M21 rather than asserting an arbitrary duration in every unit test. Do not remove a real timeout requirement to make a timing-sensitive test pass.

### 3.3 Randomness and reproducibility

Python's `random` module exposes functions backed by a shared generator. An earlier draw changes the next draw. Seeding that global generator in one test can alter the inputs of another. Prefer an explicit `random.Random(seed)` instance per test or injected fake choice behavior. A seed is a starting state, not a replay of all subsequent operations. To reproduce, preserve seed, generator type, Python and library versions, input order and the actual test order. Preserve the concrete failing input where possible. Different algorithms, library changes and concurrent call ordering can alter sequences even with the same seed.

Do not set a global seed once and claim every test is deterministic. Also, seeding `random` does not control hash randomization or a third-party library's own generator. In production, cryptographic randomness must remain cryptographically secure; replace a security-sensitive dependency only within a controlled test, and do not make real tokens predictable. Detailed clock and RNG adapters are covered in 20.07.

### 3.4 External services, environments and files

A live service can respond with a new schema, rate limit, expired credentials, network timeout, or changing content. A deterministic unit test should not depend on a public service. Inject a stub/fake at the client boundary, verify that the code handles success and explicit errors, and separately test the real adapter using an authorized local integration environment. A fake is not evidence of service availability or protocol compatibility.

Common hidden variables include environment variables, current directory, `sys.path`, operating system, filesystem case sensitivity, locale, timezone, optional plugins, dependency versions, permissions, installed packages and prior caches. Tests sharing a fixed filename may overwrite one another, especially in parallel. A file opened but not closed may be removable on one OS and locked on another. Use explicit encodings, portable paths and local temporary workspaces. Do not rely on a developer's `.env` or personal home directory.

### 3.5 Incomplete cleanup and concurrency

When a test fails before it reaches its cleanup code, a lock, file handle, worker, fake service or patched configuration may outlive the test. The next test may fail for reasons unrelated to its own contract. Use fixture teardown, `try/finally` or context managers; after acquisition register the corresponding cleanup before acquiring additional resources. If a yield fixture fails before reaching `yield`, code after that yield is not automatically executed; already-acquired resources still need protection. Previously completed fixture setups can still have their teardown run.

Threads share process memory and environment. `monkeypatch` restores tracked assignments when its scope ends; it does not isolate simultaneous threads, roll back a database, stop a worker, or undo arbitrary in-place mutations. Never run a concurrent task that expects a patched global after the patch is removed. Separate parallel workers can still collide on database names, files, ports or external quotas. Process isolation alone is insufficient.

| Symptom | Plausible cause | Discriminating experiment |
|---|---|---|
| Passes alone, fails after one test | State pollution or order-sensitive setup | Run the pair in both orders in a fresh interpreter. |
| Fails only under parallel execution | Race, resource collision or contention | Compare serial and parallel runs with unique resource names and bounded coordination. |
| Fails around a date/time boundary | Wall-clock or timezone assumption | Inject fixed times just before, at and after the boundary. |
| Fails only for certain inputs | Random data or real input defect | Save the concrete input and repeat it with a local generator. |
| Fails when network unavailable | Uncontrolled I/O or expected failure not handled | Replace the transport with an explicit local success/timeout fake; run separate authorized contract checks. |
| Fails only on CI or another OS | Environment/configuration/dependency mismatch | Record versions and compare a clean controlled environment; don't assume CI is wrong. |
| Setup fails or teardown fails | Broken fixture, unavailable resource or cleanup bug | Inspect phase-specific errors and fixture dependency graph. |
| Test passes but duplicate count is wrong under forced interleaving | Product race, weak oracle | Force a small relevant interleaving and assert the actual invariant. |

These are hypotheses, not diagnoses. Observe the first violated invariant before modifying anything.

## 4. Isolation architecture and engineering choices

### 4.1 Select the smallest useful boundary

```text
    test case (independent oracle)
          |
          v
    function-scoped fixture / explicit inputs
          |
          v
    domain component -----> injected dependency interface
                                  |
                        +---------+---------+
                        |                   |
                   local fake          real local adapter
                   (unit test)         (integration test)
```

Prefer stateless domain functions and explicit dependencies (M16). For mutable state, use a factory per case. For filesystem I/O, allocate a unique path per test. For a database, use a private database, transaction rollback where supported by the application, or schema per worker; rollback cannot undo effects committed by a separate connection or sent to another service. For external integration, allocate explicit resources and verify cleanup. Use subprocess isolation for process-global state that cannot be reset safely, but keep persistent resources isolated too. Do not add a plugin if pytest's ordinary fixtures and selection are enough.

| Choice | Benefit | Cost / limitation |
|---|---|---|
| Function-scoped mutable fixture | Simple ownership, fewer order interactions | Setup repeated for each case. |
| Session-scoped immutable reference data | Avoids expensive repeated reads | Safe only if genuinely immutable or exposed read-only; mutable internals can still leak. |
| Shared service with per-test namespace | More realistic integration at lower startup cost | Isolation, cleanup and capacity must be verified. |
| Fake adapter | Fast deterministic error simulation | Can diverge from real protocol; requires contract tests. |
| Fresh child process | Resets interpreter globals and many process settings | Startup cost; inherited environment and shared services still matter. |
| Fixed seed | Supports replay of known generator state | Does not explore all inputs or schedules, may hide bugs if used exclusively. |
| Bounded synchronization | Checks actual completion condition | Coordination can change the schedule; must surface timeout and worker errors. |

The default is the cheapest reliable test level that can detect a risk, supplemented by selected integration tests. Stronger isolation reduces interference but may hide real interaction bugs if every collaborator is mocked. Maintain tests of real interactions at appropriate boundaries. Do not mock the code being tested.

### 4.2 Fixture and state audit checklist

Before widening scope, ask: Who creates this object? Who may mutate it? Who closes it? Is it immutable all the way down? Does the fixture depend on a narrower fixture? Does it touch a process-global setting? Is it used by a worker that may outlive it? What happens if setup fails before yield, or the assertion fails after yield? Can another test observe the changed state? What concrete test would detect a leak?

`tmp_path` provides a test-specific directory, not a security sandbox. Pytest may retain temporary directories for recent invocations; explicitly remove sensitive or expensive temporary resources when required. Do not set a base temporary directory to an existing directory containing valuable files; pytest can clear it. Only use newly allocated dedicated directories. `monkeypatch.context()` narrows the lifetime of patches; normal fixture restoration happens at teardown. Never patch untrusted code or print a complete environment dump.

## 5. Guided laboratory A — reproduce and fix test-order pollution

### 5.1 Exercise contract and environment

**Difficulty:** Intermediate. **Purpose:** Prove that unstable outcomes are caused by fixture lifetime, not by changing the product or weakening the oracle. **Prerequisites:** Section 1, M09.09 and M20.03.

Build a tiny in-memory job ledger for synthetic amounts in integer units. Each test starts from an empty ledger unless it explicitly creates entries. Amounts must be exact integers from 0 to 1000 inclusive (booleans are rejected); invalid types raise `TypeError`, out-of-range integers raise `ValueError`, and rejected inputs do not change state. A report is an immutable tuple of amounts. The total is their sum. The test RNG starts from seed 7 and is owned by each test. The first draw under the pinned runtime is the known reference value shown in the test; you will see why a shared generator makes the second test observe a different value.

Use a new private directory, e.g. `flake-lab`, outside the curriculum tree. Never overwrite a real repository or use real service credentials. These are learner-created local lab files, not new roadmap files. Python baseline 3.13, pytest 9.0.2; no optional plugin is required. Use a fresh virtual environment and your approved package index/lock process. The exact version pin is for this specimen, not an assertion of latest or security approval. Use `python -m venv .venv`; then activate it with `source .venv/bin/activate` (POSIX shell) or `.\.venv\Scripts\Activate.ps1` (PowerShell, if allowed). If activation is restricted, use the environment's Python executable directly. Do not change machine security policy.

```text
python -m pip install pytest==9.0.2
python -m pip check
python --version
python -m pytest --version
python -m pip show pytest pluggy packaging iniconfig
```

Record versions and review dependencies before installation. If the tool cannot be installed in your approved environment, stop the practical exercise and mark it blocked. `pip check` only checks dependency metadata consistency, not provenance or security. Use no `sudo`. Keep all output small and synthetic. Run from the lab root. Do not use `PYTEST_ADDOPTS`, `PYTEST_PLUGINS` or unrelated `PYTHONPATH` overrides; inspect those settings locally without disclosing their contents. The explicit `--disable-plugin-autoload` option reduces interference from automatically discovered third-party plugins; explicitly loaded plugins and local conftests can still execute code.

```text
flake-lab/
├── pytest.ini
├── job.py
├── conftest.py
├── tests/
│   ├── test_write.py
│   ├── test_read.py
│   ├── test_contract.py       # section 6
│   ├── test_dependencies.py   # section 7
│   └── test_race.py           # section 8
├── experiments/
│   ├── test_cleanup_failure.py # section 7
│   └── test_race_failure.py    # section 8
├── race_demo.py               # section 8
└── run_orders.py              # section 9
```

Create only the files introduced in each step. All commands below assume this layout. The `experiments/` directory contains deliberate failures and is excluded from default collection by `testpaths`; its cases are invoked explicitly and their outcomes recorded. Do not use that technique to hide real production tests. Keep the intentional fault lab separate from required regression tests.

**File: `pytest.ini`**

```ini
[pytest]
testpaths = tests
addopts = --strict-markers --strict-config
```

**File: `job.py`**

```python
import os
from collections.abc import Callable


class Ledger:
    def __init__(self) -> None:
        self._amounts: list[int] = []

    def add(self, amount: int) -> None:
        if type(amount) is not int:
            raise TypeError("amount must be an integer")
        if not 0 <= amount <= 1000:
            raise ValueError("amount out of range")
        self._amounts.append(amount)

    def report(self) -> tuple[int, ...]:
        return tuple(self._amounts)

    def total(self) -> int:
        return sum(self._amounts)


def due(now: int, deadline: int) -> bool:
    # Synthetic nonnegative integer clock ticks, not wall-clock timestamps.
    if type(now) is not int or type(deadline) is not int:
        raise TypeError("ticks must be integers")
    if now < 0 or deadline < 0:
        raise ValueError("ticks must be nonnegative")
    return now >= deadline


def read_mode() -> str:
    mode = os.environ.get("FLAKY_LAB_MODE", "batch")
    if mode not in {"batch", "preview"}:
        raise ValueError("unsupported mode")
    return mode


def job_status(fetch: Callable[[str], str], key: str) -> str:
    # No real network implementation is present in this lab.
    status = fetch(key)
    if status not in {"ready", "pending"}:
        raise ValueError("unsupported status")
    return status
```

### 5.2 Deliberately faulty test architecture (phase A)

Create this initial conftest. The fixture names are visible to both test files because the conftest is in their ancestor directory. It contains an intentional design defect, not a production recommendation.

**File: `conftest.py` (phase A, replace in §5.4)**

```python
import random

import pytest

from job import Ledger


@pytest.fixture(scope="session")
def ledger() -> Ledger:
    return Ledger()


@pytest.fixture(scope="session")
def rng() -> random.Random:
    return random.Random(7)
```

**File: `tests/test_write.py`**

```python
from random import Random

from job import Ledger


def test_add(ledger: Ledger) -> None:
    ledger.add(25)
    assert ledger.report() == (25,)
    assert ledger.total() == 25


def test_consume_rng(rng: Random) -> None:
    value = rng.random()
    assert 0.0 <= value < 1.0
```

**File: `tests/test_read.py`**

```python
from random import Random

from job import Ledger


def test_empty(ledger: Ledger) -> None:
    assert ledger.report() == ()
    assert ledger.total() == 0


def test_first_draw(rng: Random) -> None:
    assert rng.random() == 0.32383276483316237
```

`test_consume_rng` checks the generator's interval contract and consumes a draw. `test_first_draw` checks the known first value for the seeded specimen. These are small probes of fixture behavior, not a statistical quality assessment of the generator. The test of the ledger checks real behavior independent of the implementation's calculation. We intentionally do not clear the ledger before the read test, because doing so would hide the fixture leak. `test_empty` assumes a fresh ledger by contract. The reference value is a specific deterministic Python generator example, not a universal random-library promise.

Predict results, then run the following commands separately; each starts a fresh process. Use exact paths/node IDs; the file commands explicitly select the two files in the order written. Inspect collected order first if your environment differs.

```text
python -m pytest --disable-plugin-autoload --collect-only -q tests/test_write.py tests/test_read.py
python -m pytest --disable-plugin-autoload -q tests/test_read.py
python -m pytest --disable-plugin-autoload -q tests/test_write.py tests/test_read.py
python -m pytest --disable-plugin-autoload -q tests/test_read.py tests/test_write.py
python -m pytest --disable-plugin-autoload --setup-show -q tests/test_write.py tests/test_read.py
```

**Expected results:** four node IDs collected for the pair; read alone 2 passed; write → read 2 passed and 2 failed; read → write 4 passed; setup-show run displays session lifetime and repeats the 2 failures. Exact duration and diagnostic formatting vary. Inspect failures rather than interpreting a nonzero code alone. Expected failing assertions: ledger `(25,)` versus `()` and second random draw (approximately 0.150849) versus first draw. The `--setup-show` option runs tests and displays fixture setup/teardown; it is not a dry-run command. `--collect-only` collects but does not execute test functions, though imports and collection hooks can run.

### 5.3 Trace and diagnose before fixing

| Step | Write → read | Read → write |
|---|---|---|
| First ledger consumer | `test_add` appends 25 | `test_empty` sees empty tuple |
| Second ledger consumer | `test_empty` sees `(25,)` → failure | `test_add` appends 25 → success |
| First RNG consumer | `test_consume_rng` advances generator | `test_first_draw` reads first value |
| Second RNG consumer | `test_first_draw` reads second value → failure | `test_consume_rng` checks second value in interval → success |

The same application and same assertions are used. The relevant hidden input is which test consumes fixture state first. The dependency graph says session scope permits reuse; the `Ledger` object and RNG actually hold mutable state. This is a test-architecture defect. There is no evidence here of a faulty `Ledger.add` or Python random implementation.

Save the pre-fix conftest, test IDs, order, command, exit status and traceback in private evidence notes. If both orders fail, check whether the fixture creates a global, whether plugins changed collection, and whether the environment is clean. If both pass in the faulty phase, verify collection and that you didn't already apply the repair. Do not modify assertions to fit the current output.

### 5.4 Repair the ownership boundary (phase B)

Replace the faulty fixture implementation with the following. The tests and product remain unchanged. The actual order-pollution fix is the removal of the two session-scope declarations. The complete replacement also adds the independent report-file fixture needed later. In a tracked lab, you may make the scope-only correction first and inspect it with `git diff -- conftest.py`, then add the report-file fixture in a separate change.

**File: `conftest.py` (phase B, final complete file)**

```python
import random
from collections.abc import Iterator
from pathlib import Path

import pytest

from job import Ledger


@pytest.fixture
def ledger() -> Ledger:
    return Ledger()


@pytest.fixture
def rng() -> random.Random:
    return random.Random(7)


@pytest.fixture
def report_file(tmp_path: Path) -> Iterator[Path]:
    path = tmp_path / "report.txt"
    try:
        path.write_text("0\n", encoding="utf-8")
        yield path
    finally:
        path.unlink(missing_ok=True)
```

The fixture's default scope is function. Its construction creates new state for each test. The `report_file` fixture is introduced for section 7; if reviewing the scope-only fix first, add its imports and definition afterwards as a separate change. No test needs to know what ran before it. Every test's reference RNG is independent. A `try/finally` wraps acquisition and use of the synthetic file, so an exception during writing or after the fixture yields still triggers the cleanup attempt; unexpected cleanup errors are visible, not swallowed.

Rerun the same two file orders and the read-only case. Expected: 4 passed in each complete order and 2 passed when read runs alone. Rerun `--setup-show` to observe function-level setup/teardown. Do not replace the first-draw assertion with a range assertion; that would remove the test's reproducibility contract rather than fix the state.

### 5.5 Acceptance criteria and evidence

- A05-01: read-alone green, write → read red for the specified two assertions, reverse green, with identical application and tests.
- A05-02: function-scoped repair, unchanged test bodies, both orders and single-file selection green, recorded fixture lifetimes.
- A05-03: explain the exact object and state that leaked; explain why a new outer fixture returning a global object would not fix it.

Keep fault and fixed versions in separate local commits or evidence copies. At the end, keep phase B in the lab. Do not leave deliberately broken fixture scope in a production suite. In section 9 you will replay both configurations with a bounded diagnostic campaign.

## 6. Guided laboratory B — protect the oracle and contracts

**Difficulty:** Intermediate. **Goal:** Preserve a meaningful product test suite while removing flakiness. **Inputs:** Small synthetic ledger values. **Output:** Tuples, integer totals or specific errors, with unchanged state on rejection.

**File: `tests/test_contract.py`**

```python
import pytest

from job import Ledger


@pytest.mark.parametrize("amount", [0, 1000])
def test_boundaries(ledger: Ledger, amount: int) -> None:
    ledger.add(amount)
    assert ledger.report() == (amount,)
    assert ledger.total() == amount


@pytest.mark.parametrize("amount", [-1, 1001])
def test_range_rejection(ledger: Ledger, amount: int) -> None:
    ledger.add(10)
    with pytest.raises(ValueError, match="out of range"):
        ledger.add(amount)
    assert ledger.report() == (10,)
    assert ledger.total() == 10


@pytest.mark.parametrize("amount", [True, 1.5, "25"])
def test_type_rejection(ledger: Ledger, amount: object) -> None:
    ledger.add(10)
    with pytest.raises(TypeError, match="must be an integer"):
        ledger.add(amount)  # type: ignore[arg-type]  # deliberate invalid input
    assert ledger.report() == (10,)


def test_report_is_snapshot(ledger: Ledger) -> None:
    ledger.add(10)
    old_report = ledger.report()
    ledger.add(20)
    assert old_report == (10,)
    assert ledger.report() == (10, 20)
    assert ledger.total() == 30
```

Run:

```text
python -m pytest --disable-plugin-autoload -q tests/test_contract.py
```

Expected: 8 passed. Python booleans are subclasses of `int`; the `type(amount) is not int` check enforces the deliberately narrow contract. The type annotation on `Ledger.add` is not runtime validation, hence the explicit exception. The narrow type-checker ignore documents the deliberate contract violation by the test; do not use it to silence genuine type errors elsewhere. An exception test also checks state, so a function that appends then raises is not accepted.

**Negative control:** in a disposable working copy change the maximum from 1000 to 999 in `job.py`, without modifying the test contract. Run the boundary cases; the 1000 case must fail for the intended reason and 0 still pass. Restore the exact original line and rerun the tests. This proves the suite still detects a real boundary regression after the isolation fix. It does not measure overall mutation score. Acceptance A05-04: all 8 contract tests pass after restoration; save red/green evidence and the minimal diff. If you accidentally introduce a syntax error, it is not the expected behavioral failure.

## 7. Guided laboratory C — control time, environment, I/O and cleanup

**Difficulty:** Intermediate. **Purpose:** Make the dependency boundaries visible, exercise real failure contracts with local inputs, and prove restoration on an intentionally failing test. This continues phase B. The file fixture defined in §5.4 is required. No network, credentials, service account, database, real clock changes or machine-level configuration changes are needed.

### 7.1 Contracts and complete tests

The due-date function takes synthetic integer clock ticks. A job is due at or after its deadline. Negative ticks and wrong types are rejected explicitly. `read_mode()` reads only the fictional variable `FLAKY_LAB_MODE`: the absence of the variable means `batch`, `preview` is a valid override, and an unrecognized value raises. `job_status()` obtains a status from an injected callable: `ready` and `pending` are accepted; unexpected status strings are rejected; a `TimeoutError` propagates to the caller. The function has no retry or network behavior, by design. For a real service, its adapter and higher-level failure policy would need separate tests.

**File: `tests/test_dependencies.py`**

```python
import os
from pathlib import Path

import pytest

from job import due, job_status, read_mode


@pytest.mark.parametrize(
    "now, deadline, expected",
    [(9, 10, False), (10, 10, True), (11, 10, True), (0, 0, True)],
)
def test_due(now: int, deadline: int, expected: bool) -> None:
    assert due(now, deadline) is expected


def test_negative_tick() -> None:
    with pytest.raises(ValueError, match="nonnegative"):
        due(-1, 10)


def test_invalid_tick_type() -> None:
    with pytest.raises(TypeError, match="integers"):
        due(True, 10)


def test_default_mode(monkeypatch: pytest.MonkeyPatch) -> None:
    monkeypatch.delenv("FLAKY_LAB_MODE", raising=False)
    assert read_mode() == "batch"


def test_preview_mode(monkeypatch: pytest.MonkeyPatch) -> None:
    # Establish a known baseline rather than assuming the user's environment.
    monkeypatch.delenv("FLAKY_LAB_MODE", raising=False)
    with monkeypatch.context() as patch:
        patch.setenv("FLAKY_LAB_MODE", "preview")
        assert read_mode() == "preview"
    assert "FLAKY_LAB_MODE" not in os.environ
    assert read_mode() == "batch"


def test_invalid_mode(monkeypatch: pytest.MonkeyPatch) -> None:
    monkeypatch.setenv("FLAKY_LAB_MODE", "invalid-lab-mode")
    with pytest.raises(ValueError, match="unsupported mode"):
        read_mode()


def test_status() -> None:
    seen: list[str] = []

    def fake_fetch(key: str) -> str:
        seen.append(key)
        return "ready"

    assert job_status(fake_fetch, "job-1") == "ready"
    assert seen == ["job-1"]


def test_pending_status() -> None:
    assert job_status(lambda key: "pending", "job-1") == "pending"


def test_invalid_status() -> None:
    with pytest.raises(ValueError, match="unsupported status"):
        job_status(lambda key: "unknown", "job-1")


def test_timeout_status() -> None:
    def offline_fetch(key: str) -> str:
        raise TimeoutError("synthetic timeout")

    with pytest.raises(TimeoutError, match="synthetic timeout"):
        job_status(offline_fetch, "job-1")


def test_report_write(report_file: Path) -> None:
    report_file.write_text("25\n", encoding="utf-8")
    assert report_file.read_text(encoding="utf-8") == "25\n"


def test_report_initial(report_file: Path) -> None:
    assert report_file.read_text(encoding="utf-8") == "0\n"
```

Run:

```text
python -m pytest --disable-plugin-autoload -q tests/test_dependencies.py
python -m pytest --disable-plugin-autoload -q tests/test_dependencies.py::test_report_write tests/test_dependencies.py::test_report_initial
python -m pytest --disable-plugin-autoload -q tests/test_dependencies.py::test_report_initial tests/test_dependencies.py::test_report_write
python -m pytest --disable-plugin-autoload -q tests/test_dependencies.py::test_preview_mode tests/test_dependencies.py::test_default_mode
python -m pytest --disable-plugin-autoload -q tests/test_dependencies.py::test_default_mode tests/test_dependencies.py::test_preview_mode
```

Expected: 15 passed in the complete dependency file; 2 passed for each pair order. Count the four parametrized due cases separately. Note why checking a specific timeout exception is not the same as waiting for a real connection to time out. The fake raises immediately; it verifies propagation and not a network client's deadline configuration. A real adapter could fail in other ways. The file tests exercise a real small filesystem operation; they are not a full durability, disk-full or adversarial-path test. No timing-sensitive `sleep` assertion is present.

### 7.2 Trace dependency ownership and restoration

- `due(9, 10)` returns `False` regardless of the OS wall clock. At 10 it returns `True`. Explicit tick values eliminate the hidden dependency entirely rather than making a global clock patch.
- `test_preview_mode` first removes the variable for this test, then creates a narrow patch context. On leaving the context, the variable returns to absent. The outer fixture restores the pre-test value (or absence) when the test ends. We intentionally verify the inner restoration within the same test, not by requiring another test to run afterwards.
- `test_status` supplies a callable. The observed key and returned value are both checked; a fake that is never called cannot satisfy this test. `test_timeout_status` exercises failure handling at the dependency boundary without opening a socket.
- Both report tests request a unique path and create their own starting content. The file-writing test cannot contaminate the other through a fixed working-directory filename. The file fixture attempts unlink even when a test assertion raises. The temporary parent directory is managed by pytest and may remain for diagnostic retention.

### 7.3 Negative control: cleanup after a failed assertion

**File: `experiments/test_cleanup_failure.py`**

```python
from pathlib import Path


def test_cleanup_after_failure(report_file: Path) -> None:
    report_file.write_text("99\n", encoding="utf-8")
    assert report_file.read_text(encoding="utf-8") == "0\n"
```

This experiment is deliberately false, not an application contract. It provides a red run that allows us to verify resource cleanup after failure. Run it only in the lab. Choose a new, nonexistent path named `cleanup-proof` in the lab directory; if it already exists, choose a different unused name and adjust both commands. Never point `--basetemp` at existing data: pytest can delete the base directory before use.

```text
python -m pytest --disable-plugin-autoload --basetemp=cleanup-proof -q experiments/test_cleanup_failure.py
python -c "from pathlib import Path; p = Path('cleanup-proof'); assert p.is_dir(); assert not list(p.rglob('report.txt')); print('no report.txt remains')"
```

Expected: one failed assertion showing `99` versus `0`; then the independent file search finds no `report.txt` under the dedicated base. The file existed during the failing test because its contents were read. Do not ignore the red result: record it with the label `expected negative control`. The second command checks the postcondition in a separate process. A nonexistent base or a collection error is not successful cleanup evidence. The `assert` statements in this diagnostic command assume Python is not run with optimization (`-O`); production validation must use explicit checks. Remove the lab's own generated `cleanup-proof` directory after review through your file manager or trusted workspace cleanup. Do not delete arbitrary directories.

**Acceptance A05-05:** all 15 dependency tests and four selected pair orders pass, the deliberately false experiment fails at the expected assertion, and its report file is absent afterwards. Explain what monkeypatch does not restore and why a fixture's cleanup can itself fail. Record actual command results. If the resource remains, inspect whether the fixture actually reached setup, the handle is still open, or cleanup threw a permission error; fix resource ownership rather than deleting the evidence and claiming success.

## 8. Guided laboratory D — distinguish flaky orchestration from a real product race

**Difficulty:** Advanced within the lesson. **Prerequisites:** M19 locks, shared memory, futures and exception handling. **Purpose:** Create a bounded, deliberately coordinated interleaving to expose a lost update and test an isolated correction. The interleaving is a deterministic model of a race, not a claim that arbitrary uninstrumented code will fail with the same frequency. Full concurrency-test architecture is deferred to M20.07.

### 8.1 The lost-update contract

Two workers must each increment a counter by one, starting at zero. After both finish, the observable result must be 2. A read-modify-write sequence is not safe merely because each individual operation looks simple.

```text
Worker A reads 0                 Worker B reads 0
           |                            |
           +---- both reads completed --+
           |                            |
Worker A stores 1                Worker B stores 1

Observed result: 1. Required result: 2.
```

The wrong result is a product-level invariant violation for the instrumented unsafe counter, not a test that should be made less strict. The barrier deliberately coordinates the unsafe sequence so the defect does not depend on winning a scheduling lottery. The corrected counter locks the read/write sequence. A rendezvous before acquiring the lock ensures both workers are ready; it must not be inside a critical section that the other worker needs to enter.

**File: `race_demo.py`**

```python
from collections.abc import Callable
from concurrent.futures import ThreadPoolExecutor
from threading import Barrier, Lock


def unsafe_increment(state: dict[str, int], rendezvous: Callable[[], int],
                     lock: Lock) -> None:
    # Deliberate fault: both workers read the old value before either writes.
    before = state["count"]
    rendezvous()
    state["count"] = before + 1


def locked_increment(state: dict[str, int], rendezvous: Callable[[], int],
                     lock: Lock) -> None:
    rendezvous()  # Wait before taking the lock.
    with lock:
        state["count"] = state["count"] + 1


def run_pair(increment: Callable[[dict[str, int], Callable[[], int], Lock],
                                 None]) -> int:
    state = {"count": 0}
    barrier = Barrier(2, timeout=3)
    lock = Lock()
    with ThreadPoolExecutor(max_workers=2) as pool:
        futures = [pool.submit(increment, state, barrier.wait, lock)
                   for _ in range(2)]
        for future in futures:
            future.result(timeout=6)
    return state["count"]
```

The `Lock` type is a class in Python 3.13; earlier versions had different implementation/API details. This is a 3.13 teaching baseline. A barrier has two participants here and times out if they do not rendezvous. A `Future` is a handle to a submitted operation; retrieving its result raises a worker exception in the caller, rather than treating a failed worker as successful. This small specimen returns a count only if both result retrievals succeed; it propagates the first exception encountered and does not aggregate multiple worker failures. The executor context manager waits for submitted work on exit. **A timeout on `future.result()` does not terminate a running thread**; do not use the context manager as a universal hang guarantee. This particular worker code has bounded rendezvous and finite local work; an arbitrary blocked worker or system stall is not covered. The outer diagnostic runner in §9 uses a process timeout for small owned serial tests; broader subprocess/tree termination design belongs in 20.06–07. Do not introduce unbounded worker operations in this exercise.

**File: `tests/test_race.py`**

```python
from race_demo import locked_increment, run_pair


def test_two_workers_increment() -> None:
    assert run_pair(locked_increment) == 2
```

**File: `experiments/test_race_failure.py`**

```python
from race_demo import run_pair, unsafe_increment


def test_lost_update() -> None:
    assert run_pair(unsafe_increment) == 2
```

Run the expected-failure experiment and the repaired case separately:

```text
python -m pytest --disable-plugin-autoload -q experiments/test_race_failure.py
python -m pytest --disable-plugin-autoload -q tests/test_race.py
```

Expected: the unsafe counter fails with actual 1, expected 2; the locked counter passes. A barrier timeout is a different result from a lost update; investigate scheduling/setup if that happens. Compare the two implementations: they share the same required postcondition and starting state. The difference is that the read-modify-write sequence is protected under one lock. This exercise does not establish that every production counter update is safe, nor that the barrier simulates every possible thread interleaving. The operating system may schedule workers differently on another machine. The GIL is not a general guarantee of atomicity across a series of operations; in free-threaded builds even more assumptions require explicit review.

### 8.2 A safer completion strategy in real tests

For a worker test, prefer a completion event, queue result, joined future, or an explicit callback signaling the contract. Set a finite budget suited to the environment and treat failure to complete as a recorded failure or timeout to investigate. When testing business deadlines, inject a clock instead of waiting. When testing real resource contention, run a separate bounded stress or integration test with a representative workload. Never silently add retries or broad exception handling. Also, don't use locks merely to serialize the test if production behavior is meant to be concurrent: test the concurrency contract at the relevant boundary.

**Acceptance A05-06:** reproduce the exact lost-update failure (not an infrastructure error); verify the corrected implementation passes; explain why reading before the barrier causes both workers to see zero; explain what would happen if the barrier were inside a lock held by one worker; identify the residual timeout and scheduling limitations. Keep the unsafe experiment out of normal required regression collection, but keep the fixed test in it.

## 9. Guided laboratory E — measure instability with bounded, reproducible attempts

**Difficulty:** Intermediate–advanced. **Purpose:** Capture first-attempt evidence for different orders. This diagnostic campaign uses fresh processes rather than repeatedly invoking `pytest.main()` inside a live interpreter, which may keep imported modules and their state. It neither reruns only failures nor reports a last-pass result as a success. It deliberately varies order, so the result is **an order-sensitivity experiment**, not an estimate of production failure probability.

### 9.1 Design the campaign before looking at the result

Choose the four known node IDs and eight attempts, including both deterministic file orders and six shuffled node orders. Seed the ordering generator with 17. Record the actual list of node IDs for every run; a seed alone is insufficient for replay. Every child starts from the lab root. Capture its status and output, record timeout and infrastructure errors separately, and require that the normal gate fails if any selected attempt fails. The runner accepts only the local `broken` or `fixed` phase, and its output file is created exclusively so evidence cannot be overwritten accidentally. This is a small diagnostic harness, not a general test orchestrator or adversarial subprocess sandbox.

**File: `run_orders.py`**

```python
import argparse
import json
import os
import random
import subprocess
import sys
from pathlib import Path

ROOT = Path(__file__).resolve().parent
NODES = (
    "tests/test_write.py::test_add",
    "tests/test_write.py::test_consume_rng",
    "tests/test_read.py::test_empty",
    "tests/test_read.py::test_first_draw",
)


def campaign(phase: str) -> int:
    if phase not in {"broken", "fixed"}:
        raise ValueError("unknown phase")
    seed = 17
    rng = random.Random(seed)
    orders = [list(NODES), list(reversed(NODES))]
    for _ in range(6):
        order = list(NODES)
        rng.shuffle(order)
        orders.append(order)

    env = os.environ.copy()
    for name in ("PYTEST_ADDOPTS", "PYTEST_PLUGINS", "PYTHONPATH"):
        env.pop(name, None)
    any_failure = False
    any_unresolved = False
    path = ROOT / f"evidence-{phase}.jsonl"
    # Exclusive creation preserves earlier evidence. Use an owned lab only.
    with path.open("x", encoding="utf-8") as output:
        for number, order in enumerate(orders, start=1):
            argv = [sys.executable, "-m", "pytest",
                    "--disable-plugin-autoload", "-q", *order]
            record = {"phase": phase, "seed": seed, "attempt": number,
                      "order": order, "argv": argv}
            try:
                result = subprocess.run(
                    argv, cwd=ROOT, env=env, shell=False, timeout=20,
                    capture_output=True, text=True, encoding="utf-8",
                    errors="replace", check=False,
                )
            except subprocess.TimeoutExpired:
                record.update(status="timeout", returncode=None)
                any_unresolved = True
            except OSError as exc:
                # Do not store arbitrary exception text or the environment.
                record.update(status="launch_error", returncode=None,
                              error_type=type(exc).__name__)
                any_unresolved = True
            else:
                code = result.returncode
                record.update(status="completed", returncode=code,
                              stdout=result.stdout, stderr=result.stderr)
                if code == 1:
                    any_failure = True
                elif code != 0:
                    any_unresolved = True
            output.write(json.dumps(record, ensure_ascii=True) + "\n")
            output.flush()
            print(f"{number}: {record['status']} {record['returncode']}")
    return 2 if any_unresolved else int(any_failure)


def main() -> int:
    parser = argparse.ArgumentParser()
    parser.add_argument("phase", choices=("broken", "fixed"))
    args = parser.parse_args()
    return campaign(args.phase)


if __name__ == "__main__":
    raise SystemExit(main())
```

Walk through the control flow. The list `orders` is created first, independent of the results. Each `argv` contains only the current interpreter, fixed flags and fixed node IDs. A shell is not involved. `check=False` allows the harness to record nonzero exit codes instead of raising immediately. It does **not** convert a failure into success: the final code is 1 if at least one pytest invocation returned 1 and no unresolved status was seen, or 2 if any timeout, launch error or other nonzero status occurred. Exit 1 here includes possible setup/teardown failures; inspect the child report before labeling it an assertion failure. No-test collection (exit 5) is unresolved, not a successful experiment. A `0` child status alone cannot prove all four nodes were actually executed; for this trusted small lab inspect its report and collected inventory. If you adapt this harness to required gates, use the independent inventory and report checks from M20.03 and M20.12.

The child has a 20-second timeout for these small known tests; process startup may itself not be interruptible immediately, and this timeout is not a guarantee about arbitrary descendants. Captured output is buffered in memory and written to the local evidence file. The limit of eight known small test runs is intentional; do not adapt this directly to unbounded or untrusted output. Timeout records omit partial output in this simple harness, so retain additional bounded diagnostic artifacts if needed. Flush does not guarantee durable storage during power loss. A failed write or pre-existing evidence file raises an exception; do not treat a partially written log as a complete campaign. Do not print or attach inherited environment variables or run this against private data. The subprocess section in M20.06 develops more robust process contracts.

### 9.2 Execute and preserve the evidence

Save phase B `conftest.py` in a trusted local copy. Temporarily restore the initial phase A fixture code for this controlled campaign. Run the first command below. Expect a nonzero campaign result because the first order deterministically exposes both leaks. Restore the complete phase B fixture code regardless of whether the campaign succeeds or fails. Confirm the fixture source diff and run the second command. Run the complete suite after the fixed campaign. Do not leave the broken fixture in the final workspace.

```text
python run_orders.py broken
python run_orders.py fixed
python -m pytest --disable-plugin-autoload --collect-only -q
python -m pytest --disable-plugin-autoload -q
```

Expected: `evidence-broken.jsonl` contains eight records, at least one red and one green; `evidence-fixed.jsonl` contains eight records with exit 0 for each run (subject to environment). Every successful pair campaign attempt reports 4 passed; the default suite collects 28 cases (4 order probes, 8 ledger contracts, 15 dependency tests, 1 concurrency test) and passes all 28. The two intentional-failure experiments are not collected by the default command. They must have their separately recorded expected outcomes from §§7–8. If a file already exists, archive the reviewed evidence in the private lab before rerunning; never overwrite an earlier failed campaign to obtain a green record. Record exact code revision and dependency versions with each phase. For a failed phase A node sequence, replay its stored command on the same code/environment once and compare failure signatures. A one-off repeat is an investigation, not permission to discard the first result.

### 9.3 Interpret reliability measurements correctly

Define the unit of measurement first. An **attempt** may be a test execution or an entire suite invocation; never mix them. A run with two failed tests is one failed suite attempt, not two failed suite attempts. Record separately: completed valid attempts, passing attempts, failing attempts, skipped/deselected items, timeouts, launch failures, interrupted runs and collection errors. For per-test measurements, use the actual status of a named test on each eligible attempt; pytest's JUnit report is one possible data source (M20.12). Do not infer individual outcomes from a suite exit code.

For a fixed set of planned comparable attempts, let `P` be valid passing outcomes, `F` valid failing outcomes and `U` unresolved or not-executed outcomes. With `N = P + F + U`:

```text
Observed failure fraction among completed comparable attempts = F / (P + F)
Observed pass fraction among completed comparable attempts    = P / (P + F)
Unresolved fraction of planned attempts                       = U / N
```

Report a fraction as undefined if its denominator is zero. Always report counts beside percentages. A skipped required test is not a completed passing result. In the order experiment, the complete inputs are intentionally different; report an *order-campaign failure fraction*, not a probability for random production traffic. For repeat campaigns under a fixed plan, track first-attempt failure fraction and the number of test IDs observed both passing and failing. Example (illustrative, not a benchmark): 20 comparable attempts produce 17 passes, 2 assertion failures, 1 timeout. Completed failure fraction = 2/19 ≈ 10.53%; unresolved fraction = 1/20 = 5%. There is evidence of instability if the same test/contract and revision produced both outcomes. There is insufficient evidence to decide whether the timeout had the same root cause.

If a suite contains 100 tests and a diagnostic repeats all of them 10 times, that is 1,000 planned test executions, not 1,000 independent trials. If five test IDs show both pass and fail, the observed unstable-test proportion is 5/100 = 5% of eligible tested IDs (provided all 100 had valid repeated observations and the same selection policy). If another 10 were never collected, report that missing inventory separately. The percentage depends on the campaign design and is not a universal reliability rate.

### 9.4 Probability and the limits of repeated green

Suppose, purely as a mathematical model, each comparable execution fails independently with fixed probability `p`. Then the chance of seeing **no failure** in `n` executions is `(1 - p)^n`. The chance of seeing at least one is `1 - (1 - p)^n`. If `p = 0.02` and `n = 20`, the probability of observing at least one is about 33.24%; the chance of seeing no failure is about 66.76%. Even with a genuine 2% independent failure probability, twenty green attempts would be quite plausible. To reach 95% detection probability under that model:

```text
1 - (1 - p)^n >= 0.95
(1 - p)^n <= 0.05
n >= log(0.05) / log(0.98) ≈ 148.28
minimum whole number n = 149
```

The model assumes independent identical trials and known `p`. Real flaky failures can cluster around a particular order, load, cache state or external incident; the assumption may be false. Do not use 149 as an engineering mandate, estimate `p=0` after a green run, or make a guarantee from this calculation. Deliberately exercising both relevant orders can be more informative than 149 identical isolated attempts that never create the interfering state. A small campaign falsifies certain assumptions; it does not certify absence of flakes.

**Acceptance A05-07:** collect both evidence logs, account for all eight planned attempts per phase, inspect outcomes rather than just last exit status, calculate the observed order-campaign failure fractions using valid completed attempts, and explain how the fixed architecture addresses the root cause. Verify that an attempt to overwrite an existing evidence file fails visibly. Demonstrate the complete 28-test suite with the repaired source and preserve the default test inventory. If actual results differ from predictions, record and investigate; do not fabricate the expected outcome.

## 10. Systematic flaky-test investigation runbook

### 10.1 Preserve the first failure

Start with a failing test ID and a report, not a proposed fix. Record revision (and whether the working tree was dirty), test inventory, interpreter/tool versions, OS, relevant safe configuration flags, worker count, seed and actual input/order, phase of failure, elapsed time, exit status and the first relevant traceback. If external dependencies were involved, record authorized synthetic request IDs, response class and service version without tokens or payloads. If the failure occurred in CI, keep the original job artifact. A screenshot of a green rerun is not evidence that the first failure was invalid.

### 10.2 Reproduce and discriminate

1. Run the failing test alone on the same revision. Record success/failure; a green result only changes your hypothesis.
2. Run it with the immediately preceding tests, preserving order. Try the reverse order. Reduce the candidate preceding set while preserving the failure. Use the smallest relevant scope, not a massive brute-force search.
3. Compare fixture setup and teardown using `--setup-show`. Inspect mutable state references, global caches and process settings. Review `--collect-only` output; plugin/configuration differences can change what ran.
4. Fix explicit input/environment differences first in an owned test environment. Use local deterministic substitutes, a known seed, explicit clock inputs and a unique temporary path. Capture concrete input, not only a seed.
5. Compare serial and bounded concurrent execution, with controlled worker counts and unique resource ownership. Inspect exceptions from all workers. If only concurrency fails, determine whether the expected product behavior permits that schedule.
6. Separate product, test and infrastructure hypotheses. A failing import, killed process, disk error, service schema mismatch and an assertion mismatch are different observations. A real product defect under concurrent execution must remain red until fixed.
7. Reduce to the smallest reproducer without losing the cause. Change one variable at a time, predict what should happen, execute, compare. Record hypotheses that were falsified.

Useful pytest tools (run in the intended root):

| Tool | Appropriate use | Limitation |
|---|---|---|
| `--collect-only -q` | Inspect actual collected node IDs | Does not execute assertions; imports and hooks may run. |
| `--setup-show` | Inspect fixture lifetimes in an actual run | Adds output; may perturb timing; not a dry run. |
| `--durations=5` | Identify slow setup/test/teardown entries | Timing observations depend on environment; not proof of a flake. |
| `-x` | Stop quickly at first failure during diagnosis | Does not establish full-suite success. |
| `--lf` | Revisit cached last-failed cases | Uses cache and intentionally changes selection; may omit the polluting predecessor. Never use as a full gate. |
| `--disable-plugin-autoload` | Reduce third-party auto-load interference in a controlled run | Does not disable built-in, explicitly loaded or local plugin code. |
| Exact file/node IDs | Replay minimal known order | Collection hooks can reorder/deselect; inspect collected inventory. |

Optional tools include pytest-randomly for randomized order/seed support, pytest-xdist for parallel workers and pytest-rerunfailures for additional diagnostic attempts. They are not required here. Their options, supported versions, behavior and provenance must be verified before use; a plugin may reset RNG state and conceal a shared-state symptom, or change ordering and fixture lifetimes. Do not install unknown plugins merely because an AI assistant suggests them. An auto-rerun plugin that reports a final pass may hide earlier failures unless reports and gating policy preserve them. The manual order campaign needs none of these plugins.

### 10.3 Correct, verify and prevent recurrence

The correction should address an identified mechanism: isolate a fixture, close a resource, inject a clock, give each worker a unique namespace, propagate an exception, implement proper locking or repair an actual API contract. Do not simply move the test to a convenient order. Preserve independently calculated expected values, test IDs and checks of side effects. If the contract changes, review that separately with the owner; do not rewrite the oracle to match the observed failure.

Verify the original reproducer first, then reverse/other relevant orders, a bounded repeat campaign, normal and invalid input, negative control against a meaningful defect, and the complete required test suite. Check cleanup even when an assertion fails. Inspect the Git diff for hidden skip/xfail markers, excluded directories, weakened assertions, new broad mocks, reduced collection, plugin changes or CI error suppression. Document untested runtime versions, environment conditions and concurrency schedules. A single repaired example is not evidence that all project tests are isolated.

### 10.4 Failure triage example

A synthetic incident: `test_default_mode` passes on its own but fails after a test of preview mode. Before changing application code, compare the observed environment state to the absent-variable contract. If an earlier test assigned `os.environ["FLAKY_LAB_MODE"] = "preview"` without restoration, the smallest explanation is process-wide leakage. Use a function-scoped `monkeypatch` or `monkeypatch.context()` and test both mode paths. If the real product sometimes applies the wrong mode despite explicit configuration, the test exposed a product problem; validate the configuration precedence from M18 instead of patching around it. If the CI job intentionally sets `FLAKY_LAB_MODE`, decide whether the default-mode test is a unit check that should explicitly unset it or an integration test of deployment configuration that should assert the configured value. The test contract determines the correct fix.

## 11. Retries, temporary quarantine and quality gates

### 11.1 Why rerunning until green is not a fix

Rerunning a test can help identify instability, but does not remove a race, contaminated state or invalid assumption. Consider a test with an initial failure, then two passes. Report all three. Reporting only the final pass discards the evidence that the suite cannot reliably classify the revision. Unlimited reruns waste compute and can hide meaningful product failures. A test may pass after retries because its dependencies recovered, because a new process reset state, or because the failing schedule was not repeated. None demonstrates that the issue was resolved.

A retry of a *production operation* (M18) has its own idempotency, bounds and failure contract. A retry of a *test* to explore instability is a diagnostic policy. Do not conflate them. If the product retries a request, test that behavior explicitly, including the exhausted-retry result. Do not retry the test until its assertion happens to pass.

### 11.2 Quarantine as a time-limited risk decision

Sometimes an unstable, noncritical test blocks development while its underlying cause is investigated. Quarantine may be considered only under the project's approved policy. It is not automatic, not a repair, and not appropriate for silently dropping a critical security, data integrity or financial control. Where a required safety gate cannot be trusted, block the release or obtain an explicit risk decision from authorized owners with adequate compensating evidence.

Illustrative quarantine record (not approved governance):

| Field | Example |
|---|---|
| Test ID and revision | `tests/test_adapter.py::test_remote_schema`, exact commit |
| Failure evidence | Original run IDs, reproducible safe error signature, environment/seed/order |
| Classification | Unknown root cause; suspected remote dependency instability |
| Risk / affected contract | Integration schema mismatch may escape unit tests |
| Owner and tracking issue | Named responsible role and issue ID |
| Compensating verification | Deterministic local schema check plus separate authorized integration run |
| Policy and approval | Explicit reviewer decision, visible separate failing status |
| Expiry | Specific date according to project policy; renew only after documented review |
| Exit criteria | Root cause addressed, failing case reproduced, stable targeted and complete suite, reviewer verifies no missing tests |

If quarantined, continue running and reporting it separately where safe, and keep its failure/skip count visible. Do not delete tests, abuse a non-strict `xfail`, turn off warnings, use `|| true`, loosen a gate without approval or drop failure artifacts. An expected failure can be useful for a known tracked defect, but a strict unexpected pass still needs review; it is not the same as solving the defect. The normal gate must not silently treat omitted required checks as passing. Record the number of quarantined and expired tests and whether the actual gate covers every required behavior. A candidate with unresolved required checks is blocked, not released by default.

### 11.3 Reliability monitoring and cost trade-offs

A team might monitor per-test first-attempt failure fraction, tests with pass/fail variation under comparable conditions, failure signatures, unresolved attempts, duration distribution, quarantine age and missing test inventory. Set thresholds only with an explicit owner, sample plan and risk model. Avoid a single global "flake rate" that hides a critical path in a large suite. Use a short bounded diagnostic campaign for known order dependence; reserve broader repeated runs for high-risk or hard-to-reproduce scenarios. Every extra attempt costs time, compute, disk, and possibly service quota. If a suite takes 90 seconds per serial invocation, 8 invocations take approximately 720 seconds of suite execution (12 minutes) plus orchestration/setup overhead, assuming similar duration. Parallel execution may reduce wall-clock time while increasing concurrent resource demand. These are illustrative estimates, not benchmarks.

Test isolation is also a maintainability investment: rebuilding a small object per test has low overhead but improves debugging; spinning a full database for each test can be expensive. Reuse immutable inputs or expensive services only with explicit namespace and cleanup guarantees. Measure before widening fixture scope. Never trade correctness or safety for an attractive test-duration metric.

## 12. Practical engineering pitfalls, security and compatibility

| Pitfall | Why it misleads | Corrective action |
|---|---|---|
| Reset a global at the start of every test without reviewing its owner | Can mask state leakage and leave state after the test | Prefer independent instances; if reset is unavoidable, scope and restore it explicitly. |
| Add sleeps until timing test passes | Does not establish completion or correct scheduling | Synchronize on observable state and test deadline semantics separately. |
| Share a seeded RNG across tests | Its state changes as values are consumed | Construct local generator for each case, record seed and failing input. |
| Assume identical seed means identical experiment | Version, algorithms, hash order, input order and schedules can differ | Store actual order/input and versions. |
| Mock the entire product | Can remove the defect from the exercised path | Mock only the dependency boundary; assert real product outcome. |
| Use shared temp filenames or `--basetemp` on existing data | Collisions, destructive cleanup, persistent pollution | Unique private directories and safe ownership. |
| Ignore worker failures | Parent test may assert before work completes or miss an exception | Retrieve worker results and bound synchronization. |
| Catch every exception and rerun | Hides root cause and infrastructure errors | Preserve original outcome; distinguish failure, error and timeout. |
| Install an unknown plugin or load uncontrolled test code | Plugins/collection can execute arbitrary code and alter reports | Verify provenance, pin approved dependencies, isolate execution. |
| Print full environment/config or upload raw diagnostics | May expose credentials and sensitive inputs | Allowlist safe fields, redact artifacts and use synthetic fixtures. |

### 12.1 Trust boundaries and failure recovery

In the lab, the learner controls all Python and pytest source, conftest, node IDs, output paths and fixtures. Test collection is code execution; never assume running `--collect-only` on an untrusted repo is safe. Keep the lab under an owned directory, avoid administrator privileges, avoid production or public endpoints, and review dependency provenance before installation. Do not run test code generated by an unknown source with credentials or valuable files accessible. The examples do not provide an OS sandbox. Use separate test credentials and network isolation in real systems as appropriate; a `tmp_path` or a fake transport does not enforce network-denial policy for other code.

If a test aborts, recover deliberately: keep relevant sanitized logs, confirm all owned workers are terminated or cleaned up, remove only lab-owned temporary files, restore source and fixture scope, verify test selection, and rerun the fixed baseline. Do not touch system-wide settings. Do not delete a real `.env`, cache or database to make a test pass. If a real secret is exposed, follow the secure handling and rotation/revocation procedure from M17; do not simply redact the displayed value and assume the incident is resolved.

### 12.2 Versions and resource complexity

The code uses Python 3.13 and pytest 9.0.2 for teaching consistency. Other supported versions and OSes require their own compatibility checks. `Lock` typing behavior, import paths, filesystem operations, process signals, environment variable name case, path handling and time behavior may differ across platforms. Do not assume the same thread scheduling or process startup latency on Windows, macOS and Linux. Do not extrapolate to free-threaded builds or alternate interpreters. Use runtime matrices in 20.08. Standard-library-only product code does not make dependency or environment risks disappear: pytest and its dependencies also matter.

For a ledger of `m` items, `report()` constructs a tuple in O(m) time and O(m) additional space; `total()` traverses items in O(m) time and uses a constant number of accumulator references (integer arithmetic costs depend on magnitude). Appending has amortized O(1) list growth cost under ordinary CPython assumptions, not a strict bound per operation. These properties are not performance measurements. The lab uses a few tiny values. For `n` diagnostic attempts with `k` selected test IDs, order generation and stored order lists use O(nk) space/time ignoring execution; full process cost is the sum of invocation durations plus startup/orchestration overhead and output storage. Buffered logs use memory proportional to the child's emitted output. The code fixes n=8, k=4. The race uses two workers, one lock, one barrier and a small state object. Never scale these samples into an unbounded stress tool.

## 13. Industry applications and cross-discipline transfer

| Domain | Example flaky symptom | Better verification boundary |
|---|---|---|
| Software/backend engineering | A cached service instance retains a user setting between unit tests | New instance per test, explicit configuration, real local integration checks for lifecycle. |
| Data engineering | Shared intermediate output is overwritten by parallel pipeline tests | Per-run namespace, synthetic records, deterministic ordering contract, isolated storage and cleanup. |
| DevOps/SRE | Integration test fails when CI workers contend for a shared port | Allocate unique owned resources, separate infrastructure failures, retain first-attempt reports. |
| ML engineering | Data split and feature order vary due to global RNG or unordered collection | Local RNGs, concrete data split artifact, explicit feature order, contract/invariant tests; model evaluation is separate. |
| MLOps | A training smoke test consumes a stale cache or model artifact | Versioned immutable fixtures, clean artifact namespace, bounded smoke workload; test artifact provenance separately. |
| Generative AI engineering | A live LLM response differs even when prompt is unchanged | Deterministic fake for application plumbing, structured contract checks, separate authorized evaluations for real model variability; do not snapshot exact stochastic prose blindly. |
| Agent engineering | Tool-call order or external response changes with concurrent tasks | Fake tool adapters with explicit scenarios; assert permissions, side effects and state invariants, not incidental scheduling. |
| AI infrastructure | Concurrent inference workers share mutable metrics/queue state | Force a controlled interleaving, check conservation/cleanup invariants and use representative stress tests separately. |

The lesson teaches the Python-level verification boundary. It does not certify distributed reliability, security governance, model quality, reproducible GPU kernels or production SLOs. Reproducibility of stochastic ML training requires controls beyond Python's `random`, including framework and hardware-specific behavior, dataset versions and other relevant random generators; deterministic unit tests still help validate preprocessing and orchestration. Avoid claiming deterministic model output from a fixed seed or a mock.

## 14. Independent coding and engineering exercises (do not copy a solution)

Use the same Python and pytest baseline, a new owned lab directory per exercise, synthetic fixtures, small bounded workloads, approved dependencies only and no real service requests. Start with a written contract and independent expected values; implement without AI first. If blocked, consult the graduated hints in order, then record what you learned. For each deliver a minimal `README`, source, tests, environment/version record, exact collection and command results, original failure, root-cause explanation, focused diff, residual risks and cleanup verification. Run `python -m pytest --disable-plugin-autoload --collect-only -q` and the complete suite, and use the relevant approved style/type checks when available; if a tool is unavailable, record that limitation rather than claim execution. Do not change the established expected outcome or hide failures. All fault experiments must be explicitly selected in a separate disposable workspace; restore the repaired version afterwards.

### Exercise 1 — Mutable nested fixture and test-order dependency

**Level:** Intermediate. **Associated sections:** 3–6. **Objective:** Detect shared nested state even when a fixture has function scope.

Create `inventory.py`, `tests/conftest.py`, `tests/test_modify.py`, `tests/test_read.py` in `inventory-lab/`. Inventory records have unique item IDs and nonnegative integer stock. Use one synthetic record `{"id": "A", "stock": 2}`. `reserve(item, quantity)` subtracts a positive integer quantity if stock is sufficient; reject zero, negative, non-integer, boolean or excessive quantities without modifying stock. Choose and document distinct exception contracts for wrong type and invalid value. Two tests require a new record with stock 2. One reserves 1 and expects stock 1; the other reads initial stock 2. Create an intentional faulty fixture that shallow-copies an outer list containing the same mutable record. Run both file orders and show why one fails, then implement a factory or safe immutable template to rebuild nested state. Keep the real `reserve` behavior and original assertions.

**Cases:** stock 2 reserve 1 → stock 1; reserve all 2 → 0; reject 3 → unchanged; reject zero/negative/True/wrong type; snapshot of other record unchanged. Use two distinct records for the last case. No file or network side effects.

**Hints:** (1) Draw two outer lists and their inner references. (2) Inspect object identity as a diagnostic, not as the only oracle. (3) Construct a fresh dictionary from immutable data per test; don't rely on broad session reset.

**Acceptance:** failing order before repair, both orders green after, all boundary/rejection checks still detect a deliberately broken insufficient-stock condition, fixture lifetime justified. Review type hints, static checks if available, and no broad exception suppression. Demonstrate independently with an unseen quantity/record pair selected by a reviewer.

### Exercise 2 — Configuration and filesystem isolation

**Level:** Intermediate. **Associated sections:** 3, 4, 7. **Objective:** Prove restoration of process-global configuration and isolation of real local files.

Create `exporter.py`, `tests/test_exporter.py`, `tests/conftest.py` and a separate `experiments/` directory. `mode()` reads fictional `LAB_EXPORT_MODE`, defaults to `text`, and accepts `text` and `csv`; unknown values raise `ValueError`. `export(path, value)` writes a bounded single-line synthetic value (at most 80 characters, no newlines) using UTF-8 in a caller-supplied lab path. Choose and document exception contracts for invalid type, oversized and multiline data. No overwriting any file outside the lab. Either allow overwrite of the explicitly owned report path or refuse it, and test your documented policy. Initially demonstrate the danger of using one mutable environment assignment or shared file path in a disposable child test process. Then use narrow patches and `tmp_path`, a fixture with `try/finally` and explicit context-managed handles. Test both operation orders and verify cleanup after a deliberate assertion failure.

**Cases:** absent override → text; csv override; unknown mode; empty text (choose/document allowed or rejected); exactly 80 and 81 characters; multiline; simulated write failure via a local fake or injected writer; no output on rejected data. Do not change permissions on system files or fill a disk. Use a bounded local simulation for error paths, and separate real file success tests.

**Hints:** (1) Separate config reading from export. (2) Test restoration inside a patch context with a known baseline; don't depend on which test runs next. (3) Define ownership of temp artifacts before acquisition and assert post-failure cleanup in a separate diagnostic check.

**Acceptance:** full contract suite green, both orders green after fix, original failure captured, post-failure file cleanup or documented failure handling, no leaked fictional variable or real sensitive data. Explain why the fake writer cannot prove OS durability.

### Exercise 3 — Deterministic dependency and repeat-campaign analysis

**Level:** Intermediate–advanced. **Associated sections:** 3, 7, 9–11. **Objective:** Preserve a realistic behavioral oracle while controlling random input and service behavior.

Create `scheduler.py`, `tests/test_scheduler.py` and a small bounded campaign script in `scheduler-lab/`. A scheduler receives a list of eligible synthetic IDs, a current integer tick, a deadline, an RNG or choice callable, and a fake status dependency. At/after deadline it must reject work before invoking the dependency. Before deadline it may choose only an eligible ID; empty candidates return a documented explicit result; invalid candidate input raises a documented error. An injected timeout must propagate or return a documented failure without retrying. Test selection membership, deadline boundary, empty input, invalid data, success, timeout and whether the dependency is untouched on rejection. Use local generators per test and record concrete inputs; do not impose an arbitrary chosen ID unless the contract explicitly requires it.

Design six attempts with known orders (include both relevant orders, then bounded shuffles), and preserve all statuses and test IDs. Intentionally introduce a shared generator or fake state in a disposable version; devise a minimal reproduction and correct it. Calculate per-test observed failure fraction separately from suite attempt failure fraction. For a paper-only example of 12 planned attempts with 9 pass, 2 fail and 1 unresolved, calculate both failure and unresolved fractions; then explain why they cannot be interpreted as a universal probability.

**Hints:** (1) Pass dependencies explicitly. (2) Use a fake that records the call and returns only known values. (3) If an earlier test changes a later result, replay exact node order and compare the state before the call.

**Acceptance:** no real network requests, no sleeps to simulate a timeout, correct behavior for all partitions, unchanged oracle after isolation, bounded campaign with explicit unresolved classification, explanation of every failure. Review actual reports; don't classify a skipped test as successful. Defend the failure rate denominator without AI.

### Exercise 4 — Bounded concurrent update and independent verification

**Level:** Advanced for this lesson (M19 required). **Associated sections:** 8–12. **Objective:** Distinguish a real product race from scheduling assumptions in the test.

Create `counter.py`, `tests/test_counter.py`, and a separate fault experiment in `counter-lab/`. Two workers each add a known positive quantity to a shared synthetic counter, e.g. 3 and 5. Required final result is 8 after both complete. An invalid quantity must not update state; define an exception contract. Demonstrate a controlled lost-update interleaving using a barrier with a finite timeout and finite worker bodies, then implement a lock-protected update with coordination outside the lock. Retrieve worker results and verify the final invariant. Include an explicit worker-failure case in which a test sees the specific exception, not silent success. Keep maximum workers at two and never create unbounded loops. Do not assert wall-clock execution speed. Stop the exercise and record an unresolved timeout if an environment cannot complete the coordination safely.

**Hints:** (1) Separate read, calculation and write; draw both worker timelines. (2) A lock cannot protect an update if the relevant read happens before acquiring it. (3) A worker result may raise; check it before accepting a final state. Avoid placing a rendezvous inside a lock.

**Acceptance:** exact failing invariant under the controlled bad interleaving, correct final value under the repaired implementation, worker error visible, no leaked workers in the completed lab, complete serial suite after repair, explanation of why success does not prove all schedules safe. Reviewer supplies unseen increments and one invalid input; solve and explain independently. Do not accept a solution that changes the expected total, serializes away a required concurrent behavior without justification, or ignores worker exceptions.

## 15. AI-assisted coding verification and project integration

### 15.1 Verify AI-produced tests and diagnoses independently

An AI assistant may suggest a plausible cause for a flaky test without observing the failure. It may widen timeouts, replace fixtures with global caches, rerun failures until green, mark tests expected-fail, or mock the real behavior that exposes a defect. None of these is reliable evidence by itself. Treat generated code and diagnoses as proposals. Before accepting them:

1. Write the requirement and an independent oracle before asking for assistance. Run the original test and retain the first failure and collection inventory. Never send secrets or private raw logs to an AI service.
2. Reproduce the issue yourself with exact node IDs, a minimal fixture and the actual order. Compare the observed state to the contract. Check whether the generated hypothesis predicts a specific discriminating experiment.
3. Review the suggested diff line by line. Look for removed tests, broadened exception handling, weakened assertions, skipped/deselected required checks, hidden retries, fake responses replacing real product logic, unsafe shell commands, unknown packages or newly shared fixtures.
4. Execute the original reproduction, relevant reverse order, boundary cases and a negative control that should fail. Verify fixture cleanup and worker error propagation. Compare collected node IDs, statuses, not just total pass count. Reject any claim based only on a green last attempt.
5. Independently modify a requirement and implement the corresponding test and fix without AI. Explain the source, execution trace, test oracle and remaining limitations. Have a reviewer or independently prepared holdout test challenge the implementation.

If an AI-produced report claims a flake rate, ask for the run manifest, denominator, revisions, selection, raw outcomes and policy. Recalculate it. A report containing invented execution output is not acceptable. Use AI only after the independent exercise attempt for explanation/review, not for the mastery assessment.

### 15.2 Transfer into the M20 project and stage-level projects

The module project is `Projects/01-regression-property-and-failure-test-suite.md`. This lesson contributes the isolation, diagnosis and reproducibility parts; the later property, contract and runtime lessons contribute separate requirements. In that project, design a small fault catalog including order pollution, filesystem collision, controlled timeout and lost update. Preserve normal/invalid cases and independent oracles. Create deterministic fixtures, keep diagnostic failure experiments separate from required tests, run both targeted and complete suites, and submit the evidence packet. Do not claim the module project is complete from this lab alone.

Stage-level transfer from the roadmap: the data-quality transformation pipeline needs independent records and stable fixtures; the rule-based risk review engine needs reliable boundary checks and preserved golden output; the concurrent API data collector needs worker exceptions, bounded waits and distinct resource ownership; the streaming log-processing toolkit needs isolated file inputs and cleanup; the production Python application needs reliable release evidence and risk-aware gates. Reuse the shared test-plan, code-review, security/data handling and completion-evidence standards wherever the actual approved templates are available. The following worksheet is a lesson-specific supplement, not a replacement for approved governance.

### 15.3 Learner evidence worksheet

```text
File / exercise ID:
Contract and independent expected behavior:
Product revision / working-tree state:
Python, pytest, dependency versions, interpreter build and OS:
Relevant safe configuration / plugin inventory:
Node IDs, actual order, seed and concrete failing input:
Exact commands and planned attempt count:
Observed pass/fail/skip/error/timeout/unresolved counts:
Original failure signature and phase:
Hypothesis / discriminating experiment / observed result:
Root cause and minimal fix (diff reference):
Negative-control result and restoration proof:
Cleanup evidence and resource limits:
Full required suite inventory and actual outcome:
Per-test versus suite-attempt reliability calculations:
Residual risk, untested schedules/platforms and compensating checks:
Quarantine record if authorized (owner, approval, expiry, exit criteria):
Independent no-AI variation and explanation:
Reviewer / disposition (PASS, NEEDS REWORK, BLOCKED):
```

Use only observed output for actual results. Keep expected values and actual measurements separate. A missing dependency, failed run, unresolved timeout or unavailable environment must be recorded as such. If the exercise fails for a reason different from the expected negative control, investigate rather than mark it complete. Keep logs in the private lab and avoid publishing synthetic fault code as production-ready.

## 16. Knowledge assessment and mastery verification

Answer before reading the review cues. Provide reasoning and a small counterexample where appropriate. Use your own code and notes, not an AI-generated answer, for the mastery demonstration.

### 16.1 Questions

1. Define deterministic, nondeterministic, intermittent and flaky behavior. Can a nondeterministic algorithm have a reliable test? Give an example.
2. Why can a deterministic business function have a flaky test? Name three hidden inputs.
3. Explain precisely why the initial `ledger` fixture causes a failure after `test_add` but not in reverse order.
4. Would a function-scoped fixture returning the same module-level list solve the problem? Why or why not?
5. What does a shallow copy of a nested list of dictionaries isolate? What remains shared?
6. Why is the RNG test order-sensitive even with a fixed seed? What evidence do you need to replay a failure?
7. How does a real-clock boundary produce unstable tests? When should you use an explicit value or a monotonic clock?
8. What does `monkeypatch.context()` restore? Name two things that it does not isolate or undo.
9. Why is `tmp_path` not a security sandbox? Why must you choose an unused `--basetemp` path?
10. What happens if a fixture raises before reaching its yield? How would you protect already-acquired resources?
11. Why is a fake timeout not proof that a real client obeys its deadline? What additional integration evidence is needed?
12. Trace the unsafe counter experiment. Why is the final result 1 instead of 2?
13. Why can a barrier inside a lock cause deadlock or a broken barrier? Why is `Future.result(timeout=...)` not a thread-kill mechanism?
14. A test passes alone but fails in the full suite. Give a discriminating reproduction plan with three ordered steps.
15. What do `--collect-only`, `--setup-show` and `--lf` do? Why is last-failed selection inadequate as a full gate?
16. A campaign has 12 planned comparable attempts: 9 pass, 2 fail and 1 unresolved. Calculate completed failure and unresolved fractions. What should you do with the unresolved attempt?
17. Under the independent constant-probability model, a failure occurs with probability 0.1 each run. Calculate the probability of seeing no failure in 5 attempts. Why may the model be wrong for flaky tests?
18. A required test fails once and then passes twice. What should a CI report and why is the last pass not a repair? What if it is critical to an authorization check?
19. What information should a temporary quarantine record contain? Under what conditions should it end?
20. An AI-generated patch replaces the actual dependency path with a mock and removes a boundary assertion, claiming the flake is solved. Explain how to review and challenge it with independent evidence.

### 16.2 Review cues (after your independent attempt)

1–5: Full relevant inputs/state matter; deterministic behavior can be disturbed by hidden environment. Fixture lifetime is not object identity; a new outer container may still alias inner objects. A reliable test may check an invariant rather than one exact nondeterministic outcome. 6–10: A generator consumes state; record version, seed, actual input and order. Use injected inputs for rules, monotonic time for durations; patches restore tracked changes only; temporary paths do not deny access elsewhere. Cleanup must be established at acquisition, including pre-yield failures. 11–15: Fakes test a boundary, not live protocol or timing. Both unsafe workers read zero before either write; a lock must protect the whole update, not the barrier. Retrieve all worker outcomes. Inspect collection, exact predecessor order and fixture lifetimes; last-failed cache omits relevant checks. 16: 2/11 ≈ 18.18% among completed; 1/12 ≈ 8.33% unresolved, investigate separately and preserve both denominators. 17: `0.9**5 = 0.59049`, about 59.05%; actual failures may be correlated or order-dependent. 18–20: Preserve all attempts and block unresolved required gates; quarantine must be visible, approved, owned, time-limited with compensating evidence and exit criteria. Reject weakened oracles, reproduce the real defect and retain collection and failure evidence.

### 16.3 Practical completion gate (lesson-specific proposed criteria)

| Gate | Required independent evidence |
|---|---|
| G05-01 — Readiness | Explain state aliasing, scope, fixture restoration and dependency boundaries; M19 readiness for concurrency exercise. |
| G05-02 — Reproduction | A05-01–03 with actual red/green pair order and unchanged original tests. |
| G05-03 — Test effectiveness | A05-04: boundary regression detected, original source restored, all eight contract cases pass. |
| G05-04 — Dependency isolation | A05-05 with explicit clock, local fake success/failure, environment restoration, unique file path and cleanup proof after intentional failure. |
| G05-05 — Concurrency | A05-06 with the exact unsafe invariant failure, repaired result, worker exception/timeout reasoning. |
| G05-06 — Evidence integrity | A05-07: both eight-attempt logs, original failures preserved, correct denominators, required 28-case inventory and full corrected suite, no concealed skips or failures. |
| G05-07 — Independent application | Complete four independent exercises (or approved equivalent), demonstrate one unseen variation without AI and explain why each assertion detects a meaningful defect. |
| G05-08 — Review | Answer assessment questions with accurate reasoning, review own diff, disclose environment and residual-risk limits, show safe cleanup and an appropriate quarantine policy. |

Use `PASS` only when every applicable critical gate has observed evidence and reviewer acceptance; mark `NEEDS REWORK` for incomplete reasoning or a failed requirement, `BLOCKED` for missing prerequisites/environment/approval. Suggested assessment target: at least 16/20 correct after remediation, with questions 8–13 and 16–20 correctly explained because they concern safety, correctness, evidence or operational reasoning. This is a lesson teaching threshold, not a universal standard. A passing quiz alone does not complete the practical gate. Repeat failed exercises after identifying the missing skill. Learner completion is not established by the existence of this file.

## 17. Summary and next learning step

A flaky outcome is a signal to investigate hidden inputs, state, environment and concurrent execution. Test isolation is an engineering boundary: control dependencies, allocate independent resources, establish cleanup at acquisition and verify meaningful behavior under the intended contract. Prefer exact reproduction and discriminating experiments over uncontrolled reruns. Report every attempt, distinguish infrastructure from product defects, retain independent oracles, and quarantine only under visible, time-limited risk governance. A stable but weak test does not establish correctness; a repeated green suite does not prove absence of flakiness.

After completing this lesson and resolving its mastery requirements, the next scheduled lesson is `SC03-CLI-Time-Randomness-and-Concurrency-Testing/06-testing-cli-and-subprocess-programs.md`. It expands from local test isolation to process interfaces, arguments, standard streams, exit codes, bounded process execution and environment control. Do not move on solely because the example commands passed; first demonstrate an independently diagnosed and corrected order-dependent failure.
