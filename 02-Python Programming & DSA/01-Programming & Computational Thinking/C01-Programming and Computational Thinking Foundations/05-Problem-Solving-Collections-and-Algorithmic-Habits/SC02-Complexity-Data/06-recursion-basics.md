# 06 — Recursion Basics

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C01-Programming and Computational Thinking Foundations  
**Module:** 05-Problem-Solving-Collections-and-Algorithmic-Habits  
**Subcategory:** SC02-Complexity-Data-Structure-Selection-and-Recursion  
**Level:** Core — foundational to intermediate  
**Suggested study budget:** 4–6 hours, including independent implementation  
**Environment:** Python 3.12 language baseline; standard library; local synthetic data

## 1. Purpose and learning outcomes

Imagine that an AI document-processing application receives a document containing sections, subsections and individual text blocks. A section can contain smaller sections, which can themselves contain smaller sections. You want to count the blocks in the whole document. Rather than writing a separate loop for every possible level, you can describe a rule that works on one section and reuse that rule on each of its smaller sections. This is the motivation for recursion.

Recursion is a way to solve a problem by reducing it to one or more instances of the same kind of problem, until an instance is simple enough to solve directly. In programming, a recursive function invokes itself directly or indirectly. The important idea is not self-calling syntax but a correct decomposition that eventually stops and combines results correctly.

After studying this lesson, you should be able to:

- Specify a recursive problem's domain, base cases, recursive cases and progress measure.
- Predict execution on paper, including the separate call frames, suspended operations and returned results.
- Trace factorial for 0 and 3, write recursive and iterative implementations, and reject negative and malformed inputs.
- Explain the difference between a local binding and an object shared across calls.
- Distinguish termination, correctness and resource feasibility; derive basic time and auxiliary space bounds under stated assumptions.
- Recognize missing base cases, non-progressing calls, missing returns, incorrect result combination and unintended mutation.
- Explain recursion limits, why tail-position calls do not guarantee constant stack usage in Python, and when loops or explicit stacks are preferable.
- Apply a bounded hierarchical traversal to a synthetic document structure and independently verify its result.
- Write tests before implementation and defend a solution without AI assistance.

This lesson uses the functions and scope knowledge of Module 04, the execution-tracing skills of Module 03, and the complexity and stack concepts from Files 03 and 04 of this module. It completes the current subcategory. Advanced recurrence solving, systematic recursion trees, divide-and-conquer algorithms, backtracking, memoization, dynamic programming, general graph traversal and cycle-detection algorithms belong to later DSA coverage. This lesson introduces only the intuition necessary to approach them.

## 2. Prerequisites and learning procedure

| Prior knowledge | Diagnostic |
|---|---|
| Computer Fundamentals: processes, memory and stacks | Does each function call necessarily have a separate operating-system process? |
| Module 02: integers, strings, lists, tuples, references | Does assigning a new name to a list copy its contents? |
| Module 03: conditions, loops, termination | Why does repeatedly subtracting one from a nonnegative integer eventually reach zero? |
| Module 04: functions, return values, local scope | What happens when a function reaches its end without returning explicitly? |
| Module 05, File 03: time and space | Can two algorithms have equal time growth but different auxiliary space growth? |
| Module 05, File 04: LIFO stack | Which of three pushed items is popped first? |

Check your reasoning: no, a function call is not a process; no, assignment binds another name to the same object; a nonnegative integer decreases toward zero after finitely many steps; falling through returns `None`; equal time growth does not imply equal space growth; the most recently pushed item is popped first. If you cannot justify an answer, revise the relevant topic before doing the practical work.

Study sequence: specify the contract → draw the calls → predict outputs → run examples → implement guided exercises → solve independent tasks → complete the mini-project → defend your choices. Predict before execution, not after observing output.

Use a disposable local practice folder outside the curriculum tree. Check the interpreter using `python --version` (or `python3 --version`, depending on your installation). Save each complete Python block as a separate script and execute it using that interpreter. Each script is independent. The output blocks show expected output, not a record of your own execution. No package installation, administrator access, network access or personal data is needed. Run without `-O` so demonstration assertions execute. Assertions are for test and invariant checks, not for validating untrusted input.

All numerical examples use deliberately small, bounded synthetic inputs. Internal helpers in teaching examples may assume their stated preconditions; do not expose them as unrestricted public interfaces.

## 3. The mental model of recursion

### 3.1 Vocabulary

| Term | Meaning |
|---|---|
| Base case | A valid input case whose answer is obtained without another recursive call. |
| Recursive case | A case that delegates to smaller instances and uses their results. |
| Progress measure | A nonnegative quantity or other well-founded measure that strictly decreases along each recursive path. |
| Call frame | The execution context for one invocation, including bindings and the information needed to resume execution. |
| Call stack | The logical nesting of active calls; for these ordinary synchronous functions the latest active call finishes before its waiting caller resumes. |
| Unwinding | Returning from calls in reverse nesting order, or propagating an exception outward. |
| Recursive state | Information describing the current subproblem, such as a remaining count, index or accumulator. |
| Depth | The number of nested active calls, not the total number of calls made over time. |
| Tail position | A call whose returned value is directly returned by its caller, with no additional computation in that caller. |

A useful analogy is a stack of unfinished worksheets. To solve a worksheet for size 3, you ask for the result for size 2, put the original worksheet aside, and continue until you reach size 0. Then you finish the waiting worksheets from newest to oldest. The analogy describes control flow, not the exact physical layout of memory.

### 3.2 Start from the contract, not from the call

For a function that counts down from a nonnegative integer, specify:

- Input: an integer `n` with `0 <= n <= 10` (small teaching domain).
- Output: printed numbers from `n` through 0, inclusive, in decreasing order.
- Base case: print 0 and return.
- Recursive case: print `n` and call with `n - 1`.
- Progress: `n` decreases by one whenever it is positive.
- Non-goals: interactive input, very large numbers, concurrent printing.

Pseudocode:

```text
COUNTDOWN(n):
    print n
    if n equals 0:
        return
    COUNTDOWN(n - 1)
```

A reusable flowchart for a simple single-call recursion:

```text
                 Start with a valid input
                           |
                    Is it a base case?
                    /                \
                 yes                  no
                  |                    |
            Return known value   Construct smaller input
                                       |
                                 Call same function
                                       |
                              Use the returned result
                                       |
                                    Return
```

