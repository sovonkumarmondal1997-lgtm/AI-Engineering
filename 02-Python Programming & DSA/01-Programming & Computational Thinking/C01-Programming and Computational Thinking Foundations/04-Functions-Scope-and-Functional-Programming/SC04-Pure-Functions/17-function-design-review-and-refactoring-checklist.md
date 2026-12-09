# 17 — Function Design Review and Refactoring Checklist

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `04-Functions-Scope-and-Functional-Programming/`  
**Subcategory:** `SC04-Pure-Functions-Composition-and-Design-Verification/`  
**Scheduled position:** 284/309 (category), 17/26 (module).

## 1. Learning context and objectives

Writing a function that works once is not the same as designing a function that another engineer can safely use, test and maintain. This final numbered lesson of Module 04 combines the previous lessons into a repeatable review method. You will examine a function's contract, find a concrete design problem, protect its behavior with tests, change its internal structure and verify that the change did not break the contract.

You are not learning to make every function as short as possible. You are learning to make the next necessary change safely, with enough evidence to defend your design. This prepares you for the module's reusable business-rule library project and later formal software engineering reviews.

### 1.1 Prerequisites and setup

- Module 01: requirements, decomposition, pseudocode, traces and counterexamples.
- Module 02: values, exact integer types, tuples, object sharing and mutability.
- Module 03: conditional branches, loops, short-circuiting and correctness reasoning.
- Module 04 Files 01–12: calls, defaults, argument binding, scope, closures and first-class functions.
- Files 13–16: purity, mutation, composition, interface contracts, explicit validation and table-driven testing.
- Computer Fundamentals: terminal navigation, local files and command exit status.

Use a new, empty local scratch directory. Do not replace the original File 16 exercise or any existing repository. Use Python 3.12-compatible syntax and the standard library only. Run `python --version` and record the actual interpreter. Substitute `python3` or `py -3.12` consistently if appropriate on your system. Normal and optimized runs must use the same interpreter. No external services, credentials, real financial records, administrator privileges or packages are required. Keep all data synthetic.

**Readiness diagnostic:** What is the difference between `return` and `print`? Can a function change an input list even without `global`? What is the result of `1001 // 10`? Why must required validation not depend on `assert`? What is a regression test? If these are unclear, revisit Files 13–16 before proceeding.

### 1.2 Learning outcomes

You should be able to:

1. Distinguish refactoring from a bug fix, feature change, optimization and formatting change.
2. Identify the public behavior that must remain stable, including errors, mutation and output effects.
3. Review responsibilities, names, argument and return contracts, dependencies and complexity.
4. Choose a small, justified refactoring rather than introducing needless abstractions.
5. Establish an independently derived test baseline and preserve its evidence.
6. Extract a pure helper, trace calls and review the diff against an explicit change budget.
7. Detect semantic regressions, restore a known-good implementation and retest.
8. Independently review unfamiliar Python code and defend a decision to change or retain its structure.

**Learning sequence:** contract → predict → review → baseline → small edit → test → diff → independent extension → technical defense.

## 2. What is refactoring?

Refactoring is the disciplined restructuring of code while retaining its intended externally observable behavior. It changes how a program performs a task without deliberately changing what the agreed interface does. A method that produces a different charge, rejects a formerly accepted value or removes required logging is not a behavior-preserving refactoring merely because the code looks cleaner.

| Change | Example | Verification question |
|---|---|---|
| Refactoring | Extract duplicate pricing logic into a helper | Do existing callers observe the same contract? |
| Bug fix | Correct a threshold that violates a documented requirement | Does the new result satisfy the rule and the regression test? |
| Feature | Add a second pricing tier | Are new and existing requirements tested separately? |
| Optimization | Avoid unnecessary copying of a large list | Is behavior retained and is the resource benefit measured? |
| Formatting | Reindent or rename an internal local variable | Has syntax and meaning stayed the same? |

A change may combine these categories, but mixing them makes failures harder to diagnose. Prefer separate changes and evidence. A public parameter rename can break callers using keyword arguments; it is not automatically safe. A change from list to tuple can break callers that mutate the returned value. Even changing an exception message matters if that message is part of the contract. If timing, ordering or audit events are promised, those properties must also be preserved. Internal stack traces or exact function object identities need not be identical unless explicitly contractual.

### 2.1 Observe before you improve

```text
Written contract + known caller expectations
                   |
           Independent test oracle
                   |
          Baseline implementation
                   |
      Run tests; record actual results
                   |
          One structural change
                   |
           Same tests and oracle
              /             \
           fail             pass
            |                |
    isolate and repair      Review diff and residual risks
    or restore baseline            |
            |                   accept candidate
            +----> rerun
```

A **baseline** is the known version and observed evidence before a change. A **regression** is an unintended loss of previously correct behavior. A **characterization test** records existing behavior when its specification is incomplete; it is not necessarily evidence that the existing behavior is correct. A **contract test** checks a requirement derived independently of the implementation. If characterization and a trusted requirement conflict, record the conflict. Do not silently preserve a bug as policy or change the test to make the new code pass.

### 2.2 What counts as observable behavior?

For a typical Python function, inspect these dimensions:

| Dimension | Questions to ask |
|---|---|
| Call interface | Which positional/keyword arguments, defaults and accepted types are promised? |
| Result | Which value, type, units, ordering and ownership are guaranteed? |
| Errors | Which exception types, precedence and messages are contractual? |
| State | Are caller-owned objects, globals, captured state or external resources changed? |
| I/O | Does the function print, read, write or call an external system? |
| Operational constraints | Is there a defined size limit, deadline, memory bound or deterministic behavior? |

A function returning the same number while also printing a new message may violate its no-I/O contract. Similarly, sorting a caller's list in place instead of returning a new sorted list changes ownership behavior. Test the promises that matter, rather than private implementation details.

## 3. A practical function-design review framework

### 3.1 Start with the requirement, not the code style

Write one sentence describing the function's responsibility. Then state who calls it, valid input types and ranges, output shape, failure policy and allowed effects. Without a contract, naming and formatting reviews cannot establish correctness. If two reviewers disagree about the rule, resolve the requirement before choosing an implementation.

