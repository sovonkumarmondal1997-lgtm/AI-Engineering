# 04 — Boundary, Invalid-Input and Regression Tests

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C05-Software Quality, Security and Production Engineering  
**Module:** 09-Testing-and-Systematic-Debugging  
**Subcategory:** SC01-Test-Levels-Pytest-and-Test-Design  
**Lesson:** 04/10 numbered lessons; scheduled position 04/16 (module), 04/69 (supplied category schedule)  
**Baseline:** CPython 3.13; pytest 9.0.2  
**Suggested study time:** 3–4 hours, including independent work and review.

## 1. Purpose and learning outcomes

In [File 01](01-test-levels-unit-integration-and-end-to-end.md), you chose test levels. In [File 02](02-pytest-assertions-fixtures-and-parametrization.md), you learned to execute multiple cases with pytest. In [File 03](03-arrange-act-assert-and-test-design.md), you derived meaningful checks from requirements using Arrange–Act–Assert (AAA). Now you will learn **which inputs to choose** and how to keep evidence of previously established behavior after changing software.

A warehouse report must count a record with quantity zero. A developer tests quantities 5, 10 and 20, and everything passes. The first real batch contains a zero and the program rejects it. The test framework did its job; the selected data did not expose the faulty assumption. In data and AI systems, silently dropping valid zeros may alter aggregate statistics, features, and downstream predictions. Rejecting genuine invalid data is equally important: a negative quantity or a Boolean must not become a valid count merely because Python can manipulate it numerically.

After this lesson you should be able to:

1. Translate a behavioral contract into normal, boundary, empty, missing, invalid and failure cases with independent expected results.
2. Divide an input domain into useful equivalence partitions and choose representatives without claiming exhaustive correctness.
3. Derive boundary values for inclusive and exclusive ranges, lengths and collection sizes; distinguish numerical limits from textual representations.
4. Check type, format, structure, range and cross-field constraints separately, including Python truthiness and Boolean/integer pitfalls.
5. Verify an invalid operation rejects correctly and does not change caller-owned state or produce forbidden partial results.
6. Reproduce a known defect, record the intended failing test, correct the cause without weakening the test, confirm the fix and rerun related regression tests.
7. Select a proportionate test level, explain residual risk, and independently design and defend a test plan.

**Scope:** Example-based boundary and negative testing and introductory regression reasoning. Detailed exception-message/custom-exception contracts belong to 09.08; debugger and minimal reproduction to 09.05–06; mocks and temporary-resource fixtures to 09.07/09; CI and the complete regression-first engineering workflow to 09.10. M17 owns security controls; M18 owns durable writes and recovery; M20 owns property-based testing, formal mutation testing, coverage and advanced suite architecture. This is a local Python lesson, not an enterprise security or production-readiness assessment.

## 2. Prerequisites and readiness diagnostic

| Required knowledge | Revise | Why needed |
|---|---|---|
| Requirements, preconditions, postconditions, invariants, edge cases | M01 | Establish the expected behavior before code. |
| Types, dictionaries, lists, truthiness, equality, `None`, strings | M02 | Separate absence, type mismatch, value and representation. |
| Comparisons, chained conditions, short-circuiting, loops | M03 | Reason about branch boundaries. |
| Function contracts, pure functions and side effects | M04 | Choose observations and preserve state. |
| Collection processing and aggregation | M05 | Design batch cases and calculate expected totals. |
| Explicit validation and exceptions | M06 | Verify expected rejection; avoid assert for runtime validation. |
| Structured data, CLI, module imports and environment setup | M07–08 | Distinguish parser, domain and external-interface failures. |
| Test levels, pytest and AAA | 09.01–03 | Implement the plan as isolated meaningful checks. |

**No-AI entry diagnostic:** Write the expected result for the predicate `0 <= x <= 100` when x is -1, 0, 1, 99, 100 and 101. Explain why `isinstance(True, int)` is true but a business contract can still exclude booleans. Explain why a missing dictionary key and a present key with value `None` are different. Write one pytest test that compares an exact value and one that checks a documented `ValueError`. If you cannot explain these, revisit M02, M03, M06 and 09.02 before continuing. Do not count reading prior files as mastery.

**Learning sequence:** contract → partitions → edges and combinations → hand-computed oracle → automated cases → controlled red/green evidence → independent implementation → assessment. Predict first, execute second, record actual observations third.

## 3. The language of test-data selection

| Term | Meaning in this lesson | Example |
|---|---|---|
| Input domain | Values or structures that may reach an interface | A dictionary, list, number or malformed object |
| Valid input | Input meeting the documented contract | Integer quantity 0 if the range includes it |
| Normal case | Representative ordinary valid input | Quantity 25 |
| Boundary | Location where a specified behavior changes | Transition between 100 (accepted) and 101 (rejected) |
| Edge case | Unusual but relevant condition, not necessarily numeric | Empty list, duplicate record, all-zero batch |
| Equivalence partition | Group selected because its members should follow the same specified class of behavior | Quantities above the upper limit |
| Negative test | Checks deliberate rejection or specified failure behavior | Wrong type raises `ValueError` |
| Test oracle | Independent rule or known result used to judge observations | Total of 0, 7, 12 is 19 |
| Defect | Flaw in implementation or other work product | `quantity > 0` when zero is allowed |
| Failure | Observed mismatch with the expected behavior | Rejecting quantity 0 |
| Confirmation test | Recheck that the particular corrected fault no longer produces its failure | Re-execute the zero-quantity reproducer |
| Regression testing | Recheck established behavior after changes, including unaffected behavior at risk | Rerun prior normal, boundary and integration cases |

Positive and negative refer to the scenario, not the test runner's outcome. A negative test passes when the application rejects invalid data as required. A boundary test may be positive or negative. A regression test may be a unit, integration or end-to-end test. These are different dimensions: input choice, intent and scope.

### 3.1 Requirements before implementation

Consider two different business policies:

- Policy A: a quantity must be between 0 and 100 inclusive.
- Policy B: a quantity must be greater than 0 and no greater than 100.

They differ on exactly one integer in the accepted range. A zero test has different expected outcomes under the two policies. You cannot infer the policy from whichever condition is already in the program. Obtain a requirement, then test it. If the requirement is ambiguous, document the question instead of inventing an expected value. In a real project, the product/domain owner resolves that ambiguity.

A test plan should contain a case ID, requirement ID, scope, controlled setup, exact input, expected value or error, expected state effects and priority. Keep the expected result independent of the implementation being tested. Record the actual outcome only after execution.

## 4. Equivalence partitioning and boundary-value analysis

### 4.1 Start with behavior groups

For the integer-only policy A, restrict the numeric reasoning to ordinary Python integers, excluding booleans. Split that domain into three nonoverlapping groups:

| Partition | Condition | Representative | Expected behavior |
|---|---|---:|---|
| P1 | x < 0 | -5 | Reject |
| P2 | 0 ≤ x ≤ 100 | 50 | Accept and preserve the integer |
| P3 | x > 100 | 120 | Reject |