The following first block is a teaching helper for trusted small integers only. Its side effect is intentional: it prints before descending.

```python
def countdown(n):
    print(n)
    if n == 0:
        return
    countdown(n - 1)

countdown(3)
```

Expected output:

```text
3
2
1
0
```

Each call has a different local `n`. The `return` in the base case returns `None`; the waiting calls subsequently reach the end of their bodies and also return `None`. Here no numerical result is needed. If you moved `print(n)` after the recursive call (and printed zero in the base case), the numbers would appear in increasing order. Placement of a side effect relative to a call matters.

### 3.3 Direct and indirect recursion

Direct recursion means function A calls A. Indirect recursion means A calls B, and B eventually calls A. Both need a terminating path. For example, two functions that alternate responsibility for processing one remaining item must agree on what stops the entire chain. A base case in just one function may be insufficient if some inputs never reach it. All runnable algorithms in the main lesson use direct recursion for simplicity. Ordinary calls between two functions are not necessarily recursion: a cyclic call relationship is required.

## 4. Factorial: the foundational recursive algorithm

### 4.1 Mathematical definition and contract

The factorial of a nonnegative integer `n`, written `n!`, is the product of the positive integers from 1 to n. Zero factorial is 1 (the empty product, the multiplicative identity). For example, `3! = 3 × 2 × 1 = 6` and `4! = 4 × 3 × 2 × 1 = 24`.

```text
F(0) = 1
F(n) = n × F(n - 1), for integer n > 0
```

Why not return 0 for `F(0)`? Multiplication by zero would erase every accumulated product. Why not use `n == 1` as the only base case? The domain includes 0, and starting at 0 would decrease away from 1. Both 0 and 1 can be base cases, but only 0 is necessary in this formulation.

The definition is for nonnegative integers. It does not claim that Python's factorial function handles real-valued factorial extensions. In our public learning functions we will also impose a small upper bound as a resource policy, distinct from mathematical validity.

### 4.2 Translate the definition

```python
def factorial(n):
    if n == 0:
        return 1
    return n * factorial(n - 1)

print(factorial(0))
print(factorial(3))
print(factorial(5))
```

Expected output:

```text
1
6
120
```

This helper assumes valid small nonnegative integers. `def` creates a function object and binds the name `factorial`; it does not immediately execute the body. A call binds the parameter `n` to the supplied object. The guard checks whether the current call is the base case. Otherwise Python evaluates the operands in the return expression: it gets the current `n`, evaluates the call with argument `n - 1`, waits for the result, multiplies, then returns the product. `return` sends a value back to the caller; it does not display it unless the caller prints it.

### 4.3 Required paper trace: factorial of zero

| Step | Active factorial frames, oldest to newest | Action |
|---:|---|---|
| 1 | F(0) | Bind n to 0; base case is true. |
| 2 | None | Return 1 to the caller. |

One factorial invocation occurs, with maximum factorial depth one. There is no multiplication in the body. Any other interpreter or caller frames are excluded from this pedagogical count.

### 4.4 Required paper trace: factorial of three

```text
Descending                         Returning
F(3) waits for 3 × F(2)            F(3) returns 3 × 2 = 6
  F(2) waits for 2 × F(1)          F(2) returns 2 × 1 = 2
    F(1) waits for 1 × F(0)        F(1) returns 1 × 1 = 1
      F(0) returns 1     ----->    F(0) returns 1
```

| Step | Active local n values (bottom → top) | Action | Returned value |
|---:|---|---|---:|
| 1 | 3 | Call F(2); F(3) waits | — |
| 2 | 3, 2 | Call F(1); F(2) waits | — |
| 3 | 3, 2, 1 | Call F(0); F(1) waits | — |
| 4 | 3, 2, 1, 0 | Base case returns | 1 |
| 5 | 3, 2, 1 | Multiply 1 × 1; return | 1 |
| 6 | 3, 2 | Multiply 2 × 1; return | 2 |
| 7 | 3 | Multiply 3 × 2; return | 6 |
| 8 | Empty | Original caller receives 6 | — |

There are four factorial invocations, four base-case checks, three recursive edges and three multiplications. Maximum active factorial frames is four. This is not four independent threads, four separate processes or four copies of the source code. The same function body executes in different logical contexts.

To observe both descent and return, use a tracing variant. Notice that logging changes the observable behavior and can add significant cost in a real program.

```python
def traced_factorial(n):
    print(f"enter {n}")
    if n == 0:
        result = 1
    else:
        result = n * traced_factorial(n - 1)
    print(f"exit {n}: {result}")
    return result

assert traced_factorial(3) == 6
```

Expected output:

```text
enter 3
enter 2
enter 1
enter 0
exit 0: 1
exit 1: 1
exit 2: 2
exit 3: 6
```

For `n=2`, write the predicted lines before running a modified script. A trace is useful even if a program appears to produce the right final value: it can expose the wrong termination path or repeated work.

## 5. Termination, correctness and state

### 5.1 Three different obligations

A recursive algorithm must satisfy three independent obligations:

1. **Termination:** every recursive path must eventually end for every admitted input.
2. **Functional correctness:** if the algorithm returns, its result must satisfy the contract.
3. **Resource feasibility:** the algorithm must fit the chosen execution environment's stack, memory and work budgets.

A wrong base value can terminate and still produce the wrong answer. A correct mathematical definition can exceed available resources. Passing a few examples cannot prove all three obligations.

For factorial, the termination measure is the integer n. For n greater than zero, n−1 is still nonnegative and strictly smaller. Repeated progress reaches 0 after n recursive edges. For negative integers this argument fails: repeated subtraction moves farther from zero. That is why a valid-input precondition or a validating wrapper is essential.

### 5.2 Reasoning about correctness from small instances

We can reason informally by induction. The base case is correct because the product of no factors is 1. Suppose that for a smaller valid integer k the recursive function returns k!. For n=k+1, the function returns n multiplied by that smaller correct result; by the factorial definition this is n!. Termination ensures that the reasoning reaches the verified base case. Together the two steps establish the mathematical recurrence's correctness over its valid domain, assuming sufficient resources and correct arithmetic. The Python wrapper will narrow the permitted domain for practice.

