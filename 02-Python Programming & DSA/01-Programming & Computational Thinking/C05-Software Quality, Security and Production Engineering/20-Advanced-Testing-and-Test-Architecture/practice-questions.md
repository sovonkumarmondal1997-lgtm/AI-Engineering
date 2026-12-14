# Module 20 — Practice questions and independent engineering exercises

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Location:** `20-Advanced-Testing-and-Test-Architecture/practice-questions.md`  
**Scheduled position:** 69/69 (category), 17/17 (module)  
**Role:** Retrieval practice, progressively independent coding, diagnostic assessment and preparation for the completion gate.

## 1. How to use this question bank

This file consolidates the twelve numbered lessons, not a new syllabus or a replacement for their own mastery checks. Use the [module README](README.md) for prerequisites and setup, the [project brief](Projects/01-regression-property-and-failure-test-suite.md) for normative application requirements, the [project README](Projects/README.md) for implementation guidance and the [completion gate](completion-gate.md) for actual competency decisions. The study order is `01 → 02 → 03 → 04 → 05 → 06 → 07 → 09 → 10 → 11 → 08 → 12`. Do not equate question-bank completion with acceptance.

Prerequisites: M09 testing/debugging, M17 safe coding, M18 production habits; M07 CLI/JSON, M08 packaging, M14 time/randomness, M15 parsing, M19 concurrency and C01 invariants as applicable; review relevant M11/M16, M23 and M24 previews according to the linked lessons. If a required topic is missing, revisit it before the dependent exercise. No specialist native fuzzing or advanced scheduling implementation is required here.

**Three passes:** First answer in writing without references or AI; show a mechanism, concrete example/counterexample, and limitation. Second, open the linked lesson and check misunderstandings, not a solution sheet; revise in a different color or separate record. Third, repeat a fresh variation after a delay (suggested 2–3 days), implement the independent tasks, and explain them verbally to a reviewer. The time interval is a study suggestion, not a passing threshold. No complete solutions, exact holdout tests, or answer key are included. Ask for feedback after you have attempted the relevant questions.

**Difficulty:** In each topic, Q01–02 are foundational, Q03–05 intermediate, Q06–08 advanced/application. Later integrated tasks combine multiple lessons. Some questions deliberately contain faulty code or synthetic failed reports. Predict before executing; do not use an intentionally defective example as a production implementation.

**Assessment discipline:** For each answer use requirement → reasoning → counterexample/evidence → residual limitation. Record question ID, attempt date, reasoning, confidence, gap, lesson reviewed, corrected explanation and next review date. Use `NOT RUN`, `BLOCKED`, `NEEDS REWORK`, `PASS` from the gate for actual reviewed evidence. Self-scoring is diagnostic only. Do not average away failed critical checks. The gate's own 20-question, 40-point policy and unseen assessment remain separate. All practice questions are visible preparation, never the independent unseen holdout.

## 2. Original roadmap retrieval questions

Answer each independently before moving to the expanded bank. Include a specific example and a counterexample or limitation; return to these after completing the practical problems.

- **R-Q01.** How does coverage differ from test effectiveness?
- **R-Q02.** What is an equivalent mutant?
- **R-Q03.** When should a golden file change?
- **R-Q04.** How do you test time without sleeping?
- **R-Q05.** How does a contract test differ from a property test?
- **R-Q06.** Why is a skipped matrix row not a pass?

## 3. Lesson-aligned question bank

For each group, the associated lesson is the primary correction resource. Numerical questions give synthetic counts; do not present calculations as observed software results. For design questions, identify the normal, boundary, invalid and failure cases as applicable, justify the oracle and test level, and describe reproducible evidence. If asked to sketch a configuration, consult the actual installed version only after the first independent attempt.

### 3.1 — L01: Coverage and test effectiveness

Review after attempting: [Lesson 01](SC01-Coverage-Mutation-and-Test-Effectiveness/01-coverage-line-branch-and-what-it-really-means.md).

**L01-Q01 (Foundational).** Explain statement coverage, branch coverage and combined coverage. Identify what each denominator counts and why non-executable lines are not opportunities.

**L01-Q02 (Foundational).** A conditional assignment has a true and a false path, but only the true path executes. Explain how all executable statements may be visited despite a missing branch. Draw the control-flow edges.

**L01-Q03 (Intermediate).** A measured source set has 48 executable statements, 44 executed, 16 possible branch destinations and 11 taken. Calculate the three percentages to two decimal places; decide whether a 90% gate on each passes. Explain why averaging the two percentages is not the combined result.

**L01-Q04 (Intermediate).** A module contains 12 executed statements and no possible branch destinations. Report statement, branch-only and combined coverage under the project convention; explain the difference between N/A and an unmeasured value.

**L01-Q05 (Intermediate).** Read specimen S1. Trace both paths for the listed inputs; identify the required boundary that is not independently asserted. Design one assertion for it without consulting the implementation to determine the expected fee.

**L01-Q06 (Advanced).** A colleague adds `# pragma: no cover` to a failing or hard-to-test branch. What evidence would justify an exclusion? Design a review that compares source scope, raw counts and diffs before and after.

**L01-Q07 (Advanced).** Design a requirement-to-test matrix for the S1 contract including normal, boundary, invalid-type and negative-input cases. Choose exact return type and exception assertions; specify one deliberately changed comparison to test the oracle.

**L01-Q08 (Advanced).** A parent Python process starts an uninstrumented Python child. Explain why a parent-only coverage report is insufficient for the CLI. Propose process-level checks and a measurement plan, distinguishing coverage from behavior.

### 3.2 — L02: Mutation testing

Review after attempting: [Lesson 02](SC01-Coverage-Mutation-and-Test-Effectiveness/02-mutation-testing.md).

**L02-Q01 (Foundational).** Distinguish source-code mutation from mutation-based input generation. Explain baseline, mutant execution, meaningful kill and survivor review.

**L02-Q02 (Foundational).** Describe the difference between a survived, equivalent, invalid and timed-out mutant. For each, state what evidence is needed before classification.

**L02-Q03 (Intermediate).** A selected campaign has 7 confirmed behavioral kills, 3 reviewed non-equivalent survivors, 2 justified equivalent mutants, 1 invalid mutant and 2 timeouts. Compute the strict behavioral score used in the project; account for all 15 outcomes and explain what remains unresolved.

**L02-Q04 (Intermediate).** Under an exact-integer domain, compare the predicates `n >= 1` and `n > 0`. Explain how changing the allowed domain changes your equivalence reasoning. Do not conclude equivalence from green tests alone.

**L02-Q05 (Intermediate).** For S1, propose a boundary mutation, a validation mutation and a fee-value mutation. Predict which requirement each threatens and describe a discriminating assertion and input.

**L02-Q06 (Advanced).** A mutant fails during module import because its generated syntax is invalid. Another passes all tests but changes a documented duplicate-processing outcome. Classify them and specify next actions.

