# Lambda Expressions and When Not to Use Them

| Curriculum field | Details |
|---|---|
| Discipline | 02-Python Programming & DSA |
| Stage | 01-Programming & Computational Thinking |
| Category | C01-Programming and Computational Thinking Foundations |
| Module | 04-Functions-Scope-and-Functional-Programming |
| Subcategory | SC03-First-Class-Functions-and-Functional-Operations |
| Position | Category 278/309 · Module 11/26 · Subcategory 02/03 |
| Level | Foundational to intermediate |
| Environment | Python 3.12 learning baseline; standard library only |

## 1. Purpose, prerequisites and learning objectives

Imagine a service team that has collected a small list of synthetic support jobs. Each job has an identifier and a priority. The team wants to display jobs in priority order, without replacing the original data. The sorting mechanism is already available in Python; the only missing information is **which value inside each record determines its position**. A lambda expression can supply that small piece of behavior directly where it is needed.

Now imagine that the priority depends on urgency, waiting time, a customer agreement, missing values and a special escalation policy. Compressing the entire policy into one anonymous expression would make the program difficult to inspect and change. The correct abstraction may be a named function with a clear contract, independent tests and intermediate variables. This lesson develops the judgment necessary to distinguish those situations.

A lambda is not a separate execution engine, a shortcut around function calling, or a faster version of a function. It is a syntax for creating a function object from an expression. Our objective is to understand that mechanism and select an appropriate representation of behavior, rather than minimize the number of lines at all costs.

### Prerequisites and diagnostic

Reuse Module 02 sequence indexing, Boolean expressions and object semantics; Module 03 conditional expressions and loops; Module 04 Files 01–05 (function interfaces), 06–07 (scope), 11–12 (closures and late binding), and 08 (callable objects). Before starting, explain:

- Why `operation` and `operation(3)` are different expressions.
- Why a function passed as a `key` must accept one record, not two records.
- What `pair[1]` selects from a two-element tuple.
- Why a nested function can still access a captured name after the outer function returns.
- Why assigning a new value to a name does not necessarily change objects previously referenced by it.

If any answer is uncertain, trace a small example from the relevant preceding lesson before attempting this file. No knowledge of decorators, classes, NumPy, pandas or frameworks is required.

### Objectives

After studying and independently completing the practice, you should be able to create and call a lambda, translate between a lambda and an ordinary expression-returning `def`, explain creation versus invocation, recognize single-expression syntax restrictions, predict lexical name resolution and default evaluation, pass a concise sorting key, preserve tie behavior, diagnose misuse, and defend a refactoring to a named function using equivalent outputs and explicit contracts.

The learning sequence is predict → trace → execute → compare → explain → independently vary → review. Each Python block labeled D01–D16 is a standalone script. Deliberate errors are caught within scripts so the remaining demonstrations can run. All inputs are synthetic.

## 2. Lambda expressions: definition and mental model

### 2.1 What a lambda creates

The general form is `lambda parameters: expression`. The keyword introduces the function expression. The optional parameter list defines the inputs. The colon separates the parameter list from the body. The body is one expression whose evaluated value is returned on an ordinary call. An expression can compute a number, select a value, call another function or construct an object.

Consider `lambda number: number * 3`. Evaluating this expression constructs a function. It does not multiply anything yet. When that function is called with an argument of `4`, the parameter `number` refers to the integer `4`, the body computes `12`, and the caller receives that value. Each normal invocation has its own local parameter binding. An anonymous function can be referenced by names just like other objects; anonymous does not mean inaccessible or impossible to reuse.

**D01 — Compare function creation and invocation.**

```python
# Temporary names are used here only to inspect the syntax.
operation = lambda number: number * 3
print(type(operation).__name__)
print(operation.__name__)
print(operation(4))
print(operation(-2))
```

Expected output:

```text
function
<lambda>
12
-6
```

| Event | Binding or object | Result |
|---|---|---|
| Evaluate lambda | Function object created | No multiplication |
| Assign `operation` | Name refers to function | Callable retained |
| Call with `4` | Local `number` refers to `4` | `12` |
| Call with `-2` | New invocation, local `number` refers to `-2` | `-6` |

The examples assign lambdas temporarily for instruction. For a function that should have a persistent descriptive name in ordinary application code, use a `def` instead. This makes tracebacks, code navigation and documentation clearer.

### 2.2 Relationship to named functions

**D02 — Equivalent ordinary function behavior.**

```python
def triple(number):
    """Return three times the given number."""
    return number * 3


print(triple(4))
print((lambda number: number * 3)(4))
print(triple.__name__)
print(triple.__doc__)
```

Expected output:

```text
12
12
triple
Return three times the given number.
```

The numerical behavior agrees for the illustrated calls, but the two function objects have different metadata and identities. Equivalence of a computation does not imply identical introspection behavior. A function created using `def` can also use statements, annotations and a docstring. A lambda expression has no syntax for a parameter annotation or a docstring statement. Writing a string literal as its body returns that string; it is not a documentation declaration.

```text
Source expression                 Function object                Call
lambda n: n * 3  -- evaluate -->  parameters + code + context  -- (4) --> 12
                                  body not yet executed
```

Default expressions, if present, are evaluated at creation time; the body is normally evaluated at invocation. Do not confuse the two events.

## 3. Parameters, evaluation and expression constraints

### 3.1 Parameters and arguments

Lambdas can take zero, one or several parameters. Defaults, positional-only parameters, keyword-only parameters and variable argument collection follow familiar function-binding rules. There is no reason to use a complicated signature just because it is syntactically possible.

**D03 — Ordinary argument binding.**