This is analogous to proving a loop invariant: you state what must remain true and why each transition preserves it. A recursive contract describes what each invocation promises its caller. You do not need to manually expand all calls to reason about a much larger valid input.

### 5.3 Frames, references and mutation

Each ordinary function invocation has its own local parameter bindings. A recursive call with `n - 1` binds a new local name to the integer result. It does not change the caller's `n`. Integers are immutable. Passing a mutable collection is different: the bindings may be separate, but they can refer to the same object. A call frame is a logical execution context; do not assume a fixed byte size, a one-to-one mapping to a native C stack frame, or immediate object deallocation on return. Implementation details, debuggers, and retained references can affect memory lifetime.

The following example deliberately shares a list and uses a new list for each top-level run. No mutable default argument is used.

```python
def record_calls(n, trace):
    trace.append(n)
    if n == 0:
        return
    record_calls(n - 1, trace)
    trace.append(-n)

first = []
record_calls(2, first)
second = []
record_calls(1, second)
print(first)
print(second)
```

Expected output:

```text
[2, 1, 0, -1, -2]
[1, 0, -1]
```

In the first run all three local `trace` bindings reference `first`. Appending changes that object for all three calls. During unwinding the waiting calls append negative markers. In the second run a different list is supplied, so the two runs do not contaminate each other. A diagram of the deepest point of the first run:

```text
frame n=2  trace ---+
frame n=1  trace ---+--> same list object [2, 1, 0]
frame n=0  trace ---+
```

By contrast, `trace = []` inside a call would rebind that local name; it would not clear the caller's list. `trace.clear()` would mutate the shared list. These are different operations. Avoid using a module-level accumulator or a mutable default such as `trace=[]` in a general recursive API: subsequent top-level calls may unexpectedly inherit state. Prefer explicit arguments and returned results. When shared state is intentional, document its ownership and behavior, and test repeated calls.

## 6. Recursion versus iteration: the same factorial contract

Iteration keeps the changing state in a loop. Recursion represents the changing state through nested function invocations. Neither technique automatically produces a faster or more correct algorithm. Choose the simplest implementation satisfying the contract, the expected depth and resource constraints.

### 6.1 Public interface and validation

We use a strict built-in integer contract to avoid ambiguity, including accidental Boolean acceptance (`bool` is a subclass of `int`). The maximum 100 is a deliberately conservative teaching policy, not a Python recursion limit or a universal safe maximum. A caller with deeply nested frames or a modified interpreter limit could still encounter `RecursionError`; run examples in an ordinary fresh process.

| Condition | Result |
|---|---|
| Built-in int 0 through 100 | Exact integer factorial |
| Negative integer or integer above 100 | `ValueError` |
| Other type, including bool, float and string | `TypeError` |

A wrapper validates once before calling a private helper. The leading underscore indicates an internal-use convention, not enforcement of access control. Both public implementations share the same validator and contract. The loop starts with 1, the empty product, so it also handles zero.

```python
def validate_n(n):
    if type(n) is not int:
        raise TypeError("n must be a built-in integer")
    if not 0 <= n <= 100:
        raise ValueError("n must be between 0 and 100")


def _factorial(n):
    if n == 0:
        return 1
    return n * _factorial(n - 1)


def factorial_recursive(n):
    validate_n(n)
    return _factorial(n)


def factorial_iterative(n):
    validate_n(n)
    result = 1
    for factor in range(1, n + 1):
        result *= factor
    return result


for n in (0, 3, 5):
    recursive = factorial_recursive(n)
    iterative = factorial_iterative(n)
    assert recursive == iterative
    print(n, recursive, iterative)

for invalid in (-1, 101, True, 3.0, "3"):
    for function in (factorial_recursive, factorial_iterative):
        try:
            function(invalid)
        except (TypeError, ValueError) as error:
            expected_type = ValueError if type(invalid) is int else TypeError
            assert type(error) is expected_type
        else:
            raise AssertionError("invalid input was accepted")
print("Invalid inputs rejected")
```

Expected output:

```text
0 1 1
3 6 6
5 120 120
Invalid inputs rejected
```

The `try`/`except` constructs are small verification harnesses to inspect expected exceptions. Full exception taxonomy and handling strategies belong to Module 06 of the next category. Do not catch all exceptions and return a seemingly valid factorial: that hides failures.

### 6.2 Derive the loop invariant

At the start, `result = 1 = 0!`. Just before processing `factor=k`, `result = (k-1)!`. Multiplying by k produces k!, preserving the claim for the next iteration. After factor n has been processed, result is n!. If n=0, the range is empty and the initial value already satisfies the postcondition.

| n=3, factor | Previous result | Updated result |
|---:|---:|---:|
| 1 | 1 | 1 |
| 2 | 1 | 2 |
| 3 | 2 | 6 |

The recursive implementation encodes the same recurrence through waiting calls. The loop stores only the current factor and product. Both use three multiplications at n=3 under these definitions, including multiplication by one. Neither needs a list of intermediate factorials.

### 6.3 Tail recursion does not solve Python's depth problem

An accumulator holds a partial result. The following teaching helper moves the multiplication before the next call. Its final call is in tail position: the caller returns the result directly. The invariant is `accumulator × n! = original factorial` if initialized with 1. For n=0, `accumulator` is the answer.

```python
def factorial_tail(n, accumulator=1):
    if n == 0:
        return accumulator
    return factorial_tail(n - 1, accumulator * n)

print(factorial_tail(3))
print(factorial_tail(0))
```

Expected output:

```text
6
1
```

The helper again assumes small valid integers. In a language/runtime providing tail-call elimination, some tail calls could reuse execution storage. Python does not guarantee this optimization, and ordinary CPython recursive function calls consume recursion depth even in tail position. The accumulator style is not a workaround for deep recursion. Use a loop to achieve constant active call depth for this calculation. Do not confuse interpreter implementation optimizations with a Python-language guarantee.

## 7. Time, space and the cost of recursive decomposition

Recall File 03: complexity describes growth under a specified computational model, not exact seconds or bytes. State the input size, operation counted and memory convention.

### 7.1 Single-call chain

