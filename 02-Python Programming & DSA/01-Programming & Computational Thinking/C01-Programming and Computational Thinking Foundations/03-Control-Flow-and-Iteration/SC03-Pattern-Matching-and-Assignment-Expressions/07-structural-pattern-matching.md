# 07 — Structural Pattern Matching

**Module:** `03-Control-Flow-and-Iteration/`  
**Subcategory:** `SC03-Pattern-Matching-and-Assignment-Expressions/`  
**Level:** Beginner → independent foundational programming  
**Suggested study time:** 3–4 hours plus independent practice and remediation.

## 1. Purpose, prerequisites and learning outcomes

Suppose a program receives three kinds of transaction events: a sale with an amount, a refund with an amount, and a heartbeat indicating that a component is alive. They are represented as Python dictionaries. A decision depends on both the event's kind and the presence and validity of its fields. With ordinary conditionals you can inspect the keys and values yourself. Structural pattern matching gives you another way to express the shapes you recognize, extract their relevant parts, and choose an appropriate branch.

A **structure** is the arrangement of the components of a value. A dictionary with keys `kind` and `amount`, a list of two coordinates, and a tuple containing a status and a message have different structures. A **pattern** describes a recognizable structure or value. **Matching** attempts to fit a subject to a pattern; it may also bind names to parts of that subject. A **guard** is a further condition that must be satisfied after a pattern succeeds before its branch can be chosen.

Pattern matching is not regular expression matching, fuzzy text similarity, machine learning classification, or automatic data validation. It is deterministic program control flow for ordinary well-behaved values and conditions. Unlike a chain of comparisons on a single scalar, it can inspect multiple parts of a value without requiring you to write every extraction operation explicitly. It is not necessarily faster than `if` and it does not automatically validate every field.

By the end, you should independently be able to:

- Explain why structural matching differs from `if`/`elif` and from traditional switch constructs.
- Predict the subject, case evaluation order, successful bindings, guard result and selected block.
- Use literal, capture, wildcard, sequence, mapping, OR, AS and qualified value patterns.
- Distinguish a pattern from a normal Python expression and avoid accidental captures.
- Handle overlapping cases, unknown shapes, missing keys, extra keys and unexpected types.
- Apply exact-type checks where Boolean values must not be accepted as integers.
- Design, test and defend a small event dispatcher with a clearly stated contract.
- Explain the relevant execution and allocation costs without inventing performance guarantees.

### 1.1 Prerequisite diagnostic

Review Module 02's dictionaries, membership, tuples, lists, equality, identity, truthiness and object references. Revisit [File 01](../SC01-Conditionals-Boolean-Logic-and-Expressions/01-conditionals-guards-and-boolean-logic.md), [File 02](../SC01-Conditionals-Boolean-Logic-and-Expressions/02-short-circuiting-chained-comparisons-and-conditional-expressions.md), and [File 06](../SC02-Loops-Iteration-Tools-and-Collection-Predicates/06-any-all-and-sorted-in-control-flow.md).

Before reading the solutions, predict the results of `"amount" in {"amount": None}`, `True == 1`, `type(True) is int`, and `len([1, 2])`. Expected results: `True`, `True`, `False`, and `2`. If the first answer surprises you, revise dictionary membership. If the second and third answers seem contradictory, revisit equality versus exact type identity. This distinction becomes important for safe numeric matching.

### 1.2 Safe learning environment

Use Python 3.12 as the lesson baseline, or a supported compatible interpreter. Structural matching was introduced in Python 3.10; interpreters earlier than 3.10 cannot parse this syntax. Record `python --version` (or `python3 --version`) before executing. Use a disposable local directory and synthetic data only. There are no external dependencies, credentials, network connections or external actions. Save each complete `python` code block into its own file and run it with `python example.py`, except where the lab explicitly says to append a test block. Output blocks labelled `text` are expected results, not observations from your machine. Predict first, execute second, and record differences. The small helper functions are previews for repeatable testing; systematic function design is Module 04.

## 2. The execution model: subject, case, guard and body

The `match` statement evaluates a subject expression and tries case clauses in order. A case is eligible when its pattern succeeds and its optional guard is truthy. The first eligible case executes; other case bodies are skipped. If no case qualifies, execution continues after the statement. There is no automatic fall-through and no requirement for `break` to leave a case. A `break` appearing in a case inside a loop instead controls that enclosing loop, according to the ordinary loop rules.

### 2.1 Basic syntax and first-match behavior

Conceptual form (not executable code):

```text
match SUBJECT_EXPRESSION:
    case PATTERN_1 if CONDITION:
        BODY_1
    case PATTERN_2:
        BODY_2
    case _:
        FALLBACK_BODY
```

Indent the case clauses one level below `match`, and their bodies a further level. The colon terminates a case header. A `match` is a statement, not an expression that returns a value. It may assign a result inside each case or call code from the selected body. `match` and `case` are soft keywords: recognized as keywords in their particular grammatical context but not reserved everywhere as identifiers. Avoid using them as variable names where it makes reading difficult.

```python
status = 404
match status:
    case 200:
        result = "ok"
    case 404:
        result = "missing"
    case _:
        result = "other"
print(result)
```

```text
missing
```

Here the subject is the integer 404. The first pattern fails; the second succeeds and assigns the result. The fallback is not evaluated. The final `print` is outside the statement, so it runs after the selected block finishes.

### 2.2 A conceptual flowchart

```text
Evaluate subject once
        |
        v
Are there untried cases? <------------------+
   | yes             | no                   |
   v                 v                      |
Try next pattern   Continue after match     |
   | success         | failure ------------+
   v                                        |
Guard absent or truthy?                     |
   | yes             | no ------------------+
   v
Execute selected body
   |
Continue after match if body finishes normally
```

