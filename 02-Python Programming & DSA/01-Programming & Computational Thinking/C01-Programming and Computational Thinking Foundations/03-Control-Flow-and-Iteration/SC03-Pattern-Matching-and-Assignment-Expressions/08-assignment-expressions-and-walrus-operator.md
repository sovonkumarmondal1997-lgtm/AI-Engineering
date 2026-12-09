# 08 — Assignment Expressions and the Walrus Operator

**Module:** `03-Control-Flow-and-Iteration/`  
**Subcategory:** `SC03-Pattern-Matching-and-Assignment-Expressions/`  
**Level:** Beginner → independent foundational programming  
**Suggested study time:** 3–4 hours plus independent practice and remediation.

## 1. Purpose, prerequisites and learning outcomes

Imagine that a program reads a line from a source, checks whether the line is empty, and processes it if it contains data. The program needs the same line for both the decision and the processing. Reading twice is not equivalent to reading once: the second read can consume the next line. A name allows us to retain a value and use it more than once. An assignment expression allows that binding to happen inside the expression that controls the decision.

Python spells this construct `:=`, informally called the **walrus operator**. It is useful for compact, single-evaluation control flow. It is not a new kind of loop, a new comparison, or a replacement for ordinary assignment. Good engineering is about preserving behavior and making state changes understandable, not minimizing the number of lines.

This lesson completes the pattern-matching and assignment-expression subcategory. It builds on the object model from Module 02 and the control-flow, short-circuiting and iterator concepts from the earlier lessons. Its practical focus is bounded parsing, a foundation for future log processing, transaction validation and data ingestion.

By the end, you should independently be able to:

- Distinguish assignment statements, comparisons and assignment expressions.
- Explain what object is evaluated, bound and returned by `:=`.
- Predict the binding and truth value of a condition with comparisons or Boolean operators.
- Use assignment expressions in conditional and iterative contexts without duplicating work.
- Recognize syntax restrictions, including invalid targets and comprehension-related restrictions.
- Trace skipped, failed and repeated evaluations, including stale bindings.
- Design an explicit sentinel protocol that preserves valid falsy data.
- Implement, verify and defend two equivalent bounded processing loops.
- Decide when ordinary assignment is clearer, and explain performance claims with explicit assumptions.

### 1.1 Prerequisite diagnostic

Review Module 02's names and objects, string operations, `None`, truthiness and comparisons. Revisit [File 02](../SC01-Conditionals-Boolean-Logic-and-Expressions/02-short-circuiting-chained-comparisons-and-conditional-expressions.md), [File 03](../SC02-Loops-Iteration-Tools-and-Collection-Predicates/03-for-while-loops-and-loop-control.md), [File 04](../SC02-Loops-Iteration-Tools-and-Collection-Predicates/04-range-enumerate-zip-and-reversed.md), [File 06](../SC02-Loops-Iteration-Tools-and-Collection-Predicates/06-any-all-and-sorted-in-control-flow.md) and [File 07](07-structural-pattern-matching.md).

Predict these results before reading the explanations: `bool(0)`, `0 is None`, `"" == " "`, and `next(iter([]), None)`. The answers are `False`, `False`, `False`, and `None`. A zero can be valid data even when its truth value is false. A whitespace-only string is not an empty string. A default supplied to `next` is used on exhaustion, not for each falsy item. If any answer surprises you, revise the corresponding earlier lesson before moving on.

### 1.2 Learning and execution environment

Use Python 3.12 as the curriculum baseline. Assignment expressions were introduced in Python 3.8; earlier versions reject this syntax during parsing. A compatible, supported interpreter may also be used. Check `python --version` (or `python3 --version`) and record the actual version. Python 3.8 is a historical feature boundary, not an installation recommendation.

Work in a disposable local directory. All examples use synthetic data, standard Python and no external packages, network access, secrets or paid services. Save each runnable `python` block as a separate file and run it using `python example.py`. The two interactive examples require the input specified immediately before them. Append the lab acceptance block to the lab implementation only as instructed. A `text` output block represents a prediction, not evidence that you have executed anything. Other text blocks explicitly labeled pseudocode or invalid syntax are not meant to run.

Predict first, run second, inspect the difference third. Record the first failing case before changing the implementation. The helper functions in this lesson preview reusable behavior; systematic function design, scope and exception handling are covered later. Do not copy real logs, credentials, customer records or other sensitive data into these exercises.

## 2. The mental model: assignment plus a value

An **expression** is a construct evaluated to a value, such as `3 + 4` or `len("abc")`. A **statement** performs an action in the program, such as an ordinary assignment. A **binding** associates a name with an object. An assignment expression evaluates its right-hand expression, binds a simple name to the resulting object, and itself yields that object. Thus, binding and producing a value are two effects of a single construct.

| Syntax | Role | Example | Meaning |
|---|---|---|---|
| `=` | Assignment statement | `count = 4` | Bind `count` to the result |
| `==` | Equality comparison | `count == 4` | Compare two operands |
| `:=` | Assignment expression | `(count := 4)` | Bind `count` and yield the integer 4 |
| `+=` | Augmented assignment statement | `count += 1` | Perform an augmented update; not an expression |

For ordinary built-in integer operands, equality returns a Boolean. More general comparison behavior depends on the operand types. Assignment expressions do not automatically convert their results to Boolean values. A surrounding `if` or `while` then tests the truthiness of the returned value.

### 2.1 Basic example

```python
value = (count := 3 + 4)
print(count, value, count is value)
print(count == 7)
```

```text
7 7 True
True
```

First the addition is evaluated. The name `count` is bound to its result. The expression yields that same result, which ordinary assignment binds to `value`. Both names therefore refer to the same object. The identity result here follows from sharing a reference, not from any assumption about caching small integers. The second print compares numerical values.

In conceptual pseudocode, `result = (name := expression)` behaves like these operations in order: evaluate expression once, bind name, bind result to the very same object. This model is useful for reasoning, although it is not a general mechanical source-code transformation for every context. In particular, moving an assignment out of a short-circuit condition can change whether evaluation happens at all.