Example: `final_price(price_minor)` returns the discounted price in integer minor units, for an exact built-in integer from 0 through 10,000, using an inclusive threshold of 1,000 and a floor-rounded ten-percent discount. Invalid types or ranges are rejected. The function does not perform I/O.

The unit suffix `_minor` makes it harder to confuse cents, paise or other minor units with whole currency units. This is a synthetic rule; it is not a real tax or financial policy.

### 3.2 Review dimensions and actionable checks

| ID | Review dimension | What to inspect | Acceptable evidence |
|---|---|---|---|
| R01 | Responsibility | One cohesive purpose; avoid unrelated I/O, validation and workflow coordination mixed together without justification | One-sentence responsibility and caller map |
| R02 | Naming | Descriptive verbs, domain terms, snake_case, explicit units; avoid misleading names and built-in shadowing | Readable names; public names retained or migration planned |
| R03 | Arguments | Meaningful parameters, defaults, keyword compatibility, input ownership and bounded input | Signature and invalid-input tests |
| R04 | Returns | Consistent value types and shapes; explicit `None` only if meaningful; documented ownership | Normal and boundary assertions |
| R05 | Contract | Preconditions, postconditions, errors, unit and rounding policies | Written examples and independently calculated oracle |
| R06 | Effects | Mutation, I/O, globals, closures, callbacks and hidden dependencies | Before/after snapshots, repeat calls, output checks |
| R07 | Complexity | Unnecessary branches, repeated scans, allocations and excessive nesting | Trace plus justified cost model; benchmark only if needed |
| R08 | Readability | Control flow, clear early returns, local variable names, comments about why | Human explanation of each branch |
| R09 | Reuse | Duplicate knowledge or rules with a shared reason to change; avoid unneeded generic abstractions | Two genuine consumers or a clearly isolated domain operation |
| R10 | Testability | Deterministic inputs, stable public contract, controllable dependencies | Protected tests including negative cases |
| R11 | Edge cases | Empty/zero, lower/upper boundary, invalid types, invalid values, failure precedence | Expected/actual table and regression cases |
| R12 | Maintainability | Change scope, downstream compatibility, documentation, dependency costs and recovery | Focused diff, review findings and restore plan |
| R13 | Safety | Validation before use, resource bounds, sensitive output, no reliance on removable assertions | Normal and optimized runs; safe local fixtures |

This is a review aid, not an automatic scoring formula. A critical correctness or safety defect cannot be offset by excellent naming. An inapplicable item must be explained rather than checked without evidence.

### 3.3 Severity and communication

| Severity | Example | Action |
|---|---|---|
| Blocker | Refactor accepts an invalid value previously rejected | Stop acceptance until fixed and retested |
| Major | Duplicated business rule likely to diverge between two current callers | Resolve or record a justified, approved deferral |
| Minor | Internal local variable name obscures a unit | Improve where worthwhile without unrelated churn |
| Question | Is exception text part of the public interface? | Ask for contract evidence; do not assume |

A useful review finding contains location, observed problem, consequence, evidence and requested outcome. For example: “`quote_breakdown`, discount branch: changing the threshold in `final_price` alone will create contradictory results at 1,000. Both functions implement the same policy. Extract the shared checked calculation and retain the existing regression table.” Avoid unsupported statements such as “this is faster” or “this code is bad.” Explain the actual problem.

### 3.4 Cohesion, coupling and abstraction

**Cohesion** describes how closely a component's responsibilities belong together. **Coupling** describes its dependence on other components. A helper that validates and calculates a discount can be cohesive when its responsibility is returning a checked discount. A function that also emails an invoice has unrelated effects and is harder to test in isolation.

**Abstraction** hides implementation detail behind a useful interface. Extracting shared policy can reduce the number of places that must change when the rule changes. But extracting two unrelated expressions merely because they look similar can incorrectly couple independent rules. Do not invent a strategy class, plugin system, registry or configurable pipeline for two fixed functions that simply need a common calculation. Keep concrete requirements visible.

### 3.5 Choosing a refactoring technique

| Technique | When useful | What can go wrong |
|---|---|---|
| Rename local | Meaning or units are unclear | Renaming public parameters breaks keyword callers |
| Extract function | A coherent operation is duplicated or obscures the main flow | New helper needs implicit state or too many arguments |
| Inline helper | An unnecessary wrapper hides a trivial operation | Removing a public wrapper breaks callers |
| Simplify conditions | Equivalent guards can make branches easier to follow | Changed evaluation order triggers errors or effects |
| Replace magic value with a named constant | A stable policy value needs a meaningful name | A mutable global or changed lookup can introduce hidden state |
| Separate computation from I/O | Business logic can be deterministic independently of delivery | Moving a required effect changes the interface |

There is no universal maximum number of lines or arguments. Judge the function's role, domain complexity and concrete constraints. Python type annotations document intent but do not automatically validate runtime arguments. A concise expression can be harder to maintain than a few straightforward statements.

## 4. Small before-and-after examples

### 4.1 Clarify internal names without changing the interface

Save as `naming_demo.py`.

```python
# file: naming_demo.py

def before(p, q):
    return p * q


def after(p, q):
    unit_price_minor = p
    quantity = q
    return unit_price_minor * quantity


print(before(p=7, q=3), after(p=7, q=3))
```

Expected output: `21 21`.

The functions are differently named only so you can compare them in a single demonstration. In a real refactor, retain the public function name. The public parameter names `p` and `q` are preserved here to demonstrate compatibility. The extra local aliases are a teaching contrast, not a recommendation to add pointless assignments everywhere. If the interface is private and all callers can be updated, descriptive parameter names may be the simpler design. Neither function validates values; the demonstration assumes trusted nonnegative integers.

### 4.2 Detect a change that is not a refactoring

Save as `ownership_demo.py`.

```python
# file: ownership_demo.py

def sorted_copy(values):
    return sorted(values)


def changed_behavior(values):
    values.sort()
    return values


original = [3, 1, 2]
result = sorted_copy(original)
print(original, result, original is result)

other = [3, 1, 2]
result = changed_behavior(other)
print(other, result, other is result)
```