Both pattern failure and guard failure return to the next available case, or continue after the statement if there are none. Exceptions are a separate exit path: errors evaluating the subject, pattern operations, guard or body can propagate; they do not generally mean "try the next case".

### 2.3 Subject evaluation and guard trace

```python
def receive():
    print("receive")
    return ("sale", 500)

match receive():
    case ("sale", amount) if amount >= 1000:
        print("large")
    case ("sale", amount) if amount >= 0:
        print("ordinary", amount)
    case _:
        print("unknown")
```

```text
receive
ordinary 500
```

| Step | Subject or case | Pattern result | Guard result | Action |
|---|---|---|---|---|
| 1 | `receive()` | Not applicable | Not applicable | Evaluates once; returns tuple |
| 2 | First sale case | Success; binds amount to 500 | False | Skip body |
| 3 | Second sale case | Success; binds amount to 500 | True | Print ordinary 500 |
| 4 | Wildcard | Not needed | Not needed | Skip |

A guard may use the names bound by its pattern. A guard is evaluated only if its corresponding pattern succeeds. Guard conditions are ordinary Python expressions, including short-circuiting `and` and `or`. A successful pattern with a false guard is not a selected case. A guard that raises an exception is not the same as one returning False.

Do not infer that every internal lookup, comparison or length operation is performed exactly once. Implementations may reuse some pattern evaluations; custom objects can have observable behavior during pattern operations. The source-level model is sufficient for normal built-in data, but observable side effects must not depend on unspecified pattern internals.

## 3. Literals, captures, wildcards and value patterns

### 3.1 Literal patterns

A literal pattern describes a particular value, for example `case 200`, `case "sale"`, or `case None`. Strings and numeric literals use equality matching. Singleton patterns `None`, `True` and `False` use identity. This asymmetry means the numeric literal `1` can match the Boolean value `True`, but the singleton pattern `True` does not match integer `1`.

```python
for value in (True, 1, 1.0, False, None, "1"):
    match value:
        case True:
            result = "boolean true"
        case 1:
            result = "equal to one"
        case None:
            result = "missing"
        case _:
            result = "other"
    print(repr(value), result)
```

```text
True boolean true
1 equal to one
1.0 equal to one
False other
None missing
'1' other
```

If the numeric case were first, True would select it. This is a case-ordering issue and a reminder that equality is not exact type validation. If you require an integer amount, use `type(value) is int` for the intentionally strict built-in-data contract in this lesson. For other designs, accepting subclasses may be appropriate, but must be deliberate.

### 3.2 Capture patterns bind names, not comparisons

A bare identifier other than `_` captures the matched subject or component into that name. It is an assignment-like binding, not a lookup of a previously assigned constant. Even uppercase spelling does not make a name a constant pattern.

```python
LIMIT = 100
value = 25
match value:
    case LIMIT:
        print("captured", LIMIT)
print("after", LIMIT)
```

```text
captured 25
after 25
```

This is runnable but intentionally demonstrates a defect. The pattern matched unconditionally and overwrote the existing binding. An unguarded capture at the top level of a case is irrefutable: it cannot fail. Such a case must be last if present. An unguarded wildcard is also irrefutable. A capture with a guard can fail eligibility through the guard, so it may appear earlier.

Prefer a guard for comparing against an ordinary variable, or a qualified value pattern where appropriate.

```python
limit = 100
for value in (25, 100):
    match value:
        case candidate if candidate == limit:
            print("at limit")
        case _:
            print("not at limit")
print("limit", limit)
```

```text
not at limit
at limit
limit 100
```

### 3.3 Qualified value patterns

Dotted names, such as `Status.READY`, are value patterns rather than captures. For this demonstration the standard library `Enum` groups named values; the only new concept needed is that `Status.READY` is a qualified reference. Enum design and classes receive later coverage.

```python
from enum import Enum

class Status(Enum):
    READY = "ready"
    FAILED = "failed"

subject = Status.READY
match subject:
    case Status.READY:
        print("ready")
    case Status.FAILED:
        print("failed")
    case _:
        print("other")
```

```text
ready
```

A value pattern compares with the referenced value using equality. It is not a general expression slot. `case limit + 1:` is invalid pattern syntax, and `case len(items):` is parsed as a class pattern, not a function call (the built-in `len` is not a class). Neither compares a computed result. Compute outside the statement and use a guard. The spelling `case int(x):` is instead a class pattern, explained later.

### 3.4 Wildcard and bindings after a match

`_` as a pattern accepts anything without creating a new binding. Inside ordinary expressions `_` is just a normal identifier. Within a nested pattern it can ignore an unneeded component. A final `case _:` is useful as an explicit policy for otherwise unrecognized input; it is not mandatory syntactically.

```python
_ = "unchanged"
match ("event-1", 42):
    case (_, amount):
        print(amount)
print(_)
```

```text
42
unchanged
```

Cases do not create an independent lexical scope. Names bound by successful patterns can remain visible after the statement. A pattern that fails after some partial matching is different: the language does not guarantee which partial bindings survive. A guard-false path is also not a reliable way to reset bindings. Use captured names inside the corresponding chosen case, initialize output explicitly, and never base correctness on leftover capture values after failure. Full namespace and binding rules are taught in Module 04.

## 4. Sequence patterns: positional structure

Sequence patterns inspect positional components. `[first, second]` and `(first, second)` describe the same two-item sequence pattern, not a requirement that the subject is specifically a list or tuple. A compatible sequence must have the required length unless a starred subpattern absorbs extra items. Strings, bytes and bytearrays are intentionally excluded from sequence pattern matching, and a general iterator or generator is not automatically a matchable sequence.