For nonnegative n, the direct factorial helper has n+1 invocations and n multiplications. The recurrence for the number of multiplications is M(0)=0 and M(n)=1+M(n−1), hence M(n)=n. The depth recurrence is D(0)=1 and D(n)=1+D(n−1), hence D(n)=n+1. These simple recurrences are solved by counting the steps; formal recurrence-solving techniques are deferred.

| Algorithm | Arithmetic operation count | Peak active algorithm frames | Auxiliary storage under a unit-cost scalar model |
|---|---:|---:|---|
| Direct recursive factorial | n multiplications | n+1 helper frames | O(n) |
| Iterative factorial | n multiplications | O(1) | O(1) |
| Tail-style factorial | n multiplications | n+1 helper frames | O(n) in ordinary CPython |

All have Θ(n+1) basic operation/call-or-loop overhead, customarily described as linear in n for n≥1, under the stated unit-cost model. The public practice domain is capped at 100; these growth classifications describe the corresponding family without that fixed cap rather than a mathematical claim about unbounded executable practice code.

Important qualification: Python integers have variable precision. The value n! grows quickly; for n≥2, its bit length is Θ(n log n) as n grows. For example, the last roughly n/2 factors are at least n/2, while every factor is at most n, giving lower and upper bounds of that order on log₂(n!). Multiplications therefore cannot be treated as constant-cost for arbitrarily large n. The accumulator is one logical value, not necessarily constant bytes; recursive frames may retain large intermediate values, particularly in the tail style. A real bit-complexity analysis must include integer size, arithmetic algorithms and temporary objects. We do not claim exact bit-time or heap-memory bounds here. Do not run huge factorials to prove this point.

### 7.2 Recursive sum with an index instead of slicing

To isolate the costs, take a small sequence of bounded integers. Define S(i) as the sum from index i through the last index. If i equals the length, the suffix is empty and its sum is 0. Otherwise S(i)=values[i]+S(i+1). The remaining length `len(values)-i` decreases. The same list reference can be passed along; no slice is necessary.

```python
def sum_from(values, index):
    if index == len(values):
        return 0
    return values[index] + sum_from(values, index + 1)

values = [4, -2, 7]
print(sum_from(values, 0))
print(sum_from(values, 2))
print(sum_from([], 0))
assert values == [4, -2, 7]
```

Expected output:

```text
9
7
0
```

Preconditions: a stable small list of integers, and integer index between 0 and its length inclusive. This helper is intentionally not a public validator. If the index starts above the length or below zero, its specified proof does not apply. Starting at 0 for length m gives m additions, m+1 active frames and Θ(m+1) time in the bounded-cost model. The loop alternative can perform the same number of additions with constant active depth and a constant number of auxiliary scalar slots.

A common alternative is to recurse on `values[1:]`. Python list slicing creates a new shallow list containing references to the selected elements; it does not deep-copy each referenced element. Starting with length m creates slices of lengths m−1, m−2, ..., 0. The sum of their lengths is m(m−1)/2, which is Θ(m²) reference-copy work and, when all slices remain live in waiting calls, Θ(m²) peak additional reference slots under ordinary CPython execution. The frame count remains linear. This is a different algorithmic cost, even though the returned sum may be identical. The following bounded example counts the copied references analytically, not through memory profiling.

```python
def slicing_sum(values):
    if not values:
        return 0, 0
    rest = values[1:]
    subtotal, copies = slicing_sum(rest)
    return values[0] + subtotal, len(rest) + copies

print(slicing_sum([4, -2, 7]))
print(slicing_sum(list(range(5))))
print(slicing_sum([]))
```

Expected output:

```text
(9, 3)
(10, 10)
(0, 0)
```

The second returned value counts reference entries in newly created slices over the run, not allocations in bytes. This implementation is for comparison, not a recommendation. Even the index version is unnecessary for an ordinary flat list in practical code: prefer `sum(values)` when its behavior meets the requirements.

## 8. Recursion limits and safe failure

Python has an interpreter recursion guard. `sys.getrecursionlimit()` reports the configured limit, not the number of additional calls available in the current context. Other callers, tracing, implementation details and the environment affect whether a particular recursion depth succeeds. `RecursionError` indicates that a recursion-depth check has been exceeded; it is not a reliable substitute for validating input or proving termination.

The highest feasible setting is platform dependent. Increasing the setting using `sys.setrecursionlimit` can permit unsafe resource consumption and can crash the interpreter in some situations. Do not change it for these labs. Do not deliberately trigger uncontrolled recursion, alter interpreter-wide settings, or attempt to find the maximum depth on your device. An application-level depth bound, node/work budget and input contract are separate controls. A shallow tree can still contain enormous numbers of nodes.

### 8.1 Observe logical depth without stressing the interpreter

The example reads the configured limit but deliberately prints only a Boolean so the expected output does not assume a particular limit value. Its own depth budget is separate from the interpreter's recursion guard. For ordinary fresh Python processes, these shallow tests are appropriate; an unusually low configured limit may prevent even them from running.

```python
import sys


def bounded_descent(n, remaining):
    if remaining < 1:
        raise ValueError("application depth budget exhausted")
    if n == 0:
        return 0
    return 1 + bounded_descent(n - 1, remaining - 1)

print(sys.getrecursionlimit() > 0)
print(bounded_descent(3, 4))
try:
    bounded_descent(3, 3)
except ValueError as error:
    print(error)
```

Expected output:

```text
True
3
application depth budget exhausted
```

The trusted helper expects nonnegative integer n and a small integer remaining budget. The budget counts permitted active helper frames including the current one. The base case is evaluated only when one slot remains available; n=3 needs four slots. On the rejected call the fourth attempted frame enters the function and immediately rejects, so this is a bound on *admitted* frames, not an absolute guarantee about active interpreter frames. A caller can instead check before making a further call if an exact active-frame ceiling is required.

If recursion fails in a real application, preserve relevant non-sensitive diagnostic evidence, reproduce on small inputs, verify the base case and progress measure, inspect actual depth, and replace the design with an iterative algorithm when large or unknown depth is expected. Do not automatically retry the same failing recursion. Avoid reporting incomplete results as success.

## 9. Guided lab 1 — Design and verify factorial

**Objective:** demonstrate recursive correctness, mathematical tracing, equivalent public interfaces and independent test oracles. Allow about 45 minutes.