**L02-Q07 (Advanced).** Design a bounded manual campaign: source revision, one edit at a time, unchanged tests, expected failure, restoration and raw output. Explain how you would configure and actually execute the lesson's mutmut exercise after checking its version/platform requirements.

**L02-Q08 (Advanced).** A team says a 100% score on four hand-selected mutants guarantees production correctness. Give two counterexamples to that inference and a risk-based plan to prioritize survivors and new mutants.

### 3.3 — L03: Pytest architecture, plugins and hooks

Review after attempting: [Lesson 03](SC02-Pytest-Architecture-Snapshots-and-Isolation/03-pytest-plugins-hooks-and-conftest-architecture.md).

**L03-Q01 (Foundational).** Describe discovery, collection, setup, call, teardown and reporting. Explain how a collection error differs from a failed assertion during the call phase.

**L03-Q02 (Foundational).** Draw fixture visibility for `tests/conftest.py`, `tests/unit/conftest.py` and `tests/integration/test_repo.py`. A fixture is defined only in `unit`; can integration use it without relocating it? Explain lookup.

**L03-Q03 (Intermediate).** Read S2. Predict setup/call/teardown ordering for its two tests in each listed order; identify why a shared mutable list creates a coupling. Suggest the smallest fixture-lifetime change without giving up the assertion.

**L03-Q04 (Intermediate).** Explain fixture dependency graphs and scope mismatches. Design a session-scoped immutable setting plus function-scoped mutable repository; specify resource ownership and cleanup after an exception.

**L03-Q05 (Intermediate).** Register a custom `contract` marker using reviewed configuration or `pytest_configure`. Plan strict-marker and `-m contract` checks, and compare selected versus required full-suite inventory.

**L03-Q06 (Advanced).** Explain when `pytest_addoption` and `pytest_configure` are useful, and when a normal fixture/config file is preferable. Sketch a reporting-only hook using an official documented hook specification; state its compatibility assumptions.

**L03-Q07 (Advanced).** An untrusted plugin deselects a mandatory test but returns success. Design an independent inventory comparison and test-report check. Describe trusted plugin registration, autoload controls and why such evidence is not a sandbox.

**L03-Q08 (Advanced).** An AI-generated patch adds a broad autouse fixture and converts a required error into an xfail. Review the diff, identify hidden coupling and weakened verification, and specify evidence necessary before approval.

### 3.4 — L04: Snapshots and golden files

Review after attempting: [Lesson 04](SC02-Pytest-Architecture-Snapshots-and-Isolation/04-snapshot-and-golden-file-testing.md).

**L04-Q01 (Foundational).** Define snapshot testing and golden-file testing. Distinguish a saved baseline, a test oracle and independently established expected behavior.

**L04-Q02 (Foundational).** A JSON report contains `total_cents`, ordered records and a diagnostic run timestamp. Decide when to compare parsed values versus exact bytes. Explain which fields can be normalized only when the contract allows.

**L04-Q03 (Intermediate).** Read S3. Predict the two strings' semantic relationship and byte-level relationship. Explain when a difference matters and why sorting object keys cannot replace checking ordered arrays.

**L04-Q04 (Intermediate).** Independently specify the expected report for input `B:210`, `A:90`, `B:210` under the project rules. Include sorted records, unique count, total cents, schema version and exact type checks. Do not call the implementation to generate the expected value.

**L04-Q05 (Intermediate).** The implementation and golden file both contain an incorrect monetary total. Design an independent assertion that fails and a regression-first correction plan.

**L04-Q06 (Advanced).** A genuine schema change adds a required field. Describe separate candidate generation, human diff review, requirement approval, reviewed replacement and normal comparison rerun. How would a missing baseline be handled?

**L04-Q07 (Advanced).** Compare a reviewed manual golden workflow with optional Syrupy use. Explain how plugin updates, large output, unstable metadata and secrets affect maintenance and resource limits.

**L04-Q08 (Advanced).** A proposed baseline update strips all timestamps, amounts, IDs and record ordering. Identify which changes may erase meaningful behavior, and design a narrowly scoped normalization policy plus negative controls.

### 3.5 — L05: Flaky tests and isolation

Review after attempting: [Lesson 05](SC02-Pytest-Architecture-Snapshots-and-Isolation/05-flaky-tests-and-test-isolation.md).

**L05-Q01 (Foundational).** Define a flaky test and distinguish deterministic failure, infrastructure failure, intermittent application race and flaky orchestration.

**L05-Q02 (Foundational).** A suite passes alone but fails when another test runs first. Design a minimal reproduction with both orders, and explain the difference between fresh process state and fresh per-test state.

**L05-Q03 (Intermediate).** Use S2 as an order-pollution investigation. Explain how `tmp_path`, function-scoped fixtures and `monkeypatch` can address different shared dependencies without hiding meaningful failures.

**L05-Q04 (Intermediate).** A campaign runs 12 complete suite attempts with 5 failing attempts. There are 60 individual test observations and 8 failed observations. Compute both observed failure fractions and explain why they do not estimate a universal production probability.

**L05-Q05 (Intermediate).** A test uses a module-level seeded RNG. Explain why two tests may see different values depending on order, even with a fixed initial seed. Plan local RNG isolation and replay evidence.

**L05-Q06 (Advanced).** Design cleanup checks for an owned temporary file and local SQLite connection when an assertion fails. Explain the difference between transaction context and closing a connection.

**L05-Q07 (Advanced).** A colleague proposes automatic retries until success and permanent quarantine. Design a bounded diagnostic policy with owner, expiry, evidence, required-gate behavior and remediation; explain why a retry is not a repair.

**L05-Q08 (Advanced).** Write a triage ticket for a failure that occurs only under parallel execution: identify shared process-wide patches, resource contention and worker exceptions; propose a controlled test without arbitrary sleeps.

### 3.6 — L06: CLI and subprocess programs

Review after attempting: [Lesson 06](SC03-CLI-Time-Randomness-and-Concurrency-Testing/06-testing-cli-and-subprocess-programs.md).

**L06-Q01 (Foundational).** Explain the differences between direct `main()` tests, in-process parser/stream tests, source-module subprocess tests and installed-wheel smoke tests. Give a defect that only one of the latter two could expose.

**L06-Q02 (Foundational).** Define stdin, stdout, stderr, argv and process return code as a CLI contract. Explain why JSON output should not be mixed with debug messages.

**L06-Q03 (Intermediate).** Read S4. Predict the operating-system exit status and streams. Explain how a direct function test could pass while the process contract fails.

**L06-Q04 (Intermediate).** Design `capsys` and `capfd` checks for Python-level and file-descriptor-level writes; state why a captured child process has a different boundary. Describe use of `input` with a subprocess instead of reading real interactive input.

**L06-Q05 (Intermediate).** Use the project ingest/report interface to design normal, malformed-record, missing-file, invalid-command, existing-state and operational-failure tests. Include exact exit status, JSON keys/types and persistent side effects.

**L06-Q06 (Advanced).** Write a plan to invoke only an owned local module with explicit `sys.executable`, argv list, `shell=False`, controlled environment, temporary cwd and five-second timeout. Explain bounded output and direct-child cleanup; do not run any uncontrolled command.