```python
print((lambda: "ready")())
print((lambda a, b: a + b)(3, 5))
print((lambda a, b=2: a * b)(4))
print((lambda a, b=2: a * b)(4, b=3))
print((lambda x, /, *, offset=0: x + offset)(5, offset=2))
try:
    (lambda x: x + 1)()
except TypeError:
    print("TypeError: missing argument")
```

Expected output:

```text
ready
8
8
12
7
TypeError: missing argument
```

As with `def`, call binding happens before normal body execution. Wrong argument counts or unsupported keyword names produce a `TypeError`. A correct argument count does not guarantee a sensible result: the operations in the body must support the actual objects passed.

### 3.2 Expressions are not statements

An expression produces a value when evaluated; a statement is a syntactic instruction such as a regular assignment, `return`, `for`, `while`, `try`, or `raise`. A lambda body cannot contain a suite of statements. The conditional expression `a if condition else b` is permitted because it selects a value. A call, comprehension, tuple construction and parenthesized assignment expression can also be expressions, but putting many operations into one expression is usually a readability problem. The restriction is structural, not a guarantee of simplicity or absence of effects.

**D04 — Conditional expression and returned tuple.**

```python
print((lambda score: "pass" if score >= 60 else "review")(60))
print((lambda score: "pass" if score >= 60 else "review")(59))
print((lambda n: (n, n * n))(4))
```

Expected output:

```text
pass
review
(4, 16)
```

The conditional first evaluates its condition; only the selected branch is evaluated. The parentheses around the tuple matter: an unparenthesized comma can belong to the surrounding expression rather than the lambda body. Use parentheses when immediately invoking a lambda, and prefer a named function if the expression is difficult to parse visually.

**D05 — Syntax errors, verified without executing invalid source.**

```python
invalid_examples = [
    "lambda x: return x",
    "lambda x: x = 4",
    "lambda x: if x > 0: x",
    "lambda x: try: x",
    "lambda x: raise ValueError()",
    "lambda x: x +",
]
for source in invalid_examples:
    try:
        compile(source, "<lesson-example>", "eval")
    except SyntaxError:
        print("SyntaxError")
```

Expected output:

```text
SyntaxError
SyntaxError
SyntaxError
SyntaxError
SyntaxError
SyntaxError
```

The strings above are fixed, intentionally invalid teaching examples. Do not compile or evaluate arbitrary user-provided expressions in an application. Syntax validation is not a security boundary. The exact diagnostic wording varies across versions; the demonstration reports a stable error category instead.

### 3.3 A single expression may have side effects

**D06 — A call in a lambda can mutate an object.**

```python
items = ["initial"]
result = (lambda values: values.append("extra"))(items)
print(items)
print(result)
```

Expected output:

```text
['initial', 'extra']
None
```

`append` changes the list and returns `None`. The lambda returns the result of the method call, not the list. A lambda is not inherently pure, immutable, safe, deterministic or thread-safe. An expression may invoke an operation that writes files, changes shared state or raises exceptions. This is why a sorting key should normally be a small deterministic computation rather than an action with observable side effects. Dedicated side-effect design belongs to SC04.

For advanced awareness, a parenthesized `yield` expression can make a lambda a generator function, rather than returning an ordinary scalar immediately. This is not a recommended beginner pattern; generator semantics belong to their later curriculum owner. Throughout the rest of this lesson, all lambdas are ordinary non-generator functions.

## 4. Anonymous callables, callbacks and reuse

A function that accepts another callable defines an interface. It does not require that the supplied function was created with a particular syntax. If the desired behavior is a brief transformation used once, inline syntax can keep the policy close to the place where it is used. If an existing named callable already does the job, pass that directly. A lambda that only forwards its argument adds no benefit unless it adapts the interface.

**D07 — Pass a callable, not a result.**

```python
def transform(value, operation):
    return operation(value)


print(transform(7, lambda n: n + 1))
print(transform("ALPHA", str.lower))
try:
    transform(7, 8)
except TypeError:
    print("TypeError: operation is not callable")
```

Expected output:

```text
8
alpha
TypeError: operation is not callable
```

The first call passes a newly created function; the second passes an existing method descriptor; the third passes a number. `transform` expects a one-argument operation. File 08 explained why checking `callable()` would not establish that argument contract. It is the caller's responsibility to provide a trusted, compatible callable.

In engineering code, avoid wrapping `str.lower` as `lambda text: text.lower()` merely to make the line look functional. Sometimes a wrapper is necessary to bind a second argument or adapt a record, but the simplest compatible callable is usually easier to inspect. Named functions are also easier to mock or replace in a controlled test, although testability depends primarily on interfaces and dependencies, not syntax alone.

## 5. Scope, captured variables and evaluation timing

The lexical scope rules learned in Files 06–07 and closure behavior learned in Files 11–12 apply to lambda functions just as they do to ordinary nested functions. The expression can reference local parameters, lexically enclosing bindings, global names and built-ins. A lambda does not create a snapshot of all surrounding variables. It retains access to the bindings required by its body when applicable.

**D08 — Default evaluation versus free-name lookup.**

```python
def demonstrate():
    offset = 2
    late = lambda value: value + offset
    captured = lambda value, shift=offset: value + shift
    offset = 10
    return late(3), captured(3), captured(3, 4)


print(demonstrate())
```

Expected output:

```text
(13, 5, 7)
```

| Expression | At creation | At call | Result with `3` |
|---|---|---|---|
| `lambda value: value + offset` | Retains access to enclosing binding | Reads current `offset = 10` | `13` |
| `lambda value, shift=offset: value + shift` | Default object is integer `2` | Binds `shift` to default unless overridden | `5` |
| Explicit override | Same function object | Binds `shift` to `4` | `7` |