Expected output:

```text
[3, 1, 2] [1, 2, 3] False
[1, 2, 3] [1, 2, 3] True
```

In both examples the returned contents are equal, but the second mutates the caller-owned list and returns the same object. A test of return equality alone misses this regression. The original function's new list is a shallow result, not a recursive clone of nested objects. Sorting cost is not the focus of this lesson; Module 05 will deepen sorting and data-structure trade-offs. For this example use small lists of ordinary integers.

### 4.3 Short-circuiting and guard order

Save as `guard_demo.py`.

```python
# file: guard_demo.py

def safe_zero(value):
    return type(value) is int and value == 0


def changed_zero(value):
    return value == 0


for value in (0, False, 1, "0"):
    print(repr(value), safe_zero(value), changed_zero(value))
```

Expected output:

```text
0 True True
False False True
1 False False
'0' False False
```

Python evaluates the left operand of `and` first. If false, it skips the right operand. Removing the exact-type guard allows `False` to compare equal to zero. A reviewer must understand the domain's accepted types, not simply replace a longer expression with a shorter one.

## 5. Guided lab — refactor duplicated price policy

**Difficulty:** Intermediate within Module 04.  
**Purpose:** Preserve an established public function and a second hypothetical consumer while consolidating duplicate rule knowledge.  
**Prerequisites:** File 16's discount example, File 15's interface contracts, exact integers, tuple returns and `unittest` basics.

### 5.1 Problem and scope

A local synthetic quotation library has two public functions. File 16 introduced `final_price`. For this exercise only, imagine a second consumer needs `quote_breakdown`, returning both the discount and final price. The second function is supplied as part of the *starting* implementation; adding it is not part of the refactoring. No prior curriculum file needs modification.

Both functions implement the same rule. If an engineer changes a threshold in only one function, two consumers can disagree. Your task is to centralize the checked discount calculation while preserving the two established interfaces. Do not add new policy, a third public function, a class or external configuration.

### 5.2 Public contract (write expected outcomes before editing)

| Property | Contract |
|---|---|
| Parameter | `price_minor`, required, positional or keyword |
| Valid input | Exact built-in `int` in the inclusive interval 0–10,000; reject `bool` and subclasses |
| Discount | 0 below 1,000; otherwise `price_minor // 10` |
| Final price | Original price minus discount |
| `final_price` | Return exact `int` final price |
| `quote_breakdown` | Return a two-element tuple `(discount_minor, final_minor)` of exact integers |
| Type error | `TypeError("price must be an integer")` |
| Range error | `ValueError("price must be between 0 and 10000")` |
| Validation precedence | Type check before range check; no pricing calculation on rejected inputs |
| State and effects | No caller mutation, external state or I/O; repeatable results for valid inputs |
| Scope | Python built-ins, no floats, no actual payment, no network, no configuration |

The exception message contract is intentionally explicit in this lab. File 16 tested exception families; this lesson additionally protects the actual message strings of that implementation. The annotations do not enforce the input contract.

| Input | Discount | Final price | Breakdown |
|---:|---:|---:|---|
| 0 | 0 | 0 | `(0, 0)` |
| 450 | 0 | 450 | `(0, 450)` |
| 999 | 0 | 999 | `(0, 999)` |
| 1000 | 100 | 900 | `(100, 900)` |
| 1001 | 100 | 901 | `(100, 901)` |
| 1009 | 100 | 909 | `(100, 909)` |
| 1010 | 101 | 909 | `(101, 909)` |
| 10000 | 1000 | 9000 | `(1000, 9000)` |

For rejected inputs, expect the exception rather than a number: `-1` and `10001` cause `ValueError`; `False`, `True`, `1.0`, `"1000"`, `None`, lists and integer subclasses cause `TypeError`. The final price can drop at the eligibility threshold, so a global monotonicity test would be incorrect. The discount rounds down before subtraction, not the final price itself.

### 5.3 Prepare the baseline

In the scratch directory, save the following as `baseline_price_rules.py`. Its `final_price` behavior is the File 16 example. The second function intentionally duplicates checks and pricing logic. Keep this file unchanged as a recovery point.

```python
# file: baseline_price_rules.py
"""Starting implementation of a synthetic price policy."""


def final_price(price_minor: int) -> int:
    """Return a synthetic discounted price for an exact int in [0, 10000]."""
    if type(price_minor) is not int:
        raise TypeError("price must be an integer")
    if not 0 <= price_minor <= 10000:
        raise ValueError("price must be between 0 and 10000")
    if price_minor < 1000:
        return price_minor
    discount_minor = price_minor // 10
    return price_minor - discount_minor


def quote_breakdown(price_minor: int) -> tuple[int, int]:
    """Return (discount, final price) in minor units for a valid price."""
    if type(price_minor) is not int:
        raise TypeError("price must be an integer")
    if not 0 <= price_minor <= 10000:
        raise ValueError("price must be between 0 and 10000")
    if price_minor < 1000:
        return (0, price_minor)
    discount_minor = price_minor // 10
    return (discount_minor, price_minor - discount_minor)
```

Create `active_price_rules.py` by copying this baseline within the scratch directory, using your editor or `python -c "from shutil import copyfile; copyfile('baseline_price_rules.py', 'active_price_rules.py')"`. The command overwrites the active scratch file only; do not run it in a directory containing an unrelated file of that name. The tests always import the active module. The saved baseline and later candidate are separate snapshots; these are lesson-local files, not additions to the authoritative curriculum tree.

### 5.4 Protect public behavior with unchanged tests

Write the test cases from the contract before inspecting the revised implementation. Save as `test_price_contract.py`. `unittest.TestCase` is a framework scaffold: you only need to understand its test methods and comparisons here; class design belongs later in the curriculum.

