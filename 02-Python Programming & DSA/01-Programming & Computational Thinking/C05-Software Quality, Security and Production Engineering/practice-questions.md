# Module 09 — Practice Questions: Testing and Systematic Debugging

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `09-Testing-and-Systematic-Debugging/`  
**File:** `practice-questions.md` (module root)

## 1. Purpose, prerequisites and practice method

This is a cumulative retrieval and practical problem bank, not another theoretical lesson or a replacement for the [completion gate](completion-gate.md). Its purpose is to test whether you can convert a requirement into independent evidence, reproduce an actual failure, identify its underlying cause, make a focused correction and demonstrate that the repaired behavior is independently verifiable. The problems progress from conceptual recall to code reasoning, test design and integrated engineering. Advanced difficulty here means combining the foundational M09 skills, not using the advanced frameworks owned by later modules.

Before beginning, complete the M01–08 core prerequisites (particularly exceptions, files, CLI, Git and environment management) and the ten M09 lessons in the order given below. Use the [module README](README.md) for orientation and the [module roadmap](roadmap-Testing-and-Systematic-Debugging.md) for sequencing once available. The [project README](Projects/README.md) and [project specification](Projects/01-debug-and-test-a-faulty-data-transform.md) control the integrated project; exercises in this file do not change its contract or acceptance IDs.

**First attempt:** answer each question in writing without notes, AI or a solution. Include a concrete example or counterexample for every answer. For a code question, predict the exact observable behavior first, including exceptions or state changes, then execute if applicable. Separate prediction from actual observation. A correct guess without a defensible explanation is insufficient.

**Second attempt:** consult the linked numbered lesson and allowed references after the first attempt; identify gaps, correct reasoning, and repeat with a fresh example after a delay. For independent practical tasks, derive expected values from the contract before changing source. Keep complete solutions separate until after your attempt. The expected behaviors in task specifications are requirements, not implementations. Do not inspect another learner's implementation or use AI to generate tests or fixes during independent assessment.

**Evidence convention:** `Q01`–`Q66` identify written or code-reasoning questions; `P01`–`P06` identify practical drills; `T01` is the transfer/defence activity. These are local practice labels, not new curriculum files, acceptance IDs or grading policy. Use the original lesson thresholds and completion gate for formal decisions. Suggested practice schedule: do the short question groups in sessions of 20–35 minutes and practical drills in sessions of 45–90 minutes, allowing extra time for rework. No speed requirement.

### 1.1 Navigation and coverage

| Instructional order | Lesson | Questions | Practical application |
|---:|---|---|---|
| 1 | [01 — Test levels](SC01-Test-Levels-Pytest-and-Test-Design/01-test-levels-unit-integration-and-end-to-end.md) | Q01–Q02, Q07–Q12 | P01, P06 |
| 2 | [02 — Pytest](SC01-Test-Levels-Pytest-and-Test-Design/02-pytest-assertions-fixtures-and-parametrization.md) | Q06, Q13–Q18 | P01, P04 |
| 3 | [03 — Arrange–Act–Assert](SC01-Test-Levels-Pytest-and-Test-Design/03-arrange-act-assert-and-test-design.md) | Q03, Q19–Q24 | P01, P06 |
| 4 | [04 — Boundary, invalid and regression tests](SC01-Test-Levels-Pytest-and-Test-Design/04-boundary-invalid-and-regression-tests.md) | Q25–Q30 | P01, P02, T01 |
| 5 | [08 — Exception contracts](SC01-Test-Levels-Pytest-and-Test-Design/08-assertions-and-pytest-raises-for-exception-contracts.md) | Q05, Q31–Q36 | P02, P03 |
| 6 | [05 — Debuggers](SC02-Systematic-Debugging-and-Minimal-Reproduction/05-debuggers-breakpoints-and-call-stacks.md) | Q37–Q42 | P03, P06 |
| 7 | [06 — Tracebacks and logging](SC02-Systematic-Debugging-and-Minimal-Reproduction/06-tracebacks-logging-and-minimal-reproductions.md) | Q43–Q48 | P03, P06 |
| 8 | [07 — Test doubles](SC03-Test-Doubles-and-Isolated-Test-Environments/07-mocking-and-test-doubles.md) | Q04, Q49–Q54 | P05, P06 |
| 9 | [09 — Temporary resources](SC03-Test-Doubles-and-Isolated-Test-Environments/09-temporary-files-monkeypatch-and-isolated-tests.md) | Q55–Q60 | P04, P05, P06 |
| 10 | [10 — Regression-first and CI](SC04-Regression-First-Fixing-and-CI-Checks/10-regression-test-first-bug-fixing-and-basic-ci-checks.md) | Q61–Q66 | P06, T01 |

## 2. Core retrieval — original roadmap questions

Answer all six before proceeding. Explain the mechanism and its limitations, and supply an example or counterexample for each.

- **Q01.** Why can all tests pass despite a defect?
- **Q02.** How do unit, integration and E2E differ?
- **Q03.** What makes a useful oracle?
- **Q04.** Where must a mock be patched?
- **Q05.** Why is assert not boundary validation?
- **Q06.** How do you know pytest collected your tests?

## 3. Beginner to intermediate — lesson-aligned question bank

For every group, answer the first two questions as conceptual explanations, the next two as code or scenario reasoning, and the final two as applied engineering design. Include what a test does **not** prove. The supplied snippets are isolated thought experiments unless named as a complete file in §4. Some intentionally contain bad implementations or bad tests; do not copy them into real applications.