1. Write the exact domain and failure policy from Section 6.1 in your own words. Record expected results for 0, 1, 3, 5, 10 and 100 (the latter may use a standard-library oracle, not a hand-written decimal expansion).
2. Draw the descent and unwinding for n=0 and n=3 without reading the trace above. Record the number of calls, multiplications and peak active frames. Repeat for n=4 as a new input.
3. Implement the validating wrapper, direct recursion and iterative version yourself, using the contract rather than copying the block.
4. Compare the results against known examples and independently against `math.factorial` for the admitted integers. Do not use your recursive function to generate expected results for your recursive function.
5. Reject wrong types and invalid bounds in both versions. Confirm input-validation checks are ordinary conditionals rather than assertions.
6. Change the base case to return 0 in a disposable copy. Predict what will fail, run the same tests, restore the code and rerun. Do not change the tests to accept the defect.

The following self-contained reference demonstrates the verification pattern. It includes reference implementations solely for this guided lab. In the independent exercises, do not copy these implementations as your answers.

```python
from math import factorial as oracle


def check_n(n):
    if type(n) is not int:
        raise TypeError("expected integer")
    if not 0 <= n <= 100:
        raise ValueError("outside learning domain")


def recursive(n):
    check_n(n)
    def solve(k):
        if k == 0:
            return 1
        return k * solve(k - 1)
    return solve(n)


def iterative(n):
    check_n(n)
    product = 1
    for k in range(1, n + 1):
        product *= k
    return product


for n in range(101):
    expected = oracle(n)
    assert recursive(n) == expected
    assert iterative(n) == expected
print("101 admitted integers verified for each implementation")
```

Expected output:

```text
101 admitted integers verified for each implementation
```

The `math.factorial` reference validates the numerical result, not this lesson's intentionally narrower type or size policy; test those boundaries separately. It is the practical standard-library choice for ordinary trusted factorial calculations, subject to resource limits. The exercise exists to learn recursive reasoning, not to replace a tested library.

**Independent variation:** change the contract to a maximum of 20 and instrument a helper to count calls without global state. Design tests for 19, 20, 21 and 0; verify that rejected input never reaches the recursive helper. Explain why changing the policy does not change the mathematical factorial recurrence. Submit your actual outputs, code, failing test before correction, corrected result, and a short technical defense.

## 10. Guided lab 2 — Count leaves in a small document hierarchy

### 10.1 Requirements and representation

A hierarchy is a structure in which a container can have child containers or items. For this lab use only an immutable, acyclic, synthetic representation: a document leaf is a string (a text block label), and a section is a tuple of children. Empty tuple is an empty section; an empty string is still a leaf because type, not truthiness, determines its meaning. The root may be a leaf or a section. Each occurrence counts separately even if two labels are equal or a tuple is referenced twice. The trusted exercise fixtures have depth at most 5 (root depth zero) and at most 100 node occurrences. Do not pass arbitrary decoded, untrusted or cyclic objects to the helper. Production input admission is beyond this example.

```text
root section
├── intro                 (leaf)
├── section
│   ├── method            (leaf)
│   └── section
│       └── results       (leaf)
└── empty section         (no leaves)
```

Expected answer: 3. Distinguish a leaf from a container using type. The empty container contributes the additive identity 0. For a nonempty tuple, count each child recursively and add its count. Every child subtree has fewer node occurrences than its enclosing subtree; each path terminates because the trusted tree is finite. The loop visits siblings one at a time; not all children are active calls simultaneously.

| Input | Expected count |
|---|---:|
| `"intro"` | 1 |
| `""` | 1 |
| `()` | 0 |
| `("intro", ("method", ("results",)), ())` | 3 |
| `("same", "same")` | 2 |
| `((), ((),))` | 0 |

### 10.2 Recursive and explicit-stack alternatives

In the iterative version, use the list-based LIFO stack learned in File 04. Push children in reverse so the next popped item is the leftmost child. The count itself is order-independent, but matching traversal order supports deterministic traces in extensions. `reversed` yields elements in reverse order without constructing a reversed slice. The stack contains pending work, whereas the recursive stack contains active and suspended invocations. These have different storage behavior.

```python
def count_leaves(node):
    if type(node) is str:
        return 1
    if type(node) is not tuple:
        raise TypeError("expected a string or tuple")
    total = 0
    for child in node:
        total += count_leaves(child)
    return total


def count_leaves_iterative(root):
    pending = [root]
    total = 0
    while pending:
        node = pending.pop()
        if type(node) is str:
            total += 1
        elif type(node) is tuple:
            pending.extend(reversed(node))
        else:
            raise TypeError("expected a string or tuple")
    return total


document = ("intro", ("method", ("results",)), ())
for tree, expected in ((document, 3), ("", 1), ((), 0),
                       (("same", "same"), 2), (((), ((),)), 0)):
    recursive = count_leaves(tree)
    iterative = count_leaves_iterative(tree)
    assert recursive == iterative == expected
    print(recursive, iterative)
```

Expected output:

```text
3 3
1 1
0 0
2 2
0 0
```

For the recursive version, the root visits `intro` and adds 1. Its second child visits `method` and the smaller tuple containing `results`, yielding 2; the last empty tuple returns 0. The root returns 1+2+0=3. For the explicit-stack version, start with `[root]`, pop the root, then push its children so that `intro` is on top. After counting it, process the remaining section and its nested leaves, then the empty section. The invariant is that total counts already processed leaves, while pending holds the roots of all not-yet-processed subtrees. Neither implementation deduplicates labels.

Let N be the number of node occurrences (including the root and empty tuples) and h the maximum root-to-node edge depth. Both traverse Θ(N) nodes with constant per-node type/count work under a bounded scalar model. Recursive active depth is h+1 and auxiliary frame/iterator storage is O(h+1), excluding the input and variable integer bit costs. The explicit stack can hold O(N) pending references in the worst case: a root with N−1 leaves pushes every leaf at once. For a single chain it keeps at most one pending node. Replacing recursion with a stack removes recursive depth dependence but not memory, breadth or work limits. Do not claim every iterative traversal has O(1) space. More sophisticated traversal and graph algorithms belong to DSA.

### 10.3 Lab procedure and independent variation