**L06-Q07 (Advanced).** Explain why `TimeoutExpired`, `CalledProcessError` and a completed process with a nonzero status are different observations. Design a safe direct-child timeout demonstration and document the descendant-process limitation.

**L06-Q08 (Advanced).** Design an installed-wheel rehearsal that cannot accidentally import the source checkout. Specify interpreter, import origin, distribution version, installed command, outside-source cwd and failure-mode verification; explain platform-specific executable names.

### 3.7 — L07: Time, randomness and concurrency

Review after attempting: [Lesson 07](SC03-CLI-Time-Randomness-and-Concurrency-Testing/07-testing-time-randomness-and-concurrency.md).

**L07-Q01 (Foundational).** Distinguish wall-clock time from monotonic elapsed time. For an absolute expiry and a retry budget, select the relevant clock and explain why clock adjustments matter.

**L07-Q02 (Foundational).** A 500 ms budget begins at monotonic 0. Attempt 1 takes 80 ms and fails transiently; the planned retry delay is 100 ms; attempt 2 takes 330 ms. Trace starts and ends, remaining budget and late-success handling under the project policy. What if the first attempt ends exactly at the deadline?

**L07-Q03 (Intermediate).** Design an injected clock and sleeper for that test; explain how to observe an oversleep without waiting for real time. Discuss time-freezing tools and limitations when only one clock is frozen.

**L07-Q04 (Intermediate).** Read S5. Predict equality relationships, not exact pseudorandom values. Explain local seed replay, global RNG contamination and why reproducibility is version/schedule limited.

**L07-Q05 (Intermediate).** Two workers read a capacity of one before either writes. Draw a possible read/check/write interleaving; write the conservation invariant and explain why checking remaining capacity alone is weak.

**L07-Q06 (Advanced).** Design a two-worker Event/Barrier scenario with checked finite waits, worker-error propagation, release in finally and an independent watchdog. Explain why a timed-out Future does not kill its worker and why an executor context can wait on exit.

**L07-Q07 (Advanced).** A task is cancelled while holding a local resource. Design a minimal async test of finally cleanup, cancellation propagation and bounded supervision; explain why cooperative cancellation is not guaranteed to stop uncooperative code. Defer advanced scheduler theory to M19.

**L07-Q08 (Advanced).** Explain why a fixed seed, the GIL or 100 passing executions cannot prove race freedom. Propose additional schedules, failure checks and limits without using arbitrary sleeps or leaking workers.

### 3.8 — L09: Fuzzing basics

Review after attempting: [Lesson 09](SC04-Fuzzing-Properties-and-Contract-Testing/09-fuzzing-basics.md).

**L09-Q01 (Foundational).** Define fuzzing and distinguish random bytes, structured generation, input mutation and coverage-guided exploration. Compare each with source mutation testing.

**L09-Q02 (Foundational).** Choose eight small synthetic seed inputs for the project record grammar: valid, minimum/maximum and malformed cases. Explain the expected rejection contract and semantic oracle for valid inputs.

**L09-Q03 (Intermediate).** A campaign has 8 corpus inputs and plans 100 cases each for three generators. Under the project's 300 total initial-call cap, propose a revised allocation; if minimization may add at most 60 calls, calculate the maximum total. Distinguish this from the separate lesson lab's budget.

**L09-Q04 (Intermediate).** Read S6. Predict how the harness treats unexpected exceptions and documented rejections. Explain why catching every Exception or only checking for crashes is weak; design a semantic false-accept/false-reject check.

**L09-Q05 (Intermediate).** A failing input is `b"abc!xyz"` and a reduced input `b"!"` triggers the same selected signature. Describe how to verify failure identity, exact bytes, reduction-call budget and replay; explain why reduction need not prove global minimality.

**L09-Q06 (Advanced).** Design a local supervised parser campaign with 24-byte generated record cap, 300 initial calls, 60 reduction calls, 5 s wall timeout, 2 s CPU and 128 MiB virtual address space on supported Linux; explain how to confirm limits and what to do if they cannot be enforced.

**L09-Q07 (Advanced).** A worker times out before reporting, another rejects a malformed record and a third returns a wrong amount. Classify each observation and preserve partial evidence without treating timeouts as normal rejections.

**L09-Q08 (Advanced).** Explain why random-input testing cannot prove absence of vulnerabilities. Propose a review of coverage gaps, valid-input structure, semantic oracles, reproducibility, corpus privacy and resource ownership; do not fuzz public services.

### 3.9 — L10: Hypothesis and invariants

Review after attempting: [Lesson 10](SC04-Fuzzing-Properties-and-Contract-Testing/10-property-based-testing-with-hypothesis-and-invariants.md).

**L10-Q01 (Foundational).** Distinguish example-based, ordinary randomized, property-based and coverage-guided fuzz testing. Define property, precondition, invariant and counterexample with a bounded example.

**L10-Q02 (Foundational).** Explain `@given`, strategies and a composite strategy. Design a bounded generator for valid ledger key/amount pairs and an independent invalid-input strategy; describe why constructing valid cases is preferable to filtering almost everything with `assume`.

**L10-Q03 (Intermediate).** Read S7. Predict whether its range, length and idempotency assertions detect the defect. Add an independently justified value-preservation property for the stated contract without reading output as the oracle.

**L10-Q04 (Intermediate).** Two faulty codecs use the same incorrect endianness. Explain why round trip alone can pass and design a known-answer wire-format check. Distinguish algebraic and metamorphic properties from example assertions.

**L10-Q05 (Intermediate).** For a finite domain of three possible operations and sequence length zero through four, derive the trace count; if four starting states are used, calculate the number of traces. Explain why these enumerations are not actual Hypothesis runs.

**L10-Q06 (Advanced).** Design three generated properties for project R01, R03/R05 and sequential state traces. State preconditions for permutation invariance, replay and capacity, create fresh state per example, and identify boundary examples worth retaining explicitly.

**L10-Q07 (Advanced).** Explain shrinking, example database, explicit seed, `@example`, version and reported failing input. Propose settings with bounded strategies, `max_examples=80`, 200 ms diagnostic deadline and outer watchdog. Explain why these settings do not impose an exact invocation count or hard total runtime.

**L10-Q08 (Advanced).** The required package cannot be installed. Design an honest finite-domain fallback and record what can be assessed versus BLOCKED; explain why neither fabricated shrink output nor silent skipping satisfies lesson mastery.

### 3.10 — L11: Contract tests and deterministic fixture data

Review after attempting: [Lesson 11](SC04-Fuzzing-Properties-and-Contract-Testing/11-contract-tests-and-deterministic-fixture-data.md).

**L11-Q01 (Foundational).** Distinguish interface shape, preconditions, postconditions, behavioral contract, exception contract and state invariant. Provide an example of a fake with correct method signatures but wrong semantics.

**L11-Q02 (Foundational).** Design one shared parametrized contract suite for the project's memory and SQLite repositories. Include unique insertion, matching duplicate, conflicting duplicate, capacity, no state change on rejection and deterministic ordering.

