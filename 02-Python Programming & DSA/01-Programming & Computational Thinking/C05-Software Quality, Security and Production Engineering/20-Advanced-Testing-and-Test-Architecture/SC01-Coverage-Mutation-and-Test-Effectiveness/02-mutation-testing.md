# 02 — Mutation Testing

> **Discipline:** `02-Python Programming & DSA/`  
> **Stage:** `01-Programming & Computational Thinking/`  
> **Category:** `C05-Software Quality, Security and Production Engineering/`  
> **Module:** `20-Advanced-Testing-and-Test-Architecture/`  
> **Subcategory:** `SC01-Coverage-Mutation-and-Test-Effectiveness/`  
> **Lesson:** 02 of 12 technical lessons; scheduled file 02/17; category 54/69  
> **Baseline:** Python 3.13, pytest, Coverage.py; mutmut 3.7.0 as a separately installed automation tool  
> **Study allocation:** approximately 3–5 hours plus remediation and independent practice.

## 1. Purpose and learning outcomes

In [01 — Coverage](01-coverage-line-branch-and-what-it-really-means.md), you executed every measured line and branch of a delivery-fee rule. Yet a deliberately incorrect comparison at the free-delivery threshold escaped weak tests. This was not a failure of coverage measurement. The tests reached the behavior but did not verify its result precisely enough.

Mutation testing makes this investigation systematic. Instead of waiting for a real defect, you introduce small, controlled changes into a disposable implementation and ask whether your existing tests notice. You are testing the ability of the test suite to detect certain defects, not modifying the application's intended requirements.

After this lesson, you should independently be able to:

- Explain mutation testing, its underlying fault model, mutation operators, first-order mutants and test sensitivity.
- Distinguish a killed mutant, survivor, equivalent mutant, non-viable mutant, timeout, untested mutant and unresolved tool outcome.
- Calculate and defend a mutation score using an explicitly defined denominator, including the treatment of exclusions and timeouts.
- Demonstrate a survivor despite full statement and branch coverage, and improve tests using an independent behavioral contract.
- Run a controlled campaign with a green baseline, at least three meaningful changes, failure diagnostics, and a restored green suite.
- Configure and interpret a small mutmut campaign, recognize version-dependent behavior and verify the actual source and selected tests.
- Assess survivors, cost, limitations, metric manipulation and residual risk before making a quality-gate decision.
- Independently defend your code and tests, including work suggested by AI.

### 1.1 Prerequisites and readiness

| Dependency | Required competence | Remediation if missing |
|---|---|---|
| M03–04 | Conditions, operators, functions, return values | Trace `x >= 0` and `x > 0` at -1, 0, 1. |
| M06 | Exception contracts, explicit validation | Write a function that rejects a negative integer using `raise`. |
| M08 | Isolated environment, local imports, Git, dependency versions | Reproduce a clean local pytest run and explain how imports resolve. |
| M09 | Assertions, boundary tests, regression tests, test doubles, isolation and debugging | Write a red/green regression with an independently calculated expected value. |
| M20.01 | Line/branch coverage, report scope, weak oracle demonstration | Explain the delivery-fee experiment and calculate its coverage from raw counts. |
| M17–19, M11/16, M24 preview | Secure boundaries, repeatable behavior, concurrency awareness, interface design and compatibility | Review the applicable prerequisite before using mutation analysis in a larger system. |

Readiness check (without AI): write down three inputs for the rule “zero and positive integers are accepted; negatives are rejected.” Write a precise assertion for zero and a rejection test for -1. Explain what would happen if `>=` were replaced with `>`. Run your tests and reproduce one intentional assertion failure, then restore. If you cannot distinguish a failing assertion from a collection error, return to M09 before proceeding. The broader M20 readiness gate is not waived by completing this small lab.

**Study order:** theory → hand calculation → guided mutation experiment → automated tool workflow → survivor triage → independent exercises → project transfer → mastery. Tool installation problems must not stop you learning the manual mechanism, but must be recorded as blockers to tool-specific mastery.

## 2. First principles

### 2.1 A small change can reveal a large test gap

Suppose a contract says a credit amount of zero is valid. The implementation is:

```python
def accepted(amount: int) -> bool:
    return amount >= 0
```

For this tiny example, restrict the input domain to built-in integers. A test that checks `accepted(10) is True` and `accepted(-1) is False` passes. Change the comparison to `amount > 0`. Both tests still pass; zero is now incorrectly rejected. The altered implementation is a mutant. The two tests are not sensitive to this particular change. Adding `assert accepted(0) is True` to the original suite distinguishes the versions.

| Input | Original `>= 0` | Mutant `> 0` | Distinguishes? |
|---:|---|---|---|
| -1 | False | False | No |
| 0 | True | False | Yes |
| 10 | True | True | No |

Notice that the original tests check actual outputs; the problem is not always a missing assertion. A test can be correctly written yet miss the critical input. Conversely, the right input with an assertion that only checks the return type is still inadequate.

### 2.2 Vocabulary

| Term | Meaning |
|---|---|
| Original / baseline | The unmodified implementation and specified test suite whose execution is checked first. A green baseline is necessary, not proof the original is correct. |
| Mutation operator | A transformation rule such as changing a comparison, replacing an arithmetic operator or altering a literal. |
| Mutant | One altered program variant generated by applying a transformation. |
| Mutation site | The statement, expression or other syntactic element being changed. |
| First-order mutant | A variant with one selected mutation; easier to attribute and analyze. |
| Higher-order mutant | A variant containing multiple mutations; interactions can hide or amplify differences. Awareness only in this lesson. |
| Test oracle | Independently determined expected observation, including return value, exception, state or externally meaningful side effect. |
| Kill | An attributable test failure under a mutant while that test passes on the original. Automated tool labels require validation. |
| Survivor | A mutant for which the selected tests complete successfully without detecting the change. This need not mean all repository tests executed. |
| Equivalent mutant | A changed implementation with the same observable behavior for every input and state permitted by the contract, within stated semantics. |
| Invalid / non-viable mutant | A candidate that cannot be meaningfully evaluated under the defined execution model (for example, invalid Python syntax). |
| Timeout | A run exceeded a configured execution budget. It can reflect a real termination defect or an unreliable environment. |
| Test sensitivity | Ability of a test or suite to distinguish original behavior from selected incorrect behavior. |

A mutant that raises an unexpected exception at a valid input is not automatically non-viable. If the original succeeds and the changed program fails the specified contract, it can be an important behavioral kill. A candidate that cannot even compile is different from a viable variant that causes a runtime exception. Document where failure occurs.

### 2.3 How mutation testing differs from other verification techniques

| Method | What changes? | Primary question | Typical evidence |
|---|---|---|---|
| Ordinary coverage | Instrumentation of execution; intended behavior remains unchanged | Which statements or branch transitions were reached? | Executed/missing locations and counts |
| Mutation testing | Selected implementation expressions or statements | Can the existing tests distinguish selected defects? | Mutant-specific outcomes, diffs and test failures |
| Regression testing | Tests or implementation developed to preserve a requirement | Does previously established behavior still hold? | Required results across changes |
| Software fault injection | Controlled failure condition, often a dependency, resource or runtime event | Does the system tolerate, contain or recover from failures? | Recovery, state, error handling, latency or safety evidence |

Mutation testing can be viewed as a kind of controlled fault seeding at the implementation level. It is not interchangeable with simulating a database outage, forcing a network timeout using a fake client, or killing a worker to examine recovery. Those experiments evaluate different risks. A mutation of retry limits can be detected by a deterministic unit test, whereas injecting a dependency failure evaluates the production retry behavior. Both can be useful. No production disruption is needed for this lesson.

Do not confuse mutation with Python object mutability. Changing a list during normal program execution is not mutation testing; deliberately changing the implementation of a list-processing function and retesting is.

## 3. How the process works internally