First draw the tree, label every node as leaf or section and write its expected subtotal. Run both implementations, then manually introduce one extra child in a nested section and predict the new count. Next change the data to `("", ((), "x"))`: predict a count of 2, and explain why treating all falsy nodes as empty would be incorrect. Finally test a small malformed tree `(1,)` and confirm both functions reject it. Do not interpret a failed partial traversal as a valid count.

Independent variation: implement a function that returns the count of section tuples instead of leaves, including the root if it is a tuple and every empty tuple. For the original document the answer is four sections. For `"intro"` the answer is zero. Do not reuse a global counter. Draw one new tree, predict its counts and compare to your implementation. Record recursive depth and discuss what would change if the input contained shared references or cycles. General cyclic graph support is explicitly out of scope.

## 11. Debugging recursive programs systematically

Debugging begins with a reproducible failing contract. Reduce the input until the failure is easy to trace. Draw the current frame, the argument passed to the child, the result expected from the child and the value returned to the parent. Inspect the first point at which actual behavior differs from expectation. Changing random base cases or increasing depth limits is not diagnosis.

| Mistake | Symptom | Correction and verification |
|---|---|---|
| No reachable base case | Unbounded descent until runtime error or another resource failure | Establish valid domain and decreasing measure; test 0, 1 and invalid inputs. |
| Wrong identity value | Every factorial becomes zero | Base value must be 1; test 0 independently. |
| Same argument on recursive call | No progress | Check transition; use a bounded paper trace, not an unbounded execution. |
| Missing `return` before child result | `None` or later arithmetic error | Return the intended combined value; test a non-base input. |
| Returning the child result without combining | Returns the base value for all inputs | Verify recurrence on n=2 and n=3. |
| Printing instead of returning | Output looks right but caller receives `None` | Test returned value directly and separate reporting. |
| Shared mutable accumulator unintentionally reused | Second run includes first run's data | Allocate state per top-level call; test two consecutive calls. |
| Slicing at each step | Excess allocation and work | Use an index, or prefer a loop. |
| Assuming tail call elimination | Depth still grows | Use iteration; do not modify interpreter limits. |
| Confusing empty strings with empty sections | Silent undercount | Classify by the declared schema, not truthiness. |

A safe debugging specimen follows. Its failure is a missing return, not an uncontrolled recursion; it is executed only with n=1. Predict the result before running.

```python
def broken_factorial(n):
    if n == 0:
        return 1
    n * broken_factorial(n - 1)

print(broken_factorial(1))
```

Expected output:

```text
None
```

The base returns 1, the parent evaluates 1×1, discards the result and reaches the end of the function. For n=2 the parent would attempt multiplication with `None` and raise `TypeError`. The minimal correction is `return n * broken_factorial(n - 1)` (then rename the repaired function appropriately). Retest 0, 1, 2 and 3 against known values. This is a precise defect explanation, not a reason to add broad exception handling. Preserve the original failure evidence.

## 12. Independent coding exercises — no complete solutions supplied

For each exercise, write the contract, base case, progress measure, expected cases and a complexity statement before implementation. Use ordinary assertions in tests and explicit validation in public functions. Use local bounded fixtures only. Include a loop alternative where required, and show actual output after running. Do not use AI to generate the initial implementation or the expected results.

### Exercise 1 — Sum the first n nonnegative integers

Implement `sum_to(n)` and `sum_to_loop(n)` with a strict built-in integer domain 0–100. Both must return the sum of integers from 1 to n, with zero producing 0. Reject non-int inputs with `TypeError` and out-of-domain integers with `ValueError`. Use the mathematical identity n(n+1)/2 as an independent oracle (integer division gives the exact integer here).

Cases: 0→0, 1→1, 5→15, 100→5050; −1 and 101 rejected; `True` and `2.0` rejected. Explain why the additive identity differs from factorial's base. Count recursive frames and compare with the loop. After the main task, change the input limit to 20 and rerun boundary tests.

### Exercise 2 — Count occurrences without copying

Implement `count_target(values, target)` using a recursive index helper and an iterative version. Public input: a list of at most 40 built-in integers, plus a built-in integer target. Reject wrong types with `TypeError`, and length above 40 with `ValueError`. Validation should happen once; do not mutate the list or create slices at each recursive step. Count repeated matching elements, including negative numbers. For `[2, 1, 2, -1, 2]` and target 2 expect 3; empty input expect 0; absent target expect 0. Include a wrong element type and Boolean target. Compare against `list.count` only after enforcing the stricter contract. Explain complexity including the validation pass.

### Exercise 3 — Trace descent and unwinding

Implement a function `trace_levels(n)` that returns a list of strings `enter k` and `exit k`, showing the calls from n down to 0 and back. Use a new output list per public call, pass it to a recursive helper, and cap n at 10 with the same strict validation pattern as Exercise 1. For n=1 expect `["enter 1", "enter 0", "exit 0", "exit 1"]`; n=0 yields two entries. Verify output length `2(n+1)` and that two consecutive calls do not share output objects. Distinguish output space from frame space. Do not sort the trace: order is part of correctness.

### Exercise 4 — Maximum depth in a synthetic hierarchy

Use the trusted tuple/string representation from Lab 2. Define depth as maximum root-to-node edge count, not the number of frames. A string or empty tuple alone has depth 0. `( "a", ("b",) )` has depth 2. Implement a recursive function, trace the result for a tree of your own and compare to a manually drawn hierarchy. Reject non-tuple/non-string nodes. Use only fixtures of depth at most 5 and at most 100 node occurrences. Discuss why counting all nodes and computing the maximum of child depths are different recursive combinations. No arbitrary graph traversal is required.

### Exercise 5 — Independent defect review

The following intentionally faulty specimen compiles but fails its intended contract. It is an exercise, not a reference implementation. It should sum an admitted short integer list from a valid index without slicing or mutation. Do not run it on large or invalid inputs.

```python
def review_sum(values, index=0):
    if index == len(values):
        return 0
    return review_sum(values, index + 1)
```

Write an independent expected result for `[5]`, `[4, -2, 7]`, and `[]`. Explain why testing only empty lists or lists summing to zero could miss the defect. Correct the recurrence, preserve the base case, and test index 0 and index equal to length. Then write a public validating interface with a 40-item limit that does not expose invalid indexes. Record a failing test before the correction and a successful rerun afterward. Defend why adding more test cases is useful even when the logic looks obvious.

## 13. Integrated mini-project — Bounded document hierarchy summary