**L11-Q03 (Intermediate).** Trace a repository with 99 unique keys: add new key A, replay A, conflict on A, attempt new key B. Assume A and B initially absent and the operations are tested sequentially, catching expected errors. Predict results and state independently.

**L11-Q04 (Intermediate).** Explain why a mocked SQL call is insufficient to verify actual constraints, transaction ownership, rollback and persistence. Design close/reopen and parameterized-query tests using an owned temporary database.

**L11-Q05 (Intermediate).** A provider renames `total_cents`, adds an extra field, or silently switches to dollars. Define three separate compatibility checks under the exact v1 schema; consider wrong scalar types including `True` and `1250.0`.

**L11-Q06 (Advanced).** Design a deterministic fixture envelope with schema version and provenance; distinguish malformed fixture setup from independently wrong expected data. Specify input size, no live records/secrets, independent authoring and update review.

**L11-Q07 (Advanced).** A provider and consumer both multiply/divide by 100 incorrectly. Design separate producer and consumer oracles that cannot agree merely because the implementations share a mistake.

**L11-Q08 (Advanced).** Compare a property test, a golden file and a behavioral contract applied across two implementations. Propose when each should be used and what passing all three still cannot establish about concurrent or remote behavior.

### 3.11 — L08: Runtime matrices with tox and Nox

Review after attempting: [Lesson 08](SC05-Runtime-Test-Matrices-CI-and-Failure-Triage/08-test-matrices-with-tox-and-nox.md).

**L08-Q01 (Foundational).** Define compatibility matrix, environment isolation and runtime identity. Explain why a virtual environment alone is not a security sandbox or proof of reproducibility.

**L08-Q02 (Foundational).** A declared matrix contains Python 3.12 and 3.13, two dependency versions and two operating systems. Calculate required combinations if all combinations are supported. If five pass, one fails and two are blocked, calculate completion (executed / required) and pass (passed / required) fractions, explicitly identifying denominators.

**L08-Q03 (Intermediate).** Compare tox's declarative environment configuration and Nox's Python session functions. Sketch a small two-runtime configuration for each, using the linked lesson and exact version docs; distinguish syntax review from actual invocation.

**L08-Q04 (Intermediate).** Design identity verification for interpreter version, OS, dependency version, import origin and exact test inventory. Explain how an accidentally reused environment could give misleading results.

**L08-Q05 (Intermediate).** A matrix tool reports success but an interpreter is missing and the corresponding job was skipped. Decide the gate status, provide per-row evidence fields and explain how missing-interpreter policy should be reviewed.

**L08-Q06 (Advanced).** Explain when environment reuse helps, and when to recreate after dependency or configuration changes. Propose a clean/reused comparison, package provenance checks and actual `pip check` verification.

**L08-Q07 (Advanced).** An evidence report has an incorrect runner label and a missing mandatory test. Design independent aggregation checks for expected row identity, XML test identifiers, exit status, duplicate rows and revision provenance.

**L08-Q08 (Advanced).** Explain the difference between the project's one chosen orchestrator requirement and the lesson's both-tool mastery requirement. Propose a cost-aware matrix policy without silently reducing declared support or treating manually created venvs as tox/Nox runs.

### 3.12 — L12: CI quality gates and failure triage

Review after attempting: [Lesson 12](SC05-Runtime-Test-Matrices-CI-and-Failure-Triage/12-ci-quality-gates-test-reports-and-failure-triage.md).

**L12-Q01 (Foundational).** Distinguish a CI job, quality gate, artifact, required status, merge policy and release readiness. Explain why a YAML file is not proof that hosted CI or branch protection ran.

**L12-Q02 (Foundational).** A required suite expects 14 tests; XML reports 13 passing and 1 skipped; pytest returns 0. Coverage is above threshold. Design an independent gate decision and explain the discrepancy.

**L12-Q03 (Intermediate).** A report gives 41/45 executed statements and 9/12 branches. Compute each coverage and combined coverage, and decide whether each reaches the project example 90% gate. Explain why passing any one number is insufficient.

**L12-Q04 (Intermediate).** A pipeline has separate lint, type, security, behavioral and coverage jobs. One reports a missing dependency, one finds an actual assertion failure, one produces a malformed XML artifact. Classify each, preserve first evidence and identify appropriate owners/actions.

**L12-Q05 (Intermediate).** Design a local red/green pipeline rehearsal with actual exit statuses, collected IDs, JUnit XML, coverage JSON and a required aggregate result. Specify least privilege, trusted code and reviewed dependency/artifact handling for a proposed hosted version.

**L12-Q06 (Advanced).** An AI agent removes a boundary assertion, marks a required test skipped and lowers the coverage threshold. Review all changes independently; plan negative controls and a no-AI variation. Explain why matching inventory and high coverage cannot detect every weakened assertion.

**L12-Q07 (Advanced).** A dependency scanner flags a vulnerable package. Distinguish actual scanner evidence from an unexecuted command; document version, advisory/source, relevance, remediation and retest. Explain why no finding is not comprehensive security assurance.

**L12-Q08 (Advanced).** Construct a triage record from a genuine local failure: requirement, revision, command, versions, actual vs expected, failure class, minimal reproduction, root cause, correction, red/green evidence, matrix rerun and residual risk. Explain how to prevent recurrence without hiding failures.

## 4. Code-reading and prediction specimens

These are small, independent, synthetic snippets created for the question bank. Use Python 3.13 (or the supported 3.12/3.13 target after recording the version). Save each in a separate temporary file only if you need to verify your prediction. S2 is a deliberately order-dependent pytest file; run it only after predicting. S4 is a standalone controlled process with bounded output. No snippet is a solution to the project or an unseen assessment. S6 and S7 contain deliberate defects. Use the relevant Lxx questions above; additionally write the predicted behavior, actual result and explanation for each specimen. Do not interpret the code as its own requirement.

### S1 — Fee boundary and weak oracle (L01, L02)

Requirement: exact integer nonnegative subtotal, fee 500 cents below 10,000 and 0 otherwise. Invalid types raise TypeError; negative values raise ValueError. Weak checks below only constrain the range. Predict for 0, 9,999, 10,000, 10,001, True and -1; explain which checks actually run. Independently repair the test design, not the stated requirement.

```python
def fee(n):
    if type(n) is not int:
        raise TypeError("integer required")
    if n < 0:
        raise ValueError("negative subtotal")
    if n > 10_000:
        return 0
    return 500

for value in (0, 9_999, 10_000, 10_001):
    assert fee(value) in (0, 500)
```

### S2 — Test order and mutable fixture (L03, L05)

Save as `test_order.py` in a private temporary workspace. Predict the behavior of `python -m pytest -q test_order.py::test_write test_order.py::test_empty` and the reversed order. Before execution, draw scope and dependency lifetimes. The intended requirement is that each test starts with its own empty list.

