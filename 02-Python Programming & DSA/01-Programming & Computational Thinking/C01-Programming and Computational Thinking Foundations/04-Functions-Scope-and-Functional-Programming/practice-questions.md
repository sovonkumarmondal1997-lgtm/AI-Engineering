# Module 04 — Practice Questions: Functions, Scope and Functional Programming

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `04-Functions-Scope-and-Functional-Programming/`  
**File:** `practice-questions.md` (module root)  
**Position:** 291/309 category; 24/26 module.

## 1. Purpose and assessment conditions

Practice writing small functions with explicit interfaces, binding and independent tests. This bank is formative preparation for the [completion gate](completion-gate.md), not a replacement for it or for the [independent project](Projects/01-reusable-business-rule-function-library.md). Study in the original subcategory order shown in [the module README](README.md). Begin with Module 03 branch and loop skills plus Module 01 decomposition and Module 02 types, collections, mutability and interpreter basics. Revisit prerequisite lessons if a prediction cannot be justified.

Use CPython 3.12 or a curriculum-approved compatible version; record the actual interpreter and OS. Work in a separate local scratch directory. All input is synthetic and bounded. Required work uses the standard library only; no network, credentials, external callbacks, package installation or privileged commands. Run each trace in a separate script; a deliberate exception is an expected observation, not an instruction to suppress it. Save your own source and tests separately. Never alter the curriculum or project tests to fit a result.

### How to use the questions

1. For each group, answer **A** in your own words (beginner); predict and draw the trace for **B** before running (intermediate); implement **C** independently (advanced within this module). Advanced here does not imply OOP, advanced packaging or production deployment.
2. For each coding task, write the contract, assumptions, pseudocode, expected normal/edge/failure outcomes and ownership requirements before code. Where a task explicitly assumes admitted inputs, validation outside that domain is not required; do not claim it handles invalid inputs. Where a task specifies rejection, verify exception class and precedence if relevant. Use `unittest` assertion methods for repeatable checks.
3. Compare actual outputs with predictions. Record disagreements, root cause and correction. Run fresh variations, not just copied examples. In formative mode, consult documentation or AI only after a manual attempt and disclose assistance. In independent mode, disable AI generation/autocomplete/debugging, collaboration and access to solutions; use the tools permitted by the completion gate.
4. After the lesson groups, complete the integrated exercises and a fresh reviewer-issued variant. Published exercises are not private holdouts. A reviewer must choose an unseen variant and keep its tests private until permitted. Do not label self-checks as independent reviewer approval.

**No solutions are embedded in this question bank.** Examples in B are programs to analyze, not answer keys to C. Do not consult the separate author review when attempting traces independently; it contains trace verification evidence. The project acceptance gates AC01–AC09 and module gates MG01–MG08 remain defined by their own documents; this bank creates no alternative pass route.

## 2. Lesson-aligned progressive question bank

There are 17 groups with three numbered questions each (51 prompts). A question may have several related subparts; track the full question rather than counting each subpart as a separate assessment. The order is deliberate: 01–05, 06–07, 11–12, 08–10, 13–17.

### SC01 — Function Definitions, Arguments and Call Contracts

#### Lesson 01 — Functions, parameters and return values

**Q01A — Explain (beginner).** Distinguish a definition, a call, a parameter and an argument. Explain why displaying a value does not return it to the caller. What happens when execution reaches the end of a function without return?

**Q01B — Predict and trace (intermediate).** Predict each line and the value bound to result; trace control transfer.

```python
def measure(units):
    print(units + 1)

result = measure(4)
print(result)
```

**Q01C — Implement or repair (advanced).** Implement `rectangle_area(width, height)` for exact integer dimensions 0..20, assuming admitted inputs. Return the product without printing. Check (3, 7), (0, 5), (20, 20); independently derive the values before running.

**Evidence:** written prediction, actual trace/error, explanation, independent code and tests, one changed input/assumption with its expected and observed outcome.