Each representative is a starting point, not proof that all members behave correctly. For example, `if x == 37: raise ValueError(...)` would escape a test of 50. Selection should be refined by business significance, known failure modes and combinations. The type-domain partitions (such as Boolean, float, text and missing) are additional to this numeric partitioning; do not compare arbitrary objects with integer bounds before validating type.

### 4.2 Derive the six useful points

For an inclusive integer interval [L, U], a useful introductory selection is L−1, L, L+1, U−1, U, U+1, deduplicated when bounds are close. Add a representative interior point if it adds information. This is a practical six-point heuristic around the **valid interval's endpoints**, not a claim that it implements every formal boundary-coverage criterion. Formal variants may also treat adjacent invalid-partition endpoints as boundaries. For continuous or floating-point inputs, choose steps from the actual contract or representable values; blindly adding one can miss the relevant neighbor.

For [0, 100], hand-compute:

```text
          rejected                accepted                 rejected
... -2  -1   |   0   1  ...  50  ...  99  100   |  101  102 ...
              ^ lower accepted                 ^ first rejected above
```

| Input | Oracle | Defect it can expose |
|---:|---|---|
| -1 | Reject | Lower-bound validation omitted or shifted downward |
| 0 | Accept 0 | Strict `> 0` or truthiness-based rejection |
| 1 | Accept 1 | Lower check accidentally excludes more than zero |
| 50 | Accept 50 | Ordinary transformation error |
| 99 | Accept 99 | Incorrect upper-bound calculation |
| 100 | Accept 100 | Strict `< 100` |
| 101 | Reject | Upper check omitted or shifted upward |

There are 101 accepted ordinary integer values, because 100 − 0 + 1 = 101. The five selected accepted numeric examples represent 5 of those 101 values (about 4.95% of the valid discrete values); this is **not** code coverage, requirement coverage, or a measure of defect absence. Exhaustive testing of this one tiny finite valid numeric domain is feasible, but types, invalid values, combinations and context still expand the overall input space. Choose what matters and report what is untested.

### 4.3 Inclusive and exclusive endpoints

| Contract | First accepted integer | Last accepted integer | Boundary probes |
|---|---:|---:|---|
| 0 ≤ x ≤ 100 | 0 | 100 | -1, 0, 1, 99, 100, 101 |
| 0 < x ≤ 100 | 1 | 100 | 0, 1, 2, 99, 100, 101 |
| 0 ≤ x < 100 | 0 | 99 | -1, 0, 1, 98, 99, 100 |
| 0 < x < 100 | 1 | 99 | 0, 1, 2, 98, 99, 100 |

Do not reuse expected results across changed policies without reviewing requirements. For a one-element interval [5,5], the unique nearby values are 4, 5, 6. If L > U and no value can satisfy the specification, clarify the contradictory contract. An unbounded upper range has no finite maximum to test; choose a representative large value and any actual operational constraints separately.

### 4.4 Boundaries also occur in lengths and counts

For strings of length 1–3 after trimming, choose lengths 0, 1, 2, 3 and 4. For a list whose size may be zero, use empty, singleton and multiple elements. If an API accepts at most 20 records, test 19, 20 and 21. The guided batch in this lesson **does not implement a maximum row count**: its exercise limit of ten rows is a safety rule for your lab, not a function-level contract. Do not create a test expecting eleven records to fail unless the requirement changes.

For a real-valued rule such as `score >= 0.8`, establish whether the contract uses decimal values, fixed precision or binary floats. If inputs are exactly hundredths, use 0.79, 0.80, 0.81; if arbitrary binary floats are accepted, adjacent representable floats may be more appropriate. Missing values and non-finite values need explicit policy. Approximate equality should not accidentally turn a strict classification threshold into a tolerance band. Numerical details and performance-oriented measurement belong to the earlier numeric lessons and later ML/performance modules.

## 5. Invalid, empty, missing, malformed and combined cases

### 5.1 Validate in layers

A record-oriented transformation often follows this conceptual sequence:

```text
caller input
    |
    v
container shape? -- no --> reject (documented error)
    |
    v
required field/type? -- no --> reject
    |
    v
representation/format? -- no --> reject
    |
    v
semantic range/relationship? -- no --> reject
    |
    v
transform --> check result and state contract
```

The diagram describes a possible design, not a universal order of validation. If two problems occur in one input and no error precedence is specified, check rejection and preservation, not an arbitrary first diagnostic. Separate single-fault cases identify missing checks more precisely.

### 5.2 Absence is not zero

In Python, `None`, `False`, numeric zero, empty text and empty containers are false in Boolean contexts. The nonempty text `"0"` is true. Therefore `if not value:` does not mean `if value is None:`. It collapses distinct states. A dictionary's `get("quantity")` returns `None` both for a missing key and for a key explicitly set to `None`, unless another default is chosen. If the interface distinguishes them, test membership or use a sentinel, then inspect the value. If the contract rejects both identically, it is acceptable for the implementation to use the same validation path, but tests should exercise both input forms.

| Input | Python observation | Possible business meaning |
|---|---|---|
| `{}` | key absent | incomplete record |
| `{"quantity": None}` | key present, null value | explicitly missing measurement |
| `{"quantity": 0}` | integer, false in Boolean context | measured zero; valid here |
| `{"quantity": False}` | bool, false; `False == 0` | not a measurement; rejected here |
| `{"quantity": "0"}` | nonempty str, true | string representation; only valid in text-based API |
| `{"quantity": ""}` | empty str, false | malformed for either example contract |

Boolean is a subclass of `int`. `isinstance(True, int)` is true and `True == 1`. If the requirement is exactly the built-in integer type, `type(value) is int` expresses that policy (it also rejects custom integer subclasses). If subclasses are intended, use a different explicit policy; do not casually change public compatibility. The guided typed quantity contract chooses exact `int` for clarity. Verify output type too: dictionary equality alone cannot distinguish `{"amount": False}` from `{"amount": 0}`.

### 5.3 Format versus range

For the text normalizer from previous lessons, `"101"` has valid digit representation but an invalid numerical value. `"0000"` represents zero mathematically but violates the allowed trimmed length. `"-1"` violates the unsigned digit format before numerical range checking. Unicode decimal digits such as `"１２"` may pass `isdecimal()` but are not ASCII; the contract explicitly excludes them. A permissive conversion such as `int(raw)` alone does not enforce these rules. `" 007 "` is accepted because trimming is specified and leading zeros are permitted.

Malformed input is not always a parser crash. A syntactically valid JSON object with the wrong fields is structurally or semantically invalid. An invalid JSON document should be rejected at the parser boundary; the domain function should not be tested as if it parses JSON when it receives dictionaries. Use the corresponding parser/CLI integration tests from M07 and 09.01 for that layer. This lab tests the already-parsed objects and string fields.

### 5.4 Unexpected combinations and failure scenarios

Individual values may be valid while their combination is not. For example, a reservation range might require `start <= end`; each timestamp can be legal yet the pair is invalid. Build a small decision table:

| start valid? | end valid? | start ≤ end? | Outcome |
|---|---|---|---|
| yes | yes | yes | accept |
| yes | yes | no | reject relationship |
| no | yes | not evaluated | reject start |
| yes | no | not evaluated | reject end |
| no | no | not evaluated | reject; precedence only if specified |