```python
import pytest

@pytest.fixture(scope="module")
def records():
    items = []
    yield items
    items.clear()

def test_write(records):
    records.append("A")
    assert records == ["A"]

def test_empty(records):
    assert records == []
```

### S3 — Representation and semantics (L04)

The first report has explicitly ordered records A then B, and total 3. The representation contract is compact JSON with sorted keys and one final LF. Compare semantic and exact equality independently; explain whether the second string is acceptable under each contract.

```python
import json

a = '{"records":["A","B"],"total":3}\n'
b = '{ "total": 3, "records": ["A", "B"] }\n'
print(json.loads(a) == json.loads(b))
print(a == b)
```

### S4 — Function versus process boundary (L06)

Save as `child.py`. The intended application status is 2 on invalid input and stderr must contain `INVALID_INPUT`; stdout must be empty. Predict the return from `main()` and actual status when the file is run by Python. Use only the explicit current interpreter and the owned file; record streams and status, with a five-second timeout. The faulty entry point is intentional.

```python
import sys

def main():
    print("INVALID_INPUT", file=sys.stderr)
    return 2

if __name__ == "__main__":
    main()
```

### S5 — Local RNG (L07)

Predict equality relationships without assuming exact random values. Does calling an unrelated generator change the first object's next value? How could you test this without consuming shared RNG state?

```python
import random

left = random.Random(19)
right = random.Random(19)
other = random.Random(71)
x = left.randrange(1000)
other.randrange(1000)
y = right.randrange(1000)
print(x == y)
print(left.randrange(1000) == right.randrange(1000))
```

### S6 — Fuzz harness with a misleading success (L09)

Contract: a record exactly `b"Q:"` followed by one ASCII digit is accepted and returns its numeric value; all other byte strings are rejected with ValueError. The snippet has a deliberately faulty parser and harness. Determine what observations are lost for the fixed synthetic inputs; design a safe independent oracle. Do not extend the workload or target beyond the local snippet.

```python
def parse(raw):
    if not raw.startswith(b"Q:"):
        raise ValueError("bad prefix")
    return int(chr(raw[2]))

for raw in (b"Q:3", b"Q:", b"Q:34", b"X:1"):
    try:
        parse(raw)
    except Exception:
        pass
print("campaign finished")
```

### S7 — Weak properties (L10)

Contract: preserve every quantity in [0, 100], clamp negative integers to 0 and above-100 integers to 100, preserve order and length. The implementation below is deliberately defective. Predict the assertions for `[1, -2, 101]`. Propose an independent assertion or model that distinguishes the correct implementation. Do not use the output to compute the expected values.

```python
def normalize(values):
    return [0 for _ in values]

xs = [1, -2, 101]
ys = normalize(xs)
assert len(ys) == len(xs)
assert all(0 <= y <= 100 for y in ys)
assert normalize(ys) == ys
```

## 5. Independent practical exercise protocol

All six exercises below are independent; the specimens above and original lesson labs are guided preparation. Do not request or copy solutions before attempting. Use the minimum setup that meets the problem. Create the named files only inside your own private disposable learner repository, not in the curriculum tree. Start with CPython 3.13, then test the project-supported 3.12 and 3.13 where required; record actual OS, interpreter, package versions and commands. Use reviewed dependencies from the project brief, a dedicated virtual environment and an approved package source. `pip check` is dependency consistency, not an advisory audit. If installation or authorization is unavailable, mark BLOCKED. Never install unknown packages or disable certificate checks.

**Common functional and non-functional requirements:** Independently define expected outputs before coding, verify exact types and exceptions where specified, isolate all state/files, use synthetic data only, bound file sizes, iteration counts, duration and output. Use a nonprivileged process. No public targets, real credentials, external requests, uncontrolled commands, unsafe deserialization or host exhaustion. For process tests use explicit interpreter and argv, no shell, five-second child timeout, private cwd and controlled environment, no descendants; clean up direct children, connections and threads even after failure. Use the project brief's worker resource limits and a supervised outer watchdog (60 s example local suite limit, documented changes only). Stop if safe enforcement is unavailable. Keep diagnostic files bounded (64 KiB per file, 10 MiB per run example limits); never capture unrestricted output from untrusted code. Do not delete broad paths; remove only owned disposable artifacts. For concurrency use checked synchronization, cooperative stop, bounded waiting, worker exception propagation and external supervision, not real sleeps. If M19 is not yet mastered, defer that exercise rather than guess.

**Common implementation workflow:** Identify scope, requirement IDs and expected cases; draw state/data flow, choose test boundaries; write an independent failing regression first when correcting a deliberate defect; run focused then full suite; preserve original assertions, first red and later green logs; record any deliberate mutant separately and restore after each run. Review source/test/config diffs, fixture provenance, collection, no hidden skips, resource cleanup and residual risks. Run applicable static checks (reviewed Ruff/mypy configuration) and security/dependency checks from M17/M18; record versions and actual status or BLOCKED, not invented output. Keep the first evidence directory immutable by convention, use a new run ID for each rerun. Use the shared exercise, test-plan and security checklist templates when available; the forms here supplement them.

Example commands from an already prepared, owned workspace (create `evidence/run-001` once, use a fresh directory per run; POSIX shell example):

```sh
python -VV
python -m pip check
python -m pytest --collect-only -q
python -m pytest -q --junitxml=evidence/run-001/tests.xml
```

For coverage exercises, select application module `policy` or the actual application source, not tests; run the coverage commands under the same interpreter, with branch measurement. For example, in E01 set `COVERAGE_FILE=evidence/run-001/.coverage` in your POSIX shell and export it for that session, then run `python -m coverage run --branch --source=policy -m pytest -q`, `python -m coverage report -m` and `python -m coverage json -o evidence/run-001/coverage.json`. Use another run ID for another variant and do not reuse a stale coverage data file. Store each measurement in its own evidence directory (e.g. set `COVERAGE_FILE` for that run, and pass it consistently to reporting), never mix different source revisions. Consult the linked lesson for exact command syntax. Actual output—not a copied example—is the deliverable.

Each exercise below supplies the domain, files, constraints, cases, staged hints, acceptance and required evidence. Do not open the hints until the first attempt. For every exercise, include a short troubleshooting note explaining at least one failure, why the correction was chosen, and one trade-off or untested behavior. Use the same common safety, setup and evidence protocol for all six. The exercises are practice, not substitutes for original lesson gates.

### E01 — Risk-based policy suite and selected mutation campaign (intermediate)

**Associated lessons:** L01, L02; M09 boundary/exception testing. **Goal:** Detect behavior independently of execution coverage. **Files:** `policy.py`, `tests/test_policy.py`, private evidence directory. **Tools:** pytest, Coverage.py; mutmut only after exact-version review in the separate required lesson exercise.

Implement `handling_fee(weight_g: int) -> int` using this new synthetic contract: exact integer 0–20,000 inclusive; invalid types TypeError, outside range ValueError; fee 0 at 0, 250 for 1–999, 500 for 1,000–9,999, 900 for 10,000–20,000. No I/O. Normal example: 1,500 → 500; boundary example: 10,000 → 900. Require exact int output, no mutation of inputs. Identify invalid types including bool, str and float. First write the tests with independent literal expected values, then implement. No complete source solution is supplied.