### 3.1 Test levels — File 01

**Q07.** Define SUT, collaborator, test boundary and test oracle. Explain why using pytest does not determine whether a test is unit, integration or E2E. Give one test using the same framework at each level.

**Q08.** Classify six cases and explain the boundary in each: a pure normalizer; normalizer with stubbed lookup; actual CSV parser and normalizer; a temporary SQLite database reopened after a write; subprocess driving the actual local CLI; subprocess whose entire transformation is substituted. Where does scope depend on the stated system boundary?

**Q09.** A parser returns `{'amount': '0'}`. The contract requires normalized `{'amount': 0}`; the repository must save the integer, and the CLI must report success only after saving. Design independent expected observations at three boundaries. Which check catches an incorrect CLI exit status while transformation and storage are correct?

**Q10.** Suppose a real file integration test passes but the E2E subprocess reports an import error. List two hypotheses and describe what you would observe to distinguish environment/wiring problems from a wrong algorithm. Do not classify a setup failure as a regression in the algorithm.

**Q11.** A team has 60 isolated tests, 8 real integration tests and 2 local CLI tests. Another has 70 CLI tests. Compare failure localization, speed, setup and wiring confidence without inventing a preferred numeric ratio. Choose a small test set for a feature preprocessing pipeline.

**Q12.** Design a failure demonstration for each level: wrong pure result, real database mapping error and CLI status error. State the minimal mutation, expected failing observation and restoration procedure. Explain why a passing local CLI test says nothing about a remote service not exercised by it.

### 3.2 pytest mechanics — File 02

**Q13.** Explain test discovery, node IDs, assertion rewriting, fixture name resolution and why collection counts are not pass counts. Compare `python -m pytest --collect-only -q` with `python -m pytest -q`.

**Q14.** Describe function and session fixture scope, dependency order, yield teardown, and the difference between failure during setup and failure in the test body. When is sharing a mutable fixture unjustified?

**Q15.** Predict the collected cases and result for this standalone test module; choose meaningful IDs and explain the failure if any. Treat the third expectation as deliberately suspect: if the requirement is decimal conversion, explain whether the test oracle or the implementation is wrong. Do not change expected values merely to make a suite green.

```python
import pytest

@pytest.mark.parametrize("raw,want", [("0", 0), ("7", 7), ("9", 8)],
                         ids=["zero", "seven", "nine"])
def test_conversion(raw, want):
    assert int(raw) == want
```

**Q16.** Two functions `test_first` and `check_second` are in `test_sample.py`, using default discovery settings. A separate `test_other` asks for nonexistent fixture `data_source`. Predict collection and execution outcomes; distinguish a missing fixture error from a failed assertion. How would you prove `check_second` was never run?

**Q17.** Design a function-scoped resource fixture that acquires a real temporary file or database connection, yields it, then closes it even if the test fails. Specify how a context manager protects acquisition before yield; devise an intentional test-body failure and a setup-failure probe with observable cleanup.

**Q18.** Design a table of valid and invalid input parameters with independent literal outcomes, stable IDs, and a rejection check. Explain why a list shared across parameter cases can leak changes and how to avoid modifying parameter objects in place.

### 3.3 Arrange–Act–Assert and test design — File 03

**Q19.** Explain Arrange–Act–Assert and Given–When–Then. When is more than one assertion appropriate in a focused test? Distinguish one behavior from one assertion.

**Q20.** Define a circular oracle, weak assertion and implementation-specific assertion. For each, construct a defective implementation that can pass or a correct refactoring that can fail the test.

**Q21.** The requirement is that a total of `[2, 3]` returns an integer `5`. Review the following test. Identify every unsupported claim about correctness, and propose an independent expected result and type check after your first prediction.

```python
def total(values):
    return str(sum(values))

def test_total():
    values = [2, 3]
    result = total(values)
    assert result
    assert result == total(values)
```

**Q22.** The requirement says a summary of `[2, 2, 5]` has count 3 and total 9. A test asserts only `result['total'] == 9`. Give a counterexample where it passes incorrectly, and design a focused check of count, total, output type and unchanged input. Explain which checks can be grouped.

**Q23.** A refactor replaces a loop with a list comprehension without changing observable behavior. A test that asserts the helper's exact call sequence fails. Decide whether to retain it based on the documented contract. Name two scenarios where interaction order genuinely matters.

**Q24.** Write a requirement-to-test matrix for a preprocessing component which returns a fresh list of normalized integer quantities. Separate pure output, caller-state preservation, exception contract and integration behavior. Derive literal expected results before writing any implementation.

### 3.4 Boundary, invalid and regression tests — File 04

**Q25.** Define equivalence partition, boundary value, invalid input and regression case. Why is a boundary case not automatically a regression? Provide a defect history that would make one a regression.

**Q26.** A quantity contract requires exact built-in `int`, inclusive 0–100. Partition ordinary valid values, bounds, adjacent invalid values, Boolean, float, text, missing field and `None`. Explain the difference between representation and mathematical equality.

**Q27.** Predict results for `0`, `1`, `100`, `101`, `-1`, `True`, `False`, `"0"` and `None` against this implementation. Separate intended contract from actual result; do not run until you predict.

```python
def accept(value):
    return isinstance(value, int) and 0 < value <= 100
```

