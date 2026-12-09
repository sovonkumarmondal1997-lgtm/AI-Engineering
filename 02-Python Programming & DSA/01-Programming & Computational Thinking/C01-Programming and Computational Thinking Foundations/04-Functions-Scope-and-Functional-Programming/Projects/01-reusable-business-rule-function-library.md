# Project 01 — Reusable Business Rule Function Library

## 1. Project brief and learning contract

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `04-Functions-Scope-and-Functional-Programming/`  
**Location:** `Projects/01-reusable-business-rule-function-library.md`  
**Design position:** 285/309 (category); 18/26 (module).  
**Type:** Module-level independent implementation and verification project.  
**Learner status:** Not attempted / not assessed.

Build a small Python library that calculates synthetic order quotations and applies reusable discount policies to collections of amounts. A caller should be able to reuse the calculation functions without a terminal, a database, a web service or a particular application framework.

This is a **project specification**, not a completed application or a tutorial to copy line by line. You will derive requirements, design the functions, write tests, implement, review, refactor and defend your solution. The expected results and a small test harness are provided to establish a reliable starting point, not to replace independent implementation.

### 1.1 Business problem

An imaginary online supplier needs consistent quotes across a checkout screen, an internal support tool and an offline batch calculation. If each caller reimplements the discount and shipping rules, the implementations may disagree at a threshold or when rounding. A shared library should express the rules once, reject invalid requests predictably and return data without printing it. The presentation layer may display the result separately.

All policies and amounts in this brief are invented for learning. They are not actual commercial prices, taxes, legal requirements, payment calculations or financial advice. No real purchases or transactions are performed.

### 1.2 What you will demonstrate

By the end you must be able to:

- Translate a bounded business requirement into explicit input, output, failure and ownership contracts.
- Define functions with meaningful names, parameters, return values, docstrings and intentional positional-only and keyword-only arguments.
- Use immutable defaults, local variables and captured immutable configuration instead of hidden mutable global state.
- Compose small deterministic functions, pass a function as an argument, and return a configured function from a factory.
- Keep effects at an adapter boundary; preserve caller-owned input and return an independent result.
- Design expected-result tables, trace executions, implement tests and refactor while preserving externally specified behavior.
- Implement and explain a new rule independently, including its boundary cases and limitations.

## 2. Prerequisites and curriculum connections

Complete Module 03 (branching, Boolean expressions, loops and tracing) and all 17 Module 04 lessons before independently attempting the project. Earlier computer, terminal and Python core lessons supply the ability to run local scripts, reason about names and objects, and use integer arithmetic and collections.

| Owning lesson(s) in Module 04 | Application in this project |
|---|---|
| 01–02: definitions, arguments, defaults and docstrings | Public contracts, immutable defaults, returned results |
| 03–05: binding, object sharing, unpacking and parameter kinds | Strict calling conventions; no mutable defaults; unpack quote result |
| 06–07: scope and namespaces | Explicit local state, no hidden mutable globals |
| 08–10: first-class functions, lambda and functional operations | Named callable passed to batch processor; compare with simple loops; no forced lambda/reduce |
| 11–12: closures, captured variables and late binding | Factory creates independent discount policies; reason about capture |
| 13–14: purity, effects, immutability and higher-order functions | Pure computations, unchanged input, trusted callback contract |
| 15: composition and small testable interfaces | Normalize → validate → calculate → assemble → display |
| 16: assertions, tables and edges | Independent oracles, explicit exceptions, optimized-mode validation |
| 17: review and refactoring | Protected baseline, minimal diff, regression checks and defense |

Readiness diagnostic (without AI): explain how a positional-only argument differs from a keyword-only argument; trace `a = [1]; b = a; b.append(2)`; predict a closure returned from a function; explain why `assert` must not enforce external input validity. Write one small function and two tests from memory. If you cannot, revisit the owning lesson before beginning.

**Boundary:** This project does not require OOP design, third-party dependency injection, packaging, databases, networking, async execution, logging infrastructure, NumPy, ML models or deployment. The `unittest.TestCase` class in the test scaffold is just a testing-framework usage pattern already encountered in Module 04, not a requirement to design domain classes. More complete packaging and operational engineering belong to later modules and stage projects.

## 3. Scope and environment

Use CPython 3.12 as the example baseline, or an approved compatible Python 3 version recorded in your evidence. Check the actual interpreter rather than assuming compatibility. Use only the standard library for the mandatory project. A local text editor, terminal and optionally Git suffice. Do not install packages or create cloud resources for the core project. The project fits in an ordinary local Python environment; there is no GPU requirement.