Tasks: produce a deliberately weak suite with range-only assertions and a stronger suite with exact requirements. Record coverage for both; independently measure statement, branch and combined counts. In disposable copies change the equality at 1,000, the input type guard and one fee value, one mutation at a time. Predict and record detecting tests, classify actual outcomes and restore. If a mutant survives, investigate equivalence or missing checks rather than change denominator without review. Optionally compare the lesson's tool execution, but manual evidence does not count as actual mutmut output.

Hints: (1) Draw a partition table before code. (2) Check both adjacent integers at each transition and distinguish bool from int. (3) A test asserting membership in a set may pass for the wrong fee. Troubleshoot incorrect source measurement and import errors separately from kills.

Acceptance/evidence: meaningful boundary and exception cases, actual baseline red/green where applicable, two coverage reports with source scope and raw counts, three mutation records with restoration, actual final collection and explained remaining risk. If all three happen to be killed, do not infer comprehensive effectiveness.

### E02 — Isolated fixtures and reviewed golden report (intermediate)

**Associated lessons:** L03–L05, L11. **Goal:** Reproduce order pollution and detect semantic drift. **Files:** `reporter.py`, `tests/conftest.py`, `tests/unit/test_report.py`, `tests/contract/test_report.py`, `tests/fixtures/expected.json`. **Tools:** pytest, standard-library JSON, Git diff or equivalent reviewed diff.

Implement a tiny report for a list of exact nonnegative integer values (up to 20 elements, each ≤100): JSON object with only `count` and `total`; both exact ints; compact UTF-8 with sorted keys and one final LF. Invalid types TypeError, values/length outside bounds ValueError. The function must not change the input. Example `[3, 1, 3]` gives `count=3`, `total=7`; empty list gives both zero. Author the baseline by hand for the first example, not by running your code. No timestamps or paths in the report.

Tasks: create a function-scoped test fixture and a shared deterministic expected file. In a disposable experiment make a fixture scope too broad and introduce a test that mutates a fixture list. Run both test orders and preserve evidence before restoring. Demonstrate exact bytes and independently checked semantic fields; introduce an incorrect total or extra key and confirm a failure. Create a candidate golden for a separately stated hypothetical approved requirement (add `schema_version: 1`); review the diff, state the compatibility implications and do not replace the original baseline without approval. Register a marker and inspect collection. No reporting plugin is necessary unless a specific requirement justifies it.

Hints: (1) Separate fixture lifetime from immutable expected data. (2) Use `tmp_path` for writable files. (3) A golden match can be wrong when expected and actual share a defect. Troubleshoot marker registration, fixture visibility and malformed fixture errors separately.

Acceptance/evidence: exact collection, correct fixture graph, red/green order demonstration, meaningful golden failure, original/candidate diff and independently justified expected data, cleanup after an intentional failure, no automatic baseline acceptance. Document when a structured assertion is preferable to a large snapshot.

### E03 — Process contract and deterministic retry (advanced)

**Associated lessons:** L06, L07, M18 retry and CLI. **Goal:** Separate direct tests from real process behavior; verify deadlines without sleeping. **Files:** `retry_policy.py`, `local_cli.py`, `tests/test_retry.py`, `tests/test_cli.py`. **Tools:** pytest, subprocess, fake clock/sleeper, standard library JSON. No network, external service or package installation needed for the application itself.

Implement `run(operation, clock, sleeper)` with a known pre-commit `TransientError` retried at most once; 500 ms budget, 100 ms delay; permanent errors propagate without retry, equality at deadline disallows another attempt and late success is reported as untimely/uncertain. Choose and document whether clock units are integer milliseconds or seconds; use one consistently. The operation is a pure teaching fake with deterministic outcomes. Example: first transient at 50 ms, sleep 100 ms, second success after 20 ms, timely return. Test exact boundary and oversleep separately. The CLI accepts one ASCII token `ok` or `invalid`; `ok` produces one JSON object `{"status":"ok"}` plus LF on stdout and exit 0; invalid gives empty stdout, stderr `INVALID_INPUT` plus LF, exit 2. Unknown arguments reject with status 2, empty stdout and a sanitized diagnostic on stderr; no raw payload echo. No external calls; simulate operational errors at a fake seam if extending the CLI.

Tasks: test fake-clock transitions and number of calls; direct CLI main tests and actual `sys.executable` process tests for args, stdout, stderr, exit status and private cwd/env. In a disposable copy omit exit-code forwarding and show a meaningful process failure with direct tests still passing. Demonstrate timeout using only a fixed owned child that waits cooperatively or sleeps once solely to exceed a small diagnostic timeout (not to synchronize threads); bound output and ensure the direct child is reaped. Restore original code and rerun. For installed artifact verification, follow lesson 06 and document the actual package build/install separately; do not pretend this source-only exercise is a wheel test.

Hints: (1) Treat deadline as a boundary, not a real wait. (2) Compare the function return with operating-system status. (3) A timeout is not proof of rollback. Troubleshoot text vs bytes, accidental inherited environment, invocation and cleanup.

Acceptance/evidence: trace table, exact calls and exceptions, separate streams and status, deliberate entrypoint regression caught, bounded timeout behavior and cleanup, full restored run and process-tree limitation. No actual external interruption or uncontrolled process-tree experiments.

### E04 — Bounded parser exploration and Hypothesis properties (advanced)

**Associated lessons:** L09, L10, M15 parsing, M17 input limits. **Goal:** Design a semantic oracle and reproduce failures, not simply generate inputs. **Files:** `toy_parser.py`, `tests/test_examples.py`, `tests/test_properties.py`, `campaign.py` and reviewed small corpus in code. **Tools:** pytest, Hypothesis, random.Random, subprocess and supported local OS resource controls.

New toy grammar: ASCII bytes `X:` followed by decimal integer 0–50 inclusive with no leading zeros except zero. Exact bytes only, maximum six bytes; reject invalid syntax/value with ValueError, non-bytes with TypeError. Examples `b"X:0"`, `b"X:50"` valid; `b"X:51"`, `b"X:01"`, `b"X:"` invalid. No other effects. This is a separate practice target, not a change to the capstone grammar.

Tasks: create a small reviewed corpus and independent accepted/rejected oracle from the grammar; generate bounded raw, structured and input-mutated bytes with local seed. Count corpus in 300 initial evaluations and allow at most 60 minimization calls; enforce six-byte cap and the project worker limits. Test expected rejection, unexpected exception, false acceptance and false rejection. Introduce one controlled boundary or missing-value defect, reproduce exact failure, minimize within budget preserving identity and retain regression. Independently write Hypothesis `@given` properties for canonical valid values and constrained invalids, a composite strategy where helpful, and a property preserving encode/decode semantics with known-answer fixtures. For this task define `encode(n)` to accept exact integers 0–50 and emit canonical ASCII bytes of the same grammar; invalid types raise TypeError and out-of-range integers raise ValueError. Specify independent literal wire values rather than using the parser to create them. Target 80 examples, 200 ms diagnostic deadline, outer watchdog; generate fresh state if needed. Show an actual failing generated input if available, report observed shrink/replay accurately. Missing Hypothesis: enumerate a clearly finite subset and mark runtime BLOCKED, not complete.