**Q28.** A batch contains a valid first record and an invalid last record. Design tests for rejection, unchanged nested input and absence of output. Explain why checking only that an exception was raised misses partial side effects. Distinguish empty batch from missing input according to an explicit contract.

**Q29.** A UTF-8 file reader permits at most 1,024 bytes. Construct deterministic cases for 1,023, 1,024 and 1,025 bytes, including a multibyte character case. State whether a malformed byte sequence is a size error or a decoding error under a declared validation order. Explain why character count is not byte count.

**Q30.** A colleague claims a boundary defect is fixed because a fresh test passes after a correction. Describe the stronger red/green experiment, test integrity, full-suite check and adjacent partitions. What evidence would justify a change to the expected value?

### 3.5 Assertion and exception contracts — File 08

**Q31.** Explain Python assertion versus explicit exception-based validation versus pytest assertion. Explain how optimization can affect an application assertion and why assertions with side effects are unsafe for validation.

**Q32.** Compare `pytest.raises(ValueError)`, exact exception type inspection and `match=`. When is a subclass acceptable? When is a structured code preferable to a message? Explain regex search and why literal punctuation may need escaping.

**Q33.** Predict normal and optimized execution of the following complete standalone script for the supplied invalid input. Record exit status and output under `python check.py` and `python -O check.py` in a disposable workspace. Why would the second result be unacceptable for a public validation boundary?

```python
def accept(q):
    assert type(q) is int and 0 <= q <= 100
    return q

if __name__ == "__main__":
    print(accept(-1))
```

**Q34.** Explain why the following test can pass without exercising the intended call. State what you would move outside the `raises` block; identify where to inspect captured exception fields and what happens to statements following a raising call.

```python
import pytest

def parse_quantity(raw):
    return int(raw)

def test_invalid_quantity():
    with pytest.raises(ValueError):
        setup = int("not-an-integer")
        parse_quantity(setup)
```

**Q35.** Design a test of a custom `QuantityError` with stable `.code`, explicit `__cause__` when translated from a parsing error, and no caller mutation. Show which assertions represent actual contract obligations and which are unnecessarily brittle. Add a wrong-exception and missing-exception experiment.

**Q36.** A reader owns a resource it opens itself but borrows a file passed in by a caller. Specify separate success and failure tests for ownership and cleanup. Explain why an observation of closure after the test's own cleanup is insufficient to establish application cleanup.

### 3.6 Debuggers, breakpoints and call stacks — File 05

**Q37.** Distinguish a breakpoint, stack frame, call stack, local binding, global binding and object identity. When is post-mortem debugging more appropriate than an interactive breakpoint before a branch?

**Q38.** Explain `s`, `n`, `r`, `c`, `where`, `up`, `down`, `p` and `q` in `pdb`. Describe one use and one risk of executing expressions in a paused program. Why avoid modifying the value under investigation?

**Q39.** Predict the final value and draw the stack while `inner` runs. Then save as `trace_case.py` and investigate with `python -m pdb trace_case.py`. Inspect the caller and the identity of both references without changing any value.

```python
def inner(record):
    record["count"] += 1
    return record["count"]

def outer(record):
    alias = record
    return inner(alias)

if __name__ == "__main__":
    data = {"count": 2}
    print(outer(data), data)
```

**Q40.** You observe a quantity `0` entering a helper but an error two frames higher. Identify an appropriate conditional breakpoint and the locals and caller bindings you would inspect. State two hypotheses and one observation that would disprove each. No source modification before recording evidence.

**Q41.** A loop processes 12 synthetic rows and fails only at row 8. Design an inspection sequence using a conditional breakpoint, frame navigation and a precise minimal reproduction. Explain why changing loop state interactively might hide the original defect.

**Q42.** A teammate edits three functions after seeing a traceback but has not identified the violated requirement. Design a safer debugging process with reproducible input, observable branch state, focused correction and targeted/full reruns. Which evidence supports causal reasoning rather than correlation?

### 3.7 Tracebacks, logging and minimal reproduction — File 06

**Q43.** Compare live stack and exception traceback. Explain normal frame ordering and what is absent from a default traceback. Give a case where the deepest frame is not the underlying source of the wrong value.

**Q44.** Compare implicit exception context, explicit cause, suppression of displayed context and bare re-raise. State which exception attributes you would inspect and why a translated domain error may retain its cause.

**Q45.** Predict the displayed exception relationship, then run the following as `chain_case.py`. Trace the source of the invalid value and distinguish an exception's type from its message.

```python
def decode(raw):
    try:
        return int(raw)
    except ValueError as exc:
        raise RuntimeError("conversion failed") from exc

def ingest(row):
    return decode(row["count"])

if __name__ == "__main__":
    ingest({"count": "bad"})
```

**Q46.** A local job logs `ERROR` and then returns process status 0. Explain what an operator, CI runner and Python caller observe. Design a test for both safe diagnostic text and the actual process status. Why can one log marker test not guarantee confidentiality?

**Q47.** An intake job fails on one record in a large batch. Propose successive reductions: one record, one helper, one operation, while checking the same symptom and expected behavior at each stage. Describe when the reduced case no longer represents the original defect. Preserve the broad regression.

**Q48.** Design bounded diagnostic fields for a synthetic feature-intake failure: event code, row index and error category, without raw records, credentials or sensitive paths. Explain the roles of logger, level, handler and formatter; design a `caplog` assertion and an exclusion check. Discuss diagnostic usefulness versus disclosure risk.