Defaults retain object references, not deep copies. An explicit override also changes the call. A named factory with a one-argument inner function may be a better interface when the caller should not override the stored configuration. Reuse the detailed late-binding correction from File 12 rather than inventing another hidden shared-state mechanism.

A lambda cannot contain a `nonlocal` statement. If rebinding an enclosing variable is intentionally needed, use a named nested function with an explicit state contract. When inspecting a closure, do not mutate its cells or default objects to change its behavior; configuration should pass through documented interfaces.

## 6. Sorting pairs using lambda keys

### 6.1 The required roadmap example

A sorting key is a callable that receives one record and produces a value used to determine ordering. It does not replace the record in the result. In `sorted(pairs, key=lambda pair: pair[1])`, the input is a sequence of two-element tuples, and the key is the second element, not the tuple's first element. Python's sort obtains each key once per input record on successful execution, then compares keys. Equal keys preserve original relative order (stable sorting).

**D09 — Sort pairs by their second value.**

```python
pairs = [("job-A", 30), ("job-B", 10), ("job-C", 30), ("job-D", 20)]
print(sorted(pairs, key=lambda pair: pair[1]))
print(sorted(pairs, key=lambda pair: pair[1], reverse=True))
print(pairs)
```

Expected output:

```text
[('job-B', 10), ('job-D', 20), ('job-A', 30), ('job-C', 30)]
[('job-A', 30), ('job-C', 30), ('job-D', 20), ('job-B', 10)]
[('job-A', 30), ('job-B', 10), ('job-C', 30), ('job-D', 20)]
```

Paper trace (predict before running):

| Input index | Record | Computed key | Ascending output index |
|---:|---|---:|---:|
| 0 | job-A, 30 | 30 | 2 |
| 1 | job-B, 10 | 10 | 0 |
| 2 | job-C, 30 | 30 | 3 |
| 3 | job-D, 20 | 20 | 1 |

```text
records                 key extraction                order by key
 A,30  ----------------> 30 ----------------------------> B,10
 B,10  ----------------> 10 ----------------------------> D,20
 C,30  ----------------> 30 ----------------------------> A,30
 D,20  ----------------> 20 ----------------------------> C,30

Equal keys retain input order: A precedes C.
```

`reverse=True` reverses the sorting direction but does not reverse the relative order of equal keys. `sorted()` constructs a new list; `list.sort()` mutates the existing list and returns `None`. The new list contains references to the original elements, not recursively copied objects. The guided exercise uses immutable tuples of immutable values so this aliasing does not allow records to change through the returned list.

### 6.2 Key evaluation and failures

**D10 — Observe a key being called once per record.**

```python
seen = []


def observed_key(pair):
    seen.append(pair[0])  # Instrumentation only, not production key design.
    return pair[1]


pairs = [("A", 2), ("B", 1), ("C", 2)]
print(sorted(pairs, key=observed_key))
print(len(seen), sorted(seen))
print(sorted([], key=observed_key))
print(len(seen))
```

Expected output:

```text
[('B', 1), ('A', 2), ('C', 2)]
3 ['A', 'B', 'C']
[]
3
```

This instrumentation is for learning, not a recommendation to append logs inside sorting keys. On an empty input, no key calls are required. If key evaluation raises an exception, sorting fails and a complete result is not returned; do not rely on a partial key-call count as a contractual guarantee. Keys also need meaningful mutually comparable values. A sorting key is not a validator of every property of a record.

**D11 — Diagnose incompatible keys and malformed records.**

```python
try:
    sorted([("A", 1), ("B",)], key=lambda pair: pair[1])
except IndexError:
    print("IndexError: missing second field")
try:
    sorted([("A", 1), ("B", "2")], key=lambda pair: pair[1])
except TypeError:
    print("TypeError: incompatible key types")
```

Expected output:

```text
IndexError: missing second field
TypeError: incompatible key types
```

The first error happens during key extraction; the second during key comparison. A named validation step can reject malformed input with useful messages before any ordering logic runs. Do not silently convert all keys to strings: the ordering of `"10"` and `"2"` differs from numeric ordering. Define a domain-specific missing-value policy rather than allowing arbitrary `None` or mixed types to flow into sorting.

## 7. When to replace a lambda with a named function

A suitable lambda generally answers one immediately apparent question: which field, which simple transformation, or which compact predicate? Named functions make sense when the operation is important enough to require its own vocabulary, documented assumptions, intermediate states, error handling or independent test cases.

| Situation | Appropriate representation | Reason |
|---|---|---|
| Sort a pair by second item | Inline lambda | Small, local extraction |
| Lowercase an ordinary string | Existing `str.lower` callable | Avoid redundant wrapping |
| Public discount calculation | Named `def` | Contract and tests |
| Multi-condition escalation policy | Named `def` | Explain reasons and precedence |
| Stateful callback | Named closure or explicit state | Make effects visible |
| Configurable plugin operation | Allowlisted named callable | Auditability and controlled selection |

### 7.1 Refactor a complex expression without changing behavior

**D12 — Original expression versus named rule.**

```python
jobs = [("A", 2, 8), ("B", 3, 1), ("C", 2, 12), ("D", 2, 8)]
# Deliberately dense reference expression for comparison.
original = sorted(jobs, key=lambda j: (-(j[1] + (2 if j[2] >= 10 else 0)), -j[2]))


def escalation_key(job):
    """Rank by adjusted priority descending, then waiting hours descending."""
    _, priority, waiting_hours = job
    adjusted_priority = priority
    if waiting_hours >= 10:
        adjusted_priority += 2
    return -adjusted_priority, -waiting_hours


refactored = sorted(jobs, key=escalation_key)
print(original)
print(refactored)
print(original == refactored)
```