Hints: (1) Derive expected classification from grammar, not parser output. (2) Prefer constructing valid values to filtering arbitrary bytes. (3) Save exact failure bytes, seed/version and separate ordinary regression. Troubleshoot worker startup, strategy health checks and false oracle failures separately; never suppress all exceptions.

Acceptance/evidence: bounded run with counts, observed limits, failure classification and exact replay, meaningful regression, actual Hypothesis settings and results or explicit blocker, separate finite enumeration if used, final restored suite, no claims of exhaustive correctness. No real exhaustion experiments.

### E05 — Shared repository contract and bounded concurrent state (advanced)

**Associated lessons:** L07, L10, L11; M19 prerequisite for concurrency. **Goal:** Verify different implementations and expose weak final-state assertions. **Files:** `repo.py`, `tests/conftest.py`, `tests/test_contract.py`, `tests/test_concurrent.py`. **Tools:** pytest, sqlite3, threading/concurrent.futures, supervised subprocess. Use an in-memory fake and actual private SQLite adapter.

Separate practice domain: allowed keys are the exact strings `A`, `B`, `C`, with capacity of two distinct keys and exact integer amounts 0–10. New key returns True, matching duplicate False, conflict raises Conflict (ValueError), new key at capacity raises CapacityError (ValueError); errors preserve prior state. Invalid keys/values rejected before effects; specify TypeError vs ValueError consistent with documented type/value boundary. Example: insert A:3 then replay A:3, then A:4 conflict; state remains A:3. Atomic single operation; use parameter binding, unique key and documented transaction/connection ownership. Do not introduce multi-process database contention or real financial data. Concurrent wrapper may serialize access using a lock and separate owned resource lifetime; avoid sharing an unsafe SQLite connection across threads. Test controlled concurrent wrapper on the memory implementation, persistence separately on SQLite; explain scope.

Tasks: write one shared parametrized suite with literal or independently modeled states; include capacity-order and duplicate-at-capacity checks, transaction rollback/no state change and reopen persistence. Construct a controlled two-worker schedule using Event/Barrier and checked waits; demonstrate a read/check/write race on a disposable unsafe memory toy and conservation violation; correct with reviewed synchronization, surface worker exceptions and verify cleanup. Use finite waits plus an independent process watchdog, release in finally, no arbitrary sleeps. If M19 is incomplete, complete sequential contracts and record concurrent task blocked.

Hints: (1) Compare both return values and state. (2) Separate capacity from key existence. (3) Count successful inserts, not just remaining capacity. Troubleshoot connection ownership and timeout versus worker cancellation; stop if safe cleanup cannot be ensured.

Acceptance/evidence: required inventory per adapter, independent state table, persisted state after reopen, invalid and failure cases, safe controlled worker schedule and actual invariant result, no worker/resource leaks within tested scope, red/green evidence and documented untested schedules. A fake passing alone is insufficient.

### E06 — Runtime matrix and CI gate evidence (advanced)

**Associated lessons:** L08, L12, L01–L03; uses a completed E01 or another owned small application; for dependency-specific behavior, use the actual version-policy application from lesson 08 or an independently justified dependency in your application. **Goal:** Demonstrate gate failure and evidence integrity. **Files:** `tox.ini`, `noxfile.py`, `verify_gate.py`, reviewed test inventory and `evidence/` in learner workspace. **Tools:** pytest, Coverage.py, tox and Nox (lesson mastery), local JSON/XML processing; optional authorized hosted CI, static/security tools from prior modules.

Declare CPython 3.12 and 3.13 on Linux with two reviewed dependency combinations as in the linked matrix lesson (packaging 25.0/26.1 are its proposed combinations; confirm support). Maintain row identity, exact interpreter/dependency versions, test identifiers and status. Example: one unavailable interpreter is a blocked row, not a pass. Use the lesson's documented tox/Nox configuration workflow and actual list/run commands after version verification. The capstone requires one chosen orchestrator; this practice may rehearse both, and lesson mastery still requires both. Do not call a manual venv run a tool result.

Tasks: build a local required gate for process status, mandatory test identifiers and failures/errors/skips, statement/branch/combined coverage thresholds (use project example 90% each unless independently justified and approved before execution), and required runtime rows. Test the gate itself using synthetic report copies: missing required case, skipped case, malformed report, wrong dependency/OS/revision label, missing row. On a disposable application copy introduce one behavioral defect and one weakened assertion; show where automated metrics miss semantic errors. Preserve first failures, restore and rerun. Sketch optional hosted workflow with least-privilege permissions, timeouts, pinned/reviewed actions/dependencies, artifact handling and required aggregate result. Do not deploy or claim hosted enforcement without actual authorization and evidence.

Hints: (1) Start from independently maintained expected row and test inventory. (2) Check raw counts and status, not just printed percentage. (3) Missing evidence is not success. Troubleshoot setup errors, collection, assertion failures and gate/report errors as distinct classes; review provenance before trusting any XML/JSON report.

Acceptance/evidence: actual per-row logs or explicit BLOCKED, no hidden skips, gate negative controls, actual red/green local invocation, reviewed policy and triage ticket, truthful tool/platform limitations. No averaging away mandatory failed/blocked rows or treating the proposed configuration as successful execution.

## 6. Integrated practical problems and project transfer

Use the existing capstone, not a second project specification. All R01–R12, P0–P8, A20-01–A20-10 and original lesson mastery conditions remain in the [project brief](Projects/01-regression-property-and-failure-test-suite.md) and [completion gate](completion-gate.md). For the following three practice cases use independent copies of your own completed implementation, the common protocol in §5 and the project-specific limits. These are disclosed practice variations, not approved changes to the original contract or unseen holdout tasks. A reviewer must choose a different unseen change for A20-10.

**I01 — Partial failure, deterministic evidence and state.** In a private fresh repository ingest valid batch `A:10`, `B:20`, `C:30`; inject a known pre-commit transient error for B twice so the batch stops according to the original two-attempt policy. Draw the expected committed state, call sequence, CLI result and report after failure. Remove the transient failure and replay the same batch. Independently derive expected state and report; design tests for both memory and SQLite, malformed batch prevalidation, conflict after an earlier commit, and exact retry/deadline boundaries. Verify no later C processing after B fails and no double insertion during replay. Use fake monotonic time, no actual I/O failure. Deliver the trace, actual red/green logs, persistence evidence, a failure ticket and explanation of ambiguous commit limitations. Related R02/R03/R04/R06/R07/R08/R10; A20-01/05/07. Hints: separate batch validity from per-record commit; distinguish retryable pre-commit from unknown outcome. Acceptance: every selected requirement verified independently, no silent rollback assumption, restored baseline.