#### Lesson 02 — Function arguments, defaults and docstrings

**Q02A — Explain (beginner).** Explain definition-time evaluation of defaults, omitted vs explicitly supplied arguments, and the purpose of a docstring. Does a docstring enforce a contract?

**Q02B — Predict and trace (intermediate).** Draw the binding table for all three calls and identify the default and explicit values.

```python
def charge(units, rate=3):
    """Return a charge in whole synthetic credits."""
    return units * rate

print(charge(5), charge(5, 0), charge(rate=2, units=4))
```

**Q02C — Implement or repair (advanced).** Write `repeat_label(label, times=2)` for a string and exact integer 0..5, assuming admitted inputs. Return a string and document units/domain, empty case and absence of I/O. Test omitted, explicit zero and maximum repetitions.

**Evidence:** written prediction, actual trace/error, explanation, independent code and tests, one changed input/assumption with its expected and observed outcome.

#### Lesson 03 — Argument binding, object sharing and mutable defaults

**Q03A — Explain (beginner).** Explain mutation versus rebinding and why a mutable default can persist across calls. Is Python passing a copy of every argument?

**Q03B — Predict and trace (intermediate).** Draw names, the default list and its contents after each call. Explain why a snapshot at the first call differs from inspecting first later.

```python
def collect(value, items=[]):
    items.append(value)
    return items

first = collect(2)
second = collect(4)
print(first, second, first is second)
```

**Q03C — Implement or repair (advanced).** Repair collect so omitted lists are independent and explicitly supplied lists are not mutated (return a new list). Preserve the append order. Test omitted twice, explicit empty and explicit nonempty input; verify identities and original contents. Use None as a sentinel; document that None means omitted.

**Evidence:** written prediction, actual trace/error, explanation, independent code and tests, one changed input/assumption with its expected and observed outcome.

#### Lesson 04 — args, kwargs and call-site unpacking

**Q04A — Explain (beginner).** Contrast parameter packing with call-site unpacking. What data structures represent positional extras and keyword extras? Why can duplicate keyword binding fail even with **kwargs?

**Q04B — Predict and trace (intermediate).** Predict the binding and types; separately try inspect_call(3, **{"first": 9}) and predict the exception class.

```python
def inspect_call(first, *rest, **options):
    print(first, rest, options)

inspect_call(*[3, 5, 7], **{"mode": "fast"})
```

**Q04C — Implement or repair (advanced).** Write `sum_units(*values, scale=1)` for exact integer values 0..10 (at most 8) and exact integer scale 0..5, assuming admitted inputs. Sum then scale; empty sum is zero. Test unpacking a tuple, keyword scale and no values; explain why arbitrary keyword options are not needed.

**Evidence:** written prediction, actual trace/error, explanation, independent code and tests, one changed input/assumption with its expected and observed outcome.

#### Lesson 05 — Positional-only and keyword-only argument design

**Q05A — Explain (beginner).** Describe / and * in a signature. Explain how parameter kinds prevent ambiguous or incompatible calls and why changing an existing signature is not automatically refactoring.

**Q05B — Predict and trace (intermediate).** Classify parameter kinds; separately predict fee(amount=7), fee(7, 3), fee(7, rate=2, **{"rate": 3}).

```python
def fee(amount, /, *, rate=2):
    return amount * rate

print(fee(7), fee(7, rate=3))
```

**Q05C — Implement or repair (advanced).** Implement `capacity_cost(units, /, *, unit_cost=4)` for admitted exact nonnegative integers at most 20. Return cost, document signature, test valid default and explicit calls and three rejected call forms with TypeError. No need to parse exception text.

**Evidence:** written prediction, actual trace/error, explanation, independent code and tests, one changed input/assumption with its expected and observed outcome.

### SC02 — Scope, Namespaces, Closures and Binding

#### Lesson 06 — Scope, lifetime and global state