In a batch, the requirement may say reject the entire batch if any record is invalid. Test invalid first, middle and last; a program might validate only the first row or return a partial summary after a later failure. Also test duplicate valid records if the contract counts them individually. An empty input list may be a valid zero-count summary, not an error. Never invent deduplication or skip-invalid policies.

A valid input may still fail because disk, database, network, memory or another dependency is unavailable. Do not conflate infrastructure errors with invalid data. Example: a correct CSV row cannot be stored because a database is unavailable. At the integration boundary, check the documented failure behavior, cleanup and state; do not accept any exception as correct. The guided in-memory code has no I/O dependencies, so real disk/network failure injection would be inappropriate. Later lessons teach controlled simulation and recovery. Never exhaust actual system resources to test a limit.

## 6. Regression testing as an engineering habit

Regression testing protects agreed behavior against unintended change. It is not limited to historical bug tests. A test for a normal value written before the first release can become a regression test when rerun after a change. A new defect-specific test captures a particular known failing scenario; retain it because the same defect or related logic may return later.

Distinguish three activities:

| Activity | Question | Evidence |
|---|---|---|
| Reproduction | Can the observed failure occur on the old implementation? | Small synthetic input, intended result, actual wrong result or exception |
| Confirmation | Did the proposed fix remove that particular failure? | Same unchanged test passes on corrected implementation |
| Regression testing | Did other previously expected behavior remain intact? | Related and full suites run, with collection and results reviewed |

A red-to-green transition is not automatically meaningful. A missing import, wrong interpreter, syntax error or wrong test fixture can create a red run unrelated to the defect. Deleting the failing assertion, changing the expected value to match a bug, catching every exception, skipping the test or running only passing cases hides evidence. If a requirement genuinely changes, record who authorized it and update the oracle for that reason, separately from a bug fix.

```text
Requirement + reproduced failure
   -> preserve independent oracle
   -> run focused test against faulty code (RED for intended reason)
   -> identify violated condition
   -> focused code correction (test unchanged)
   -> rerun focused test (GREEN)
   -> rerun related and full tests
   -> review difference and record residual risk
```

Example: changing `0 < quantity <= 100` to `0 <= quantity <= 100` may fix a zero rejection. But a broad change to `quantity <= 100` would also allow -1. The historical reproducer alone would pass the bad correction; a lower-neighbor regression test would catch it. This is why established behavior matters as much as the original incident. File 10 expands this into a complete bug-fixing and CI workflow.

## 7. Guided lab design — two interfaces and one batch contract

**Exercise G1 (beginner–intermediate):** build a requirement-based suite for text normalization, batch summary and a typed quantity transform. Retain the File 03 `normalize` and `summarize` implementations exactly. The new quantity transform previews the later module project; it is deliberately separate so we do not change the established text interface.

### 7.1 Functional requirements and independent oracles

| ID | Contract |
|---|---|
| A01 | `normalize(record)` accepts a dictionary with `amount` as text, strips surrounding whitespace, accepts 1–3 ASCII digits representing 0–100 inclusive, ignores extra keys, returns a new dictionary with exactly `amount` as a built-in integer. Unsupported input raises `ValueError`. Input unchanged. |
| A02 | `summarize(records)` accepts a list of A01 records. Counts every record, including zero and duplicates, sums amounts. Empty returns `{"count": 0, "total": 0}`. Non-list or any invalid record raises `ValueError`; no returned partial result or external side effects, input unchanged. |
| Q01 | `transform_quantity(record)` accepts a dictionary containing a built-in `int` quantity in [0,100]. Booleans, other types and integer subclasses are excluded; extra keys ignored. Returns fresh `{"quantity": quantity}`; invalid input raises `ValueError`. Input unchanged. |
| Q02 | `transform_batch(records)` accepts a list of Q01 records, returns a new list of fresh normalized dictionaries preserving order and duplicates, including zero. Empty returns a fresh empty list. Reject non-list or any invalid row with `ValueError`. No partial output returned or external writes; inputs unchanged. |

The contracts concern ordinary synthetic built-in containers/values. No promise is made about objects with hostile overridden methods, concurrent mutation, memory exhaustion, transaction durability, real-world data authorization or resource quotas. A01 preserves the prior lesson's dictionary acceptance using `isinstance`; Q01 applies exact type only to quantity, not the dictionary. Error category is part of the contract; exact wording is not. The input list is caller-owned; the functions must not mutate it, even when an invalid item follows a valid one.

### 7.2 Traceability matrix and data selection

Before opening the implementation, derive these results on paper. The baseline case IDs used below correspond to these rows.

| Case family | Inputs | Independent oracle | Scope |
|---|---|---|---|
| A01 text valid | `0`, `1`, `50`, `99`, `100`, ` 007 `, `000` (strings) | 0, 1, 50, 99, 100, 7, 0; exact int; extra metadata untouched | Unit |
| A01 invalid | -1 as text, 101 as text, empty, whitespace, 4 digits, non-digit, decimal point, Unicode digits, missing, null, bool, int, list | ValueError; original unchanged | Unit |
| A02 batch valid | empty; one zero; `[0,7,12]`; `[7,7]` | `{count:0,total:0}`, `{count:1,total:0}`, `{count:3,total:19}`, `{count:2,total:14}` | Component composition |
| A02 batch invalid | bad first, middle, last; tuple | ValueError; no input change | Component composition |
| Q01 valid | 0, 1, 50, 99, 100 | same integer, exact type, new dict | Unit |
| Q01 invalid | -1, 101, missing, null, True, False, empty text, numeric text, float, list, int subclass | ValueError; input unchanged | Unit |
| Q02 valid | empty; `[0]`; `[100,0,1,0]` | exact list of new normalized mappings, order and duplicates preserved | Component composition |
| Q02 invalid | bad first, middle, last; tuple | ValueError; input unchanged | Component composition |
| R01 | `[quantity 2, quantity 0, quantity 100]` | all three records preserved in that order | Component composition; defect-specific regression |

Test level classification depends on the declared boundary (09.01); in-memory composition can also be called a sociable unit test. None of these tests exercises a process, file parser or deployed service. Later module projects add external interfaces. Use tests at the lowest level that exposes the risk, then a few integrated checks for wiring.

### 7.3 Non-functional constraints and environment

Use CPython 3.13 and pytest 9.0.2 in an approved isolated environment. A terminal and editor suffice; no paid services, credentials, database, API or GPU. Keep each synthetic case to at most ten records and strings at most 32 characters. All outputs are tiny. Do not paste real customer data or execute unreviewed AI-generated commands. Do not overwrite earlier labs or edit curriculum source files during experiments. The files below are temporary learner practice artifacts, **not additional files in the curriculum tree**.

Create a fresh private directory `boundary-regression-lab` (if already exists, choose a different name). Linux/macOS with Python 3.13 installed:

```bash
mkdir boundary-regression-lab
cd boundary-regression-lab
python3.13 -m venv .venv
source .venv/bin/activate
```

Windows PowerShell with Python launcher:

```powershell
mkdir boundary-regression-lab
cd boundary-regression-lab
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If activation is restricted, use `.\.venv\Scripts\python.exe` directly instead of modifying security policy. All subsequent `python` commands mean your lab interpreter. Install the reviewed pytest pin only if needed and from an approved package index: `python -m pip install pytest==9.0.2`. Review provenance and transitive dependencies per M08; a pin is not a security guarantee. For reproducible team work, use the approved lock workflow and review upgrades. Verify:

```text
python --version
python -m pip --version
python -m pytest --version
python -m pip check
python -c "import sys; print(sys.executable); print(sys.flags.optimize)"
```

Expect CPython 3.13.x, pytest 9.0.2, a healthy dependency check and optimization flag 0. Stop and record environment problems. Avoid unrelated plugins; the commands use `--disable-plugin-autoload` on pytest 9.0.2 to disable automatic entry-point plugin loading; explicit plugin loading is not prevented. Clear inherited `PYTEST_ADDOPTS`, `PYTEST_PLUGINS`, `PYTHONOPTIMIZE` and unexpected `PYTHONPATH` using an authorized fresh shell/environment (do not dump environment secrets). Run from the lab root. Do not run the test suite as administrator.

```text
boundary-regression-lab/
├── .venv/
├── pyproject.toml
├── amount_normalizer.py
├── batch_summary.py
├── quantity_transform.py
└── tests/
    ├── test_amount_boundaries.py
    ├── test_summary_failures.py
    ├── test_quantity_boundaries.py
    └── test_quantity_regression.py
```

## 8. Guided implementation and automated tests

Create the files below. Before copying the tests, predict the outcomes and explain why each group exists. The configuration restricts default collection to `tests/`; explicit paths still work.

<!-- lab-file: pyproject.toml -->
```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
```

### 8.1 Reuse the established normalizer and summary

<!-- lab-file: amount_normalizer.py -->
```python
def normalize(record):
    if not isinstance(record, dict):
        raise ValueError("record must be a dictionary")
    raw = record.get("amount")
    if not isinstance(raw, str):
        raise ValueError("amount must be text")
    text = raw.strip()
    if not (1 <= len(text) <= 3 and text.isascii() and text.isdecimal()):
        raise ValueError("amount must contain 1 to 3 ASCII digits")
    amount = int(text)
    if not 0 <= amount <= 100:
        raise ValueError("amount outside allowed range")
    return {"amount": amount}
```

<!-- lab-file: batch_summary.py -->
```python
from amount_normalizer import normalize


def summarize(records):
    if not isinstance(records, list):
        raise ValueError("records must be a list")
    count = 0
    total = 0
    for record in records:
        amount = normalize(record)["amount"]
        count += 1
        total += amount
    return {"count": count, "total": total}
```

Dry run `normalize({"amount": " 007 ", "label": "demo"})`: the field is text; after stripping it is `"007"` (length three); each digit is ASCII and decimal; integer conversion yields 7; range passes; a fresh mapping is returned without the label. For `"101"`, conversion succeeds and the range check fails. For `"0000"`, the representation check fails before conversion. For missing or `None`, the type guard rejects. The independent oracles remain 7 or ValueError, not a reimplementation of those exact branches.

### 8.2 New typed quantity interface (correct reference)

<!-- lab-file: quantity_transform.py -->
```python
def transform_quantity(record):
    if not isinstance(record, dict):
        raise ValueError("record must be a dictionary")
    quantity = record.get("quantity")
    if type(quantity) is not int:
        raise ValueError("quantity must be an integer")
    if not 0 <= quantity <= 100:
        raise ValueError("quantity outside allowed range")
    return {"quantity": quantity}


def transform_batch(records):
    if not isinstance(records, list):
        raise ValueError("records must be a list")
    return [transform_quantity(record) for record in records]
```

The type guard precedes numeric comparison, so `None` or text cannot cause a mismatched comparison to escape. A list comprehension builds the new list; if the second record raises, the function never returns a partially constructed result. It does not undo arbitrary external effects, but there are none in these functions. The original records remain caller-owned. This is not transaction atomicity or crash-safe durability.

### 8.3 Text normalization: valid and invalid partitions

<!-- lab-file: tests/test_amount_boundaries.py -->
```python
from copy import deepcopy

import pytest

from amount_normalizer import normalize


@pytest.mark.parametrize(
    "raw, expected",
    [
        ("0", 0), ("1", 1), ("50", 50), ("99", 99),
        ("100", 100), (" 007 ", 7), ("000", 0),
    ],
    ids=["min", "min-plus-one", "normal", "max-minus-one",
         "max", "padded", "leading-zeros"],
)
def test_valid_amount(raw, expected):
    record = {"amount": raw, "label": "synthetic"}
    before = deepcopy(record)

    actual = normalize(record)

    assert actual == {"amount": expected}
    assert type(actual["amount"]) is int
    assert actual is not record
    assert record == before


@pytest.mark.parametrize(
    "raw",
    ["-1", "101", "", "  ", "0000", "1a", "1.0", "１２", None, True, 0],
    ids=["negative-text", "above-max", "empty", "blank", "too-long",
         "non-digit", "decimal-point", "unicode", "null", "bool", "int"],
)
def test_invalid_amount_is_rejected(raw):
    record = {"amount": raw}
    before = deepcopy(record)

    with pytest.raises(ValueError):
        normalize(record)

    assert record == before


def test_missing_amount_is_rejected():
    record = {"label": "synthetic"}
    before = deepcopy(record)
    with pytest.raises(ValueError):
        normalize(record)
    assert record == before


def test_wrong_record_shape_is_rejected():
    record = ["0"]
    with pytest.raises(ValueError):
        normalize(record)
    assert record == ["0"]
```

There are seven valid and thirteen rejection cases. `pytest.mark.parametrize` collects each row separately; IDs make failures interpretable. `deepcopy` creates snapshots of the small built-in input data. A shallow copy of a list of dictionaries could miss nested mutation because both lists refer to the same dictionaries. Deep copying is not a universal snapshot method for arbitrary objects or external state. Equality checks here verify values, not complete object graph identity. Fresh output is checked separately. Negative tests put only the call expected to fail inside `pytest.raises`; an unexpected exception type or missing exception fails the test. The test permits `ValueError` subclasses; exact-class/message requirements are introduced in File 08.

### 8.4 Batch behavior: empty, repeated and mixed records

<!-- lab-file: tests/test_summary_failures.py -->
```python
from copy import deepcopy

import pytest

from batch_summary import summarize


@pytest.mark.parametrize(
    "amounts, expected",
    [([], {"count": 0, "total": 0}),
     (["0"], {"count": 1, "total": 0}),
     (["0", "7", "12"], {"count": 3, "total": 19}),
     (["7", "7"], {"count": 2, "total": 14})],
    ids=["empty", "singleton-zero", "mixed", "duplicates"],
)
def test_summary_valid_batch(amounts, expected):
    records = [{"amount": raw} for raw in amounts]
    before = deepcopy(records)

    actual = summarize(records)

    assert actual == expected
    assert type(actual["count"]) is int
    assert type(actual["total"]) is int
    assert records == before


