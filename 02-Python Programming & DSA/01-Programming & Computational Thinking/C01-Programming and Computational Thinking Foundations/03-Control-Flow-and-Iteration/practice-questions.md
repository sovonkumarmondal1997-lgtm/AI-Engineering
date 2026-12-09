# Module 03 — Control Flow and Iteration: Practice Questions

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C01-Programming and Computational Thinking Foundations  
**Module:** 03-Control-Flow-and-Iteration  
**Baseline:** Python 3.12; record your actual compatible interpreter.  
**Purpose:** Practise independently and gather evidence for the module exit competency: implement conditions and bounded loops with traceable state.

## 1. How to use this bank

Use the [module README](README.md), the [project directory](Projects/README.md), the [transaction project](Projects/01-transaction-classifier-and-summary.md), and the [completion gate](completion-gate.md). Complete Module 01 computational-thinking work and Module 02 core values/operators before attempting the relevant questions. Study each numbered lesson before its question group. This bank supplements, not replaces, the lesson exercises, project Tasks A–C, or gate transfer assessment. Task D in the project remains optional. Do not count practice completion or supplied test success as independently demonstrated mastery.

There are three progressively demanding kinds of work: explain the mechanism (four concept prompts per lesson); predict and trace (three closed examples); independently diagnose, repair, design and implement (two fault cases and one coding task per lesson). Follow the same sequence in each group, then attempt the integrated exercises. Advanced here means independent integration of current-module skills, not later function, OOP, algorithm or infrastructure curricula.

For each code-reading question, predict stdout exactly, including newlines, values, types and exceptions where relevant. For each loop, record initial state, condition or acquisition, before/after state, branch, counter/accumulator and exit reason; include final false guard when applicable. For expressions, identify evaluated and skipped operands. Never infer consumed input from result alone. Treat each snippet as a separate local script. Code under “Debug and review” may intentionally fail or not terminate. Do not execute the missing-progress original; reason on paper. For syntax failures compile only. For all other code use a trusted scratch workspace, normal Python (not `-O` or `-OO`) and a bounded execution environment. Do not paste code into a production shell or use live data, credentials, external services, or uncontrolled workloads.

For each independent task, write requirements, pseudocode, a decision table where relevant, and expected outputs BEFORE running. Use an ordinary script with variables/loops and print a report; if a result is specified as named fields, use a dictionary with those fields; a single status label means that exact string (unless the question specifies a different report). If wrapping a reusable operation for testing, reuse the minimal function-call pattern shown in the project, not advanced function design. Stipulated well-formed inputs are part of the local task contract; do not invent extra requirements. Test normal, empty where applicable, boundary and invalid cases, nonmutation where required, and independently choose at least one fresh case. Preserve original predictions and explain mismatches. Use a test runner or explicit comparisons; asserts are testing aids, not input validation. Do not weaken tests to match a bug.

During independent attempts close reference implementations, answer material and AI assistants. During guided revision you may consult lesson material and use AI to review your own attempt; log all assistance, verify suggestions and repeat a fresh equivalent task without assistance. If an answer is revealed, mark the attempt assisted and do another fixture. Closed-question answer notes are separate; complete independent implementations are intentionally withheld. Do not use reviewer-side answers to satisfy the independent assessment.

| ID pattern | Activity | Evidence |
|---|---|---|
| Qnn-C01–C04 | Conceptual and technical reasoning | Own explanation, example or truth table |
| Qnn-T01–T03 | Prediction and trace | Pre-run predictions, observed stdout/errors and trace |
| Qnn-D01–D02 | Fault diagnosis and code review | Counterexample, failed check, fix, unchanged rerun |
| Qnn-I01 | Independent implementation | Contract, code, tests, proof/trace, fresh variation |
| X01–X08 | Cross-lesson integration | Project-aligned evidence, transfer and review |

## 2. Lesson-by-lesson question bank

### 1. Conditionals, guards and Boolean logic

**Owning lesson:** [01-conditionals-guards-and-boolean-logic.md](SC01-Conditionals-Boolean-Logic-and-Expressions/01-conditionals-guards-and-boolean-logic.md)

#### Foundation — explain the mechanism

**Q01-C01.** Explain the differences among a Boolean value, a comparison, a truth-value test and a guard. Give a case in which a valid zero is falsy.

**Q01-C02.** Compare `if/elif/else` with two independent `if` statements. When is each correct for a policy with overlapping alerts?

**Q01-C03.** Write the truth table for `not (p and q)` and compare it to `(not p) or (not q)`. Explain how this helps review a rejection condition.

**Q01-C04.** Why should type and missing-value guards precede numeric comparisons? Distinguish `type(x) is int` from `isinstance(x, int)` for a contract excluding Boolean values.

#### Intermediate — predict and trace

**Q01-T01.** Predict each printed label and identify the selected branch.

```python
for amount in [0, 4999, 5000, 9999, 10000]:
    if amount >= 10000:
        print("H")
    elif amount >= 5000:
        print("R")
    else:
        print("A")
```

Record predicted result, execution path and actual result separately.

**Q01-T02.** Predict the two alert lines and final count. Would an exclusive chain preserve the same contract?