**Q06A — Explain (beginner).** Explain local name scope versus object lifetime. Describe how a mutable module-level accumulator can contaminate successive requests. Why does an object not necessarily disappear at return?

**Q06B — Predict and trace (intermediate).** Trace module total before and after each evaluation. Identify the hidden dependency and observable state change.

```python
total = 0

def add(amount):
    global total
    total += amount
    return total

print(add(3), add(3), total)
```

**Q06C — Implement or repair (advanced).** Replace the stateful interface with `next_total(current, amount)` for admitted integers 0..20. Return current + amount; no global state. Simulate two independent workflows and prove repeated equal inputs return equal results.

**Evidence:** written prediction, actual trace/error, explanation, independent code and tests, one changed input/assumption with its expected and observed outcome.

#### Lesson 07 — LEGB, namespaces and name resolution

**Q07A — Explain (beginner).** Explain ordinary local, enclosing, global and built-in lookup. Why can an assignment later in a function cause a read earlier in that function to fail? Explain why LEGB is a simplified model, not a universal description of all Python scopes.

**Q07B — Predict and trace (intermediate).** Draw the enclosing scopes. In a separate script with rate=2, define bad() to print(rate) then assign rate=5; predict its error when called.

```python
rate = 2

def outer():
    rate = 4
    def inner(value):
        return value * rate
    return inner(3)

print(outer(), rate)
```

**Q07C — Implement or repair (advanced).** Repair the separate bad example using an explicit parameter and returned value, with no print in the calculation. Implement `scaled(value, rate)` with admitted integers -5..5; verify against different rates and explain why global rebinding does not affect it.

**Evidence:** written prediction, actual trace/error, explanation, independent code and tests, one changed input/assumption with its expected and observed outcome.

#### Lesson 11 — Closures and captured variables

**Q11A — Explain (beginner).** Define free variable and closure in ordinary nested-function contexts. Explain how retained bindings can outlive the outer invocation. Contrast storing an immutable configuration with capturing a mutable list.

**Q11B — Predict and trace (intermediate).** Trace both factory invocations and explain which binding each callable accesses.

```python
def make_shift(offset):
    def shift(value):
        return value + offset
    return shift

left = make_shift(-2)
right = make_shift(5)
print(left(10), right(10), left(10))
```

**Q11C — Implement or repair (advanced).** Implement `make_cap(limit)` returning a function that returns the smaller of a value and limit. Assume exact integer limit/value 0..50. Create two caps; verify values immediately below, at and above each cap and repeated independent calls.

**Evidence:** written prediction, actual trace/error, explanation, independent code and tests, one changed input/assumption with its expected and observed outcome.

#### Lesson 12 — nonlocal and late binding

**Q12A — Explain (beginner).** Compare global and nonlocal rebinding, including their target scopes. Explain why callbacks created in a loop can read the final captured binding rather than the value at creation time.

**Q12B — Predict and trace (intermediate).** Predict the list, then show when each closure reads step. Contrast the result with an explicit default capture or separate factory.

```python
def build():
    rules = []
    for step in (1, 3, 5):
        rules.append(lambda x: x * step)
    return rules

print([rule(2) for rule in build()])
```

**Q12C — Implement or repair (advanced).** Repair build without sharing a changing loop binding; preserve the callable interface accepting one required value. Independently implement a counter factory using nonlocal (starts at 0, increments by 1 per call); verify two independent counters and explain why the counter is deliberately stateful.

**Evidence:** written prediction, actual trace/error, explanation, independent code and tests, one changed input/assumption with its expected and observed outcome.

### SC03 — First-Class Functions and Functional Operations

#### Lesson 08 — First-class functions and callables

**Q08A — Explain (beginner).** Explain a function object versus the result of calling it. What is a callable? Why is calling a callback during argument construction different from passing its reference?