### 4.1 Fixed-length matching and failure

```python
for subject in ([10, 20], (30, 40), [1], [1, 2, 3], "ab", range(2)):
    match subject:
        case [x, y]:
            print("pair", x, y)
        case _:
            print("not a pair")
```

```text
pair 10 20
pair 30 40
not a pair
not a pair
not a pair
pair 0 1
```

Unlike ordinary two-variable unpacking, the nonmatching length here is a pattern failure, allowing a fallback case. It is not a blanket guarantee against exceptions for all custom sequence objects. A single-element sequence needs `[x]` or `(x,)`; `(x)` alone groups the capture `x` and therefore matches any value. Sequence matching does not consume an arbitrary iterator to see whether it has exactly two elements.

### 4.2 Variable-length and nested matching

```python
for subject in (["batch", 10, 20, 30], ["batch"], ["other", 4]):
    match subject:
        case ["batch", *amounts]:
            print("batch", amounts)
        case _:
            print("unknown")
```

```text
batch [10, 20, 30]
batch []
unknown
```

`*amounts` captures the unmatched middle or tail into a new list. It can be empty. A sequence pattern allows at most one starred subpattern. You can use `[first, *middle, last]` when at least two items are required. `*_` ignores the variable-length portion without binding a name. A captured list is a shallow container of references; the elements themselves are not deep-copied.

```python
subject = ["coordinate", [3, 4]]
match subject:
    case ["coordinate", [x, y]] if x >= 0 and y >= 0:
        print("quadrant", x, y)
    case _:
        print("unknown")
```

```text
quadrant 3 4
```

For this known synthetic example, the numeric guard is safe. With unknown input, validate types before comparing. A nested pattern can fail because either the outer shape or inner shape is wrong; the guard is not reached if matching fails. For untrusted coordinate data, add exact-type checks on both captures before comparing to zero.

## 5. Mapping patterns: structured records

Mapping patterns recognize keys and subpatterns describing their associated values. A pattern such as `{"kind": "sale", "amount": n}` requires both keys, a matching kind, and captures the amount regardless of its type. Missing required keys cause pattern failure. Key order is not significant. Extra keys are allowed unless you explicitly reject them. The empty mapping pattern `{}` matches mappings, not just empty dictionaries.

### 5.1 Required fields, optional fields and extra keys

```python
for event in (
    {"kind": "sale", "amount": 120},
    {"amount": 90, "kind": "sale", "source": "demo"},
    {"kind": "sale"},
    {"kind": "refund", "amount": 120},
    {"kind": "sale", "amount": None},
):
    match event:
        case {"kind": "sale", "amount": n}:
            print("sale shape", repr(n))
        case _:
            print("other shape")
```

```text
sale shape 120
sale shape 90
other shape
other shape
sale shape None
```

The final event matches structurally, even though its amount is None. The pattern is not a type checker and does not imply that the sale is acceptable. An unknown `source` field does not prevent matching. Sometimes forward-compatible event schemas intentionally allow extra fields; sometimes strict contracts reject them. Make this decision explicit rather than assuming the language enforces it.

### 5.2 Capturing remaining keys

```python
event = {"kind": "sale", "amount": 120, "source": "demo"}
match event:
    case {"kind": "sale", "amount": n, **extra}:
        print(n, extra)
print(event)
```

```text
120 {'source': 'demo'}
{'kind': 'sale', 'amount': 120, 'source': 'demo'}
```

`**extra` captures remaining key-value pairs in a new dictionary. It must appear last and is optional. `**_` is not valid mapping-pattern syntax. Capturing remaining keys has an allocation cost; if only exact field count matters and the mapping is already a trusted plain dict with required keys matched, a guard using `len(event)` can be clearer and avoids building the remainder. Nested values are still shared references.

### 5.3 Nested mappings and absent versus empty

```python
for event in (
    {"kind": "sale", "payload": {"amount": 0}},
    {"kind": "sale", "payload": {}},
    {"kind": "sale", "payload": {"amount": None}},
):
    match event:
        case {"kind": "sale", "payload": {"amount": n}} if type(n) is int and n >= 0:
            print("valid", n)
        case _:
            print("invalid")
```

```text
valid 0
invalid
invalid
```

The first record succeeds because zero is an integer and allowed by this example's rule. The second fails structurally; the third succeeds structurally but fails the guard. The two failures share a fallback because this example does not need different error codes. The guided lab deliberately separates unknown event kinds from invalid known-event payloads.

A mapping pattern is not equivalent to iterating through all key-value pairs or testing that a dict equals another dict. Mapping matching uses key lookup semantics including `get` behavior, and custom mappings may have side effects. In production, normalize or validate data at a defined boundary rather than matching arbitrary untrusted objects directly. This lesson confines the dispatcher to built-in values.

## 6. Alternatives, combined patterns and introductory class patterns

### 6.1 OR patterns

A vertical bar separates alternative patterns. This is pattern syntax, not the Boolean `or` operator and not an arithmetic bitwise operation. Alternatives are attempted in order until one succeeds. Every alternative must bind the same set of names so that the guard and selected body can use them regardless of which alternative matched. The values bound need not be the same across different subjects.

```python
for event in (["sale", 60], ["refund", 30], ["heartbeat"], ["other", 10]):
    match event:
        case ["sale" | "refund", amount]:
            print("money event", amount)
        case ["heartbeat"]:
            print("heartbeat")
        case _:
            print("unknown")
```

```text
money event 60
money event 30
heartbeat
unknown
```