@pytest.mark.parametrize("bad_index", [0, 1, 2], ids=["first", "middle", "last"])
def test_summary_rejects_invalid_record_at_any_selected_position(bad_index):
    records = [{"amount": "0"}, {"amount": "7"}, {"amount": "12"}]
    records[bad_index] = {"label": "missing amount"}
    before = deepcopy(records)

    with pytest.raises(ValueError):
        summarize(records)

    assert records == before


def test_summary_requires_list():
    records = ({"amount": "1"},)
    before = deepcopy(records)
    with pytest.raises(ValueError):
        summarize(records)
    assert records == before
```

For `[0,7,12]` the count is 3 and total is 19 (computed from the contract, not the production algorithm). Duplicate `7` records count twice and total 14. Empty data produces valid zero statistics. Vary invalid position to expose early return and incomplete-validation defects. Each test creates a new list; parameter data are read without modification. If you need to mutate a parameter container, make a fresh copy first.

### 8.5 Integer quantity boundaries and state preservation

<!-- lab-file: tests/test_quantity_boundaries.py -->
```python
from copy import deepcopy

import pytest

from quantity_transform import transform_batch, transform_quantity


class IntSubclass(int):
    pass


@pytest.mark.parametrize("quantity", [0, 1, 50, 99, 100],
                         ids=["min", "min-plus-one", "normal",
                              "max-minus-one", "max"])
def test_quantity_in_range(quantity):
    record = {"quantity": quantity, "label": "synthetic"}
    before = deepcopy(record)
    actual = transform_quantity(record)
    assert actual == {"quantity": quantity}
    assert type(actual["quantity"]) is int
    assert actual is not record
    assert record == before


@pytest.mark.parametrize(
    "quantity", [-1, 101, None, True, False, "", "0", 0.0, [], IntSubclass(1)],
    ids=["below-min", "above-max", "null", "true", "false", "empty-text",
         "numeric-text", "float", "list", "int-subclass"],
)
def test_invalid_quantity(quantity):
    record = {"quantity": quantity}
    before = deepcopy(record)
    with pytest.raises(ValueError):
        transform_quantity(record)
    assert record == before
    assert type(record["quantity"]) is type(before["quantity"])


def test_missing_quantity():
    record = {"label": "synthetic"}
    with pytest.raises(ValueError):
        transform_quantity(record)
    assert record == {"label": "synthetic"}


def test_wrong_quantity_record_shape():
    record = [0]
    with pytest.raises(ValueError):
        transform_quantity(record)
    assert record == [0]


@pytest.mark.parametrize(
    "records, expected",
    [([], []),
     ([{"quantity": 0}], [{"quantity": 0}]),
     ([{"quantity": 100, "label": "demo"}, {"quantity": 0},
       {"quantity": 1}, {"quantity": 0}],
      [{"quantity": 100}, {"quantity": 0}, {"quantity": 1}, {"quantity": 0}])],
    ids=["empty", "singleton-zero", "order-and-duplicates"],
)
def test_valid_quantity_batch(records, expected):
    inputs = deepcopy(records)
    before = deepcopy(inputs)
    actual = transform_batch(inputs)
    assert actual == expected
    assert actual is not inputs
    assert all(type(item["quantity"]) is int for item in actual)
    assert all(new is not old for new, old in zip(actual, inputs))
    assert inputs == before


@pytest.mark.parametrize("bad_index", [0, 1, 2], ids=["first", "middle", "last"])
def test_quantity_batch_rejects_invalid_row(bad_index):
    records = [{"quantity": 0}, {"quantity": 50}, {"quantity": 100}]
    records[bad_index] = {"quantity": -1}
    before = deepcopy(records)
    with pytest.raises(ValueError):
        transform_batch(records)
    assert records == before


def test_quantity_batch_requires_list():
    records = ({"quantity": 0},)
    with pytest.raises(ValueError):
        transform_batch(records)
    assert records == ({"quantity": 0},)
```

The `IntSubclass` class is only a minimal example of extending a built-in type. You do not need OOP mastery: `IntSubclass(1)` is integer-like but not exactly the built-in int type. If class syntax is unfamiliar, read it as supplied test data; M10 teaches class design. `all(...)` checks the type and object identity conditions for each returned row; the exact list equality above it also guards against a shorter result making the identity loop vacuously pass. For an empty list both `all` conditions are true and the empty list equality and fresh-list checks remain meaningful. Note the type assertion on preserved invalid quantity, which catches some equality-equivalent changes (`False` to `0`); snapshots are bounded evidence, not proof of all possible mutations.

### 8.6 Execute the baseline before adding the historical reproducer

Do not create the regression file yet. From the lab root:

```text
python -m pytest --disable-plugin-autoload --collect-only -q
python -m pytest --disable-plugin-autoload -q tests/test_amount_boundaries.py
python -m pytest --disable-plugin-autoload -q tests/test_summary_failures.py
python -m pytest --disable-plugin-autoload -q tests/test_quantity_boundaries.py
python -m pytest --disable-plugin-autoload -q
```

Expected (not your observed results): 20 text cases, 8 summary cases, 24 quantity cases, total 52 collected and passing. A passing suite is evidence about these requirements and selected inputs in your environment, not comprehensive correctness. Record actual output and exit status. If an unexpected failure occurs, stop and investigate instead of beginning the fault experiment.

## 9. Guided regression experiment — reproduce, confirm, protect

**Exercise G2 (intermediate):** simulate a reported defect in a private local lab. The quantity transform is intended to retain zero but a faulty implementation accidentally excludes it. The report is a **synthetic incident**, not a real production incident. Objective: demonstrate that the same unchanged test catches the faulty behavior and verifies the correction. This exercise uses the same environment and resource limits as G1. No external services or real data. Keep a backup of your correct `quantity_transform.py` in your editor or in a separate disposable copy. Restore it after the experiment.

### 9.1 Seed and reproduce the controlled defect

In `transform_quantity`, replace only `if not 0 <= quantity <= 100:` with:

```python
if not 0 < quantity <= 100:
```

The correct reference has already been provided because this is guided practice. The seeded change is intentionally wrong. Read this report before running: a batch of quantities 2, 0, 100 should produce those same three normalized rows. Instead it raises `ValueError` at the zero row. Why? The strict lower bound says zero is outside the allowed interval. Predict which existing test will also expose the problem (the unit minimum case and several batch cases).

Create the new permanent regression test, keeping its independent expected result fixed.

<!-- lab-file: tests/test_quantity_regression.py -->
```python
from copy import deepcopy

from quantity_transform import transform_batch


def test_regression_zero_in_middle_of_batch_is_preserved():
    records = [{"quantity": 2}, {"quantity": 0}, {"quantity": 100}]
    before = deepcopy(records)
    expected = [{"quantity": 2}, {"quantity": 0}, {"quantity": 100}]

    actual = transform_batch(records)

    assert actual == expected
    assert type(actual[1]["quantity"]) is int
    assert records == before