Use a new disposable directory under your own workspace. The original curriculum tree specifies only this Markdown brief and a project navigation README in the module's `Projects/` folder. The following **learner-created workspace** is a proposed minimal structure, not a modification of the original curriculum tree:

```text
business-rule-lab/
├── order_rules.py          # Pure computation and policy factory
├── quote_demo.py           # Presentation adapter and fixed demo
├── test_order_rules.py     # Learner-owned contract and regression tests
└── evidence.md             # Design decisions, commands, results, defense
```

Optional: save baseline and refactored source snapshots in a separate review directory outside this workspace, or use local Git commits. Never overwrite approved curriculum files. No `.env`, API keys, personal data, live systems, paid services or external downloads are necessary. Use only bounded synthetic data. Run tests only against this workspace; do not invoke arbitrary callbacks from strangers. No shell commands constructed from input, `eval`, dynamic code loading or network access.

Before writing code, record your actual Python version:

```text
python --version
```

Use `python3` instead if that is the command for your chosen interpreter; use the same interpreter for all subsequent commands. In Windows, `py -3.12` is an alternative when that version is installed. Commands below assume you are already in the project workspace. No administrator privileges are required.

## 4. Business policy and data contract

### 4.1 Terminology and numeric representation

All monetary fields are **integer minor units** of an imaginary currency. A value of 5000 means 50.00 major units if there are 100 minor units per major unit. The library neither converts currencies nor performs display formatting into major units. Rate fields use basis points: 100 basis points = 1%; 500 basis points = 5%; 10000 basis points = 100%.

All bounds are inclusive. Unless explicitly stated otherwise, numbers must be exact built-in `int` objects (`type(value) is int`): reject `bool`, floats, strings, `None` and integer subclasses. This is a deliberate narrow input contract for learning; do not silently coerce. The library is not a general parser. Wrong type → `TypeError`; correct type but outside its allowed values/range → `ValueError`. Error message wording is not part of the contract, but messages should identify the failing field without exposing unrelated data.

| Field | Accepted input | Meaning |
|---|---|---|
| `unit_price_minor` | exact int, 0–10000 | Price of one item; zero is allowed |
| `quantity` | exact int, 1–100 | Number of items; zero is rejected |
| `tier` | exact built-in str, length ≤32 before normalization | Trim surrounding whitespace, lowercase using `str.lower()`, then require `standard` or `member` |
| `subtotal_minor`, `amount_minor`, `net_minor` | exact int, 0–1000000 | Intermediate or batch amount |
| `threshold_minor` | exact int, 0–1000000 | Minimum amount eligible for a configured discount |
| `rate_bps` | exact int, 0–10000 | Configured percentage in basis points |
| `amounts` | exact built-in list, length 0–100 | Each element is an admitted `amount_minor` |
| `rule` | trusted callable taking one amount | Returns exact int discount between 0 and that amount |

Whitespace-only and empty tier labels are invalid. String subclasses are outside the contract. No missing fields, arbitrary record dictionaries, mixed currencies or negative adjustments. The batch accepts an empty list and preserves order and duplicates.

### 4.2 Rule table (authoritative for this project)

| ID | Rule |
|---|---|
| BR01 | Subtotal = unit price × quantity. |
| BR02 | Standard tier discount = 0 for every admitted subtotal. |
| BR03 | Member tier discount = 0 below subtotal 5000; at or above 5000, discount = floor(subtotal × 500 / 10000). |
| BR04 | Net = subtotal − discount. Shipping = 250 if net is below 3000; otherwise 0. Even a zero-net order incurs 250 shipping in this synthetic policy. |
| BR05 | Total = net + shipping. Shipping is not discounted. |
| BR06 | A configured discount policy uses the supplied inclusive threshold and rate, independently of the tier rules. Below threshold it returns zero; at or above threshold, it returns the rounded-down discount. |
| BR07 | Batch processing returns one discount per input amount in original order, not totals or filtered results. |

Use integer multiplication and floor division for the nonnegative discount calculation; round **the discount**, not the final net. For subtotal 5019, the exact 5% discount is 250.95, so the integer discount is 250 and the net is 4769. Floating-point `round()` is not the specified operation.

### 4.3 Output contracts

`quote_order` returns an immutable four-element tuple of exact integers in the order `(subtotal_minor, discount_minor, shipping_minor, total_minor)`. Do not return a list, dictionary, text, only the total, or include net as a fifth field. `net_minor` is derived locally. The batch function returns a tuple of exact integer discounts. Each valid quote obeys these invariants:

- `0 <= discount <= subtotal <= 1000000`.
- `net = subtotal - discount` and `0 <= net <= subtotal`.
- Shipping is either 250 or 0; it is 250 exactly when net is less than 3000.
- `total = subtotal - discount + shipping` and `0 <= total <= 1000000 + 250` (a conservative bound, not a claimed attainable maximum).
- Standard quotes never receive a discount; member quotes never have a negative net.

The quote has no output side effects. Its caller owns the decision to display, store or further process the result. The tuple is immutable and contains only immutable integer elements.

## 5. Architecture and public interfaces

```text
                          PURE LIBRARY
   raw tier ── normalize_tier ── canonical tier ─┐
   price + qty ── calculate_subtotal ── subtotal ├─ quote_order
                                                │  choose rule
     make_discount_rule ── configured callable ─┘  calculate discount
                                                   compute net
                                      shipping_fee(net) ──┤
                                                           ▼
                                        (subtotal, discount, shipping, total)
                                                           │
                                                           ▼
                                            quote_demo.show_quote (prints)

   amounts + trusted callable ── apply_discount_rule ── tuple of discounts
```

The independent batch path is for reusable configured discount behavior, not for shipping calculations. The main quote function should reuse the policy factory for the member case and use zero for standard; do not duplicate the member arithmetic in the quote function. Private helper names and exact decomposition are yours, provided the public interfaces remain stable.

### 5.1 Required signatures and responsibilities

Use these exact public signatures. Type annotations are helpful and recommended, but must not replace runtime validation. The signatures below are notation (not a complete executable module).

| Function | Responsibility and failure contract |
|---|---|
| `normalize_tier(tier)` | Validate exact string type, length, then normalized value; return canonical string. |
| `calculate_subtotal(unit_price_minor, quantity, /)` | Validate price first (type then range), then quantity (type then range); return product. Both parameters positional-only. |
| `make_discount_rule(threshold_minor=5000, *, rate_bps=500)` | Validate threshold then rate, each type then range; return a callable with a single positional amount argument. It validates amount and returns a discount according to BR06. Captured configuration is immutable; each factory call is independent. |
| `shipping_fee(net_minor)` | Validate type then range; return shipping per BR04. |
| `quote_order(unit_price_minor, quantity, /, *, tier="standard")` | Normalize tier first, calculate subtotal second, choose policy and compute discount, calculate net, call shipping function, return four-tuple. Tier keyword-only, price and quantity positional-only. |
| `apply_discount_rule(amounts, rule)` | Validate exact list type, then length, then callability of rule, then validate **all** list elements in order before first invocation. Apply trusted rule once per element in order; validate each returned discount type then range. Stop and propagate the first callback exception or invalid returned value; no result is returned on failure. Return tuple on success. |
| `show_quote(unit_price_minor, quantity, *, tier="standard")` | In `quote_demo.py`: call quote function, display exactly one success line or one generic invalid-order line as specified below, return integer status. Not part of pure core. |

A binding error raised by Python itself (wrong argument count, positional-only passed by keyword, keyword-only passed positionally) occurs before function body execution. Do not catch these inside the pure library. The specified validation order resolves mixed-invalid cases: e.g. `quote_order(-1, 0, tier=5)` fails on tier type first; `calculate_subtotal(-1, "x")` fails on price range first.

### 5.2 Callable trust and state ownership

The factory returns a closure capturing integer threshold and rate values. Rebinding the caller's original variable after factory creation must not change the configured rule. Do not capture a shared mutable dictionary, use a mutable default, or update a module-level accumulator. Local temporary collections are permitted. The batch must not append to, sort, clear or otherwise mutate the input list. Validate the entire list before invoking any rule, so invalid data does not start a partial batch. A result tuple must not alias mutable input state.

`callable(rule)` checks that an object is callable, not that its signature, return value or purity is correct. The batch's purity and input-preservation guarantee assume the supplied callable honors its contract (does not mutate external state, inspect time/randomness, perform I/O or change inputs) and no concurrent mutation of the input occurs. A valid result type cannot establish purity. A raised callback exception, including a wrong-signature `TypeError`, propagates; earlier callback effects, if any, cannot be rolled back. Do not claim sandboxing or protection from malicious callbacks. Use only trusted local functions in the actual project; a deliberate recording callback in a test is an exception used to observe order and call counts.

### 5.3 Presentation adapter