The same amount capture surrounds the alternative kind pattern. `case ["sale", n] | ["refund", n]:` also works. Changing one alternative to capture `m` instead of `n` is a syntax error. An irrefutable alternative must be last. If you need a different action per kind, use separate cases or capture the kind with an AS pattern; do not erase distinctions that downstream code requires.

### 6.2 AS patterns and grouping

An AS pattern binds the complete value matched by its left-hand pattern to a name. It is useful when you need both to verify a structure and retain the original value. Parentheses group patterns; they are not necessarily tuple patterns.

```python
event = ["refund", 30]
match event:
    case [("sale" | "refund") as kind, amount] as original:
        print(kind, amount)
        print(original is event)
    case _:
        print("unknown")
```

```text
refund 30
True
```

`kind` refers to the matched string, `amount` to the amount and `original` to the original list. AS does not copy a value. Mutating the captured list would mutate the original object. Treat inputs as read-only unless the interface explicitly permits mutation.

### 6.3 Introductory class patterns and exact type checks

A class pattern can inspect whether an object is an instance of a class and optionally match attributes or supported positional components. For selected built-in types, a single positional subpattern matches the object itself, so `int(n)` checks for an integer instance and binds it to `n`. This is not a call to the `int()` conversion function. Class patterns generally use instance checks, so subclasses can match too. In particular, `bool` is a subclass of `int`.

```python
for value in (True, 7, "7", 7.0, None):
    match value:
        case int(n) if type(n) is int:
            print("exact integer", n)
        case bool():
            print("boolean")
        case str(s):
            print("text", s)
        case _:
            print("other")
```

```text
boolean
exact integer 7
text 7
other
other
```

If the first case were simply `int(n)`, True would match it. A string containing digits would still not match `int(n)` because pattern matching does not convert it to a number. If conversion is a requirement, validate and convert in a separate explicit step, with an error policy. The class-pattern mechanism also supports attribute-based forms such as `Point(x=px, y=py)` for appropriately defined classes. Advanced object design, positional attribute customization and `__match_args__` belong to later OOP work; no custom class infrastructure is required for the dispatcher in this lesson.

## 7. Guards, ordering and debugging decisions

### 7.1 Put preconditions before unsafe comparisons

A guard is an expression with ordinary truth-value semantics. Its operands may raise exceptions. Use the short-circuit rules from File 02 to avoid comparing incompatible objects or accessing missing fields. For example, `type(n) is int and 0 <= n <= 100_000` checks the type before the bounds. The reverse order can fail on None or a string. A type check cannot replace a domain check: a negative integer still has the right type. A domain check cannot replace a shape check: an event lacking an amount is not a valid sale even if your program supplies a default zero.

```python
for event in (
    {"kind": "sale", "amount": 50},
    {"kind": "sale", "amount": "50"},
    {"kind": "sale", "amount": True},
    {"kind": "sale", "amount": -1},
    {"kind": "sale"},
):
    match event:
        case {"kind": "sale", "amount": n} if type(n) is int and n >= 0:
            print("accepted", n)
        case _:
            print("rejected")
```

```text
accepted 50
rejected
rejected
rejected
rejected
```

The first branch accepts ordinary nonnegative integers, including zero. The string and Boolean fail the type test; the negative integer fails the range test; the missing key fails the pattern. None of those failures raises an exception for the supplied built-in values. This is the core pattern from the curriculum; the lab extends it with strict fields and classification outcomes.

### 7.2 Specific cases before broad cases

```python
event = {"kind": "sale", "amount": 15_000}
match event:
    case {"kind": "sale"}:
        print("broad sale")
    case {"kind": "sale", "amount": n} if type(n) is int and n >= 10_000:
        print("large sale")
    case _:
        print("unknown")
```

```text
broad sale
```

The first pattern accepts every sale mapping, including one with an amount. Its success prevents the more specific case from running. This is a logic error if large sales are supposed to receive distinct handling. Unlike an unconditional bare capture, this broad mapping pattern is not irrefutable for every possible subject; Python cannot be relied upon to reject the logically shadowed case at compile time.

Corrected order:

```python
event = {"kind": "sale", "amount": 15_000}
match event:
    case {"kind": "sale", "amount": n} if type(n) is int and n >= 10_000:
        print("large sale")
    case {"kind": "sale"}:
        print("broad sale")
    case _:
        print("unknown")
```

```text
large sale
```

This correction only solves ordering. It still does not validate a broad sale payload. The lab avoids this problem by making the broad known-kind branch a rejection, not an acceptance.

### 7.3 What happens when nothing matches?

```python
result = "not matched"
match 99:
    case 1:
        result = "one"
    case 2:
        result = "two"
print(result)
```

```text
not matched
```

A fallback is optional but explicitly initialize values that will be read later. In a dispatcher a catch-all rejection helps prevent unknown kinds from being silently treated as successes. Avoid using `pass` for unknown input unless ignoring it is an explicit policy that is separately observable. In real processing systems, an unsupported event may need a metric, quarantine or review queue rather than silent omission. Those system mechanisms are outside this local exercise.

### 7.4 Diagnosing syntax errors and runtime failures

The following are intentionally invalid snippets; do not put them into the same file as working examples. Use a separate scratch file per case, and predict the error class before testing. Exact diagnostic wording varies by interpreter.

```text
match 1:
    case name:
        pass
    case _:
        pass
```

Expected: `SyntaxError` because the unconditional capture makes the later case unreachable.

```text
match [1, 2]:
    case [x, x]:
        pass
```

Expected: `SyntaxError` because a name cannot be bound twice in a single pattern. To compare two captured elements, use distinct names and a guard such as `case [x, y] if x == y:`.