```python
used = 95
alerts = 0
if used >= 80:
    print("warning")
    alerts += 1
if used >= 95:
    print("critical")
    alerts += 1
print(alerts)
```

Record predicted result, execution path and actual result separately.

**Q01-T03.** Record type, truth value and branch for each input.

```python
for x in [None, 0, False, 3, "0"]:
    if x is None:
        print("missing")
    elif type(x) is not int:
        print("invalid")
    elif x == 0:
        print("zero")
    else:
        print("other")
```

Record predicted result, execution path and actual result separately.

#### Intermediate to advanced — debug and review

**Q01-D01. Misordered thresholds.** For already validated amounts, use the project’s three bands. Find the smallest failing valid amount and repair the branch ordering. Test all adjacent thresholds.

```python
amount = 10000
if amount >= 5000:
    label = "REVIEW"
elif amount >= 10000:
    label = "HIGH_REVIEW"
else:
    label = "ACCEPT"
print(label)
```

State the violated contract, derive an independent failing expectation, make the smallest defensible correction and retest.

**Q01-D02. Falsey value guard.** Only None represents missing; any other supplied object counts as present. Construct two distinct falsey counterexamples and fix the condition.

```python
x = 0
if not x:
    print("missing")
else:
    print("present")
```

State the violated contract, derive an independent failing expectation, make the smallest defensible correction and retest.

#### Advanced within this module — independent coding

**Q01-I01. Capacity classification.**

An exact integer percentage 0–100 is valid. Classify 0–69 as NORMAL, 70–89 as WARNING, 90–100 as CRITICAL; every other value is INVALID. Process a single supplied value; do not coerce it.

Predict and test -1, 0, 69, 70, 89, 90, 100, 101, True, None, and "90". Produce a decision table, prove disjoint coverage, then change the warning boundary to 75 in a separate copy.

Submit your own source, trace or proof, test results and one changed assumption. Explain the complexity in terms of input size and output storage where applicable. No solution is supplied.

### 2. Short-circuiting, chained comparisons and conditional expressions

**Owning lesson:** [02-short-circuiting-chained-comparisons-and-conditional-expressions.md](SC01-Conditionals-Boolean-Logic-and-Expressions/02-short-circuiting-chained-comparisons-and-conditional-expressions.md)

#### Foundation — explain the mechanism

**Q02-C01.** Explain which operand `and` and `or` return, and why `not` always returns a Boolean.

**Q02-C02.** Compare a chained comparison with the expanded Boolean form; identify the condition under which the expanded form evaluates the middle expression twice.

**Q02-C03.** Explain why a conditional expression evaluates only one result branch. Contrast it with precomputing both candidate values.

**Q02-C04.** Explain precedence of `not`, comparisons, `and` and `or`. Explain why `x or default` is not a missing-only fallback.

#### Intermediate — predict and trace

**Q02-T01.** Predict values and exact types.

```python
for x in [0, 7, None]:
    y = x or 9
    z = x and 5
    print(repr(y), repr(z), type(z).__name__)
```

Record predicted result, execution path and actual result separately.

**Q02-T02.** Predict whether each division is executed and each result.

```python
for d in [0, 2]:
    result = d != 0 and 8 / d > 3
    print(result)
print(0 if True else 1 / 0)
```

Record predicted result, execution path and actual result separately.

**Q02-T03.** Trace both comparisons and the conditional expression.

```python
x = 4
print(1 < x < 4)
print(1 < x <= 4)
print("yes" if not x < 4 and x < 6 else "no")
```

Record predicted result, execution path and actual result separately.

#### Intermediate to advanced — debug and review

**Q02-D01. Default hides valid configuration.** Only None means unset; zero disables processing. Repair and test zero, None, and a positive limit.

```python
limit = 0
actual = limit or 50
print(actual)
```

State the violated contract, derive an independent failing expectation, make the smallest defensible correction and retest.

**Q02-D02. Unsafe order.** Allowed inputs are None or exact integers. Predict the exception, then rewrite the guard so None returns False without attempting comparison.

```python
x = None
print(x > 0 and x is not None)
```

State the violated contract, derive an independent failing expectation, make the smallest defensible correction and retest.

#### Advanced within this module — independent coding

**Q02-I01. Feature admission.**

Input is None or an exact integer, or an invalid object. Output a dictionary with keys `status` and `action`; status MISSING for None, INVALID for non-exact-int or outside 0–50, and VALID for other values. A valid value less than 10 has action LOW; otherwise action STANDARD. Invalid/missing inputs have action None.

Use short-circuiting safely and one readable conditional expression for the valid action. Predict results for None, False, 0, 9, 10, 50, 51 and "9". Show ordinary if/else equivalence, then explain why evaluating an unsafe action first is wrong.

Submit your own source, trace or proof, test results and one changed assumption. Explain the complexity in terms of input size and output storage where applicable. No solution is supplied.

### 3. For loops, while loops and loop control

**Owning lesson:** [03-for-while-loops-and-loop-control.md](SC02-Loops-Iteration-Tools-and-Collection-Predicates/03-for-while-loops-and-loop-control.md)

#### Foundation — explain the mechanism