Expected output:

```text
[('C', 2, 12), ('B', 3, 1), ('A', 2, 8), ('D', 2, 8)]
[('C', 2, 12), ('B', 3, 1), ('A', 2, 8), ('D', 2, 8)]
True
```

Tuple keys compare lexicographically: the first component determines order unless equal, then the second component is considered. Negating numerical components allows ascending sorting to implement descending ranking for those components. It is not a generic method for strings. Here the two components have clearly different meanings. Including a job identifier as a third component would change ties; do not introduce such a change under the guise of refactoring. Both versions assume valid synthetic job tuples. Neither is a complete input boundary until validation is added.

| Job | Base priority | Wait | Adjustment | Key |
|---|---:|---:|---:|---|
| A | 2 | 8 | 0 | (-2, -8) |
| B | 3 | 1 | 0 | (-3, -1) |
| C | 2 | 12 | 2 | (-4, -12) |
| D | 2 | 8 | 0 | (-2, -8) |

The named function exposes the threshold and intermediate value. It can be tested directly at waiting times 9, 10 and 11 without sorting a whole list. If the policy changes, update the named rule deliberately and adjust acceptance criteria before implementation. Refactoring means preserving specified observable behavior; adding validation is a separate, explicit interface change.

## 8. Readability, failures and debugging boundaries

**D13 — Inspect name and exception identity.**

```python
def divide(value):
    return 12 / value


for operation in (divide, lambda value: 12 / value):
    print(operation.__name__)
    try:
        operation(0)
    except ZeroDivisionError:
        print("ZeroDivisionError")
```

Expected output:

```text
divide
ZeroDivisionError
<lambda>
ZeroDivisionError
```

Named functions provide clearer names in ordinary traceback contexts. Lambdas can still appear in a stack trace with file and line information; they are not invisible to a debugger. A single expression can raise multiple distinct exceptions from different parts, which makes a densely packed lambda harder to diagnose. Refactoring does not eliminate errors by itself. Good error handling separates input contract violations from internal defects and avoids suppressing unexpected exceptions.

Use the following review questions before accepting an inline function: can a reader understand the input shape and return type without guessing? Is a new function needed at all? Does the code contain a hidden side effect, a nested conditional or a captured mutable object? Is the behavior used more than once? Is the rule business-critical? Would a descriptive function name convey information that the expression cannot? If several answers point toward complexity, choose `def` and make the policy testable.

## 9. Guided practical exercise — Stable synthetic job ranking

### 9.1 Problem definition and scope

Build two small functions for a local synthetic support-job report. The first demonstrates the required short lambda for sorting pairs. The second uses a named key for a multistep ranking rule and validates all input before sorting. The application displays an ordering only; it does not execute jobs, allocate real resources or make decisions about customers. The numeric policy is deliberately fictional.

**Public functions**

- `sort_pairs(pairs)`: return a fresh list of pairs ordered by ascending numeric value; preserve equal-key input order.
- `rank_jobs(jobs)`: return a fresh list of jobs ordered by adjusted priority descending, then waiting hours descending; preserve equal-key input order.
- `escalation_key(job)`: internal helper for a previously validated job, independently testable. It is not an input-validation API.

### 9.2 Input and output contract

| Field | Rule |
|---|---|
| Collection | Exact built-in `list`; at most 100 records; empty permitted |
| Record | Exact built-in `tuple`; length 2 for pairs, 3 for jobs |
| Identifier | Exact built-in `str`, 1–20 characters, ASCII uppercase letters, digits or hyphen |
| Pair value | Exact built-in `int`, 0–100 inclusive |
| Job priority | Exact built-in `int`, 0–5 inclusive |
| Waiting hours | Exact built-in `int`, 0–48 inclusive |
| Duplicates | Allowed; no deduplication or uniqueness constraint |
| Ownership | New output list every successful call; input list and immutable records preserved |
| Error policy | `TypeError` for type mismatches; `ValueError` for length, shape, character and range violations |

Exact types deliberately exclude `bool`, subclasses, coercion and custom objects. This makes the exercise's domain small and predictable; a real application may support broader inputs using a deliberately specified normalization policy. The identifier is not required to be a real job ID, and even a string made only of hyphens satisfies this specific character contract. No locale-aware collation is performed.

Validation order: check outer type, outer size, then each record in input order. For each record, check record type, shape, identifier type, identifier length, identifier characters, first number type/range and (for jobs) wait type/range. The first failure in that order is reported. All input validation precedes sorting. No partial result is returned on failure, and caller data is not modified.

Ranking policy: for wait ≥ 10 hours, add 2 to priority; otherwise add zero. Higher adjusted priority comes first. If equal, longer waiting time comes first. If both are equal, preserve original order. No hidden identifier tie-breaker is allowed. Use integer arithmetic to avoid floating-point ambiguity.

### 9.3 Acceptance examples before coding

| Input / operation | Expected outcome |
|---|---|
| pairs `[("A",2),("B",1),("C",2)]` | B, A, C |
| pairs `[]` | new empty list |
| jobs `[("A",2,9),("B",2,10)]` | B, A |
| jobs `[("A",4,0),("B",2,10)]` | B, A (equal adjusted priority, longer wait) |
| jobs `[("B",2,10),("A",2,10)]` | B, A (stable tie) |
| jobs `[("A",0,0),("B",5,48)]` | B, A |
| pairs `[("A",True)]` | `TypeError` |
| jobs `[("A",6,10)]` | `ValueError` |
| jobs `[("A",1,49)]` | `ValueError` |
| pairs `[("A",1),("bad",2)]` | `ValueError`, unchanged input |