The fixed local demonstration need not read from `input()`; input enters via ordinary function arguments, keeping parsing outside the core. `show_quote` calls `quote_order` and prints exactly one line to standard output with a trailing newline:

```text
subtotal=5000 discount=250 shipping=0 total=4750
```

This is the expected result for `show_quote(5000, 1, tier="member")`. On a `TypeError` or `ValueError` from quote validation, print `invalid order` and return status `1`; on success return `0`. Limit the exception handler to the core call; printing errors are not invalid-order errors and should propagate. Do not catch every exception. Importing either module must not print or execute the demonstration. Under `if __name__ == "__main__":` call the fixed valid demonstration and exit with its status (e.g., `raise SystemExit(...)`). This is an educational presentation boundary, not an interactive CLI or production error-recovery strategy.

## 6. Expected results — write your oracle before coding

These are specified **expected** outcomes, not a claim that your code has executed. Copy the test IDs into your evidence and derive the results on paper. Add your own independent cases before implementation. Do not calculate expected results by calling the function under test.

### 6.1 Quotation table

All tuples are `(subtotal, discount, shipping, total)` in minor units.

| ID | Price | Quantity | Tier | Expected tuple | Purpose |
|---|---:|---:|---|---|---|
| Q01 | 0 | 1 | standard | `(0, 0, 250, 250)` | Free item, shipping still charged |
| Q02 | 2999 | 1 | standard | `(2999, 0, 250, 3249)` | Just below shipping threshold |
| Q03 | 3000 | 1 | standard | `(3000, 0, 0, 3000)` | Shipping threshold |
| Q04 | 3001 | 1 | standard | `(3001, 0, 0, 3001)` | Just above shipping threshold |
| Q05 | 4999 | 1 | member | `(4999, 0, 0, 4999)` | Just below member threshold |
| Q06 | 5000 | 1 | member | `(5000, 250, 0, 4750)` | At member threshold |
| Q07 | 5001 | 1 | member | `(5001, 250, 0, 4751)` | Just above; rounding |
| Q08 | 5019 | 1 | `" MEMBER "` | `(5019, 250, 0, 4769)` | Normalization and fractional discount |
| Q09 | 2500 | 2 | member | `(5000, 250, 0, 4750)` | Discount on subtotal, not unit price |
| Q10 | 5000 | 1 | standard | `(5000, 0, 0, 5000)` | Standard policy unaffected |
| Q11 | 10000 | 100 | member | `(1000000, 50000, 0, 950000)` | Upper bounds |
| Q12 | 0 | 100 | member | `(0, 0, 250, 250)` | Zero price, max quantity |
| Q13 | 1 | 1 | omitted | `(1, 0, 250, 251)` | Immutable default |
| Q14 | 5020 | 1 | member | `(5020, 251, 0, 4769)` | Discount increases at next rounding step |

Note: under the fixed tier policies, an eligible member order always has net at least 4750, so the shipping threshold is unreachable for an eligible discounted member order. Test `shipping_fee` directly and use a trace to verify that quote code still supplies net rather than subtotal. Do not invent a valid fixed-policy input that distinguishes those values at the shipping threshold. A future policy change would require new expected results, not silently altered tests.

### 6.2 Factory and batch cases

| ID | Operation | Expected |
|---|---|---|
| P01 | Default rule at 4999, 5000, 5019, 5020 | 0, 250, 250, 251 |
| P02 | Rule `(threshold=0, rate=10000)` at 0 and 11 | 0, 11 |
| P03 | Rule `(threshold=0, rate=0)` at 1000000 | 0 |
| P04 | Rule `(threshold=1000000, rate=500)` at 999999 and 1000000 | 0, 50000 |
| P05 | Rule `(threshold=10, rate=2500)` at 9, 10, 11, 12 | 0, 2, 2, 3 |
| P06 | Two independent rules `(10, 2500)` and `(10, 1000)` applied to 12, then first again | 3, 1, 3 |
| P07 | Default rule, `[5000, 0, 5000, 4999, 5020]` | `(250, 0, 250, 0, 251)`; input unchanged |
| P08 | Default rule, `[]` | `()`; zero callback invocations |
| P09 | Rule `(0, 10000)`, list of 100 copies of 1000000 | Tuple of 100 copies of 1000000 |
| P10 | Recording test callable returning 0, `[3, 1, 3]` | `(0, 0, 0)`; call log `[3, 1, 3]` |