**Q03-C01.** Explain iterable versus iterator, and what happens when a for loop reaches exhaustion. Why is a list reusable but an exhausted iterator not necessarily reusable?

**Q03-C02.** Distinguish initialization, loop guard, body and progress update. Explain zero-iteration behavior and the initial accumulator identity.

**Q03-C03.** When is a `for` loop preferable to a `while` loop? Give an example where a sentinel and an acquisition limit must both be enforced.

**Q03-C04.** Distinguish processed, accepted and rejected counters; state their relationship after complete traversal of an admitted batch.

#### Intermediate — predict and trace

**Q03-T01.** Fill a trace table with value, count and total after each iteration.

```python
count = 0
total = 0
for x in [3, -2, 0, 4]:
    if x >= 0:
        count += 1
        total += x
    print(x, count, total)
```

Record predicted result, execution path and actual result separately.

**Q03-T02.** Predict guard checks including the final false check.

```python
i = 1
total = 0
while i <= 5:
    total += i
    print(i, total)
    i += 2
print(i, total)
```

Record predicted result, execution path and actual result separately.

**Q03-T03.** Trace attempts, sentinel consumption and stop reason.

```python
commands = iter(["go", "skip", "stop", "go"])
for attempt in range(3):
    command = next(commands, None)
    print(attempt + 1, command)
    if command is None or command == "stop":
        break
print(next(commands, None))
```

Record predicted result, execution path and actual result separately.

#### Intermediate to advanced — debug and review

**Q03-D01. Off-by-one access.** For every list, print each element once. Identify the first failing index, fix, and test empty and singleton lists.

```python
values = [3, 4]
i = 0
while i <= len(values):
    print(values[i])
    i += 1
```

State the violated contract, derive an independent failing expectation, make the smallest defensible correction and retest.

**Q03-D02. Incorrect accumulation.** Expected is the sum, not the final element. Give a counterexample for which the incorrect program accidentally works, and one where it fails.

```python
total = 0
for x in [2, 4, 6]:
    total = x
print(total)
```

State the violated contract, derive an independent failing expectation, make the smallest defensible correction and retest.

#### Advanced within this module — independent coding

**Q03-I01. Bounded measurement summary.**

Admit exact lists of at most 12 items. Each exact integer in 0–20 is valid; other entries are invalid. Return processed, accepted, rejected and total for an admitted list; other envelopes produce only the label INPUT_REJECTED.

Implement for and while variants, test [] and [0,20,21,True,None,4] and lengths 12/13. Trace every update, compare outputs, show nonmutation and explain why both stop.

Submit your own source, trace or proof, test results and one changed assumption. Explain the complexity in terms of input size and output storage where applicable. No solution is supplied.

### 4. Range, enumerate, zip and reversed

**Owning lesson:** [04-range-enumerate-zip-and-reversed.md](SC02-Loops-Iteration-Tools-and-Collection-Predicates/04-range-enumerate-zip-and-reversed.md)

#### Foundation — explain the mechanism

**Q04-C01.** Explain start, exclusive stop and nonzero step in `range`. How do incompatible step signs affect the resulting sequence?

**Q04-C02.** Why does enumerate start change the reported count but not the source index? When should original row numbers be preserved?

**Q04-C03.** Explain ordinary zip truncation versus `strict=True`. Why does a successful strict zip not establish semantic feature/label alignment?

**Q04-C04.** Compare reversed, list reversal and sorting in descending order; describe iterator reuse and the cost of materializing a range.

#### Intermediate — predict and trace

**Q04-T01.** Predict three integer sequences, their lengths and why each stops.

```python
print(list(range(2, 10, 3)))
print(list(range(5, -2, -2)))
print(list(range(2, 5, -1)))
```

Record predicted result, execution path and actual result separately.

**Q04-T02.** Predict row labels, reverse traversal and source list.

```python
items = ["a", "b", "c"]
numbered = list(enumerate(items, start=10))
print(list(reversed(numbered)))
print(items)
```

Record predicted result, execution path and actual result separately.

**Q04-T03.** Predict each line and the exception after the available pair.

```python
pairs = zip(["a", "b"], [1], strict=True)
print(next(pairs))
print(next(pairs))
```

Record predicted result, execution path and actual result separately.

#### Intermediate to advanced — debug and review

**Q04-D01. Truncated alignment.** Require exactly one score per ID. Explain why a partial result is not a successful report and add a length check before publishing output.

```python
ids = ["A", "B"]
scores = [9]
print(list(zip(ids, scores)))
```

State the violated contract, derive an independent failing expectation, make the smallest defensible correction and retest.

**Q04-D02. Reverse counter error.** The required output pairs each item with its original one-based source position in reverse order. Repair without mutating rows.

```python
rows = ["a", "b", "c"]
print(list(enumerate(reversed(rows), start=1)))
```

State the violated contract, derive an independent failing expectation, make the smallest defensible correction and retest.

#### Advanced within this module — independent coding

**Q04-I01. Feature-label audit.**