```text
Independently specified contract and risks
          |
          v
Original implementation + fixed test inventory
          |
          v
Run baseline ------ failing/invalid? --> STOP; diagnose baseline
          |
          v green
Select a source location and operator
          |
          v
Create isolated variant (one change)
          |
          v
Validate variant and run relevant unchanged tests under a budget
          |
          +--> attributable failure --> killed
          +--> clean passing run -----> survivor --> equivalence / gap review
          +--> no tests, timeout, crash, invalid or tool error --> triage
          |
          v
Restore original or discard isolated variant
          |
          v
Record counts, raw outcomes, reasons and remaining risk
          |
          v
Improve tests from requirements; run original and repeat comparable campaign
```

### 3.1 Reach, change, propagate, observe

For a behavioral defect to be detected by a normal end-to-end assertion, four useful reasoning steps are:

1. **Reach:** execution reaches the mutated location.
2. **Infect:** the changed expression produces a different internal value or state for the chosen input.
3. **Propagate:** that difference reaches an observable contract boundary.
4. **Reveal:** a meaningful oracle checks the difference and fails.

These are conceptual conditions for detection, not four separate metrics supplied by pytest. A mutation tool may also count a crash or timeout, which requires separate investigation. Use the model to design discriminating tests.

Example: `amount >= 0` vs `amount > 0`, with amount 4, satisfies reach but does not infect the decision. With zero, the decision changes. If a later operation overrides the return result, propagation can fail. If the caller sees different results but merely checks `isinstance(result, bool)`, revelation fails. For a wrong total, choose a case where the numerical difference survives aggregation and assert the independently computed amount.

**Strong versus weak mutation:** strong mutation normally evaluates externally observable program/test behavior. Weak mutation reasoning examines whether state differs at or near the mutated location. A changed internal value that never affects the public contract may not justify an additional public-behavior test. Avoid assertions on private locals simply to kill mutants.

### 3.2 Common mutation operators and discriminating inputs

These are general examples, not a promise that every Python tool generates every transformation.

| Operator family | Original → example mutant | Contract risk | Discriminating scenario |
|---|---|---|---|
| Relational | `x >= 0` → `x > 0` | Off-by-one error | `x = 0` |
| Arithmetic | `total + amount` → `total - amount` | Wrong calculation | Nonzero amount, exact total |
| Boolean | `a and b` → `a or b` | Incorrect gating | One true, one false, where combinations are valid |
| Constant | `limit = 10` → `limit = 11` | Incorrect capacity | Exact limit and next value |
| Negation | `if ready:` → `if not ready:` | Reversed decision | Ready and not ready |
| Return | `return amount` → `return 0` | Incorrect result | Positive amount with exact expected value |
| Statement / effect removal | `if seen: continue` → `if seen: pass` | Duplicate processing | Same identifier twice, verify final effect |
| Validation modification | `if type(x) is not int:` → `if False:` | Invalid input accepted | `True` rejected with TypeError |
| Loop control | `break` → `continue` | Extra iterations or effects | A small bounded sequence, observe contract |

One mutation does not represent all errors in a class. Selecting a finite set is a deliberate approximation. The underlying idea is that detecting simple representative faults can improve a suite's ability to catch some complex faults; it is not a theorem that killing every simple mutant guarantees detection of every real bug. Equivalent and redundant mutations can distort comparisons.

### 3.3 Automated tool architecture (conceptual)

Tools may parse source into an abstract or concrete syntax tree, enumerate eligible locations, create variants and execute tests in separate processes. A syntax tree represents code structure rather than arbitrary string substitutions. A concrete syntax tree can preserve formatting and other source details. A tool must preserve enough of the surrounding program to execute a meaningful variant. It may use a generated copy with several alternate implementations and an internal dispatcher that enables only one at a time rather than rewriting the original file repeatedly.

Mutmut 3 uses a function-oriented mutation-schemata model. Its documented architecture generates a separate mutation workspace, gathers test-to-function execution information, checks clean execution and deliberately forces a failure to validate wiring, then runs tests relevant to selected mutants. Cached outcomes can reduce repeated work. This is why you must verify the copy/import boundary and distinguish the full suite from the selected subset. Internal details and supported syntax change between releases; M27 owns interpreter internals, and later M20 lessons own plugin and concurrency architecture.

### 3.4 Why baseline and negative controls matter

A baseline failure can make every mutant appear killed even though the test fails without any change. A collection failure can mean an import error, not a detected domain defect. A mutant that is never used because a test imports the installed original can appear to survive. A forced negative control (an intentionally wrong behavior that should be noticed) checks the measurement pipeline. For each attributable failure, inspect the exact test, observed output or exception and diff. If the same test is already red on the unmodified implementation, the kill is not trustworthy.

## 4. Outcomes and triage: do not trust labels blindly

| Outcome | Interpretation | What to do |
|---|---|---|
| Killed by assertion | Original passes, mutant produces wrong result or state | Confirm the failed assertion represents an intended requirement. |
| Killed by exception-contract check | Expected exception missing, wrong exception raised, or unexpected exception on valid input | Confirm the test reaches the intended operation; distinguish unrelated setup failure. |
| Survived | Selected tests passed | Inspect diff; ask for a valid counterexample; inspect test selection and oracle. |
| No tests / not reached | No relevant execution or test selection | Investigate coverage and collection; do not silently omit from reporting. |
| Equivalent | No distinguishing observation under stated contract | Provide reasoning and review; do not write arbitrary private-state tests to force a kill. |
| Invalid candidate | Cannot parse or execute under the defined model before meaningful testing | Record generator or compatibility issue; do not count as an ordinary behavioral kill. |
| Timeout | Budget expired | Repeat baseline and reproduce with a justified bound; classify genuine nontermination separately from environment delay. |
| Crash / suspicious / tool error | Uncertain execution or process failure | Investigate evidence; distinguish caused fault from infrastructure, and do not automatically call a behavioral kill. |
| Skipped / excluded / unchecked / interrupted | Scope or run did not produce behavioral evidence | Record reason, owner and whether analysis must be resumed. |
| Caught by type checker | A configured checker detected a violation before/independently of tests | Report separately; not evidence that pytest caught it. |

These categories mix raw execution statuses and engineering dispositions. A survivor can later be adjudicated equivalent. Do not count it as both survivor and equivalent in a partitioned score. Keep the raw outcome unchanged in the ledger and store a separate reviewed disposition. You can have unresolved equivalence candidates; “I tried a few examples” is not proof.

### 4.1 Equivalent and redundant variants

On the integer-only domain, `amount >= 0` and `amount > -1` accept exactly the same values. With fixed built-in integer comparison semantics and no other effects, neither test should fail merely because this comparison changed. If floats were allowed, `-0.5` would distinguish them. The equivalence argument depends on the domain. Type annotations alone do not establish this domain; runtime validation or a trusted precondition must support it.

Redundant mutants are different: two mutants may both change behavior in the same way relative to the original. For instance, two different constant expressions producing 501 instead of 500 can both be killed by the same pricing assertion. Counting them separately may overweight one requirement. In general determining semantic equivalence for arbitrary programs is undecidable; review finite cases, mathematical equivalence and relevant side effects rather than expecting an automatic proof.

### 4.2 Distinguishing missing tests from weak oracles

Imagine a survivor changes `return total` to `return 0`. If all test fixtures produce zero, reach is not enough; choose a nonzero total. If a fixture produces 20 but tests only `total >= 0`, choose an exact expected total. If a mock replaces the whole calculation, no input can expose the real code; remove that mock at the unit boundary and use a real implementation. These three gaps require different repairs. First establish what behavior is required, then improve the smallest relevant test. Do not add a test that compares source text or the name of the mutant.

## 5. Mutation-score mathematics and conventions

### 5.1 Define the population before calculating

A classical mutation adequacy ratio is killed mutants divided by non-equivalent mutants in a fully evaluated viable population. In real runs, skipped, invalid, timed-out and not-reached candidates complicate that definition. Use explicit reporting conventions. There is no single universally interchangeable percentage across tools and policies.

For this lesson's manually selected campaign, report the **strict behavioral kill rate**:

```text
K = confirmed behavioral kills
S = viable surviving mutants not adjudicated equivalent
strict rate = 100 × K / (K + S), when K + S > 0
```

This excludes equivalent, invalid, timed-out, untested, skipped and unresolved candidates from the narrow rate. It is intentionally conditional on determinate, relevant outcomes. For decision-making also report total candidates and every excluded/unresolved category. The narrow rate may appear excellent even when most variants were not evaluated; it is not a completeness metric. If denominator is zero, the rate is undefined / N/A, not 0% or 100% by default. For all these calculations, retain integer counts and round only the displayed percentage.

### 5.2 Worked example (illustrative numbers, not measured)

Assume 50 generated candidates, after review of raw statuses:

| Mutually exclusive disposition | Count |
|---|---:|
| Confirmed killed | 30 |
| Viable survivor | 8 |
| Equivalent (reviewed) | 4 |
| Invalid / non-viable | 2 |
| Timeout (unresolved) | 3 |
| No tests | 2 |
| Unchecked | 1 |
| Total | 50 |

Strict behavioral rate = 30/(30+8) × 100 = **78.95%**. Determinate non-equivalent outcomes = 38/50 × 100 = **76%** of generated candidates. If all viable mutants had been evaluated, the classic non-equivalent population would not omit no-test candidates by convenience. One possible conservative population metric treats unresolved viable candidates as not detected and excludes only reviewed equivalent and invalid candidates: 30/(50−4−2) × 100 = **68.18%**. This is a separate policy metric; it does not assert that the unresolved cases are survivors.

If a policy explicitly counts timeout as detection and includes timeout candidates in its denominator but not no-test or unchecked candidates, the result for this example would be (30+3)/(30+8+3) × 100 = **80.49%**. The three numbers answer different questions. Counting a timeout does not show a functional assertion was effective. Always display the formula and categories rather than comparing unlabeled percentages.

### 5.3 Weighted aggregation and comparability

Module A has 9 kills out of 10 determinate non-equivalent variants (90%); module B has 30 out of 50 (60%). The pooled strict rate is (9+30)/(10+50) × 100 = **65%**, not the unweighted average of 75%. Report each module separately too, because a critical survivor in a small authorization module may matter far more than many harmless kills in utilities.

If a new version of the generator creates more mutants, if you change excluded paths, if a test selector changes or if timeouts increase, the denominator may change. Compare counts using identical tool version, source scope, mutation operator selection, test inventory and review policy wherever possible. When comparing a changed implementation, document the changed mutant population; identical IDs may not denote identical changes across revisions. A rising score without this context is ambiguous.

## 6. Guided laboratory — Credit validation and duplicate-effect detection

**Difficulty:** intermediate, then advanced reasoning. **Goal:** expose weak tests even at full coverage; inspect three first-order changes and a justified equivalent mutant. **Prerequisites:** Sections 1–5 and M09 pytest/exception contracts. **Tools:** Python 3.13, pytest 9.0.2 and Coverage.py 7.13.3. No network or production data required after installation. The example is deliberately local and educational; it is not a financial processing system.

### 6.1 Environment and scratch structure

Create a new disposable folder named `mutation-workshop` outside the curriculum tree; do not create a new `Labs/` entry. Use an isolated virtual environment with reviewed packages from your approved package source. If the previous lesson's isolated environment already has these pinned versions, reuse it only if you can verify its provenance and environment state. On Linux/macOS from the new folder:

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install "pytest==9.0.2" "coverage==7.13.3"
python --version
python -m pytest --version
python -m coverage --version
python -m pip check
```

On Windows PowerShell, use `py -3.13 -m venv .venv` and then activate with `.\.venv\Scripts\Activate.ps1`. If your policy restricts activation, call `.\.venv\Scripts\python.exe` instead of `python`; do not relax security settings. The remaining manual steps are Python-based and can be attempted on any supported platform, but record the actual environment rather than assuming identical results. The automated tool workflow later uses Linux or WSL for the pinned release.

Use your editor to create this structure (all files local scratch artifacts):

```text
mutation-workshop/
├── mutation_lab/
│   ├── __init__.py             # empty
│   └── rules.py
├── tests/
│   └── test_rules.py
├── pyproject.toml
└── .gitignore
```

`.gitignore` contents:

```gitignore
.venv/
__pycache__/
.pytest_cache/
.coverage
coverage.json
mutants/
*.log
```

`pyproject.toml` initially contains:

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]

[tool.coverage.run]
branch = true
source = ["mutation_lab"]

[tool.coverage.report]
precision = 2
```

Run from the workshop root. `python -m pytest` makes the current project directory available for normal imports. Verify that `python -c "import mutation_lab.rules as r; print(r.__file__)"` points to your workshop after creating the source. Do not put an installed package of the same name on the import path. Work without credentials, network clients, other pytest projects, external processes or production integrations. A virtual environment is dependency isolation, not a security sandbox.

### 6.2 Behavioral contract first

The example has two functions. `normalize_amount` accepts only built-in `int` (including zero, excluding `bool` and subclasses) and rejects negative integers. `credit_total` accepts a finite list of `(event_id, amount)` pairs where each ID is a nonempty built-in string and each pair has the documented shape; these shape and ID constraints are trusted preconditions, not validated by this simple function. It validates every amount before ignoring duplicate IDs, then adds only the first occurrence's credit. Later duplicates of the same ID may carry different valid amounts but do not alter the total. Validation of a negative or wrongly typed amount on a duplicate must still reject the entire call. No database or external state is changed. Inputs must not be mutated. This models batch deduplication, not distributed exactly-once processing.

| ID | Requirement | Independent examples |
|---|---|---|
| R1 | Exact built-in integer type; other types raise TypeError | `True`, `1.5`, `'3'`, `None` invalid |
| R2 | Accept zero and positive integers, negative raises ValueError | `0 → 0`, `7 → 7`, `-1` rejected |
| R3 | Each first ID contributes its amount | `[('a', 5), ('b', 2)] → 7` |
| R4 | Duplicate ID contributes nothing more | `[('a', 5), ('a', 5)] → 5`; differing valid duplicate amounts also ignored |
| R5 | Every amount is validated before deduplication; entire call fails on invalid amount | `[('a', 5), ('a', -1)]` raises ValueError |
| R6 | Empty list returns zero; no mutation of input or external effects | `[] → 0`; repeated identical calls yield same result |

Do not silently add an upper bound or real monetary policy. For practical exercises use tiny integers and at most 20 records. Production parsers need explicit size and shape limits (M17), business-specific money contracts and durable idempotency (M18), which are not part of this pure lab.

Create `mutation_lab/rules.py`:

```python
def normalize_amount(amount: int) -> int:
    if type(amount) is not int:
        raise TypeError("amount must be an integer")
    if amount >= 0:
        return amount
    raise ValueError("amount must be nonnegative")


def credit_total(events: list[tuple[str, int]]) -> int:
    seen: set[str] = set()
    total = 0
    for event_id, raw_amount in events:
        amount = normalize_amount(raw_amount)
        if event_id in seen:
            continue
        seen.add(event_id)
        total += amount
    return total
```

The annotation documents intended types but does not validate at runtime. `type(amount) is not int` deliberately excludes booleans despite `bool` being a subclass of `int`. Explicit exceptions are not removed by Python's optimization flag. `seen` is local to each invocation. Each loop validates the amount, tests membership, adds a new ID and increases the total; `continue` skips only the remaining body for duplicates. The original input list and tuples are not modified. For bounded-size IDs and integers, expected time O(n), auxiliary space O(u) for u unique IDs; hashing, integer width and worst-case hash behavior can change the cost. No benchmark is implied.

Trace `[('a', 5), ('a', 5), ('b', 2)]`:

| Iteration | Amount valid? | Seen before | Duplicate? | Total after |
|---|---|---|---|---:|
| 1 | Yes | `{}` | No | 5 |
| 2 | Yes | `{'a'}` | Yes | 5 |
| 3 | Yes | `{'a'}` | No | 7 |