### 2.2 References, aliasing and mutation

```python
items = [10, 20]
copy_name = (selected := items)
selected.append(30)
print(items, copy_name)
print(selected is items)
```

```text
[10, 20, 30] [10, 20, 30]
True
```

The assignment expression creates no list copy. Three names now refer to the same mutable list. The `append` operation changes the shared object. The object diagram is:

```text
items ---------+
selected ------+----> list [10, 20, 30]
copy_name -----+
```

Name binding and mutation are different. Rebinding `selected` later would not change the other two names. When the right-hand expression constructs a new object, that construction may allocate memory; the assignment-expression operator itself does not request a deep or shallow copy. The exact lifetime of an object depends on the references retained and the runtime. Avoid inferring a physical memory address from a conceptual diagram.

### 2.3 Evaluation once versus duplicated evaluation

```python
readings = iter([12, 0, 90])
if (reading := next(readings)) >= 10:
    print("accepted", reading)
print("next", next(readings))
```

```text
accepted 12
next 0
```

The first call consumes one item. It binds `reading` to 12. The comparison checks 12 and selects the body, which uses the retained value. The next read produces 0, proving that the condition did not read the second item. The following ordinary-assignment pattern is equally single-evaluation: `reading = next(readings)` followed by `if reading >= 10:`. The benefit of the walrus here is structural convenience, not a magical reduction compared with already-correct explicit assignment.

A faulty alternative would compare `next(readings)` and then call it again in the body. The body would receive a different value or raise an exhaustion exception. This matters in database cursors, stream consumers, random sampling and external calls: a repeated evaluation can have observable effects even if two calls look identical in source code.

## 3. Conditional usage and operator precedence

### 3.1 A value in an `if` condition

```python
message = "  OK  "
if cleaned := message.strip():
    print("nonempty", cleaned)
else:
    print("empty")
print(repr(cleaned))
```

```text
nonempty OK
'OK'
```

A string with surrounding spaces is normalized once. The result `"OK"` is bound to `cleaned`, and its truth value is true. For a string consisting entirely of spaces, the binding would still occur, but the resulting empty string would make the branch false. The name is not automatically cleared just because the branch is skipped.

In a simple top-level `if` or `while` test the parentheses are optional. Use them to clarify grouping when the assignment is only one part of a larger expression. Do not confuse optional parentheses with a rule that they are never needed.

### 3.2 The most important precedence trap

```python
label = "abcd"
if length := len(label) > 3:
    print(length, type(length).__name__)
if (length := len(label)) > 3:
    print(length, type(length).__name__)
```

```text
True bool
4 int
```

The first condition groups as `length := (len(label) > 3)`. The comparison occurs before binding; `length` receives `True`. The second groups as `(length := len(label)) > 3`. The name receives the integer before the comparison. Both branches execute, so a test checking only branch selection would miss the difference. Check the value and type as well as the branch.

Trace the two conditions:

| Step | Unparenthesized | Parenthesized |
|---|---|---|
| Evaluate `len` | 4 | 4 |
| Next action | Compare 4 > 3 | Bind `length` to 4 |
| Next action | Bind `length` to True | Compare 4 > 3 |
| Decision | True | True |
| Retained value | Boolean True | Integer 4 |

The assignment-expression operator binds less tightly than comparisons, arithmetic, `not`, `and`, `or` and conditional expressions. It binds more tightly than a comma in the contexts where it is allowed. Use explicit parentheses rather than relying on memorizing the entire precedence table. Parentheses cannot make a prohibited assignment target legal.

### 3.3 Boolean grouping and fallback values

```python
raw = ""
fallback = "unknown"
if name := raw or fallback:
    print("grouped RHS", repr(name))
if (name := raw) or fallback:
    print("grouped binding", repr(name))
```

```text
grouped RHS 'unknown'
grouped binding ''
```

Both conditions are truthy, but the captured objects differ. In the first, `or` chooses the fallback before `name` is bound. In the second, `name` is bound to the original empty string, and the enclosing Boolean expression then chooses the fallback. An engineer must know which value is intended to be retained. The same issue appears when a valid numeric zero, an empty response or an empty collection has a meaning different from missing data.

### 3.4 `elif` and first-eligible branch

```python
raw = "  0  "
if (cleaned := raw.strip()) == "":
    result = "blank"
elif cleaned.isascii() and cleaned.isdecimal():
    result = f"number {int(cleaned)}"
else:
    result = "invalid"
print(result)
```

```text
number 0
```

The first condition binds the cleaned value even though the comparison is false. The `elif` can safely reuse it because the first test necessarily ran and completed successfully. `isascii` and `isdecimal` together restrict the token to ASCII decimal characters; this tiny demonstration uses a fixed short input. For untrusted input, specify a length cap before conversion, as in the guided lab. Do not place assignments in later `elif` tests if the value must also exist when an earlier case wins.

## 4. Short-circuit evaluation, skipped bindings and state

### 4.1 A false left operand prevents binding

```python
allowed = False
score = 80
if allowed and (score := 99) > 90:
    print("review")
print(score)
allowed = True
if allowed and (score := 99) > 90:
    print("review")
print(score)
```

```text
80
review
99
```

With `and`, a falsy left operand prevents evaluation of the right operand. In the first condition the assignment expression is never evaluated and `score` retains its old value. In the second condition it is evaluated and the score is rebound. Similarly, `or` skips its right operand if the left operand is truthy. A name might be missing entirely rather than merely stale if it had not been initialized.

### 4.2 An unbound name is not an empty value

```python
enabled = False
if enabled and (sample := 5):
    print(sample)
try:
    print(sample)
except NameError:
    print("not bound")
```

```text
not bound
```