```text
match ["sale", 1]:
    case ["sale", x] | ["refund", y]:
        pass
```

Expected: `SyntaxError` because the alternatives bind different names.

```text
match {"x": 1}:
    case {**_}:
        pass
```

Expected: `SyntaxError` because a mapping rest capture cannot be `**_`.

For a runtime failure, consider `match {"amount": "5"}: case {"amount": n} if n >= 0:` written with proper multiline indentation. It parses, but the guard attempts an invalid comparison and raises `TypeError`. Fix the precondition, rather than wrapping the whole dispatch in a broad exception handler that silently treats every bug as invalid data.

A systematic debugging workflow:

1. Record a minimal failing subject with its exact type and relevant field values.
2. Write the expected eligible case and outcome before running the code.
3. List the patterns in actual order; mark the first successful pattern and its captures.
4. Evaluate its guard one operand at a time; verify preconditions before comparisons.
5. Distinguish syntax errors, structural mismatch, guard failure, unexpected exception and wrong branch body.
6. Make the smallest correction, rerun the failing case, then rerun the full acceptance suite.
7. Add a regression case if the failure was not represented in the existing suite.

## 8. Choosing the right control flow and understanding costs

### 8.1 Match versus ordinary conditionals

Use `if` for an arbitrary Boolean question: is a limit exceeded, are two dates ordered, or is a flag enabled? Use `match` when the core decision depends on alternative shapes or known discriminators in structured values and you need to unpack their parts. A dictionary lookup may be clearer for mapping one exact key to one value. Neither tool is inherently more professional: correctness and readability are the criteria.

| Need | Suitable approach | Trade-off |
|---|---|---|
| Compare a single amount with several thresholds | `if`/`elif` | Simple comparisons are easier to read than capture-plus-guard cases |
| Dispatch a small set of nested event shapes | `match` | Expresses structure and extraction together; case order matters |
| Map one status code to a description | Dictionary lookup | Compact; define the unknown-key policy |
| Validate every record in a collection | Loop, `any()` or `all()` | Provides explicit batch semantics; match alone only considers its subject |
| Validate a complete external data contract | Explicit validation or a schema validator | Requires field constraints, size limits, error handling and possibly a library |

For example, a sale check using an ordinary conditional might first test `type(event) is dict`, then use membership and indexing with short-circuit conditions. This makes the validation order visible, but grows repetitive when many shapes share fields. A structural matcher centralizes the alternatives, but an overly long guard or dozens of overlapping cases can become difficult to audit. When a case combines several different responsibilities, consider splitting envelope validation from dispatch, as in the lab.

### 8.2 Execution and resource reasoning

No general Python language guarantee states that `match` is compiled into a constant-time jump table. The actual interpreter may optimize some operations. For a simple model with `k` cases, each taking at most `p` primitive matching operations and `g` guard operations of bounded cost, the worst-case decision work is proportional to `k × (p + g)` under those assumptions. A case selected early may avoid subsequent work. If a guard scans `n` elements with `all`, then that guard can itself cost O(n); it is incorrect to call the whole decision constant time just because the source contains one `match` statement.

For example, suppose three unsuccessful or successful case checks each perform at most four unit-cost operations, and a selected case performs two more. A conservative upper estimate is `3 × 4 + 2 = 14` units in this simplified model. This is an operation-count exercise, not a measured timing or a statement about bytecode instruction counts. Python object comparisons, hash lookups and arbitrary user-defined methods may have more complex costs.

A normal capture binds another reference to an existing object; it does not duplicate the object. A starred sequence capture can allocate O(n) additional reference slots for a long remainder. A mapping rest capture can allocate a new mapping proportional to the unmatched entries. A fixed-key mapping pattern on a bounded plain dictionary without a rest capture need not copy the entire input. Allocation strategies are implementation-dependent; do not infer exact memory bytes from this model. Avoid materializing a huge input just to match it. Restrict resource usage at the actual ingestion boundary.

### 8.3 Practical industry connections

| Discipline | Example of structural dispatch | Boundary or caution |
|---|---|---|
| Software/backend engineering | Route a known request or event shape to a handler | Validate input, authenticate and authorize independently |
| Data engineering | Recognize versioned records and distinguish unknown shapes | Validate schemas, data rights, units and quality before publishing |
| DevOps/SRE | Separate synthetic health events from metric events | Unknown or malformed telemetry must not appear healthy |
| ML/MLOps | Route model-evaluation result records and training-job events | Do not confuse event validity with model quality or statistical validity |
| Generative AI and agents | Dispatch a structured, allowlisted tool proposal | Matching a command is not permission to execute it; enforce external policy |
| AI infrastructure | Distinguish usage, health and deployment-state messages | Bound resources; reconcile IDs and metrics using validated contracts |

Pattern matching is only one component of each design. It does not provide authorization, schema evolution, event deduplication, retries, atomic updates, audit storage, or ML evaluation. Those responsibilities belong to future modules and disciplines.

## 9. Guided lab — transaction-event dispatcher

### 9.1 Problem and contract

Create a deterministic, side-effect-free classifier for one synthetic event at a time. A sale with an amount of at least 10,000 minor currency units is marked for review; a smaller sale is classified as ordinary. A refund is classified separately, and a heartbeat is recognized. Amounts are synthetic integer minor units, not real money; no conversion or accounting decision occurs. The function returns one status string and never modifies the input. It does not approve or execute a financial transaction.

Input scope: ordinary built-in dictionaries with built-in string keys and ordinary built-in values, plus ordinary wrong-type examples (lists, strings, None, numbers). No custom objects, malicious hash methods, remote payloads or deeply recursive structures are supported by this exercise. Treat the following rules as the entire contract for the lab, in the stated precedence:

| Rule | Condition | Output |
|---|---|---|
| E1 | Input is not exactly a dict, has more than 8 keys, has any non-exact-string key, or lacks an exact-string `kind` | `invalid_envelope` |
| E2 | `kind` is `sale`, exact keys `kind` and `amount`, exact int amount in 0..100000 inclusive, amount >= 10000 | `sale_review` |
| E3 | Same sale schema with amount in 0..9999 inclusive | `sale_ok` |
| E4 | `kind` is `refund`, exact keys `kind` and `amount`, exact int amount in 1..100000 inclusive | `refund_ok` |
| E5 | `kind` is `heartbeat`, exact key `kind` only | `heartbeat_ok` |
| E6 | Recognized kind but fails its payload contract | `invalid_payload` |
| E7 | Other exact-string kind in a valid envelope (including empty string) | `unknown_kind` |

Unknown kinds are not approved, even if their payload looks like a valid sale. The envelope rule is evaluated first; an oversized unknown-kind dict is invalid_envelope, not unknown_kind. Values such as 0, True, `"0"`, None and 0.0 have distinct semantics. Key presence is not enough: extra fields are rejected for known kinds. No need to validate the payload of unknown kinds because the policy rejects them without action.

### 9.2 Design before implementation

Write a decision table and predict at least six cases, including one sale at the review boundary, one missing amount, one Boolean amount and one unknown kind. Translate the contract to pseudocode:

```text
IF envelope is invalid:
    RETURN invalid_envelope
MATCH event:
    valid high sale -> sale_review
    valid ordinary sale -> sale_ok
    valid refund -> refund_ok
    exact heartbeat -> heartbeat_ok
    known kind with other payload -> invalid_payload
    anything else -> unknown_kind
```

The separate envelope guard means that every mapping pattern sees an ordinary bounded dictionary with exact-string keys. The matching cases require the named keys; the length guards enforce exact fields. The numeric guard first tests type, then bounds. The final two cases ensure that no valid-envelope input lacks a classified status.

### 9.3 Reference implementation

Save the following code as `event_dispatch.py`. `def` introduces a callable and `return` returns a result and exits that call. This minimal function structure is a preview; Module 04 teaches functions systematically. Keep the reference and the tests in a local disposable directory. Do not call a payment API or use customer information.

```python
def classify_event(event):
    if type(event) is not dict or len(event) > 8:
        return "invalid_envelope"
    if any(type(key) is not str for key in event):
        return "invalid_envelope"
    if type(event.get("kind")) is not str:
        return "invalid_envelope"

    match event:
        case {"kind": "sale", "amount": n} if (
            len(event) == 2 and type(n) is int and 10_000 <= n <= 100_000
        ):
            return "sale_review"
        case {"kind": "sale", "amount": n} if (
            len(event) == 2 and type(n) is int and 0 <= n < 10_000
        ):
            return "sale_ok"
        case {"kind": "refund", "amount": n} if (
            len(event) == 2 and type(n) is int and 1 <= n <= 100_000
        ):
            return "refund_ok"
        case {"kind": "heartbeat"} if len(event) == 1:
            return "heartbeat_ok"
        case {"kind": "sale" | "refund" | "heartbeat"}:
            return "invalid_payload"
        case _:
            return "unknown_kind"


for example in (
    {"kind": "sale", "amount": 9_999},
    {"kind": "sale", "amount": 10_000},
    {"kind": "sale", "amount": True},
    {"kind": "refund", "amount": 1},
    {"kind": "heartbeat"},
    {"kind": "future"},
    {},
):
    print(classify_event(example))
```

```text
sale_ok
sale_review
invalid_payload
refund_ok
heartbeat_ok
unknown_kind
invalid_envelope
```

### 9.4 Walkthrough and trace

The first condition short-circuits: for a non-dict, the length expression need not be evaluated. The second guard rejects non-string keys before further matching. The third distinguishes a missing kind (the default result of `get` is None) from an allowed exact string. The envelope returns before the matching stage if any rule fails. No dictionary is changed or copied by the implementation.

For `{"kind": "sale", "amount": 9999}`, the envelope succeeds, the first mapping pattern succeeds but its amount guard is false, the second succeeds and its guard is true, and the returned status is sale_ok. For amount 10000 the first case returns sale_review and no later case body runs. For `{"kind": "sale", "amount": True}`, both sale patterns match but fail their exact-integer guards. The broad known-kind case returns invalid_payload. For `{"kind": "sale"}`, both sale patterns fail due to the missing key; the broad known-kind case still matches and returns invalid_payload. For `{"kind": "heartbeat", "amount": 0}`, the heartbeat pattern succeeds but the guard is false; the broad known-kind case rejects it. For `{"kind": "future"}`, none of the recognized patterns succeed and the wildcard returns unknown_kind.

| Input (abbreviated) | Envelope | Selected rule | Status |
|---|---|---|---|
| sale, 9999 | Valid | E3 | sale_ok |
| sale, 10000 | Valid | E2 | sale_review |
| sale, True | Valid | E6 | invalid_payload |
| sale, missing amount | Valid | E6 | invalid_payload |
| heartbeat, extra amount | Valid | E6 | invalid_payload |
| future | Valid | E7 | unknown_kind |
| kind missing | Invalid | E1 | invalid_envelope |

The dispatcher has a fixed number of cases and scans at most eight keys once the size guard succeeds. For this bounded ordinary-data contract and unit-cost primitive assumptions, matching and validation are bounded per event; processing a batch of N events takes O(N) such decisions. This is not a guarantee for unbounded string sizes, arbitrary objects or input parsing. The function uses a fixed number of local references and does not accumulate records. Upstream parsing, transport and persistence need their own limits and security controls.