Pseudocode:

```text
PROCEDURE validate_records(records, width):
    REQUIRE exact list and bounded length
    FOR each record in input order:
        REQUIRE exact tuple and correct width
        REQUIRE valid identifier
        REQUIRE first number in its documented domain
        IF width is 3: REQUIRE waiting hours in its domain
    END FOR

PROCEDURE sort_pairs(pairs):
    VALIDATE pairs with width 2
    RETURN stable ascending order using second field as key

PROCEDURE rank_jobs(jobs):
    VALIDATE jobs with width 3
    RETURN stable ascending order using named escalation_key

PROCEDURE escalation_key(valid_job):
    adjusted = priority
    IF wait >= 10: adjusted = adjusted + 2
    RETURN (-adjusted, -wait)
```

```text
Start -> Validate outer collection -> Validate next record -- invalid --> Raise error
                    |                           |
                    |                   valid / more records
                    |                           | (repeat)
                    +---------------------- all valid
                                                |
                                       Select trusted key
                                                |
                                      Stable sorted new list
                                                |
                                               End
```

### 9.4 Implementation and guided verification

**D14 — Complete standalone implementation and table-driven checks.**

```python
def validate_identifier(identifier):
    if type(identifier) is not str:
        raise TypeError("identifier must be str")
    if not 1 <= len(identifier) <= 20:
        raise ValueError("identifier length")
    allowed = "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789-"
    for char in identifier:
        if char not in allowed:
            raise ValueError("identifier character")


def validate_integer(value, maximum, field):
    if type(value) is not int:
        raise TypeError(f"{field} must be int")
    if not 0 <= value <= maximum:
        raise ValueError(f"{field} range")


def validate_records(records, width):
    if type(records) is not list:
        raise TypeError("records must be list")
    if len(records) > 100:
        raise ValueError("too many records")
    for record in records:
        if type(record) is not tuple:
            raise TypeError("record must be tuple")
        if len(record) != width:
            raise ValueError("record shape")
        validate_identifier(record[0])
        if width == 2:
            validate_integer(record[1], 100, "value")
        else:
            validate_integer(record[1], 5, "priority")
            validate_integer(record[2], 48, "wait")


def sort_pairs(pairs):
    """Return a new stable ascending list of validated (ID, value) pairs."""
    validate_records(pairs, 2)
    return sorted(pairs, key=lambda pair: pair[1])


def escalation_key(job):
    """Build a descending-priority/descending-wait key for a valid job."""
    _, priority, waiting_hours = job
    adjusted_priority = priority
    if waiting_hours >= 10:
        adjusted_priority += 2
    return -adjusted_priority, -waiting_hours


def rank_jobs(jobs):
    """Return a new stable ranked list of validated (ID, priority, wait) jobs."""
    validate_records(jobs, 3)
    return sorted(jobs, key=escalation_key)


def require(condition):
    if not condition:
        raise AssertionError("guided check failed")


def run_guided_checks():
    cases = [
        (sort_pairs, [], []),
        (sort_pairs, [("A", 0)], [("A", 0)]),
        (sort_pairs, [("Z", 2), ("A", 1), ("B", 2)],
         [("A", 1), ("Z", 2), ("B", 2)]),
        (sort_pairs, [("A", 100), ("A", 0), ("A", 0)],
         [("A", 0), ("A", 0), ("A", 100)]),
        (sort_pairs, [("A", 0)] * 100, [("A", 0)] * 100),
        (rank_jobs, [], []),
        (rank_jobs, [("A", 2, 9), ("B", 2, 10)],
         [("B", 2, 10), ("A", 2, 9)]),
        (rank_jobs, [("A", 4, 0), ("B", 2, 10)],
         [("B", 2, 10), ("A", 4, 0)]),
        (rank_jobs, [("Z", 2, 10), ("A", 2, 10)],
         [("Z", 2, 10), ("A", 2, 10)]),
        (rank_jobs, [("A", 0, 0), ("B", 5, 48)],
         [("B", 5, 48), ("A", 0, 0)]),
        (rank_jobs, [("A", 5, 48)] * 100, [("A", 5, 48)] * 100),
    ]
    for operation, records, expected in cases:
        before = records.copy()
        result = operation(records)
        require(result == expected)
        require(result is not records and records == before)
        replay = operation(records)
        require(replay == expected and replay is not result)
        result.clear()
        require(records == before and replay == expected)

    failures = [
        (sort_pairs, (), TypeError, "records must be list"),
        (sort_pairs, [("A", 1)] * 101, ValueError, "too many records"),
        (sort_pairs, [["A", 1]], TypeError, "record must be tuple"),
        (sort_pairs, [("A",)], ValueError, "record shape"),
        (sort_pairs, [(None, 1)], TypeError, "identifier must be str"),
        (sort_pairs, [("", 1)], ValueError, "identifier length"),
        (sort_pairs, [("A" * 21, 1)], ValueError, "identifier length"),
        (sort_pairs, [("a", 1)], ValueError, "identifier character"),
        (sort_pairs, [("A", True)], TypeError, "value must be int"),
        (sort_pairs, [("A", -1)], ValueError, "value range"),
        (sort_pairs, [("A", 101)], ValueError, "value range"),
        (rank_jobs, [("A", 6, 0)], ValueError, "priority range"),
        (rank_jobs, [("A", True, 0)], TypeError, "priority must be int"),
        (rank_jobs, [("A", 1, True)], TypeError, "wait must be int"),
        (rank_jobs, [("A", 1, 49)], ValueError, "wait range"),
        (rank_jobs, [("A", 1, -1)], ValueError, "wait range"),
        (rank_jobs, [("A", -1, 49)], ValueError, "priority range"),
        (rank_jobs, [("A", 1, 1), ("bad", 2, 2)],
         ValueError, "identifier character"),
    ]
    for operation, records, expected_type, expected_message in failures:
        before = records.copy() if type(records) is list else records
        try:
            operation(records)
        except (TypeError, ValueError) as error:
            require(type(error) is expected_type)
            require(str(error) == expected_message)
        else:
            raise AssertionError("expected rejection")
        require(records == before)

    for wait, expected in [(9, (-2, -9)), (10, (-4, -10)), (11, (-4, -11))]:
        require(escalation_key(("A", 2, wait)) == expected)
    print("Guided checks passed: 11 valid cases, 18 rejection cases, 3 key cases")


if __name__ == "__main__":
    run_guided_checks()
```