The example uses a narrow exception handler as a preview to demonstrate the error. At module level, reading a name that does not exist raises `NameError`. Within a function, a local name read before binding can raise `UnboundLocalError`, a subclass of `NameError`. Do not catch these exceptions as normal business logic; arrange your control flow so every necessary binding occurs before use. A clear initialization or an explicit branch is usually better than relying on a condition that may skip assignment.

### 4.3 Failed right-hand evaluation leaves the old binding

```python
value = 7
try:
    if (value := int("not-a-number")) > 0:
        print(value)
except ValueError:
    print("conversion failed", value)
```

```text
conversion failed 7
```

The right side must produce a result before the binding happens. Here conversion raises an exception, so no new binding to `value` occurs. This does not imply that evaluation was side-effect-free: other expressions might have modified an object or consumed input before failing. An assignment expression is not an atomic transaction or rollback mechanism.

### 4.4 A distinct missing-value test preserves zero

```python
record = {"count": 0}
if count := record.get("count"):
    print("truthiness accepted")
else:
    print("truthiness rejected", count)
if (count := record.get("count")) is not None:
    print("presence accepted", count)
```

```text
truthiness rejected 0
presence accepted 0
```

The first condition asks whether the retrieved value is truthy. The second asks whether it is not `None`. They are different requirements. `dict.get` with its default returns `None` for both a missing key and a present key with value `None`; if the distinction matters, check membership or use a distinct sentinel object. Presence is not validation: a present string or Boolean still requires domain checks if the contract requires an integer.

## 5. Iterative usage and sentinel-controlled input

A **sentinel** is a designated value representing a control condition, such as end of input. It must be distinguishable from valid data. A **read** may advance an iterator, consume an input line or perform another operation. A loop with an assignment expression can combine acquisition and its stopping test, retaining the value for the body.

### 5.1 In-memory trace

```python
source = iter(["A", "B", "", "C"])
while (line := next(source, "")) != "":
    print(line)
print("stop", repr(line))
print("remaining", next(source))
```

```text
A
B
stop ''
remaining C
```

This small demonstration deliberately uses the same sentinel for exhaustion and a blank string, so it cannot tell which occurred. The guided lab will use a distinct EOF sentinel. A finite source ensures that the example terminates even if no blank occurs.

| Condition evaluation | Read value | Bound `line` | Enter body? | Remaining source |
|---|---|---|---|---|
| 1 | A | A | yes | B, empty, C |
| 2 | B | B | yes | empty, C |
| 3 | empty | empty | no | C |

The condition is evaluated three times for two body iterations. The sentinel is consumed by the condition even though the body is skipped. The remaining `C` is untouched until the final explicit read. This is why counting body iterations alone does not necessarily tell you how many reads occurred.

### 5.2 The required console-input comparison

The core pattern is `while (line := input()) != "":`. `input()` returns text after removing a trailing newline; pressing Enter on an otherwise empty line yields `""`. End-of-file is different: `input()` raises `EOFError`, rather than returning an empty string. Spaces remain spaces unless you explicitly normalize them. For a real interactive program, also decide how to limit attempts, handle EOF, and respond to interruptions. A count cap is not a wall-clock timeout: input can wait for a user.

**Interactive example A — walrus form.** Run with three input lines: `A`, `B`, and a blank line. A supplied blank line is represented by the final extra newline (`A\nB\n\n`). No real personal information is needed. The bound is three read attempts; the counter tracks processed nonblank lines, not attempts.

```python
# INTERACTIVE WALRUS
processed = 0
try:
    while processed < 3 and (line := input()) != "":
        processed += 1
        print("item", repr(line))
    if processed == 3:
        print("limit")
    else:
        print("blank")
except EOFError:
    print("eof")
```

```text
item 'A'
item 'B'
blank
```

Here `processed` counts nonblank lines, not all successful reads; the blank consumes one read in the test without updating the counter. There can still be at most three input attempts: after three nonblank lines the guard becomes false; otherwise the blank or EOF stops the loop. In the guided lab the consumed-token count is tracked explicitly, including the blank. Choose names that distinguish processed values from acquisition attempts.

**Interactive example B — ordinary-assignment form.** Supply the identical input. No walrus is needed.

```python
# INTERACTIVE EXPLICIT
processed = 0
try:
    while processed < 3:
        line = input()
        if line == "":
            print("blank")
            break
        processed += 1
        print("item", repr(line))
    else:
        print("limit")
except EOFError:
    print("eof")
```

```text
item 'A'
item 'B'
blank
```

Both scripts read each required line once and produce identical output under the stated input contract. The explicit version makes the acquisition and stop decision visible in separate statements. In both cases, a blank or EOF ends processing without being printed as an item. If input is interrupted with Ctrl+C, normal Python interruption behavior is allowed to propagate; the example performs no persistent writes and needs no rollback. In production, timeout, cancellation and bounded line size require appropriate I/O facilities and are separate concerns.

Predict the behavior for empty standard input, a single blank line, a single line containing one space, three nonblank lines, and four nonblank lines. Empty standard input leads to `eof`; a blank leads to `blank`; a space is an item; and the fourth line is not requested if three nonblank lines were already processed. Write these predictions before running them.

### 5.3 Guard order prevents unnecessary consumption

```python
source = iter([10, 20, 30])
remaining = 2
while remaining > 0 and (number := next(source, None)) is not None:
    print(number)
    remaining -= 1
print("unconsumed", next(source))
```

```text
10
20
unconsumed 30
```

`remaining > 0` is evaluated first. Once false, the next read is skipped. Reversing the two operands would consume 30 before discovering that no capacity remains. With actual I/O, that can mean discarding a record or spending money on an unnecessary request. Keep admission checks before acquisition. This example's source contains only integers, so `None` is an unambiguous exhaustion marker. A source that permits `None` as data needs a distinct sentinel instead.

### 5.4 Empty file line versus EOF (preview)

```python
from io import StringIO

stream = StringIO("A\n\nB\n")
while (line := stream.readline()) != "":
    print(repr(line))
stream.close()
```