```python
# file: test_price_contract.py
"""Public contract tests shared by baseline and refactored versions."""

import contextlib
import io
import unittest

from active_price_rules import final_price, quote_breakdown


class SpecialInt(int):
    """An integer subclass used to exercise the exact-type policy."""


class ContractTests(unittest.TestCase):
    def test_final_values(self):
        cases = [(0, 0), (450, 450), (999, 999), (1000, 900),
                 (1001, 901), (1009, 909), (1010, 909), (10000, 9000)]
        for price, expected in cases:
            with self.subTest(price=price):
                actual = final_price(price)
                self.assertEqual(actual, expected)
                self.assertIs(type(actual), int)

    def test_breakdown_values(self):
        cases = [(0, (0, 0)), (450, (0, 450)), (999, (0, 999)),
                 (1000, (100, 900)), (1001, (100, 901)),
                 (1009, (100, 909)), (1010, (101, 909)),
                 (10000, (1000, 9000))]
        for price, expected in cases:
            with self.subTest(price=price):
                actual = quote_breakdown(price)
                self.assertEqual(actual, expected)
                self.assertIs(type(actual), tuple)
                for amount in actual:
                    self.assertIs(type(amount), int)

    def test_type_rejection(self):
        for function in (final_price, quote_breakdown):
            for invalid in (False, True, 1.0, "1000", None, [], SpecialInt(1)):
                with self.subTest(function=function.__name__, invalid=invalid):
                    with self.assertRaises(TypeError) as error:
                        function(invalid)
                    self.assertIs(type(error.exception), TypeError)
                    self.assertEqual(str(error.exception), "price must be an integer")

    def test_range_rejection(self):
        for function in (final_price, quote_breakdown):
            for invalid in (-1, 10001):
                with self.subTest(function=function.__name__, invalid=invalid):
                    with self.assertRaises(ValueError) as error:
                        function(invalid)
                    self.assertIs(type(error.exception), ValueError)
                    self.assertEqual(
                        str(error.exception), "price must be between 0 and 10000"
                    )

    def test_keyword_compatibility(self):
        self.assertEqual(final_price(price_minor=1001), 901)
        self.assertEqual(quote_breakdown(price_minor=1001), (100, 901))

    def test_required_argument(self):
        for function in (final_price, quote_breakdown):
            with self.subTest(function=function.__name__):
                with self.assertRaises(TypeError):
                    function()
                with self.assertRaises(TypeError):
                    function(1000, 2)

    def test_repeatability_and_consistency(self):
        for price in (0, 999, 1000, 1001, 10000):
            with self.subTest(price=price):
                first = quote_breakdown(price)
                self.assertEqual(first, quote_breakdown(price))
                discount, final = first
                self.assertEqual(final, final_price(price))
                self.assertEqual(discount + final, price)
                self.assertTrue(0 <= final <= price)

    def test_no_console_output(self):
        output = io.StringIO()
        errors = io.StringIO()
        with contextlib.redirect_stdout(output), contextlib.redirect_stderr(errors):
            final_price(1001)
            quote_breakdown(1001)
            with self.assertRaises(ValueError):
                quote_breakdown(-1)
        self.assertEqual(output.getvalue(), "")
        self.assertEqual(errors.getvalue(), "")


if __name__ == "__main__":
    unittest.main()
```

Run from the scratch directory:

```sh
python -B -m unittest -v test_price_contract
python -B -O -m unittest -v test_price_contract
```

Expected: eight test methods pass in each run. Subtests check multiple inputs within a method; do not report every subtest as a separate method. `assertEqual` and other `unittest` checks are methods rather than removable Python `assert` statements. The output test redirects standard output and standard error to in-memory streams temporarily, then restores the streams when the context ends. This is sufficient for the local synchronous example; it is not a sandbox or proof of absence of every possible effect. The source inspection also matters. A failed suite at baseline is a stop condition: investigate the requirement, test and starting implementation rather than editing expected values to obtain green output.

### 5.5 Review before changing

| Finding | Evidence | Proposed disposition |
|---|---|---|
| Shared business rule in two places | Identical threshold, type guard, bounds and discount operation | Extract one cohesive checked calculation |
| Existing public names and returns are meaningful | Both interfaces have distinct callers | Preserve both wrappers, including keyword names |
| Exact validation is essential | `bool` compares equal to integers; File 16 forbids it | Retain `type(...) is int` and guard order |
| I/O is absent | No print or file operations; console tests | Keep computation pure |
| No performance issue established | Bounded integer arithmetic, no scans | Do not add caching or claim a speedup |

Write the intended change before coding: both wrappers delegate to one private helper; no policy, public signature, public error or test changes. The leading underscore signals an internal interface by convention, not language-enforced privacy. A public consumer should not rely on the helper.

### 5.6 Plan the extraction

```text
BEFORE
 final_price(price)           quote_breakdown(price)
        |                               |
 type/range checks              type/range checks
        |                               |
 threshold + discount           threshold + discount
        |                               |
 final integer                  (discount, final) tuple

AFTER
 final_price(price)           quote_breakdown(price)
        \                              /
         ----> _checked_discount <----
                  |          |
              type/range     |
               guard     discount amount
                  |          |
           invalid: raise    +--> caller assembles public result
```

Pseudocode:

```text
CHECKED_DISCOUNT(price):
    reject a non-exact integer
    reject an integer outside the inclusive domain
    if price below threshold: return zero
    return floor(price / 10)

FINAL_PRICE(price):
    discount <- CHECKED_DISCOUNT(price)
    return price - discount

QUOTE_BREAKDOWN(price):
    discount <- CHECKED_DISCOUNT(price)
    return (discount, price - discount)
```

You could make two smaller steps: extract and use the helper in one public function while the second still has its original rule, then delegate the second function to it. Run the same tests between the steps. This makes errors easier to localize. The final reference candidate below shows the result of both steps.

### 5.7 Implement the refactored candidate

Save as `refactored_price_rules.py`. Copy it to the active module **only after the baseline tests pass**. Do not alter the baseline or regression tests.