**Q08B — Predict and trace (intermediate).** Trace evaluation and explain what apply(double(6), 6) would attempt in a separate call.

```python
def double(x):
    return x * 2

def apply(rule, value):
    return rule(value)

chosen = double
print(callable(chosen), apply(chosen, 6))
```

**Q08C — Implement or repair (advanced).** Write `transform_pair(left, right, rule)` accepting a trusted pure unary integer function; return a two-item tuple of transformed values in order. Supply two named rules (increment and square); test zero, negative and positive admitted inputs -5..5. Explain the trusted-callback assumption.

**Evidence:** written prediction, actual trace/error, explanation, independent code and tests, one changed input/assumption with its expected and observed outcome.

#### Lesson 09 — Lambda expressions and readability

**Q09A — Explain (beginner).** Describe lambda expression syntax, implicit return and the expression-only body. Compare an anonymous one-expression callback with a named function containing documented validation.

**Q09B — Predict and trace (intermediate).** Trace each key and tie order. Explain why the original list is not reordered by sorted.

```python
records = [("a", 4), ("b", 2), ("c", 4)]
print(sorted(records, key=lambda row: row[1]))
```

**Q09C — Implement or repair (advanced).** Write equivalent named and lambda key functions for sorting pairs of label and integer score in descending score order. Keep ties in original order. Test empty input and ties, check original unchanged; justify which form is clearer and when a complex key deserves a named function.

**Evidence:** written prediction, actual trace/error, explanation, independent code and tests, one changed input/assumption with its expected and observed outcome.

#### Lesson 10 — Map, filter, reduce and sorting keys

**Q10A — Explain (beginner).** Distinguish transformation, selection, reduction and ordering. Explain the one-pass behavior of map/filter iterators and why reduce needs an initializer to define an empty-input result.

**Q10B — Predict and trace (intermediate).** Trace each selected and transformed item, iterator consumption and the empty reduction.

```python
from functools import reduce

values = [3, -2, 1, 0]
selected = filter(lambda x: x > 0, values)
mapped = map(lambda x: x * 2, selected)
print(list(mapped))
print(list(mapped))
print(reduce(lambda a, b: a + b, [], 0))
```

**Q10C — Implement or repair (advanced).** For a list of at most 8 integers -10..10, return the sum of squares of positive values. Implement a loop and a map/filter/reduce version with initializer; compare independently calculated results for [], [-2,0], [2,-3,4] and [10]. Compare readability and O(n) traversal under bounded arithmetic.

**Evidence:** written prediction, actual trace/error, explanation, independent code and tests, one changed input/assumption with its expected and observed outcome.

### SC04 — Pure Functions, Composition and Design Verification

#### Lesson 13 — Pure functions and side effects

**Q13A — Explain (beginner).** Distinguish determinism from absence of observable side effects. Explain why reading mutable global configuration or printing can violate a pure computation contract. Is local temporary mutation necessarily externally visible?

**Q13B — Predict and trace (intermediate).** Predict stdout in order and both return values. Identify the effect even though return values agree.

```python
def calculate(units):
    print("calculating")
    return units * 3

print(calculate(2), calculate(2))
```

**Q13C — Implement or repair (advanced).** Design `calculate_units(units, rate)` for admitted nonnegative exact integers at most 20, with no I/O, and `display_units(units, rate)` that prints the result once. Use captured stdout or a manual observation to verify the pure core is silent and the adapter prints the agreed value. Test repeat and zero.

**Evidence:** written prediction, actual trace/error, explanation, independent code and tests, one changed input/assumption with its expected and observed outcome.

#### Lesson 14 — Immutability and higher-order functions

**Q14A — Explain (beginner).** Explain shallow copy, immutable container versus deeply immutable contents, and input ownership. Does accepting a callable guarantee purity? Discuss the O(n) reference-copy cost of a new list of n items.

**Q14B — Predict and trace (intermediate).** Draw the two outer objects and shared inner objects; predict the state changes.