```text
'A\n'
'\n'
'B\n'
```

`StringIO` simulates a text stream entirely in memory. The blank file line is `"\n"`; the exhaustion result from `readline()` is `""`. Do not strip a line and then treat its emptiness as EOF unless your protocol explicitly stops on blank lines. Actual file opening, encodings, resource management and exception design are later lessons. This example demonstrates only the control-flow distinction, without accessing the filesystem. An unbounded real stream may never reach EOF; use appropriate cancellation and limits.

## 6. Grammar, restrictions and scope

Assignment expressions bind a **simple identifier**: a name such as `count` or `line`. They cannot directly target an attribute, subscript or destructuring pattern. An ordinary assignment supports those forms. `:=` also does not have an augmented-assignment counterpart; use `count += 1` or, if there is a genuine expression-context requirement, `(count := count + 1)`. The latter first reads the old value, so `count` must already be bound.

### 6.1 Parentheses and legal contexts

| Context | Example | Rule |
|---|---|---|
| Whole `if`/`while` test | `if name := text.strip():` | Parentheses optional |
| Expression statement | `(name := 4)` | Parentheses required |
| RHS of ordinary assignment | `result = (name := 4)` | Parentheses required around named expression in this form |
| Positional argument | `print(name := 4)` | Parentheses around the named expression optional |
| Keyword argument value | `print(value, end=(suffix := "!"))` | Parenthesize named expression |
| Conditional expression branch | `(name := 4) if ready else 0` | Parenthesize named expression |
| Comprehension filter | `[n for n in values if (m := n * 2) > 3]` | Parenthesize named expression |
| `assert`, `with`, slice, lambda body | `assert (name := 4)` | Parenthesize named expression where legal |

These are context-specific examples, not a promise that every nested combination is legal. In particular, comprehension iterable expressions and certain scope combinations are prohibited regardless of parentheses. The keyword argument example binds the name `suffix` and passes `!` as the value of `end`; it does not create a keyword argument named `suffix`.

```python
print(number := 5)
result = (number := 8)
print(result, number)
print("done", end=(ending := "!"))
print(ending)
```

```text
5
8 8
done!!
```

### 6.2 Deliberately invalid syntax — read, do not paste as a normal program

```text
number := 5
result = number := 5
(obj.value := 1)
(items[0] := 1)
((a, b) := (1, 2))
print(end=ending := "!")
[n for n in (values := [1, 2])]
[(n := 0) for n in [1, 2]]
```

Each line is invalid when compiled separately. The first two require parentheses around a legal named expression. The next three violate the simple-name target rule. The sixth needs parentheses. The seventh puts a named expression in a comprehension iterable; the eighth attempts to rebind an iteration variable. For these last two, moving the assignment outside the comprehension or choosing an ordinary loop is preferable. An exception handler inside the same invalid script cannot rescue a parse-time syntax error; the script does not begin normal execution.

### 6.3 The f-string colon trap

```python
number = 7
print(f"{number:=4}")
print(number)
print(f"{(number := 4)}")
print(number)
```

```text
   7
7
4
4
```

In the first interpolation, the colon begins the format specification; `=4` is a numeric formatting instruction (sign-aware alignment and width four), not assignment. The name remains 7. The parenthesized expression in the third line actually binds 4. Mixing binding and formatting is usually unnecessary and can be misleading during code review. Prefer computing a value first, then formatting it.

### 6.4 Binding lifetime and comprehensions (preview only)

```python
flag = True
if flag and (status := "ready"):
    print(status)
print(status)
last = None
lengths = [last for word in ["a", "bbb", "cc"]
           if (last := len(word)) >= 2]
print(lengths, last)
```

```text
ready
ready
[3, 2] 2
```

An `if` or `while` block does not create a new ordinary local scope. The name remains available in its surrounding scope once it has been bound. An assignment expression inside a comprehension normally binds its target in the enclosing scope of the outermost comprehension, not the comprehension's iteration-variable scope. A generator expression may evaluate its body later, so its binding may not occur until consumption. Global and nonlocal declarations are respected where applicable; lambda bodies have their own function scope. A comprehension that would bind an assignment-expression name into a containing class scope is not allowed. These are important recognition rules; systematic scope analysis and comprehension design belong to Modules 04 and 05.

### 6.5 Short-circuit witnesses from `any` and `all`

```python
bad = None
if any((bad := n) < 0 for n in [5, 0, -2, -7]):
    print("first negative", bad)
if not all((checked := n) >= 0 for n in [2, -3, -4]):
    print("first counterexample", checked)
```

```text
first negative -2
first counterexample -3
```

The assignment retains the item being examined as the generator advances. `any` stops at the first truthy predicate; `all` stops at the first falsy predicate. This makes the captured item useful inside the branch proving that a witness exists. If there is no witness, the name may instead hold the final examined item, a prior value, or be unbound if nothing was examined. Do not read it as a match in that case. In more involved logic, the explicit search loop from File 05 may be easier to maintain.

## 7. Choosing the construct and analyzing its costs

### 7.1 Readability is an engineering requirement

| Situation | Suitable approach | Reason |
|---|---|---|
| Compute a value once and branch immediately | Named expression or ordinary assignment | Both retain the value |
| Acquire a value and test a simple stop sentinel | Named expression in `while` | Keeps acquisition near the termination test |
| Several dependent state changes | Ordinary statements | Easier tracing and debugging |
| Need to assign to an attribute or list element | Ordinary assignment | Named expression cannot target it |
| Use a retained value across independent branches | Explicit initialization and assignment | Avoid skipped or stale bindings |
| Complex parsing with multiple failures | Separate steps | Clear validation, error handling and logging |

A shorter line is not necessarily simpler. For example, nesting three named expressions inside one condition forces a reviewer to reconstruct ordering, short-circuit paths and variable lifetime. Prefer one obvious binding when using the operator. Use descriptive names, keep the surrounding condition short, and refactor when the condition carries more than one independent responsibility. Never assume changing a loop to use `:=` improves its correctness or speed.