Two exact lists of at most 10 records contain `(id, integer_value)` tuples. For this task fixtures contain well-formed tuples and exact ASCII string IDs; values are exact integers. Require equal lengths, equal corresponding IDs and unique IDs; empty lists are allowed. Output a dictionary `{"status": "ALIGNED", "rows": ...}` whose rows are reversed `(original_position,id,feature,label)` tuples with one-based original positions; otherwise only `{"status": "REJECTED"}`.

Test [], mismatched lengths, same-length reordered IDs, duplicates, and a 3-row aligned batch. Use zip strict and enumerate; stage before publishing; show both sources unchanged.

Submit your own source, trace or proof, test results and one changed assumption. Explain the complexity in terms of input size and output storage where applicable. No solution is supplied.

### 5. Nested loops, break, continue, pass and loop else

**Owning lesson:** [05-nested-loops-break-continue-pass-and-loop-else.md](SC02-Loops-Iteration-Tools-and-Collection-Predicates/05-nested-loops-break-continue-pass-and-loop-else.md)

#### Foundation — explain the mechanism

**Q05-C01.** Which loop does break exit in a nested loop? Describe two ways to stop an entire nested search without advanced function design.

**Q05-C02.** Compare pass with continue. Explain how continue before a while-loop update can cause missing progress.

**Q05-C03.** When does loop else run? Discuss empty input, exhaustion, break and an uncaught exception.

**Q05-C04.** Derive counts for a rectangular r by c traversal, a ragged grid and pairwise comparisons with i < j. Explain why nested loops need not always be quadratic.

#### Intermediate — predict and trace

**Q05-T01.** Predict row visits and matches; trace inner break scope.

```python
for row_no, row in enumerate([[1, 7, 7], [7], []], 1):
    for x in row:
        print(row_no, x)
        if x == 7:
            break
    else:
        print("missing", row_no)
```

Record predicted result, execution path and actual result separately.

**Q05-T02.** Predict the printed lines and whether loop else executes.

```python
for x in [0, 1, 2]:
    if x == 0:
        continue
    if x == 1:
        pass
    print(x)
else:
    print("done")
```

Record predicted result, execution path and actual result separately.

**Q05-T03.** Compute the iteration count algebraically before predicting output.

```python
count = 0
for i in range(4):
    for j in range(i + 1, 4):
        count += 1
        print(i, j)
print(count)
```

Record predicted result, execution path and actual result separately.

#### Intermediate to advanced — debug and review

**Q05-D01. Incorrect global exit.** Print only the first global matching coordinate or NOT_FOUND once. Repair using a flag or nested loop else; test empty grids and repeated matches.

```python
grid = [[7], [7]]
for i, row in enumerate(grid):
    for j, value in enumerate(row):
        if value == 7:
            print(i, j)
            break
```

State the violated contract, derive an independent failing expectation, make the smallest defensible correction and retest.

**Q05-D02. Missing progress (do not run this original).** Trace on paper only. Explain why it never reaches the update. Repair to advance once per iteration and test using a finite trace or a bounded timeout.

```python
i = 0
while i < 3:
    if i == 0:
        continue
    i += 1
```

State the violated contract, derive an independent failing expectation, make the smallest defensible correction and retest.

#### Advanced within this module — independent coding

**Q05-I01. Grouped scan.**

Given a list of at most five rows, each a list of at most five exact integers, find the first occurrence of 8 in row-major order. Inputs are stipulated well-formed for this task. Return a dictionary with `coordinate` (zero-based tuple or None) and `examined` (number of examined cells, including the first match).

Implement both flag-based and loop-else approaches. Test [], [[],[]], [[8,8],[8]], [[1],[2,8]] and a no-match grid. Prove the bound and compare counts. Then independently adapt to return first match per row.

Submit your own source, trace or proof, test results and one changed assumption. Explain the complexity in terms of input size and output storage where applicable. No solution is supplied.

### 6. Any, all and sorted in control flow

**Owning lesson:** [06-any-all-and-sorted-in-control-flow.md](SC02-Loops-Iteration-Tools-and-Collection-Predicates/06-any-all-and-sorted-in-control-flow.md)

#### Foundation — explain the mechanism

**Q06-C01.** Explain existential and universal conditions using `any` and `all`. Why are their results on an empty iterable different?

**Q06-C02.** Compare `all(values)` with `all(type(v) is int for v in values)`. What happens when a valid value is zero?

**Q06-C03.** Explain lazy generator evaluation versus list materialization; how can `any` or `all` leave an iterator partly consumed?

**Q06-C04.** What is stable sorting? Compare sorted and list.sort, including output, source mutation, tie ordering and cost. Why is sorted not a predicate?

#### Intermediate — predict and trace

**Q06-T01.** Predict exact truth values for empty, zero and mixed inputs.

```python
for values in [[], [0], [0, 2], [1, 2]]:
    print(any(values), all(values))
```

Record predicted result, execution path and actual result separately.

**Q06-T02.** Trace the iterator consumption and remaining values.

```python
it = iter([0, 0, 3, 4])
print(any(it))
print(list(it))
it = iter([1, 0, 2])
print(all(it))
print(list(it))
```

Record predicted result, execution path and actual result separately.

**Q06-T03.** Predict stable reverse sort and original order. The supplied key callable is only a tool, not a function-design exercise.