In P02–P06, pass `rate_bps` by keyword. For P06, change a caller variable after creating the first policy and confirm it has no effect on the existing closure. P10 deliberately uses a test-only side effect; this tests dispatch, not purity.

### 6.3 Negative and mixed-invalid cases

| ID | Case | Expected |
|---|---|---|
| N01 | Price `True`, `1.0`, `"1"`, `None`, int subclass | `TypeError` for each |
| N02 | Price −1, 10001 | `ValueError` |
| N03 | Quantity 0, 101 | `ValueError` |
| N04 | Quantity `False`, `1.0` | `TypeError` |
| N05 | Tier `None`, string subclass | `TypeError` |
| N06 | Tier `"vip"`, empty, spaces only, 33 spaces | `ValueError` |
| N07 | `quote_order(-1, 0, tier=5)` | `TypeError` (tier checked first) |
| N08 | `calculate_subtotal(-1, "x")` | `ValueError` (price range first) |
| N09 | Threshold −1, 1000001; rate −1, 10001 | `ValueError` for each when other field valid |
| N10 | Threshold `True`; rate `1.0` | `TypeError` |
| N11 | Configured rule called with −1, 1000001, `True` | `ValueError`, `ValueError`, `TypeError` |
| N12 | `shipping_fee(-1)`, `shipping_fee(1000001)`, `shipping_fee(True)` | `ValueError`, `ValueError`, `TypeError` |
| N13 | Batch input tuple `(1, 2)`; list of 101 values | `TypeError`, `ValueError` |
| N14 | Batch rule `42`, even with empty list | `TypeError` |
| N15 | Batch `[1, -1]`, `[1, True]` with recording callable | `ValueError`, `TypeError`; zero calls in both cases |
| N16 | Callable returns `True`, `1.0`, −1 or amount+1 for valid input | `TypeError`, `TypeError`, `ValueError`, `ValueError` respectively |
| N17 | Callable raises a specific `RuntimeError` instance | Same exception propagates; no subsequent invocation |
| N18 | Pass `quantity` by keyword to quote; pass tier positionally; pass rate positionally | Python raises `TypeError` for each |
| N19 | Batch callable accepts two required arguments, input `[1]` | `TypeError` on attempted invocation |
| N20 | `show_quote(1, 0)` | Prints `invalid order\n`, returns 1 |

For N01 and N05, create a minimal built-in subclass in a test using the familiar class syntax only as a fixture (or use a reviewer-provided fixture); no domain OOP design is required. Add tests for tier length exactly 32 where the trimmed label is valid, list subclass rejection, invalid factory input precedence, shipping boundaries, and callback failure on a later item. Record your expected results before running. If your environment does not yet support a particular testing technique, ask for a hint about the test technique rather than the implementation.

## 7. Implementation workflow

### Milestone A — design before implementation (guided)

1. Write a one-paragraph restatement of the problem and non-goals.
2. Copy BR01–BR07 into your own requirements traceability table. Map each to a public function, expected cases and evidence location.
3. Hand-trace Q09: price 2500 × quantity 2 → subtotal 5000 → member eligibility → discount 250 → net 4750 → shipping 0 → total 4750. For Q01, explain why a zero price is allowed yet zero quantity is not.
4. Draw a data-flow diagram with the computation/effect boundary. Document argument binding, return shape, input types and failure order for every public function.
5. Write pseudocode for each function. For batch: decide where to validate collection contents, where to call the rule, and what happens on a callback failure. Do not begin by writing one large function and splitting it at random.

### Milestone B — establish tests (guided then independent)

Use `unittest` as the required minimal tool. The following is a **partial scaffold** for your learner-created `test_order_rules.py`. It will not run successfully until the required functions exist. It does not constitute the full acceptance suite. Expand it with all required cases and your own independently derived expected results.

```python
import unittest

from order_rules import quote_order, make_discount_rule, apply_discount_rule


class OrderRuleTests(unittest.TestCase):
    def test_quote_table(self):
        cases = (
            ("Q02", 2999, 1, "standard", (2999, 0, 250, 3249)),
            ("Q06", 5000, 1, "member", (5000, 250, 0, 4750)),
            ("Q08", 5019, 1, " MEMBER ", (5019, 250, 0, 4769)),
        )
        for case_id, price, quantity, tier, expected in cases:
            with self.subTest(case=case_id):
                actual = quote_order(price, quantity, tier=tier)
                self.assertEqual(actual, expected)
                self.assertIs(type(actual), tuple)
                for value in actual:
                    self.assertIs(type(value), int)

    def test_batch_preserves_inputs(self):
        amounts = [5000, 0, 5000, 4999, 5020]
        before = amounts.copy()
        rule = make_discount_rule()
        expected = (250, 0, 250, 0, 251)
        self.assertEqual(apply_discount_rule(amounts, rule), expected)
        self.assertEqual(apply_discount_rule(amounts, rule), expected)
        self.assertEqual(amounts, before)

    def test_bad_quantity(self):
        with self.assertRaises(ValueError):
            quote_order(100, 0)


if __name__ == "__main__":
    unittest.main()
```