### 9.5 Acceptance tests: fixed expected results

Append the next block to `event_dispatch.py` after the implementation and demonstration. The tests use standard-library `copy.deepcopy` solely for input snapshots; they are not a production data-copy policy. Expected outcomes are explicit literals derived from the written contract, not computed by calling the reference implementation. `assert` is a test mechanism, not a production validation mechanism (it can be disabled with optimized Python execution). Run without `-O`. The block assumes `classify_event` has already been defined.

```python
from copy import deepcopy

cases = [
    (None, "invalid_envelope"),
    ([], "invalid_envelope"),
    ("sale", "invalid_envelope"),
    (42, "invalid_envelope"),
    ({}, "invalid_envelope"),
    ({"kind": None}, "invalid_envelope"),
    ({"kind": 1}, "invalid_envelope"),
    ({"kind": "sale", 7: 1}, "invalid_envelope"),
    ({"kind": "future", **{str(i): i for i in range(8)}}, "invalid_envelope"),
    ({"kind": "sale", "amount": -1}, "invalid_payload"),
    ({"kind": "sale", "amount": 0}, "sale_ok"),
    ({"kind": "sale", "amount": 9_999}, "sale_ok"),
    ({"kind": "sale", "amount": 10_000}, "sale_review"),
    ({"kind": "sale", "amount": 100_000}, "sale_review"),
    ({"kind": "sale", "amount": 100_001}, "invalid_payload"),
    ({"kind": "sale", "amount": True}, "invalid_payload"),
    ({"kind": "sale", "amount": False}, "invalid_payload"),
    ({"kind": "sale", "amount": "0"}, "invalid_payload"),
    ({"kind": "sale", "amount": 0.0}, "invalid_payload"),
    ({"kind": "sale", "amount": None}, "invalid_payload"),
    ({"kind": "sale"}, "invalid_payload"),
    ({"kind": "sale", "amount": 5, "extra": 0}, "invalid_payload"),
    ({"amount": 1, "kind": "refund"}, "refund_ok"),
    ({"kind": "refund", "amount": 0}, "invalid_payload"),
    ({"kind": "refund", "amount": 100_000}, "refund_ok"),
    ({"kind": "refund", "amount": 100_001}, "invalid_payload"),
    ({"kind": "refund", "amount": -1}, "invalid_payload"),
    ({"kind": "refund", "amount": True}, "invalid_payload"),
    ({"kind": "heartbeat"}, "heartbeat_ok"),
    ({"kind": "heartbeat", "amount": 0}, "invalid_payload"),
    ({"kind": "future", "amount": 3}, "unknown_kind"),
    ({"kind": ""}, "unknown_kind"),
]
for index, (event, expected) in enumerate(cases, start=1):
    before = deepcopy(event)
    observed = classify_event(event)
    assert observed == expected, (index, observed, expected)
    assert event == before, (index, "input changed")
print("Passed", len(cases), "acceptance cases")
```

```text
Passed 32 acceptance cases
```

The demonstration output appears first because the reference block runs before the appended tests; the line above is the final line. Input equality with a snapshot is useful evidence for these plain test values, not a proof against temporary mutation or every aliasing scenario. Add tests for exact types and insertion order where your contract requires them. If a failure occurs, do not change the expected result just to obtain a green test. Compare the result to the contract and repair the logic or explicitly correct a mistaken requirement after review.

### 9.6 Independent variation and failure injection

Without copying the solution, write a second classifier using `if`/`elif` and compare its output to the fixed expectations. Next change the review boundary to 20,000 in a separate copy. Write expected results for 19,999, 20,000 and 20,001 before editing. Record the new contract and verify that the original version still passes its original tests. Do not overwrite the reference file.

For a controlled failure drill, remove the exact-type check from the ordinary-sale guard in a disposable copy. Predict why a Boolean amount could be accepted; use the original acceptance suite to demonstrate the failure. Restore the condition and rerun the suite. Repeat with the extra-field length guard. This tests whether the suite catches meaningful defects rather than merely executing code. A passing test suite is evidence about the tested domain, not a mathematical proof for all inputs.

## 10. Independent programming exercises

Complete these without AI-generated implementations. Write a contract and expected outputs before coding. Use small synthetic data and deterministic tests. Only consult the reference lesson if you cannot progress after making and recording an independent attempt. These are exercises, not new curriculum project-tree files.

### Exercise A — Sequence command parser (beginner)

Recognize `["show", item]` where item is a nonempty exact string, `["list"]`, and `["quit"]`. Return `show`, `list`, `quit` or `invalid`. Accept only exact lists or tuples; reject strings, empty sequences, extra arguments and non-string items. Do not actually execute commands. Use a wildcard fallback and a guard. Tests must include both sequence types, `[]`, `["show", ""]`, `["show", 5]`, `["list", 1]`, and `"quit"`. Predict the difference between a pattern with a star capture and an exact-length pattern.

### Exercise B — Synthetic telemetry envelope (intermediate)

For an exact dictionary with exact-string keys, accept a `metric` event with exactly `kind`, `name` and `value` keys where name is a nonempty exact string and value is an exact integer between 0 and 1000. Accept a `health` event with exactly `kind` and `ready`, where ready is exactly Boolean. Return distinct statuses for valid metric, ready health, not-ready health and rejected input. Reject unknown kinds, missing keys and extras. Test zero, upper bound, both booleans, string numerals, negative values and missing readiness. Explain why a false readiness flag is valid input but not a healthy state.

### Exercise C — Batch classification and summary (intermediate)