If `continue` becomes `pass`, the second iteration falls through and adds 5 again, so the total becomes 12. This is a testable observable contract violation. `pass` is a no-op, not a loop-control statement.

### 6.3 Phase A — Baseline suite with an intentional oracle gap

Create `tests/test_rules.py` (initial teaching suite only; do not adopt this as your final regression suite):

```python
import pytest

from mutation_lab.rules import credit_total, normalize_amount


def test_positive_amount():
    assert normalize_amount(7) == 7


def test_negative_amount():
    with pytest.raises(ValueError):
        normalize_amount(-1)


def test_bool_is_not_an_amount():
    with pytest.raises(TypeError):
        normalize_amount(True)


def test_distinct_ids_add():
    assert credit_total([("a", 5), ("b", 2)]) == 7


def test_duplicate_total_is_nonnegative():
    assert credit_total([("a", 5), ("a", 5)]) >= 0
```

The last assertion is a genuine invariant for valid data, but alone it does not establish R4. It calls the real function with a duplicate and observes the return, but both 5 and 10 satisfy the assertion. R2's zero boundary is also absent. Do not use AI to complete the suite yet; predict the weaknesses first.

```bash
python -m pytest --collect-only -q
python -m pytest -q
python -m coverage run -m pytest -q
python -m coverage report -m
python -m coverage json -o coverage.json
```

**Expected observations:** five collected passing tests and full measured statement/branch coverage of the small source package. The exact counts from the reference execution are recorded in Section 6.7. All decisions and loop entry/exit are exercised, but zero's decision is not distinguished by the existing inputs. `coverage.json` provides raw statement and branch counts; the combined rate is not a mutation score. If your report is different, investigate the import, configuration and collection before applying a mutant.

### 6.4 Phase B — Manual first-order campaign

Make a clean local source control checkpoint or save a trusted original copy of `rules.py` outside the editable package. Each change below is performed **separately** on the original in the private workshop; do not combine them. Keep `tests/test_rules.py` unchanged until the campaign finishes. Run `python -m pytest -q` immediately before and after each variant. Inspect the failure details instead of simply observing a nonzero exit code. Record your diff and results before restoration. Restore only the one workshop file from your checkpoint; never run a destructive Git reset or discard unrelated work.

| ID | Original text | Replace with | Predicted initial outcome | Risk / discriminating test |
|---|---|---|---|---|
| M1 | `if amount >= 0:` | `if amount > 0:` | Survives | Zero should normalize successfully. |
| M2 | `if type(amount) is not int:` | `if False:` | Killed | The bool rejection test expects TypeError. |
| M3 | `            continue` | `            pass` | Survives | Duplicate total must equal 5, not just be nonnegative. |
| M4 | `if amount >= 0:` | `if amount > -1:` | Passes; equivalent after reasoning | All values reaching comparison are built-in ints. |

For M1, explain why the positive and negative tests do not distinguish the versions. For M2, `True >= 0` is true, so the changed implementation returns `True`; the exception expectation should fail for the intended reason. For M3, test input reaches the duplicate branch, but the value 10 passes `>= 0`. For M4, both comparisons have identical truth values over integers. Preserve its raw passing status separately from the reviewed equivalence disposition.

Useful commands while each variant is active:

```bash
python -m pytest -q
python -m coverage run -m pytest -q
python -m coverage report -m
```

The coverage command is optional for each variant; it is particularly informative for M1 and M3. A tool may count a different static set of branches after a mutation; compare the actual source structure, not just percentages. M2's constant false condition is structurally different and does not need a comparable coverage claim. The tests must not be weakened or changed to manufacture a kill. A red result is expected only for the targeted defect and must be followed by restoration and a green baseline. If the result fails for an import, fixture or usage issue, label it unresolved.

### 6.5 Phase C — Improve the oracle and the boundary selection

After all four initial trials, restore the correct implementation. **Add** the following tests to `tests/test_rules.py` while keeping the initial five unchanged for a controlled comparison. The weak invariant remains visible during this experiment; later you may consolidate redundant tests under normal code review, not during the comparison.

```python
def test_zero_amount_is_valid():
    assert normalize_amount(0) == 0


def test_duplicate_contributes_once():
    assert credit_total([("a", 5), ("a", 5)]) == 5


@pytest.mark.parametrize("bad", [1.5, "3", None])
def test_other_noninteger_amounts(bad):
    with pytest.raises(TypeError):
        normalize_amount(bad)


def test_invalid_duplicate_still_rejected():
    with pytest.raises(ValueError):
        credit_total([("a", 5), ("a", -1)])


def test_duplicate_with_different_valid_amount():
    assert credit_total([("a", 5), ("a", 9), ("b", 2)]) == 7


def test_empty_events():
    assert credit_total([]) == 0


def test_input_unchanged_and_calls_repeatable():
    events = [("a", 5), ("b", 2), ("a", 1)]
    before = events.copy()
    assert credit_total(events) == 7
    assert credit_total(events) == 7
    assert events == before
```

Each expected value follows the table of requirements rather than copying the function's logic. R4's exact total is the key improved oracle. R2's new zero case is a boundary, not a random additional example. R5 checks that validation is not accidentally moved below the duplicate check. R6 tests absence of input mutation for this list of immutable pairs and repeatability for selected cases. The examples do not prove all possible side effects absent; inspect the small pure implementation too.

```bash
python -m pytest --collect-only -q
python -m pytest -q
python -m coverage run -m pytest -q
python -m coverage report -m
```

Repeat M1–M4 independently with the strengthened suite. Restore the correct source and rerun after each. For M3, several tests can now detect the duplicate effect. It is sufficient to demonstrate one legitimate failure, but record every reported failure. For M4, do not try to kill it by violating the agreed input domain or asserting source formatting. Keep the equivalence proof in your ledger.

### 6.6 Phase D — Invalid candidate and timeout reasoning

A syntax-invalid candidate is easy to demonstrate without executing it: change `if amount >= 0:` to `if amount >=:` in an isolated source copy. Check syntax with `python -m py_compile mutation_lab/rules.py` and restore immediately. Do not report that as an ordinary pytest kill. In a syntax-aware tool this candidate might never be emitted. The candidate does not belong in the four-variant comparison; it is a separate classification control.

For a bounded demonstration of a timeout, use the following scratch script `timeout_control.py` (create only in the workshop):

```python
import subprocess
import sys


def main() -> None:
    try:
        subprocess.run(
            [sys.executable, "-c", "import time; time.sleep(3)"],
            timeout=1,
            check=True,
            shell=False,
        )
    except subprocess.TimeoutExpired:
        print("TIMEOUT: no behavioral verdict")


if __name__ == "__main__":
    main()
```

Run `python timeout_control.py`. It launches only the current Python executable with a fixed harmless three-second delay and applies a one-second subprocess timeout. `subprocess.run` terminates and waits for its direct child on timeout; process creation itself may delay when a timeout can be reported. The example does not implement a general process-tree watchdog and must not be adapted to arbitrary commands. Expected printed result: `TIMEOUT: no behavioral verdict`. This demonstrates a supervisor outcome, not an actual mutmut timeout or a measured software performance defect. No infinite loop, heavy allocation or external failure injection is required. In practice a real mutant could alter loop termination; validate the budget and causal link before counting it as detection. Remove this scratch script after collecting evidence.

### 6.7 Reference observations and campaign calculations

The following reference observations were obtained on CPython 3.13.5, Linux x86-64, pytest 9.0.2 and Coverage.py 7.13.3. Each variant ran in a fresh temporary copy of the lab with third-party pytest plugin autoload disabled; this prevents stale bytecode, unrelated plugins and cumulative mutations from distorting the comparison. Your run should reproduce the behavior, not necessarily the execution times or diagnostic formatting.