A plain equality assertion does not distinguish `True` from `1`, or `1.0` from `1`; test exact types where contractual. Use `subTest` for table entries, `assertRaises` for failure types, and `assertIs` when exact identity (such as the type object) matters. The scaffold's equality test distinguishes tuple from list but expand exact type checking to every required result. Validate that tests themselves fail against a known incorrect implementation. A missing import is not evidence of a meaningful behavioral failure; once signatures exist, obtain at least one deliberately failing behavior test.

### Milestone C — implement independently

- Start with normalization, subtotal and shipping. Use explicit validation (`if`/`raise`), not `assert`, for all caller input.
- Implement the factory and returned function. Confirm two configured closures coexist and repeat their own behavior. Explain what is captured and why it is stable.
- Implement batch processing using ordinary loops and local temporary storage. Verify a late invalid element causes no callback calls. Do not use a comprehension if it obscures validation order.
- Compose `quote_order`. Reuse the policy factory for member discount and shipping helper for the net. Keep tier selection explicit and readable.
- Implement `show_quote` and the guarded fixed demo. Use tuple unpacking and formatted output, with no output during import. Keep I/O out of `order_rules.py`.
- Test each component before testing the composed public call. Inspect actual values and exception types; if a test fails, diagnose which contract or test is incorrect using the written requirements.

### Milestone D — verify, review, refactor

Run from your project directory:

```text
python -m unittest -v
python -O -m unittest -v
python quote_demo.py
```

Expected: all mandatory tests pass in both modes; the demo prints the Q06 line and exits 0. Record real counts, exit statuses and failures (including subtest failures) rather than inventing expected logs. The optimized run verifies that caller validation does not rely on removable assertions. It is not proof of every other correctness property. Use `python -B` if you want to avoid writing new bytecode caches, noting it does not prevent reading existing caches. When comparing rapidly edited source variants, use fresh temporary directories or remove only known generated caches in the disposable workspace; never remove unrelated files.

Use an independent output-capture test (`contextlib.redirect_stdout` with `io.StringIO`, a standard-library technique), or a child-process test for the demo. Verify import silence in a fresh process, exact output and status for success/failure, and absence of console output from the pure core. Tests should not rely on machine time, network, random state or an external service.

Preserve a known-good baseline of your source and test suite (local commit or read-only copy). Identify one actual readability or duplication improvement, for example extracting a repeated integer validation helper without changing rejection order. State the behavior that must remain unchanged. Refactor only the small relevant change; run the **unchanged** baseline tests on both versions, inspect a diff and add new tests separately if coverage gaps were found. If no extraction improves the design, make a justified small internal naming improvement instead; do not manufacture complexity. Avoid comparing source text as a substitute for behavior. Use code review as a complementary check of architecture, ownership and hidden state.

### Milestone E — independent failure drill

In a disposable copy, introduce each defect independently; leave baseline tests unchanged. Predict which case detects it, run, record the first meaningful failure, restore the source and rerun before introducing the next defect.

| Defect | Expected detector |
|---|---|
| Change member eligibility from inclusive to strict greater-than | Q06/P01 |
| Round final price down instead of rounding discount down | Q07/Q08 or direct factory fractional case |
| Use `isinstance(x, int)` instead of exact-int policy in a numeric guard | N01 or N04, plus an int-subclass fixture |
| Call first rule before validating a later invalid list element | N15 recording test |
| Change tuple order or add console output in the pure core | Output contract and output-capture tests |
| Replace explicit validation with `assert` | Negative tests, optimized-mode run |

Choose at least four of these (including the prevalidation and assertion defects); demonstrate red → restore → green for each. Do not weaken tests, mock the function under test, delete failing cases or use a syntax error as the behavioral defect. If a defect survives, add an independently justified case, preserve old evidence, and retry with the strengthened suite. Some changes are equivalent in a restricted domain; explain if you cannot distinguish one and choose a genuinely observable defect instead.

## 8. Correctness, complexity and engineering trade-offs