### 7.2 Cost model with a worked example

Suppose a text normalization step scans a string of length `m`. Its time is proportional to `m` in the ordinary string case, and its result may allocate a new string. With `n` input lines of bounded length `m`, one scan per line gives a processing bound of `O(nm)`. Two identical scans give at most about twice the scan work, still `O(nm)` in asymptotic notation. A correct explicit assignment and a correct assignment expression each evaluate the normalization once. No universal speedup follows from choosing one syntax over the other.

If one loop consumes at most five input tokens, and each accepted token has at most three decimal characters, the maximum accepted total is `5 × 999 = 4995`. A blank token counts against the consumption cap but adds nothing to that total. The number of processed tokens is bounded; the source may itself retain a larger collection or produce an enormous string. A check on a string's length after acquisition is not a guarantee of bounded upstream allocation. A real service needs upstream message-size limits, I/O timeouts, cancellation and backpressure.

For fixed-size valid tokens, the reference loop's own retained state is a constant number of values and counters: `O(1)` additional state under a bounded-value model. If the cap is generalized to `k`, the number of acquisitions is at most `k`, and for a maximum accepted token size `d` the validation cost is at most `O(kd)` character checks, excluding acquisition and integer arithmetic cost. Arbitrary-size integers and arbitrary iterators need additional cost assumptions. The lab is not a memory benchmark and makes no byte-level memory guarantees.

### 7.3 Industry applications and boundaries

- **Software/backend engineering:** acquire a parsed header once and test it before use. Keep authorization, parsing and validation separate; a truthy header is not evidence of authorization.
- **Data engineering:** pull a row or chunk and test a precise sentinel. Distinguish an empty row from the end of a file; do not drop valid zero-valued records.
- **DevOps and SRE:** retain a short health-check result for both threshold checking and reporting. Do not repeat external probes or log secret-bearing raw responses. A retry must have an explicit budget and policy.
- **ML/MLOps:** capture an already-computed feature or validation result, preserving zero as valid data. A named expression does not establish model quality, schema correctness or statistical validity.
- **Generative AI and agents:** retain a tool-response status for routing without calling the tool twice. Do not use the operator to hide side effects or bypass approval. The lesson performs no live tool or API action.
- **AI infrastructure:** enforce work admission before acquisition in queue-processing code. Real distributed systems also require acknowledgement, cancellation, concurrency and recovery semantics that this single-process demonstration does not address.

## 8. Systematic debugging and failure patterns

Use a state table to separate evaluation, binding, comparison and side effects. When a condition behaves unexpectedly, ask whether the RHS executed, what object was returned, what name was bound, what subsequent Boolean conversion occurred, and which source elements were consumed. Inspect a minimal synthetic reproduction before changing the larger program.

| Symptom | Likely cause | Correction / verification |
|---|---|---|
| Stored variable is `True`, not an integer | Comparison grouped inside RHS | Parenthesize the binding, test value and exact type |
| Name retains an older value | Short-circuit skipped assignment | Move required binding to a separate statement or narrow its use |
| Name is unbound | No successful evaluation | Initialize explicitly or only read on a proven branch |
| Every second record disappears | Duplicated read | Bind once, instrument acquisition count |
| Zero is lost | Truthiness used as presence | Compare with the specified missing-value sentinel |
| Last record disappears at capacity | Read occurs before budget check | Put the budget check first |
| Blank line treated as EOF | Sentinel protocol conflates two cases | Use distinct markers or explicit EOF exception handling |
| SyntaxError | Invalid target or parentheses context | Inspect grammar, compile isolated snippet |
| Unexpected data retained after loop | Last binding is sentinel or last item | Derive results from explicit counters; do not assume last variable is valid |
| Code is hard to explain | Too much state hidden in expression | Rewrite as ordinary statements and preserve tests |

A code review must inspect both the condition and its consumers. An AI-generated rewrite that produces the same output for a single happy path may nevertheless perform additional reads, alter exception handling, reject zero, or change the stopping reason. Write the expected behavior and consumption budget before requesting assistance. Compare with the original implementation on invalid, empty and limit cases; do not change tests to fit a generated solution. A tool's claim that it ran tests is not execution evidence until you can inspect and reproduce the results.

## 9. Guided lab — bounded numeric token intake

**Difficulty:** intermediate foundational programming. **Purpose:** compare walrus and explicit loops under an identical input, output and termination contract. This exercise reinforces the later module-level transaction classifier without implementing or modifying that project. Work only with synthetic in-memory tokens.

### 9.1 Contract and requirements

The source is an ordinary finite iterable of synthetic tokens, or a cooperative iterator that produces a token or signals exhaustion promptly. Each acquisition is a call to `next`. The function must not assume that tokens are truthy, or that all tokens are strings. Custom iterator failures other than normal exhaustion are outside the classification contract and propagate; handling transport failures is a separate design task.

- Consume at most five tokens, counting both valid and invalid tokens and a blank terminator. Do not probe a sixth token or check EOF after the fifth successful nonblank read.
- An exact built-in empty string `""` terminates processing with reason `blank`. It counts as consumed but is neither accepted nor invalid. A blank at position five takes precedence over the capacity reason.
- Exhaustion before a blank or capacity returns reason `eof`. A unique private object distinguishes exhaustion from actual `None` data. `None` is invalid, not EOF.
- A valid token is an exact built-in string containing one to three ASCII decimal digits. Leading zeros are permitted. Convert it to an integer and add it to the running total. Zero is valid.
- Any other token is invalid, including whitespace, signs, Unicode decimal digits, decimal points, four-digit strings, Boolean values and non-string objects. Count it and continue, without logging raw content.
- If five nonblank tokens are consumed, stop with reason `limit` without probing the source again, even if it happens to be exhausted at that exact position.
- Return a tuple `(reason, consumed, accepted, invalid, total)`. The counters are nonnegative. No persistent side effects or external I/O are permitted. The iterator advances by design; the original collection is not modified by the loop.