### 13.1 Scenario and objective

A document ingestion service for an AI application needs a structural summary before it performs text extraction or model calls. Your miniature local program will summarize a synthetic hierarchy. It is not a document parser, LLM application, tokenizer, distributed service, or production security component. It teaches recursive decomposition, explicit-stack comparison, contracts and independent verification. This is a lesson exercise, not an additional canonical stage repository. Keep scratch files in your disposable practice directory.

### 13.2 Requirements and scope

Input representation: only exact built-in tuples and strings. String labels may be empty and up to 40 characters. Count occurrences, not unique identities. Root depth is zero. Admit at most 100 node occurrences, including empty containers, and depth at most 5. Assume stable in-memory inputs constructed from literals or the bounded fixture builder; do not parse external input, instantiate arbitrary user classes, or accept cyclic general graphs. A strict tuple/string structure excludes normal self-referential mutable containers; malformed lists/dicts are rejected, not traversed. Do not claim protection against arbitrarily huge already-allocated objects or unsafe native extension objects.

Return a dictionary with exactly the keys `leaves`, `sections`, `max_depth`. Counts are nonnegative integers. Empty tuple has one section and zero leaves. Empty string has one leaf and zero sections. Never mutate input. Reject malformed node types with `TypeError`; reject excessive label length, depth or node count with `ValueError`. Any rejection returns no summary; never silently truncate or skip an invalid node. If multiple defects exist, first detected may win; do not depend on exact diagnostic order across implementations. Test individual defect classes separately.

Architecture:

```text
Trusted synthetic fixture
        |
Iterative admission check -- invalid --> documented exception
        |
   admitted tree
    /          \
recursive      iterative summary
    \          /
 independently specified expected result
        |
 report / local evidence
```

Admission is a separate bounded iterative pass using a list stack of `(node, depth)` entries. To prevent pushing a massive tuple in one operation, inspect its length before extending the pending work list. Maintain a scheduled-occurrence count initialized to one; when admitting children, reject if adding their number would exceed 100, or if the next depth would exceed 5. Reject invalid types and oversized labels when inspecting nodes. This may reject a tuple before all its children are type-checked, which is allowed by the stated multiple-defect policy. Never build a large slice before checking the budget. Once admission completes, the small immutable fixture may be summarized recursively and iteratively with the same behavior. This is a simple design sketch, not a general-purpose safe input parser.

Suggested functions: `admit(root)`, `_summarize_recursive(node, depth)`, `summarize_recursive(root)`, `summarize_iterative(root)`. Each public summary should invoke admission itself so no caller can bypass the contract accidentally. The recursive helper should compute a subtree summary, combine child counts by addition and combine depths by taking the maximum. The iterative version should maintain a running count and depth using explicit pending work. Do not call one summary implementation from the other. Return a fresh dictionary for each invocation.

### 13.3 Expected fixtures and acceptance criteria

| Fixture | Leaves | Sections | Max depth |
|---|---:|---:|---:|
| `"intro"` | 1 | 0 | 0 |
| `""` | 1 | 0 | 0 |
| `()` | 0 | 1 | 0 |
| `("intro", ("method", ("results",)), ())` | 3 | 4 | 3 |
| `("x", "x")` | 2 | 1 | 1 |
| `((), ((),))` | 0 | 4 | 2 |
| tuple of 99 copies of `"x"` | 99 | 1 | 1 |
| one leaf wrapped in five single-child tuples | 1 | 5 | 5 |

Additional negative cases: tuple of 100 copies of `"x"` (101 nodes); a leaf wrapped six times (depth 6); a 41-character string; `(1,)`; `["x"]`; `True`; `None`. Generate only these small boundary fixtures, not extreme inputs. Test a 40-character string and exactly 100 occurrences as admitted boundaries. Test two top-level calls, ensure the result dictionaries are distinct and the input is unchanged. Write expected summaries independently, rather than making agreement between two implementations your only oracle. Use an unseen tree as an additional independent test. Reject malformed input without emitting a success summary.

Complexity target: analyze time for admitted input with N occurrences, and recursive depth h. Count both admission and summary passes. Admission and explicit-stack summary can have O(N) pending references; the recursive traversal itself has O(h+1) active frame storage under bounded scalar cost and fixed-size summary keys. Because the public recursive interface first performs iterative admission, its overall auxiliary bound is O(N) in the worst case, even though its recursive phase has the tighter depth bound. The fixed limits cap actual workload; discuss growth as an abstract family of similarly structured finite trees. Do not assert exact memory byte counts.

### 13.4 Deliverables and technical defense

Keep a requirements note, pseudocode, hand-drawn trace, your two Python implementations, tests, and an evidence record. Include the actual interpreter version, exact test cases, expected and observed results, one deliberately detected defect, restored tests and a concise architecture decision. No network, external APIs, model inference or real customer documents are needed. If a test fails, record it and diagnose it; do not declare success until all required tests pass. Explain why both depth and occurrence limits are needed, why an empty string is a leaf, how each recursive path progresses, how repeated labels are counted, and why iterative admission does not guarantee constant memory.

## 14. Engineering applications and design trade-offs

| Domain | Where recursive thinking helps | Engineering constraint |
|---|---|---|
| Software engineering | Nested menu structures and syntax-tree evaluation | Prefer existing traversal libraries for complex structures; define ordering and identity. |
| Data engineering | Nested records and hierarchical data transformations | Schema, nesting, breadth and malformed-input policies must be explicit. |
| Backend engineering | Walking structured response or configuration trees | Limit payload size before decoding and bound work after decoding; do not recurse through arbitrary requests. |
| DevOps | Dependency or configuration hierarchy reasoning | Dependencies may form graphs, not trees; general cycle handling is a later topic. |
| ML engineering | Interpreting hierarchical features and decision-tree structure | Use library implementations for real models; do not assume arbitrary depth is safe. |
| MLOps | Inspecting grouped evaluation reports | Preserve occurrence semantics and deterministic evidence; avoid duplicate aggregation. |
| Generative AI | Document section traversal before retrieval preparation | Structure is not the same as tokenization or model inference; enforce content and resource contracts. |
| Agentic AI | Reasoning about nested task decomposition | Actual execution requires explicit budgets, stopping rules and external-action authorization, beyond this local exercise. |
| AI infrastructure | Inspecting nested configuration or resource inventories | Bound memory and avoid accidental repeated traversal; distinguish synchronous call stacks from distributed work. |