```python
# file: refactored_price_rules.py
"""Synthetic price policy with a shared checked discount calculation."""


def _checked_discount(price_minor: int) -> int:
    """Validate the price and return its discount in minor units."""
    if type(price_minor) is not int:
        raise TypeError("price must be an integer")
    if not 0 <= price_minor <= 10000:
        raise ValueError("price must be between 0 and 10000")
    if price_minor < 1000:
        return 0
    return price_minor // 10


def final_price(price_minor: int) -> int:
    """Return a synthetic discounted price for an exact int in [0, 10000]."""
    discount_minor = _checked_discount(price_minor)
    return price_minor - discount_minor


def quote_breakdown(price_minor: int) -> tuple[int, int]:
    """Return (discount, final price) in minor units for a valid price."""
    discount_minor = _checked_discount(price_minor)
    return (discount_minor, price_minor - discount_minor)
```

Run `python -c "from shutil import copyfile; copyfile('refactored_price_rules.py', 'active_price_rules.py')"` in the scratch directory, then rerun both test commands from §5.4. Each invocation starts a fresh Python process so that the previous imported module is not reused from the interpreter's module cache. The `-B` option prevents writing bytecode caches; it does not disable reading an existing cache. Start with a fresh scratch directory without `__pycache__`, and use `-B` throughout the repeated import-based checks to avoid stale cached bytecode. If reusing a scratch directory, remove only that directory's generated cache files before the next run. If manually editing during a session, restart the process instead of trusting old bindings. Expected: the same eight methods pass in both modes.

### 5.8 Trace the refactored implementation

For `quote_breakdown(1001)`, execution enters the public function and binds its parameter to the integer 1001. Calling `_checked_discount` creates a separate function activation with its own local parameter bound to the same immutable integer object. No list or dictionary is copied. The type check succeeds, the range check succeeds and `1001 < 1000` is false. Integer floor division gives 100. The helper returns; the caller binds `discount_minor` to 100 and calculates 901. The returned tuple contains the discount and final price. The temporary local bindings are no longer needed after return; Python does not guarantee a particular memory address or object-allocation strategy.

| Input | Helper type guard | Range guard | Threshold branch | Helper outcome | Public outcome |
|---|---|---|---|---|---|
| 0 | pass | pass | true | 0 | `final_price`: 0 |
| 999 | pass | pass | true | 0 | `quote_breakdown`: `(0, 999)` |
| 1000 | pass | pass | false | 100 | `final_price`: 900 |
| 1001 | pass | pass | false | 100 | `quote_breakdown`: `(100, 901)` |
| -1 | pass | reject | not reached | raises ValueError | same exception propagates |
| False | reject | not reached | not reached | raises TypeError | same exception propagates |

When the helper raises an exception, the wrapper's assignment does not complete and subtraction is not reached. There is no exception-catching code in the wrappers, so the error propagates to the caller. This is an intentional contract; an adapter can handle it separately.

## 6. Review the diff and strengthen evidence

### 6.1 Inspect a local diff

A **diff** shows removed and added lines. Review a bounded change rather than rereading an entire codebase without context. The following standard-library script compares the two saved implementations without executing their code or modifying them. Save as `review_diff.py`.

```python
# file: review_diff.py
"""Show a unified diff of the two local price-rule snapshots."""

from difflib import unified_diff
from pathlib import Path

before = Path("baseline_price_rules.py").read_text(encoding="utf-8")
after = Path("refactored_price_rules.py").read_text(encoding="utf-8")
for line in unified_diff(before.splitlines(), after.splitlines(),
                         fromfile="baseline", tofile="refactored", lineterm=""):
    print(line)
```

Run `python review_diff.py`. Expect a unified diff containing the removed duplicated validation, the new helper and delegation. Lines beginning with `-` are removed and lines beginning with `+` are added (the `---` and `+++` lines identify the files). Context and hunk line numbers can differ if your formatting differs. Check the actual diff rather than counting fewer lines as success.

Ask: Did both callers switch to the helper? Are validation and threshold identical? Did the public names or argument names change? Are tuple order, exact types and exceptions unchanged? Did any new imports, state or I/O appear? The helper is an internal function and the contract suite intentionally does not assert how many times it was called. Such a test could unnecessarily prevent a future valid refactoring.

### 6.2 Exhaustive finite-domain verification (guided extension)

The domain is deliberately small: 10,001 valid integers. Compare both snapshots and an independently formulated arithmetic oracle over the whole valid domain. For an eligible price `p`, the final price is `ceil(9p/10)`, since `p - floor(p/10) = ceil(9p/10)` for integer `p`. For nonnegative integers, `(9*p + 9)//10` computes that ceiling. The test oracle uses this alternative expression, not the helper's expression. For ineligible prices the expected final price is simply `p`. Derive the expected discount as `p - expected_final`.

Save as `verify_domain.py`.

```python
# file: verify_domain.py
"""Compare two snapshots against an independently expressed policy."""

import baseline_price_rules as baseline
import refactored_price_rules as candidate

checked = 0
for price in range(10001):
    expected_final = price if price < 1000 else (9 * price + 9) // 10
    expected_breakdown = (price - expected_final, expected_final)
    for module in (baseline, candidate):
        if module.final_price(price) != expected_final:
            raise RuntimeError(f"final price mismatch: {module.__name__}, {price}")
        if module.quote_breakdown(price) != expected_breakdown:
            raise RuntimeError(f"breakdown mismatch: {module.__name__}, {price}")
    checked += 1
print(f"Verified {checked} valid prices for both public interfaces in both snapshots")
```

Run `python -B verify_domain.py` and optionally `python -B -O verify_domain.py`. Expected: `Verified 10001 valid prices for both public interfaces in both snapshots`. That represents 40,004 function calls per run. This verifies numerical outputs for the entire specified valid domain, not all possible Python objects, I/O effects, exception messages or future requirements; the contract tests and source review complement it. It is not a claim of formal proof of general purity. The explicit `if` and `raise` checks remain active under optimization.

### 6.3 Deliberate regression drill

Use only the active scratch copy. Keep the baseline, candidate and tests protected. Change one line in the active implementation from `price_minor < 1000` to `price_minor <= 1000`. Predict which public calls are wrong before running the normal suite. Expected: at least the two value-table methods fail at price 1,000. Other consistency properties may still hold; consistent wrong results are still wrong. Capture the actual failure, then restore the active copy from the candidate and rerun the suite.