The grammar and five-token limit are instructional choices. This is not a general financial parser. There is no currency, floating-point arithmetic or authorization decision. The read count does not constrain the time that an arbitrary source takes to return a single item.

### 9.2 Design before coding

Separate acquisition, stopping, validation and aggregation. Write expected outcomes before implementing. For `["10", "bad", "0", "", "999"]` the result is `("blank", 4, 2, 1, 10)`: the fifth token must remain unconsumed. For `["0"]` the result is `("eof", 1, 1, 0, 0)`. For five nonblank tokens there is no EOF probe; the reason is `limit`.

Pseudocode:

```text
initialize counters and unique end marker
while capacity remains:
    acquire next token, or detect exhaustion
    if exhausted: stop with eof
    increment consumed
    if token is exact empty string: stop with blank
    if token violates grammar: increment invalid; continue
    increment accepted; add numeric value
stop with limit when capacity exhausted
return summary
```

Flowchart:

```text
START -> initialize -> capacity remaining? -- no --> return limit
                           | yes
                           v
                         acquire
                           |
                     exhausted? -- yes --> return eof
                           | no
                     count consumed
                           |
                        blank? -- yes --> return blank
                           | no
                         valid?
                       /        \
                    yes          no
                count + sum   count invalid
                       \        /
                        back to capacity test
```

Before reading the solution, explain why the acquisition must follow the capacity check, why invalid tokens count against the limit, and why `None` cannot serve as the exhaustion sentinel under this contract.

### 9.3 Reference implementations

Save this entire block as `token_intake.py`. The two implementations share the same grammar but independently express acquisition and exit. The small helper functions are previews for repeatable testing; read `return` as ending the current function and yielding its result to the caller.

```python
# LAB IMPLEMENTATION
def valid_token(raw):
    return (type(raw) is str and 1 <= len(raw) <= 3
            and raw.isascii() and raw.isdecimal())


def intake_walrus(lines):
    source = iter(lines)
    eof = object()
    consumed = accepted = invalid = total = 0
    while consumed < 5 and (raw := next(source, eof)) is not eof:
        consumed += 1
        if type(raw) is str and raw == "":
            return "blank", consumed, accepted, invalid, total
        if not valid_token(raw):
            invalid += 1
            continue
        accepted += 1
        total += int(raw)
    reason = "limit" if consumed == 5 else "eof"
    return reason, consumed, accepted, invalid, total


def intake_explicit(lines):
    source = iter(lines)
    eof = object()
    consumed = accepted = invalid = total = 0
    while consumed < 5:
        raw = next(source, eof)
        if raw is eof:
            return "eof", consumed, accepted, invalid, total
        consumed += 1
        if type(raw) is str and raw == "":
            return "blank", consumed, accepted, invalid, total
        if not valid_token(raw):
            invalid += 1
            continue
        accepted += 1
        total += int(raw)
    return "limit", consumed, accepted, invalid, total


print(intake_walrus(["10", "bad", "0", "", "999"]))
print(intake_explicit(["10", "bad", "0", "", "999"]))
```

```text
('blank', 4, 2, 1, 10)
('blank', 4, 2, 1, 10)
```

The `object()` calls create private identity markers. `next(source, eof)` returns that marker only on exhaustion; it does not suppress arbitrary exceptions. The walrus implementation uses a chained Boolean condition: if the capacity check is false, acquisition is skipped. Otherwise `raw` receives the item or sentinel before the identity test. On EOF the loop ends without incrementing the consumption counter. The explicit version handles that exit immediately. Both return on a blank without processing later items.

The grammar helper checks the type before using string operations. Short-circuiting ensures `len` and string methods are not attempted on other types. Checking length before numeric conversion prevents converting an enormous decimal string. An empty string is checked as a separate protocol event before the grammar check. Invalid tokens cannot add to the accepted count or total. The lab uses exact built-in types to keep the contract straightforward and avoid arbitrary subclass behavior.

### 9.4 Trace and correctness reasoning

| Acquisition | Value | Consumed | Accepted | Invalid | Total | Action |
|---:|---|---:|---:|---:|---:|---|
| 1 | `"10"` | 1 | 1 | 0 | 10 | add |
| 2 | `"bad"` | 2 | 1 | 1 | 10 | continue |
| 3 | `"0"` | 3 | 2 | 1 | 10 | add zero |
| 4 | `""` | 4 | 2 | 1 | 10 | return blank |
| not acquired | `"999"` | 4 | 2 | 1 | 10 | untouched |

After any completed nonblank processing step, `consumed == accepted + invalid`. At a blank return, `consumed == accepted + invalid + 1`. These are useful consistency checks, not by themselves a proof of correct classification: an incorrect implementation could exchange accepted and invalid counts and still satisfy the equation. The total must also equal the sum of accepted numeric tokens, and the stop reason must match the first applicable stopping event. At most five successful reads occur. There can be one failed EOF probe only when fewer than five tokens have been consumed; hence even the total number of attempts never exceeds five. Formal loop-invariant and termination proofs are developed in the next lesson.

### 9.5 Fixed acceptance cases

Append the following block to the implementation file and run it without Python's optimization option `-O`, because this lesson uses `assert` as a teaching test mechanism. These expected outcomes are fixed by the written contract. Do not replace them with results obtained from the implementation. Each case runs against both functions. The checks also verify that the input list is unchanged and that the remainder matches the predicted consumption.