```python
rows = [(2, "A"), (1, "B"), (2, "C")]
print(sorted(rows, key=lambda row: row[0], reverse=True))
print(rows)
```

Record predicted result, execution path and actual result separately.

#### Intermediate to advanced — debug and review

**Q06-D01. Vacuous acceptance.** A batch must be nonempty and each item an exact int 0–10. Repair; test empty, valid zero, bool and invalid suffix.

```python
scores = []
if all(type(s) is int and 0 <= s <= 10 for s in scores):
    print("ready")
```

State the violated contract, derive an independent failing expectation, make the smallest defensible correction and retest.

**Q06-D02. Sorting mistaken for validation.** Require nondecreasing original order; empty lists are allowed. Repair by comparing against a sorted copy or checking adjacent pairs; explain cost and nonmutation.

```python
values = [3, 1, 2]
if sorted(values):
    print("already sorted")
```

State the violated contract, derive an independent failing expectation, make the smallest defensible correction and retest.

#### Advanced within this module — independent coding

**Q06-I01. Order admission and deterministic reporting.**

Input is an exact list of at most ten dictionaries; each has exactly `"id"` and `"amount"` keys, exact ASCII alphanumeric nonempty string id (max 8), and exact int amount 0–99. Reject empty, invalid rows and duplicate IDs. For accepted batch return IDs in ascending order; otherwise return REJECTED.

Use any/all with an explicit empty guard; validate shape before indexing. Test empty, zero, missing field, duplicate, Boolean amount and permutations of three valid records. Explain stability versus deterministic order and prove input unchanged.

Submit your own source, trace or proof, test results and one changed assumption. Explain the complexity in terms of input size and output storage where applicable. No solution is supplied.

### 7. Structural pattern matching

**Owning lesson:** [07-structural-pattern-matching.md](SC03-Pattern-Matching-and-Assignment-Expressions/07-structural-pattern-matching.md)

#### Foundation — explain the mechanism

**Q07-C01.** Explain subject evaluation, ordered case selection and guard evaluation. Distinguish structural matching from a series of arbitrary Boolean conditions.

**Q07-C02.** Compare literal, capture, wildcard and qualified value patterns. Why does an unqualified constant-like name generally capture rather than compare?

**Q07-C03.** Explain sequence patterns, starred capture and why strings are not matched as sequence patterns. Describe mapping patterns and extra-key behavior.

**Q07-C04.** Explain OR and AS patterns, guard failure, and why an `int()` class pattern may include bool. Identify the minimum Python version for match.

#### Intermediate — predict and trace

**Q07-T01.** Predict the selected branch for each record; include the effect of extra keys.

```python
for event in [{"kind": "sale", "amount": 5, "extra": 1}, {"kind": "sale"}, {"kind": "sale", "amount": True}]:
    match event:
        case {"kind": "sale", "amount": n} if type(n) is int:
            print("sale", n)
        case _:
            print("reject")
```

Record predicted result, execution path and actual result separately.

**Q07-T02.** Predict captures and nonmatches.

```python
for command in [["read", 2, 3], ("read",), "read", ["write", 1]]:
    match command:
        case ["read", *items]:
            print(items)
        case _:
            print("other")
```

Record predicted result, execution path and actual result separately.

**Q07-T03.** Trace ordered cases and AS binding.

```python
for command in ["start", "stop", "reset", "other"]:
    match command:
        case ("start" | "stop") as action:
            print("control", action)
        case "reset":
            print("reset")
        case _:
            print("unknown")
```

Record predicted result, execution path and actual result separately.

#### Intermediate to advanced — debug and review

**Q07-D01. Capture instead of constant (compile only).** Predict whether compilation succeeds. Repair so LIMIT is compared, not rebound, and other values reach fallback.

```python
LIMIT = 5
match 3:
    case LIMIT:
        print("match")
    case _:
        print("other")
```

State the violated contract, derive an independent failing expectation, make the smallest defensible correction and retest.

**Q07-D02. Incomplete mapping validation.** Contract requires exact dict, exactly two keys and exact int amount 0–100. Repair and test bool, extra key, missing key and both numeric boundaries.

```python
event = {"kind": "sale", "amount": True, "extra": 2}
match event:
    case {"kind": "sale", "amount": int()}:
        print("valid")
    case _:
        print("invalid")
```

State the violated contract, derive an independent failing expectation, make the smallest defensible correction and retest.

#### Advanced within this module — independent coding

**Q07-I01. Command dispatcher.**

An exact built-in dict is allowed. Accept exactly {"kind":"ping"} as PONG or exactly {"kind":"sample","value":n} with exact int n 0–20 as LOW for 0–9 and HIGH for 10–20; otherwise INVALID.

Use match, captures, guard and wildcard. Test unknown kinds, missing/extra keys, bool, zero, 9, 10, 20, 21 and non-dict. Compare with if/elif in a separate version and explain when match improves readability.

Submit your own source, trace or proof, test results and one changed assumption. Explain the complexity in terms of input size and output storage where applicable. No solution is supplied.

### 8. Assignment expressions and walrus operator