```python
original = [[1], [2]]
copied = original.copy()
copied[0].append(9)
print(original, copied, original is copied, original[0] is copied[0])
```

**Q14C — Implement or repair (advanced).** Implement `map_amounts(amounts, rule)` for an exact list of at most 8 exact integers 0..20 and trusted pure unary callable returning an integer. Assume admitted inputs for this question. Return a tuple, preserve input, order and repeated-call equality; test empty and two policies. Explain why a tuple containing mutable objects would not guarantee deep immutability.

**Evidence:** written prediction, actual trace/error, explanation, independent code and tests, one changed input/assumption with its expected and observed outcome.

#### Lesson 15 — Function composition and small testable interfaces

**Q15A — Explain (beginner).** Define composition and intermediate contracts. Explain why validation must precede a calculation that assumes validated data. Distinguish a cohesive function from needless fragmentation.

**Q15B — Predict and trace (intermediate).** Trace the intermediate value; predict score(" GOLD ") in a separate call.

```python
def normalize(label):
    return label.strip().lower()

def score(label):
    if label == "gold":
        return 3
    if label == "basic":
        return 1
    raise ValueError("unknown tier")

print(score(normalize(" GOLD ")))
```

**Q15C — Implement or repair (advanced).** Implement normalize → validate → calculate for synthetic tiers basic=2 and plus=5; exact string input length <=20, normalized using strip/lower. Wrong type TypeError, too long or unknown ValueError. Calculate credits = tier rate * admitted exact units 0..10. Test helpers and composed calls, including wrong tier and whitespace. No I/O; do not change File 18 policies.

**Evidence:** written prediction, actual trace/error, explanation, independent code and tests, one changed input/assumption with its expected and observed outcome.

#### Lesson 16 — Assertions, table-driven examples and edge cases

**Q16A — Explain (beginner).** Distinguish internal invariants, caller validation and test oracles. Explain why assert statements may vanish under -O and why expected results must not be computed by calling the function under test.

**Q16B — Predict and trace (intermediate).** Predict normal and optimized outcomes including exit/error class. This snippet is intentionally defective; execute only locally.

```python
def accepted(value):
    assert value >= 0
    return value

print(accepted(-1))
```

**Q16C — Implement or repair (advanced).** Implement `credit_fee(amount)` for exact integer 0..100 (bool rejected). Return 0 below 20, 3 at or above 20. Wrong type TypeError; out of range ValueError. Write independent expected values for -1,0,19,20,21,100,101,True,20.0; test with unittest in normal and optimized mode. Inject an off-by-one defect in a copy, then restore.

**Evidence:** written prediction, actual trace/error, explanation, independent code and tests, one changed input/assumption with its expected and observed outcome.

#### Lesson 17 — Function design review and refactoring

**Q17A — Explain (beginner).** Define observable behavior and behavior-preserving refactoring. Explain the need for an unchanged baseline test suite and why test deletion or a broad mock cannot establish correctness.

**Q17B — Predict and trace (intermediate).** Trace calculations and identify shared logic versus differing policy; explain which public signatures and outputs must remain stable.

```python
def standard_total(n):
    return n * 3 + 2

def express_total(n):
    return n * 3 + 5

print(standard_total(4), express_total(4))
```

**Q17C — Implement or repair (advanced).** For admitted exact integers 0..20, document the two interfaces, write protected tests, extract a small shared helper without changing signatures or outputs, run the same tests on baseline and refactor, and inspect the diff. Inject a wrong fee in a scratch copy and restore. Explain why no performance claim follows solely from less duplication.

**Evidence:** written prediction, actual trace/error, explanation, independent code and tests, one changed input/assumption with its expected and observed outcome.

## 3. Integrated engineering challenges (advanced within Module 04)

These four additional prompts combine multiple lessons. They are deliberately different from File 18; their synthetic rates and contracts do not amend that project. No complete implementation or solution is provided.