### 3.8 Mocking and test doubles — File 07

**Q49.** Define dummy, stub, fake, spy and mock by role. Give five examples for a receipt service, distinguishing state from interaction verification and noting that one object can play more than one role.

**Q50.** Compare `Mock`, `MagicMock`, `spec`, `spec_set` and autospec. Explain why interface restrictions cannot demonstrate the real dependency's semantic behavior. Compare `return_value` and `side_effect`.

**Q51.** Predict return values, exception and call history for this standalone script. What happens when the finite `side_effect` sequence is exhausted? Which call-assertion method distinguishes one call from the most recent call?

```python
from unittest.mock import Mock

lookup = Mock(side_effect=[10, TimeoutError("synthetic")])
for key in ["a", "b", "c"]:
    try:
        print(lookup(key))
    except (TimeoutError, StopIteration) as exc:
        print(type(exc).__name__)
print(lookup.call_args_list)
```

**Q52.** Module `consumer.py` executes `from provider import fetch` and later invokes `fetch()`. Compare patching `provider.fetch` with patching `consumer.fetch`, after the consumer has imported its binding. Describe the behavior after the patch context exits. How would dependency injection change the design?

**Q53.** A fake repository stores exactly the value it receives, but the real SQLite adapter adds one to quantity when writing. Design a real integration test that catches this discrepancy and explain why the fake suite can pass. What resource cleanup and reopening evidence should it show?

**Q54.** A notifier fails after a local storage operation succeeds. Define observable behavior for a declared contract, simulate failure with a test double and verify actual saved state using a real adapter. Explain why simulated timeout before an operation does not establish the consequences of every real timeout or justify automatic retries.

### 3.9 Temporary files, monkeypatch and isolation — File 09

**Q55.** Compare test isolation, deterministic behavior and security sandboxing. Explain `tmp_path`, `tmp_path_factory`, `TemporaryDirectory` and the difference between a unique temporary path and immediate physical deletion after a test.

**Q56.** Explain `monkeypatch.setenv`, `delenv`, `setattr`, `setitem`, `chdir` and nested contexts. What can restoration of a mapping binding not undo? Why should test processes avoid modifying real user directories and shared environment state concurrently?

**Q57.** Predict the results of running the following test module alone, in listed order and in reversed explicit node order. The process is a disposable test runner; no real environment keys are used. Record state before and after, and propose a scoped correction only after reproducing the leak.

```python
import os

def test_writer():
    os.environ["M09_PRACTICE_ONLY"] = "local"
    assert os.environ["M09_PRACTICE_ONLY"] == "local"

def test_reader(monkeypatch):
    assert "M09_PRACTICE_ONLY" not in os.environ
```

Assume the variable is absent at the start of each separate process. Establish this prerequisite in the disposable runner, not by editing your normal environment. Why does merely requesting `monkeypatch` not undo changes made by another test?

**Q58.** A test expects `data.json` in `tmp_path` but uses `Path('data.json')` while cwd is the repository root. Predict where a write would occur. Do not execute the unsafe write. Design an explicit root or scoped cwd approach and verify that no unexpected workspace files appear.

**Q59.** Configuration policy: explicit argument overrides environment, which overrides file value, then default. Empty string is invalid, not missing. Create a decision table and isolated fixture arrangement that tests precedence and absent versus empty values; explain how to demonstrate restoration after a failing assertion.

**Q60.** A session-scoped fixture returns a dictionary containing a list. A test appends to the list and another expects it empty. Design a minimal two-order experiment, fix resource ownership and report what alternate-order passes prove and do not prove. Explain why rerunning until green is not a correction.

### 3.10 Regression-first fixing and basic CI — File 10

**Q61.** Define baseline, red, green and behavior-preserving refactoring. Explain why the correct red result is a failure for the documented behavior, not merely any nonzero exit status.

**Q62.** Compare `git diff`, `git diff --staged` and `git show HEAD`. Explain how to preserve the original expected result, demonstrate unchanged tests across the fix, and review a legitimate requirement change separately.

**Q63.** Interpret these synthetic reports: A: 12 collected, 12 passed, exit 0; B: 12 collected, 1 failed, 11 passed, exit 1; C: 0 collected, exit 5; D: explicit nonexistent test path, exit 4. Which is eligible as green evidence, and what inventory and revision checks are still necessary? Why can a stale XML report be misleading?

**Q64.** Review this illustrative POSIX shell step; do not run it as a gate. Predict its exit status if pytest fails, and explain how to ensure that failure propagates. Distinguish a test failure from a setup failure. What does uploading a JUnit XML artifact establish?

```bash
python -m pytest -q --junitxml=results.xml || true
```

**Q65.** Design a minimal CI workflow using the same local test command, explicit interpreter and dependency pin, fresh checkout, collection evidence and a required status check. Describe workflow, runner, job, step, artifact and branch protection. Which properties remain unverified until a hosted run and repository policy check?

**Q66.** An AI agent claims a bug is fixed; its diff removes two parametrized cases, changes expected output to match actual output, mocks the core transformation and adds an unconditional shell success. Design an independent review: compare requirement, inventory, test and source diffs, rerun the original regression on faulty and corrected copies, inspect the report and actual status. Explain when a change in test expectation is legitimate. Do not accept the agent's summary as evidence.

## 4. Independent coding and engineering drills