| Variant | Initial suite (5 tests) | Strengthened suite (14 tests) | Reviewed disposition |
|---|---|---|---|
| Original | 5 passed, exit 0 | 14 passed, exit 0 | Valid green baseline |
| M1 — boundary | 5 passed, exit 0 | 1 failed, 13 passed, exit 1 | Survived → killed |
| M2 — validation | 1 failed, 4 passed, exit 1 | 2 failed, 12 passed, exit 1 | Killed → killed |
| M3 — duplicate effect | 5 passed, exit 0 | 3 failed, 11 passed, exit 1 | Survived → killed |
| M4 — equivalent comparison | 5 passed, exit 0 | 14 passed, exit 0 | Raw survivor → reviewed equivalent (both suites) |
| Restored | 5 passed, exit 0 | 14 passed, exit 0 | Original restored |

The original, M1, M3 and M4 each recorded 16/16 statements and 8/8 branch destinations (100% combined) under both suites. M2 recorded 15/15 statements and 6/6 branch destinations (also 100% combined) because the constant-false guard changes the analyzable structure. In other words, measured coverage stayed at 100% while test sensitivity changed dramatically.

Specific observed diagnostics:

- M1: `test_zero_amount_is_valid` raised an unexpected `ValueError` rather than returning zero.
- M2: `test_bool_is_not_an_amount` and, in the strengthened suite, the float case `test_other_noninteger_amounts[1.5]` failed because no TypeError was raised. The string and None cases still raised TypeError at the later comparison, not at the intended type guard. This is a concrete reminder that a broad contract check can be satisfied by a different internal failure; do not claim the validation guard was tested merely because some rejection tests pass. The bool and float cases provide direct counterexamples.
- M3: the exact duplicate assertion observed 10 instead of 5; the differing duplicate fixture observed 16 instead of 7; the repeatable-call test observed 8 instead of 7 on its first call. The weaker nonnegative-total check still passed.
- M4: all tests passed. The equivalence disposition is based on integer comparison reasoning, not merely those passing tests.
- The separate syntax-invalid candidate failed compilation with `SyntaxError` (exit 1); the restored source compiled successfully (exit 0). The bounded timeout control printed `TIMEOUT: no behavioral verdict` and returned exit 0 from its own supervisor. Neither was included in the four-variant score.

The strict comparison uses only M1–M3: M4 is reviewed equivalent. Before improvement one kill among three eligible variants is 33.33%; after improvement three among three is 100%. The raw kill counts across all four candidates are 1/4 and 3/4 respectively. Neither percentage describes ungenerated defects. The validation and duplicate mutants were manually selected by design, not claimed as mutmut-generated variants.

### 6.8 Acceptance criteria and cleanup

| Evidence ID | Pass criterion |
|---|---|
| A20.02-01 | Baseline source and test inventory recorded; five initial tests pass; coverage counts interpreted accurately. |
| A20.02-02 | One diff per M1–M4 with unchanged initial tests, captured failure/pass, then restored green baseline. |
| A20.02-03 | M1/M3 survivors correctly attributed to missing boundary and weak oracle; M2 failure is an exception-contract violation. |
| A20.02-04 | Strengthened original suite passes; each of M1–M3 is independently detected; M4 equivalence justified with domain assumptions. |
| A20.02-05 | Raw and adjusted counts reconcile; score denominator and timeout policy explained. |
| A20.02-06 | Syntax-invalid and timeout controls separated from behavioral score; no uncontrolled process or resource use. |
| A20.02-07 | Source restored exactly, final test inventory reviewed, independent changes explained and evidence retained. |

If any initial prediction differs, do not force the result to match. Inspect `rules.__file__`, the test collection, diff and failure trace. A source change may be hidden by cached bytecode if rewriting quickly with the same timestamp and file size; use a fresh scratch copy or remove only the known lab's `__pycache__` after stopping tests. Never delete arbitrary cache directories. Save source/test digests, tool versions, each command and exit code, test names and failure reason. Restore from the trusted baseline and run full tests once more. Archive only sanitized evidence, and delete the workshop after retaining it if you no longer need it.

## 7. Automated mutation testing with mutmut

Manual mutation is valuable for reasoning about specific faults, but a larger codebase may have hundreds or thousands of eligible sites. An automated tool enumerates variants and coordinates the relevant tests. You still need a human-readable contract and survivor triage. For this module, use mutmut, the tool named in the roadmap.

### 7.1 Version and platform boundary

The following is a documented learner workflow for **mutmut 3.7.0**; it is separate from the executed manual experiment. It does not assert automated execution success. This pin is selected for a stable teaching interface, not a claim that it is the latest version. Python 3.13 is within its published support range. The pinned release requires fork support; use Linux, or WSL on Windows. macOS has fork but native libraries may have compatibility problems; verify on the actual runtime. Newer mutmut releases can have different process strategies, options, outcome mapping and reporting. Never assume a command from 2.x or another 3.x release works unchanged. In particular, the older `paths_to_mutate` and `tests_dir` settings differ from the documented 3.7.0 keys.