**Owning lesson:** [08-assignment-expressions-and-walrus-operator.md](SC03-Pattern-Matching-and-Assignment-Expressions/08-assignment-expressions-and-walrus-operator.md)

#### Foundation — explain the mechanism

**Q08-C01.** Compare `=`, `==` and `:=`. Explain name binding, expression result and why assigning to a subscript with walrus is invalid.

**Q08-C02.** Explain how `if (n := len(items)) > 2` differs from `if n := len(items) > 2`. What does each bind?

**Q08-C03.** Explain skipped binding under short-circuiting and how a previous binding can become stale. Describe an important comprehension restriction.

**Q08-C04.** Explain blank line versus EOF, and why a capacity guard must be evaluated before another acquisition. State the minimum Python version for assignment expressions.

#### Intermediate — predict and trace

**Q08-T01.** Predict bound values and their types.

```python
items = [1, 2, 3]
if (n := len(items)) > 2:
    print(n, type(n).__name__)
if flag := len(items) > 2:
    print(flag, type(flag).__name__)
```

Record predicted result, execution path and actual result separately.

**Q08-T02.** Predict whether x is rebound.

```python
x = 99
print(False and (x := 2))
print(x)
print(True and (x := 0))
print(x)
```

Record predicted result, execution path and actual result separately.

**Q08-T03.** Trace acquisition and remaining item.

```python
source = iter(["0", "go", "", "late"])
count = 0
while count < 4 and (line := next(source, None)) not in (None, ""):
    count += 1
    print(line)
print(count, next(source, None))
```

Record predicted result, execution path and actual result separately.

#### Intermediate to advanced — debug and review

**Q08-D01. Acquisition before capacity.** At most two items may be acquired, not merely processed. Repair and test remaining source content. Use a distinct sentinel if None can be data.

```python
source = iter(["a", "b", "c"])
count = 0
while (line := next(source, None)) is not None and count < 2:
    count += 1
print(count, next(source, None))
```

State the violated contract, derive an independent failing expectation, make the smallest defensible correction and retest.

**Q08-D02. Invalid assignment target (compile only).** Explain the syntax error. Rewrite using ordinary assignment and an explicit condition. Do not replace it with an equality comparison.

```python
items = [1]
if (items[0] := 2):
    print(items)
```

State the violated contract, derive an independent failing expectation, make the smallest defensible correction and retest.

#### Advanced within this module — independent coding

**Q08-I01. Bounded token acquisition.**

A supplied iterator yields strings; None is reserved exclusively for exhaustion via next(..., None). Acquire at most 3 tokens. Blank string stops immediately and counts as acquired; exhaustion does not. Every other token (including "0" and whitespace) is appended unchanged. Report tokens, acquired and status BLANK, EOF or LIMIT. On reaching capacity with nonblank third token, LIMIT wins without further acquisition.

Implement explicit assignment and walrus variants; test [], [""], ["0"," ","x","late"], ["x",""] and ["x","y",""] using fresh iterators. Verify remaining source and compare reports; explain why count of stored tokens can differ from acquired.

Submit your own source, trace or proof, test results and one changed assumption. Explain the complexity in terms of input size and output storage where applicable. No solution is supplied.

### 9. Loop termination, invariants and basic trace tests

**Owning lesson:** [09-loop-termination-invariants-and-basic-trace-tests.md](SC04-Loop-Correctness-and-Trace-Testing/09-loop-termination-invariants-and-basic-trace-tests.md)

#### Foundation — explain the mechanism

**Q09-C01.** Define precondition, postcondition, invariant and variant. Explain how partial correctness differs from total correctness.

**Q09-C02.** For a positive counter, state an invariant about the processed prefix and prove establishment, preservation and use at normal exit.

**Q09-C03.** Explain why a nonnegative integer variant must strictly decrease on each continuing iteration; why merely being bounded below is insufficient.

**Q09-C04.** Compare end-output tests, trace-state checks and mathematical proof. Explain why assertions cannot replace validation or prove correctness for all inputs by themselves.

#### Intermediate — predict and trace

**Q09-T01.** Record i, count and remaining both before and after each iteration.

```python
values = [0, 3, -1, 2]
i = 0
count = 0
print(i, count, len(values) - i)
while i < len(values):
    if values[i] > 0:
        count += 1
    i += 1
    print(i, count, len(values) - i)
```

Record predicted result, execution path and actual result separately.

**Q09-T02.** Trace normal exit and early exit separately; identify the suffix not inspected.

```python
values = [1, 2, -1, 9]
seen = 0
for value in values:
    seen += 1
    if value < 0:
        break
else:
    print("complete")
print(seen, len(values) - seen)
```

Record predicted result, execution path and actual result separately.

**Q09-T03.** Predict progress values and final result. Propose an integer variant for this step size.

```python
remaining = 7
steps = 0
while remaining > 0:
    remaining = max(0, remaining - 3)
    steps += 1
    print(remaining)
print(steps)
```

Record predicted result, execution path and actual result separately.

#### Intermediate to advanced — debug and review

**Q09-D01. Skipping the final element.** Count every positive integer. Derive a minimal counterexample, repair and prove the final guard plus invariant gives the required postcondition.