### 4.1 Common execution contract (applies to every drill)

Use CPython 3.13 and pytest 9.0.2, standard library modules, and local Git for P06. Work in a **new disposable directory per drill**, outside existing repositories or real data. The suggested filenames below are learner-created scratch artifacts, not additions to the curriculum tree. No paid service, external API, production database, real personal data, credential or network test is needed. Use only small synthetic fixtures: at most 20 records and 1,024 bytes per test fixture unless Q29 explicitly requires an adjacent size; for P06 use a 1,024-byte file limit and 20-record bound. Use a 5-second timeout for each noninteractive child CLI invocation, and stop a stuck interactive debugger manually. No concurrent environment/cwd modification. Do not use `--basetemp` on an existing directory, delete broad paths or change global dependencies. Review any generated command before execution.

Prepare a virtual environment from the fresh scratch directory (activate using your platform's documented method; on Windows use the environment's `Scripts/python.exe`, on POSIX `.venv/bin/python`). Use only a trusted and approved package source. If installation is unavailable, an already approved Python/pytest environment may be used for formative work; record the limitation and do not claim a clean install.

```bash
python -m venv .venv
# After activation, or using the environment interpreter explicitly:
python -m pip install pytest==9.0.2
python --version
python -m pytest --version
python -m pip check
```

The install step requires package availability and approval; do not bypass a dependency conflict by modifying unrelated packages. Record interpreter, pytest version, platform, dependency check, revision or file digest, and actual command/status. In the directory with the task's starter file and your test module, use the following only once the specified tests exist:

```bash
python -m pytest --collect-only -q
python -m pytest -q --junitxml=results.xml
```

Use `python -m pytest -q test_name.py::test_case` with actual file and test names substituted, and record failure before fixing. Use `python -m pytest --pdb` only for local interactive investigation. A nonzero status is evidence of an unsuccessful command; inspect why. Avoid shell fallbacks that mask failure. Use a fresh report filename or remove only your own known previous report within the disposable workspace before a new run. For review, record intended and actual collection inventory, each required failure and green result, skipped/untested cases, stdout/stderr as relevant, and cleanup. Do not include `.venv`, caches, temporary fixture data or sensitive diagnostics in submitted evidence. Use context managers and fixture teardown for owned resources, and remove only your own disposable workspace after saving sanitized evidence; note pytest temporary-directory retention rather than asserting immediate deletion.

Each exercise starts with an observable requirement, not an answer. Attempt independently before using its graduated hints. If a starter is faulty, preserve it or its digest, write the regression before repair, and never alter test expectations to accommodate a defect. Static compilation is optional supplementary evidence; passing syntax checks does not prove behavioral correctness. If any prerequisite, authorization or safe environment is missing, record BLOCKED and revisit the appropriate lesson. Each task has acceptance checks; there is no new overall numerical threshold.

### P01 — Independent quantity classification (beginner/intermediate)

**Lessons:** 01, 02, 03, 04. **Goal:** build a test inventory with independent oracles and distinguish a small unit behavior from wider wiring. **Prerequisites:** functions, exact types, pytest collection and parametrization. Create `classify.py` and `test_classify.py` in a new workspace; copy the starter below unchanged. Contract: `classify(value)` accepts exact `int` from 2 to 12 inclusive, returns `"low"` for 2–5 and `"high"` for 6–12; every other value raises `ValueError`. It must not mutate inputs or touch files. Example requirements: 2 → `low`, 6 → `high`, 12 → `high`; 13 → `ValueError`. The starter is deliberately not guaranteed to meet the requirements.

```python
def classify(value):
    if not isinstance(value, int) or not 2 <= value < 12:
        raise ValueError("invalid quantity")
    return "low" if value <= 6 else "high"
```

**Tasks:** enumerate equivalence partitions and transition bounds; predict results; implement parametrized AAA tests with distinct IDs, literal oracles and narrow rejection tests; collect and run historical-style ordinary cases first, then write targeted boundary regressions and record intended red; inspect the branch conditions, repair only the root causes and rerun targeted/full suite. Include Boolean, float, text and `None` partitions. Explain why the Boolean case is not sufficient to expose every misuse of `isinstance` in this interval. Design (do not implement here) a real CSV integration case and a local CLI case for a consumer of this classifier; justify levels. **Hints:** (1) separate allowed range from category transitions; (2) compare each adjacent pair; (3) inspect the exact comparisons before changing any condition. **Acceptance:** independent tests check 1/2/3, 5/6/7, 11/12/13 and invalid types, verify exact category result, fail for intended reasons on original and pass unchanged after correction; collection inventory matches written cases. **Evidence:** matrix, red and green, diff, scope justification, limitations.

### P02 — Exception contract and state preservation (intermediate)

**Lessons:** 04, 08, 03. **Goal:** detect exception and mutation defects, not just a wrong return value. **Prerequisites:** dictionaries, lists, exception handling and independent test oracles. Create `batch_case.py`, `test_batch_case.py`. Contract: `convert_batch(rows)` accepts a list of at most 20 dictionaries, each containing `quantity` as exact built-in `int` 0–20 inclusive. Additional metadata is ignored. Return a fresh list of fresh dictionaries containing only `quantity`, preserving order and duplicates; empty list accepted. Reject any invalid record or batch shape with `BatchError`, with `.code` `BAD_BATCH` for bad shape/count and `BAD_QUANTITY` for invalid record/quantity. No caller mutation on success or failure. Example: `[{"quantity": 0, "tag": "A"}]` → `[{"quantity": 0}]`; `[{'quantity': 3}, {'quantity': True}]` raises `BatchError` without modifying either record. The starter is intentionally faulty.