Use recursion when the data or mathematical problem is naturally recursive, the depth is demonstrably small, and the recursive definition is clearer than its alternative. Prefer iteration for flat collection processing, linear countdowns, known large sequences, unknown or potentially deep paths, and performance-sensitive loops. Use an explicit pending-work structure where you need direct control over scheduling or depth without relying on nested Python calls. That choice still requires work and memory bounds. For production, validate before processing, preserve error semantics, use established libraries where suitable, and measure actual workloads rather than infer runtime from Big-O alone.

## 15. Safe execution, reproducibility and AI-assisted coding

- Run only local, small synthetic examples. Do not alter recursion limits, attempt stack exhaustion, run deliberate non-terminating code or provide personal documents as input.
- Record the actual interpreter and platform. Python 3.12 is the study baseline; use the approved interpreter in your learning environment. Python language semantics do not guarantee the exact recursion limit, native frame layout, memory footprint or timing across implementations and versions.
- Separate input validation from internal invariant checks. A recursion guard or `RecursionError` is not an application policy. Bound both depth and work; admission of already allocated input is not the same as bounding allocation during decoding.
- Do not retain frame objects or tracebacks unnecessarily in long-lived application state. Traces may reference local objects and contain sensitive values; use short synthetic identifiers in evidence.
- When using AI for review, first write a manual contract, trace and tests. Ask it to explain progress, state ownership, every base case and return path. Verify its claimed execution against actual output; do not assume an agent ran code because it said so.
- Keep an independent test set. Challenge the implementation with a wrong base value, dropped combination, shared state, or off-by-one depth check. Verify that each relevant negative test really fails the defective version. Never permit the assistant to weaken the tests, remove validation, increase runtime limits or hide a failure.
- Reimplement one recursive solution and its iterative alternative without AI. Explain your code line by line and handle a changed requirement independently.

Evidence template (complete with your own observed values; no prefilled success):

| Field | Your evidence |
|---|---|
| Date, interpreter version, platform | |
| Contract, valid domain, bounds | |
| Base and recursive cases; progress measure | |
| Manual trace for 0, 3 and unseen input | |
| Predicted normal, boundary and negative outcomes | |
| Observed outputs, failures and corrections | |
| Recursive/iterative complexity model and limitations | |
| Independent implementation and changed requirement | |
| AI use, if any, and independent verification | |
| Unresolved issues and remediation | |

## 16. Knowledge assessment and mastery gate

Answer without looking at the examples first. Each question is worth one point; a suggested local threshold is 14/16, with all critical items (marked *) correct and all practical gates satisfied. This is a lesson-level recommendation, not a replacement for the approved stage or module completion policy.

1. Define recursion and give the distinction between the base and recursive cases. *
2. Explain why a decreasing nonnegative integer is a valid progress measure. *
3. Trace `factorial(0)`: returned value, invocation count and multiplication count. *
4. Trace `factorial(3)`: show every waiting call and returned value. *
5. Why is 1 the factorial base value instead of 0?
6. How can two calls have different local names while sharing the same list object?
7. What is the difference between returning a value and printing it?
8. State the worst-case active helper-frame count and arithmetic operation count of direct factorial in terms of n.
9. Why is the iterative factorial not necessarily constant bytes of memory, even with constant scalar slots?
10. Explain why passing `values[1:]` repeatedly can be more expensive than passing an index.
11. Does tail-position recursion guarantee constant call depth in Python? *
12. Why should you not raise the interpreter's recursion limit to fix a faulty base case? *
13. Given a document root with a hundred direct leaf children, why may an explicit stack hold many pending references even if the hierarchy is shallow?
14. Why does a depth limit alone not bound the total number of nodes? *
15. Design a test that detects a missing combination step in a recursive sum. *
16. Explain when a loop, recursion, or an explicit stack would be your first choice and why.

Review anchors after answering: a base case returns directly; a strictly decreasing nonnegative integer cannot decrease indefinitely; `F(0)` returns 1 with one call and no multiplications; `F(3)` descends 3→2→1→0 and unwinds 1→1→2→6; 1 is the empty product; separate bindings can point to one object; printing is a side effect while return communicates the result; n+1 frames and n multiplications; integer values grow in bit size; slice lengths form a quadratic sum; no guaranteed tail-call elimination; fix the algorithm and input contract instead of changing limits; pushing children creates pending references; a broad tree can be shallow; a one-element nonzero list exposes a missing addition; choose by contract, depth, resource costs and readability.

Practical gates (all required):

- Complete both guided labs, including the new input variations and actual negative-test evidence.
- Independently implement all five exercises and the bounded document summary mini-project; verify their required cases.
- Explain the factorial proof and trace, and the recursive versus iterative memory difference without relying on an AI answer.
- Demonstrate a defect is caught, restore it, rerun tests and explain what coverage remains incomplete.
- Record actual execution evidence and limitations; do not mark work complete on predicted output alone.

Remediation: if termination or frames are unclear, draw the n=0 and n=3 traces again and revisit Module 04 function scope. For incorrect sums, revisit the additive identity, loop invariants and File 01 aggregation. For space errors, revisit File 03 complexity and File 04 stack behavior. For validation or resource failures, reduce the fixture and restate the admitted domain. Then retry the failed tasks with fresh inputs.

## 17. Summary and next learning boundary

Recursion is a problem-decomposition technique: start with a valid contract, solve a base case, reduce to smaller valid instances, and combine the results. A termination proof does not guarantee acceptable memory usage. Each ordinary recursive call consumes logical execution context, and Python does not guarantee tail-call elimination. Recursive factorial is a valuable learning tool; iteration or the standard library is usually the practical choice for simple flat computations. Hierarchical data is a natural place to apply recursive thinking, with explicit depth and work controls. Use verified results, not appearances, to judge correctness.

The subsequent lesson in the original module sequence is `SC03-Comprehensions-Sorting-and-Readability/05-comprehensions-and-readable-code.md`. It develops concise collection construction and when ordinary loops remain clearer. Advanced recursion and algorithmic techniques remain deferred. Complete the practical mastery gate before using this knowledge as a prerequisite for later learning.