Reason from the contract, not just successful runs. For a valid price and quantity, multiplication yields a nonnegative subtotal no larger than 1000000. For an admitted rate between 0 and 10000, the calculated discount cannot exceed its nonnegative amount, so net is nonnegative. The shipping rule then establishes total. The batch has one output for each input on success: after processing `k` validated values, the output prefix has length `k` and matches their discounts in the same order; appending the next checked result preserves that invariant. Empty input produces an empty tuple. If validation fails or a callback raises, the call returns no tuple; effects of an untrusted callable are not reversible.

For the bounded integer and label domains, each scalar function uses constant extra storage and a fixed number of operations (label length is bounded by 32). In general string normalization is linear in label length and Python arbitrary-precision arithmetic costs depend on operand size. For `n` admitted amounts, batch validates all elements, then processes each once and builds a tuple. Time is O(n + sum of callback costs); for constant-cost callbacks, O(n). Extra storage is O(n) for the results/temporary collection, plus callback resources. The explicit cap of 100 protects the educational workload; it does not establish a real-world resource guarantee for arbitrary callback implementations.

Trade-offs to document: explicit guards vs implicit coercion; immutable result tuple vs more descriptive data model (later); separate validation pass vs streaming partial results; named function vs concise lambda; closure vs repeatedly passing policy arguments; small interfaces vs over-abstraction. Passing callables does not automatically improve speed, correctness or purity. No benchmark target is imposed; record only actual measurements if you choose to measure. Do not infer performance gains from line counts.

## 9. Independent assessment — new rule and technical defense

After the base project passes, request an **unseen, bounded rule** from a mentor/reviewer (not an AI-generated answer you already read). The reviewer must specify input types, limits, units, threshold/rounding behavior and output before coding. Example assessment *format*, not the assessed rule: "Implement a new eligibility policy with an inclusive boundary and a deterministic integer result, then pass it into the existing batch interface." The reviewer supplies the actual values, cases and at least one withheld test. Do not reveal withheld inputs to the implementation author. Keep expected results independently derived. If studying alone, use an independently chosen rule from a person or a separately requested prompt that contains requirements only; if no reviewer/holdout is available, complete the self-practice but mark external mastery verification pending.

No AI code generation, autocomplete, copied solution or AI debugging during this assessment. Write the signature, pseudocode and at least a normal, boundary and invalid test before implementing; run your own suite and reviewer tests; explain the output and why the original batch can accept the new callable without changes. An actual contract mismatch or inability to explain the code blocks mastery. Reviewers must evaluate the submitted code, not just a screenshot. Reattempt with a fresh unseen rule after remediation. No need to introduce a new class or framework.

### Technical defense questions

1. Explain why the discount uses integer floor division and demonstrate Q08 on paper.
2. Why does `quote_order(100, quantity=1)` fail? Why is `tier` a keyword-only argument?
3. Show how a function factory returns a callable and identify the captured values. What would go wrong if those values lived in a mutable shared dictionary?
4. Why does batch validate all elements before calling the rule? What cannot be guaranteed if a callback has side effects?
5. Explain why equality alone does not enforce exact integer types.
6. Trace Q09 from input to output and show how the adapter uses the returned tuple.
7. Which tests fail if the threshold changes from inclusive to exclusive? Why does `-O` matter?
8. Show your before/after diff, state what observable behavior was preserved and explain a limitation of your tests.
9. Where would a new pricing policy belong, and what future changes would require revised contracts or tests?
10. Explain why successful synthetic tests do not make this suitable for live financial transactions.

## 10. Deliverables and evidence record

Submit your own workspace files (`order_rules.py`, `quote_demo.py`, `test_order_rules.py`, `evidence.md`), the baseline and refactor diff, and the separate independent-rule evidence when assessed. Include a short run instruction and a concise description of dependencies (standard library only). No packaging or cloud deployment is necessary. Keep original curriculum filenames unchanged.

Use the applicable approved shared exercise, test-plan, code-review and completion-evidence templates if available. The following local record is a proposed fallback layout; it is not a replacement for the approved templates. Leave unknown or unperformed results blank or label them pending.

| Evidence field | Learner record |
|---|---|
| Date, interpreter version, OS, workspace revision | |
| Requirement ID → function → case IDs → actual result | |
| Hand-calculated expected table and execution trace | |
| Normal test command / exit status / test counts | |
| Optimized test command / exit status / test counts | |
| Demo and import-silence output, adapter failure evidence | |
| Input preservation, callback dispatch and closure evidence | |
| Baseline identifier, protected test identifier, diff and rationale | |
| Defect ID / predicted test / observed failure / restoration run | |
| AI usage disclosure (if any), independent review of suggestions | |
| Independent rule specification, new tests and reviewer outcome | |
| Unresolved risks, limitations, remediation and rerun plan | |