### I01 — Pure processing-fee library

A fictional data-processing service charges whole synthetic credits. Define these interfaces (do not introduce classes or external packages):

- `normalize_plan(label, /)`: exact string, at most 20 characters before normalization; strip and lowercase; accept only `small` and `large`. Wrong type raises TypeError; excessive length or unknown label raises ValueError.
- `make_fee_rule(rate, /, *, free_units=0)`: exact integers rate in 0..10 and free_units in 0..5. Validate rate first (type then range), then free_units (type then range). Return a callable accepting exact integer units 0..20; wrong type TypeError, out of range ValueError. It returns `max(0, units - free_units) * rate` as whole credits. Boolean values are not exact integers. The policy retains independent immutable configuration.
- `quote_units(label, units, /)`: normalize label first, then validate units through the configured policy. `small` uses rate 2/free_units 1; `large` uses rate 3/free_units 2. Return the integer charge; no output or mutable global dependency.
- `show_quote(label, units, /)`: call the core and print `credits=<integer>` once on success, return None. On validation failure propagate the same exception class without printing. Do not catch arbitrary exceptions.

Tasks: draw the pipeline, state each contract and justify validation order. Derive a table **before coding** for small with 0,1,2,20 units, large with 0,1,2,3,20, whitespace/case variant, both unknown label and invalid units, label length 21, bool, float and -1/21 units. Include rate/free_units lower and upper bounds, wrong types, two independently configured closures and repeated calls. Write tests for each function and integrated behavior, exact output and no core output. Run normal and optimized unittest. Explain why all arithmetic is integer-exact in this domain, and why one bounded quote has constant-sized work. Extend on paper to a list of n requests; discuss time and result-space growth without claiming measured speed.

### I02 — Trusted callback batch and ownership

Implement `batch_fees(values, rule, /)` for an exact list of at most 8 exact integers 0..20. Validate outer type, then length, then elements left-to-right (type before range); wrong type TypeError, out of range or excess length ValueError. After prevalidation, require callable(rule), otherwise TypeError. Assume callable inputs are trusted pure unary functions with no mutation of inputs or ambient state. Invoke once per value in original order; result must be an exact integer in 0..200 (type then range, TypeError/ValueError respectively). Return tuple, empty yields empty tuple for a callable. Propagate callback exceptions, stop dispatch immediately on first failure, do not return partial results. No I/O or caller-list mutation by the processor. Do not claim rollback of callback effects; purity is a contract, not something callable() proves.

Tasks: manually trace a list [0,1,3] using I01's small policy; write expected results first. Test empty with valid and invalid callable, late invalid element, oversized list, both wrong element and non-callable, bool output, out-of-range output and callback raising a deliberate RuntimeError. Use a local recording test double only to observe dispatch order/count; it is intentionally effectful test instrumentation, not a production pure callback. Verify no dispatch before full input validation, no calls after failure, unchanged original and repeated equality with pure policy. Compare a loop with a map approach: which makes ordered validation and failure contracts clearest? Under bounded callback cost, reason about O(n) time and O(n) result storage, not a guarantee for arbitrary callback complexity.

### I03 — Review a defective change and protect regression tests

The intended contract is `adjusted(amount)` for an exact integer 0..100, returns amount minus 2 when amount >=10, otherwise amount. Wrong type TypeError and out-of-range ValueError. No I/O. Consider this candidate (deliberately flawed):

```python
def adjusted(amount):
    assert isinstance(amount, int)
    assert 0 <= amount <= 100
    if amount > 10:
        print("discount")
        return amount - 2
    return amount
```

Without AI, identify violations and construct a minimal counterexample for each (include optimized execution). Do not treat removing output or changing the threshold as behavior-preserving refactoring of the defective baseline: these are bug fixes against the specification. Write protected requirement-based tests first, observe red, fix code and observe green in both modes. Then perform a separate small refactor of the corrected baseline, run the same tests and compare observable behavior. Preserve baseline source and test identity. Review the diff for unintended API changes, test weakening, extra dependencies or speculative abstraction. Record failure counts and actual results, not expected results disguised as observations.