Design a wrapper that accepts a list of at most 20 synthetic events and produces status counts using your independently implemented dispatcher. An empty list is an explicit `empty_batch` outcome; non-list or oversized input is `invalid_batch`. Each accepted-sized nonempty list is processed in input order, including invalid individual events; the sum of counts must equal input length. Do not discard rejected events. Report counts in sorted status order. Write at least eight cases, including a mixed batch, all-invalid batch, maximum size and maximum-plus-one. Reuse File 06's deterministic sorting principles; no file or network I/O.

### Exercise D — Debugging an overlapping dispatch policy (challenge)

A teammate proposes accepting any mapping with kind `sale` before checking the amount. Write a minimal counterexample showing a large sale wrongly classified as ordinary and another with missing amount wrongly accepted. Implement a corrected dispatch in a separate scratch file that enforces the exact lab contract. Add a deliberately defective variant that uses `int(n)` as the only numeric check, and show which test detects the Boolean issue. Explain why the parser cannot necessarily detect logical case shadowing. Document root cause, failing evidence, minimal correction and regression outcome. Defend the final solution without AI.

## 11. Knowledge assessment and mastery gate

Answer these from memory before referring to the lesson:

1. What is the subject of a match statement, and when is it evaluated?
2. What makes a case eligible? What if no case qualifies?
3. Why does a bare uppercase name not compare to an existing constant?
4. How does a dotted value pattern differ from a capture?
5. What is the difference between numeric literal `1` and singleton literal `True`?
6. When does a guard run? What happens when it raises an exception?
7. Why does `[a, b]` match a two-item tuple but not a two-character string?
8. What is allocated by `*rest` in a sequence pattern?
9. Why does `{"kind": "sale"}` match a mapping with an extra amount?
10. How can you require an exact set of fields for a plain dict?
11. Why is `**_` not a valid mapping-rest pattern?
12. Why must OR alternatives bind identical sets of names?
13. Does AS make a copy? Demonstrate your reasoning with mutable data.
14. Why can an `int()` class pattern accept a Boolean?
15. Why is an unguarded capture before another case a syntax problem, while a broad mapping before a specific mapping can be a logic problem?
16. Why must a classifier not rely on names partially bound by failed patterns?
17. When is an ordinary `if` clearer than structural matching?
18. What does a fixed-case test suite establish, and what does it not establish?

### 11.1 Evidence and independent assessment

Use the following scoring scale per competency: 0 = not demonstrated; 1 = demonstrated with guidance or incomplete reasoning; 2 = independently demonstrated with correct evidence. Record the actual result only after attempting the task. Do not average away a failed prerequisite or a safety/evidence problem.

| Competency | Required independent evidence | Initial status |
|---|---|---|
| Subject, case and guard semantics | Correct trace of a new subject with overlapping cases | Not assessed |
| Captures, literals, wildcard and qualified names | Explain and correct an accidental capture | Not assessed |
| Sequence, mapping, OR and AS patterns | Implement a new structured dispatch, include a mismatch | Not assessed |
| Type and domain validation | Correct zero, Boolean, missing and extra-field handling | Not assessed |
| Ordering and debugging | Produce counterexample and verify a correction | Not assessed |
| Complexity and resource reasoning | Explain bounded matching and rest-capture allocations | Not assessed |
| Independent implementation and testing | Complete the independent variation and meaningful negative tests without AI | Not assessed |

Suggested lesson-level pass: score 2 on each of the seven competencies, complete all four exercises, and correctly answer the assessment questions (repair any misunderstanding and reassess). A safety or evidence-integrity failure blocks passing regardless of scores. This is a lesson-level practice gate, not the module completion gate. If a criterion fails, revisit the relevant section, produce a fresh variation with independently predicted results, and repeat the assessment. Do not mark mastery merely because the provided code passes its tests.

### 11.2 Evidence template

```text
Learner / date:
Python implementation and version:
OS / scratch directory:
Lesson and exercise:
Contract version and assumptions:
Manual trace / expected results (recorded before execution):
Code location and revision:
Commands executed:
Actual output and test results:
Failure reproduced / root cause / correction:
Fresh independent variation:
AI assistance used (if any; not in independent assessment):
Remaining uncertainties and remediation:
Competency scores and evidence locations:
```

Keep data synthetic, redact personal identifiers and never put tokens or secrets in evidence. Preserve failed attempts as evidence where useful. Only claim tests were run if you actually ran them. You may use AI as a tutor to discuss an error after your independent attempt, but do not let it replace the implementation, delete assertions, alter expected outputs or fabricate logs. Review any AI-generated suggestions against the documented contract and verify the code yourself. For the independent defense, close the assistant and explain your solution line by line, predict a new case, and implement one changed requirement without assistance.

## 12. Summary and curriculum handoff

Structural matching selects the first eligible case based on structure, literals, captures and guards. Use literal patterns for known values, capture patterns to bind data, sequence and mapping patterns to recognize shapes, and guards to enforce additional conditions. Wildcards are deliberate fallback policies. Pattern matching is not a substitute for exact types, complete field validation or authorization. Beware of bare-name capture, broad-case shadowing, numeric/Boolean overlap, partial bindings and the allocation cost of rest captures. Choose the simplest control-flow construct that expresses the requirements clearly.

Your next scheduled topic is [08 — Assignment Expressions and Walrus Operator](08-assignment-expressions-and-walrus-operator.md). It will explain expression-level name binding and readability trade-offs. Formal loop termination and trace-test reasoning follow in File 09. This lesson contributes to the module-level transaction classifier and summary project but does not implement or replace that project. Advance only after completing the appropriate prerequisite and mastery requirements.