Expected output:

```text
Guided checks passed: 11 valid cases, 18 rejection cases, 3 key cases
```

The guided check helper uses an explicit conditional rather than the `assert` statement so the checks still execute with Python's `-O` option. This is teaching scaffolding, not a full test framework. Test only the promised messages from our own functions; do not freeze interpreter-generated exception messages as universal contracts.

### 9.5 Dry run and correctness reasoning

Trace the jobs `[('A', 4, 0), ('B', 2, 10), ('C', 2, 9)]`.

| Step | Record | Validated? | Adjusted priority | Key |
|---|---|---|---:|---|
| 1 | A,4,0 | yes | 4 | (-4,0) |
| 2 | B,2,10 | yes | 4 | (-4,-10) |
| 3 | C,2,9 | yes | 2 | (-2,-9) |

The ordering is B, A, C. The adjusted priorities of A and B agree, so the wait component determines their relative order. The wait of C is below the escalation boundary. If a malformed fourth record were present, no sorting would take place because validation completes before the `sorted` call.

**Validation invariant:** at the beginning of each validation-loop iteration, all previously visited records meet the field contracts and the input list is unchanged. Initially no records have been visited; each iteration either validates one record without modifying the input or raises the specified error. At successful termination, all records have been checked. The list and each identifier have explicit finite size bounds. This argument assumes no concurrent changes to input; concurrency is not within this exercise's contract.

**Ordering argument:** each valid record yields a fixed two-integer key, whose ascending lexicographic order corresponds to descending adjusted priority followed by descending waiting time. Python's stable sorting preserves order for equal keys and returns the input elements as a permutation. The validation step does not change records. Consequently, the output contains every original record with the correct multiplicity, has the required ordering, and is a new list. Because records contain only strings and integers in immutable tuples, returning the same record references is sufficient for the specified ownership guarantee.

For pairs, the same argument uses the second integer as the ascending key, with no adjustment. These arguments are conditional on the documented input domain and Python's sorting semantics; they are not a general formal verification of the interpreter or arbitrary objects.

### 9.6 Independent variation — Do before reading any solution

Change the escalation threshold to 12 and the bonus to 1 in a new scratch file. Do not modify the original lesson. Write an independent expected table first for waits 11, 12 and 13, plus two records with equal adjusted priority and different waits. Include at least one stable tie in reverse alphabetical identifier order. Implement the rule with a named function and compare it against a simple manually reasoned oracle. Explain which outputs changed because the requirements changed and which properties stayed the same. Record any mismatch and its cause. Do not merely copy the existing tests and change the implementation until they turn green.

## 10. Independent programming exercises

Complete these without AI-generated solutions on the first attempt. For each, write the contract, examples, pseudocode or a trace, implementation, positive and negative verification and a short decision explanation. The hints are not complete implementations.

### E01 — Sort synthetic inventory pairs

Input is a list of up to 20 `(sku, quantity)` tuples; SKU is a nonempty string of at most 12 characters, quantity is an exact integer from 0 to 50. Return a new list in quantity-descending order with stable ties. Reject wrong collection, record and field types with `TypeError`; reject shape and range problems with `ValueError`. Use an inline key after validation. Test empty input, quantities 0 and 50, duplicate records, equal quantities with IDs `Z` and `A`, Boolean quantities and a malformed tuple. Explain why sorting by the entire tuple would be incorrect. Hint: key extraction and validation serve different purposes.

### E02 — Refactor a service-level label

Given validated exact integer `wait` from 0 to 48 and Boolean `urgent`, classify the result as `escalate` when urgent and wait ≥ 4, otherwise `review` when wait ≥ 12, otherwise `normal`. Write a temporary conditional lambda for comparison, then replace it with a named function using explicit conditions. The public named function validates both inputs and rejects invalid values rather than coercing them. Use a table with waits 3, 4, 11, 12, 48 and both urgency values. Compare only on valid inputs; invalid-input behavior is a new public contract. Include a conflicting input such as `urgent=True, wait=12` to test precedence. Explain why the named rule is easier to extend.

### E03 — Detect an accidental late-bound key

Create three deferred callbacks for fixed integer offsets 1, 4, 7, each accepting one integer argument. Before invocation, change the original loop variable. Predict and demonstrate the defect for callbacks that share an enclosing binding; repair using default capture and then a named factory. Test delayed execution, zero and negative arguments, independent calls and whether explicit override of the default changes behavior. Specify whether the public interface allows override. Reuse File 12 rather than relying on undocumented cell mutation.

### E04 — Choose a callable representation