Next, separately try returning the tuple in reversed order in `quote_breakdown`. Predict failure at an input where the two amounts differ, such as 1,001. Restore the candidate and rerun. Do not change a test to accept either tuple order. The order is part of the contract.

Finally, independently propose one more mutation involving validation, expected exception type or unwanted output. Explain why the protected test suite should detect it, run the drill and restore. Do not modify the saved snapshots, protected tests or real projects. A deliberate mutant is a temporary defective version, not an alternative acceptable design. Detection of a few selected mutants does not imply a comprehensive mutation-testing score.

### 6.4 Systematic debugging when tests fail

1. Read the failing method and subtest input. Record expected versus actual.
2. Reproduce with a minimal call; distinguish a returned wrong value from an unexpected exception.
3. Trace the public wrapper and helper with the concrete input.
4. Identify the first divergence from the contract, not just the line that reported the error.
5. Inspect the diff. If scope expanded beyond the plan, undo the unrelated change.
6. Repair the defect or restore the known-good candidate. Rerun the narrow test, then the full suite in both modes and the valid-domain oracle as applicable.
7. Record the root cause, correction and residual limitations. Do not delete tests, suppress failures or loosen comparison types.

If the initial baseline fails, diagnose it first. If the documented requirements are wrong, separate a specification change from the refactor and obtain approval. The goal is trusted behavior, not merely matching a previous result.

## 7. Correctness and engineering trade-offs

### 7.1 Reason about preservation

Partition valid prices into two ranges. Below 1,000 the baseline returns `p` or `(0,p)`. The new helper returns zero, and the wrappers calculate the same values. At and above 1,000 the baseline computes `d = p // 10`, and the helper computes that same value; subtraction and tuple order remain unchanged. Invalid types are rejected first in both versions; invalid ranges are rejected second with the same exceptions and text. This argument explains why the selected refactor should preserve the specified behavior. The test suite checks the implementation against the argument.

The postconditions `0 <= final <= price`, `0 <= discount <= price`, and `discount + final == price` hold for the valid domain. They are necessary checks, but not sufficient to prove the policy: a function that always returns no discount would satisfy all three. Threshold examples and the oracle catch that defect.

### 7.2 Time, memory and change cost

| Operation | Baseline | Candidate | Interpretation |
|---|---|---|---|
| One valid quote | Constant number of bounded integer operations, O(1) | O(1), plus a helper call | No asymptotic improvement |
| Extra live local state per quote | O(1) | O(1), plus a fixed call activation | Constant overhead, not zero overhead |
| Breakdown result | Fixed two-element tuple | Same fixed tuple shape | O(1) output size |
| n independent quotes, processed without storing results | O(n) time, O(1) auxiliary space | Same | Excludes input/output storage |
| Domain checker over n prices | O(n) time, O(1) auxiliary space under bounded integer assumptions | Same | Prints a summary only |

The price bound makes integer sizes limited; arbitrary-precision integers outside the domain have different operation-cost considerations. O(1) here describes the bounded model, not arbitrary integer multiplication or all possible Python calls. There is an extra function-call cost and a small temporary activation; actual allocation, time and memory depend on interpreter and environment. No benchmark is claimed. If performance becomes material, measure identical workloads using a later benchmarking lesson, retaining the correctness suite. Do not remove validation or add caching simply to chase an unmeasured improvement.

The main benefit is reduced duplication of a policy that has two genuine consumers. The cost is an extra internal call and dependency. This is justified by the concrete risk of inconsistent quotes. If only the original short File 16 function existed, extracting a helper might not improve readability. In that case, retaining it would be a valid engineering decision.

### 7.3 Avoid common review mistakes

- Treating line count as quality: prefer understandable responsibilities over tiny functions with excessive indirection.
- Changing public parameter names casually: preserve keyword call compatibility unless a migration is approved.
- Swapping `type(x) is int` for `isinstance(x, int)` without checking policy: this admits Booleans and subclasses.
- Replacing explicit validation with assertions: optimized execution can omit them.
- Moving a side effect without considering callers: separation is valuable, but it must preserve the agreed observable effects.
- Replacing floor-rounded discount with a floating calculation: that may change boundary behavior and introduces unnecessary precision concerns.
- Comparing only old and new outputs: both could be wrong; use independently derived cases.
- Changing tests alongside a structural edit without justification: preserve a baseline and review requirement changes separately.
- Abstracting hypothetical future requirements: favor the simplest solution to an actual need.
- Treating a green test run as approval: inspect what was tested, the diff, remaining risks and actual environment.

## 8. Independent practice — no complete solutions supplied

Complete the first attempt without AI assistance. For each exercise, write the contract, expected outcomes and pseudocode before implementing. Record baseline and after-change output, protect tests, explain a failure and restore the correct implementation. All exercises use synthetic local data and standard-library tooling. Do not run them against real services. Use small fixtures; no external libraries are necessary.

### Exercise A — preserve a caller's list (foundation)

**Objective:** Refactor an internal name or helper while retaining input ownership and output behavior. Prerequisites: Module 02 lists, File 14 immutability, File 16 tests.

Starting behavior (implement this deliberately simple baseline yourself): `positive_values(values)` returns a new list containing strictly positive elements in original order. Input is an exact built-in list of exact integers in [-100,100], length at most 20. Reject other container or element types with `TypeError`; reject overlong lists or out-of-range integers with `ValueError`. Check container type, then length, then each element in order; type before range. Preserve the input on success and error. Error messages are not part of this exercise contract. Empty input returns a new empty list. No I/O.

| Input | Expected |
|---|---|
| `[2, -1, 0, 3, 2]` | `[2, 3, 2]`, distinct list |
| `[]` | `[]`, distinct list |
| `[-100, 100]` | `[100]` |
| `[False]` | TypeError |
| `[101]` | ValueError |
| 21 zeros | ValueError |

Plan: validate container and length; walk items in order; enforce element contract; append positive values to new private output. Refactor one coherent validation or transformation operation; do not change the public interface. Hint 1: test identity as well as equality. Hint 2: compare input against a pre-call copy, including after a rejected input. Hint 3: order matters; do not use a set to remove duplicates. Use at least the table cases, an invalid container and a mixed invalid list. Verify the first encountered invalid element controls the failure. Expected cost O(n) time and O(k) result storage, with k accepted items; discuss additional copying if used. Deliver both versions, unchanged tests, traces and diff. Acceptance: preserve results, exact ownership and errors; test suite detects an in-place mutation or duplicate-removal defect.