```python
values = [0, 2]
i = 0
count = 0
while i < len(values) - 1:
    if values[i] > 0:
        count += 1
    i += 1
print(count)
```

State the violated contract, derive an independent failing expectation, make the smallest defensible correction and retest.

**Q09-D02. Incorrect trace despite correct total.** Trace contract: initial (0,0) and after each element (number processed, positive count). Repair the trace, not just the total; test empty and singleton.

```python
values = [1, 0]
count = 0
trace = []
for i, x in enumerate(values):
    if x > 0:
        count += 1
    trace.append((i, count))
print(count, trace)
```

State the violated contract, derive an independent failing expectation, make the smallest defensible correction and retest.

#### Advanced within this module — independent coding

**Q09-I01. Nonnegative count and trace.**

Admit an exact list of at most 20 exact integers from -10 to 10; reject an invalid envelope or any invalid element before counting with only `{"status": "REJECTED"}`. For admitted input count values >= 0. Return a dictionary with keys `count` and `trace`, where trace is a list of tuples `(i,count,n-i)` at initial and every completed step.

Predict [] and [-1,0,2,-3], all/none, invalid True, and max length 20. Implement indexed while, state and prove invariant and variant, test a deliberate >= to > mutation with unchanged expectations, then restore.

Submit your own source, trace or proof, test results and one changed assumption. Explain the complexity in terms of input size and output storage where applicable. No solution is supplied.

## 3. Integrated module practice — independent challenges

These are practice exercises, not new curriculum projects or replacements for G01–G08 in the completion gate. Use the authoritative baseline project contract exactly where referenced; any explicitly changed rules belong to a separate exercise copy. Preserve original project source and tests. Use synthetic data only.

### X01 — Transaction classification and reconciliation (closed trace)

Use the existing project contract: admitted list up to 1,000; exact dictionary with exactly `transaction_id` and `amount_minor`; valid IDs are nonempty ASCII alphanumeric strings of at most 16 characters, case-sensitive; exact int in 0–100,000; 5,000 and 10,000 thresholds; repeated IDs count as separate occurrences. Use row error precedence ROW_TYPE → ROW_SCHEMA → ID_INVALID → AMOUNT_TYPE → AMOUNT_RANGE. All valid bands count toward `accepted_count`.

```python
transactions = [
    {"transaction_id": "A1", "amount_minor": 0},
    {"transaction_id": "A1", "amount_minor": 4999},
    {"transaction_id": "B2", "amount_minor": 5000},
    {"transaction_id": "C3", "amount_minor": 10000},
    {"transaction_id": "", "amount_minor": -1},
    {"transaction_id": "D4", "amount_minor": True},
    {"transaction_id": "E5"},
    {"transaction_id": "F6", "amount_minor": 100000},
]
```

Without opening the reference implementation, derive each row tuple `(position, label, reason, amount_minor)`, each category count/total and the complete admitted-report dictionary. Draw a table of prefix counts and amounts from i=0 to i=8. Reconcile counts, row positions, category counts and sums. Only then run your independent implementation and compare. This is a new fixture, not the demonstration fixture or the baseline 38 scenarios.

### X02 — Counterexamples to weak tests

Imagine a classifier that labels all valid transactions ACCEPT but still counts accepted/rejected correctly and sums every valid amount correctly. Construct the shortest admitted batch that reveals the defect. Write two assertions: one that would incorrectly pass for the faulty result and another that correctly fails. Explain why grand-total reconciliation is necessary but not sufficient. Test your counterexample on a disposable mutant, restore the original and run unchanged expectations.

### X03 — Fresh transaction policy (independent transfer)

In a scratch implementation use exactly the project schema, ID rules, error precedence, batch limit and report shape. Change only the valid amount maximum to 60,000, the middle threshold to 4,000 and the high threshold to 15,000. Keep empty admitted and preserve duplicate occurrences. Derive expected outcomes for -1, 0, 3,999, 4,000, 4,001, 14,999, 15,000, 15,001, 60,000 and 60,001 plus bool, missing key and simultaneous invalid ID/amount. Include a mixed batch of at least six rows. Do not replace the baseline project or its tests. Prove exactly one category per valid occurrence and reconciliation for the prefix. This variation differs from required project Task B; completing it does not waive Task B.

### X04 — Bounded input and acquisition instrumentation

Use an iterator over synthetic exact strings; `None` marks exhaustion and is not data. At most four successful acquisitions are allowed. A token `"END"` stops acquisition and is counted as acquired but not processed. Every other string is processed: `"0"` is valid, `""` invalid, all other strings valid. If capacity is reached before a sentinel or observed exhaustion, status LIMIT; sentinel takes precedence over capacity if it is the fourth acquired item. EOF means `next` returned None before capacity. Output a dictionary with `status`, `acquired`, `valid`, `invalid` and `processed` where processed=valid+invalid. Preserve source order. Produce traces for empty, sentinel first, sentinel fourth, capacity with extra tail and a stream containing empty and zero. Compare ordinary assignment with a walrus loop, and verify next unconsumed value using independent fresh iterators. Explain why EOF on a full four-token stream must not be probed. Do not require real keyboard input.

### X05 — Data-quality review of a proposed refactor