Design a trusted local transformation table with exact keys `lower`, `length` and `first_char` for nonempty strings up to 20 code points. `lower` returns a string, `length` an integer, `first_char` a one-character string. Reject empty strings, incorrect types and unknown modes with explicit errors. Use existing named callables where sufficient and a short lambda only for simple extraction; then rewrite the extraction as a named function and compare. Document the intentionally mixed return types, their downstream implications and a potential safer uniform interface. Do not use `eval`, arbitrary dynamic attribute selection or external requests.

### Evidence checklist for each exercise

Save source and test files in a separate scratch directory; record interpreter version, manually predicted results, actual outputs, rejection evidence and input-preservation checks. Explain one change without AI assistance and rerun tests after changing it. Do not treat a passing example alone as evidence that all requirements were met.

## 11. Systematic debugging and common mistakes

**D15 — Wrong key versus wrong function.**

```python
pairs = [("Z", 1), ("A", 3), ("B", 2)]
print(sorted(pairs, key=lambda pair: pair[0]))  # Wrong requirement.
print(sorted(pairs, key=lambda pair: pair[1]))
try:
    sorted(pairs, key=(lambda pair: pair[1])(pairs[0]))
except TypeError:
    print("TypeError: key is a result, not a callable")
```

Expected output:

```text
[('A', 3), ('B', 2), ('Z', 1)]
[('Z', 1), ('B', 2), ('A', 3)]
TypeError: key is a result, not a callable
```

| Symptom | Likely root cause | Diagnostic / correction |
|---|---|---|
| Sorted alphabetically instead of numerically | Wrong field index | Trace one record's key by hand |
| `TypeError` before ordering | Key already invoked or invalid signature | Check whether argument is a callable; check expected arity |
| `IndexError` | Malformed record | Validate shape before extracting key |
| `TypeError` comparing keys | Incompatible key types | Specify and validate a homogeneous key domain |
| Same callback result across loop iterations | Shared captured binding | Reuse File 12; test after loop ends |
| Source list changed | Used `list.sort` instead of `sorted` | Test caller state before and after |
| Equal keys appear in different order | Added secondary key or reversed list manually | Define tie policy and test distinct identifiers |
| Error difficult to locate | Dense expression | Refactor intermediate steps into a named function |

Debug in this order: reproduce the smallest input; state expected key values and output order; distinguish key extraction from comparisons; verify validation assumptions; inspect the actual callable; compare observed and predicted output; make the smallest fix; rerun existing tests and add a regression case that failed before the fix. When investigating a failure, avoid broad exception handlers that replace a precise diagnostic with an unrelated fallback.

## 12. Engineering trade-offs, complexity and industry use

### 12.1 An alternative to an inline field accessor

**D16 — Existing standard-library callable factory.**

```python
from operator import itemgetter

pairs = [("A", 5), ("B", 2), ("C", 5)]
print(sorted(pairs, key=lambda pair: pair[1]))
print(sorted(pairs, key=itemgetter(1)))
```

Expected output:

```text
[('B', 2), ('A', 5), ('C', 5)]
[('B', 2), ('A', 5), ('C', 5)]
```

`itemgetter(1)` creates a callable that retrieves the selected item. This is useful when the operation is exactly field extraction. It is not necessarily clearer to someone unfamiliar with the standard library. Choose based on team conventions, contract and readability; do not assume the alternative is faster without measuring the actual workload. The next lesson will develop the larger collection-processing toolkit.

### 12.2 Complexity and resource management

Let `n` be the number of records and `L` the maximum identifier length. Validation takes O(nL) time for the character checks and O(1) auxiliary space for the loop under the bounded exercise model. Numeric fields and tuple width are bounded, so each key calculation is O(1). The sort performs O(n log n) comparisons in the worst case for ordinary bounded keys under CPython's adaptive sorting algorithm; partially ordered data can require fewer comparisons. `sorted` creates a new list with O(n) references and sorting with keys uses additional storage that can be O(n). Total worst-case time under these assumptions is O(nL + n log n), with O(n) extra space. These are analytical bounds, not timings, and Python's language contract does not prescribe a particular sorting implementation.

Since `n ≤ 100` and `L ≤ 20`, the practical exercise needs no large memory allocations, network or external packages. Do not extrapolate this approach to a distributed queue or millions of jobs without considering memory, bounded selection, database ordering, consistency and workload requirements. A lambda does not change the asymptotic cost of an algorithm that calls it. The cost of an expensive callback, comparisons on large objects or remote I/O could dominate sorting; avoid performing remote I/O in keys.

### 12.3 Industry applications

| Context | Appropriate concise key | Prefer named policy when |
|---|---|---|
| Data engineering | `lambda row: row[1]` for a known validated tuple | Missing values, schema changes, normalization or business rules matter |
| ML evaluation | `lambda result: result[1]` for a known metric pair | Metric direction, ties, NaN handling and cohort requirements require a contract |
| AI inference operations | Extract a measured latency from a validated record | Queue scheduling includes deadlines, fairness, admission limits or cost budgets |
| Backend engineering | Extract a synthetic retry count for a local report | Backoff, errors, external effects and retry safety need explicit logic |
| Product analytics | Sort a validated count report | Definitions, exclusions, privacy and attribution need documentation |

These are conceptual illustrations. An ML score is not necessarily a reliable or calibrated basis for decisions; a production ranking system must specify data quality, fairness, metrics, and service constraints. A local sort is not a production scheduler. Maintain the boundary between a programming technique and a deployable business solution.

## 13. Safe execution, evidence and AI-assisted coding verification