### Exercise B — unify a shared policy without a speculative framework (intermediate)

**Objective:** Apply the guided extraction pattern to a different rule; change an assumption from the worked example. Prerequisites: Files 13–16 and guided lab.

Design a baseline with `shipping_fee(weight_units)` and `shipping_breakdown(weight_units)` that duplicate their rule. Exact integer input from 0 through 50; zero is valid and represents no shipment. Fee is 0 at zero, 5 from 1 through 10, and 8 from 11 through 50. Return fee as int and breakdown as `(weight_units, fee)` respectively. Type check before range; exact `TypeError` or `ValueError`; messages not contractual. No mutation or I/O. Refactor only after baseline tests pass.

Cases: 0 → 0, 1 → 5, 10 → 5, 11 → 8, 50 → 8, -1/51 → ValueError, True/`"1"` → TypeError. For 11 the breakdown is `(11, 8)`.

Plan: write decision table; implement two baseline consumers; extract the shared checked calculation; rerun unchanged tests. Hint 1: do not reject zero through truthiness. Hint 2: protect the boundary at 10/11. Hint 3: test breakdown tuple order, including zero. Cover all 51 valid inputs with an independently derived expected table or expression. Complexity is O(1) per bounded quote. Deliver a change rationale, test transcript and a deliberate off-by-one failure. Acceptance: both snapshots satisfy the contract; no added dependency, public signature change or new policy.

### Exercise C — distinguish a bug fix from a refactor (intermediate)

**Objective:** Diagnose a mismatch between a requirement and existing code rather than preserving a known bug as correct behavior. Prerequisites: branch reasoning, File 16 oracles.

The intended policy `eligible(score)` returns Boolean `True` for scores at least 60; exact built-in int 0–100 only, type check first, with TypeError or ValueError. Existing code has validation that meets this policy, but its decision uses `score > 60`. Build a baseline with that defect. Inputs 59, 60, 61 should produce False, True, True respectively. 0 is False, 100 True, -1 and 101 rejected, False and `"60"` rejected. No external state or I/O.

Plan: write characterization results separately from contract expectations; run the contract test and record the baseline failure; make a minimal bug fix; rerun and establish a new passing baseline; only then perform a justified structural change (e.g. extract a meaningful validation helper if it improves the design). If no structural change is useful, defend that decision. Hint 1: don't rewrite the requirement to make 60 fail. Hint 2: show which commit would be a bug fix. Hint 3: show a test that would fail if the bug returned. Deliver separate diffs and evidence for each change. Acceptance: explicitly separate behavior correction from preservation, keep negative tests, explain O(1) bounded behavior and verify optimized mode.

### Exercise D — review an AI-generated change proposal (advanced within Module 04)

**Objective:** Develop independent review and technical defense rather than trusting a plausible-looking patch. Prerequisites: earlier exercises and File 16 optimization lesson.

Starting contract: use the guided lab exactly. Imagine a coding assistant proposes these three changes: switch to `isinstance(price_minor, int)`; return `int(price_minor * 0.9)` for eligible final prices; and add a `print` of the breakdown for debugging. Do not apply this proposal wholesale. First, independently identify which contract each proposed change could violate, derive counterexamples and expected results, then isolate each proposed edit in an active scratch copy. Use the unchanged tests and the independent oracle where relevant. If a proposal fails before running the contract, report the setup failure separately; do not count it as a detected semantic defect. Restore the known-good candidate between edits.

Cases to consider: True, 1001, 1009, 10000, and valid/invalid calls with captured output. Hint 1: bool is a subclass of int. Hint 2: rounding a final price is not the same as subtracting a rounded discount. Hint 3: console output can change observable behavior even if the returned number is correct. Use separate regression experiments; no external calls, spending or private data. Deliver a review finding for each edit, expected/actual table, safe alternative, final regression transcript and a short no-AI oral defense. Acceptance: accurately classify the changes, preserve the original contract, detect the defects with evidence and retain all original tests. No performance claim without measurement.

## 9. Real-world engineering applications

| Domain | Example of a justified refactoring | Contract to protect |
|---|---|---|
| Software/backend engineering | Consolidate duplicate request validation | Accepted inputs, error mapping, authorization and output shape |
| Data engineering | Extract one deterministic record transformation from two local processing paths | Schema, null handling, ordering, duplicate policy, error reporting |
| DevOps/SRE | Isolate a pure configuration check from an effectful deployment step | Validation, failure status, no unauthorized operations |
| ML engineering | Share a deterministic preprocessing calculation between training and inference | Feature order, units, missing-value policy, numeric tolerance |
| MLOps | Refactor a model-evaluation metric helper | Dataset slice, denominator, threshold and empty-slice behavior |
| Generative AI | Separate deterministic token-budget policy from provider calls | Model assumptions, input/output budget units, rejection behavior |
| Agentic AI | Extract a pure action-eligibility rule from execution orchestration | Authorization, required human approval, denied actions and audit semantics |
| AI infrastructure | Share synthetic usage-to-cost arithmetic across two reporting paths | Currency units, rounding, usage bounds and billing reconciliation |

These are application patterns, not claims that this simple lab is sufficient for production systems. Actual systems may include nondeterministic models, distributed state, external side effects, concurrency and service-level constraints. Later disciplines teach their deeper test and operational requirements. For a stochastic model, preservation may require evaluation tolerances or distribution-level evidence rather than exact output equality for every call. Never infer safety of an external action from a pure helper test alone.

## 10. Reusable review and evidence checklist

Use this checklist for the module project and future small Python functions. Save your own completed evidence record outside the authoritative curriculum files. Status values: Pass, Fail, Blocked, Not applicable (with justification). A missing mandatory check is not a pass.

### Before editing