### I04 — Technical defense and transfer to future OOP

Choose either your own I01/I02 code or your File 18 implementation. Without changing its contract, explain a real name-binding trace, ownership, a failure path, the effect boundary and one trade-off. Replace one hidden configuration dependency (if present) with explicit input, or explain how your existing implementation already avoids it. On paper compare passing policy configuration explicitly with a closure retaining configuration. What future design problem might motivate bundling behavior and state? Do **not** implement classes, inheritance or object protocols; those belong to later OOP study. Ask a reviewer to specify a genuinely new small rule with input/output domain, units and errors; derive expected outputs, implement unaided, test and defend. Public I01–I03 and project examples cannot be reused as the unseen rule. If no reviewer is available, record self-practice and keep independent acceptance pending.

## 4. Review and evidence

| Practice area | Evidence to retain | Completion-gate relationship (not automatic credit) |
|---|---|---|
| Q01–Q17 A/B/C in study order | Explanations, hand predictions, traces, source and meaningful tests for each lesson | MG02 / E02 |
| I01, I02 | Contract, decomposition, state and callback traces, negative and boundary checks | MG02, MG05 practice; not a substitute for AC01–AC09 |
| I03 | Protected baseline/test identities, red/green logs, diff and review | MG04 / E05 practice |
| I04 | Defense notes, independent conditions, fresh reviewer-selected variation | MG05–MG06 / E06–E07, pending actual reviewer |
| All work | Environment, observed results, disclosures, gap log and reruns | MG07–MG08 / E01, E08 |

For actual project acceptance use the [project brief](Projects/01-reusable-business-rule-function-library.md) and [project navigation](Projects/README.md). For targeted remediation consult [function/OOP gap practice](functions-and-oop-gap-practice-review.md) and [gap diagnosis](functions-and-oop-gap-review.md) when available. Their exact contents must be checked when approved; this question bank does not assume they have been completed or redefine them.

Example commands after writing your own test file(s) in the scratch workspace:

```text
python --version
python -m unittest -v
python -O -m unittest -v
```

Inspect discovered tests, subtests, exit status and skips. Zero discovered tests does not satisfy testing. Run the trace snippets as separate local scripts in normal mode and use `python -O your_trace_file.py` for Q16B and relevant deliberate assertion failures. Replace the placeholder with your actual file. Record expected versus observed stdout, error class and state; do not rely on exact version-specific exception text.

### Per-question record (copy into your own evidence file)

```text
Question ID / attempt / date:
Mode (formative / independent) and assistance disclosure:
Interpreter / OS / workspace and revision:
Contract and assumptions:
Prediction and independent expected results (written before execution):
Actual output / state / error / test count / exit status:
Artifact path or identifier:
Mismatch, cause, correction and fresh variation:
Status (Pass / Fail / Pending) and reviewer if actually assessed:
Next action:
```

For self-review, mark Pass only if the explanation, prediction or corrected reasoning, requested implementation and tests satisfy the stated requirements. Fail when a critical contract or test is wrong; Pending when evidence is incomplete or reviewer assessment required. Do not average away a failed mandatory competency. Retain failed attempts and explain the cause. A clean test run alone does not prove the expected results are correct or all behavior covered. Revisit owning lessons, perform a different variation and rerun affected checks. Apply the separate completion gate to the module, not a question-bank completion percentage.

## 5. Next learning step

After practice, independent implementation and reviewer assessment, consult [completion-gate.md](completion-gate.md) for the actual module exit requirements. The next learning module covers collection processing and algorithmic habits, but progression remains subject to the applicable gate and curriculum approval. No OOP mastery, stage completion or production readiness is claimed by completing these prompts.