**I02 — Hypothetical versioned report change.** Practice-only proposed v2 report adds a required exact-integer `max_cents` field, using 0 for an empty ledger and the maximum stored amount otherwise; `schema_version` changes to exact integer 2. Existing v1 schema must remain unmodified unless an owner approves a real change. In a disposable branch design separate v1 and v2 provider/consumer contracts, expected reports for empty, one and multiple unique records, exact types, unsupported version and extra-key rejection; use independent literals and meaningful properties. Explain migration compatibility rather than silently allowing all fields. Produce reviewed candidate golden diff, a failing regression, a correction and actual restored v1 baseline. Include a deliberate coupled unit-conversion defect to check oracle independence. Related R05/R12; A20-01/04/05/06. Hints: distinguish semantic value and representation, compare independent known answers. Acceptance: v1 remains intact, explicit v2 practice contract and evidence; no automatic acceptance or permanent requirement change.

**I03 — False-green investigation.** In a disposable copy, simulate an AI-proposed change that makes a boundary incorrect, weakens the corresponding test, and causes one mandatory row to be omitted from a deliberately altered report copy (label the copy as synthetic negative-control data, never real execution). Design an independently derived regression, inventory audit, row identity and coverage check; identify what each can and cannot detect. Preserve actual original and changed diffs, run only authorized local tools, show which gate checks fail or falsely pass and why, then restore original requirements and run required checks. Prepare a reviewer-facing triage ticket and short verbal defence. Related R01/R12; A20-02/03/04/08/09/10 (preparation only for A20-10). Hints: separate source defects from report tampering; inventory cannot detect every weakened assertion. Acceptance: actual red/green evidence, rejected negative-control report, unchanged critical assertions and truthful residual risk. Do not invent hosted or unavailable-tool results.

## 7. Engineering judgement, AI review and industry transfer

These are advanced written or oral scenarios. For each identify the requirement, relevant test level, test oracle, safety boundary, a negative control, what to record and one limitation. Do not add a new implementation stack or assume later ML knowledge.

**J01.** A data ingestion job accepts valid records, rejects malformed inputs and produces a deterministic aggregate. Design a layered suite with parser fuzzing, shared storage contract, golden report and process-level check. Explain why a production-data dump is inappropriate fixture material.

**J02.** An AI inference wrapper has a response schema, retry budget and local deterministic fake. Select contract and property checks without requiring a real model call. Distinguish software interface correctness from model accuracy and stochastic output quality. What separate evaluation would later be needed, without attempting to design it here?

**J03.** An agent proposes changing test discovery to exclude slow integration checks. Evaluate cost and reliability trade-offs, approved scope, required matrix rows, independent evidence and why optimization cannot erase mandatory checks.

**J04.** A generated test imports an unknown plugin, reads ambient credentials and sends a report to an external service. Identify assets/trust boundaries and stop unsafe execution. Design a safe local alternative and review dependency provenance, redaction and least privilege; no real network or secrets.

**J05.** A flaky concurrency test has intermittent worker exceptions. Compare controlled synchronization, bounded diagnostic repetition, quarantine with expiry and production race investigation; identify what an independent watchdog can and cannot guarantee.

**J06.** A product team has a fixed CI budget and requests fewer environments. Explain how to prioritize declared support, fast pre-merge checks and authorized scheduled broader checks; distinguish policy change from unapproved skip. No current supported row silently disappears.

**J07.** A secure local CLI processes untrusted files into SQLite. Trace trust boundaries, choose tests for size-first validation, private paths, parameter binding, failure cleanup and sanitized diagnostics. Explain what local tests cannot establish about hostile filesystem races or production authorization.

**J08.** A colleague reports 100% coverage, all selected mutants killed, no scanner findings and all tests passing. Construct a counterexample to each guarantee of correctness/security. Describe an independent review and one additional test based on actual risk.

## 8. Review, remediation and independent defence

### 8.1 Reusable attempt record (copy into your own notes)

| Field | Learner entry |
|---|---|
| Question or exercise ID / date | |
| Requirement and prediction before execution | |
| Independent expected value, state or argument | |
| Reasoning, mechanism and limitation | |
| Actual command, revision, environment, run ID (if applicable) | |
| Actual result / first failure / relevant artifact | |
| Gap and root cause | |
| Lesson revisited and correction | |
| New variation and reassessment date | |
| Reviewer, scope and disposition | NOT RUN |

### 8.2 Targeted revision map

| Symptom | Revisit | Required reassessment |
|---|---|---|
| Cannot explain coverage denominator or surviving mutant | L01/L02 | New numerical example, independent oracle and selected negative control |
| Hidden fixture dependency, golden drift or order pollution | L03/L04/L05 | Trace fixture lifecycle, two test orders, independent baseline and reviewed diff |
| Incorrect exit status or time-budget reasoning | L06/L07 | Actual child streams/status, fake-clock trace and controlled cleanup |
| Broad exception catch, weak property or coupled oracle | L09/L10/L11 | Bounded failure replay, meaningful generated property, independent shared contract |
| Missing row, skip, stale report or false green | L08/L12 | Actual row evidence, gate failure and restored pass; review weakened test |
| Unsafe command, leaked data or unverifiable AI claim | M17/M18 and gate §8 | Stop, correct scope/control, retain honest evidence and independent review |

Use the gate's original statuses and decision policy. Failed or blocked mandatory requirements remain unresolved. Repeat relevant original lesson exercises and reassess with a fresh variation. An unavailable required tool requires resolution rather than substitution by a different result. The practice bank does not alter the gate's thresholds, acceptance conditions or prerequisite checks.

### 8.3 Verbal defence preparation

Choose one completed exercise and explain it in your own words without AI: (1) Why does the test fail on the deliberate defect? (2) Where did the expected value come from? (3) Which resources are owned and how are they released on error? (4) What is the exact observed command, version and result? (5) Which behavior remains untested? Ask the reviewer to change a small input or requirement; trace it without consulting a solution. A disclosed practice problem is not a valid independent unseen assessment. The reviewer must select and retain unseen cases separately according to the completion gate.

## 9. Final practice checklist and progression

- [ ] Attempted the six original retrieval prompts independently, then corrected misconceptions.
- [ ] Attempted all 12 lesson groups, including numerical reasoning and code reading.
- [ ] Predicted and checked the seven code specimens in their defined safe scope.
- [ ] Completed or truthfully recorded blockers for six independent practical exercises.
- [ ] Attempted three integrated project practice cases and eight engineering scenarios.
- [ ] Saved actual evidence, corrected errors, repeated fresh variations and practised verbal defence.
- [ ] Returned to original lesson-level mastery checks, project acceptance IDs and completion gate; no self-certified pass.

This is the final scheduled document in Module 20 and Category C05's 69-entry sequence. Proceed only through the [completion gate](completion-gate.md) and applicable category governance; the file being present does not prove project acceptance, category freeze or learner proficiency. No new curriculum directory or additional roadmap is authorized by this question bank.