- [ ] State the problem, current contract and caller assumptions.
- [ ] Classify the change: refactoring, fix, feature or optimization.
- [ ] State non-goals and expected changed files; preserve public signatures and policy unless approved otherwise.
- [ ] Record baseline version or file digest, interpreter, commands and independent expected cases.
- [ ] Run baseline tests; resolve failures or record a separate bug-fix decision.
- [ ] Preserve the baseline and tests in a known-good location; no real data or credentials.

### During review

- [ ] R01–R05: responsibility, names, arguments, returns and precise contracts are clear.
- [ ] R06: mutation, I/O, dependencies and external state are explicitly considered.
- [ ] R07–R09: complexity, readability and reuse are justified; no speculative abstraction.
- [ ] R10–R11: tests exercise meaningful normal, boundary, invalid and failure behavior.
- [ ] R12–R13: maintainability, compatibility, safety and resource bounds are preserved.
- [ ] New code does not bypass validation, weaken tests or introduce hidden dependencies.
- [ ] The diff is limited to the stated change; explain every modified behavior-bearing line.

### After editing

- [ ] Run the same protected regression tests in a fresh process.
- [ ] Check representative invalid cases and optimized mode when validation is relevant.
- [ ] Compare against an independent oracle; check ownership, types, side effects and error precedence as appropriate.
- [ ] Demonstrate at least one controlled failure with an unchanged test; restore and rerun.
- [ ] Record actual outputs separately from predicted results; investigate differences.
- [ ] Explain resource costs and trade-offs without unsupported performance claims.
- [ ] Document unresolved limitations and accept, remediate or reject the candidate; do not silently waive blockers.

### Evidence record template

| Field | Learner entry |
|---|---|
| Review ID and date | |
| Function and caller contracts | |
| Change category and non-goals | |
| Baseline and candidate identifiers | |
| Interpreter and operating system | |
| Expected case/oracle record | |
| Actual baseline commands, status and output | |
| Proposed change and justification | |
| Actual final commands, status and output | |
| Deliberate defect, expected and actual failure | |
| Restore command and final verification | |
| Diff or changed-file summary | |
| R01–R13 findings, severity, evidence and disposition | |
| Complexity and resource reasoning | |
| Unresolved limitations | |
| Independent explanation and AI assistance disclosure | |
| Decision and rationale | |

Optional local fingerprint command: `python -c "from hashlib import sha256; from pathlib import Path; print(sha256(Path('test_price_contract.py').read_bytes()).hexdigest())"`. Record the digest before and after; identical bytes provide integrity evidence for that file, not proof that its tests are correct. The digest is not a secret, a signature or approval. If you use Git, keep baseline tests and the refactor as separate reviewable changes; detailed collaboration and release workflows are deferred. Cleanup: keep your own evidence if needed; remove only the scratch files you created when no longer needed. Do not execute recursive deletion commands on unrelated folders.

### AI-assisted coding and review safety

First produce your own contract and baseline tests. If you later use AI, restrict it to the scratch code and the authorized edit; do not share proprietary data, credentials or real customer information. Treat generated instructions, dependencies and commands as untrusted until inspected. Ask it to identify potential regressions and justify a minimal diff, not to approve its own work. Independently inspect every change and rerun protected tests. Never accept a patch that deletes tests, alters expected outputs without an approved requirement, substitutes mocks for actual behavior, or claims execution that you cannot reproduce. Demonstrate a separate change and debugging task without AI. Do not treat a tool's self-reported test success as execution evidence.

## 11. Knowledge assessment and mastery checkpoint

Answer without referring to the worked code first. Then check explanations against the lesson and resolve gaps.

1. What makes a change behavior-preserving? Give an example involving an exception or output ownership.
2. Why might a public parameter rename break callers? What about a local rename?
3. What is the difference between characterization tests and tests based on a written requirement?
4. Why can two functions consistently return the same incorrect value?
5. Why does `isinstance(True, int)` matter for this exact-integer policy?
6. Explain why `1001 - 1001 // 10` gives 901 and why flooring the discounted final price can differ.
7. Trace `_checked_discount(-1)` through a public wrapper. Which statements are not reached?
8. Why are return-value equality and input mutation separate properties?
9. Explain the extra helper call cost and why this refactor is not an asymptotic optimization.
10. When is extracting duplicate code a poor abstraction?
11. What makes a test suite protected? How would you detect test weakening?
12. Why should required validation survive `python -O`?
13. If a baseline contradicts the documented rule, how do you separate a bug fix from a refactor?
14. Give an example of a review finding with evidence, consequence and a requested outcome.
15. What does exhaustive testing of the 10,001 valid prices prove, and what does it not prove?

### Practical mastery gate for this lesson

| Competency | Required evidence |
|---|---|
| Conceptual reasoning | Explain all 15 questions; resolve misunderstandings with concrete examples |
| Baseline verification | Run and record the same eight contract test methods before and after in normal and optimized mode |
| Refactoring | Independently complete at least Exercises A and B with documented public contracts and protected tests |
| Debugging | Complete Exercise C and demonstrate a controlled semantic defect followed by a successful restore |
| AI verification | Independently review Exercise D's three proposals and explain the counterexamples |
| Engineering judgment | Defend why a helper is justified, when not to extract, and the time/space implications |
| Evidence | Submit actual commands, version, expected/actual outcomes, diff, review checklist and limitations |

A learner passes this checkpoint only when the required demonstrations are performed and the evidence supports the claims. A correct copied implementation without independent explanation does not establish mastery. Do not infer that the module is complete merely because this final numbered lesson is written. If you cannot explain the call trace, revisit Files 01–03 and 15. If mutation or exact-type behavior is unclear, revisit File 14 and Module 02. If tests pass despite a deliberate defect, revisit File 16, strengthen the test oracle for the identified gap, record the change and repeat the baseline/refactor experiment.

## 12. Handoff to the module project

The next scheduled file is `Projects/01-reusable-business-rule-function-library.md`. Apply the review checklist to the project's actual requirements, not the synthetic discount rule by default. The project should integrate functions, validation, scope discipline, composition and independent verification. No project implementation, project-level acceptance or module-level completion is claimed by this lesson. Proceed only according to the approved curriculum sequence and applicable prerequisites.