The evidence is yours; do not fabricate execution logs or describe a reference implementation as personal work. If AI is used outside the independent assessment, first produce your manual design, record exactly what assistance was accepted, verify every API/claim, inspect the diff and reproduce tests locally. Never submit secrets or private customer information. Do not execute unreviewed AI commands. The learner must be able to implement and debug without AI.

## 11. Acceptance criteria and mastery decision

The following is a proposed project-local binary acceptance rubric aligned with the roadmap; it does not replace the later module `completion-gate.md` or imply that the gate is already approved. All applicable core gates must pass, not an average score.

| Gate | Measurable acceptance evidence | Failure/remediation |
|---|---|---|
| AC01 — Requirements and design | BR01–BR07 mapped to functions and tests; contracts and trace completed | Revisit Modules 01/03 and Lessons 01–05 |
| AC02 — Correct quote | Q01–Q14 exact outputs and types; default and parameter kinds verified | Revisit Lessons 01–05, 15–16 |
| AC03 — Reusable policy | P01–P06 and additional closure/default independence tests pass | Revisit Lessons 06–14 |
| AC04 — Batch semantics | P07–P10 pass; original list unchanged; all invalid inputs prevalidated; failure stops dispatch | Revisit Lessons 03, 08, 13–16 |
| AC05 — Failure contracts | N01–N20 and additional boundary tests pass in normal and optimized modes; no assertions used to enforce caller input | Revisit Lessons 03, 05, 16 |
| AC06 — Effect boundary | Import silent; pure calls silent; exact adapter output and status observed; no hidden mutable global dependency found in review | Revisit Lessons 06, 13, 15 |
| AC07 — Engineering review | Baseline and refactored versions pass unchanged suite; meaningful diff reviewed; at least four chosen behavioral defects detected and restored | Revisit Lesson 17 and Lesson 16 |
| AC08 — Reproducibility and safety | Recorded interpreter, commands, exit codes, bounded synthetic inputs, actual evidence, no secrets/network or unnecessary packages | Repair setup and evidence |
| AC09 — Independent mastery | New rule implemented unaided; reviewer cases checked; technical defense demonstrates reasoning; no unsupported claims | Remediate and repeat with another unseen rule |

A failing critical contract, missing critical test, mutated input, hidden shared state, unsupported proof claim, weakened regression suite, unauthorized action or inability to explain the implementation prevents acceptance. Mark missing evidence as pending. A self-assessed project may satisfy AC01–AC08 but cannot claim externally verified AC09 without an actual reviewer. This brief describes expected behavior only; it is not evidence of a completed learner project, verified deployment or module exit.

## 12. Common mistakes and handoff

| Mistake | Diagnostic and correction |
|---|---|
| Calculate discount on one item rather than subtotal | Trace Q09 and move policy after subtotal calculation. |
| Use 5 instead of 500 basis points | Restate units and check Q06 manually. |
| Use `round` or binary float | Match the explicit discount-floor rule; compare Q08/Q14. |
| Discount shipping or decide eligibility on the net | Review BR03–BR05 and trace intermediate values. |
| Accept `bool` accidentally or coerce strings | Check exact type contracts and N01/N04. |
| Reuse a mutable default or change shared state | Trace two factory calls; snapshot caller inputs. |
| Run callable while validating each item | Use N15 to show why validation must precede dispatch. |
| Return a list or the wrong tuple order | Check types, shape and named unpacking. |
| Combine calculation with `print` | Move presentation to `quote_demo.py`; test import silence. |
| Rewrite tests after a refactor to hide a defect | Restore protected tests and compare with original requirements. |

The same principles apply to feature transformations, validation rules, model-routing policies and billing calculations in later software/data/AI engineering projects. Those systems introduce additional constraints (data contracts, security, concurrency, observability and failure recovery) that this local exercise deliberately does not attempt to solve.

After completing the project, retain your evidence for the Module 04 `completion-gate.md` and future stage projects, particularly the rule-based risk review engine and reusable validation library. Those are separate, more integrated projects; do not copy this toy policy into a real decision system. The next curriculum file, `Projects/README.md`, will index this brief and its prerequisites. No subsequent file or project acceptance is implied by this specification.