```python
class BatchError(ValueError):
    def __init__(self, code):
        self.code = code
        super().__init__(code)

def convert_batch(rows):
    if not isinstance(rows, list) or len(rows) > 20:
        raise BatchError("BAD_BATCH")
    result = []
    for row in rows:
        if not isinstance(row, dict):
            raise BatchError("BAD_QUANTITY")
        q = row.get("quantity")
        if not isinstance(q, int) or not 0 <= q <= 20:
            raise BatchError("BAD_QUANTITY")
        row.pop("tag", None)
        result.append({"quantity": q})
    return result
```

**Tasks:** predict outputs and before/after nested state; write rejection tests with a narrow `pytest.raises` block and code assertion, check exact type where required by this exercise's named exception contract; include missing key, empty list, duplicates, valid prefix/invalid suffix, 20/21 records, and non-list. Capture original red, inspect failure, make focused correction and verify freshness via identity plus state checks. Construct a separate wrong-type/no-exception probe in a disposable copy; restore. **Hints:** (1) distinguish value equality from type and identity; (2) inspect the state of valid prefix after suffix failure; (3) use independent snapshots, not references that mutate with the object. **Acceptance:** error class/code and unchanged input verified for each applicable rejection, valid values and fresh outputs verified, all original expectations retained, suite green after repair. **Evidence:** test matrix, snapshot method, red/green and private copy restoration. No actual file output or external dependency in this drill.

### P03 — Trace the wrong caller and preserve diagnostic evidence (intermediate)

**Lessons:** 05, 06, 08. **Goal:** diagnose using actual program state and a minimal reproduction. **Prerequisites:** functions, exception chaining, pytest and basic logging. Create `dispatch_case.py`, `test_dispatch_case.py`. Contract: a record has a `quantity` field containing ASCII digit text representing 0–20 inclusive and a synthetic `label` string; a valid record returns integer quantity. Require a dictionary with both fields and a string label. Other shapes, missing or malformed quantity and out-of-range values must raise `IntakeError`; errors caused by conversion must retain the explicit cause. On rejection, emit a safe diagnostic event without including raw record text. Example valid record `{'quantity': '3', 'label': 'SYNTHETIC_MARKER'}` → 3. The supplied implementation is deliberately incomplete.

```python
import logging

logger = logging.getLogger(__name__)

class IntakeError(ValueError):
    pass

def decode(raw):
    try:
        if not isinstance(raw, str) or not raw or not raw.isascii() or not raw.isdigit():
            raise ValueError("invalid decimal text")
        value = int(raw)
        if not 0 <= value <= 20:
            raise ValueError("quantity outside range")
        return value
    except ValueError as exc:
        raise IntakeError("INVALID_QUANTITY") from exc

def dispatch(record):
    try:
        return decode(record["label"])
    except (IntakeError, KeyError):
        logger.error("intake rejected: %r", record)
        raise

if __name__ == "__main__":
    print(dispatch({"quantity": "3", "label": "SYNTHETIC_MARKER"}))
```

**Tasks:** run `python dispatch_case.py`; capture the actual chained traceback. Form two hypotheses (conversion versus caller selection) and choose observations to discriminate. Use `python -m pdb dispatch_case.py` or post-mortem pytest to inspect `record`, argument, and relevant frames without mutation; write the smallest reproducing test before repair. Check shape, missing, non-ASCII, malformed and range cases; define safe event expectations and use `caplog` to verify the synthetic marker is absent in rejection logs. Inspect cause on conversion error and the required public exception for missing/invalid shapes. Keep both reduced and original broader tests; correct only justified contract violations and rerun. **Hints:** (1) distinguish the value you intended to send from the value that reached `decode`; (2) trace the caller; (3) inspect rejection logging separately from conversion. **Acceptance:** actual trace and branch/caller evidence, intended failing regression before repair, safe diagnostic and failure contract tests, corrected broad and minimal tests, at least one rejected hypothesis explained. **Evidence:** sanitized transcript, MRE, independent tests, diff, limitations. Do not log or inspect real confidential data; absence of one marker is not a confidentiality proof.

### P04 — Isolate configuration and teardown (intermediate)

**Lessons:** 02, 09. **Goal:** detect process-state leakage and demonstrate reversible changes and resource ownership. **Prerequisites:** os, pathlib, fixtures, temp directories. Create `test_isolation_case.py` using the exact Q57 snippet in a new workspace; use a fresh subprocess with `M09_PRACTICE_ONLY` absent (construct its environment in your own launcher; do not modify the host environment). Run each node separately, then both orders explicitly, using the actual test names. Record initial absence, leakage symptom and restored state. Next write `settings.py` plus tests implementing Q59's precedence contract, using a file containing one integer text value, environment key `M09_PRACTICE_ONLY`, explicit argument and default 5. Values must be ASCII decimal text or exact built-in int, in 0–20 inclusive; empty is invalid, missing selects next source; invalid selected value raises `ValueError`. Explicit `None` denotes missing. A missing file counts as absent; malformed existing file is invalid if selected. File input is synthetic only; reject a selected file larger than 1,024 bytes. Example: explicit `0` overrides environment `"7"` and file `"8"`; absent explicit/environment with file `"8"` returns 8; no sources returns 5. Do not implement production security configuration here.