A teammate replaces explicit `type(value) is int and 0 <= value <= 100` by `bool(value)`, an empty-batch rejection plus `all(...)` by `all(...)` alone, and strict zip alignment by default zip. Their tests include only nonempty equal-length positive-valued examples. Review each change independently: identify contract differences, choose a smallest counterexample for each, predict observed vs required behavior, and write a review comment explaining severity and a concrete verification request. Explain why equal length does not prove semantic alignment. Do not merge until correctness is demonstrated; no actual repository is involved.

### X06 — Mathematical cost and construct selection

A reporting batch has r groups with lengths c1, ..., cr. Derive full-traversal element visits, per-group overhead and worst-case first-match search visits, including empty groups. Compare with a rectangular traversal and a scan of all distinct unordered pairs of n records. Explain when using `any` with a lazy predicate reduces work and when materializing every result is necessary. Compare sorting before a first-match scan with scanning in original order under an order-sensitive contract. Give a concrete small fixture and trace; discuss auxiliary versus output space and bounded-cost assumptions. No benchmarking claim is required.

### X07 — Failure evidence and restoration

Choose a previously completed implementation and a fault that does not merely crash every input (e.g. a one-step threshold shift or a trace checkpoint omission). Save the original, derive a fixed expectation independently, mutate only the disposable implementation, record the failing comparison and earliest divergent state, repair and rerun the original suite. If you previously mispredicted any practice question, preserve the incorrect prediction and explain why it was wrong; otherwise choose a plausible incorrect mental model, derive a counterexample and identify the assumption. Propose a fresh fixture to demonstrate recovery without AI. Do not run nonterminating code without a bound; paper-only analysis is sufficient for such a fault.

### X08 — Independent technical defense and next-stage readiness

In your own words and without an answer script, defend a completed solution: requirements, branch priority, data validity, choice of loop, progress argument, initial and final invariants, test quality, nonmutation, determinism, expected failure and recovery, complexity and limitations. Explain why match or walrus need not be used just to demonstrate knowledge, why one-pass aggregation is preferable to repeated scans for this contract, and how you might later separate validation/classification/reporting into reusable functions without implementing the later lesson now. Distinguish synthetic rule reporting from ML inference, payment authorization and production financial systems. An assessor may request a fresh variant with comparable scope. If self-assessing, mark reviewer approval pending when required.

## 4. Evidence, assessment and remediation

Complete the practice cycle per lesson. For conceptual questions, a correct explanation plus a concrete example/counterexample is stronger evidence than a memorized definition. For trace questions, a correct final output without evaluation order or state reasoning is incomplete. For debugging, retain failure and repair evidence. For independent coding, correctness requires matching the task contract, handling its relevant negative/boundary cases, proving progress and being able to defend the code without assistance.

Use the mandatory criteria and non-compensatory scores in [completion-gate.md](completion-gate.md): 0 incorrect or not demonstrated, 1 incomplete or assisted, 2 independently correct and evidence-verified. This bank adds no aggregate passing score; all mandatory gate areas and hard vetoes still apply. Practice completion is not a formal pass. Project A–C and the gate's separate telemetry transfer assessment remain mandatory; this bank's X03/X04 are extra practice. Keep the learner assessment distinct from author verification. If shared approved standards or governance records are unavailable, document the gap; use this as provisional evidence only.

### Evidence record (copy for each attempt)

```text
Question ID / source lesson:
Attempt number and date:
Environment / python --version:
Mode (guided / independent / assisted / self-assessed):
Contract and input fixture:
Prediction before execution:
Expected path / initial state / transition / final state:
Actual command and exit status:
Observed result or exception:
First difference and explanation:
Counterexample / unchanged test:
Repair and rerun evidence:
Fresh variation and independently predicted result:
Complexity / limits / safety:
Assistance disclosure and reviewer (if applicable):
Competency score (provisional until verified):
Next remediation action:
```

| Observed gap | Return to | Reassessment evidence |
|---|---|---|
| Overlapping bands, falsey missing values | 01–02 | Fresh decision table, boundary and skipped evaluation trace |
| Skipped elements, invalid index, unbounded input | 03–04 | Empty/singleton and maximum-capacity trace; exact consumed elements |
| Wrong break scope, incorrect else | 05 | Empty/no-match and repeated-match grids |
| Empty all, truncation, unstable assumptions | 04 and 06 | Empty and mismatch fixtures, tie/order/nonmutation check |
| Bare-name capture, wrong shape/guard | 07 | Compile check and fresh invalid structure |
| Walrus precedence or extra read | 08 | Bound value type and acquisition trace |
| Correct total but wrong prefix or no progress | 09 | Invariant, variant, fault-catching trace |
| Incomplete report or unverifiable evidence | Project and gate | Independent expected report, unchanged suite, defense and fresh variant |

Do not advance simply because time elapsed or the entire question bank was read. When ready, return to the completion gate with actual evidence and address all unresolved mandatory requirements. The module-specific roadmap is a separate scheduled document; consult `roadmap-Control-Flow-and-Iteration.md` when available. Subsequent Module 04 develops reusable functions and scope; do not use its advanced topics as prerequisites for this bank.