```

Run the regression test and the lower-bound test separately:

```text
python -m pytest --disable-plugin-autoload -q tests/test_quantity_regression.py
python -m pytest --disable-plugin-autoload -q "tests/test_quantity_boundaries.py::test_quantity_in_range[min]"
```

Expected: each command exits 1 and reports one failure with `ValueError: quantity outside allowed range`, raised by the seeded condition. It is valid for a positive-behavior test to fail because an unexpected exception prevents the assert statements from executing. Inspect the traceback and line where zero is rejected. If the failure is an import problem, collection error or unrelated exception, it is not valid evidence of reproduction. Record the input, actual error, violated contract Q01/Q02 and the exact source change. The test does not expect the exception because rejection is the bug, not the requirement.

### 9.2 Confirm the fix and rerun established behavior

Restore only the original comparison `if not 0 <= quantity <= 100:`. Do not edit the new test or its expected data. Run:

```text
python -m pytest --disable-plugin-autoload -q tests/test_quantity_regression.py
python -m pytest --disable-plugin-autoload -q tests/test_quantity_boundaries.py
python -m pytest --disable-plugin-autoload -q
```

Expected: 1, 24 and 53 passing cases respectively. The first is confirmation of the specific correction; the broader runs check established behavior. Retain the defect-specific test because it records the failing composition and business scenario, even though an existing boundary test already detects this simple fault. In a large suite, remove redundant cases only after reviewing risk and traceability; do not discard useful history just to reduce count.

### 9.3 Challenge the fix without weakening tests

Make one temporary edit at a time in a private copy of the correct lab. Run the selected test, record the expected failure, restore the reference before the next edit. These are manual fault-seeding demonstrations, not a formal mutation-testing score. The tests remain unchanged.

| Probe | Replace only this behavior | Target test path suffix under `tests/` | Expected diagnostic |
|---|---|---|---|
| P1 | quantity range guard: `if quantity > 100:` | `test_quantity_boundaries.py::test_invalid_quantity[below-min]` | No ValueError for -1 |
| P2 | quantity range guard: `if not 0 <= quantity < 100:` | `test_quantity_boundaries.py::test_quantity_in_range[max]` | Unexpected ValueError for 100 |
| P3 | quantity type guard: `if not isinstance(quantity, int):` | `test_quantity_boundaries.py::test_invalid_quantity[true]` | No ValueError for True |
| P4 | in text normalizer remove `text.isascii() and ` from the representation guard | `test_amount_boundaries.py::test_invalid_amount_is_rejected[unicode]` | No ValueError for Unicode digits |
| P5 | in `transform_batch`, replace return comprehension with `return [transform_quantity(record) for record in records[:1]]` | `test_quantity_boundaries.py::test_quantity_batch_rejects_invalid_row[last]` | No ValueError for invalid last row |
| P6 | in `summarize`, add `record["touched"] = True` immediately after normalizing each row | `test_summary_failures.py::test_summary_rejects_invalid_record_at_any_selected_position[last]` | State preservation assertion fails |

For each row, execute `python -m pytest --disable-plugin-autoload -q "tests/<exact suffix>"`, substituting the full suffix from the table. Expect exit 1 for the stated reason, not merely any nonzero status. P1 models a bad correction that would pass the zero reproducer; P3 illustrates Boolean subclassing; P4 shows format-specific tests beyond numeric tests; P5 tests invalid combinations and P6 checks observable side effects after a rejection. P6 is especially important: a test checking only `ValueError` would incorrectly pass while the caller's earlier records are modified. Compare the recorded state after exception with the pre-call snapshot. No persistent data is involved.

After each probe restore the exact original code; if the edit does not match the described line, stop and inspect rather than applying a broad replacement. After all probes, run the complete 53-case suite and run the files in a different order:

```text
python -m pytest --disable-plugin-autoload -q
python -m pytest --disable-plugin-autoload -q tests/test_quantity_regression.py tests/test_quantity_boundaries.py tests/test_summary_failures.py tests/test_amount_boundaries.py
```

Expected: 53 passing each. An opposite order check is selected evidence of independence, not exhaustive detection of order-dependent failures. Do not leave faulty variants in the main directory. Use version control or an editor diff to confirm that only intended source changes were made and all temporary edits are restored.

## 10. Engineering reasoning, cost and troubleshooting

### 10.1 How much testing is enough?

A boundary and partition matrix is a tool for deciding what to test, not a universal test-count formula. For four independent fields with three representative values each, testing every combination yields 3⁴ = 81 cases. Testing one representative per field independently misses interactions; blindly enumerating every combination can waste feedback time and resources. Use risk and requirements to choose combinations (for example, a valid record followed by invalid data). A business-critical invariant may justify more tests. Review the cost of missed defects, maintainability, runtime and feedback speed. Later property-based testing can supplement example selection, not replace good requirements.

For text length L, trimming and snapshot-related string inspection may take O(L) time; trimming can allocate O(L) additional space. After the three-character bound the numeric conversion is bounded. For n ordinary records of lengths L_i, summary work is O(n + sum(L_i)) in a small-integer cost model, with running counters and current normalized data rather than a full output collection. `transform_batch` takes O(n) time and O(n) additional result space for bounded-size rows. Deep-copying test snapshots takes time and space proportional to the small data copied. These are theoretical bounds, not benchmark measurements; variable-width integers, subclass behavior and actual allocator overhead are not represented. With ten records per case these operations are small. The exercise limits are not actual application limits. Production code needs separate capacity, validation and failure policies.

### 10.2 Diagnose the right failure

| Symptom | Likely question | Action |
|---|---|---|
| No tests collected | Are paths/names correct? | Run `--collect-only -q`, inspect IDs and config; don't mark as pass. |
| `DID NOT RAISE` | Did an invalid call wrongly succeed? | Check independent requirement, chosen input, and source guard. |
| Unexpected `ValueError` on valid input | Wrong range/type/format? | Find first violated predicate; compare expected valid case. |
| Wrong exception type | Is validation missing or misordered? | Inspect failure and fix guard; don't broaden to `Exception`. |
| Equality passes on `False` vs 0 | Is type part of contract? | Add independent type check when required. |
| Batch returns fewer records | Did it stop early or skip? | Verify exact list length, values and order. |
| Input changes despite rejection | Did implementation mutate before raising? | Compare before/after snapshots; separate pure transforms from effects. |
| Tests pass separately but fail together | Is mutable state shared? | Build fresh data, inspect parameters and rerun in another order. |
| Targeted test passes, broad suite fails | Did fix alter another behavior? | Restore and investigate affected contracts; don't delete old tests. |
| `pip check` fails or pytest missing | Is the environment correct? | Recreate approved isolated environment; record blocked execution. |

A debugging workflow begins with an observation, a narrow hypothesis and a check that distinguishes it from alternatives. Do not rewrite unrelated logic at random. Save command, version, case ID, expected result, actual failure and minimal source diff. File 05 adds stack inspection, File 06 develops minimal reproductions, and File 10 formalizes change verification. If a resource or prerequisite is unavailable, record BLOCKED rather than inventing success.

### 10.3 Review checklist for test data and regressions

- Requirements explicit; boundary inclusivity known; examples derived independently.
- Normal, endpoint, neighbor, empty, missing, type, format and combined cases selected according to actual risks.
- No implicit truthiness-based substitution for missing values; type assertions where contract requires.
- Negative checks observe error category and relevant state; no broad exceptions or unrelated setup inside expected-error blocks.
- Distinct parameters are not mutated; output freshness and input state are checked where meaningful.
- Targeted red reason verified, unchanged test green after fix, related/full suite and collection reviewed.
- No tests deleted, skipped, marked expected-fail or weakened to conceal defects. Record legitimate requirement changes separately.
- Residual risks and untested domains explicitly documented.

## 11. Real-world engineering applications and AI-assisted verification

| Engineering domain | Example contract and high-value cases | Evidence beyond this lesson |
|---|---|---|
| Software/backend | Inventory accepts 0–100 units; missing, bool, negative, maximum, duplicate requests | API status/response and actual storage consistency tests |
| Data engineering | Valid zero measurements retained; empty batch allowed; malformed rows follow specified rejection policy | Real parser/schema integration, transaction and recovery checks |
| DevOps/SRE | Configuration bounds for retry count and worker count; missing versus zero where policy distinguishes | Startup and operational failure checks, metrics and safe release gates |
| ML engineering | Feature domain, empty sample batch, NaN or missing according to data policy; threshold equality | Preprocessing/model schema integration, numerical tolerances, quality evaluation |
| MLOps | Model version and input schema compatibility; fixed dataset regression | Runtime matrices, deployment checks and drift monitoring |
| GenAI/agent engineering | Prompt-length/token budget at defined boundary; empty tool arguments, wrong JSON types, invalid combinations | Contract checks, eval datasets, authorization, safety and cost controls |
| AI infrastructure | Batch-size/sequence-length limits, resource request bounds | Real allocator/runtime behavior, load tests and capacity measurement |

A model's probabilistic output cannot generally be verified using a single exact string oracle. Use deterministic checks for known pre/postprocessing and tool interfaces, and model evaluation appropriate to task behavior later. A fixed test can establish a particular result but not model quality, robustness or safety across all inputs. Do not claim this lesson validates production models, distributed systems or security controls.

**AI-assisted coding protocol:** first write the contract and table yourself. Ask AI only after an independent attempt, using synthetic examples. Review any proposed change line by line and explain the difference between `<=` and `<`, missing and zero, and `int` vs bool. Keep the original oracle and test count. Reject a suggestion that mocks the function under test, deletes boundary tests, catches `Exception`, changes expected values to match faulty output or silently skips cases. Independently run the red/green experiment. Reserve at least one unseen case from the AI-generated solution; record expected outcome first and run it without AI. If you cannot explain the failure or implement the changed policy without assistance, revisit the topic. Never share private datasets or credentials in prompts.

## 12. Independent practice and mini-project (no complete solutions)

Complete these without AI or copied guided solutions on the first attempt. Use separate files in a new private lab directory or a separate branch; never change the guided reference files. For each exercise record contract, case matrix, expected vs actual, version and command, a controlled defect and correction, relevant state and residual risk. Use the same Python/pytest baseline, safe setup and ten-record/32-character synthetic limit unless a smaller explicit limit is stated. No network or real data. Run `python -m pytest --disable-plugin-autoload --collect-only -q` then `python -m pytest --disable-plugin-autoload -q` from the new root; capture intended failures and restored full suite. Cleanup only your disposable artifacts; retain sanitized evidence.

### I1 — Change the numeric interval (beginner)

**Objective/prerequisite:** apply partitioning, neighbor selection and AAA (sections 3–5, 09.03). Implement `validate_discount(percent)` in `discount.py`, tests in `tests/test_discount.py`. Contract: exact built-in int in [5,30], return it unchanged; all other input raises ValueError. No external effects. Example 15 → 15; 31 → ValueError. First draw partitions, calculate endpoints and neighbors, then implement tests and function. Include normal, boundary, wrong type, bool, missing-like `None`, and exact output type. Seed a strict upper-bound defect and record its failure; restore it. Hints (use in order): find smallest valid; derive closest values on each side; validate type before range. Acceptance: at least seven distinct numeric cases plus three type cases; upper endpoint defect detected for intended reason; complete suite green and no weakened assertion. Explain why no collection-size cases are required for a scalar contract.

### I2 — Text ID validator (intermediate)

**Objective/prerequisite:** separate representation from meaning (sections 4–5 and M02 strings). Implement `normalize_code(record)` in `codes.py` and tests in `tests/test_codes.py`. A dictionary must contain text `code` consisting of exactly two ASCII digits after trimming; codes from `01` through `12` are accepted and returned as `{"code": <two-character string>}`; preserve leading zero, ignore metadata, input unchanged. Missing, null, other types, malformed or out-of-range values raise ValueError. Example `{"code":" 03 "}` → `{"code":"03"}`; `{"code":"3"}` rejects. Derive numeric and representation tables separately; distinguish `00`, `01`, `12`, `13`, wrong lengths, non-ASCII, whitespace, duplicates if testing a separate batch (not required). Seed a permissive integer-conversion defect accepting one-digit text. Hints: representation before semantic conversion; return canonical text, not int; check snapshot. Acceptance: at least twelve meaningful cases, exact output and freshness, invalid type and shape and no mutation on rejection, reproducible red/green. Document the representation boundary as a separate requirement.

### I3 — Combined requirements and state preservation (intermediate)

**Objective/prerequisite:** derive a decision table and invalid-position checks (sections 5, 7–9). Implement `validate_window(record)` and `validate_windows(records)` in `windows.py` with `tests/test_windows.py`. Each dictionary requires exact built-in integers `start` and `end` between 0 and 24 inclusive, and `start < end` (a nonempty half-open interval). Return fresh dictionaries with only the two fields; list wrapper preserves order and duplicates, returns empty for empty list, rejects entire batch on any invalid record without changing inputs. Non-list, malformed record or invalid field raises ValueError. Example `{start:0,end:24}` accepted; `{start:4,end:4}` rejected. Design single-field and interaction tests, invalid first/middle/last, plus valid endpoints and empty input. Seed `start <= end` in place of the strict relationship, then restore. Hints: test each range with the other field held valid where feasible; derive feasible combinations; check snapshots after rejection. Acceptance: decision table with at least six distinct meaningful rows; test equality relationship, reversed endpoints, invalid type and mixed-batch positions; precise red/green evidence; inputs and valid output unchanged. If a boundary cannot coexist with a valid other field, explain that constraint rather than claiming independent coverage.

### P1 — Inventory quantity quality gate (independent mini-project)

**Problem:** a local inventory report consumes already-parsed records and must reject corrupt batches rather than publish partial totals. Build a new pure Python module, not a production database service. This prepares you for the later `Projects/01-debug-and-test-a-faulty-data-transform.md`, but does not solve that project.

**Requirements and interface:** implement `inventory_summary(records)` in `inventory_summary.py`; `records` must be a list of dictionaries with `sku` and `quantity`. SKU is a nonempty ASCII alphanumeric string, 1–8 characters, case-sensitive, no trimming. Quantity is exact built-in int from 0 through 100 inclusive. Extra fields ignored. Return a new dictionary with `count` (number of records), `total` (sum of quantities), and `by_sku` (mapping each SKU to its total, including zero-only SKUs). Duplicates are summed; empty list yields `{"count":0,"total":0,"by_sku":{}}`. Invalid input or invalid record raises ValueError, no mutation and no external partial effects. No maximum list size is part of the function's contract; lab inputs stay at ten records or fewer. No file or network I/O, concurrency, timing assertions or external libraries except pytest.

**Representative example:** `[{"sku":"A1","quantity":0},{"sku":"B2","quantity":3},{"sku":"B2","quantity":4}]` → `{"count":3,"total":7,"by_sku":{"A1":0,"B2":7}}`. Case matters (`A1` differs from `a1`). A valid first row followed by a row with a missing quantity must reject the entire call. Use separate fixtures or fresh input per test. Derive oracle by hand.

**Implementation plan (not a solution):** create `inventory_summary.py`, `tests/test_inventory_summary.py` and local `pyproject.toml` with `testpaths=["tests"]`. Write requirements and partitions, design a decision table for SKU/quantity combinations, choose test cases, implement a small validation boundary and pure aggregation. Then simulate the following reported defect in your own private code: valid zero-only SKU omitted from output. Record the reproducer with independently computed result, seed an appropriate fault, observe the failure for the expected reason, restore the correct implementation and run all tests. Do not change the requirement. Also check a bad last row leaves caller data unchanged. Optional extension: change upper quantity limit to 50 in a new private variation and explain which expected results must change because the requirement changed.

**Graduated hints:** (1) separate record validation from aggregation; (2) consider length and character policy separately from quantity range; (3) a zero quantity still represents a SKU; (4) compute expected dictionary directly, not from the same function or its helper; (5) preserve original snapshots and verify rejection. Avoid checking private implementation details. Do not implement file persistence or simulate a real resource outage.

**Acceptance criteria:**

| ID | Measurable evidence |
|---|---|
| P1-A | Requirement table with SKU length 0,1,7,8,9 and quantity −1,0,1,99,100,101, normal and invalid cases, independently justified outcomes. |
| P1-B | At least 18 meaningful collected cases, including empty, duplicate, case-sensitive SKU, zero-only SKU, valid multi-SKU batch, missing/null, Boolean, malformed and invalid positions; more if needed to satisfy all specified cases. |
| P1-C | Exact output mapping and integer value types; no input mutation on success or rejection; fresh output. |
| P1-D | One defect-specific test fails for the intended missing-SKU behavior on a seeded fault and passes unchanged after restoration; full relevant suite green, no unexplained skips or missing tests. |
| P1-E | Explain test levels, why selected partitions matter, at least two untested risks, and demonstrate a reviewer-provided unseen input or changed policy without AI. |

**Deliverables:** your source, tests, case matrix, reproducible command log, environment versions, before/after diff, failure explanation and short risk review. Keep evidence local and synthetic. No final solution is supplied; the acceptance criteria are not evidence until you perform them. Cleanup the temporary workspace when done, keeping your own learning records. Do not delete unrelated files.

## 13. Knowledge assessment — answer independently

Use short explanations and examples, not memorized definitions. Do not consult AI before your first attempt.

1. Why do passing normal-input tests not establish correctness at endpoints?
2. Partition the ordinary integer domain for a contract accepting 10–20 inclusive. Select representative cases.
3. Derive nearby integer values for a range greater than 10 and at most 20.
4. Why is a six-point endpoint selection not exhaustive formal boundary coverage?
5. Explain the difference between missing key, `None`, integer zero, Boolean false and text `"0"`.
6. Why does `isinstance(True, int)` matter for a quantity contract? How does dictionary equality complicate an oracle?
7. Why can `"0000"` be numerically valid but representation-invalid in A01?
8. Design a test for an invalid last record that also checks state preservation. What could a shallow snapshot miss?
9. What does `pytest.raises(ValueError)` establish? What does it not establish?
10. Distinguish reproduction, confirmation and regression testing. Can a normal test become a regression test?
11. A red test fails because pytest cannot import the module. Has the defect been reproduced? Explain.
12. Why might a fix that allows zero introduce a new negative-quantity defect?
13. When should you choose integration or E2E instead of another unit test for malformed input?
14. If four independent fields each have three representative values, how many full combinations exist? Why might you select fewer?
15. An AI assistant proposes deleting a failing boundary case because the rest pass. Describe your review response and independent verification plan.

## 14. Mastery verification and evidence record

The following is a proposed lesson-level readiness gate, not an approved stage-wide policy. Reading, copying or passing only the guided tests is insufficient. Complete all critical tasks, answer at least 12 of 15 questions with reasoned explanations, and remediate any misunderstanding about zero/absence, Boolean type, independent oracle or regression integrity regardless of score.

| Gate | Evidence required | Remediation if not met |
|---|---|---|
| M1 — select data | Draw correct disjoint numeric partitions, endpoints and neighbors; explain representation/type/combination risks | Rework §§4–5 with a new interval |
| M2 — meaningful tests | Independently implement I1–I3, verify exact values, error and state, inspect collection | Revise Files 02–03, strengthen assertions |
| M3 — regression evidence | G2 red for intended reason, unchanged test green, restored full suite, at least two probe failures explained | Repeat §9 with only source edited |
| M4 — integrated transfer | P1 acceptance A–E demonstrated, including unseen case or changed policy | Revisit relevant contract and run tests again |
| M5 — independent defence | Explain assumptions, chosen test level, observed results, residual risks and every code change without AI | Repeat unseen variation without hints |

Copy this evidence template into your own notes (not a new curriculum file):

```text
Lesson / exercise / requirement IDs:
Environment (OS, Python, pytest, interpreter, dependency state):
Source revision or digest / exact test files:
Contract and independent expected outcome:
Case IDs and reasons (normal, partitions, boundaries, rejection, combination):
Command and collection count:
Expected status, observed exit status, observed output (sanitized):
Red failure reason and minimal reproducer:
Corrective source diff; confirmation test unchanged:
Related/full regression result and alternative-order result if performed:
Input state before and after; resource/safety constraints:
Untested behavior / environment limitations / unresolved issues:
Independent work and any AI assistance reviewed:
Assessment result and no-AI defence:
Disposition: PASS / NEEDS REWORK / BLOCKED / NOT RUN
```

A blocked environment is not a learner failure, but it also is not passing execution evidence. Record unrun cases as NOT RUN. A successful test run means only the exercised checks passed under the observed environment. Do not claim security, performance, all-platform compatibility or production readiness. If a reviewer supplies a new case, derive expected behavior before execution, then explain any difference. Review the results after a delay and repeat any missed concepts.

## 15. Summary and subsequent learning progression

Choose inputs from requirements rather than from convenient examples. Use representative partitions and nearby boundary values, distinguish types and representations, and observe both the result and relevant state. Preserve valid zeros, reject genuinely invalid data, and do not let a weak oracle or equality-equivalent wrong type hide defects. A focused reproduction plus confirmation and broader regression testing creates defensible change evidence, not proof of every possible behavior.

Next scheduled lesson (after meeting prerequisites and receiving authorization to proceed): `08-assertions-and-pytest-raises-for-exception-contracts.md` (Assertions and pytest.raises for Exception Contracts). The filename numbering is retained; the recommended study order places 08 before debugger lesson 05. It develops precise exception-type, message, propagation and cleanup checks without re-teaching basic parametrization. Continue only after completing the applicable readiness work.