**Tasks:** reproduce and correct two-order failure; use scoped monkeypatch for environment and cwd; use `tmp_path` for real file tests, verify no writes outside owned directory; build precedence matrix and missing/empty/invalid scenarios; create a context-managed resource fixture and intentionally fail once inside its test and once during acquisition after entering context but before yield. Observe cleanup separately from the test runner's eventual temporary-directory retention. Restore green. **Hints:** (1) record the original environment; (2) distinguish binding restoration from deep mutation; (3) establish ownership before acquisition can fail. **Acceptance:** both explicit orders green after correction, known initial red, correct source choice and exception behavior, exact restoration of absent/present keys and observed resource cleanup for both failure paths. **Evidence:** node order log, matrix, teardown evidence, inventory and diff. No concurrent tests modifying process state.

### P05 — Test double versus real file collaborator (intermediate/advanced)

**Lessons:** 07, 09, 01. **Goal:** prove that mock-only tests cannot establish real dependency semantics. **Prerequisites:** classes/functions, dependency injection, Mock, temporary files. Create `store_case.py`, `service_case.py`, `test_service_case.py`. Contract: `save_count(q, target, writer)` accepts exact built-in int 0–20 inclusive, rejects invalid values with `ValueError` before writer is called, invokes writer once for valid data, returns the written quantity, propagates `OSError` from writer. The real writer must create a new UTF-8 file containing the exact decimal text with no newline, never overwrite existing file; target is an owned synthetic `tmp_path` file. A failed write may have partial effects if it occurs mid-write; no crash-safe or comprehensive filesystem guarantee. Example 0 → file `"0"`, return 0. The supplied writer intentionally violates a requirement.

`store_case.py`:

```python
from pathlib import Path

def write_count(target: Path, q: int):
    with target.open("x", encoding="utf-8") as stream:
        stream.write(str(q + 1))
```

`service_case.py`:

```python
from store_case import write_count

def save_count(q, target, writer=None):
    if type(q) is not int or not 0 <= q <= 20:
        raise ValueError("invalid quantity")
    if writer is None:
        writer = write_count
    writer(target, q)
    return q
```

**Tasks:** construct a stub or mock for writer, demonstrate call and return checks; constrain mock interface with autospec, simulate a pre-write `OSError`, verify no call on rejected input; independently design actual file integration, assert exact file contents and existing-file preservation. Show mocked suite green while real integration catches the defect. Patch at lookup site after import and demonstrate restoration, then correct the writer in a separate copy and rerun. Discuss a fake that reproduces relevant semantics versus one that hides the real defect. **Hints:** (1) expected file contents must come from contract, not service result; (2) inspect consumer lookup location; (3) distinguish mock invocation from actual I/O. **Acceptance:** original mock-only behavior and real red observed; mocked exception path and no-call rejection verified; real adapter green after focused fix, existing file unchanged, patch restored, no writes outside owned temporary path. **Evidence:** independent literal oracle, call history, real bytes, red/green and diff. Do not patch global standard-library file APIs unnecessarily.

### P06 — Integrated regression-first local quality gate (advanced within M09)

**Lessons:** all ten, especially 01, 03, 04, 08, 05, 06, 07, 09, 10. **Goal:** independently develop a small synthetic feature-count CLI and prove that a regression affects the actual local quality gate. **Prerequisites:** M07 CLI/files, M08 Git, all M09 topics and P01–P05. This is a separate scratch exercise, not the original project and not a substitute for its six acceptance criteria. Create `feature_case.py`, `feature_cli.py`, `test_feature_case.py`, `test_feature_cli.py` and a small test plan/evidence note in your disposable repository. Do not copy the repaired integrated project.

Contract: `summarize_counts(values)` accepts a list of up to 20 exact built-in integers in 0–20 inclusive, rejects anything else with `ValueError`, returns a fresh dictionary with `count` and `total` (including zero and duplicates), leaves input unchanged. Empty list returns `{'count': 0, 'total': 0}`. CLI receives one input pathname and one output pathname within the owned scratch root; read at most 1,024 bytes plus a one-byte excess check, decode UTF-8 JSON, validate complete batch before writing new JSON result, refuse an existing output, exit 0 on success with short stdout status, exit 2 on documented validation/read/write failure with safe stderr diagnostic, no raw data. No output for invalid input and no overwrite; mid-write failures/crash durability are outside this basic drill's guarantee and must be documented. Use standard library JSON/pathlib, subprocess with argument list and `shell=False`, a 5-second timeout and `tmp_path`. Examples `[0, 3, 3]` → `{'count': 3, 'total': 6}`; `[2, True]` → rejection with no output. File-byte limit and row limit apply as specified; valid zero is not missing.

**Faulty pure starter** (`feature_case.py`):

```python
def summarize_counts(values):
    if not isinstance(values, list) or len(values) > 20:
        raise ValueError("invalid batch")
    if any(type(q) is not int or not 0 <= q <= 20 for q in values):
        raise ValueError("invalid quantity")
    return {"count": len([q for q in values if q]), "total": sum(values)}
```