Use a new virtual environment in a clean copy of the **restored** workshop with the strengthened `tests/test_rules.py`. Do not install dependencies into production or globally. Review the official package page and your organization's approved index, direct/transitive versions and hashes before use. If the package cannot be installed or compatibility fails, record BLOCKED and complete the manual analysis rather than substituting made-up results. Pinning a direct version is not a complete dependency lock; record the installed environment and use a reviewed full lock for repeated work.

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install "pytest==9.0.2" "coverage==7.13.3" "mutmut==3.7.0"
python -m pip check
python -c "from importlib.metadata import version; print(version('mutmut'))"
mutmut --help
mutmut run --help
python -m pytest --collect-only -q
python -m pytest -q
```

Verify actual CLI options before using optional flags. If an installation needs a missing native wheel or build tool, stop and select a reviewed supported environment; do not download arbitrary executables. Official version-specific package instructions: <https://pypi.org/project/mutmut/3.7.0/>. Use an authorized shell in the lab. No production services or credentials should be reachable.

### 7.2 Configure the mutation target and test selection

Append this section to the existing `pyproject.toml` (do not create a second `[tool.mutmut]` table):

```toml
[tool.mutmut]
source_paths = ["mutation_lab/"]
pytest_add_cli_args_test_selection = ["tests/"]
mutate_only_covered_lines = false
```

| Setting | Purpose and trade-off |
|---|---|
| `source_paths` | Defines the source copied/considered for mutation. Tests and virtual environment are not targets. |
| `pytest_add_cli_args_test_selection` | Explicit pytest selection arguments; include all lab tests. A narrower selector may miss a detecting test. |
| `mutate_only_covered_lines` | False avoids an additional line-coverage filter. It does not guarantee every source expression is mutated or every uncalled function tested. |

The pinned release is function-oriented and uses execution information to select relevant tests; unsupported syntax and uncalled functions can limit results. `also_copy` is useful when tests need additional files in the generated workspace. This simple lab requires no external fixture files. Do not add secrets, home directories or unrelated paths to copy configuration. `max_stack_depth` can narrow the tests considered for a function; leave it at the installed default for this teaching lab and document any later change. Coverage-based filtering, type-checker filtering, pragma exclusions and test selection all alter the population and may conceal useful faults. If enabled in a real project, record exactly which policy changed and why. Do not use them merely to increase a score.

### 7.3 Run, inspect, improve and rerun

Before execution, confirm the workshop has a committed or otherwise preserved correct source, the tests pass, the configuration points only to this package and no unrelated test plugins/services are involved. Check `mutmut run --help` for the installed version's worker-limit option and restrict the campaign to one or two workers when supported. Run a small package only. Stop the campaign if it exceeds an agreed local budget (e.g. five minutes), record unchecked cases and do not present a partial result as complete. Allow children to terminate and verify none remain before deleting files.

```bash
mutmut run
mutmut browse
```

The run creates generated mutation artifacts and result data under `mutants/`. The browser is an interactive terminal UI for inspecting candidate diffs and outcomes. In a headless or unsupported terminal, check `mutmut --help` for available reporting commands, for example `mutmut results` and `mutmut show` with a real mutant ID. Do not invent IDs; copy them from the actual report. If available, use `mutmut export-cicd-stats` to save the count report; inspect the generated file and schema rather than guessing values. CLI reporting syntax varies; use `--help` to confirm parameters. The following is an illustrative result ledger layout, **not** tool output:

| Actual mutant ID | Original → mutation | Selected test(s) | Raw status | Reviewed disposition | Next action |
|---|---|---|---|---|---|
| `<from tool>` | compare diff | record observed tests | record raw label | classify | test, justify, or investigate |

Select one survivor or suspicious result. Inspect its diff and reason from the contract. Reproduce the change manually in a separate disposable source copy with the relevant tests, then the full suite. Do not apply mutants directly to your main source. If you deliberately use `mutmut apply`, do so only on a committed disposable copy, inspect the diff, and restore after reproducing. The manual replacement method is enough here. A tool's forced-fail check, if available, is useful evidence of wiring but does not replace inspection of individual kills.

Write a new test only if the survivor exposes a contract gap. First run it on the correct source; then demonstrate it detects the relevant wrong behavior. After changing tests or dependencies, prefer a fresh scratch campaign with the same config and a clean generated `mutants/` directory. This avoids relying on incremental cache semantics. Preserve old reports outside the fresh run for comparison. Check the scope and new test inventory; do not assume a cached kill is still valid. Compare raw counts and actual diffs, not just the UI percentage.

### 7.4 Tool outcomes and score policy

Mutmut reports discrete statuses rather than providing a guarantee of behavioral correctness. Typical 3.x result categories include killed, survived, no tests, timeout, suspicious, skipped, not checked, interrupted, process crash and (when configured) type-check detection. Some raw killed statuses can include runner errors; some timeout statuses arise from signals. Do not equate every nonzero process exit with a genuine test kill. For the pinned 3.7.0 workflow, use the **count report** and the explicitly defined lesson metric in Section 5, not a claimed built-in aggregate percentage. The later badge feature is not part of the pinned workflow; it was introduced in a subsequent release. No native percentage or exact version-specific status-code mapping is asserted here. The exact status-to-exit-code mapping of your installed release must be checked against its source and reproduced locally before making tool-status assumptions. In particular, pytest's own exit meanings are not necessarily mutmut's mapping: ordinary pytest 0 indicates success, 1 test failure, 2 interrupted, 3 internal error, 4 usage error, and 5 no tests collected. Inspect actual collection and failure stage.

For the manual campaign the precise denominator is K+S (after equivalence review); for the automated exercise report the same **learner-defined** strict metric from confirmed behavioral kills and adjudicated non-equivalent survivors, alongside every other raw status. Do not call it “mutmut's score.” If a tool version computes its own percentage, verify the exact numerator, denominator, status classifications, handling of zeros and exclusions in that version before comparing. Some tools count timeouts or static detections; others do not. Until verified, report raw counts only for the native tool and label the native aggregate unverified. This is especially important for incomplete runs, no-test cases and unresolved equivalents.

**Automated exercise acceptance:** record the installed version, command help, config, green baseline and collected tests; run on an authorized platform; retain raw report, generated/eligible counts, candidate diffs and at least one attributable kill or reviewed survivor; calculate the declared lesson metric, show how timeout and unknown states are handled, and restore/verify the original. If the tool cannot run, the automated exercise remains BLOCKED even if manual work passes. Do not reproduce a screenshot or mock JSON and call it an actual run.

## 8. Cost, architecture and engineering trade-offs

Naive work estimate: with M mutants and T tests, running the complete suite for each is roughly M×T test executions, plus generation, setup, collection and reporting overhead. If a suite takes 10 seconds and 300 variants are tested serially, the simple upper-style estimate for repeated full-suite time is 3,000 seconds = 50 minutes, before other overhead. If the average selected suite takes 0.4 seconds, that repeated portion becomes 120 seconds. These are illustrative arithmetic estimates, not benchmarks or promises. Parallel workers can reduce wall time but CPU, memory, process startup, disk, fork safety, flaky tests and shared resources impose limits. Four workers do not guarantee 4× speedup. A hanging variant can consume its full timeout.

A sensible risk-based workflow:

1. Start with small pure functions representing critical business decisions.
2. Run ordinary fast unit and integration tests first; reject a red baseline.
3. Establish coverage and test inventory, then apply mutation analysis to a bounded source scope.
4. Keep a full periodic campaign where resources allow, rather than assuming changed lines alone are sufficient. Use targeted campaigns as faster feedback with declared exclusions.
5. Evaluate outcomes at the requirement level. Do not spend hours killing a harmless message-text mutant unless the message is a public contract.
6. Establish an explicit resource and review budget, report unfinished results, and use verified caches only.
7. Preserve regression tests from meaningful findings; avoid adding redundant or brittle tests solely to increase an aggregate number.

A maintainable architecture separates deterministic policy functions from I/O adapters. The policy can be mutated and checked rapidly; a smaller number of integration tests verify real adapter contracts, persistence and wiring. A fake external provider can make a unit test deterministic without replacing the function under test. A unit test of a fake database cannot establish actual transactional guarantees. Modules 20.03–20.12 extend this design with fixture organization, deterministic failure simulation, contract tests, matrices and CI triage.

## 9. Quality gates and survivor review

Do not establish a universal 80%, 90% or 100% mutation target. A gate is a reviewed policy linked to risks, a stable metric and reproducible execution. For critical validation and authorization rules, an individually reviewed unresolved survivor may block release even if the aggregate score is high. For low-risk generated or cosmetic code, documented exclusions may be reasonable. A policy must distinguish a failure of the software, a gap in tests, a tool error and missing evidence.

| Question | Evidence required |
|---|---|
| Is original green? | Full baseline status and inventory; no missing or skipped critical tests. |
| Is the change in scope? | Source path and mutant diff, original revision and tool version. |
| Is the failure attributable? | Specific failed oracle and expected/actual observation; original same test passes. |
| Is the survivor meaningful? | Distinguishing input and contract, or justified equivalence with assumptions. |
| Is the campaign complete? | Generated, evaluated, skipped, timeout, no-test, unresolved and other counts. |
| Is the metric comparable? | Same scope/config and status conventions, or explicit change log. |
| Is a release acceptable? | Critical requirements checked, residual risk owner and exception expiry; actual CI evidence later. |

A local demonstration policy for the three known relevant manual mutants is to require all three attributable kills, restored baseline and justification for the fourth equivalent variant. This is a pedagogical gate for a fixed hand-selected population, not an industry standard. The first campaign would fail because M1 and M3 survive; the strengthened campaign can pass when evidence confirms all conditions. In real projects a numeric gate alone is insufficient. A timeout caused by system overload does not meet a functional gate. Unknown counts should trigger triage rather than silently being treated as success.

### 9.1 Decision tree for a survivor

```text
Survivor
  ├─ Was the intended changed code imported and reached?
  │     No -> fix measurement/test selection; rerun
  ├─ Does a valid input/state produce different behavior?
  │     Unknown -> investigate, retain unresolved disposition
  │     No with justified equivalence -> document and review
  ├─ Is the difference externally meaningful under the contract?
  │     No -> review requirement and residual risk; avoid brittle assertions
  └─ Yes -> define expected behavior independently, add or improve test
           -> original green? mutant red for right reason? restored green?