```python
# LAB ACCEPTANCE
cases = [
    ([], ("eof", 0, 0, 0, 0)),
    ([""], ("blank", 1, 0, 0, 0)),
    (["0"], ("eof", 1, 1, 0, 0)),
    (["000"], ("eof", 1, 1, 0, 0)),
    (["999"], ("eof", 1, 1, 0, 999)),
    (["1000"], ("eof", 1, 0, 1, 0)),
    ([" "], ("eof", 1, 0, 1, 0)),
    (["+1"], ("eof", 1, 0, 1, 0)),
    (["-1"], ("eof", 1, 0, 1, 0)),
    (["1.0"], ("eof", 1, 0, 1, 0)),
    (["١"], ("eof", 1, 0, 1, 0)),
    (["²"], ("eof", 1, 0, 1, 0)),
    ([True], ("eof", 1, 0, 1, 0)),
    ([0], ("eof", 1, 0, 1, 0)),
    ([None, "2"], ("eof", 2, 1, 1, 2)),
    (["10", "bad", "0", "", "999"], ("blank", 4, 2, 1, 10)),
    (["1", "2", "3", "4", "5"], ("limit", 5, 5, 0, 15)),
    (["1", "2", "3", "4", "5", "6"], ("limit", 5, 5, 0, 15)),
    (["1", "2", "3", "4", "", "6"], ("blank", 5, 4, 0, 10)),
    (["bad"] * 6, ("limit", 5, 0, 5, 0)),
    (["999"] * 5, ("limit", 5, 5, 0, 4995)),
    (["", "9"], ("blank", 1, 0, 0, 0)),
    (["01", " 2", "3 ", "4\n"], ("eof", 4, 1, 3, 1)),
    (["0000", "000", "9", "x", "0", ""], ("limit", 5, 3, 2, 9)),
    (["9" * 10000], ("eof", 1, 0, 1, 0)),
    ([b"1", [], {}, "7"], ("eof", 4, 1, 3, 7)),
]
for index, (items, expected) in enumerate(cases, start=1):
    for intake in (intake_walrus, intake_explicit):
        before = items.copy()
        source = iter(items)
        actual = intake(source)
        assert actual == expected, (index, intake.__name__, actual, expected)
        assert items == before, index
        assert list(source) == before[expected[1]:], index
print("26 fixed cases passed for both implementations")
```

```text
26 fixed cases passed for both implementations
```

The remainder assertion detects an extra successful read but cannot detect an extra failed EOF probe on an already-exhausted iterator. To verify the full acquisition contract, instrument `__next__` or use a controlled test source that raises an error if queried after its budget. This is a testing preview: the distinction between visible output and operational effects is central to future reliable engineering. The separate review uses such an instrumented source; the learner should independently recreate a consumption check or explain it in pseudocode before consulting verification code.

### 9.6 Guided debugging and independent variation

Run the fixed tests on a disposable copy. Temporarily reverse the two operands in the walrus loop condition. Predict which case exposes extra consumption. Then run the test; restore the original and verify a clean pass. A five-item exact-capacity source may conceal the extra failed read, so test both an exact five-token source and a longer source. Next, try treating `None` as EOF instead of using a private sentinel. Predict the changed result for `[None, "2"]`. Do not edit expected values to match defects.

Now independently change the contract to a four-token budget and maximum two ASCII digits per valid token. Decide the new maximum total, update a separate expected-case table, and implement both styles without copying the reference functions. Include a blank at the fourth position, a fifth token that must remain unread, valid zero, `99`, `100`, and EOF after fewer than four tokens. Record your design choices and prove both functions obey the changed contract. Hints, in order: (1) write termination policy, (2) separate acquisition from validation, (3) derive a counter equation. No full solution is supplied for the variation.

## 10. Independent programming exercises

Complete these without AI-generated solutions first. Use a local editor and the interpreter; official documentation is permitted. For each, deliver a short problem statement, pseudocode or flowchart, expected-case table, implementation, actual execution record, complexity explanation and one independently introduced defect with a test that detects it. Keep the original guided code unchanged.

### Exercise A — Preserve the valid zero (beginner)

**Objective:** distinguish presence from truthiness and control assignment precedence. Given a dictionary with an optional `quantity`, classify a missing key or a `None` value as `missing`, exact nonnegative integers as `valid`, and everything else as `invalid`. Write a conventional version and a version that binds the result inside an appropriate test. Use no network or persistent storage. Examples: `{}` → missing; `{"quantity": 0}` → valid; `{"quantity": True}` → invalid; `{"quantity": -1}` → invalid. Check `None`, an empty string and a positive integer. Hints: retrieve once; distinguish identity from truthiness; check exact type before comparison. Acceptance: equivalent outputs and exact value/type checks across all cases, plus an explanation of why `if quantity := ...` is insufficient. Discuss fixed-record validation costs under bounded field sizes.

### Exercise B — First threshold witness (intermediate)

**Objective:** connect File 06's short-circuit predicates to a retained witness. Given a finite list of exact integers in the range 0–100, report the first value strictly above 80 or the string `none` if absent. Inputs are already validated for this exercise. Produce an explicit `for` solution and an `any`/assignment-expression solution, and record examined positions. Examples: `[0, 81, 95]` → 81 after two examined items; `[80]` → none after one; `[]` → none after zero. Include a first-position match and duplicate matches. Do not expose a stale witness on the no-match path. Hints: the predicate is a strict comparison; only use the captured value in the successful branch. Acceptance: correct result and inspection count on empty, match-first, match-last, and no-match cases; explain best/worst-case cost as a function of list length.

### Exercise C — Bounded command simulation (intermediate)

**Objective:** acquire once, apply a stop protocol and prevent overconsumption. Use a finite iterable of strings and at most four reads. Exact `quit` stops, exact `ping` counts as accepted, other strings including blank count as invalid; exhaustion before the cap returns `eof`. Return `(reason, consumed, accepted, invalid)` and count `quit` as consumed but neither accepted nor invalid. Four non-quit tokens stop with `limit`; a fourth-position quit returns `quit`. Example: `["ping", "", "quit", "ping"]` → `("quit", 3, 1, 1)`. Test EOF, all invalid, exact capacity and a fifth item that must remain unread. Write both loop styles and verify equivalence including acquisition count. Hints: private exhaustion marker, guard order, explicit counters. Acceptance: no extra read, no accidental truthiness-based stop, no live commands, no use of `eval` or `exec` on data.