Use a local scratch directory and an already installed trusted Python interpreter. Check `python --version` (or `python3 --version` when appropriate). Save a demonstration as a `.py` file using UTF-8; run `python demo.py`. For D14, rerun with `python -O demo.py` to see that the explicit check helper still executes. No installation, network access, elevated privileges, secrets, real customer data or external model calls are needed. Avoid running unknown commands or agent-generated code until reviewed.

Record the source version or hash, interpreter version, input, expected output, observed output, error class, and pass/fail result. Preserve failures as learning evidence. Test inputs at and around each boundary, not just representative middle values. Keep original inputs and outputs separate. Do not fabricate tests or claim that reading a script is equivalent to executing it.

When using AI assistance, first write the ranking rule and expected tie behavior manually. Ask for an explanation or targeted review only after the independent attempt. Compare any proposed rewrite against the original contract, not merely the number of lines. Reject generated changes that weaken validation, remove error tests, alter tie behavior, mutate input, replace stable ordering with arbitrary order, or silently treat `bool` as an accepted quantity. Do not permit AI to replace expected outcomes to conceal a failure. An independent oracle should calculate expected rank using explicit domain comparisons rather than duplicate the key expression. A useful deliberate-defect check is to change `>= 10` to `> 10` and verify that a boundary test detects it; restore the original before proceeding. Never mutate production code to perform this exercise.

Use the prior stage's verification rules and shared evidence template when available. A learner evidence packet should include the actual code, actual output, test design, one corrected failure and a no-AI explanation. A successful local test is not a claim of production readiness or formal curriculum approval.

## 14. Module-level project integration

The module's reusable business-rule function library (`Projects/01-reusable-business-rule-function-library.md`) will combine explicit contracts, defaults, scope management, small testable functions, higher-order behavior and side-effect separation. The named ranking helper provides a possible pattern for reusable rules; the short field-extraction lambda demonstrates when an inline adapter is appropriate. Do not modify or assume the implementation of the future project while studying this file.

Downstream transfer: the personal expense ledger may display validated amount pairs; the log-investigation CLI may order synthetic event summaries; the data-quality pipeline may rank validated issue counts. These are candidate applications, not assertions about existing project interfaces. Keep validation, ranking and output presentation separate; carry exact ties and ownership behavior into integration tests if the project adopts the rule. Do not introduce packages, dependency-injection frameworks or an external execution engine for a simple key. File 10 extends higher-order collection processing; SC04 owns detailed pure-function design and composition, and Module 05 owns deeper collection selection and sorting algorithms.

## 15. Knowledge assessment and mastery verification

Answer these without running code first. Then check with a small program where appropriate.

1. What does evaluating `lambda x: x + 2` produce, and when is the addition performed?
2. Why is a lambda body restricted to an expression rather than an ordinary statement suite?
3. Can a lambda accept keyword-only parameters? Does it support parameter annotations?
4. Is a lambda necessarily pure? Give a counterexample.
5. What does `sorted(pairs, key=lambda p: p[1])` return: keys or original pairs?
6. What happens to equal keys with `reverse=True`?
7. Why does a missing second field fail before key comparison?
8. Explain why capturing a default does not deep-copy a mutable object.
9. Why can the dense escalation rule be represented as a named function without changing ranking?
10. Give an example of a refactor that accidentally changes the tie contract.
11. Explain why a key callable must not be confused with its result.
12. State the difference between a new output list and a deep copy of all records.

### Self-check answers (after independent attempt)

1. A function object; ordinary body calculation occurs at invocation. 2. That is its grammar; a normal `def` supports statement suites. 3. Yes; parameter annotations are not part of lambda syntax. 4. No: calling `append` changes a list. 5. Original elements in key order, not extracted keys. 6. Relative order of equal keys is preserved. 7. Indexing an incomplete tuple raises during key calculation. 8. A default retains an object reference. 9. Preserve the same adjusted-priority and wait ordering and ties. 10. Adding identifier as a third key changes some ties. 11. The sorting mechanism needs an operation it can call on each record. 12. Only the outer list is new; elements are shared references.

### Proposed mastery gate

Score 100 points: conceptual explanations 20, predicted traces 20, guided implementation and negative checks 20, independent variation and one additional exercise 25, debugging and no-AI defense 15. Suggested pass: at least 80/100 and all critical checks (correct tie handling, correct boundary threshold, input preservation, explicit rejection, explanation of late binding and no dynamic execution of untrusted text). If any critical check fails, remediate even if the numerical score passes. The threshold is a lesson-specific practice target, not a replacement for the stage's approved completion requirements.

For remediation, redo the relevant D block by hand, isolate one failed expectation, fix the smallest defect and rerun the original tests. A successful learner must be able to explain both the lambda and named-function versions and modify a requirement independently. The guided script is reference material; copying it is not evidence of mastery.

## 16. Summary and subsequent learning requirements

A lambda creates an ordinary function using one expression. It has normal argument binding and lexical scope, and it may retain references or cause side effects. A short sorting key makes the selected field explicit at the call site. A named function is preferable when a rule requires a descriptive interface, a documented contract, intermediate logic, independent testing or explicit effects. Refactoring is successful when observable requirements, including ties, boundaries and ownership, are preserved.

Before advancing, complete the required pair-sorting trace, the named-rule refactor, the guided verification, one independent variation and the no-AI defense. Record outstanding misconceptions instead of marking them complete. The next scheduled lesson is `10-map-filter-reduce-and-sorting-with-key-functions.md`, which extends this callable model into collection transformations, selection, reduction and key-based sorting. Do not begin that lesson until the current learning requirements have been addressed according to the applicable stage process.