```

Do not change the contract simply because a mutant survives. If the original implementation violates the intended contract, first address that real defect using regression-first repair, record a new baseline and start a new campaign. Mutation testing is not a reason to rewrite correct production code to remove a difficult-to-test branch without design review.

## 10. Troubleshooting guide

| Symptom | Likely causes | Evidence-first action |
|---|---|---|
| All variants appear killed | Baseline red, fixture setup error, wrong import, runner issue | Rerun same test inventory on original; inspect first failure. |
| All variants survive | Weak oracle, missing boundary cases, test selection or original import | Run a known wrong-value negative control, confirm source path and exact test. |
| No tests found | Wrong root, naming, selection, missing copied fixture | Run `python -m pytest --collect-only -q`; compare copied workspace config. |
| Source restoration still produces red | Mutants accidentally combined, stale import/bytecode, test changed | Inspect diff, use new interpreter and fresh copy, compare trusted source digest. |
| Mutmut doesn't start | Missing fork support in pinned version, incompatible dependency, wrong CLI | Check installed versions, release docs, `pip check`, supported Linux/WSL setup. |
| Tool claims kill but test reproduces as pass | Subset, cached outcome, unrelated runner error, version issue | Inspect raw status, reconstruct exact change in fresh copy, run relevant/full tests. |
| Timeout varies across runs | Slow worker, interference, nondeterminism, real nontermination | Compare green baseline under same load, bound repeat trials, investigate rather than counting automatically. |
| Many similar survivors | Equivalent/redundant variants, overly broad generator scope | Group by behavior/requirement, prove only where possible, report exclusions. |
| Score increases after configuration edit | Population changed | Compare raw counts and config diff; do not claim improved tests. |
| Type-check filtered mutant | Static violation | Keep distinct from behavioral kills; check whether runtime boundary still needs tests. |

A test failure is an observation, not automatically the root cause. Use M09's minimal reproduction and debugging workflow. Inspect the selected test, inputs, actual result, first violated invariant and mutant diff. Keep logs synthetic and redact any protected fields. Never share a source tree or runtime report with an external AI service without authorization.

## 11. AI-assisted coding verification and test integrity

A coding agent can generate plausible tests that improve the number of collected cases without improving sensitivity. It may reproduce the implementation formula in the expected value, mock out the actual calculation, remove failing tests, narrow pytest selectors, mark tests skipped, update a snapshot to an incorrect result or change mutation filters. These actions can hide real defects. The test suite and its measurement configuration are part of the code under review, not an unquestioned oracle.

Use this independent workflow:

1. Before using AI, write the requirement table and expected values by hand. Identify at least one boundary and one effect that matter.
2. Preserve the baseline source, tests, collection list, coverage configuration and mutant ledger. Review the diff of any AI proposal, including test and configuration changes.
3. For a generated test, explain each assertion and why a realistic mutant would fail it. If an assertion only calls a function or checks an overly broad exception, improve its oracle.
4. Keep the test inventory stable while testing a single mutant. Verify original green and attributable mutant red, followed by restored green.
5. Independently create at least one unseen input or holdout test that the AI did not design. Test the actual implementation, not an AI mock. Do not reveal holdout answers before the independent assessment.
6. Audit exclusions, skipped tests, timeouts, type-check filtering and cached results. Do not accept a generated summary that conflicts with the actual logs.
7. Defend the implementation and modify one requirement without AI. Only then use AI as a reviewer; independently verify its suggestions.

Security boundary: running mutants means executing deliberately altered code. Even trusted code can acquire unexpected side effects. Use local copies with synthetic data, no secrets, minimal permissions, no live network or database, and strict workload limits. A source-control branch alone is not runtime isolation. If testing a real service later, use an authorized sandbox or container, controlled dependencies and resource budgets; never aim a mutated service at production. A clean mutation report is not a security audit.

## 12. Industry transfer and scope boundaries

| Discipline | Example mutant or fault model | Meaningful oracle / residual risk |
|---|---|---|
| Software engineering | Comparison at refund or eligibility threshold | Exact allowed/rejected result, error category and no unauthorized state change. Real financial contract must be defined separately. |
| Backend engineering | Remove request validation or alter duplicate-ID decision | Rejection and no side effect, actual database/integration evidence later. |
| Data engineering | Change `>=` boundary or drop deduplication | Row counts, expected records, rejected records and invariant across batches. Large-scale correctness needs additional evidence. |
| DevOps / SRE | Alter retry bound or error-to-exit-code mapping | Controlled fake failures, exact attempt count and process status; no real outage required. |
| ML engineering | Drop zero-valued feature, change preprocessing threshold | Fixed synthetic input and independently expected features; separate model quality evaluation. |
| MLOps | Alter schema-validation or promotion condition | Reject incompatible artifact metadata before activation; real registry/deployment contract tested later. |
| Generative AI | Change deterministic token-budget rule or output-schema rejection | Exact policy results with fake usage metadata; not semantic correctness of arbitrary LLM output. |
| Agentic AI | Remove tool allowlist check or change step limit | Disallowed action has no external invocation, bounded execution; use local fake tools and independent security review. |
| AI infrastructure | Change batching size validation or rate-limit comparison | Boundary checks and exact accepted counts, then separate load tests and operational evidence. |

Mutation testing is particularly useful for deterministic orchestration and validation around ML/AI models, not as a replacement for statistical model evaluation, adversarial assessment, hallucination analysis or production observability. Do not infer model quality from Python test metrics. M20.07 owns deterministic concurrency testing; M20.09–11 own fuzzing, property-based testing and contracts; M20.12 owns full CI failure triage. This lesson establishes the mutation-analysis evidence that those modules reuse.

## 13. Independent exercises — attempt before requesting solutions

All exercises use the workshop baseline and reviewed dependencies from Section 6, unless stated otherwise. Work in a new scratch copy for each; use no external resources or confidential information. Keep changes small, use at most 20 synthetic records and a bounded campaign, restore source between mutants, save evidence, and run `python -m pytest --collect-only -q`, `python -m pytest -q`, and coverage when relevant. The expected outputs here are requirements, not complete implementations. Do not consult AI for solutions before attempting.

### Exercise 1 — Threshold classification (intermediate)

**Objective:** identify a reached-but-unchecked boundary and design a test that kills a comparison mutant. **Prerequisites:** Sections 2–6, M09. Implement `classify(score: int) -> str` for a toy routing policy. Accept built-in integers in [0,100]; other types raise TypeError, out-of-range raises ValueError. Return `"review"` below 70 and `"accept"` at or above 70. No network, file effects or real decisions. Suggested scratch files: `mutation_lab/classify.py`, `tests/test_classify.py`.

- Write the requirement/partition table first, with 0, 69, 70, 71, 100, -1, 101 and True. Calculate expected labels independently.
- Construct a valid initial suite that reaches the decision's two branches but omits the threshold. Measure coverage and show `>= 70` → `> 70` survives. Restore the source.
- Strengthen it with the missing meaningful boundary and rejection cases. Re-run original and mutant. Use one additional arithmetic/constant mutant of your choice.
- **Hints:** start with one value clearly below and one clearly above; distinguish type checks from range checks; ask which value makes the two comparisons disagree.
- **Acceptance:** exact label at 70, invalid inputs rejected, original passes, selected defect red for intended reason, all changes restored and counts explained. Record any missing behavior and propose one improvement without solving it through a private implementation assertion.

### Exercise 2 — Batch validation before deduplication (advanced)

**Objective:** distinguish control flow from effects and review equivalent mutants. **Prerequisites:** M06, M09 and guided credit-total lab. Extend the contract in a separate scratch module to return an immutable result `(total, unique_count)` while preserving first-valid-occurrence policy and rejecting invalid amounts even on duplicate IDs. Inputs have the same trusted ID and pair-shape preconditions. Empty input returns `(0, 0)`; `[('x', 3), ('x', 3), ('y', 2)]` returns `(5, 2)`; invalid duplicate raises ValueError without mutating input.

- Design a baseline suite with independently computed results; include empty, zero, duplicate with different valid amount, invalid duplicate, wrong type and input immutability.
- Seed one mutant that counts duplicate IDs, one that reorders validation below the duplicate guard, and a plausible equivalent comparison on the integer domain. For each, predict the outcome and reproduce it. Document whether a generated candidate is one change or a compound variant.
- **Hints:** check the entire result, not just the total; test invalid data that would otherwise be skipped; a mathematical equivalence proof is stronger than repeated random sampling.
- **Acceptance:** demonstrate attributable kills for duplicate-count and validation-order defects; justify equivalence or record uncertainty; restore correct source and report raw versus reviewed outcomes. Explain why duplicate suppression alone does not prove distributed idempotency.

### Exercise 3 — Mutation report audit (advanced, no AI)

**Objective:** defend metrics and release evidence. **Prerequisites:** Sections 4–5, 7–11. Scenario: a team reports 92% mutation score after excluding a critical validation module and replacing an exact oracle with a type check. Its run contains 40 candidates: 24 confirmed kills, 6 viable survivors, 3 reviewed equivalents, 1 invalid, 2 timeouts, 2 no tests, and 2 unchecked. These numbers are illustrative, not actual tool output.

- Reconcile the population and calculate the strict rate, determinate fraction and conservative population rate. Define the denominator and show the arithmetic. Calculate a second score with timeout counted as detection; specify what else is included.
- Describe how you would review the exclusion, changed assertion, test selection and unresolved outcomes. Design an independent holdout scenario that detects an important validation fault. Implement a small synthetic function and test illustrating your chosen negative control.
- **Hints:** raw counts must sum to 40; exclusion and test weakness cannot be repaired by arithmetic; review a source diff and a test diff separately.
- **Acceptance:** every category accounted for without double counting; no unsupported comparison to 92%; one demonstrated negative control with restoration; a defensible accept/remediate/block decision and residual risk note.

### Exercise 4 — Automated campaign and reproducibility (advanced)

**Objective:** apply mutmut to your own small Exercise 1 or 2 implementation rather than only copying the guided result. **Prerequisites:** supported 3.7.0 environment, clean baseline and Sections 7–10. Use the same documented configuration keys, adjusted only for the new scratch package. Record the version and test inventory, keep all variants confined to the chosen source, use a small budget and reviewed worker settings.

- Run the automated campaign; inspect one genuine surviving or unresolved variant if any exist, otherwise inspect a killed variant and explain why it was detected. Do not deliberately weaken a good suite merely to obtain survivors.
- Reproduce the selected diff manually with unchanged tests. If a requirement gap exists, write an independent regression, rerun the original and mutant, restore and repeat using a fresh mutation workspace.
- Record raw statuses and the declared metric (or N/A if no eligible outcomes), limitations and configuration differences. Verify the installed tool's own classifications and any aggregate before using them.
- **Acceptance:** actual run evidence with attributable results, stable scope, clear score policy, no live dependencies, final green baseline and independently defended tests. Mark BLOCKED if installation, platform or tool interpretation cannot be verified; manual exercise evidence does not substitute for actual automated evidence.

## 14. Mini-project transfer — Regression, property and failure test suite

The later Module 20 project `Projects/01-regression-property-and-failure-test-suite.md` will combine regression, property, failure and other advanced checks. Prepare a mutation-analysis dossier for a small validated rule or stage-level project component, such as the rule-based risk review engine or reusable Python validation library. Do not start the full module project yet; subsequent lessons provide its remaining prerequisites.

Choose three meaningful first-order mutants: one boundary, one validation and one effect/aggregation. Map each to a requirement and an independently computed expected result. Record original and mutant behavior and a clean restoration. If automated analysis is available, record the tool's candidate set separately. Submit a compact test plan, mutant ledger, reviewed equivalence reasoning, precise scores, residual risk and a recommendation on where better tests are needed. This evidence can feed the final module project's requirement-mapped suite and later M20.12 gate. No completed project or production readiness is implied by this local dossier.

## 15. Knowledge assessment

Answer without looking at the explanations first. Use a small original example or counterexample for each wherever possible.

1. Why can 100% line and branch coverage coexist with surviving mutants?
2. What distinguishes a mutation operator from a mutant and a mutation site?
3. Trace reach, infect, propagate and reveal for an off-by-one boundary defect.
4. Why must the same test pass on the original before its mutant failure counts as a behavioral kill?
5. What is the difference between an equivalent mutant and one that simply survived the available tests?
6. Can `x > -1` be equivalent to `x >= 0`? State the domain and an example outside it.
7. When is an exception on a mutant a valid kill, and when does it indicate an invalid or unresolved candidate?
8. Why does a timeout require additional evidence? What is the difference between counting timeout as detection and proving a behavioral oracle caught a defect?
9. Compute a strict rate with 17 kills, 5 viable survivors, 2 reviewed equivalents and 3 unresolved timeout cases. State what is excluded and why.
10. What is the pooled rate if one package has 4/5 and another 21/30 determinate kills? Why should you not simply average percentages?
11. Explain why a type checker detecting a mutant does not prove tests would detect it.
12. How can test selection and cached results cause a misleading report? How would you independently verify the imported source?
13. Explain the difference between mutation testing and injecting a fake timeout into an HTTP adapter.
14. Why might adding tests of private implementation details to kill an equivalent variant damage maintainability?
15. Design a cost-aware plan for 1,000 mutants in a suite that takes 30 seconds; identify what is measured versus estimated and which risks require full analysis.
16. Explain the appropriate response if an AI-generated test replaces a precise expected value with a broad truthiness assertion while improving apparent coverage.

No answer key or completed solutions are supplied for these independent assessments. Revisit the relevant section after your first written attempt, then use a fresh variation to check genuine understanding.

## 16. Evidence, mastery and progression

Use the approved completion evidence and test-plan templates when available. The following is a working lesson record, not a replacement for stage governance:

```text
Lesson: 20.02 — mutation testing
Date / learner / review status:
Python / pytest / coverage / mutmut versions and platform:
Source revision or digest; test revision or digest:
Config; selected paths/tests; mutation operators and budget:
Baseline command / collected tests / pass-fail counts / exit:
Coverage counts and source scope:
Mutant ID / one diff / requirement / predicted behavior:
Raw status / observed failing test or passing count / actual diagnostic:
Reviewed disposition / evidence / equivalence assumptions:
Restored baseline result / source digest:
Generated population / each status count / exclusions and reason:
Score convention / numerator / denominator / result or N/A:
Unresolved outcomes / residual risk / remediation:
Independent exercise and holdout evidence:
AI use and independently verified changes:
```

Mastery checklist:

- [ ] I can explain the difference between coverage, mutation testing, regression testing and fault injection using my own example.
- [ ] I can derive the expected result for the credit rules and identify a boundary and duplicate-effect gap without AI.
- [ ] I have executed the baseline and all selected manual variants, saved actual observations and restored green tests after each.
- [ ] I can justify an equivalent mutant and distinguish syntax failure, timeout, no-test, runner error and attributable kill.
- [ ] I can calculate scores with explicit denominators, identify misleading exclusions and account for every candidate.
- [ ] I can configure and run the pinned mutmut exercise, or clearly report an outstanding tool blocker without claiming mastery of that tool.
- [ ] I completed the independent exercises and can modify the contract, write meaningful tests and defend the negative control without AI.
- [ ] I recorded the environment, result evidence, limitations and cleanup; no real credentials or unsafe targets were used.

For independent defense, a reviewer should choose an unseen boundary change, one altered assertion, and one ambiguous surviving variant. The learner must predict the effects, design an oracle, run the unmodified implementation and altered copy, classify outcomes and restore green. If any critical check is missing or incorrect, mark NEEDS REWORK or BLOCKED and repeat the relevant exercise. Do not declare lesson mastery from reading this file or observing a score. The formal module completion gate remains separate.

## 17. Summary and next topic

Coverage tells you what executed. Mutation analysis asks whether selected implementation defects are noticed by tests. Both can provide useful complementary evidence for engineering workflows, but neither guarantees universal correctness or security. A meaningful mutation campaign has a verified baseline, controlled scope, independently determined expected behavior, individually attributable outcomes, careful treatment of equivalents and unresolved cases, and a restored correct implementation. Use findings to improve tests, not to optimize a percentage at the expense of real assurance.

Next scheduled lesson: `03-pytest-plugins-hooks-and-conftest-architecture.md` under `SC02-Pytest-Architecture-Snapshots-and-Isolation/`. It develops the test-suite organization needed to make advanced verification maintainable. Proceed only after addressing the applicable prerequisite and mastery gaps.