### Exercise D — Debug an incorrect refactor (challenge)

**Objective:** identify behavioral changes beyond visible happy-path output. A developer claims that `if length := len(text) > 2:` preserves the length, that `while (item := next(source, None)) and budget > 0:` safely processes zeros and obeys the budget, and that reading `item` afterward always returns the last valid record. Treat these statements as review targets, not runnable solutions. Use finite synthetic integer sources that may contain zero and `None`, with budget between 0 and 3. Specify how actual `None` data should be classified; exhaustion must be distinguishable. Write a failing case for each claim, correct the design with explicit assignment, and then decide which single named expression, if any, improves readability. Hints: grouping, operand ordering, sentinel identity and skipped evaluations. Acceptance: defend every observed binding and read count; unchanged tests reject the faulty version and pass the correction. No full solution is provided.

## 11. Knowledge assessment and mastery gate

Answer without running code first. Then use the interpreter to verify your predictions and investigate disagreements. Keep the first attempt in your evidence record.

1. What does an assignment expression return? How is it different from ordinary assignment and equality?
2. In `result = (name := [])`, are `result` and `name` references to the same list? What happens when one appends an item?
3. Why is `(n := len("abc")) > 2` different from `n := len("abc") > 2` in an `if` header?
4. If the left side of `and` is false, what happens to a named expression on the right? Explain both initialized and uninitialized cases.
5. If RHS conversion raises `ValueError`, is an old binding overwritten by the failed assignment expression?
6. Why does `if x := record.get("x"):` reject valid zero? What extra check distinguishes missing from present `None`?
7. Explain whether blank console input and EOF are the same event.
8. Explain the difference between a blank text-file line and the return value of `readline()` at EOF.
9. A loop permits five reads. Why should the capacity test precede the acquisition expression?
10. Which values does the lab count as consumed but not accepted or invalid? What counter relationship follows?
11. Why cannot the remainder check alone prove that the exact-capacity source was not queried a sixth time?
12. Identify why `(row[0] := 4)` is invalid and how ordinary assignment differs.
13. Which Python version introduced named expressions? Why does a modern interpreter's syntax-mode check not establish native older-runtime compatibility?
14. Explain what `f"{n:=4}"` means and why it does not update `n`.
15. Where is a named expression inside a normal list comprehension bound? What happens if the iterable is empty?
16. Explain the role of `any()` short-circuiting in capturing a witness. Why must the no-match path not consume the captured name as a match?
17. Does using `:=` necessarily change the asymptotic time complexity of a correctly written explicit loop? Justify.
18. Describe a safe code review of an AI-generated loop refactor, including a test that detects hidden extra consumption.

### 11.1 Competency-based assessment

Use 0 = cannot explain or implement, 1 = can do with guidance, 2 = can independently explain, implement and verify on an unfamiliar input. This is a lesson-level self-assessment, not the formal module completion gate.

| Competency | Independent evidence for score 2 | Initial status |
|---|---|---|
| Expression semantics and objects | Trace binding, value and identity on unseen inputs | Not assessed |
| Precedence and short-circuiting | Correct a grouping bug and show a skipped binding | Not assessed |
| Syntax and scope | Identify illegal targets and explain comprehension binding | Not assessed |
| Sentinel and loop design | Implement a bounded loop with distinct EOF and blank | Not assessed |
| Testing and failure detection | Fixed expectations, consumption check and detected defect | Not assessed |
| Engineering trade-offs | Explain readability and cost assumptions; defend choice of syntax | Not assessed |
| Independent ownership and safety | Complete a changed contract without AI-generated solutions; explain all code | Not assessed |

All seven areas must reach 2 independently; high scores cannot compensate for a missing skill. Safety and evidence integrity are mandatory: no unauthorized real data, external side effects, fabricated execution evidence or weakened tests. If a check fails, record the specific gap, revisit the corresponding section, and retest with fresh inputs after remediation. Reading a reference solution or downloading a verified lesson does not demonstrate learner mastery.

### 11.2 Evidence record template

| Evidence field | Learner record |
|---|---|
| Date, interpreter/version, OS | |
| Exercise or changed contract | |
| Assumptions and input constraints | |
| Pseudocode/flowchart location | |
| Predicted result and type before execution | |
| Expected consumption/termination reason | |
| Actual command, output and return status | |
| Normal, boundary and failure tests | |
| Injected defect and test that catches it | |
| Correction and independent rerun | |
| Time/space assumptions and known limitations | |
| AI assistance used, if any, and independent explanation | |
| Competency scores and remediation evidence | |

Separate expected values from actual observations. Retain the original failing test and the corrected rerun. Use synthetic data and omit personal information. Do not claim a timing, resource bound, or execution result that you did not establish. If using a coding assistant, first write your own solution, ask for review rather than a replacement, inspect each proposed change, and independently rerun the unchanged tests. Demonstrate the changed exercise without assistance.

## 12. Summary and curriculum handoff

The walrus operator evaluates an expression, binds a simple name and yields the same object. The surrounding condition may test a comparison or truthiness; parentheses determine which value gets bound. Binding may be skipped by short-circuiting, or may never complete if the RHS raises. A bounded loop should check admission before reading, distinguish valid falsy data from sentinels, and count operational effects as well as visible results. Ordinary assignment remains the default whenever it makes behavior clearer.

The guided lab establishes a small repeatable validation contract and compares two implementations without making any production-readiness claim. Its consumption accounting and counter relationships prepare you for [File 09 — Loop Termination, Invariants and Basic Trace Tests](../SC04-Loop-Correctness-and-Trace-Testing/09-loop-termination-invariants-and-basic-trace-tests.md). Formal loop correctness belongs there. More extensive function scoping, comprehension internals, stream I/O and production error handling belong to their later curriculum owners. Do not start the next lesson until you can independently defend your implementation, trace all stopping cases and explain when not to use an assignment expression.