**Tasks:** write historical ordinary valid tests first and record passing baseline; design zero/empty/duplicates and invalid tests independently before fix. Record red on the exact starter, use debugger or trace, isolate MRE, make focused repair and run unchanged regression plus complete tests. Implement the CLI independently from its contract; add real filesystem and subprocess E2E tests for valid, invalid, missing/malformed file, exact byte/record limits, existing output and timeout handling in test runner. Include one mocked pre-write collaborator failure without replacing the real core behavior; justify real tests and fake boundary. Use fixture cleanup, safe diagnostic assertion, fresh result objects and alternate order checks. Keep the historical and new regression test inventory. Use a new local Git repository only; initialize, stage reviewed files (exclude venv/cache/reports), commit baseline, record red revision before corrective change, review `git diff`, `git diff --staged`, `git show HEAD` and commit focused repair. Preserve evidence that expected outcomes did not change. Do not commit real secrets or use remote push.

Run `python -m pytest --collect-only -q` and `python -m pytest -q --junitxml=results.xml`; inspect exit status and fresh XML counts for complete suite. Deliberately reintroduce the pure defect in a separate private copy, require nonzero status for intended regression, then restore and rerun green. In a different empty scratch directory verify no-tests-collected behavior. Design a basic CI job with pinned Python/pytest and same command; explain required status enforcement. Hosted execution, publishing, advanced CI matrices and branch protection configuration are optional and unverified unless actually authorized and run. Do not mask exit status. **Hints:** (1) hand-trace `count` for `[0, 3, 3]`; (2) distinguish pure validation from file/CLI wiring; (3) compare collected IDs and source/test diffs across red/green. **Acceptance:** intended red before fix, unchanged regression green and complete expected inventory, independent unit/integration/E2E results with limits and no invalid-batch output, test-double failure plus real integration, no unexpected writes and cleanup, evidence-backed Git correction, local gate rejects defect and returns green after restoration. **Evidence:** test plan, source, tests, red/green transcripts, revision/digest, XML, status, alternative orders, scope limitations and defence. Do not claim this practice exercise passes project A09-01–06.

## 5. Integrated transfer and oral defence — T01

After the original project and practice drills, request a reviewer-administered unseen defect as defined in the [completion gate](completion-gate.md), checks X09-01–X09-08. This is a separate mandatory independent assessment, not a solved example. Do not preselect or publish its hidden oracle or repair. The reviewer chooses an unseen boundary, state, exception or file-wiring fault with a written contract, in a private authorized synthetic copy. Without AI, predict the output, reproduce, write intended red before repair, identify the first violated requirement with debugger or trace, rule out an alternative hypothesis, correct the root cause, rerun unchanged regression, full inventory and isolation checks, inspect diff/status and defend limitations. Demonstrate a changed upper limit selected by the reviewer between 10 and 99 in a separate copy of the **original project** (zero remains valid). Keep original project evidence and accepted revision; derive new expected boundaries and identify only legitimately affected tests. This change is not the same as weakening an oracle to match a defect.

Defend verbally (or reviewer-approved interactive written defence): why each level was chosen; why the red failure represented the requirement; why the patch addresses the cause; how caller state and resources were preserved; how an over-mocked suite or suppressed exit could mislead; which behaviors remain unverified. The reviewer must supply fresh follow-up examples; a memorized explanation is not enough. Use the original project rubric and acceptance IDs A09-01–A09-06, not an invented practice score. No complete solution is supplied.

## 6. Evidence, feedback, delayed retrieval and remediation

For each question, record first attempt, reasoning, example/counterexample, any predicted and actual outcome, corrected answer, remaining uncertainty and delayed reattempt. For each practical drill, use the following record (copy locally, fill with actual observations, never fabricated output):

| Field | Learner entry |
|---|---|
| Practice ID / lesson / requirement | |
| Independent first attempt and oracle | |
| Environment / revision / fixture digest | |
| Expected and actual collection inventory | |
| Intended failing node ID, expected/actual behavior and status | |
| Hypothesis, observation and rejected alternative | |
| Focused diff / unchanged regression evidence | |
| Targeted and complete test results / actual status / XML | |
| Isolation, resource cleanup, limitations and untested behavior | |
| AI use (none for independent assessment), reviewer and date | |
| Disposition and targeted next attempt | |

Suggested formative feedback labels: explained and demonstrated; needs rework; blocked; not attempted. These are practice labels, not formal module PASS. Review after each group, repeat missed questions with a changed example after at least one day (suggested interval, not mandatory), then attempt a fresh practical variant. If a test was not collected, fix discovery before making a correctness claim. If a fixture leaks state, revisit File 09, reproduce two orders and verify teardown. If a broad exception or weak oracle passes incorrectly, revisit Files 03/08 and test a wrong behavior. If mock-only evidence misses actual I/O, revisit File 07 and add an actual collaborator. If red/green or CI is misleading, revisit File 10 and preserve prior test inventory. If diagnostics disclose sensitive data, stop, sanitize evidence and use only synthetic data. Do not delete prior failed evidence to make progress appear green.

A written response is adequate only when its explanation, independent example and limitations are correct. A practical task is adequate only when all its required observations and artifacts can be independently reviewed. Record genuine unmet prerequisites as BLOCKED and demonstrated deficiencies as NEEDS REWORK under the completion gate. All lesson-specific mastery checks, original project acceptance, independent exit checks and governing approval still apply; this question bank supplies retrieval and transfer practice, not reviewer sign-off. No learner result is prefilled. Proceed to the next authorized learning step only after the applicable requirements are satisfied.
